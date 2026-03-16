# CLI (noticenterctl)

`noticenterctl` talks to the UnixNotis control plane over D-Bus.

## Common usage

```sh
# Open and close the panel
noticenterctl open-panel
noticenterctl close-panel

# Toggle DND
noticenterctl dnd toggle

# Clear all notifications
noticenterctl clear
```

Workspace usage:

```sh
cargo run --release -p noticenterctl -- open-panel
```

## Commands

- `toggle-panel`
- `open-panel [--debug <level>]` where level is `critical|warn|info|verbose`
- `close-panel`
- `dnd <on|off|toggle>`
- `clear`
- `dismiss <id>`
- `list-active [--full]`
- `list-history [--full]`
- `inhibit <reason> [--scope <all|popups>]`
- `uninhibit <id>`
- `list-inhibitors`
- `css-check`

## Debug logging

`open-panel --debug` enables panel debug logging for the current session:

```sh
UNIXNOTIS_DIAGNOSTIC=1 noticenterctl open-panel --debug verbose
```

## Listing notifications

The `--full` flag emits summaries and bodies when diagnostic mode is enabled.
The output stays single-line safe for terminal use, so control characters are stripped:

```sh
UNIXNOTIS_DIAGNOSTIC=1 noticenterctl list-active --full
```

## Inhibit examples

```sh
# Suppress popups while a fullscreen app is running
TOKEN=$(noticenterctl inhibit "presentation" --scope popups)

# Later, re-enable popups
noticenterctl uninhibit "$TOKEN"

# Inspect current inhibitors
noticenterctl list-inhibitors
```

## CSS validation

`css-check` follows the active theme files from `config.toml`:
- `[theme].base_css`
- `[theme].panel_css`
- `[theme].popup_css`
- `[theme].widgets_css`
- `[theme].media_css`

It prints the resolved active file list first, then validates those files the same way the live UI
loads them. Relative theme paths resolve from `$XDG_CONFIG_HOME/unixnotis` (or
`$HOME/.config/unixnotis` when XDG is unset), but absolute paths and non-`.css` file names are
also allowed and are checked too.

Checks include:
- GTK parse errors
- duplicate selectors and duplicate properties, including nested `@media`, `@supports`, `@layer`,
  `@container`, and `@document` blocks
- web-style layout values in GTK size properties such as `%`, `calc()`, and `var()`
- missing theme target files
- multiple theme slots that resolve to the same file
- extra `.css` files under the config tree that are not referenced by `config.toml`
- panel runtime floor warnings
- width-pressure warnings for toggle grids, stat grids, card grids, and media rows
- complex tracked UnixNotis selectors that carry width or padding rules the geometry model cannot
  fully map

This means `css-check` is now useful for both theme syntax mistakes and config/path mistakes.

```sh
noticenterctl css-check
```

## Related

- D-Bus API reference: `D-Bus-API`
