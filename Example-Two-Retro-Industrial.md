# Example Two (Retro Industrial)

![Example Two](images/ExampleTwo.png)

This example is shared as a preset bundle instead of a large config and CSS dump.

That keeps the example 1:1 with the screenshot:
- the config is included
- the CSS files are included
- installer backup settings are included
- command widget references can be reviewed before import

## Download

Download the preset bundle from this wiki repo:

- [retro-industrial.unixnotis](presets/retro-industrial.unixnotis)

## Import

Import it with:

```sh
noticenterctl preset import retro-industrial.unixnotis --allow-exec
```

If the file is somewhere else, pass the full path to it instead.

## Inspect First

To see what is inside the bundle before importing:

```sh
noticenterctl preset inspect retro-industrial.unixnotis
```

Use inspect first because this preset includes normal widget commands for volume,
brightness, network, Bluetooth, airplane mode, stats, and built-in cards.

## Keep Local Files

If part of the current setup should stay untouched, use `--except` during import.

Examples:

```sh
noticenterctl preset import retro-industrial.unixnotis --allow-exec --except base.css
noticenterctl preset import retro-industrial.unixnotis --allow-exec --except widgets.css
noticenterctl preset import retro-industrial.unixnotis --allow-exec --except installer.toml
```

## What to Study

- Physical state without motion. Raised hard shadows become inset shadows when a toggle is checked,
  so the control reads as pressed even though the theme defines no transitions or keyframes
- An opaque concrete-and-paper palette with square geometry, heavy black outlines, brick red and
  mechanic blue signals, and intentionally transparent glow tokens
- Component-specific metaphors in `widgets.css`: mechanical-gauge sliders, physical switches, an
  LCD-like weather card, a paper-schedule calendar, and an inline media player styled as a radio
  console
- Pattern used as material rather than animation. Repeating gradients create hatch and scanline
  texture while fixed offset shadows provide the depth

The media rules live in `widgets.css`; this older bundle's `media.css` is only a marker. When
remixing, move media-only rules into `media.css` so each file has one owner. Use
[Build Your Setup](Build-Your-Setup) to carry the physical-control language into a new widget set.

## Notes

- Import creates a backup of the current UnixNotis config before overwriting files
- `preset import` runs `css-check` after import so broken theme files are surfaced right away
- Current `css-check` finds no CSS errors, but warns that the fixed four-column toggle grid may ask
  GTK to widen the nominal 420 px panel
- The Bluetooth actions expect unbundled `unixnotis-bluetooth-on` and
  `unixnotis-bluetooth-off` wrappers. The Night helpers are also absent from the bundle, although a
  normal installed UnixNotis startup can provision its shipped helpers at those standard paths
- The bundle is the source of truth for the exact preview; remix its layers instead of transcribing it
