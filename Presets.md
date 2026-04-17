# Presets

UnixNotis presets let one machine export its current config tree into a single
`.unixnotis` bundle, inspect that bundle, and import it on another machine.

This is the easiest way to share a full setup with:

- `config.toml`
- theme CSS files
- `assets/`
- `scripts/`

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

## Export

`preset export` reads the active UnixNotis config tree and writes one shareable
bundle file.

```sh
noticenterctl preset export name.unixnotis
```

### What export includes

- `config.toml`
- active theme files from `[theme]`
- `assets/` when present
- `scripts/` when present
- other regular files under the UnixNotis config root that are not filtered out

### What export skips

- `Backup-*` directories
- symlinks
- non-regular files
- files excluded with `--except`

### Export examples

Export the current setup:

```sh
noticenterctl preset export my-theme.unixnotis
```

Export while skipping installer settings and one image:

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
- host-specific command paths such as `/home/<user>/.config/unixnotis/scripts/foo`
- CSS asset references that point outside the UnixNotis config root

If export finds a host-specific command path that still lives under the config
root, it offers to rewrite the bundled `config.toml` to a config-root-relative
path such as:

```txt
/home/alice/.config/unixnotis/scripts/unixnotis-thermal-stat
```

to:

```txt
scripts/unixnotis-thermal-stat
```

This rewrite is applied to the exported bundle only. The live local config is
not modified.

If export finds CSS asset references outside the config root, it prints the
offending CSS file and asset reference and asks whether export should continue.
Non-interactive runs fail closed instead of silently continuing.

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

### Import validation

Import blocks bundles that try to escape the UnixNotis config root.

Checks include:

- archive path traversal
- duplicate payload entries
- symlink escape paths
- theme paths outside the config root
- command paths outside the config root
- special permission bits in bundle payload files

Import also warns before writing if bundled CSS points to assets outside the
UnixNotis config root or uses remote URLs. Interactive runs can confirm and
continue. Non-interactive runs fail instead.

If the bundle contains executable content, import now stops before any write and
shows a trust review flow.

Executable content means:

- command-bearing config fields such as `cmd`, `command`, `get_cmd`, `set_cmd`, `watch_cmd`, and related toggle/state command fields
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
