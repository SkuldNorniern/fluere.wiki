# Plugins

**Beta.** The interface is still moving; expect it to change.
***


A plugin receives every finished flow and does what it likes with it: write a
report, push metrics somewhere, alert on a pattern. Fluere itself only writes
CSV.

## Configuring plugins

Plugins are managed through a configuration file in your config directory:
`~/.config/fluere/` on Linux, `~/Library/Application Support/fluere/` on macOS,
`%AppData%\Roaming\fluere\` on Windows.

Fluere reads `fluere.tav` if present, otherwise `fluere.toml`. A fresh install
gets a `fluere.tav`; an existing `fluere.toml` keeps working and is never
replaced. See [Configuration](Configuration) for the fields and for how the
path is resolved under `sudo`.

```tavra
plugins = {
    "SkuldNorniern/plugin.fluere" = {
        enabled = false
        path = "/home/user/dir/plugin.fluere"
        extra_arguments = {
            api_key = "-"
            app_key = "-"
        }
    }

    "SkuldNorniern/reportgen.fluere" = {
        enabled = true
    }
}
```

The same thing in TOML:

```toml
[plugins]
"SkuldNorniern/plugin.fluere" = { enabled = false, path = "/home/user/dir/plugin.fluere", extra_arguments = { "api_key" = "-", "app_key" = "-"}}
"SkuldNorniern/reportgen.fluere" = { enabled = true }
```

In the above configuration:
- The plugin name follows the format `GitHubUser/Repo`.
- The `enabled` field indicates whether the plugin is active.
- The `extra_arguments` field allows you to pass additional parameters to the plugin.
- If the plugin is not hosted on GitHub, specify the `path` field to point to the location of the plugin files.

## Writing a plugin

A plugin is a Lua script defining three functions. Fluere calls them in this
order: `init` once at startup, `process_data` once per finished flow, `cleanup`
on shutdown.

```lua
local plugin = {}

function plugin.init(config)
  -- Initialization code here
end

function plugin.process_data(data)
  -- Data processing code here
end

function plugin.cleanup()
  -- Cleanup code here
end

return plugin
```

`init` receives the `extra_arguments` from the config file as a table.
`process_data` receives one flow. `cleanup` runs before the process exits, after
the last flow has been handed over, so it is the place to close files.

### The flow record

`process_data` receives one table per finished flow. Values arrive as their
natural Lua types. Numbers are numbers, so arithmetic works without
`tonumber()`.

```lua
function plugin.process_data(record)
  if record.packets > 1000 then
    print(record.protocol, record.source, record.src_port,
          record.destination, record.dst_port, record.frame_octets)
  end
end
```

Field names match the CSV columns. See [Format](Format) for what each one means.

#### Fields that do not apply are absent

A field a flow does not have is `nil`, not `0` and not `""`. ARP has no ports,
a non-IP flow has no TTL, an untagged flow has no VLAN, a tunnel without an RFC
2890 key has no `tunnel_id`. Zero is a real value in most of these — a GRE key
of 0 is a key, MPLS label 0 is IPv4 Explicit NULL — so reporting absence as zero
made the two indistinguishable.

Guard the fields that can be absent:

```lua
function plugin.process_data(record)
  local port = record.src_port or "-"
  local ttl = record.min_ttl or "-"
  print(record.protocol, record.source, port, ttl)
end
```

`string.format` with `%d` errors on `nil`, which is the usual way this shows up.
A plugin that errors is reported and skipped for that flow; the capture keeps
running.

These are the fields that can be absent: `src_port`, `dst_port`, `icmp_type`,
`icmp_code`, `spi`, `gre_protocol`, `prot`, `ethertype`, `ip_version`, `dscp`,
`ecn`, `fwd_min_pkt`, `fwd_max_pkt`, `rev_min_pkt`, `rev_max_pkt`, `min_ttl`,
`max_ttl`, `end_reason`, `paths`, `vlan`, `encap`, `tunnel_id`,
`tunnel_endpoints`.

### Plugins are trusted code

A plugin runs inside the fluere process with that process's permissions. Lua
plugins get the standard library, so a plugin can read and write files, and all
Lua plugins share one interpreter state. Under `sudo` that is all happening as
root.

This is not a sandbox. Installing a plugin is running its code. See
[the security policy](https://github.com/SkuldNorniern/fluere/blob/main/SECURITY.md).

### A slow plugin does not slow the capture

Finished flows go to the plugins through a queue holding 1024 of them. If the
plugins fall behind and it fills, flows are dropped rather than made to wait.

Capture is the thing with a deadline. Blocking on a plugin backs up into the
packet loop, and a kernel with nowhere to put packets discards them, which
loses data for every consumer instead of one plugin's copy. Fluere warns the
first time it drops one, and reports the total at shutdown.

If a plugin needs every flow, make it hand the work off quickly rather than
doing it inside `process_data`.

#### Schema versions

`record.schema_version` says which field set you are holding, so a plugin
can branch rather than guess:

| Version | Field set |
|---|---|
| 1 | The original flat record. |
| 2 | Added `vlan`, `encap`, `tunnel_id`, `tunnel_endpoints`. |
| 3 | The FluereFlow record: per-direction counters with derived totals, nanosecond timestamps, `start_state` in place of `mid_stream`, plus `end_reason`, `ecn`, `truncated`, `path_count`, `paths` and the endpoint columns. `tos` is gone, having been `dscp` shifted; `dscp` is reported directly. Fields that do not apply are absent rather than zero. Each entry in `paths` carries the direction that moved. |

A plugin written against an older version should check:

```lua
if record.schema_version >= 3 then
  -- start_state, end_reason, per-direction counters, and fields that
  -- can be nil
end
```

### Runtimes

Lua is the runtime available today. A plugin directory is claimed by the first
runtime whose entry file it contains, `init.lua` for Lua, so adding another
language does not change how plugins are configured.

Fluere can be built without any plugin runtime at all
(`--no-default-features`), which drops the Lua interpreter and its vendored C
sources. Such a build reports that no runtime can load a configured plugin, and
otherwise runs normally.

### Publishing

Put the plugin in a GitHub repository and name it `user/repo` in the config, or
point `path` at a local directory while you are still working on it. Fluere
caches fetched plugins under `~/.cache/fluere`.

## Published plugins
- [SkuldNorniern/reportgen.fluere](https://github.com/SkuldNorniern/reportgen.fluere): Generate Detailed Connection Info Live, (at a .txt file)
- [SkuldNorniern/datadog.fluere](https://github.com/SkuldNorniern/datadog.fluere): datadog metrics plugin,  
