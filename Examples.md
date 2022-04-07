## Call LSP servers

Configuration:

```lua
local lspconfig = require('lspconfig')

-- default options for servers
local servers = {
  cssls = {}
}

local setup_servers = function(list)
  for name, enable in pairs(list) do
    if enable == true then
      lspconfig[name].setup(servers[name] or {})
    end
  end
end

require('project-settings').setup({
  allow = {
    lsp = setup_servers
  }
})
```

Settings file:

```json
{
  "lsp": {
    "tsserver": true,
    "cssls": true
  }
}
```