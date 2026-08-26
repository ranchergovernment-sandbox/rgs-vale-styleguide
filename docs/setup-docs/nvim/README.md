# Integrate Vale with Neovim

Vale can integrate cleanly with Neovim (`nvim`). The purpose of this document is to make setting it up easy.

## Requirements & Installation

* Neovim &mdash; Literally that is it. We can lazy-load the integration.

```bash
# Install Neovim
brew install neovim
```

## Neovim Configuration

When installed via `brew`, you need to configure an `init.lua` file in your home directory (`~/.config/nvim/init.lua`). This is the main `nvim` configuration file. You can load Vale as your linter from here. You can use the following code block:

```lua
-- Plugin Manager Setup (lazy.nvim)
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not (vim.uv or vim.loop).fs_stat(lazypath) then
  vim.fn.system({
    "git", "clone", "--filter=blob:none",
    "https://github.com/folke/lazy.nvim.git", "--branch=stable", lazypath
  })
end
vim.opt.rtp:prepend(lazypath)

-- Initialize plugins
require("lazy").setup({
  {
  -- nvim-lint (Vale) config
  {
    "mfussenegger/nvim-lint",
    ft = { "markdown", "text" },
    config = function()
      local lint = require("lint")

      lint.linters_by_ft = {
        markdown = { "vale" },
        text = { "vale" },
      }

      -- Run Vale on open, save, and leaving insert mode
      vim.api.nvim_create_autocmd({ "BufEnter", "BufWritePost", "InsertLeave" }, {
        group = vim.api.nvim_create_augroup("RunVale", { clear = true }),
        callback = function()
          lint.try_lint()
        end,
      })
    end,
  },
})
```

### Enabling Neovim's Spellchecker

You can enable spell checking by default in `nvim` using the following bit of configuration in your `init.lua` file:

```lua
-- Native Spellchecking for Markdown
vim.api.nvim_create_autocmd("FileType", {
  pattern = { "markdown", "text" },
  callback = function()
    vim.opt_local.spell = true
    vim.opt_local.spelllang = "en_us"
  end,
})

```

## Working with Vale in Neovim

There are many ways to accomplish this. You may have a different preference. This is what I did:

```lua
-- Diagnostic Keymaps & Quickfix
local opts = { noremap = true, silent = true }

-- Toggle/open the Quickfix list with all warnings and errors
vim.keymap.set("n", "<leader>q", vim.diagnostic.setqflist, opts)

-- Jump between diagnostics inline
vim.keymap.set("n", "]d", vim.diagnostic.goto_next, opts)
vim.keymap.set("n", "[d", vim.diagnostic.goto_prev, opts)

-- Show full detail float window for rule under cursor
vim.keymap.set("n", "<leader>d", vim.diagnostic.open_float, opts)
```

* This allows you to type `\q` when working in `nvim` to see a list of warnings, suggestions, and errors.
* You can switch between views using `ctrl+ww`.
* You can move through the suggestions, warnings, and errors by pressing `n`.
* You can exit the diagnostic screen by entering `:q!`.

## Configure Vale

Vale uses a `.vale.ini` file as other documentation in this repository has mentioned. The following configuration alerts to everything, suggestions, warnings, and errors:

```text
StylesPath = <PATH_TO_RGS_VALE_REPO>/RGS/styles
Packages = <PATH_TO_ZIP_FILE>/RGS-vale.zip
MinAlertLevel = suggestion

[*.md]
BasedOnStyles = RGS
```
1. Create the `.vale.ini` file in your home directory, e.g. `~/.vale.ini`.
1. Download the `.zip` file from [the releases page](https://github.com/ranchergovernment-sandbox/rgs-vale-styleguide/releases).
1. Put the `.zip` file somewhere on your local file system and point to with the `Packages` key.
1. Set the `StylesPath` key to the repository's `RGS/sytles` directory.
1. Set `MinAlertLevel` to `suggestions` to get style information, regardless of level.

## Debugging Issues

I found that sometimes Vale insists on loading whatever `.vale.ini` file it first encountered anywhere on your file system. This can be a little frustrating. You can view the configuration loaded by Vale & `nvim` using the following command:

```bash
# From inside of nvim
:!vale ls-config
```

You can load another `.vale.ini` configuration file on the fly using the following command from `nvim`:

```bash
:!vale --config=<path-to-vale-ini> %
```

## Make an Alias (Optional)

You should make an alias to `nvim` from `vim` in your shell's configuration file:

```bash
alias vim="nvim"
```

## Porting Over Your Old Vim Configuration

You can either transpose your `vim` configuration to `lua` or you can just write it at the top of your `init.lua` file like so:

```lua
-- Your legacy vim config
vim.cmd([[
  " Paste your old ~/.vimrc contents here
  set number
  set relativenumber
  syntax on
]])
```
