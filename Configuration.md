# Configuration

Fluere's config file only configures plugins. Everything about a capture —
interface, duration, timeouts, output — is a command-line flag, so a run is
reproducible from its command alone. See [Usage](Usage) for those.

## Where the file lives

Fluere looks in the user's config directory for these names, in order:

1. `fluere.tav`
2. `fluere.toml`

The first one that exists wins. If neither does, Fluere writes a default
`fluere.tav` and uses that, so there is always a file to edit after the first
run.

| Platform | Directory |
|---|---|
| Linux | `$XDG_CONFIG_HOME/fluere`, or `~/.config/fluere` |
| macOS | `~/Library/Application Support/fluere` |
| Windows | `%APPDATA%\fluere` |

### Under sudo

Capturing from an interface needs privileges, but the config belongs to the
person running the command, not to root. When `SUDO_USER` is set, Fluere
resolves that user's home directory from `/etc/passwd` and reads their config,
so `sudo fluere capture` and `fluere convert` use the same plugins.

It reads the passwd entry rather than assuming `/home/$USER`, which is wrong on
macOS, on systems with a non-default home layout, and for any user whose home
was moved. The directory under that home follows the same platform rule as the
table above, so `sudo fluere capture` and `fluere convert` land on one file.

## Two formats

Tavra is the default. TOML still works and is not deprecated: an existing
`fluere.toml` is read as-is, and Fluere will not convert or overwrite it.

Both express the same thing, so pick whichever you would rather edit.

### Tavra

```
plugins = {
    "SkuldNorniern/fluere-plugin-example" = {
        enabled = true
        extra_arguments = {
            out = "/var/log/example.log"
            level = "debug"
        }
    }

    "local/experiment" = {
        enabled = true
        path = "/opt/fluere/plugins/experiment"
    }
}
```

### TOML

```toml
[plugins."SkuldNorniern/fluere-plugin-example"]
enabled = true

[plugins."SkuldNorniern/fluere-plugin-example".extra_arguments]
out = "/var/log/example.log"
level = "debug"

[plugins."local/experiment"]
enabled = true
path = "/opt/fluere/plugins/experiment"
```

## Fields

Each key under `plugins` is a plugin name. A `user/repo` name is fetched from
GitHub and cached; any name works if you also give a `path`.

| Field | Required | Description |
|---|---|---|
| `enabled` | yes | Whether to load the plugin. `false` keeps the entry without running it. |
| `path` | no | Load from this directory instead of fetching. For plugins you are writing or have not published. |
| `extra_arguments` | no | String key/value pairs handed to the plugin at startup. Fluere does not interpret them. |

Plugins are cached under the invoking user's cache directory (`~/.cache/fluere`
on Linux), resolved the same way as the config directory under sudo.

## A broken config never stops a capture

An unreadable or malformed file is reported and the defaults are used, because
losing a capture to a typo in a plugin entry is worse than running without the
plugin. The warning names the file and the parse error.

That also means a config error is easy to miss in a long-running capture. If a
plugin is not producing output, check the startup log first.
