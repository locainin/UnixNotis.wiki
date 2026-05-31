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

## Notes

- Import creates a backup of the current UnixNotis config before overwriting files
- `preset import` runs `css-check` after import so broken theme files are surfaced right away
- This preset was validated with `noticenterctl css-check` before publishing
- This example is meant to be imported as a bundle, not rebuilt by hand from pasted code blocks
