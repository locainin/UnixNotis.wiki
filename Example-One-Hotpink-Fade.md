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

## Notes

- Import creates a backup of the current UnixNotis config before overwriting files
- `preset import` runs `css-check` after import so broken theme files are surfaced right away
- This preset was validated with `noticenterctl css-check` before publishing
- This example is meant to be imported as a bundle, not rebuilt by hand from pasted code blocks
