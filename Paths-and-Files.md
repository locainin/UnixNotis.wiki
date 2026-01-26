# Paths and Files

This page summarizes the paths UnixNotis uses at runtime.

## Configuration

- Config: `$XDG_CONFIG_HOME/unixnotis/config.toml`
- Fallback: `$HOME/.config/unixnotis/config.toml`

## Theme CSS

- `$XDG_CONFIG_HOME/unixnotis/base.css`
- `$XDG_CONFIG_HOME/unixnotis/panel.css`
- `$XDG_CONFIG_HOME/unixnotis/popup.css`
- `$XDG_CONFIG_HOME/unixnotis/widgets.css`

## State

- `$XDG_STATE_HOME/unixnotis/state.json`
- Fallback: `$HOME/.local/state/unixnotis/state.json`

## Binaries (installer)

- `$HOME/.local/bin/unixnotis-daemon`
- `$HOME/.local/bin/unixnotis-center`
- `$HOME/.local/bin/unixnotis-popups`
- `$HOME/.local/bin/noticenterctl`

## Systemd user unit

The installer manages the user service. Unit files are stored under:
- `$XDG_CONFIG_HOME/systemd/user/`

