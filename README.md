# lamdav's Dotfiles

Comprehensive dotfiles for macOS (primary) and Ubuntu. Covers modular zsh, Kitty terminal, AeroSpace window management, Neovim, status bar (simple-bar/Übersicht), and automated package management.

**Supported Platforms:** macOS (full), Ubuntu/Debian (core tools + shell)

## Installation

### Python Installer (Recommended)

```bash
# Clone the repo
git clone https://github.com/lamdav/dotfiles.git ~/configs/dotfiles
cd ~/configs/dotfiles

# Install dependencies and run
uv sync
uv run dot install

# Check symlink status (--fix to create/repair any broken/missing symlink)
uv run dot status

# Full install, skip macOS system preferences
uv run dot install --skip-system
```

**Options:**
- `--skip-packages` — skip Homebrew/APT package installation
- `--skip-shell` — skip zsh/Oh My Zsh setup
- `--skip-system` — skip macOS system preferences

### Ubuntu Server

```bash
python installer/main.py install --skip-system
```

Installs in phases: apt base tools → Neovim (unstable PPA) → eza → gh → fzf → git-delta → antidote → mise → uv → zoxide → git-cliff → kitty terminfo.

## Post-Installation

```bash
exec zsh           # reload shell
updateplugins      # refresh zsh plugins
mise install       # install runtimes from mise/config.toml
nvim               # open nvim, run :Lazy sync on first launch
gh auth login      # authenticate GitHub CLI
```

## Key Tools

| Category | Tool | Notes |
|----------|------|-------|
| Shell | zsh + antidote + p10k | Modular, layered per-OS config |
| Editor | Neovim (lazy.nvim) | LSP via mason, Telescope, Treesitter |
| Version mgmt | mise | Replaces nvm, pyenv, jabba |
| Python env | uv | Replaces poetry, pip for project work |
| Window mgmt | AeroSpace | macOS only, i3-inspired |
| Terminal | Kitty | Firewatch theme, FiraCode Nerd Font |
| Status bar | simple-bar + Übersicht | macOS only |
| Git pager | delta | Side-by-side diffs |

## Development (installer)

```bash
uv sync --dev          # install deps + dev tools (pytest, black, isort, pre-commit)
uv run dot install --skip-system
uv run pytest           # run the installer test suite
pre-commit run --all-files  # lint, format, and secret-scan everything
```

## Requirements

- **Python Installer**: Python 3.10+, uv
- **Supported Systems**:
  - macOS (tested on Apple Silicon) — full feature set
  - Ubuntu/Debian — core tools + shell

## License

Personal dotfiles — fork and adapt freely.
