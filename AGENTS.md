# AGENTS.md - nvf-config

## Purpose

This repository is a declarative Neovim configuration built on the [`nvf`](https://github.com/NotAShelf/nvf) Nix framework. It produces a fully configured Neovim binary via `nix build`.

---

## Build & Validate

```bash
# Build Neovim binary
nix build

# Format code
nix fmt
```

---

## Directory Structure

- `flake.nix` — Flake inputs (nixpkgs, nvf, neowiki) and outputs
- `config/` — Vim configuration modules:
  - `default.nix` — Main entry; imports all modules as array
  - `options.nix` — Editor-level options (tabs=4, wrap=false, cursorline=true)
  - `binds.nix` — Keymaps and which-key menus (`<leader>` = space)
  - `cmp.nix` — Completions: blink-cmp, luasnip
  - `lsp.nix` — LSP servers and clients (nixd for Nix)
  - `languages.nix` — Per-language settings + spellcheck (en, sv)
  - `autocmds.nix` — Filetype events: yank highlighting, line breaks in tex/md
  - `lualine.nix` — Statusline sections (mode, branch, filename, diagnostics)
  - `mini.nix`, `telescope.nix`, `treesitter.nix`, `undotree.nix`, `harpoon.nix`, `todo.nix`, `toggletern.nix`, `neowiki.nix`, `visual.nix` — Feature modules

---

## Coding Conventions

- All config uses Nix (`.nix` extension)
- Vim options in `options.nix`; never duplicate across modules
- Keymaps follow `<mode> <keys> <action> desc` pattern (`binds.nix`)
- Comments: Nix uses `#`
- No `README.md`; use flake inputs for package versions

---

## Important Constraints

- Requires Nix environment; paths are relative to repository root
- `pkgs.extraPackages` in `default.nix` adds runtime packages (currently: `pkgs.nixfmt`)
- Language features require corresponding LSP/formatter packages from `pkgs`
- Spellcheck languages: `["en", "sv"]` only unless modified
- Autocmds apply to `tex`, `markdown`, `md` filetypes
- Statusline uses FontAwesome icons (lualine)

---

## Modification Guidelines

1. Edit existing modules; never create duplicate settings
2. Add new features as separate `.nix` modules imported in `default.nix`
3. Keep modules focused: one concern per file
4. Document keymaps with descriptions in `binds.nix`
5. Validate syntax via `nix build` before committing
