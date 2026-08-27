# Working with Fluere Plugins 
**Currently Beta! Use it with Caution**
***


Fluere offers a plugin system that allows users to extend its functionality according to their specific needs. This guide will walk you through how to use existing plugins and develop new ones for Fluere.

## How to Use It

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

## How to Develop a Fluere Plugin

Developing a plugin for Fluere involves creating a Lua script with specific functions that Fluere can call during its operation. Here is the basic structure of a Fluere plugin:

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

In this structure:
- `plugin.init(config)`: This function is called when the plugin is initialized, and it receives the configuration parameters as an argument.
- `plugin.process_data(record)`: Called once per finished flow, with the flow record as a table.
- `plugin.cleanup()`: This function is called when the plugin needs to clean up resources before exiting.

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
`icmp_code`, `spi`, `gre_protocol`, `prot`, `ethertype`, `fwd_min_pkt`,
`fwd_max_pkt`, `rev_min_pkt`, `rev_max_pkt`, `min_ttl`, `max_ttl`, `end_reason`,
`paths`, `vlan`, `encap`, `tunnel_id`, `tunnel_endpoints`.

#### Schema versions

`record.schema_version` says which field set you are holding, so a plugin
can branch rather than guess:

| Version | Field set |
|---|---|
| 1 | The original flat record. |
| 2 | Added `vlan`, `encap`, `tunnel_id`, `tunnel_endpoints`. |
| 3 | The FluereFlow record: per-direction counters with derived totals, nanosecond timestamps, `start_state` in place of `mid_stream`, plus `end_reason`, `ecn`, `truncated`, `path_count`, `paths` and the endpoint columns. `tos` is gone, having been `dscp` shifted; `dscp` is reported directly. Fields that do not apply are absent rather than zero. |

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

### Developing Your Plugin

1. **Setup**: Create a new Lua file and define the plugin structure as shown above.
2. **Initialization**: Implement the `plugin.init(config)` function to initialize your plugin with the necessary configuration.
3. **Data Processing**: Implement the `plugin.process_data(data)` function to define how your plugin should process data.
4. **Cleanup**: Implement the `plugin.cleanup()` function to clean up any resources used by your plugin before it exits.
5. **Testing**: Test your plugin thoroughly to ensure it works correctly with Fluere.
6. **Deployment**: Deploy your plugin to GitHub or another accessible location, and add it to your `fluere.tav` (or `fluere.toml`) configuration.

## Official Plugins
- [SkuldNorniern/reportgen.fluere](https://github.com/SkuldNorniern/reportgen.fluere): Generate Detailed Connection Info Live, (at a .txt file)
- [SkuldNorniern/datadog.fluere](https://github.com/SkuldNorniern/datadog.fluere): datadog metrics plugin,  

## Conclusion

Plugins are a powerful way to extend the functionality of Fluere, allowing for customized network monitoring and analysis solutions. Whether you are using existing plugins or developing your own, the plugin system provides a flexible framework to enhance Fluere's capabilities.

Feel free to explore the world of Fluere plugins and contribute to the community by developing and sharing your plugins!