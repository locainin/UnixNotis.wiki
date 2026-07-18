# Example One (Hotpink Fade)

![Example One](images/ExampleOne.png)

This example is shared as a preset bundle instead of a large config and CSS dump.

That keeps the example 1:1 with the screenshot:
- the config is included
- the CSS files are included
- the active theme paths are preserved
- command widget references can be reviewed before import

## Download

Download the preset bundle from this wiki repo:

- [hotpink.unixnotis](presets/hotpink.unixnotis)

## Import

Import it with:

```sh
noticenterctl preset import hotpink.unixnotis --allow-exec
```

If the file is somewhere else, pass the full path to it instead.

## Inspect First

To see what is inside the bundle before importing:

```sh
noticenterctl preset inspect hotpink.unixnotis
```

Use inspect first because this preset includes normal widget commands for volume,
brightness, network, Bluetooth, airplane mode, and stats.

## Keep Local Files

If part of the current setup should stay untouched, use `--except` during import.

Examples:

```sh
noticenterctl preset import hotpink.unixnotis --allow-exec --except base.css
noticenterctl preset import hotpink.unixnotis --allow-exec --except widgets.css
noticenterctl preset import hotpink.unixnotis --allow-exec --except media.css
```

## What to Study

- Foundation-only theming. `base.css` changes the shared surfaces, text, accents, theme-hook colors,
  and window font, while `panel.css`, `popup.css`, `widgets.css`, and `media.css` intentionally
  contain no component overrides
- How far the stock component styles can be pushed with palette hooks alone. The hotpink appears as
  the panel's final gradient stop; teal and lavender still carry normal and secondary state accents
- A compact stock-content baseline: 380 px panel width, volume and brightness controls, four
  toggles, CPU and memory stats, and no enabled cards
- A deliberately static theme with no custom transitions, keyframes, artwork, or bundled scripts

Start here when the goal is to learn the smallest useful theme surface before adding component CSS.
Use [Build Your Setup](Build-Your-Setup) to grow it one layer at a time.

## Notes

- Import creates a backup of the current UnixNotis config before overwriting files
- `preset import` runs `css-check` after import so broken theme files are surfaced right away
- The current bundle passes `noticenterctl css-check` without warnings
- The Night toggle's three `scripts/unixnotis-blue-light-*` helpers are not bundled. A normal
  installed UnixNotis startup can provision the shipped helpers at those standard paths; custom
  deployments should provide, replace, or disable them explicitly
- The bundle is the source of truth for the exact preview; remix its layers instead of transcribing it
