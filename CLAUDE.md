# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a cross-platform (macOS + Linux) dotfiles repository managed with [GNU Stow](https://www.gnu.org/software/stow/). Each top-level directory is a stow package that mirrors the target structure under `$HOME`.

## Install script

`./install.sh <profile>` is a profile-aware stow runner. Profiles:
- `mac` — zsh git nvim tmux ghostty oh-my-posh skhd aerospace zed karabiner claude
- `server` — zsh git nvim tmux oh-my-posh
- `minimal` — zsh git

See `DEPENDENCIES.md` for system tools each profile expects.

## Stow Usage

Each directory (e.g., `ghostty/`, `zsh/`) is a stow package. Files inside follow the path they should have relative to `$HOME`.

```bash
# Symlink a package (e.g., ghostty) into $HOME
stow ghostty

# Remove symlinks for a package
stow -D ghostty

# Re-stow (remove then re-symlink)
stow -R ghostty

# Stow all packages
stow */
```

## Packages

- **claude** — Claude Code settings (`~/.claude/settings.json`): permissions allowlist, session hooks (caveman mode tracker + `rtk` Bash pre-hook), enabled plugins/marketplaces, statusline. Also user-level skills (`~/.claude/skills/<name>/SKILL.md`): `blog-post-writer`, `docs-setup`, `find-docs` (Context7 via `ctx7` CLI), `using-worktrunk`. Stow folds `skills/` into a single directory symlink, so new skills dropped into `~/.claude/skills/` land in the repo automatically. `mac`-only profile — hook and statusline commands embed absolute `/Users/...` and Homebrew paths, so it is not stowed on `server`. Hook `command`s invoke `node`/`bash` via PATH (not pinned Cellar paths) but the script paths themselves are still machine-specific.
- **ghostty** — Ghostty terminal config and theme files (`~/.config/ghostty/`)
- **git** — Git config and global ignore (`~/.config/git/`)
- **nvim** — Neovim config based on the LazyVim starter (`~/.config/nvim/`), with the TypeScript, Python and Go language extras
- **oh-my-posh** — Shell prompt themes (`~/.config/oh-my-posh/`)
- **skhd** — macOS hotkey daemon bindings (`~/.config/skhd/`)
- **tmux** — Standalone `tmux.conf` (`~/.config/tmux/`). Prefix is `~` (tilde), vim-style pane nav (`hjkl`), capital-letter directional splits (`HJKL`), `t` for new window, `1`–`9` to jump, `s` for tree picker, `~ ~` for last-window. Move-pane bindings: `m <1-9>` joins the current pane side-by-side into that window, `m 0` breaks it into a new window at the end, `M` breaks it into a new window right after current, `w` swaps the window layout between side-by-side and stacked. Theme uses ANSI palette slots (`colour0`..`colour15`) so it tracks Ghostty's light/dark auto-switch. Previous Oh My Tmux-based override is retained as `tmux.conf.local.bak`; the `omt/` submodule is still in the tree but unreferenced.
- **zed** — Zed editor config (`~/.config/zed/settings.json`). Not part of any install profile; stow manually. **Claude ACP model gotcha:** the registry Claude agent lives under `agent_servers.claude-acp` (package `@agentclientprotocol/claude-agent-acp`). Its `default_config_options` accepts `mode` and `effort` (Zed validates these against the agent's advertised option values), but **`model` must be an exact SDK id** — Zed strict-validates it and silently drops aliases like `opus` or `claude-opus-4-8`, logging `WARN [agent_servers::acp] \`…\` is not a valid value for config option \`model\`` to `~/Library/Logs/Zed/Zed.log`. To pin the model by alias, set `env.ANTHROPIC_MODEL` on the agent instead (highest-priority source, fuzzy-resolved so `opus`/`opus[1m]` work) — or select it from the in-thread model dropdown, which makes Zed write the exact id into `default_config_options.model`.
- **zsh** — Modular zsh config. `~/.zshrc` is a thin glob loader that sources numeric-prefixed modules under `~/.config/zsh/` (`01-shell.zsh`, `02-plugins.zsh`, `03-aliases.zsh`, `04-ecosystems.zsh`). Env/PATH lives in `~/.zprofile`. OS splits use `case $OSTYPE`; language ecosystems (bun, pnpm, uv, cargo) are `command -v`-guarded and cross-platform. Per-machine overrides go in a gitignored `~/.config/zsh/99-local.zsh`.

## Key Details

- **Neovim** uses [LazyVim](https://www.lazyvim.org). Language extras are imported in `lua/config/lazy.lua`, overrides go in `lua/plugins/`, and options, keymaps and autocmds in `lua/config/`. Mason installs the language servers on first use. `lazy-lock.json` pins plugin versions.
- **Zsh** uses [Zinit](https://github.com/zdharma-continuum/zinit) for plugin management (syntax highlighting, completions, autosuggestions, OMZ snippets).
- **Shell prompt** is Oh My Posh with the `zen.toml` theme.
- **Ghostty** uses a light/dark auto-switching theme configuration.
