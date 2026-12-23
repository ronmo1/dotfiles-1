# dotfiles

Personal development environment managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Features

- **GNU Stow** symlink management -- one command to install everything
- **XDG Base Directory** compliant (`~/.config/` for all app configs)
- **Everforest dark** theme applied consistently across terminal, editor, and fzf
- **Modular zsh** configuration split into focused files (aliases, functions, git, keybindings, fzf)
- **115+ shell aliases**, each documented with an inline comment

## Installation

Requires macOS with [Homebrew](https://brew.sh).

```bash
brew install stow git
git clone https://github.com/ronmorgen/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
./bootstrap install
./bootstrap brew
```

`./bootstrap install` symlinks all packages into `~/`. `./bootstrap brew` then installs the formulae and casks from `brew/Brewfile`.

## Packages

| Package      | What it configures | Key features                                                        |
| ------------ | ------------------ | ------------------------------------------------------------------- |
| `atuin`      | Shell history      | Searchable, synced shell history with SQLite backend                |
| `brew`       | Homebrew           | Brewfile of formulae and casks, installed with `./bootstrap brew`   |
| `claude`     | Claude Code CLI    | AI assistant configuration and custom skills                        |
| `ghostty`    | Terminal emulator  | Everforest color scheme, font, and key bindings                     |
| `git`        | Git                | Global gitconfig, gitignore, hooks, and delta diff pager            |
| `lazygit`    | Git TUI            | Custom key bindings and UI preferences                              |
| `sesh`       | Session manager    | tmux session picker configuration                                   |
| `skillshare` | AI skill sync      | Skills and rules synced to Claude Code and Codex                    |
| `starship`   | Shell prompt       | Minimal prompt with git status, Python venv, and AWS context        |
| `tmux`       | Terminal mux       | Prefix remapping, vim-style pane navigation, plugins                |
| `vim`        | Vim                | Default terminal editor ($EDITOR), vim-plug, fzf, git, Everforest   |
| `vscode`     | VS Code (macOS)    | Settings, key bindings, and extensions list                         |
| `zsh`        | Zsh shell          | Aliases, functions, fzf (Everforest, bat previews), git completions |

## Key Shortcuts

| Alias   | Command                             | Description                                    |
| ------- | ----------------------------------- | ---------------------------------------------- |
| `gs`    | `git status`                        | Working tree status                            |
| `glo`   | `git log --pretty=…`                | Compact commit log (custom one-line format)    |
| `gswi`  | interactive                         | Fuzzy-pick a branch to switch to               |
| `gsync` | fetch + rebase + push               | Sync current branch with main                  |
| `gundo` | `git reset --soft HEAD~1`           | Undo last commit, keep changes staged          |
| `gdmer` | --                                  | Delete all locally merged branches             |
| `fzk`   | `ps -ef \| fzf \| kill -9`          | Fuzzy-find and kill a process                  |
| `fzb`   | `git checkout $(git branch \| fzf)` | Fuzzy-pick a git branch                        |
| `mcd`   | `mkdir -p && cd`                    | Create directory and cd into it                |
| `brews` | --                                  | List all Homebrew formulae and casks with deps |
| `bup`   | `brew update && upgrade`            | Update Homebrew and all packages               |
| `vrun`  | `source .venv/bin/activate`         | Activate Python venv in current directory      |

## Structure

```console
dotfiles/
├── bootstrap             # Install/uninstall/restow commands
├── <package>/
│   ├── .config/<app>/    → ~/.config/<app>/
│   └── .<dotfile>        → ~/.<dotfile>
└── zsh/
    ├── .zshenv              → ~/.zshenv
    ├── .zshrc               → ~/.zshrc
    ├── .zprofile            → ~/.zprofile
    └── .config/zsh/
        ├── aliases.zsh      # General aliases
        ├── functions.zsh    # Shell functions (mcd, brews, vrun, etc.)
        ├── fzf.zsh          # fzf config and aliases (Everforest, bat previews)
        ├── git.zsh          # 70+ git aliases
        ├── keybindings.zsh  # Key bindings
        └── options.zsh      # Shell options
```

## Customization

**Add a new package:**

```bash
mkdir -p newpkg/.config/newpkg
mv ~/.config/newpkg/config.toml newpkg/.config/newpkg/
# Add "newpkg" to PACKAGES in bootstrap and to the Packages table above
./bootstrap restow
./bootstrap install -n  # should report no conflicts
```

**Machine-specific overrides:** Create `~/.zshrc.local` for settings that should not be version-controlled (work credentials, local PATHs, etc.). `.zshrc` sources it automatically after loading the zsh modules.

**Modify existing configs:** Files in `~` are symlinks into this repo, so edits take effect immediately. Run `./bootstrap restow` only after adding or removing files in a package.

## Commands

| Command                 | Description                                         |
| ----------------------- | --------------------------------------------------- |
| `./bootstrap install`   | Symlink all packages to `~/`                        |
| `./bootstrap uninstall` | Remove all symlinks                                 |
| `./bootstrap restow`    | Re-symlink after adding or removing files           |
| `./bootstrap brew`      | Install Homebrew packages from `brew/Brewfile`      |
| `./bootstrap brew-dump` | Overwrite the Brewfile with installed packages      |
| `./bootstrap update`    | Pull latest dotfiles and restow                     |
| `./bootstrap help`      | List commands (default when run without arguments)  |

Add `-n` to any command to preview it without applying (for example `./bootstrap install -n`), and `-v` for debug output.
