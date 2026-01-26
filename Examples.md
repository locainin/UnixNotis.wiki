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

## Panel empty-state styling

```css
.unixnotis-empty-label {
  text-transform: uppercase;
  letter-spacing: 0.35em;
  font-size: 12px;
  color: @unixnotis-muted;
}
```

## Simple Wi-Fi toggle

```toml
[[widgets.toggles]]
kind = "wifi"
label = "Wi-Fi"
icon = "network-wireless-signal-excellent-symbolic"
state_cmd = "nmcli radio wifi"
on_cmd = "nmcli radio wifi on"
off_cmd = "nmcli radio wifi off"
watch_cmd = "nmcli -t monitor"
```

## CPU stat widget

```toml
[[widgets.stats]]
label = "CPU"
icon = "utilities-system-monitor-symbolic"
cmd = "builtin:cpu"
min_height = 72
```

## Calendar card

```toml
[[widgets.cards]]
kind = "calendar"
title = "Calendar"
icon = "x-office-calendar-symbolic"
min_height = 180
```

