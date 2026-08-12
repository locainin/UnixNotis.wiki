# Example Five (Glitchy Glow)

[Preview Video](videos/GlitchyGlow.mp4)

This example is shared as a preset bundle. Inspect it before import, import it into a disposable
configuration, edit the resulting files, validate them, and export a new bundle when sharing a remix.
The bundle includes the configuration, active theme paths, assets, and scripts used by the preview.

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

## What to Study

- Repeating GTK CSS animation as the theme's defining feature. `panel.css` runs `panel-pulse` every
  4 seconds to breathe the shell border and glow, while `widgets.css` runs `card-pulse` every 3
  seconds on the live-data cards
- A restrained glitch cycle instead of constant jitter. `empty-glitch` spends only the first 6% of
  its 5-second loop splitting the empty label into red and cyan offsets, then returns to its steady
  dashed HUD state
- Interaction motion layered over ambient motion. Sliders, toggles, panel actions, notification
  actions, cards, and media controls transition between states; the slider thumb also scales on
  hover
- The separation between structure and motion: the 460 px layout and multi-line empty message live
  in `config.toml`, while every pulse, glitch, and hover effect lives in the component CSS

`widgets.css` also defines `stat-pulse`, but never assigns it to the stat cards; those cards only use
hover transitions. The active external readers are `unixnotis-crypto` and `unixnotis-wttr`, which
feed the Market Uplink and Atmos Sensor cards. Keep only the wanted readers when adapting the motion
system through [Build Your Setup](Build-Your-Setup).

## Notes

- Import creates a backup of the current UnixNotis config before overwriting files
- If the preset contains host-local paths that need cleanup, `noticenterctl` will warn and handle that during export
- `preset import` runs `css-check` after import so broken theme files are surfaced right away
- This preset includes bundled scripts, so use `--allow-exec` only after inspecting the bundle
- Only `assets/monero.png` is referenced by the active CSS. The bundle contains additional shared
  artwork and scripts that are not used by this config
- The market reader contacts CoinGecko with a 5-minute cache; the weather reader contacts wttr.in
  with a 15-minute cache. Both scripts allow `curl` 5 seconds, while the config gives each plugin
  1,200 ms, so a slow first request can be stopped by the widget budget before `curl` reaches its
  own limit
- Current `css-check` accepts the animations and finds no CSS errors; it reports one natural-width
  warning because the toggle grid may ask GTK to exceed the configured 460 px panel width
- The exported files are the preview setup; change those files directly when making a remix
