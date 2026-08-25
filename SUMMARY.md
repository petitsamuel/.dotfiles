# Dotfiles Repository Overview & Summary

## Executive Summary
This repository contains personal system configuration files ("dotfiles") and utility scripts. It sets up a developer environment using Zsh with Oh My Zsh and Powerlevel10k, Tmux terminal multiplexing with an interactive `cht.sh` cheat sheet tool, Neovim editor configuration (via Git submodule), custom shell aliases, and an automated Zsh installation script.

---

## Key Components

### 1. Shell Configuration (`.zshrc` & `.p10k.zsh`)
- **Framework & Theme:** Configured to use **Oh My Zsh** with the **Powerlevel10k** prompt theme (`powerlevel10k/powerlevel10k`) and instant prompt enabled via `.p10k.zsh`.
- **Zsh Plugins:** Enables `git`, `fzf`, `zsh-autosuggestions`, and `zsh-syntax-highlighting`.
- **Editor Settings:** Sets Neovim (`nvim`) as the default `$VISUAL` and `$EDITOR` editor, aliasing `vim` to `nvim`.
- **Tmux Auto-Start:** Automatically attaches to or creates a `TMUX` session upon opening an interactive shell session.
- **Path Adjustments:** Appends `/home/sam/go/bin` to `$PATH`.

### 2. Custom Shell Aliases (`.aliases`)
- **Navigation:** `..` (`cd ..`), `...` (`cd ../..`), `ll` (`ls -lha`), `la` (`ls -A`), `gtc` (`cd $SCRIPT_DIR`).
- **Dotfile Maintenance:** `installDotfile` runs `$DOTFILES/install.sh`.
- **Git Shortcuts:** `g` (`git`), `ga` (`git add`), `gc` (`git commit`), `gs` (`git status`), `gp` (`git push`).
- **System Operations:** `update` (`sudo dnf update && sudo dnf upgrade` for Fedora/RHEL systems), `my_ip` (parses local 192.x IPv4 address), `c` (`clear`).

### 3. Tmux Configuration & Interactive Cheat Sheet (`tmux/`)
- **Configuration (`tmux/.tmux.conf`):**
  - Reload shortcut: `bind r source-file ~/.tmux.conf`.
  - Vim-style navigation for pane switching (`h`, `j`, `k`, `l`) and `^` for last window.
  - Base index set to `1`.
  - Binds key `i` to launch `tmux-cht.sh` in a new window.
- **Cheat Sheet Tool (`tmux/tmux-cht.sh`):**
  - Combines language lists (`.tmux-cht-languages`) and Unix command lists (`.tmux-cht-command`) using `fzf`.
  - Prompts for search query and fetches formatted cheat sheets from `cht.sh` via `curl`, piping results into `less`.

### 4. Neovim Configuration Submodule (`nvim`)
- Referenced as a Git submodule pointing to commit `0008518bdc1dbf58f5f35fb013240020a8000759`.
- Integrated into `install.sh` to symlink to `~/.config/nvim`.

### 5. Automated Installation Script (`install.sh`)
- Executable Zsh script using associative arrays to manage target symlinks.
- Creates backup copies (`.bak`) of any pre-existing dotfiles before symlinking.
- Maps files into appropriate home directory paths (`$HOME/.zshrc`, `$HOME/.aliases`, `$HOME/.p10k.zsh`, `$HOME/.tmux.conf`, `$HOME/.config/nvim`).
