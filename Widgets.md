# Widgets

Widgets are configured under `[widgets]` in `config.toml`. The panel renders sliders,
toggles, stats, and cards in that order. Widgets can be disabled by setting
`enabled = false` or removing entries from the list.

## Refresh cadence

- `refresh_interval_ms`: fast polling interval (milliseconds).
- `refresh_interval_slow_ms`: slower interval used during stable periods.

Widgets with `watch_cmd` can update based on events and reduce polling. When a watch
command is missing or fails, the widget falls back to polling.

## Widget order

1. Sliders (`[widgets.volume]`, `[widgets.brightness]`)
2. Toggles (`[[widgets.toggles]]`)
3. Stats (`[[widgets.stats]]`)
4. Cards (`[[widgets.cards]]`)

## Default widgets and backends

Default slider backends:
- Volume: `wpctl` (PipeWire/WirePlumber)
- Brightness: `brightnessctl`

Default toggles:
- Wi-Fi: `nmcli`
- Bluetooth: `bluetoothctl` (watch: `dbus-monitor`)
- Airplane: `rfkill` (watch: `udevadm`)
- Night: `gammastep` (Hyprland prefers `hyprsunset` when available)

Default stats:
- CPU: `builtin:cpu`
- RAM: `builtin:memory`
- Battery: `builtin:battery`

Default cards:
- Calendar: built-in GTK calendar
- Weather: styled card with no built-in data (set `cmd` to populate)

Runtime backends can migrate to alternatives when a preferred command is missing.

## Command execution

- Simple commands run directly (no shell).
- Commands containing shell syntax are run through `sh -c`.
- Simple commands are faster and avoid shell overhead.

When a pipeline is required, use an explicit shell command:

```toml
cmd = "sh -c 'sensors | awk \"/Package id 0/ { print $4 }\"'"
```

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
- `parse_mode = "ratio"` treats `0.0..=1.0` output as a percentage.

## Toggle widgets

Each toggle entry describes commands for a binary control:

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
- `kind` (or `id`) applies runtime defaults and is the stable backend identifier.
- `watch_cmd` is optional and may be disabled at runtime if unavailable.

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
label = "Network"
icon = "network-wired-symbolic"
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
cmd = "date '+%A, %B %d'"
min_height = 180
monospace = false
```

Notes:
- When `kind = "calendar"` and `cmd` is omitted, a GTK calendar is rendered.
- When `kind = "weather"` and `cmd` is omitted, the card shows the configured subtitle.
