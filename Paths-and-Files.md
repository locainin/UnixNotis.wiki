# Paths and Files

This page summarizes the paths UnixNotis uses at runtime.

## Configuration

- Config: `$XDG_CONFIG_HOME/unixnotis/config.toml`
- Fallback: `$HOME/.config/unixnotis/config.toml`
- Custom daemon config: `unixnotis-daemon --config "$HOME/.config/unixnotis-alt/config.toml"`
- Child config propagation: `UNIXNOTIS_CONFIG_PATH`

If `XDG_CONFIG_HOME` is unset, empty, or relative, UnixNotis falls back to `$HOME/.config`.
Leading `~` is expanded in config paths that support it, such as sound file paths.

## Theme CSS

- `$XDG_CONFIG_HOME/unixnotis/base.css` (fallback: `$HOME/.config/unixnotis/base.css`)
- `$XDG_CONFIG_HOME/unixnotis/panel.css` (fallback: `$HOME/.config/unixnotis/panel.css`)
- `$XDG_CONFIG_HOME/unixnotis/popup.css` (fallback: `$HOME/.config/unixnotis/popup.css`)
- `$XDG_CONFIG_HOME/unixnotis/widgets.css` (fallback: `$HOME/.config/unixnotis/widgets.css`)
- `$XDG_CONFIG_HOME/unixnotis/media.css` (fallback: `$HOME/.config/unixnotis/media.css`)

The installer provisions missing active CSS files and preserves existing regular files. The live
watcher follows the configured paths, including contained custom subdirectories and existing
external regular files. A missing or unsafe external file is not created and uses the embedded
fallback instead.

Legacy notes:
- `[theme].style_css` is accepted as an alias for `[theme].base_css`.
- UnixNotis does not automatically migrate a standalone legacy `style.css`; copy wanted rules into
  the configured `base_css` file.

## Widget assets

Widget `icon_asset` files should live under:

```sh
${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/assets/
```

Example:

```toml
[[widgets.stats]]
kind = "ram"
label = "RAM"
icon = "drive-harddisk-symbolic"
icon_asset = "assets/ram.svg"
cmd = "builtin:memory"
```

Widget asset paths are config-root-relative. Absolute paths, parent traversal, `file://` paths, and
remote URLs are rejected. SVG, PNG, WebP, JPG, and JPEG files are accepted when they are regular,
non-executable files no larger than 2 MiB.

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

## Service-manager environment

Session environment files are owned by the selected service manager rather than by the UnixNotis
theme directory. Their exact location depends on the backend:

- systemd user manager: imported user-manager environment, inspect with
  `systemctl --user show-environment`;
- dinit: environment is attached to the generated user service and its boot enablement;
- runit: files under the managed service directory selected by `UNIXNOTIS_RUNIT_SERVICE_DIR`,
  `SVDIR`, or `$HOME/.config/service`;
- s6-rc: files under the configured `UNIXNOTIS_S6_DATA_DIR` and live root selected by
  `UNIXNOTIS_S6RC_LIVE_DIR`.

Use `noticenterctl sync-session-environment` to write the current compositor values. Do not copy
these files into `config.toml`; see [Service Managers and Session Environment](Service-Managers-and-Session-Environment).

## Reset and exported stock themes

Use `noticenterctl preset reset-config --yes` for an unattended transactional reset. It backs up
existing files at the fixed stock targets `config.toml`, the five standard CSS files, and the four
`scripts/unixnotis-blue-light-*` helpers before replacement. It does not reset CSS files at custom
`[theme]` paths, remove `theme.toml`, or remove custom assets and exported directories. The installer
restore flow restores files present in the selected snapshot to validated contained paths and
reapplies mode `0755` to helper scripts; unsafe or missing entries are skipped with warnings.

Older setups may contain `unixnotis-stock`, `stock-theme`, or `stock-theme-v2`. These are ordinary
export directories, not runtime modes. Check active `[theme]` paths and run `noticenterctl css-check`
before removing one. `noticenterctl theme export-stock` creates a fresh editable export and refuses
to overwrite an existing destination.

## Backups (reset/restore)

- Backups live under: `$XDG_CONFIG_HOME/unixnotis/Backup-YYYY-MM-DD-HHMMSS[-NNN]`
- Fallback: `$HOME/.config/unixnotis/Backup-YYYY-MM-DD-HHMMSS[-NNN]`
- The optional `-NNN` suffix is added only when backups collide in the same second. Examples:
  - `Backup-YYYY-MM-DD-HHMMSS-001`, `Backup-YYYY-MM-DD-HHMMSS-002`, ...
- Old backups are pruned to the configured keep count.

## State

- `$XDG_STATE_HOME/unixnotis/state.json`
- Fallback: `$HOME/.local/state/unixnotis/state.json`

This file stores persisted DND state and an optional absolute expiration timestamp. Writes use a
temp file and rename so partially written state does not replace the last good value. Future timed
DND resumes after restart; an elapsed deadline is cleared during startup.

## Binaries (installer)

- `$HOME/.local/bin/unixnotis-daemon`
- `$HOME/.local/bin/unixnotis-center`
- `$HOME/.local/bin/unixnotis-popups`
- `$HOME/.local/bin/noticenterctl`
- `$HOME/.local/bin/unixnotis-svg-renderer`

## Release archives

Downloaded release archives keep this layout:

```text
unixnotis-installer
unixnotis-release.json
bin/
  unixnotis-daemon
  unixnotis-center
  unixnotis-popups
  noticenterctl
  unixnotis-svg-renderer
```

`unixnotis-release.json` declares the bundled runtime binary names. The installer refuses to treat
a directory as a release archive unless the manifest exists, the `bin/` directory exists, and every
declared binary is present as a regular file.

`UNIXNOTIS_RELEASE_ROOT` can point the installer at an unpacked release archive for manual testing.
It is checked before `UNIXNOTIS_REPO_ROOT`.

## Shell startup files

The installer may add a managed PATH block to:

- `$HOME/.zshrc` when the current shell is zsh
- `$HOME/.bashrc` when the current shell is bash
- `$HOME/.profile` as the fallback file

Managed block:

```sh
# unixnotis-installer path entry
export PATH="$HOME/.local/bin:$PATH"
```

The installer detects the marker or an existing PATH entry before writing, so repeated runs should
not duplicate this block.

## Build acceleration files

When enabled after install, build acceleration writes repository-local files:

- `.cargo/config.toml`
- `.cargo/unixnotis-rustc-wrapper.sh`

These files live in the source tree, not in the user config directory. Delete both files to disable
the local build wrapper.

## Service manager artifacts

The installer manages one selected user-service backend at a time. `systemd --user` is
the default.

### systemd

- Unit directory: `$XDG_CONFIG_HOME/systemd/user/`
- Fallback: `$HOME/.config/systemd/user/`
- Unit file: `unixnotis-daemon.service`

### dinit

- Service directory: `$XDG_CONFIG_HOME/dinit.d/`
- Fallback: `$HOME/.config/dinit.d/`
- Service file: `unixnotis-daemon`
- Enablement link: `boot.d/unixnotis-daemon`

### runit

Root selection order:

1. `UNIXNOTIS_RUNIT_SERVICE_DIR`
2. `SVDIR`
3. `$HOME/.config/service`

Service directory:

```sh
$RUNIT_ROOT/unixnotis-daemon/
```

The directory contains a generated `run` script and a `.unixnotis-managed` marker. The marker
is required before UnixNotis will recursively remove the service directory on uninstall.

Uninstall removes runtime binaries, owned service artifacts, managed startup blocks, and persisted
DND state. `$XDG_CONFIG_HOME/unixnotis` remains in place because themes, scripts, assets, presets,
and backups are user data rather than disposable runtime artifacts.
Managed Hyprland cleanup supports dotfile symlinks only when the canonical target is a regular file
inside `$HOME`; the link itself is preserved.

### s6

Data/source root selection:

1. `UNIXNOTIS_S6_DATA_DIR`
2. `$HOME/.local/share/s6`

Live root selection:

1. `UNIXNOTIS_S6RC_LIVE_DIR`
2. `/run/$USER/s6-rc` when it exists
3. `/tmp/$USER/s6-rc` when it exists
4. `$S6_DATA_ROOT/rc/live` when it exists

UnixNotis writes local s6-rc source under the data root, compiles a local database, and updates
the live user database when the service artifacts change.

## Hyprland bootstrap

Install updates the active Hyprland startup file when it exists:

- Preferred Lua config: `$XDG_CONFIG_HOME/hypr/hyprland.lua`
- Lua fallback: `$HOME/.config/hypr/hyprland.lua`
- Legacy config: `$XDG_CONFIG_HOME/hypr/hyprland.conf`
- Legacy fallback: `$HOME/.config/hypr/hyprland.conf`

If both Lua and legacy configs exist, UnixNotis targets `hyprland.lua`. Uninstall scans both
formats and removes only the managed UnixNotis block.

## Installer environment overrides

- `UNIXNOTIS_SERVICE_MANAGER`: selects `systemd`, `dinit`, `runit`, or `s6`.
- `UNIXNOTIS_REPO_ROOT`: source tree root for installer runs launched outside the repo.
- `UNIXNOTIS_RUNIT_SERVICE_DIR`: explicit runit service root.
- `UNIXNOTIS_S6_DATA_DIR`: explicit s6 data/source root.
- `UNIXNOTIS_S6RC_LIVE_DIR`: explicit s6 live root.

## Sound files

Configured sound paths resolve as follows:

- absolute paths are used as-is
- leading `~` expands to `$HOME`
- relative `default_file` and `default_dir` values resolve from the UnixNotis config directory

Supported audio file extensions:
- `wav`
- `ogg`
- `oga`
- `mp3`
- `flac`
- `m4a`
- `aac`
