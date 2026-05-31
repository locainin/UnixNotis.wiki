# Example Five (Glitchy Glow)

[Preview Video](videos/GlitchyGlow.mp4)

This example is shared as a preset bundle instead of a large config and CSS dump.

That keeps the example 1:1 with the preview:
- the config is included
- the CSS files are included
- the assets are included
- the widget scripts are included

## Download

Download the preset bundle from this wiki repo:

- [glitchy.unixnotis](presets/glitchy.unixnotis)

## Import

Import it with:

```sh
noticenterctl preset import glitchy.unixnotis --allow-exec
```

If the file is somewhere else, pass the full path to it instead.

## Inspect First

To see what is inside the bundle before importing:

```sh
noticenterctl preset inspect glitchy.unixnotis
```

## Keep Local Files

If part of the current setup should stay untouched, use `--except` during import.

Examples:

```sh
noticenterctl preset import glitchy.unixnotis --allow-exec --except base.css
noticenterctl preset import glitchy.unixnotis --allow-exec --except widgets.css
noticenterctl preset import glitchy.unixnotis --allow-exec --except assets
```

## Notes

- Import creates a backup of the current UnixNotis config before overwriting files
- If the preset contains host-local paths that need cleanup, `noticenterctl` will warn and handle that during export
- `preset import` runs `css-check` after import so broken theme files are surfaced right away
- This preset includes bundled scripts, so use `--allow-exec` only after inspecting the bundle
- This example is meant to be imported as a bundle, not rebuilt by hand from pasted code blocks
