# Modular Zsh Configuration

This directory contains a modular Zsh configuration that splits the traditional monolithic `.zshrc` into focused, numbered modules, each loaded in three layers (shared, OS family, distro). See the repo's top-level `CLAUDE.md` for the full load-order table and platform-layer details — this file covers day-to-day usage.

## Module Structure

### Core modules (loaded in numeric order — do not reorder)

1. **`01_options.zsh`** — History, globbing, safety (`no_clobber`). No dependencies.
2. **`02_environment.zsh`** — PATH, FPATH, exports, tool env vars. Must set FPATH before compinit.
3. **`03_plugins.zsh`** — antidote init + plugin load. Adds to FPATH; cache writes use `>|` (not `>`) because of `no_clobber`.
4. **`04_completion.zsh`** — `compinit` + completion config. Requires the complete FPATH from `03_plugins.zsh`.
5. **`05_keybindings.zsh`** — Key bindings. Requires the completion system.
6. **`06_lazy-loading.zsh`** — Generic `lazy_load`/`group_lazy_load` helpers. Node/Python/Java version management is handled by `mise`, not lazy-loaded here anymore.
7. **`10_aliases.zsh`** — Aliases and shell functions. Requires tools on PATH.
8. **`99_integrations.zsh`** — mise, fzf, zoxide, direnv, p10k. Runs last.

### Platform layers

Each module above loads in up to three layers, interleaved: shared (this directory), OS family (`linux/`, skipped on macOS), and distro (`macos/` or `ubuntu/`). A platform file overrides or extends its shared counterpart — e.g. `macos/10_aliases.zsh` adds `refreshbar` and the kitty `ssh` alias; `linux/10_aliases.zsh` adds the `fd`→`fdfind`/`bat`→`batcat` shims.

## Usage

### Main commands

```bash
aliases         # List all available aliases
benchmarkzsh    # Benchmark shell startup (10 runs)
updateplugins   # Regenerate the antidote plugin cache
editzsh         # Open ~/.zshrc in $EDITOR
refreshzsh      # exec zsh (full restart)
reloadzsh       # source ~/.zshrc (reload in place)
mkcd <dir>      # mkdir + cd
extract <file>  # Universal archive extractor
y               # Launch yazi; cd's the shell to wherever you exited it
envrc-init      # Scaffold .envrc from the direnv layout helpers
```

### Kitty integration (macOS only)

```bash
kitty-help      # Print all kitty keybindings

ksave <name>    # Save current kitty session
kload <name>    # Load a saved session
ksplit          # Intelligent split based on window size
knotify <cmd>   # Monitor a command and notify on completion
ktheme          # Switch kitty theme based on directory
```

### Tool/version management

Node, Python, Go, Java, and the `pypi:`-backed CLI tools (pre-commit, poetry, commitizen) are managed by `mise`, configured once in `mise/config.toml` — not by anything in this directory:

```bash
mise install                  # install all tools from config
mise use node@20              # switch version in current project
mise exec -- node script.js   # run with the mise-managed runtime
```

See the top-level `CLAUDE.md` "Version Management (mise)" section for the full command list.

## Customization

### Adding a new module

1. Create a new `NN_name.zsh` file here (shared) and/or under `macos/`, `linux/`, `ubuntu/` as needed — the number controls load order relative to the existing modules.
2. Guard any tool-specific logic in shared modules with `command -v <tool>` so it degrades gracefully on a machine without that tool.
3. Re-run the installer (`dot install` / `dot status --fix`) so the new file gets symlinked into `~/.config/zsh/`.

### Custom, untracked configuration

Create `~/.zshrc_custom` for personal overrides you don't want tracked in version control; `.zlogin` sources it if present.

## Troubleshooting

### Startup is slow
```bash
benchmarkzsh
# Uncomment the zprof lines in ~/.zshrc, then refreshzsh, and check the
# profiling output at the bottom of shell startup.
```

### Plugins not loading
```bash
updateplugins && exec zsh
```

### A module seems to have broken
```bash
# Modules live under ~/.config/zsh/ (shared) and ~/.config/zsh/{macos,linux,ubuntu}/
ls -la ~/.config/zsh/

# Source one module directly to see its errors in isolation
source ~/.config/zsh/01_options.zsh
```

### A modern-CLI alias isn't working
```bash
which eza bat rg fd zoxide dust xh jaq btop
# Install whatever's missing, e.g.:
brew bundle --file brew/Brewfile.devtools
refreshzsh
```

See the top-level `CLAUDE.md` troubleshooting table for more (symlink repair, `no_clobber` redirect errors, etc).
