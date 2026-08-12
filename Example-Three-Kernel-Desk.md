# Example Three (Kernel Desk)

![Example Three](images/ExampleThree.png)

This example is shared as a preset bundle. Inspect it before import, import it into a disposable
configuration, edit the resulting files and scripts, validate them, and export a new bundle when
sharing a remix. The bundle includes the configuration and active theme paths used by the preview.

## Download

Download the preset bundle from this wiki repo:

- [kernel-desk.unixnotis](presets/kernel-desk.unixnotis)

## Import

Import it with:

```sh
noticenterctl preset import kernel-desk.unixnotis --allow-exec
```

If the file is somewhere else, pass the full path to it instead.

## Inspect First

To see what is inside the bundle before importing:

```sh
noticenterctl preset inspect kernel-desk.unixnotis
```

Use inspect first because this preset includes bundled scripts and command-backed
stats/cards. `--allow-exec` should only be used after the bundle contents are trusted.

## Keep Local Files

If part of the current setup should stay untouched, use `--except` during import.

Examples:

```sh
noticenterctl preset import kernel-desk.unixnotis --allow-exec --except base.css
noticenterctl preset import kernel-desk.unixnotis --allow-exec --except widgets.css
noticenterctl preset import kernel-desk.unixnotis --allow-exec --except scripts
```

## What to Study

- Information hierarchy before decoration: six compact stats feed into enabled Kernel Pulse and
  Toolchain cards, while Storage Map and Hot Process remain disabled examples ready to opt into
- Cheap local telemetry readers. The bundled scripts use `/proc`, `/sys`, `ps`, `df`, and installed
  compiler tools to produce short network, thermal, uptime/load, process, storage, and toolchain
  summaries
- A static hardware-console treatment built from monospace type, small two-to-four-pixel radii, fine scanline
  grids, beveled highlights, inset borders, and restrained amber/blue accents
- Stable state hooks, including kind-specific toggle colors and `:backdrop` rules that preserve
  control outlines when the panel loses focus

Use [Build Your Setup](Build-Your-Setup) to keep the information architecture while replacing its
machine-specific readers. This is the example to study for dense local data, not motion: its theme
defines no transitions or keyframe animations.

## Notes

- Import creates a backup of the current UnixNotis config before overwriting files
- `preset import` runs `css-check` after import so broken theme files are surfaced right away
- The bundled scripts were checked with `shellcheck`
- Current `css-check` finds no CSS errors, but warns that the fixed toggle grid may ask GTK to widen
  the nominal 420 px panel
- The Night toggle's three blue-light helper files are not part of this bundle. A normal installed
  UnixNotis startup can provision the shipped helpers at those standard paths; custom deployments
  should provide, replace, or disable them explicitly
- The exported files are the preview setup; change those files directly when making a remix
