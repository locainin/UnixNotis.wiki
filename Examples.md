# Examples

This page collects short, working examples that can be pasted into `config.toml` or CSS
files.

## Minimal config

```toml
[general]
log_level = "info"

[panel]
anchor = "right"
width = 420

[popups]
anchor = "top-right"
width = 360

[theme]
base_css = "base.css"
panel_css = "panel.css"
popup_css = "popup.css"
widgets_css = "widgets.css"
```

## Example One: Hotpink fade (panel)

![Example One](images/ExampleOne.png)

This example uses the default-like widgets plus a hotpink accent that fades into
the lower-right of the panel background. Apply the widget config below and then
add the base theme tweak.

### ExampleOne config.toml

```toml
[panel]
anchor = "right"
width = 420
empty_text = "NO NOTIFICATIONS"

[widgets]
refresh_interval_ms = 1000
refresh_interval_slow_ms = 3000

[widgets.volume]
enabled = true
label = "Volume"
icon = "audio-volume-high-symbolic"
icon_muted = "audio-volume-muted-symbolic"
get_cmd = "wpctl get-volume @DEFAULT_AUDIO_SINK@"
set_cmd = "wpctl set-volume @DEFAULT_AUDIO_SINK@ {value}%"

[widgets.brightness]
enabled = true
label = "Brightness"
icon = "display-brightness-symbolic"
get_cmd = "brightnessctl -m"
set_cmd = "brightnessctl s {value}%"

[[widgets.toggles]]
kind = "wifi"
label = "Wi-Fi"
icon = "network-wireless-signal-excellent-symbolic"
state_cmd = "nmcli radio wifi"
on_cmd = "nmcli radio wifi on"
off_cmd = "nmcli radio wifi off"
watch_cmd = "nmcli -t monitor"

[[widgets.toggles]]
kind = "bluetooth"
label = "Bluetooth"
icon = "bluetooth-active-symbolic"
state_cmd = "bluetoothctl show"
on_cmd = "bluetoothctl power on"
off_cmd = "bluetoothctl power off"
watch_cmd = "dbus-monitor --system type=signal,sender=org.bluez"

[[widgets.toggles]]
kind = "airplane"
label = "Airplane"
icon = "airplane-mode-symbolic"
state_cmd = "rfkill list all"
on_cmd = "rfkill block all"
off_cmd = "rfkill unblock all"
watch_cmd = "udevadm monitor --udev --subsystem-match=rfkill"

[[widgets.toggles]]
kind = "night"
label = "Night"
icon = "weather-clear-night-symbolic"
state_cmd = "pgrep -x gammastep >/dev/null 2>&1"
on_cmd = "nohup gammastep -m wayland -l 0:0 -t 4500:4500 -P >/dev/null 2>&1 &"
off_cmd = "pkill -x gammastep >/dev/null 2>&1; gammastep -x >/dev/null 2>&1"

[[widgets.stats]]
label = "CPU"
icon = "utilities-system-monitor-symbolic"
cmd = "builtin:cpu"
min_height = 72

[[widgets.stats]]
label = "RAM"
icon = "drive-harddisk-symbolic"
cmd = "builtin:memory"
min_height = 72

[[widgets.cards]]
kind = "calendar"
title = "Calendar"
icon = "x-office-calendar-symbolic"
min_height = 180
```

### ExampleOne base.css

```css
@define-color unixnotis-panel-grad-1 alpha(#1a1821, 0.96);
@define-color unixnotis-panel-grad-2 alpha(#1f1c28, 0.97);
/* Hotpink accent fade for the lower-right edge. */
@define-color unixnotis-panel-grad-3 alpha(#ff69b4, 0.6);
```

## Default-like widgets

```toml
[widgets]
refresh_interval_ms = 1000
refresh_interval_slow_ms = 3000

[widgets.volume]
enabled = true
label = "Volume"
icon = "audio-volume-high-symbolic"
icon_muted = "audio-volume-muted-symbolic"
get_cmd = "wpctl get-volume @DEFAULT_AUDIO_SINK@"
set_cmd = "wpctl set-volume @DEFAULT_AUDIO_SINK@ {value}%"

[widgets.brightness]
enabled = true
label = "Brightness"
icon = "display-brightness-symbolic"
get_cmd = "brightnessctl -m"
set_cmd = "brightnessctl s {value}%"

[[widgets.toggles]]
kind = "wifi"
label = "Wi-Fi"
icon = "network-wireless-signal-excellent-symbolic"
state_cmd = "nmcli radio wifi"
on_cmd = "nmcli radio wifi on"
off_cmd = "nmcli radio wifi off"
watch_cmd = "nmcli -t monitor"

[[widgets.toggles]]
kind = "bluetooth"
label = "Bluetooth"
icon = "bluetooth-active-symbolic"
state_cmd = "bluetoothctl show"
on_cmd = "bluetoothctl power on"
off_cmd = "bluetoothctl power off"
watch_cmd = "dbus-monitor --system type=signal,sender=org.bluez"

[[widgets.toggles]]
kind = "airplane"
label = "Airplane"
icon = "airplane-mode-symbolic"
state_cmd = "rfkill list all"
on_cmd = "rfkill block all"
off_cmd = "rfkill unblock all"
watch_cmd = "udevadm monitor --udev --subsystem-match=rfkill"

[[widgets.toggles]]
kind = "night"
label = "Night"
icon = "weather-clear-night-symbolic"
state_cmd = "pgrep -x gammastep >/dev/null 2>&1"
on_cmd = "nohup gammastep -m wayland -l 0:0 -t 4500:4500 -P >/dev/null 2>&1 &"
off_cmd = "pkill -x gammastep >/dev/null 2>&1; gammastep -x >/dev/null 2>&1"

[[widgets.stats]]
label = "CPU"
icon = "utilities-system-monitor-symbolic"
cmd = "builtin:cpu"
min_height = 72

[[widgets.stats]]
label = "RAM"
icon = "drive-harddisk-symbolic"
cmd = "builtin:memory"
min_height = 72

[[widgets.stats]]
label = "Battery"
icon = "battery-full-symbolic"
cmd = "builtin:battery"
min_height = 72

[[widgets.cards]]
kind = "calendar"
title = "Calendar"
icon = "x-office-calendar-symbolic"
min_height = 180

[[widgets.cards]]
kind = "weather"
title = "Weather"
subtitle = "No data"
icon = "weather-clear-symbolic"
min_height = 160
```

## Centered empty state (no widgets)

Disable all widgets to center the empty-state label automatically:

```toml
[widgets.volume]
enabled = false

[widgets.brightness]
enabled = false

[[widgets.toggles]]
# remove all toggle entries or set enabled = false

[[widgets.stats]]
# remove all stat entries or set enabled = false

[[widgets.cards]]
# remove all card entries or set enabled = false
```

## Custom empty-state styling

```css
.unixnotis-empty-label {
  text-transform: uppercase;
  letter-spacing: 0.35em;
  font-size: 12px;
  color: @unixnotis-muted;
}
```

## Popups with tighter spacing

```toml
[popups]
anchor = "top-right"
width = 320
spacing = 8
max_visible = 3
default_timeout_ms = 3500
critical_timeout_ms = 8000
```

## Force popups to a specific monitor

```toml
[panel]
output = "HDMI-A-1"

[popups]
output = "HDMI-A-1"
```

## Media filtering

```toml
[media]
include_browsers = false
allowlist = ["spotify", "vlc"]
denylist = ["playerctld"]
```

## Sound from a file

```toml
[sound]
default_file = "sounds/notify.ogg"
```

## Inhibit mode: drop everything while inhibited

```toml
[inhibit]
mode = "drop_all"
```

## Rules: silence a noisy app

```toml
[[rules]]
name = "quiet-slack"
app = "slack"
no_popup = true
silent = true
```

## Rules: force urgency

```toml
[[rules]]
name = "critical-alerts"
summary = "alert"
force_urgency = "critical"
expire_timeout_ms = 10000
```

## Custom stat from a command

```toml
[[widgets.stats]]
label = "Temp"
icon = "temperature-symbolic"
cmd = "sh -c 'sensors | awk \"/Package id 0/ { print $4 }\"'"
min_height = 72
```

## Network stat for a specific interface

```toml
[[widgets.stats]]
label = "Network"
icon = "network-wired-symbolic"
cmd = "builtin:net:enp3s0"
min_height = 72
```

## Custom card script (monospace)

```toml
[[widgets.cards]]
kind = "custom"
title = "Updates"
icon = "software-update-available-symbolic"
cmd = "sh -c 'checkupdates | wc -l'"
min_height = 120
monospace = true
```
