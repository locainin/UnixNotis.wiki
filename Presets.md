# Presets

UnixNotis presets let one machine export its active configuration into a single
`.unixnotis` bundle, inspect that bundle, and import it on another machine.

This is the easiest way to share an active setup with:

- `config.toml`
- theme CSS files
- locally referenced assets and icons
- locally referenced scripts

The preset flow lives in `noticenterctl`, so it does not depend on D-Bus or a
running daemon.

## Commands

```sh
noticenterctl preset export name.unixnotis
noticenterctl preset inspect name.unixnotis
noticenterctl preset import name.unixnotis
```

If the file name is missing the `.unixnotis` extension, `noticenterctl` prompts
to append it in interactive shells.

Bundle layout:
- `manifest.toml` at the archive root
- payload files under `payload/`

The manifest stores the format version, bundle name, export time, `noticenterctl` version, asset
and script flags, and an exact file list with sizes. Current preset format version: `1`.

## Export

`preset export` resolves the active UnixNotis configuration and writes one shareable
bundle file.

```sh
noticenterctl preset export name.unixnotis
```

### What export includes

- `config.toml`
- active theme files from `[theme]`
- local files referenced by `url(...)` in an active theme file
- local `icon_asset` files referenced by `config.toml`
- local scripts or executables referenced by configured widget commands
- config-local shell helpers reached through direct `.` or `source` statements

### What export skips

- unrelated directories and files, including copied repositories and videos
- unused assets, icons, and scripts
- version-control metadata and backup trees
- referenced symlinks and non-regular files
- files excluded with `--except`

Export uses this dependency closure deliberately. Keeping a wiki checkout, recording, download,
or unrelated project under the config directory does not make that content part of a preset.

### Shell dependency discovery

Shell command entries are scanned only when their shebang selects a recognized shell. UTF-8
Python, Ruby, JavaScript, and other executable entries are bundled without interpreting their text
as shell syntax. A helper reached through a real shell `.` or `source` statement is scanned
recursively even when that helper has no shebang.

Portable local dependencies should be resolved from the script directory:

```sh
script_dir="$(CDPATH='' cd -- "$(dirname -- "$0")" && pwd)"
. "$script_dir/lib/common.sh"
. "$script_dir/../shared/format.sh"
```

Lexical `..` components are accepted only when the normalized result remains inside the UnixNotis
config root. Paths that escape the root are rejected. Bare or working-directory-relative operands
such as `. common.sh` and `. ./lib/common.sh` are also rejected because their result depends on the
runtime shell state. Absolute system sources and dynamically expanded source operands remain
destination runtime dependencies and are not copied into the preset.

Dependency scanning is fail-closed. A shell entry or sourced helper larger than 1 MiB, an unreadable
helper, a missing helper, or non-UTF-8 shell input stops export. This is stricter than the normal
preset payload limit because a bundle is not reported as self-contained when dependency discovery
cannot be completed. Files are read through contained descriptor-relative operations so validation,
dependency parsing, and archive capture refer to the same config-root file data.

### Export examples

Export the current setup:

```sh
noticenterctl preset export my-theme.unixnotis
```

Export while skipping optional files selected by the dependency closure:

```sh
noticenterctl preset export my-theme.unixnotis \
  --except installer.toml \
  --except assets/preview.png
```

Overwrite an existing bundle:

```sh
noticenterctl preset export my-theme.unixnotis --force
```

### Export warnings and prompts

Export does more than just pack files.

It checks for:

- theme paths outside the UnixNotis config root
- explicit command paths outside the UnixNotis config root
- host-specific command paths such as `$HOME/.config/unixnotis/scripts/foo`
- CSS asset references that point outside the UnixNotis config root
- host-specific paths inside bundled script text
- remote CSS asset URLs

If export finds a host-specific command path that still lives under the config
root, it offers to rewrite the bundled `config.toml` to a config-root-relative
path such as:

```txt
$HOME/.config/unixnotis/scripts/unixnotis-thermal-stat
```

to:

```txt
scripts/unixnotis-thermal-stat
```

This rewrite is applied to the exported bundle only. The live local config is
not modified.

If export finds host-specific CSS asset references that point back inside the UnixNotis config
root, it offers to rewrite them relative to the stylesheet in the bundled copy. If export finds
CSS asset references outside the config root or remote URLs, it prints the offending CSS file and
asset reference and asks whether export should continue. Non-interactive runs fail closed instead
of silently continuing.

Bundled UTF-8 files under `scripts/` are also scanned for host-local config-root paths and
`file://` references. When confirmed, those references are rewritten in the exported copy to:

```sh
${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis
```

Binary or non-UTF-8 script helpers are left untouched instead of being rewritten.

## Inspect

`preset inspect` reads a bundle without writing anything.

```sh
noticenterctl preset inspect name.unixnotis
```

Inspect prints:

- bundle name
- format version
- export timestamp
- tool version
- file count
- whether assets are present
- whether scripts are present
- command references from bundled `config.toml`
- command path warnings
- host-specific command path warnings
- full bundled file list

This is the safest first step before import.

## Panel layout preset example

Presets can carry the new panel ordering fields directly in bundled `config.toml`. This example
places the notification feed first, moves controls below it, and puts the close button inside the
action row:

```toml
[panel]
section_order = ["notifications", "widgets"]
widget_order = ["toggles", "sliders", "media", "stats", "cards"]
action_order = ["search", "widgets", "dnd", "clear", "close"]
clear_button_placement = "notification-header"
notification_metadata_visible = true
notification_thumbnails_visible = true
footer_label = "synced from desktop"

[panel.close_action]
label = "Close"
icon = "window-close-symbolic"
tooltip = "Close panel"
icon_only = true
```

To keep close outside the action row, leave `close` out of `action_order`:

```toml
[panel]
section_order = ["notifications", "widgets"]
action_order = ["search", "widgets", "dnd", "clear"]
```

When exporting this setup, the layout fields are stored in the preset bundle with the rest of
`config.toml`:

```sh
noticenterctl preset export controls-below-feed.unixnotis
```

## Import

`preset import` validates the bundle, builds a write plan, applies the files,
backs up overwritten files, and then runs `css-check`.

```sh
noticenterctl preset import name.unixnotis
```

Trusted automation can skip the interactive executable-content review:

```sh
noticenterctl preset import name.unixnotis --allow-exec
```

### Import examples

Import normally:

```sh
noticenterctl preset import name.unixnotis
```

Preview the write plan without touching files:

```sh
noticenterctl preset import name.unixnotis --dry-run
```

`--dry-run` never writes imported files, backup files, or directories.

Keep the local `config.toml` and only import the other files:

```sh
noticenterctl preset import name.unixnotis --except config.toml
```

Keep a local stylesheet:

```sh
noticenterctl preset import name.unixnotis --except widgets.css
```

Keep one local asset:

```sh
noticenterctl preset import name.unixnotis --except assets/bg.png
```

### Import backup behavior

If import overwrites local files, UnixNotis creates a dated backup directory
under the config root first.

Backup names use the same format as reset/restore:

- `Backup-YYYY-MM-DD`
- `Backup-YYYY-MM-DD-001`
- `Backup-YYYY-MM-DD-002`

If config validation fails after the files are staged, import rolls the staged files back to the
pre-import state. This includes invalid imported `config.toml`, invalid imported theme paths,
invalid imported command paths, and invalid local `config.toml` paths kept with
`--except config.toml`.

If backup creation or backup file writing fails, import rolls the live files back and removes the
partial backup snapshot before returning the error.

### Import CSS-check policy

After import files are committed and backup handling is complete, `noticenterctl` runs
`css-check` against the imported setup.

If `css-check` fails at this point, the import is **not** rolled back. The command exits with an
error that says the preset import completed but CSS-check failed. Treat that nonzero exit as
“the files changed, and the new CSS needs attention,” not as “nothing changed.”

### Import validation

Import blocks bundles that try to escape the UnixNotis config root.

Checks include:

- archive path traversal
- duplicate payload entries
- missing `config.toml`
- symlink escape paths
- symlink ancestors in the target config root
- theme paths outside the config root
- command paths outside the config root
- widget `icon_asset` references that are absolute, remote, parent-traversing, or unsupported file
  types
- special permission bits in bundle payload files
- absolute or parent-traversing `--except` paths

Import also warns before writing if bundled CSS points to assets outside the
UnixNotis config root or uses remote URLs. Interactive runs can confirm and
continue. Non-interactive runs fail instead.

Missing optional widget icon assets do not block import. The panel logs a warning at runtime and
falls back to the normal `icon` theme name. Dangerous references are still rejected before any
files are written.

If the bundle contains executable content, import now stops before any write and
shows a trust review flow.

Executable content means:

- command-bearing config fields such as `cmd`, `command`, `get_cmd`, `set_cmd`, `toggle_cmd`,
  `watch_cmd`, `state_cmd`, `on_cmd`, and `off_cmd`
- bundled files under `scripts/`
- bundled files with execute bits set

Interactive shells get a two-step review:

- import warns that the preset contains executable commands or bundled scripts
- `Inspect executable content now?` opens a pager using `$PAGER` or `less`
- the review page shows each runnable config slot and the bundled script text when it is UTF-8
- after the pager closes, import asks `Import this preset anyway?`

Non-interactive runs fail closed unless `--allow-exec` is passed.

After a real import finishes, `noticenterctl` runs:

```sh
noticenterctl css-check
```

That makes broken shared themes visible immediately instead of waiting until the
panel or popups are opened later.

Import writes are staged. If post-import config validation fails, UnixNotis rolls back the files it
just wrote. Backups are finalized only after the staged import is ready to commit.

## Path rules for `--except`

`--except` paths are always relative to the UnixNotis config root.

Good examples:

- `config.toml`
- `installer.toml`
- `base.css`
- `assets/bg.png`
- `scripts/fetch.sh`

Do not use shell-expanded or absolute paths here.

## Portability notes

Presets are most portable when:

- theme paths stay under the UnixNotis config root
- scripts live under `scripts/`
- assets live under `assets/`
- widget `icon_asset` values use paths such as `assets/ram.svg`
- command paths are config-root-relative instead of host-local absolute paths

Absolute command paths outside the config root are rejected.

Absolute command paths inside the config root are treated as host-specific and
export offers to rewrite them into portable config-root-relative paths.

## Recommended workflow

Share a setup:

```sh
noticenterctl preset export name.unixnotis
```

Inspect a shared setup before import:

```sh
noticenterctl preset inspect name.unixnotis
```

Preview the import plan:

```sh
noticenterctl preset import name.unixnotis --dry-run
```

Then do the real import:

```sh
noticenterctl preset import name.unixnotis
```

For shared presets that include scripts or command widgets, inspect first and
only use `--allow-exec` in trusted automation:

```sh
noticenterctl preset inspect name.unixnotis
noticenterctl preset import name.unixnotis
```
