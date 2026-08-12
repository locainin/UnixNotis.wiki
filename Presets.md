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

Presets are portable snapshots, not runtime theme switches. Normal preset export selects
`config.toml`, the active CSS files, referenced assets, and required command/script dependencies;
it does not include `theme.toml` as a runtime or export requirement. A local `theme.toml` remains
compatibility metadata for theme-directory workflows only. Bundles created before the active theme
and timeout contracts should be inspected and re-exported with the target `noticenterctl`.

## Commands

```sh
noticenterctl preset export name.unixnotis
noticenterctl preset inspect name.unixnotis
noticenterctl preset import name.unixnotis
noticenterctl preset reset-config --yes
```

If the file name is missing the `.unixnotis` extension, `noticenterctl` prompts
to append it in interactive shells.

Bundle layout:
- `manifest.toml` at the archive root
- payload files under `payload/`

The manifest stores the format version, bundle name, export time, `noticenterctl` version, asset
and script flags, and an exact file list with sizes. Current preset format version: `1`.

Bundle reading is bounded before payloads are allocated:

- compressed input: 96 MiB maximum
- total decompressed archive stream: 80 MiB maximum
- payload: 512 files, 16 MiB per file, and 64 MiB combined
- manifest: 1 MiB maximum
- raw tar records: 2,048 maximum
- one PAX or GNU extension-metadata body: 1 MiB maximum

The raw tar preflight sees extension records that the tar library normally consumes internally.
Payload limits use the effective entry size after a PAX `size` override, so a small raw header or a
highly compressed metadata record cannot bypass the decompressed-input policy. `preset inspect` and
`preset import` use this same reader.

## Re-export after an upgrade

Re-export every bundle that is distributed with a setup or published on the wiki:

```sh
noticenterctl preset inspect old.unixnotis
noticenterctl preset import old.unixnotis --dry-run
# Review commands, scripts, CSS paths, and asset references, then export from the live setup
noticenterctl preset export current.unixnotis --force
```

This refreshes the manifest, current config defaults, active `media.css` wiring, avatar setting,
artwork policy, and bounded dependency closure. Do not edit the tar stream by hand or publish a
bundle that still points at a local `unixnotis-stock` directory.

## Export

`preset export` resolves the active UnixNotis configuration and writes one shareable
bundle file.

```sh
noticenterctl preset export name.unixnotis
```

### What export includes

- `config.toml`
- active theme files from `[theme]`
- local files referenced by `url(...)` or quoted `@import` in an active theme file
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

An exported config may omit optional fields whose values are schema defaults. Behavior-sensitive fields
should be explicit in a distributed preset. Load, inspect, and re-export a bundle with the target CLI
before publishing it so defaults do not change its meaning across releases.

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
- escaped or otherwise ambiguous CSS URL and import syntax that cannot be classified safely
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

Rewritten `file:` URLs are serialized as portable URL references rather than display paths. Spaces,
percent signs, fragments, quotes, and CSS delimiters remain percent-encoded, and the runtime loader
preserves that encoding exactly once when it creates the final local file URI.

CSS dependency discovery is bounded. Each stylesheet may contain at most 4,096 `url(...)`
references and 4,096 `@import` references; the combined selected dependency list is capped
separately. Escaped CSS references are not guessed because escapes can hide path separators or
schemes; they require explicit review. Import keywords are matched case-insensitively, while
URL-like text inside comments, quoted property strings, and longer identifiers is ignored.
Unterminated `url(...)` syntax is rejected rather than allowing the remainder of the stylesheet to
escape inspection.

Any valid absolute non-`file:` URI scheme is treated as external. This includes less common schemes
such as `ftp:`, `ipfs:`, and application-specific schemes instead of misclassifying them as relative
filesystem paths.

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

This flag approves importing executable configuration content. Import never runs those commands.
They can run later only when the installed configuration is used normally.

External CSS dependencies use a separate policy. Ordinary import rejects host-local, outside-root,
and remote references. A trusted interactive import can request the expert override:

```sh
noticenterctl preset import name.unixnotis --allow-external-css
```

The command still lists every external reference and asks for confirmation. The flag does not
silently approve those dependencies in automation.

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

Preset import backups use a date-only name, separate from the timestamped reset backups:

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

- compressed, decompressed, entry-count, extension-metadata, per-file, and total-payload limits
- archive path traversal
- duplicate payload entries
- payload file/ancestor conflicts such as `config.toml` and `config.toml/child`
- missing `config.toml`
- symlink escape paths
- symlink ancestors in the target config root
- regular files used as parent-directory components
- theme paths outside the config root
- command paths outside the config root
- path-bearing environment assignments whose real list semantics resolve outside the config root
- CSS images that are missing from the bundle, executable, unsupported, oversized, malformed, or
  outside the config root
- ambiguous escaped CSS URL payloads and imported stylesheets that are missing, non-UTF-8, or not
  named with a `.css` extension
- widget `icon_asset` references that are absolute, remote, parent-traversing, or unsupported file
  types
- SVG icon assets that embed or reference secondary images
- special permission bits in bundle payload files
- absolute or parent-traversing `--except` paths

Imported relative and `data:` images are decoded through bounded PNG, JPEG, WebP, or SVG handling
before GTK sees them. Validated pixels are serialized as content-addressed PNG files under
`assets/.validated-css/`, and the stylesheet is rewritten to that portable URL path. File count,
encoded bytes, dimensions, pixel count, generated bytes, and rewritten stylesheet size remain
bounded by the preset and image policies.

Bundled CSS that still points outside the UnixNotis config root, uses a host-local `file:` URL, or
uses a remote scheme is rejected by default. An interactive rerun with `--allow-external-css`
lists the concrete references and asks whether to continue. Non-interactive runs remain
fail-closed even when the flag is present.

Path-bearing command environment values are checked with the semantics of their consumers rather
than one generic separator. For example, `LD_PRELOAD` accepts whitespace and colon separators,
`LD_LIBRARY_PATH` accepts colon and semicolon separators, list variables such as `PATH`,
`PYTHONPATH`, and `LD_AUDIT` use colons, and `PYTHONHOME` accepts either one root or a
`prefix:exec_prefix` pair. Each resulting path must stay inside the config root. Empty list entries
resolve to that same working directory, loader tokens such as `$ORIGIN`, `$LIB`, and `$PLATFORM`
are rejected, and ambiguous or empty `PYTHONHOME` pairs fail closed.

This matches runtime behavior: direct, asynchronous, and shell-backed widget commands all start in
the active config directory. Relative config-local command paths therefore mean the same thing
during import validation and later execution.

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
- `Inspect executable content now?` opens a trusted fixed `less` command without invoking a shell
- the pager runs with secure mode, no history, fixed arguments, and pager startup hooks removed
- `$PAGER` is ignored; when trusted `less` is unavailable, review falls back to stderr
- the review includes every recognized runtime command and every bundled file whenever executable
  content is present; plain data files are included because an interpreter or loader can consume them
- commands and UTF-8 file bodies are shown completely up to 64 KiB per item; file mode, byte length,
  and BLAKE3 metadata are shown as well
- terminal controls, bidirectional controls, newlines, tabs, carriage returns, and backslashes are
  rendered visibly instead of being allowed to alter the review display
- rendered review output is capped at 8 MiB. Oversized commands, opaque or oversized files, and
  aggregate overflow produce metadata or a summary, mark the review incomplete, and stop before the
  final approval prompt
- leaving the pager does not approve anything; import separately asks `Import this preset anyway?`

Non-interactive runs fail closed unless `--allow-exec` is passed. An incomplete interactive review
also fails closed; independently inspect the bundle, then rerun with `--allow-exec` only when its
contents are trusted.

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
