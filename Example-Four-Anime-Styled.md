# Example Four (Anime Styled)

![Example Four](images/ExampleFour.png)

This example is shared as a preset bundle. Inspect it before import, import it into a disposable
configuration, edit the resulting files, validate them, and export a new bundle when sharing a remix.
The bundle includes the configuration, active theme paths, assets, and scripts used by the preview.

## Download

Download the preset bundle from this wiki repo:

- [anime.unixnotis](presets/anime.unixnotis)

## Import

Import it with:

```sh
noticenterctl preset import anime.unixnotis --allow-exec
```

If the file is somewhere else, pass the full path to it instead.

## Inspect First

To see what is inside the bundle before importing:

```sh
noticenterctl preset inspect anime.unixnotis
```

## Keep Local Files

If part of the current setup should stay untouched, use `--except` during import.

Examples:

```sh
noticenterctl preset import anime.unixnotis --allow-exec --except base.css
noticenterctl preset import anime.unixnotis --allow-exec --except widgets.css
noticenterctl preset import anime.unixnotis --allow-exec --except assets
```

## What to Study

- Position-bound story art. The first three card slots in `widgets.css` receive Yukari, Sekai, and
  Shiro backgrounds through `flowboxchild:nth-child(...)`, with layered dark gradients keeping text
  readable over each image
- The tradeoff in positional styling: reordering the card list also changes which artwork a card
  receives. A kind-specific hook is a better choice when cards need to move independently
- Four bounded plugin stats and four bounded plugin cards. Three tiny story readers provide the
  fixed character copy; Studio Deck combines process, storage, and load data into one utility card
- Restrained motion. Toggles ease border, shadow, background, and color changes over 150–180 ms,
  but the theme uses no repeating keyframe animation, leaving the artwork as the focal point

Use [Build Your Setup](Build-Your-Setup) to replace the characters, palette, and scripts with a new
art direction while keeping the same composition lessons.

## Notes

- Import creates a backup of the current UnixNotis config before overwriting files
- If the preset contains host-local paths that need cleanup, `noticenterctl` will warn and handle that during export
- `preset import` runs `css-check` after import so broken theme files are surfaced right away
- This preset includes bundled scripts, so use `--allow-exec` only after inspecting the bundle
- Only `yukari-card.png`, `sekai-saionji.png`, and `shiro.png` are referenced by the active CSS.
  Several other bundled images and helper scripts are not used by this config and can be removed
  from a focused remix
- Current `css-check` finds no CSS errors, but reports natural-width warnings for the media row and
  fixed toggle grid at the configured 420 px panel width
- The exported files are the preview setup; change those files directly when making a remix
