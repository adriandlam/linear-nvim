# Linear for Neovim

Linear dark and light colorscheme for Neovim, ported from the Codex Linear code theme.

Written in Lua, no dependencies. Covers treesitter, LSP semantic tokens, diagnostics,
and the usual plugin surface. Sets the `:terminal` palette too, so a shell inside Neovim
matches one outside it.

```
keyword  #8c97ff    function #c2a1ff    type    #73b7ff
string   #7ad9c0    number   #f5c56a    punct   #b5bccb
```

## Install

[lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "adriandlam/linear-nvim",
  lazy = false,
  priority = 1000,
  config = function()
    require("linear").setup({})
    vim.cmd.colorscheme("linear")
  end,
}
```

With [LazyVim](https://www.lazyvim.org), let it own the colorscheme instead:

```lua
{
  { "adriandlam/linear-nvim", lazy = true, opts = {} },
  { "LazyVim/LazyVim", opts = { colorscheme = "linear" } },
}
```

[packer.nvim](https://github.com/wbthomason/packer.nvim):

```lua
use({ "adriandlam/linear-nvim", config = function() vim.cmd.colorscheme("linear") end })
```

## Variants

`:colorscheme linear` follows `vim.o.background`, so `:set background=light` switches.
To pin the light variant regardless, use `:colorscheme linear-light`.

## Configuration

Calling `setup()` is optional — these are the defaults.

```lua
require("linear").setup({
  -- Let the terminal background show through. The Linear background is #17181d;
  -- if your terminal already runs the Linear theme, turning this on looks
  -- identical to an opaque background while keeping padding and blur consistent.
  transparent = false,

  -- "dark" | "light" | nil. nil follows vim.o.background.
  variant = nil,

  italics = {
    comments = true,
    keywords = true,
    functions = false,
    strings = false,
    variables = false,
  },

  -- Highlight groups to replace outright.
  overrides = {
    -- CursorLine = { bg = "#1f2330" },
  },

  -- Or compute them from the palette.
  on_highlights = function(c)
    return {
      -- Comment = { fg = c.fg_muted, italic = true },
    }
  end,
})
```

### Palette

`on_highlights` receives the resolved palette, and `require("linear").colors()` returns
it directly if you want to theme a statusline or plugin to match.

| Key | Dark | Light | Used for |
|---|---|---|---|
| `bg` | `#17181d` | `#f7f8fa` | Editor background |
| `bg_visual` | `#22273a` | `#e8ecf5` | Selection |
| `border` | `#252936` | `#d3d9e6` | Float and window borders |
| `fg` | `#e6e9ef` | `#2a3140` | Text, variables, properties |
| `fg_muted` | `#b5bccb` | `#6f7788` | Operators, punctuation, hints |
| `fg_comment` | `#636b7b` | `#8a93a6` | Comments, line numbers |
| `indigo` | `#8c97ff` | `#5e6ad2` | Keywords — the Linear accent |
| `purple` | `#c2a1ff` | `#8160d8` | Functions, methods |
| `blue` | `#73b7ff` | `#4380d8` | Types, classes, tags |
| `teal` | `#7ad9c0` | `#0f8f83` | Strings, attributes |
| `yellow` | `#f5c56a` | `#b4831f` | Numbers, constants, warnings |
| `red` | `#ff7e78` | `#c94446` | Errors, deletions |
| `green` | `#69c967` | `#52a450` | Additions |

## Supported

Treesitter, LSP semantic tokens, and diagnostics, plus:
[snacks.nvim](https://github.com/folke/snacks.nvim) (dashboard, picker, indent, notifier),
[gitsigns](https://github.com/lewis6991/gitsigns.nvim),
[which-key](https://github.com/folke/which-key.nvim),
[noice](https://github.com/folke/noice.nvim),
[bufferline](https://github.com/akinsho/bufferline.nvim),
[trouble](https://github.com/folke/trouble.nvim),
[todo-comments](https://github.com/folke/todo-comments.nvim),
[flash](https://github.com/folke/flash.nvim),
[blink.cmp](https://github.com/Saghen/blink.cmp) and nvim-cmp,
[mini.hipatterns](https://github.com/echasnovski/mini.hipatterns),
[yanky](https://github.com/gbprod/yanky.nvim), and
[copilot](https://github.com/zbirenbaum/copilot.lua).

Diff and gitsigns backgrounds match [delta](https://github.com/dandavison/delta), so
`git diff` and `:Gdiff` render the same.

## Related

Linear ports for the rest of the toolchain:

- [ghostty-linear](https://github.com/adriandlam/ghostty-linear) — Ghostty
- [linear-bat](https://github.com/adriandlam/linear-bat) — bat and Sublime Text
- [zed-linear](https://github.com/adriandlam/zed-linear) — Zed

## License

MIT
