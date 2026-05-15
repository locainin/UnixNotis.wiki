# Paths and Files

This page summarizes the paths UnixNotis uses at runtime.

## Configuration

- Config: `$XDG_CONFIG_HOME/unixnotis/config.toml`
- Fallback: `$HOME/.config/unixnotis/config.toml`

## Theme CSS

- `$XDG_CONFIG_HOME/unixnotis/base.css` (fallback: `$HOME/.config/unixnotis/base.css`)
- `$XDG_CONFIG_HOME/unixnotis/panel.css` (fallback: `$HOME/.config/unixnotis/panel.css`)
- `$XDG_CONFIG_HOME/unixnotis/popup.css` (fallback: `$HOME/.config/unixnotis/popup.css`)
- `$XDG_CONFIG_HOME/unixnotis/widgets.css` (fallback: `$HOME/.config/unixnotis/widgets.css`)
- `$XDG_CONFIG_HOME/unixnotis/media.css` (fallback: `$HOME/.config/unixnotis/media.css`)

## Widget scripts

Widget scripts live under:

```sh
${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/
```

Shell-free config commands can reference those files with relative paths:

```toml
[[widgets.toggles]]
kind = "vpn"
label = "VPN"
state_cmd = "scripts/vpn-state"
on_cmd = "scripts/vpn-on"
off_cmd = "scripts/vpn-off"
watch_cmd = "scripts/vpn-watch"
```

That keeps custom widget logic in normal executable files instead of long inline shell strings.
Scripts can be edited, versioned, and tested directly from a terminal.

Relative script resolution applies to simple path-like command programs. Commands that use pipes,
redirects, variables, or other shell syntax run through `sh -c`, so those should include the config
directory explicitly, for example:

```toml
cmd = "sh -c '${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/disk-usage | awk \"{ print $1 }\"'"
```

Common script roles:
- `state_cmd`: exits `0` for active, non-zero for inactive.
- `on_cmd`: enables the state.
- `off_cmd`: disables the state.
- `toggle_cmd`: performs one action on every click.
- `watch_cmd`: stays running and prints output when the widget should refresh.
- stat `cmd`: prints a short value.
- card `cmd`: prints one or more lines for the card body.

The shipped default config uses the same pattern for the Night toggle:

```toml
[[widgets.toggles]]
kind = "night"
label = "Night"
state_cmd = "scripts/unixnotis-blue-light-state"
on_cmd = "scripts/unixnotis-blue-light-on"
off_cmd = "scripts/unixnotis-blue-light-off"
```

Bundled Night files:
- `unixnotis-blue-light-lib`
- `unixnotis-blue-light-state`
- `unixnotis-blue-light-on`
- `unixnotis-blue-light-off`

Startup creates missing bundled helper scripts when the default config references them. Existing
edited scripts are preserved during normal startup, with execute permissions restored if needed.
Installer reset rewrites bundled helper scripts as part of resetting the default config files.

## Shareable presets

- Preset bundles are user-created `.unixnotis` files
- They can be stored anywhere, not only under the config root
- Typical usage:
  - `noticenterctl preset export my-theme.unixnotis`
  - `noticenterctl preset inspect my-theme.unixnotis`
  - `noticenterctl preset import my-theme.unixnotis`
- `preset import` may create dated `Backup-*` directories under the config root when local files are overwritten

## Installer settings

- Installer config: `$XDG_CONFIG_HOME/unixnotis/installer.toml`
  - Fallback: `$HOME/.config/unixnotis/installer.toml`
  - Controls backup retention for reset/restore.
  - Default:
    - `[backups] keep = 3`

## Backups (reset/restore)

- Backups live under: `$XDG_CONFIG_HOME/unixnotis/Backup-YYYY-MM-DD`
- Fallback: `$HOME/.config/unixnotis/Backup-YYYY-MM-DD`
- Multiple resets on the same day add a numeric suffix:
  - `Backup-YYYY-MM-DD-001`, `Backup-YYYY-MM-DD-002`, ...
- Old backups are pruned to the configured keep count.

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
- Fallback: `$HOME/.config/systemd/user/`
