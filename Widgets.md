# Widgets

Widgets are configured under `[widgets]` in `config.toml`. The shipped widgets are only
starter examples: replace the commands, labels, icons, layout, and CSS classes to make the
panel match the machine it runs on. Widgets can be disabled by setting `enabled = false` or
removing entries from the list. Panel body order is controlled by `[panel].section_order`,
and order inside the widget stack is controlled by `[panel].widget_order`.

UnixNotis does not require the stock Wi-Fi, Bluetooth, Night, or stats setup. A widget is
just a small UI shell around a command, built-in reader, or GTK card.

## Refresh cadence

- `refresh_interval_ms`: fast polling interval (milliseconds).
- `refresh_interval_slow_ms`: slower interval used during stable periods.

Widgets with `watch_cmd` can update based on events and reduce polling. When a watch
command is missing or fails, the widget falls back to polling.

Runtime leaves `0` disabled. Non-zero fast intervals are clamped to `100..=60000` ms. The slow
interval is capped at `120000` ms and is raised when needed so it never becomes lower than the fast
interval.

## Widget order

Default top-to-bottom order:

1. Media (`[media]`, when enabled and an active player is present)
2. Sliders (`[widgets.volume]`, `[widgets.brightness]`)
3. Toggles (`[[widgets.toggles]]`)
4. Stats (`[[widgets.stats]]`)
5. Cards (`[[widgets.cards]]`)

Override it with:

```toml
[panel]
widget_order = ["toggles", "sliders", "stats", "cards", "media"]
```

Valid entries are `sliders`, `media`, `toggles`, `stats`, and `cards`. Missing entries
are appended during config sanitization, and duplicates are removed.

The notification feed can also move above or below the widget stack:

```toml
[panel]
section_order = ["notifications", "widgets"]
```

Valid entries are `widgets` and `notifications`. Missing entries are appended during
config sanitization, and duplicates are removed.

## Section titles

Panel section titles are optional text labels configured under `[panel]`. Use them when a layout
needs clear names above each group, and leave them empty when the controls are already obvious.

```toml
[panel]
quick_actions_label = "Quick Actions"
system_status_label = "System Status"
recent_notifications_label = "Recent Notifications"
notification_section_visible = true
```

The title fields do not change which widgets are shown. They only control the text rendered above
the matching section.

## Notification interaction

The notification section is a live view of active daemon records. It supports grouping, stacking,
search, timed DND controls, validated actions, and inline reply when a sender advertises the
extension.

### Grouping and stacking

Notifications with the same daemon-selected group key share an application header. A collapsed
group shows the newest foreground card with measured rear layers; expanding it reveals each active
generation in order. The stack is a visual presentation only: every action still targets an exact
`(id, generation)` pair.

Singleton notifications use the same application-header ownership as grouped notifications. The
header owns the application identity and trust state; the card owns the sender avatar, message text,
content image, close control, and actions. Card height follows visible content rather than a fixed
per-application size.

### Search

When `[panel].search_visible = true`, the search control filters notification summaries, bodies,
application labels, and supported attribution text. Search is case-insensitive and updates the list
as text changes. A zero-match message is shown instead of an empty gap. Clearing the query restores
the previous active list and grouping state.

### DND and timed DND

The DND control changes popup and sound admission while keeping ordinary active notifications in the
panel. The timed DND popover accepts a relative duration or a local end time. An expired deadline is
cleared during startup; critical notifications may still be admitted according to configuration.

### Inline reply

Inline reply is a KDE-compatible extension, not a requirement of the base Freedesktop interface. The
reply field appears only when the notification advertises a supported reply action and the daemon's
policy allows it.

- Enter submits the current text through the generation-aware control path;
- Escape cancels the editor when the current UI exposes a cancel action;
- the send button performs the same submission as Enter;
- empty or oversized text is rejected before delivery;
- a pending or failed submission keeps the active notification available for retry;
- a same-id replacement invalidates the old editor instead of sending to the new generation;
- a successful reply removes a non-resident notification after delivery, while resident notifications
  remain active.

If the sender has disappeared or the generation is stale, the daemon rejects the reply safely. The
field should be reopened from the current panel row rather than retrying an old editor.

### Images and scrolling

Conversation avatars use the 56×56 px lead slot beside the message column. Content attachments and
decorative application visuals use the optional thumbnail setting and never displace a valid
conversation avatar. Historical rows clear sender pixels, so an archived row can intentionally have
no image.

The notification list preserves the user's logical position when rows are rebuilt. Scrolling over
sliders, media controls, and other interactive widgets remains available to those controls; it does
not turn a pointer movement into a notification-list reset.

## Layout behavior

Widget grids use fixed column counts by default, but those counts are configurable:

```toml
[widgets]
toggle_layout = "horizontal" # horizontal | vertical
toggle_columns = 2
stat_columns = 3
card_columns = 1
```

- `toggle_layout = "horizontal"` keeps icon and label side by side
- `toggle_layout = "vertical"` makes tile-like toggle controls
- column values are clamped to a safe runtime range, with `0` reset to the default
- the media widget uses a structural preset with its own width budget

This matters for width tuning:
- `panel.width` is only a requested width
- A row with large `min-width`, padding, margins, or long non-wrapping text can force the live
  panel wider than the requested width
- When a panel looks too wide, lower the relevant column count before adding source-level layout
  exceptions
- The media row clamps itself to the panel body width, so check media-specific CSS only when it
  adds large sizing rules
- `noticenterctl css-check` warns when toggle/stat/card/media sizing looks likely to overrun
  the requested panel width

For tighter themes, reduce horizontal sizing in `widgets.css` first:
- toggle/card/stat `min-width`
- left/right padding
- left/right margins
- long labels that do not wrap

For a start-to-finish composition and theming workflow, see
[Build Your Setup](Build-Your-Setup).

## Media layouts

The media widget is configured under `[media]` and themed through `[theme].media_css`.

```toml
[media]
layout = "player" # carousel | inline | stacked | showcase | player
show_source = false
show_position = false
show_source_when_single_player = false
show_position_when_single_player = false
title_fallback = "artist" # identity | artist | empty
position_format = "fraction" # fraction | current
art_position = "auto" # auto | start | top | hidden
controls_position = "auto" # auto | inline | bottom | side | hidden
navigation_position = "auto" # auto | external | with_controls | hidden
art_size_px = 56
text_width_floor_px = 220
card_height_px = 176
content_spacing_px = 4
control_spacing_px = 8
navigation_spacing_px = 0
title_char_limit = 32

[media.source_aliases]
spotify = "Spotify"

[theme]
media_css = "media.css"
```

Layout presets:
- `carousel`: keeps the older structure with player nav buttons outside the card
- `inline`: folds player nav into the card so the whole transport model lives in one shell
- `stacked`: keeps art and metadata above a lower control strip
- `showcase`: uses a wider card with a dedicated action rail on the right
- `player`: uses centered top art with a lower transport dock and no player-switch nav by default

When the position fields are `auto` and `card_height_px` is omitted, each preset starts with:

| Layout | Artwork | Controls | Player navigation | Card height |
| --- | --- | --- | --- | --- |
| `carousel` | start | inline | external | 72 px |
| `inline` | start | bottom | with controls | 92 px |
| `stacked` | top | bottom | with controls | 112 px |
| `showcase` | start | side | with controls | 96 px |
| `player` | top | bottom | hidden | 208 px |

Composition notes:
- `layout` picks the default shell
- `art_position`, `controls_position`, and `navigation_position` can override that default
- `player` is the opt-in centered shell preset, so a plain `art_position = "top"` override does not
  force that centered layout onto every other preset
- `show_art`, `show_controls`, and `show_navigation` remove those regions entirely
- `art_size_px`, `text_width_floor_px`, and `card_height_px` tune the shell geometry
- `content_spacing_px`, `control_spacing_px`, and `navigation_spacing_px` tune the shell gaps

Metadata notes:
- `show_source` controls the source badge row above the title
- `show_source_when_single_player` keeps that badge visible for single-player setups
- `show_position` controls the player counter
- `show_position_when_single_player` keeps that counter visible for single-player setups too
- `title_fallback` decides what to render when a player exposes no title
- `position_format` switches the counter between `current/total` and `current`
- `source_aliases` can replace noisy player identities with cleaner labels
- `show_title` and `show_artist` can hide those lanes without hiding the rest of the card

Browser notes:
- `include_browsers = true` allows browser-backed MPRIS players
- `browser_tokens` decides which player names are treated as browsers
- tokens are matched by name segment, so `edge` matches `microsoft-edge` without matching
  unrelated words such as `knowledge`
- browser players are deduplicated by process identity first. Direct browser players use their
  owner PID; a recognized Plasma bridge may use its `kde:pid` source hint. The bridge helper PID is
  not used as the browser identity when a source hint exists.
- complete title-and-artist metadata is only a bounded fallback when no browser process identity is
  available, so independent processes remain separate even when they report the same track
- `remote_art_policy = "native_only"` is the default, so browser artwork URLs stay blocked unless
  explicitly allowed with `remote_art_policy = "browsers_too"`

Theme notes:
- `media.css` is loaded above `widgets.css`, so media-specific ricing can stay isolated
- `noticenterctl css-check` validates `media.css` as an active theme file when `[theme].media_css`
  points to it
- Rust owns allocation safety and prevents a long title or wide media child from changing panel
  width; `media.css` owns the visual treatment
- Native local cover art is admitted by default through `local_art_policy = "all_admitted"`; browser
  local-file artwork remains denied under every policy. Public HTTPS artwork is native-only unless
  `remote_art_policy = "browsers_too"` is selected explicitly.
- single-player cards hide external player arrows and return that width to the title lane
- native MPRIS changes use a short transition merge, followed by a bounded stable refresh that
  replaces stale title, artist, and artwork data after a skip

The default theme exposes media-specific custom properties for geometry and typography. Common
examples include:

- `--unixnotis-media-card-radius` and `--unixnotis-media-card-min-height`
- `--unixnotis-media-card-padding-x` and `--unixnotis-media-card-padding-y`
- `--unixnotis-media-art-size`, `--unixnotis-media-art-radius`, and
  `--unixnotis-media-art-frame-radius`
- `--unixnotis-media-title-font-size` and `--unixnotis-media-title-font-weight`
- `--unixnotis-media-source-font-size`, `--unixnotis-media-artist-font-size`, and the metadata
  letter-spacing tokens
- `--unixnotis-media-button-radius`, button padding tokens, and navigation size/radius tokens

Override these properties in the active theme CSS instead of copying the stock selector bodies.
Structural placement and live allocation fields remain under `[media]` in `config.toml`.

Useful selectors in `media.css`:
- `.unixnotis-media-card`
- `.unixnotis-media-card-carousel`, `.unixnotis-media-card-inline`,
  `.unixnotis-media-card-stacked`, `.unixnotis-media-card-showcase`,
  `.unixnotis-media-card-player`
- `.unixnotis-media-stack`
- `.unixnotis-media-stack-player`
- `.unixnotis-media-row`
- `.unixnotis-media-row-player`
- `.unixnotis-media-header`
- `.unixnotis-media-body`
- `.unixnotis-media-text`
- `.unixnotis-media-main`
- `.unixnotis-media-meta`
- `.unixnotis-media-control-strip`
- `.unixnotis-media-action-rail`
- `.unixnotis-media-nav-strip`
- `.unixnotis-media-nav-prev`, `.unixnotis-media-nav-next`
- `.unixnotis-media-button-prev`, `.unixnotis-media-button-play`, `.unixnotis-media-button-next`
- `.unixnotis-media-position`
- `.unixnotis-media-art-top`, `.unixnotis-media-art-start`, `.unixnotis-media-art-hidden`
- `.unixnotis-media-controls-inline`, `.unixnotis-media-controls-bottom`,
  `.unixnotis-media-controls-side`, `.unixnotis-media-controls-hidden`
- `.unixnotis-media-nav-external`, `.unixnotis-media-nav-inline`,
  `.unixnotis-media-nav-bottom`, `.unixnotis-media-nav-side`, `.unixnotis-media-nav-hidden`
- `.unixnotis-media-has-source`, `.unixnotis-media-no-source`
- `.unixnotis-media-has-title`, `.unixnotis-media-no-title`
- `.unixnotis-media-has-position`, `.unixnotis-media-no-position`

## Slider display options

Volume and brightness sliders support optional value and track decoration fields:

```toml
[widgets.volume]
show_value = true
segments = 10
show_sublabels = true
sublabel_min = "mute"
sublabel_max = "max"
```

- `show_value`: shows or hides the numeric value label.
- `segments`: adds decorative segment nodes below the track. Runtime caps this to `64`.
- `show_sublabels`: shows a min/max label row below the track.
- `sublabel_min`, `sublabel_max`: custom min/max text. Empty values fall back to the numeric
  slider bounds.

## Card layouts

Cards can opt into extra layout chrome for banner/image-row themes:

```toml
[[widgets.cards]]
kind = "banner"
layout = "banner" # default | banner | image-row
title = "Intel"
subtitle = "No active alert"
carousel_dots = 4
carousel_arrows = true
```

- `layout = "default"` keeps the normal title/body card.
- `layout = "banner"` adds a media/chrome slot for image-heavy banner styling.
- `layout = "image-row"` adds the same media slot for row-style card art.
- `carousel_dots` adds decorative dot nodes, capped to `12`.
- `carousel_arrows` shows non-interactive previous/next chrome for theme parity.

## Customization model

Most widget behavior is config-owned:
- sliders read a value with `get_cmd` and write a value with `set_cmd`
- toggles read state with `state_cmd` and run `toggle_cmd` or `on_cmd`/`off_cmd`
- stats can use `builtin:*` readers or any command that prints a short value
- cards can render built-in content or command output
- `watch_cmd` is optional and only exists to refresh faster than polling

Prefer simple commands when possible. Use scripts when behavior needs branching, several commands,
state files, environment setup, or backend detection. Scripts keep `config.toml` readable and make
custom widgets easier to test outside UnixNotis.

## Widget icons

Toggle, stat, and card widgets support two icon fields:

- `icon`: GTK icon theme name, such as `drive-harddisk-symbolic`.
- `icon_asset`: optional file under the UnixNotis config directory.

When both are set, `icon_asset` is tried first. If the file is missing or fails validation,
UnixNotis logs a warning and falls back to `icon`. This keeps shared configs portable while still
allowing custom local artwork.

```toml
[[widgets.stats]]
kind = "ram"
label = "RAM"
icon = "drive-harddisk-symbolic"
icon_asset = "assets/ram.svg"
cmd = "builtin:memory"
```

`icon_asset` rules:

- Paths are relative to the UnixNotis config directory.
- Allowed file types: SVG, PNG, WebP, JPG, and JPEG.
- Files must be regular, non-executable, and no larger than 2 MiB.
- Symlink escapes are rejected.
- Absolute paths, parent traversal, `file://` paths, and remote URLs are rejected.
- SVG files cannot embed or reference secondary images, including namespaced `<image>` elements.

Good examples (choose one value for an entry):

```text
icon_asset = "assets/ram.svg"
icon_asset = "icons/hud/memory.png"
```

Rejected examples:

```text
icon_asset = "../ram.svg"
icon_asset = "/home/user/Pictures/ram.svg"
icon_asset = "file:///tmp/ram.svg"
icon_asset = "https://example.com/ram.svg"
```

Do not put asset paths in `icon`. That field is only for icon theme names.

## Widget scripts

Simple path-like command programs resolve from the UnixNotis config directory. A command such as
`scripts/vpn-state` points at:

```sh
${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/vpn-state
```

This applies to shell-free commands where the program itself is path-like, such as
`scripts/vpn-state --quiet`. Commands with shell syntax run through `sh -c`; use an explicit
config path inside those commands.

A state script should exit `0` when the widget is active and non-zero when inactive. It may also
print text for debugging, but the toggle state is decided from the exit status.

```sh
#!/bin/sh
nmcli -t -f NAME connection show --active | grep -qx 'work-vpn'
```

Action scripts should do one job and exit non-zero when the action fails.

```sh
#!/bin/sh
nmcli connection up work-vpn
```

Watch scripts are optional. They should stay running and print a line whenever the widget should
refresh. If no watcher is configured, UnixNotis falls back to polling.

```sh
#!/bin/sh
nmcli monitor
```

Known stock watchers have extra noise filtering:
- `pactl subscribe` refreshes on sink/server events and ignores unrelated PulseAudio activity
- `nmcli monitor` startup status lines are ignored
- `udevadm monitor` startup banner lines are ignored
- `dbus-monitor` ignores the monitor process's own startup bus-name lifecycle messages

Custom watch commands do not need to follow those exact formats. They only need to print a line
when a refresh is useful.

The same pattern works for stats and cards. Stats should print a short single-line value. Cards can
print multiple lines.

```toml
[[widgets.stats]]
kind = "disk"
label = "Disk"
icon = "drive-harddisk-symbolic"
icon_asset = "assets/disk.svg"
cmd = "scripts/disk-usage"

[[widgets.cards]]
kind = "notes"
title = "Notes"
icon = "text-x-generic-symbolic"
icon_asset = "assets/notes.png"
cmd = "scripts/panel-notes"
monospace = true
```

```sh
#!/bin/sh
df -h "$HOME" | awk 'NR == 2 { print $5 }'
```

Example custom toggle:

```toml
[[widgets.toggles]]
kind = "vpn"
label = "VPN"
icon = "network-vpn-symbolic"
icon_asset = "assets/vpn.svg"
state_cmd = "scripts/vpn-state"
on_cmd = "scripts/vpn-on"
off_cmd = "scripts/vpn-off"
watch_cmd = "scripts/vpn-watch"
```

Example custom stat:

```toml
[[widgets.stats]]
kind = "thermal"
label = "CPU Temp"
icon = "temperature-symbolic"
icon_asset = "assets/thermal.svg"
cmd = "scripts/cpu-temp"
min_height = 72
```

## Shipped defaults

Default slider backends:
- Volume: `wpctl get-volume @DEFAULT_AUDIO_SINK@`,
  `wpctl set-volume @DEFAULT_AUDIO_SINK@ {value}%`,
  `wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle`
- Volume fallback for untouched stock config: `pactl get-sink-volume @DEFAULT_SINK@`,
  `pactl get-sink-mute @DEFAULT_SINK@`,
  `pactl set-sink-volume @DEFAULT_SINK@ {value}%`,
  `pactl set-sink-mute @DEFAULT_SINK@ toggle`,
  `pactl subscribe`
- Brightness: `brightnessctl -m`, `brightnessctl s {value}%`

Default slider presentation:
- both sliders show the current numeric value
- both sliders use `10` decorative segments and show min/max sublabels
- Volume uses `MUTE` / `MAX`; Brightness uses `MIN` / `MAX`

Default toggles:
- Wi-Fi: `nmcli radio wifi`, `nmcli radio wifi on`, `nmcli radio wifi off`,
  watch `nmcli -t monitor`
- Bluetooth: `bluetoothctl show`, `bluetoothctl power on`, `bluetoothctl power off`,
  watch `dbus-monitor --system type=signal,sender=org.bluez`
- Airplane: state is read through `rfkill list all` and an `awk` check, actions are
  `rfkill block all` and `rfkill unblock all`, watch `udevadm monitor --udev --subsystem-match=rfkill`
- Night: enabled by default through shipped config-local helper scripts.
  Replace those script commands when a setup needs a different backend policy.
  The helper chooses an already-running backend first, otherwise the first installed backend in
  `hyprsunset`, `gammastep`, `wlsunset`, `sunsetr` order. Default temperature is `4500K` and can
  be overridden with `UNIXNOTIS_BLUE_LIGHT_TEMP`.

Default stats:
- CPU: `kind = "cpu"`, `builtin:cpu`
- RAM: `kind = "ram"`, `builtin:memory`
- Battery: `kind = "battery"`, `builtin:battery`

Available default cards, disabled in the compact first-install layout:
- Calendar: built-in GTK calendar
- Weather: styled card with no built-in data (set `cmd` or `plugin` to populate)

Runtime backend handling:
- Wi-Fi, Bluetooth, and Airplane are config-owned. UnixNotis runs the commands configured in
  `config.toml` and does not rewrite them at runtime.
- Volume starts with `wpctl`. If stock volume commands are still untouched and `wpctl` is missing,
  UnixNotis can migrate that stock setup to `pactl`; custom volume commands are left alone.
- A stock volume widget gets `pactl subscribe` as the watcher when `pactl` is available and no
  custom watcher was set.
- The old `wpctl subscribe` watcher is removed because it is not part of the `wpctl` CLI.
- Brightness uses `brightnessctl -m`; the legacy `brightnessctl -w` watcher is removed because
  `brightnessctl` does not provide a reliable watch mode.
- Night is config-owned. UnixNotis does not choose a Night backend at runtime.
- When the default Night toggle points at `scripts/unixnotis-blue-light-*`, center startup and
  the installer ensure those shipped helper files exist under the config directory.
- Normal startup preserves edited helper script contents and restores execute permissions when
  needed. An installer reset rewrites the shipped helper scripts as part of the reset.
- Custom toggle commands are preserved.

## Command execution

- Simple commands run directly (no shell).
- Commands containing shell syntax are run through `sh -c`.
- Simple commands are faster and avoid shell overhead.
- Every blocking, asynchronous, and shell-backed widget command starts with the active UnixNotis
  config directory as its working directory.
- A path-like program such as `scripts/cpu-temp` is resolved from that config directory. Bare
  program names such as `sensors` still use `PATH`, and a relative program path that escapes the
  config directory is blocked.

Simple commands can still use quoted arguments and leading environment assignments:

```toml
cmd = "LC_ALL=C scripts/cpu-temp --short"
```

Shell mode is used when the command contains shell metacharacters such as pipes, redirects,
variable expansion, command substitution, globs, brackets, braces, or `~`.

When a pipeline is required, use an explicit shell command:

```toml
cmd = "sh -c 'sensors | awk \"/Package id 0/ { print $4 }\"'"
```

Config-local scripts therefore stay portable inside shell pipelines:

```toml
cmd = "sh -c 'scripts/cpu-temp | awk \"{ print $1 }\"'"
```

Plugin `command` fields are stricter than normal widget commands. They must be simple shell-free
commands and are disabled at runtime when shell syntax is present.

## Slider widgets

`[widgets.volume]` and `[widgets.brightness]` share the same schema:

```toml
[widgets.volume]
enabled = true
label = "Volume"
icon = "audio-volume-high-symbolic"
icon_muted = "audio-volume-muted-symbolic"
get_cmd = "wpctl get-volume @DEFAULT_AUDIO_SINK@"
set_cmd = "wpctl set-volume @DEFAULT_AUDIO_SINK@ {value}%"
toggle_cmd = "wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle"
# watch_cmd = "pactl subscribe"
min = 0.0
max = 100.0
step = 1.0
parse_mode = "auto" # auto | percent | ratio
```

Notes:
- `{value}` is replaced with the slider value.
- The parser accepts optional `+`/`-` signs, leading-dot decimals, and scientific notation, so
  custom ranges such as `-12.5..=12.5` retain negative command output.
- `parse_mode = "ratio"` multiplies numeric output by `100` unless that token has an explicit `%`.
- `parse_mode = "percent"` treats command output as a direct percent value.
- `parse_mode = "auto"` prefers an explicit percent token. A positive decimal at or below `5.0`
  is treated as a normalized ratio for common `wpctl` output, but an ordinary negative decimal is
  not multiplied automatically; use explicit `ratio` mode when negative normalized values are
  intended.
- Parsed values are clamped to the configured range. Non-finite output is ignored.
- Non-finite, reversed, or equal config bounds are reset to `0.0..=100.0`. A non-finite, zero,
  negative, or larger-than-range step is replaced by the largest valid fallback no greater than
  `1.0`.
- `segments` is capped at `64`.
- `sublabel_min` and `sublabel_max` are trimmed and capped at `32` characters.
- Runtime watcher backfill only applies to stock `wpctl` volume defaults or the legacy
  `wpctl subscribe` watcher. Custom slider commands remain config-owned.

## Toggle widgets

Each toggle entry usually describes commands for a binary control:

```toml
[[widgets.toggles]]
kind = "bluetooth"
label = "Bluetooth"
icon = "bluetooth-active-symbolic"
state_cmd = "bluetoothctl show"
on_cmd = "bluetoothctl power on"
off_cmd = "bluetoothctl power off"
watch_cmd = "dbus-monitor --system type=signal,sender=org.bluez"
```

Notes:
- `kind` (or `id`) is a stable identifier for CSS classes and future migrations.
- `toggle_cmd` is optional. When set, it runs for every click and takes priority over
  `on_cmd`/`off_cmd`, which is useful for custom buttons and commands that already toggle state.
- If `toggle_cmd` is set with no `state_cmd`, the UI has no external state to reconcile against.
  The card resets visually after the action completes. Add `state_cmd` when the command changes
  a real on/off state.
- `watch_cmd` is optional. Toggle watchers are read from config and are not rewritten at runtime.
- `[widgets].toggle_tooltips = true` enables GTK hover tooltips for toggle buttons.
  The default is `false` so compact themes do not get extra hover popups unless requested.
- `[widgets].toggle_layout = "vertical"` stacks icon above label for tile-heavy control centers.
- `[widgets].toggle_columns` controls how many toggles are requested per row.

Custom one-command action:

```toml
[[widgets.toggles]]
label = "Open Mixer"
icon = "preferences-system-symbolic"
toggle_cmd = "pavucontrol"
```

Custom stateful action:

```toml
[[widgets.toggles]]
kind = "backup"
label = "Backup"
icon = "document-save-symbolic"
state_cmd = "scripts/backup-state"
on_cmd = "scripts/backup-start"
off_cmd = "scripts/backup-stop"
watch_cmd = "scripts/backup-watch"
```

The UI does not need to know what those scripts do. It reads the configured state command,
runs the configured action command, and refreshes from polling or `watch_cmd`.

### Per-toggle CSS classes

Each toggle always has the base class:

- `.unixnotis-toggle`

In addition, when `kind` is set, the UI adds a stable kind-specific class:

- `.unixnotis-toggle-kind-<kind>`

This enables per-toggle styling (for example: Wi-Fi and Bluetooth can have
different accent colors) without duplicating widget configs.

Class generation rules:

- Lowercases ASCII letters.
- Converts `_` and non-alphanumeric characters to `-`.
- Collapses repeated `-` and trims leading/trailing `-`.
- If the result is empty, no kind-specific class is added.

Example:

```css
.unixnotis-toggle.unixnotis-toggle-kind-wifi {
  border-color: alpha(@unixnotis-accent, 0.5);
}

.unixnotis-toggle.unixnotis-toggle-kind-bluetooth {
  border-color: alpha(@unixnotis-accent-2, 0.5);
}
```

## Per-stat CSS classes

Each stat card always has the base class:

- `.unixnotis-stat-card`

When `kind` is set, the UI also adds:

- `.unixnotis-stat-kind-<kind>`

This allows themes to target custom stats without relying on card order.

```css
.unixnotis-stat-kind-ram .unixnotis-stat-icon {
  opacity: 0.9;
}
```

## Stat widgets

Stats can use built-in readers or custom commands. Built-ins read from procfs/sysfs and
avoid process spawns.

Built-in tags:
- `builtin:cpu`
- `builtin:memory`
- `builtin:load`
- `builtin:battery`
- `builtin:net` or `builtin:net:INTERFACE`

Example:

```toml
[[widgets.stats]]
kind = "network"
label = "Network"
icon = "network-wired-symbolic"
icon_asset = "assets/network.svg"
cmd = "builtin:net:enp3s0"
min_height = 72
```

If `cmd` is a shell command, its stdout is used as the widget value.

## Card widgets

Cards show multi-line content and are commonly used for calendar or custom scripts.

```toml
[[widgets.cards]]
kind = "calendar"
title = "Calendar"
subtitle = "Today"
icon = "x-office-calendar-symbolic"
icon_asset = "assets/calendar.svg"
cmd = "date '+%A, %B %d'"
min_height = 180
monospace = false
```

Notes:
- When `kind = "calendar"` and `cmd` is omitted, a GTK calendar is rendered.
- When `kind = "weather"` and `cmd` is omitted, the card shows the configured subtitle.
- Cards also get `.unixnotis-info-card-kind-<kind>` when `kind` is set.

### Calendar widget styling

The calendar card is a GTK `GtkCalendar` widget. Its CSS node tree (per GTK4 docs)
looks like:

```
calendar.view
+-- header
|   +-- button
|   +-- stack.month
|   +-- button
|   +-- button
|   +-- label.year
|   +-- button
+-- grid
    +-- label[.day-name][.week-number][.day-number][.other-month][.today]
```

Useful selectors in `widgets.css`:
- `.unixnotis-calendar` for the card root
- `.unixnotis-calendar .header` for the header row
- `.unixnotis-calendar .day-name`, `.day-number`, `.other-month`, `.today`, `:selected`
- `.unixnotis-calendar header > button:nth-child(1)` (prev month)
- `.unixnotis-calendar header > button:nth-child(3)` (next month)
- `.unixnotis-calendar header > button:nth-child(4)` (prev year)
- `.unixnotis-calendar header > button:nth-child(6)` (next year)

Example (icon-forced month navigation):

```css
.unixnotis-calendar header > button:nth-child(1) {
  -gtk-icon-source: -gtk-icontheme("go-previous-symbolic");
}

.unixnotis-calendar header > button:nth-child(3) {
  -gtk-icon-source: -gtk-icontheme("go-next-symbolic");
}
```

## Widget plugin API (v1)

Stats and cards support an external plugin block:

- `[[widgets.stats]].plugin`
- `[[widgets.cards]].plugin`

When `plugin` is set, it takes precedence over `cmd`.

### Plugin config schema

```toml
[[widgets.stats]]
label = "VPN"
icon = "network-vpn-symbolic"
min_height = 72

[widgets.stats.plugin]
api_version = 1
command = "scripts/vpn_widget"
timeout_ms = 1500
max_output_bytes = 8192
```

Fields:
- `api_version`: currently `1`.
- `command`: executable command path + args.
- `timeout_ms`: command timeout in milliseconds.
- `max_output_bytes`: maximum accepted stdout payload size.

Security/runtime notes:
- Plugin commands must be simple commands (no shell metacharacters, no `sh -c`).
- Invalid plugin configs are disabled at runtime with a warning.
- Oversized payloads, invalid JSON, and version mismatches are rejected.
- `timeout_ms` is clamped to `100..=30000`; `0` resets to the default `2000`.
- `max_output_bytes` is clamped to `128..=131072`; `0` resets to the default `16384`.
- Stat plugin text is trimmed and capped at `256` characters.
- Card plugin title overrides are trimmed and capped at `64` characters.
- Card plugin body text is trimmed and capped at `4096` characters.

### Stat plugin payload (v1)

Stdout must be JSON:

```json
{
  "api_version": 1,
  "text": "42%"
}
```

### Card plugin payload (v1)

Stdout must be JSON:

```json
{
  "api_version": 1,
  "title": "Weather",
  "text": "72F, clear"
}
```

Notes:
- `title` is optional; when omitted, configured card title is kept.
- `text` is required and becomes the card body.

### Command-driven widgets (legacy/compatible path)

Existing `cmd` fields remain fully supported:

```toml
[[widgets.cards]]
title = "Weather"
icon = "weather-clear-symbolic"
cmd = "scripts/weather.sh"
min_height = 180
monospace = true
```

Guidelines:
- `cmd` stdout becomes the card body (multi-line output is supported).
- Prefer watch-based flows where possible to reduce polling pressure.
- Keep scripts fast and deterministic.
