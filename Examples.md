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

## Setup react filetypes

Configuration:

```lua
local project_settings = require('project-settings')
local enable = project_settings.utils.enable
local augroup = vim.api.nvim_create_augroup
local autocmd = vim.api.nvim_create_autocmd

project_settings.setup({
  allow = {
    react = enable(function()
      local group = augroup('react_filetypes', {clear = true})
      autocmd('filetype', {
        group = group,
        pattern = 'javascript',
        command = 'set filetype=javascriptreact'
      })
      autocmd('filetype', {
        group = group,
        pattern = 'typescript',
        command = 'set filetype=typescriptreact'
      })
    end)
  }
})
```

Settings file:

```json
{
  "react": true
}
```
