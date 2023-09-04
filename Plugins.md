# How to use it

# How to Develop a Fluere Plugin

# Plugin code structure
```lua
local plugin = {}

function plugin.init(config) ... end

function plugin.process_data(data) ... end

function plugin.cleanup() ... end

return plugin
```