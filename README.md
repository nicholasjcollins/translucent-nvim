# translucent.nvim

Translucent is a a minimal Neovim colorscheme inspired by [Tonsky's syntax highlighting philosophy](https://tonsky.me/blog/syntax-highlighting/). Thanks to its reduced complexity and focused highlighting, translucent can inherit colors from your terminal's colorscheme, allowing Neovim to look cohesive anywhere. I personally use this alongside dynamic color swapping in my terminal emulator so each server I ssh into has a different colorway.

## Installation
```lua
-- lazy.nvim
{ "nicholasjcollins/translucent.nvim" }
```
## Usage
```lua
vim.cmd.colorscheme("translucent")
```
### You can also remap the following attributes to your preference:
```lua
local t = require('translucent')
t.setup({
    variant         = "bright",
    types           = M.BLUE,
    funcs           = M.CYAN,
    values          = M.GREEN,
    comments        = M.YELLOW,
    punctuation     = M.GRAY,
    highlight       = M.GRAY,
    comment_blocks  = M.GRAY,
    errors          = M.RED,
    warnings        = M.YELLOW,
    info            = M.BLUE,
    hints           = M.GRAY,
})

```
> [!warn] Compatability
> Depending on your theme (or themes) of choice, you may run into issues with their color handling, contrast, etc. Overriding certain colors or adding `variant = "dim"` to your config may help mitigate this, but certain terminal themes are likely just not going to work well with this approach. I've tested with Gruvbox and Catpppuccin and like the results.

## Requirements

- Neovim 0.8+
- `termguicolors` must be **off** (Translucent sets this automatically)
- Treesitter parsers for your languages (recommended, not required)
