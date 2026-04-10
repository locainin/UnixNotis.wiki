# Example Four (Anime Styled)

![Example Four](images/ExampleFour.png)

This page contains the exact active local configuration, theme overrides, and widget scripts used for the screenshot above.

It uses local character art under `${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/assets/`.

Those image files are not provided here. This page is just an example of how the layout and card styling can be set up. Replace the art with any images that fit the same paths, or update the `url(...)` entries in `widgets.css` to match a different local setup.

<details>
<summary><strong>config.toml</strong></summary>


```toml
rules = []

[general]
dnd_default = false

[inhibit]
mode = "no_popups"

[popups]
anchor = "top-right"
width = 364
spacing = 14
max_visible = 4
default_timeout_ms = 5600
allow_click_through = false

[popups.margin]
top = 18
right = 18
bottom = 18
left = 18

[panel]
anchor = "right"
width = 420
# Let the compositor own the vertical span so the shell adapts better across displays
height = 95
keyboard_interactivity = "on-demand"
empty_text = "QUIET FEED"
# Keep the empty state closer to the widget deck so the lower half does not feel abandoned
empty_offset_top = 112
close_on_blur = false
close_on_click_outside = true
respect_work_area = true

[panel.margin]
top = 18
right = 14
bottom = 18
left = 14

[history]
max_entries = 240
max_active = 12
transient_to_history = false

[media]
enabled = true
layout = "carousel"
include_browsers = true
show_source = true
show_position = true
remote_art_policy = "native_only"

browser_tokens = [
    "firefox",
    "librewolf",
    "waterfox",
    "floorp",
    "brave",
    "chromium",
    "chrome",
    "vivaldi",
    "edge",
    "opera",
    "epiphany",
    "midori",
    "zen",
]
title_char_limit = 32

# whitelist and blacklist are accepted here on purpose
# the old allowlist and denylist names still work too
whitelist = []
blacklist = ["playerctld"]

[widgets]
toggle_tooltips = false

# Widget scripts do not need to wake every second while the panel sits open
# A slower cadence cuts CPU noise and still feels fresh for this layout
refresh_interval_ms = 4200
refresh_interval_slow_ms = 12000

# Sliders are turned off so the widget area can read like a curated dashboard
[widgets.volume]
enabled = false

[widgets.brightness]
enabled = false

[[widgets.toggles]]
enabled = true
kind = "wifi"
label = "Wi-Fi"
icon = "unixnotis-badge-a"
state_cmd = "nmcli radio wifi"
on_cmd = "nmcli radio wifi on"
off_cmd = "nmcli radio wifi off"
watch_cmd = "nmcli -t monitor"

[[widgets.toggles]]
enabled = true
kind = "bluetooth"
label = "Bluetooth"
icon = "unixnotis-badge-b"
state_cmd = "bluetoothctl show | grep -q 'Powered: yes'"
on_cmd = "rfkill unblock bluetooth; bluetoothctl power on"
off_cmd = "bluetoothctl power off"
watch_cmd = "dbus-monitor --system type=signal,sender=org.bluez"

[[widgets.toggles]]
enabled = true
kind = "airplane"
label = "Airplane"
icon = "unixnotis-badge-c"
state_cmd = """rfkill list all | awk '/Soft blocked:/ { seen=1; if ($3 != "yes") bad=1 } END { exit (seen && !bad) ? 0 : 1 }'"""
on_cmd = "rfkill block all"
off_cmd = "rfkill unblock all"
watch_cmd = "udevadm monitor --udev --subsystem-match=rfkill"

[[widgets.toggles]]
enabled = true
kind = "night"
label = "Blue Light"
icon = "unixnotis-badge-d"
state_cmd = "pgrep -x gammastep >/dev/null 2>&1"
on_cmd = "nohup gammastep -m wayland -l 0:0 -t 4500:4500 -P >/dev/null 2>&1 &"
off_cmd = "pkill -x gammastep >/dev/null 2>&1; gammastep -x >/dev/null 2>&1"

[[widgets.stats]]
enabled = true
label = "Pulse"
icon = "preferences-system-time-symbolic"
min_height = 78
plugin = { api_version = 1, command = "${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/unixnotis-session-stat", timeout_ms = 1200, max_output_bytes = 512 }

[[widgets.stats]]
enabled = true
label = "Heat"
icon = "utilities-system-monitor-symbolic"
min_height = 78
plugin = { api_version = 1, command = "${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/unixnotis-thermal-stat", timeout_ms = 1200, max_output_bytes = 512 }

[[widgets.stats]]
enabled = true
label = "Net"
icon = "network-wired-symbolic"
min_height = 78
plugin = { api_version = 1, command = "${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/unixnotis-net-rate-stat", timeout_ms = 1200, max_output_bytes = 512 }

[[widgets.stats]]
enabled = true
label = "Power"
icon = "battery-full-symbolic"
min_height = 78
plugin = { api_version = 1, command = "${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/unixnotis-power-stat", timeout_ms = 1200, max_output_bytes = 512 }

[[widgets.cards]]
enabled = true
kind = "story"
title = "Yukari Takeba"
min_height = 188
monospace = false
plugin = { api_version = 1, command = "${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/unixnotis-anime-card-1", timeout_ms = 1200, max_output_bytes = 1024 }

[[widgets.cards]]
enabled = true
kind = "story"
title = "Sekai Saionji"
min_height = 188
monospace = false
plugin = { api_version = 1, command = "${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/unixnotis-anime-card-2", timeout_ms = 1200, max_output_bytes = 1024 }

[[widgets.cards]]
enabled = true
kind = "story"
title = "Shiro"
min_height = 156
monospace = false
plugin = { api_version = 1, command = "${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/unixnotis-anime-card-3", timeout_ms = 1200, max_output_bytes = 1024 }

[[widgets.cards]]
enabled = true
kind = "studio"
title = "Studio Deck"
subtitle = "system pulse"
icon = "computer-symbolic"
min_height = 172
monospace = true
plugin = { api_version = 1, command = "${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/scripts/unixnotis-studio-card", timeout_ms = 1600, max_output_bytes = 2048 }

[sound]
enabled = true
default_name = "message-new-instant"

[theme]
base_css = "base.css"
popup_css = "popup.css"
panel_css = "panel.css"
widgets_css = "widgets.css"
media_css = "media.css"
border_width = 1
card_radius = 26
surface_alpha = 0.90
surface_strong_alpha = 0.97
card_alpha = 0.95
shadow_soft_alpha = 0.32
shadow_strong_alpha = 0.66
```

</details>

<details>
<summary><strong>base.css</strong></summary>


```css
/* Shared palette for a restrained midnight control center */

/* Base surfaces */
@define-color unixnotis-surface-base #08101d;
@define-color unixnotis-surface-strong-base #11192b;
@define-color unixnotis-card-base #161f33;

/* Main glass tones */
@define-color unixnotis-surface alpha(@unixnotis-surface-base, 0.90);
@define-color unixnotis-surface-strong alpha(@unixnotis-surface-strong-base, 0.97);
@define-color unixnotis-surface-soft alpha(#27324c, 0.62);
@define-color unixnotis-card alpha(@unixnotis-card-base, 0.96);

/* Text stays bright so the panel holds up over busy wallpapers */
@define-color unixnotis-text #f2f5fb;
@define-color unixnotis-muted #9da7bd;

/* Main accents lean wine, steel blue, and pale gold */
@define-color unixnotis-accent #8b7088;
@define-color unixnotis-accent-2 #74a7d2;
@define-color unixnotis-urgent #d86a76;
@define-color unixnotis-accent-3 #ccb27a;

/* Soft edge colors */
@define-color unixnotis-card-border alpha(#d5dced, 0.12);
@define-color unixnotis-outline alpha(#9cabca, 0.14);

/* Shadows stay broad so the glass cards feel lifted */
@define-color unixnotis-shadow-soft alpha(#000000, 0.32);
@define-color unixnotis-shadow-strong alpha(#000000, 0.66);

/* Glow helpers keep hover states lively without flooding the whole panel */
@define-color unixnotis-glow-pink alpha(@unixnotis-accent, 0.12);
@define-color unixnotis-glow-cyan alpha(@unixnotis-accent-2, 0.12);

/* Large shell gradients */
@define-color unixnotis-panel-grad-1 alpha(#09101c, 0.97);
@define-color unixnotis-panel-grad-2 alpha(#121a2d, 0.98);
@define-color unixnotis-panel-grad-3 alpha(#67495f, 0.20);

/* Notification and popup surfaces */
@define-color unixnotis-notification-bg-1 alpha(#151d31, 0.97);
@define-color unixnotis-notification-bg-2 alpha(#0e1526, 0.99);
@define-color unixnotis-popup-bg-1 #12192d;
@define-color unixnotis-popup-bg-2 #1a233d;

/* Small control pills */
@define-color unixnotis-pill-bg alpha(#171f36, 0.94);
@define-color unixnotis-pill-border alpha(#d5deef, 0.14);
@define-color unixnotis-pill-hover alpha(@unixnotis-accent, 0.18);

/* Action states */
@define-color unixnotis-action-bg alpha(#151d31, 0.94);
@define-color unixnotis-action-bg-hover alpha(@unixnotis-accent-2, 0.14);
@define-color unixnotis-action-bg-active alpha(@unixnotis-accent-2, 0.22);

@define-color unixnotis-popup-action-bg alpha(#1a203b, 0.94);
@define-color unixnotis-popup-action-hover alpha(@unixnotis-accent, 0.18);
@define-color unixnotis-popup-action-active alpha(@unixnotis-accent, 0.30);

/* Global windows stay transparent and let the shell card do the work */
.unixnotis-panel-window,
.unixnotis-popup-window {
  background: transparent;
  font-family: "Noto Sans", "JetBrainsMono Nerd Font Propo", "FiraCode Nerd Font Propo", sans-serif;
}
```

</details>

<details>
<summary><strong>panel.css</strong></summary>


```css
/* Main control center shell */
.unixnotis-panel {
  background-image:
    radial-gradient(circle at 72% 100%, alpha(@unixnotis-accent, 0.12), transparent 34%),
    linear-gradient(180deg, alpha(#ffffff, 0.05), transparent 12%, transparent 78%, alpha(#ffffff, 0.02) 100%),
    linear-gradient(168deg, @unixnotis-panel-grad-1 0%, @unixnotis-panel-grad-2 58%, @unixnotis-panel-grad-3 100%);
  color: @unixnotis-text;
  border-radius: 28px;
  /* The shell should read as one calm object instead of several glowing layers */
  padding: 12px;
  border: 1px solid alpha(@unixnotis-outline, 0.72);
  box-shadow:
    0 34px 72px -44px @unixnotis-shadow-strong,
    0 18px 34px -28px @unixnotis-shadow-soft,
    inset 0 1px 0 alpha(#ffffff, 0.06),
    inset 0 0 0 1px alpha(#ffffff, 0.03);
  background-repeat: no-repeat;
  background-size: auto, auto, auto;
  background-position: 72% 100%, center, center;
}

/* Header stays crisp and quiet so the widget deck can do the talking */
.unixnotis-panel-header {
  margin-bottom: 12px;
  padding: 10px 10px;
  border-radius: 18px;
  background-image:
    linear-gradient(180deg, alpha(#ffffff, 0.04), transparent 36%),
    linear-gradient(164deg, alpha(#1b2438, 0.96), alpha(#121a2b, 0.99));
  border: 1px solid alpha(@unixnotis-outline, 0.22);
  box-shadow:
    0 18px 30px -26px @unixnotis-shadow-soft,
    inset 0 1px 0 alpha(#ffffff, 0.06);
}

.unixnotis-panel-header-top,
.unixnotis-panel-title-row {
  min-height: 26px;
}

.unixnotis-panel-title-stack {
  min-width: 0;
}

.unixnotis-panel-title {
  font-family: "SF Pro Display", "Inter", "Cantarell", "Noto Sans", sans-serif;
  font-weight: 800;
  font-size: 15px;
  letter-spacing: 0.10em;
  text-transform: uppercase;
}

.unixnotis-panel-count {
  background-image:
    radial-gradient(circle at 24% 24%, alpha(@unixnotis-accent-2, 0.20), transparent 40%),
    linear-gradient(155deg, alpha(@unixnotis-accent, 0.30), alpha(@unixnotis-accent-2, 0.22));
  color: @unixnotis-text;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.04em;
  border-radius: 999px;
  padding: 2px 7px;
  border: 1px solid alpha(@unixnotis-accent, 0.42);
  min-width: 24px;
  box-shadow:
    0 0 18px -12px alpha(@unixnotis-glow-cyan, 0.40),
    inset 0 0 0 1px alpha(#ffffff, 0.06);
}

.unixnotis-panel-actions,
.unixnotis-panel-action-group {
  border-radius: 999px;
}

.unixnotis-panel-action {
  background-image: linear-gradient(180deg, alpha(#1b2437, 0.96), alpha(#101728, 0.98));
  color: @unixnotis-text;
  border-radius: 999px;
  padding: 4px 8px;
  border: 1px solid alpha(@unixnotis-outline, 0.20);
  min-height: 28px;
  box-shadow:
    0 10px 18px -18px @unixnotis-shadow-soft,
    inset 0 1px 0 alpha(#ffffff, 0.05);
  font-size: 12px;
}

.unixnotis-panel-action-focus,
.unixnotis-panel-action-muted {
  min-width: 44px;
}

.unixnotis-panel-action-primary {
  min-width: 40px;
}

.unixnotis-panel-action-search {
  min-width: 24px;
  background-image: linear-gradient(180deg, alpha(#202942, 0.94), alpha(#11192a, 0.98));
  border-color: alpha(@unixnotis-outline, 0.24);
}

.unixnotis-panel-action-with-icon {
  padding-left: 5px;
  padding-right: 5px;
}

.unixnotis-panel-action-content {
  min-height: 16px;
}

.unixnotis-panel-action-glyph {
  min-width: 10px;
  min-height: 10px;
}

.unixnotis-panel-action-label {
  font-family: "SF Pro Text", "Inter", "Cantarell", "Noto Sans", sans-serif;
  font-weight: 700;
  letter-spacing: 0.02em;
  font-size: 11px;
  text-transform: none;
}

.unixnotis-panel-action:hover {
  background-image: linear-gradient(180deg, alpha(#212b40, 0.96), alpha(#141c2e, 0.98));
  border-color: alpha(@unixnotis-accent-2, 0.24);
  box-shadow:
    0 12px 20px -18px @unixnotis-shadow-soft,
    inset 0 1px 0 alpha(#ffffff, 0.05);
}

.unixnotis-panel-action:checked {
  background-image: linear-gradient(180deg, alpha(#23304a, 0.98), alpha(#172032, 1.00));
  border-color: alpha(@unixnotis-accent-2, 0.28);
}

.unixnotis-panel-action-icon {
  min-width: 18px;
  min-height: 18px;
  padding: 0;
}

.unixnotis-panel-action-close {
  margin-left: 4px;
  background-image: linear-gradient(180deg, alpha(#1a2234, 0.92), alpha(#12192a, 0.96));
  border-color: alpha(@unixnotis-outline, 0.20);
}

.unixnotis-panel-action-close:hover {
  background-image: linear-gradient(180deg, alpha(#26202e, 0.92), alpha(#1a1824, 0.96));
}

.unixnotis-panel-search-revealer {
  /* The wrapper must stay invisible when search is collapsed */
  margin-top: 8px;
  min-height: 0;
  padding: 0;
  background: transparent;
  border: none;
  box-shadow: none;
}

.unixnotis-panel-search {
  min-height: 24px;
  border-radius: 999px;
  background-image: linear-gradient(180deg, alpha(#0d1322, 0.86), alpha(#101829, 0.94));
  border: 1px solid alpha(@unixnotis-accent-2, 0.20);
  padding: 0 10px;
  box-shadow:
    inset 0 1px 0 alpha(#ffffff, 0.04),
    0 10px 16px -20px alpha(#000000, 0.34);
}

.unixnotis-panel-search:focus-within {
  border-color: alpha(@unixnotis-accent-2, 0.28);
  box-shadow:
    inset 0 0 0 1px alpha(#ffffff, 0.04),
    0 0 18px -16px @unixnotis-glow-cyan;
}

.unixnotis-panel-close,
.unixnotis-popup-close {
  background: alpha(#090c16, 0.54);
  border-radius: 999px;
  border: 1px solid alpha(@unixnotis-accent, 0.18);
  padding: 2px;
  min-width: 20px;
  min-height: 20px;
  box-shadow: 0 0 16px -14px @unixnotis-glow-pink;
}

.unixnotis-panel-close:hover,
.unixnotis-popup-close:hover {
  background: alpha(@unixnotis-urgent, 0.22);
  border-color: alpha(@unixnotis-urgent, 0.60);
}

/* The center does not benefit from generic GTK separators in this theme */
.unixnotis-panel separator,
.unixnotis-panel separator.horizontal,
.unixnotis-panel separator.vertical {
  min-width: 0;
  min-height: 0;
  padding: 0;
  margin: 0;
  background: transparent;
  border: none;
  opacity: 0;
}

.unixnotis-panel-list {
  background: transparent;
  padding-top: 4px;
  padding-bottom: 14px;
}

.unixnotis-panel-list row {
  background: transparent;
  padding: 0;
  margin: 0;
}

/* App pills group the history without adding hard separators */
.unixnotis-group {
  background: transparent;
  /* Groups need a little more pause so the lower list does not collapse together */
  margin-bottom: 10px;
}

.unixnotis-group-header {
  background-image:
    linear-gradient(180deg, alpha(#26324d, 0.92), alpha(#1b2438, 0.96));
  color: @unixnotis-text;
  border-radius: 999px;
  padding: 6px 10px;
  border: 1px solid alpha(@unixnotis-outline, 0.22);
  box-shadow:
    0 12px 18px -20px @unixnotis-shadow-soft,
    inset 0 1px 0 alpha(#ffffff, 0.05);
  outline: none;
}

.unixnotis-group-header:hover {
  background-image: linear-gradient(180deg, alpha(#2b3753, 0.94), alpha(#1f293f, 0.98));
}

.unixnotis-group-header:focus,
.unixnotis-group-header:active,
.unixnotis-panel-list row:selected,
.unixnotis-panel-list row:focus,
.unixnotis-panel-list row:active {
  background: transparent;
  outline: none;
  box-shadow: none;
}

.unixnotis-group-title {
  font-family: "JetBrainsMono Nerd Font Propo", "Noto Sans", sans-serif;
  font-weight: 700;
  font-size: 11px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.unixnotis-group-count {
  background-image:
    radial-gradient(circle at 24% 24%, alpha(@unixnotis-accent-2, 0.10), transparent 40%),
    linear-gradient(160deg, alpha(@unixnotis-accent, 0.22), alpha(@unixnotis-accent-2, 0.18));
  color: @unixnotis-text;
  border-radius: 999px;
  padding: 1px 6px;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.06em;
  border: 1px solid alpha(@unixnotis-accent, 0.32);
  min-width: 18px;
}

.unixnotis-group-chevron {
  color: @unixnotis-muted;
}

.unixnotis-group-cards {
  margin-top: 9px;
}

.unixnotis-group.collapsed .unixnotis-group-cards {
  margin-left: 4px;
  margin-right: 4px;
  padding-bottom: 2px;
}

.unixnotis-group.collapsed .unixnotis-panel-card {
  margin-bottom: 6px;
}

.unixnotis-group .unixnotis-panel-card {
  margin-left: 10px;
}

/* Notification cards keep the list softer than the widget shell */
.unixnotis-panel-card {
  background-image:
    linear-gradient(180deg, alpha(#ffffff, 0.03), transparent 22%),
    linear-gradient(168deg, @unixnotis-notification-bg-1, @unixnotis-notification-bg-2);
  border: 1px solid @unixnotis-card-border;
  border-radius: 22px;
  padding: 13px 14px;
  margin-bottom: 11px;
  box-shadow:
    0 18px 28px -26px @unixnotis-shadow-strong,
    inset 0 1px 0 alpha(#ffffff, 0.05);
}

.unixnotis-panel-card.stacked {
  box-shadow:
    0 8px 0 -4px alpha(@unixnotis-accent, 0.16),
    0 16px 0 -8px alpha(@unixnotis-accent, 0.10),
    0 24px 30px -24px @unixnotis-shadow-soft;
}

.unixnotis-stack-ghost {
  background-image: linear-gradient(165deg, alpha(@unixnotis-notification-bg-1, 0.84), alpha(@unixnotis-notification-bg-2, 0.82));
  border-radius: 18px;
  min-height: 30px;
  opacity: 0.68;
  margin-left: 12px;
  margin-right: 12px;
  margin-top: -18px;
  border: 1px solid alpha(@unixnotis-card-border, 0.68);
}

.unixnotis-stack-ghost-2 {
  min-height: 26px;
  opacity: 0.44;
  margin-left: 20px;
  margin-right: 20px;
  margin-top: -20px;
}

.unixnotis-panel-card.active {
  box-shadow:
    0 0 0 1px alpha(@unixnotis-accent-2, 0.24),
    0 14px 26px -20px @unixnotis-shadow-strong,
    0 0 26px -22px @unixnotis-glow-cyan;
}

.unixnotis-panel-card.critical {
  box-shadow:
    0 0 0 1px alpha(@unixnotis-urgent, 0.34),
    0 14px 26px -20px @unixnotis-shadow-strong,
    0 0 24px -20px alpha(@unixnotis-urgent, 0.32);
}

/* Empty state reads like a deliberate pause, not a missing area */
.unixnotis-empty {
  min-height: 220px;
  margin-top: 18px;
  background: transparent;
  border: none;
  box-shadow: none;
}

.unixnotis-empty-label {
  color: alpha(@unixnotis-text, 0.68);
  font-family: "SF Pro Display", "Inter", "Cantarell", "Noto Sans", sans-serif;
  font-weight: 800;
  font-size: 12px;
  letter-spacing: 0.42em;
  text-transform: uppercase;
  text-shadow: 0 0 18px alpha(@unixnotis-glow-pink, 0.18);
  opacity: 0.72;
}

.unixnotis-panel-app {
  font-weight: 700;
  font-size: 15px;
}

.unixnotis-panel-summary {
  font-size: 13px;
}

.unixnotis-panel-body {
  color: @unixnotis-muted;
  font-size: 12px;
}

.unixnotis-panel-icon {
  margin-right: 8px;
}

.unixnotis-notification-actions {
  margin-top: 4px;
}

.unixnotis-notification-action {
  background-image: linear-gradient(160deg, alpha(@unixnotis-surface-soft, 0.88), alpha(@unixnotis-surface, 0.94));
  color: @unixnotis-text;
  border-radius: 11px;
  padding: 4px 10px;
  border: 1px solid alpha(@unixnotis-accent, 0.16);
  min-height: 28px;
  font-size: 13px;
}

.unixnotis-notification-action:hover {
  background-image: linear-gradient(160deg, alpha(@unixnotis-accent, 0.16), alpha(@unixnotis-accent-2, 0.16));
  border-color: alpha(@unixnotis-accent, 0.42);
}
```

</details>

<details>
<summary><strong>popup.css</strong></summary>


```css
/* Toast cards use the same palette but stay lighter than the full panel */

.unixnotis-popup-close {
  background: alpha(#090c16, 0.62);
  border-radius: 999px;
  border: 1px solid alpha(@unixnotis-accent, 0.22);
  padding: 3px;
  min-width: 24px;
  min-height: 24px;
  box-shadow:
    0 0 16px -12px @unixnotis-glow-pink,
    inset 0 0 0 1px alpha(#ffffff, 0.04);
}

.unixnotis-popup-close:hover {
  background: alpha(@unixnotis-urgent, 0.22);
  border-color: alpha(@unixnotis-urgent, 0.60);
}

.unixnotis-popup-stack {
  padding: 10px;
  border-radius: 18px;
  background: transparent;
}

.unixnotis-popup-revealer {
  background: transparent;
}

.unixnotis-popup-card {
  background-image:
    radial-gradient(circle at 18% 16%, alpha(@unixnotis-accent-2, 0.16), transparent 28%),
    radial-gradient(circle at 84% 82%, alpha(@unixnotis-accent, 0.12), transparent 32%),
    linear-gradient(155deg, @unixnotis-popup-bg-1, @unixnotis-popup-bg-2);
  color: @unixnotis-text;
  border-radius: 22px;
  padding: 15px 16px;
  border: 1px solid alpha(@unixnotis-card-border, 0.92);
  box-shadow:
    0 24px 36px -20px @unixnotis-shadow-strong,
    0 12px 20px -16px @unixnotis-shadow-soft,
    0 0 20px -18px @unixnotis-glow-pink,
    inset 0 0 0 1px alpha(#ffffff, 0.05);
}

.unixnotis-popup-card.critical {
  border-left: 3px solid @unixnotis-urgent;
  box-shadow:
    0 24px 36px -20px @unixnotis-shadow-strong,
    0 12px 20px -16px @unixnotis-shadow-soft,
    0 0 24px -18px alpha(@unixnotis-urgent, 0.28),
    inset 0 0 0 1px alpha(#ffffff, 0.04);
}

.unixnotis-popup-header-row {
  margin-bottom: 8px;
  padding-bottom: 8px;
  border-bottom: 1px solid alpha(@unixnotis-card-border, 0.26);
}

.unixnotis-popup-header {
  font-family: "JetBrainsMono Nerd Font Propo", "Noto Sans", sans-serif;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.unixnotis-popup-summary {
  font-weight: 800;
  font-size: 14px;
  margin-top: 4px;
}

.unixnotis-popup-icon {
  margin-right: 8px;
  min-width: 18px;
  min-height: 18px;
}

.unixnotis-popup-body {
  color: @unixnotis-muted;
  font-size: 13px;
  margin-top: 2px;
}

.unixnotis-popup-actions {
  margin-top: 10px;
}

.unixnotis-popup-action {
  background-image:
    radial-gradient(circle at 18% 18%, alpha(#ffffff, 0.05), transparent 34%),
    linear-gradient(160deg, @unixnotis-popup-action-bg, alpha(@unixnotis-surface, 0.94));
  color: @unixnotis-text;
  border-radius: 13px;
  padding: 5px 11px;
  border: 1px solid alpha(@unixnotis-outline, 0.28);
  font-size: 13px;
  box-shadow:
    0 10px 16px -14px @unixnotis-shadow-soft,
    inset 0 0 0 1px alpha(#ffffff, 0.05);
}

.unixnotis-popup-action:hover {
  background-image: linear-gradient(160deg, @unixnotis-popup-action-hover, alpha(@unixnotis-accent-2, 0.16));
  border-color: alpha(@unixnotis-accent, 0.46);
  box-shadow:
    0 12px 18px -14px @unixnotis-shadow-soft,
    0 0 18px -16px @unixnotis-glow-pink,
    inset 0 0 0 1px alpha(#ffffff, 0.05);
}

.unixnotis-popup-action:checked {
  background-image: linear-gradient(160deg, @unixnotis-popup-action-active, alpha(@unixnotis-accent-2, 0.22));
}
```

</details>

<details>
<summary><strong>widgets.css</strong></summary>


```css
/* Widgets now lean on stats, cards, and the media row */

/* Disabled quick controls must fully collapse so they never leave a ghost rail */
.unixnotis-quick-controls {
  margin: 0;
  min-height: 0;
  padding: 0;
  background: transparent;
  border: none;
  box-shadow: none;
}

.unixnotis-quick-controls > * {
  margin: 0;
  min-height: 0;
  padding: 0;
  background: transparent;
  border: none;
  box-shadow: none;
}

/* Shared trays separate the dashboard into readable bands without looking like nested cards */
.unixnotis-toggle-section,
.unixnotis-stat-section,
.unixnotis-card-section {
  margin-bottom: 10px;
  margin-left: 0;
  margin-right: 0;
  background-image: linear-gradient(180deg, alpha(#161f32, 0.54), alpha(#0f1524, 0.22));
  border: 1px solid alpha(@unixnotis-outline, 0.08);
  border-radius: 20px;
  padding: 8px;
  box-shadow:
    inset 0 1px 0 alpha(#ffffff, 0.03),
    0 16px 24px -30px alpha(#000000, 0.34);
}

/* The media wrapper must stay invisible when no player is active */
.unixnotis-media-container {
  margin-bottom: 10px;
  margin-left: 0;
  margin-right: 0;
  min-height: 0;
  padding: 0;
  background: transparent;
  border: none;
  box-shadow: none;
}

/*
 * Toggle grid
 *
 * Keep the controls in the same visual family as the stat cards
 */

.unixnotis-toggle-grid {
  padding: 0;
}

/* The idle tile should stay dark enough that enabled tiles immediately pop */
.unixnotis-toggle {
  min-height: 56px;
  min-width: 82px;
  margin: 0;
  padding: 0 10px;
  border-radius: 18px;
  border: 1px solid alpha(#d9e0f0, 0.08);
  color: alpha(@unixnotis-text, 0.80);
  background-image:
    linear-gradient(180deg, alpha(#ffffff, 0.05) 0%, transparent 34%, alpha(#05070d, 0.20) 100%),
    linear-gradient(160deg, alpha(#1d2740, 0.98), alpha(#101726, 1.00));
  transition:
    border-color 150ms ease,
    box-shadow 150ms ease,
    background-image 180ms ease,
    color 150ms ease;
  box-shadow:
    0 16px 24px -22px alpha(#000000, 0.52),
    inset 0 1px 0 alpha(#ffffff, 0.05),
    inset 0 -1px 0 alpha(#03050b, 0.36);
}

/* Hover should feel lifted without competing with the enabled state */
.unixnotis-toggle:hover {
  color: alpha(@unixnotis-text, 0.90);
  border-color: alpha(#dfe7f8, 0.14);
  background-image:
    linear-gradient(180deg, alpha(#ffffff, 0.07) 0%, transparent 32%, alpha(#05070d, 0.18) 100%),
    linear-gradient(160deg, alpha(#232f4d, 0.98), alpha(#131c2f, 1.00));
  box-shadow:
    0 18px 26px -22px alpha(#000000, 0.58),
    inset 0 1px 0 alpha(#ffffff, 0.07),
    inset 0 -1px 0 alpha(#03050b, 0.34);
}

/* Press feedback needs to read even before the command completes */
.unixnotis-toggle:active {
  border-color: alpha(#e6edf9, 0.18);
  background-image:
    linear-gradient(180deg, alpha(#ffffff, 0.03) 0%, transparent 26%, alpha(#02040a, 0.24) 100%),
    linear-gradient(160deg, alpha(#182033, 0.98), alpha(#0d1320, 1.00));
  box-shadow:
    0 10px 16px -18px alpha(#000000, 0.44),
    inset 0 2px 5px alpha(#02040a, 0.34),
    inset 0 1px 0 alpha(#ffffff, 0.03);
}

/* Enabled tiles get a brighter rim and more depth so the state is obvious */
.unixnotis-toggle:checked {
  color: alpha(@unixnotis-text, 0.98);
  border-color: alpha(#eef4ff, 0.18);
  background-image:
    radial-gradient(circle at 82% 18%, alpha(#ffffff, 0.09), transparent 34%),
    linear-gradient(180deg, alpha(#ffffff, 0.08) 0%, transparent 36%, alpha(#02040a, 0.16) 100%),
    linear-gradient(155deg, alpha(#32435d, 0.98), alpha(#1a2438, 1.00));
  box-shadow:
    0 18px 28px -20px alpha(#000000, 0.54),
    inset 0 1px 0 alpha(#ffffff, 0.10),
    inset 0 -1px 0 alpha(#02040a, 0.26),
    inset 0 0 0 1px alpha(#ffffff, 0.03);
}

/* Checked press feedback keeps the button looking physically engaged */
.unixnotis-toggle:checked:active {
  box-shadow:
    0 12px 18px -18px alpha(#000000, 0.44),
    inset 0 3px 7px alpha(#02040a, 0.28),
    inset 0 1px 0 alpha(#ffffff, 0.06),
    inset 0 0 0 1px alpha(#ffffff, 0.02);
}

.unixnotis-toggle.unixnotis-toggle-kind-wifi {
  background-image:
    radial-gradient(circle at 18% 18%, alpha(#77a7d6, 0.12), transparent 40%),
    linear-gradient(180deg, alpha(#ffffff, 0.05) 0%, transparent 34%, alpha(#05070d, 0.20) 100%),
    linear-gradient(160deg, alpha(#1d2942, 0.98), alpha(#101726, 1.00));
  border-color: alpha(#77a7d6, 0.14);
}

.unixnotis-toggle.unixnotis-toggle-kind-wifi:checked {
  background-image:
    radial-gradient(circle at 18% 20%, alpha(#77a7d6, 0.30), transparent 44%),
    radial-gradient(circle at 82% 18%, alpha(#c9e2ff, 0.12), transparent 30%),
    linear-gradient(180deg, alpha(#cce2ff, 0.08) 0%, transparent 36%, alpha(#06111d, 0.14) 100%),
    linear-gradient(155deg, alpha(#36507a, 0.98), alpha(#18263d, 1.00));
  border-color: alpha(#8fc2ff, 0.38);
  box-shadow:
    0 18px 28px -20px alpha(#24415f, 0.58),
    0 0 24px -20px alpha(#77a7d6, 0.62),
    inset 0 1px 0 alpha(#ffffff, 0.12),
    inset 0 -1px 0 alpha(#06111d, 0.24),
    inset 0 0 0 1px alpha(#b6d7ff, 0.06);
}

.unixnotis-toggle.unixnotis-toggle-kind-bluetooth {
  background-image:
    radial-gradient(circle at 18% 18%, alpha(#8db8f0, 0.12), transparent 40%),
    linear-gradient(180deg, alpha(#ffffff, 0.05) 0%, transparent 34%, alpha(#05070d, 0.20) 100%),
    linear-gradient(160deg, alpha(#1d2842, 0.98), alpha(#101726, 1.00));
  border-color: alpha(#8db8f0, 0.14);
}

.unixnotis-toggle.unixnotis-toggle-kind-bluetooth:checked {
  background-image:
    radial-gradient(circle at 18% 20%, alpha(#8db8f0, 0.30), transparent 44%),
    radial-gradient(circle at 82% 18%, alpha(#d8ecff, 0.12), transparent 30%),
    linear-gradient(180deg, alpha(#d8ecff, 0.08) 0%, transparent 36%, alpha(#06111d, 0.14) 100%),
    linear-gradient(155deg, alpha(#35537f, 0.98), alpha(#19273d, 1.00));
  border-color: alpha(#9dcbff, 0.38);
  box-shadow:
    0 18px 28px -20px alpha(#22466c, 0.58),
    0 0 24px -20px alpha(#8db8f0, 0.64),
    inset 0 1px 0 alpha(#ffffff, 0.12),
    inset 0 -1px 0 alpha(#06111d, 0.24),
    inset 0 0 0 1px alpha(#c3e2ff, 0.06);
}

.unixnotis-toggle.unixnotis-toggle-kind-airplane {
  background-image:
    radial-gradient(circle at 18% 18%, alpha(#b691d7, 0.12), transparent 40%),
    linear-gradient(180deg, alpha(#ffffff, 0.05) 0%, transparent 34%, alpha(#05070d, 0.20) 100%),
    linear-gradient(160deg, alpha(#251f43, 0.98), alpha(#121524, 1.00));
  border-color: alpha(#b691d7, 0.14);
}

.unixnotis-toggle.unixnotis-toggle-kind-airplane:checked {
  background-image:
    radial-gradient(circle at 18% 20%, alpha(#b691d7, 0.30), transparent 44%),
    radial-gradient(circle at 82% 18%, alpha(#f1dfff, 0.10), transparent 30%),
    linear-gradient(180deg, alpha(#e8d5ff, 0.08) 0%, transparent 36%, alpha(#0e0a18, 0.14) 100%),
    linear-gradient(155deg, alpha(#4a3868, 0.98), alpha(#251d39, 1.00));
  border-color: alpha(#c7a6e7, 0.38);
  box-shadow:
    0 18px 28px -20px alpha(#3d275b, 0.58),
    0 0 24px -20px alpha(#b691d7, 0.62),
    inset 0 1px 0 alpha(#ffffff, 0.11),
    inset 0 -1px 0 alpha(#0e0a18, 0.24),
    inset 0 0 0 1px alpha(#ecdfff, 0.05);
}

.unixnotis-toggle.unixnotis-toggle-kind-night {
  background-image:
    radial-gradient(circle at 18% 18%, alpha(#d6c08b, 0.13), transparent 40%),
    linear-gradient(180deg, alpha(#ffffff, 0.05) 0%, transparent 34%, alpha(#05070d, 0.20) 100%),
    linear-gradient(160deg, alpha(#30283a, 0.98), alpha(#181a2a, 1.00));
  border-color: alpha(#d6c08b, 0.15);
}

.unixnotis-toggle.unixnotis-toggle-kind-night:checked {
  background-image:
    radial-gradient(circle at 18% 20%, alpha(#d6c08b, 0.34), transparent 44%),
    radial-gradient(circle at 82% 18%, alpha(#fff0c8, 0.12), transparent 30%),
    linear-gradient(180deg, alpha(#fff0c8, 0.08) 0%, transparent 36%, alpha(#14110a, 0.14) 100%),
    linear-gradient(155deg, alpha(#5a4a35, 0.98), alpha(#2b2a32, 1.00));
  border-color: alpha(#e0ca92, 0.42);
  box-shadow:
    0 18px 28px -20px alpha(#4e402b, 0.58),
    0 0 24px -20px alpha(#d6c08b, 0.66),
    inset 0 1px 0 alpha(#ffffff, 0.12),
    inset 0 -1px 0 alpha(#14110a, 0.24),
    inset 0 0 0 1px alpha(#fff0c8, 0.05);
}

.unixnotis-toggle-content,
.unixnotis-toggle > box {
  padding-top: 4px;
  padding-bottom: 4px;
}

/* The icon badge works as the first state cue when scanning the row */
.unixnotis-toggle image,
.unixnotis-toggle-icon {
  opacity: 1;
  min-width: 19px;
  min-height: 19px;
  margin: 0 7px 0 0;
  padding: 4px;
  border-radius: 999px;
  color: alpha(@unixnotis-text, 0.88);
  background-image:
    linear-gradient(180deg, alpha(#ffffff, 0.06), transparent 40%),
    linear-gradient(180deg, alpha(#2b3750, 0.82), alpha(#161f31, 0.90));
  border: 1px solid alpha(#d5dced, 0.06);
  box-shadow:
    inset 0 1px 0 alpha(#ffffff, 0.05),
    inset 0 -1px 0 alpha(#02040a, 0.24),
    0 10px 14px -16px alpha(#000000, 0.34);
  -gtk-icon-size: 13px;
  -gtk-icon-style: symbolic;
}

/* The label should stay readable while leaving room for the glow work */
.unixnotis-toggle label,
.unixnotis-toggle-label {
  opacity: 1;
  margin: 0;
  padding: 0;
  font-family: "SF Pro Text", "Inter", "Cantarell", "Noto Sans", sans-serif;
  font-size: 12px;
  font-weight: 650;
  letter-spacing: 0.00em;
  text-transform: none;
  color: alpha(@unixnotis-text, 0.88);
}

.unixnotis-toggle:not(:checked) label,
.unixnotis-toggle:not(:checked) .unixnotis-toggle-label {
  color: alpha(@unixnotis-text, 0.74);
}

.unixnotis-toggle:checked label,
.unixnotis-toggle:checked .unixnotis-toggle-label {
  color: alpha(@unixnotis-text, 0.98);
}

.unixnotis-toggle:checked image,
.unixnotis-toggle:checked .unixnotis-toggle-icon {
  color: alpha(@unixnotis-text, 0.98);
  background-image:
    linear-gradient(180deg, alpha(#ffffff, 0.10), transparent 42%),
    linear-gradient(180deg, alpha(#3a4d70, 0.88), alpha(#1b273c, 0.92));
  border-color: alpha(#e6eefc, 0.10);
  box-shadow:
    inset 0 1px 0 alpha(#ffffff, 0.08),
    inset 0 -1px 0 alpha(#02040a, 0.20),
    0 12px 16px -16px alpha(#000000, 0.36);
}

.unixnotis-toggle:not(:checked) image,
.unixnotis-toggle:not(:checked) .unixnotis-toggle-icon {
  color: alpha(@unixnotis-text, 0.58);
}

.unixnotis-toggle.unixnotis-toggle-kind-wifi image,
.unixnotis-toggle.unixnotis-toggle-kind-wifi .unixnotis-toggle-icon {
  color: alpha(#8fc2ff, 0.88);
  background-image:
    linear-gradient(180deg, alpha(#cfe6ff, 0.06), transparent 40%),
    linear-gradient(180deg, alpha(#2a3953, 0.86), alpha(#182234, 0.92));
}

.unixnotis-toggle.unixnotis-toggle-kind-wifi:checked image,
.unixnotis-toggle.unixnotis-toggle-kind-wifi:checked .unixnotis-toggle-icon {
  color: alpha(#f4f9ff, 0.98);
  background-image:
    linear-gradient(180deg, alpha(#d8ebff, 0.18), transparent 42%),
    linear-gradient(180deg, alpha(#4c709d, 0.90), alpha(#223553, 0.94));
  border-color: alpha(#b6d7ff, 0.22);
}

.unixnotis-toggle.unixnotis-toggle-kind-bluetooth image,
.unixnotis-toggle.unixnotis-toggle-kind-bluetooth .unixnotis-toggle-icon {
  color: alpha(#9dcbff, 0.88);
  background-image:
    linear-gradient(180deg, alpha(#dff0ff, 0.06), transparent 40%),
    linear-gradient(180deg, alpha(#2c3a55, 0.86), alpha(#182335, 0.92));
}

.unixnotis-toggle.unixnotis-toggle-kind-bluetooth:checked image,
.unixnotis-toggle.unixnotis-toggle-kind-bluetooth:checked .unixnotis-toggle-icon {
  color: alpha(#f6fbff, 0.98);
  background-image:
    linear-gradient(180deg, alpha(#dff0ff, 0.18), transparent 42%),
    linear-gradient(180deg, alpha(#4b78aa, 0.90), alpha(#213857, 0.94));
  border-color: alpha(#c3e2ff, 0.22);
}

.unixnotis-toggle.unixnotis-toggle-kind-airplane image,
.unixnotis-toggle.unixnotis-toggle-kind-airplane .unixnotis-toggle-icon {
  color: alpha(#c7a6e7, 0.88);
  background-image:
    linear-gradient(180deg, alpha(#f1e2ff, 0.06), transparent 40%),
    linear-gradient(180deg, alpha(#382f54, 0.86), alpha(#1d2235, 0.92));
}

.unixnotis-toggle.unixnotis-toggle-kind-airplane:checked image,
.unixnotis-toggle.unixnotis-toggle-kind-airplane:checked .unixnotis-toggle-icon {
  color: alpha(#fcf6ff, 0.98);
  background-image:
    linear-gradient(180deg, alpha(#f1e2ff, 0.16), transparent 42%),
    linear-gradient(180deg, alpha(#6a5390, 0.90), alpha(#33284b, 0.94));
  border-color: alpha(#ecdfff, 0.20);
}

.unixnotis-toggle.unixnotis-toggle-kind-night image,
.unixnotis-toggle.unixnotis-toggle-kind-night .unixnotis-toggle-icon {
  color: alpha(#e0ca92, 0.90);
  background-image:
    linear-gradient(180deg, alpha(#fff2d0, 0.06), transparent 40%),
    linear-gradient(180deg, alpha(#493f47, 0.86), alpha(#242332, 0.92));
}

.unixnotis-toggle.unixnotis-toggle-kind-night:checked image,
.unixnotis-toggle.unixnotis-toggle-kind-night:checked .unixnotis-toggle-icon {
  color: alpha(#fffdf5, 0.98);
  background-image:
    linear-gradient(180deg, alpha(#fff2d0, 0.18), transparent 42%),
    linear-gradient(180deg, alpha(#7b6645, 0.90), alpha(#3a332f, 0.94));
  border-color: alpha(#fff0c8, 0.22);
}

/* The slider should read more like a native control strip than a raw GTK row */
.unixnotis-quick-slider {
  padding: 8px 10px;
  min-height: 54px;
  background-image:
    radial-gradient(circle at 14% 22%, alpha(@unixnotis-accent-2, 0.12), transparent 28%),
    linear-gradient(165deg, alpha(@unixnotis-surface-soft, 0.94), alpha(@unixnotis-surface, 0.98));
}

.unixnotis-quick-slider-icon {
  background-image: linear-gradient(150deg, alpha(@unixnotis-surface, 0.90), alpha(@unixnotis-surface-soft, 0.74));
  border-radius: 12px;
  padding: 5px;
  border: 1px solid alpha(@unixnotis-outline, 0.48);
  box-shadow:
    0 8px 14px -12px alpha(#000000, 0.46),
    inset 0 0 0 1px alpha(#ffffff, 0.05);
}

.unixnotis-quick-slider-brightness .unixnotis-quick-slider-icon {
  color: alpha(@unixnotis-accent-2, 0.94);
  border-color: alpha(@unixnotis-accent-2, 0.28);
}

.unixnotis-quick-slider-value {
  color: alpha(@unixnotis-text, 0.74);
  font-size: 12px;
  letter-spacing: 0.02em;
}

.unixnotis-quick-slider-scale trough {
  min-height: 5px;
  background-image: linear-gradient(90deg, alpha(#05070d, 0.46), alpha(#0f1422, 0.26));
}

.unixnotis-quick-slider-scale highlight {
  background-image: linear-gradient(90deg, alpha(@unixnotis-accent-2, 0.82), alpha(@unixnotis-accent, 0.66));
}

.unixnotis-quick-slider-scale slider {
  min-width: 14px;
  min-height: 14px;
  box-shadow:
    0 8px 12px -10px @unixnotis-shadow-soft,
    0 0 10px -6px @unixnotis-glow-cyan;
}

.unixnotis-stat-icon {
  background-image: linear-gradient(180deg, alpha(#2a3348, 0.76), alpha(#172031, 0.84));
  border-radius: 999px;
  padding: 4px;
  border: none;
  box-shadow:
    0 8px 14px -16px alpha(#000000, 0.32),
    inset 0 1px 0 alpha(#ffffff, 0.05);
  color: @unixnotis-accent-2;
}

.unixnotis-info-icon {
  background-image: linear-gradient(150deg, alpha(@unixnotis-surface, 0.90), alpha(@unixnotis-surface-soft, 0.74));
  border-radius: 12px;
  padding: 5px;
  border: 1px solid alpha(@unixnotis-outline, 0.42);
  box-shadow:
    0 8px 14px -12px alpha(#000000, 0.46),
    inset 0 0 0 1px alpha(#ffffff, 0.05);
  color: @unixnotis-accent;
}

.unixnotis-info-icon-weather {
  background-image: linear-gradient(150deg, alpha(@unixnotis-accent, 0.28), alpha(@unixnotis-accent-2, 0.18));
  border-color: alpha(@unixnotis-accent, 0.42);
}

.unixnotis-stat-header,
.unixnotis-info-header {
  margin-bottom: 9px;
}

/* The stat row acts like a compact status deck */
.unixnotis-stat-grid,
.unixnotis-card-grid {
  padding: 0;
}

.unixnotis-stat-card {
  background-image: linear-gradient(165deg, alpha(@unixnotis-surface-soft, 0.95), alpha(@unixnotis-surface, 0.98));
  border-radius: 18px;
  min-width: 64px;
  padding: 10px 12px;
  border: 1px solid alpha(@unixnotis-outline, 0.88);
  min-height: 56px;
  box-shadow:
    0 18px 30px -22px alpha(#000000, 0.35),
    0 0 0 1px alpha(@unixnotis-accent, 0.10),
    0 0 22px -18px alpha(@unixnotis-accent, 0.16),
    inset 0 1px 0 alpha(#ffffff, 0.06),
    inset 0 2px 4px -3px alpha(#ffffff, 0.12),
    inset 0 -1px 0 alpha(#000000, 0.22),
    inset 0 -3px 6px -5px alpha(#000000, 0.38),
    inset 0 0 0 1px alpha(#ffffff, 0.05);
}

.unixnotis-stat-card:hover {
  border-color: alpha(@unixnotis-accent, 0.45);
  box-shadow:
    0 20px 32px -24px alpha(#000000, 0.4),
    0 0 24px -20px alpha(@unixnotis-accent, 0.18),
    inset 0 1px 0 alpha(#ffffff, 0.07),
    inset 0 2px 4px -3px alpha(#ffffff, 0.14),
    inset 0 -1px 0 alpha(#000000, 0.24),
    inset 0 -3px 6px -5px alpha(#000000, 0.42),
    inset 0 0 0 1px alpha(#ffffff, 0.06);
}

.unixnotis-stat-title {
  font-family: "SF Pro Text", "Inter", "Cantarell", "Noto Sans", sans-serif;
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: alpha(@unixnotis-text, 0.82);
}

.unixnotis-stat-value {
  font-size: 14px;
  font-weight: 800;
  color: alpha(@unixnotis-text, 0.96);
}

/* Card row becomes the main personality layer */
.unixnotis-info-card {
  background-image: linear-gradient(180deg, alpha(#181f34, 0.96), alpha(#101628, 1.00));
  border-radius: 20px;
  min-width: 68px;
  padding: 5px;
  border: 1px solid alpha(@unixnotis-outline, 0.12);
  min-height: 58px;
  box-shadow:
    0 18px 26px -28px alpha(#000000, 0.44),
    inset 0 1px 0 alpha(#ffffff, 0.04);
}

/* The first two cards carry the anime art and set the mood for the rest of the panel */
.unixnotis-card-grid flowboxchild:nth-child(1) .unixnotis-info-card {
  background-image:
    linear-gradient(180deg, alpha(#06080d, 0.18), alpha(#06080d, 0.70)),
    linear-gradient(120deg, alpha(#171022, 0.62), alpha(#171022, 0.18)),
    url("file://${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/assets/yukari-card.png"),
    linear-gradient(145deg, alpha(#25172d, 0.96), alpha(#101522, 0.96));
  background-size: auto, auto, cover, cover;
  background-position: center, center, center, center;
  background-repeat: no-repeat;
  border-color: alpha(@unixnotis-accent, 0.24);
}

.unixnotis-card-grid flowboxchild:nth-child(2) .unixnotis-info-card {
  background-image:
    linear-gradient(180deg, alpha(#06080d, 0.34), alpha(#06080d, 0.82)),
    linear-gradient(110deg, alpha(#0c0d14, 0.78), alpha(#0c0d14, 0.14)),
    url("file://${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/assets/sekai-saionji.png");
  background-size: cover;
  background-position: 60% center;
  background-repeat: no-repeat;
  border-color: alpha(@unixnotis-accent-2, 0.24);
}

.unixnotis-card-grid flowboxchild:nth-child(3) .unixnotis-info-card {
  background-image:
    linear-gradient(180deg, alpha(#06080d, 0.28), alpha(#06080d, 0.76)),
    linear-gradient(110deg, alpha(#110d1f, 0.68), alpha(#110d1f, 0.12)),
    url("file://${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis/assets/shiro.png");
  background-size: cover;
  background-position: 52% center;
  background-repeat: no-repeat;
  border-color: alpha(@unixnotis-accent, 0.22);
}

.unixnotis-card-grid flowboxchild:nth-child(1) .unixnotis-info-title,
.unixnotis-card-grid flowboxchild:nth-child(2) .unixnotis-info-title,
.unixnotis-card-grid flowboxchild:nth-child(3) .unixnotis-info-title {
  color: alpha(@unixnotis-text, 0.96);
}

/* The utility card should anchor the art row without competing with it */
.unixnotis-card-grid flowboxchild:nth-child(4) .unixnotis-info-card {
  background-image:
    linear-gradient(180deg, alpha(#242340, 0.96), alpha(#12182b, 0.99));
  border-color: alpha(@unixnotis-accent-2, 0.18);
}

.unixnotis-info-card:hover {
  border-color: alpha(@unixnotis-accent, 0.18);
  box-shadow:
    0 18px 28px -28px alpha(#000000, 0.48),
    inset 0 1px 0 alpha(#ffffff, 0.05);
}

.unixnotis-info-title {
  font-family: "SF Pro Display", "Inter", "Cantarell", "Noto Sans", sans-serif;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.07em;
  text-transform: uppercase;
}

.unixnotis-info-body {
  font-size: 10px;
  color: alpha(@unixnotis-text, 0.90);
}

.unixnotis-info-card-mono .unixnotis-info-body {
  font-family: "JetBrainsMono Nerd Font Mono", "Noto Sans Mono", monospace;
  font-size: 11px;
  color: alpha(@unixnotis-text, 0.92);
}

/* Calendar stays ornamental and gives the panel a softer center */
.unixnotis-info-card-calendar {
  background-image:
    radial-gradient(circle at 18% 14%, alpha(@unixnotis-accent, 0.12), transparent 36%),
    linear-gradient(165deg, alpha(@unixnotis-surface-soft, 0.94), alpha(@unixnotis-surface, 0.98));
}

.unixnotis-calendar {
  background-image:
    radial-gradient(circle at 16% 18%, alpha(@unixnotis-accent, 0.16), transparent 54%),
    linear-gradient(160deg, alpha(@unixnotis-card, 0.96), alpha(@unixnotis-surface, 0.98));
  border: 1px solid alpha(@unixnotis-outline, 0.54);
  border-radius: 18px;
  padding: 10px 12px;
  color: @unixnotis-text;
  box-shadow:
    0 18px 28px -22px alpha(#000000, 0.58),
    0 0 18px -14px @unixnotis-glow-pink,
    inset 0 0 0 1px alpha(#ffffff, 0.04);
}

.unixnotis-calendar .header {
  color: @unixnotis-text;
  font-family: "JetBrainsMono Nerd Font Propo", "Noto Sans", sans-serif;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  border-bottom: 1px solid alpha(@unixnotis-outline, 0.46);
  padding-bottom: 6px;
  margin-bottom: 6px;
}

.unixnotis-calendar button {
  background-image: linear-gradient(160deg, alpha(@unixnotis-action-bg, 0.82), alpha(@unixnotis-surface-strong, 0.92));
  border-radius: 999px;
  border: 1px solid alpha(@unixnotis-outline, 0.66);
  padding: 3px;
  min-width: 22px;
  min-height: 22px;
  color: @unixnotis-accent;
  -gtk-icon-size: 12px;
  -gtk-icon-style: symbolic;
  -gtk-icon-palette: success @unixnotis-accent, warning @unixnotis-accent, error @unixnotis-accent;
  box-shadow:
    0 8px 14px -12px alpha(#000000, 0.52),
    inset 0 0 0 1px alpha(#ffffff, 0.05);
}

.unixnotis-calendar button:hover {
  background-image: linear-gradient(160deg, alpha(@unixnotis-action-bg-hover, 0.78), alpha(@unixnotis-accent, 0.24));
  border-color: alpha(@unixnotis-accent, 0.66);
}

.unixnotis-calendar .day-name {
  color: alpha(@unixnotis-muted, 0.88);
  font-weight: 600;
  font-size: 11px;
  letter-spacing: 0.08em;
}

.unixnotis-calendar .day-number {
  color: @unixnotis-text;
  font-weight: 600;
}

.unixnotis-calendar .day-number.other-month {
  color: alpha(@unixnotis-muted, 0.42);
}

.unixnotis-calendar:selected,
.unixnotis-calendar .day-number:selected {
  background-image: linear-gradient(135deg, alpha(@unixnotis-accent, 0.84), alpha(@unixnotis-accent-2, 0.74));
  color: #0b0d16;
  border-radius: 8px;
  box-shadow:
    0 0 0 1px alpha(@unixnotis-accent, 0.44),
    0 10px 16px -12px alpha(@unixnotis-accent, 0.60);
}

.unixnotis-calendar .day-number.today {
  box-shadow:
    inset 0 0 0 1px alpha(@unixnotis-accent, 0.42),
    0 0 12px -10px @unixnotis-glow-pink;
  border-radius: 8px;
}

/* Weather card gets a brighter shell so it breaks the grid rhythm a bit */
.unixnotis-info-card-weather {
  background-image:
    radial-gradient(circle at 20% 18%, alpha(@unixnotis-accent, 0.18), transparent 44%),
    radial-gradient(circle at 82% 84%, alpha(@unixnotis-accent-2, 0.12), transparent 40%),
    linear-gradient(165deg, alpha(@unixnotis-surface-soft, 0.92), alpha(@unixnotis-surface, 0.98));
  border-color: alpha(@unixnotis-accent, 0.36);
}

.unixnotis-info-card-weather .unixnotis-info-title {
  color: @unixnotis-text;
}

/* Media lives in media.css so player layout changes stay isolated from the widget deck */
```

</details>

<details>
<summary><strong>media.css</strong></summary>


```css
/* Media carousel
 *
 * Restored from the backup theme so the player matches the original panel proportions
 */

.unixnotis-media-container {
  margin-bottom: 10px;
}

.unixnotis-media-stack,
.unixnotis-media-row,
.unixnotis-media-stack-carousel,
.unixnotis-media-row-carousel,
.unixnotis-media-main,
.unixnotis-media-meta,
.unixnotis-media-controls {
  background: transparent;
}

.unixnotis-media-nav {
  background-image: linear-gradient(150deg, @unixnotis-action-bg, alpha(@unixnotis-surface, 0.9));
  border-radius: 12px;
  padding: 4px;
  border: 1px solid alpha(@unixnotis-accent, 0.2);
  font-weight: 700;
  font-size: 12px;
  min-width: 22px;
  color: @unixnotis-text;
  box-shadow:
    0 6px 12px -10px @unixnotis-shadow-soft,
    0 0 16px -14px @unixnotis-glow-cyan;
}

.unixnotis-media-nav:hover {
  background-image: linear-gradient(150deg, @unixnotis-action-bg-hover, alpha(@unixnotis-accent-2, 0.16));
  border-color: alpha(@unixnotis-accent, 0.5);
}

.unixnotis-media-position {
  color: @unixnotis-muted;
  font-size: 11px;
  letter-spacing: 0.08em;
}

.unixnotis-media-card {
  background-image: linear-gradient(165deg, @unixnotis-notification-bg-1, alpha(#0f1828, 0.94));
  border-radius: 18px;
  border: 1px solid @unixnotis-card-border;
  padding: 8px 10px;
  min-height: 68px;
  box-shadow:
    0 14px 26px -20px @unixnotis-shadow-strong,
    0 0 22px -20px alpha(@unixnotis-accent-2, 0.16),
    inset 0 0 0 1px alpha(#ffffff, 0.04);
}

.unixnotis-media-card.playing {
  border-left: 1px solid @unixnotis-card-border;
}

.unixnotis-media-art {
  min-width: 50px;
  min-height: 50px;
  border-radius: 12px;
  background: alpha(#000000, 0.12);
}

.unixnotis-media-art-frame {
  min-width: 54px;
  min-height: 54px;
  border-radius: 14px;
  background: alpha(#000000, 0.12);
  border: 1px solid alpha(@unixnotis-outline, 0.35);
  box-shadow: inset 0 0 0 1px alpha(#ffffff, 0.04);
}

.unixnotis-media-art.empty {
  background: alpha(#000000, 0.18);
}

.unixnotis-media-source {
  font-size: 11px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: @unixnotis-muted;
}

.unixnotis-media-title {
  font-weight: 700;
  font-size: 13px;
}

.unixnotis-marquee {
  background: transparent;
  padding: 0;
  margin: 0;
}

.unixnotis-media-artist {
  color: @unixnotis-muted;
  font-size: 12px;
}

.unixnotis-media-artist.empty {
  color: transparent;
}

.unixnotis-media-button {
  background-image: linear-gradient(160deg, @unixnotis-action-bg, alpha(@unixnotis-surface, 0.95));
  border-radius: 10px;
  border: 1px solid alpha(@unixnotis-accent, 0.2);
  padding: 4px 6px;
  box-shadow:
    0 6px 14px -12px @unixnotis-shadow-soft,
    0 0 14px -14px @unixnotis-glow-cyan;
}

.unixnotis-media-button:hover {
  background-image: linear-gradient(160deg, @unixnotis-action-bg-hover, alpha(@unixnotis-accent-2, 0.2));
  border-color: alpha(@unixnotis-accent, 0.5);
}

.unixnotis-media-button.primary {
  background-image: linear-gradient(160deg, @unixnotis-action-bg-active, alpha(@unixnotis-accent-2, 0.28));
  border-color: alpha(@unixnotis-accent, 0.75);
}
```

</details>

<details>
<summary><strong>scripts/unixnotis-anime-card-1</strong></summary>


```bash
#!/usr/bin/env bash
set -euo pipefail

# One line is enough here because the character name already lives in the card title
text="Persona 3"

jq -nc --arg title "Yukari Takeba" --arg text "$text" '{api_version:1,title:$title,text:$text}'
```

</details>

<details>
<summary><strong>scripts/unixnotis-anime-card-2</strong></summary>


```bash
#!/usr/bin/env bash
set -euo pipefail

# One line is enough here because the character name already lives in the card title
text="School Days"

jq -nc --arg title "Sekai Saionji" --arg text "$text" '{api_version:1,title:$title,text:$text}'
```

</details>

<details>
<summary><strong>scripts/unixnotis-anime-card-3</strong></summary>


```bash
#!/usr/bin/env bash
set -euo pipefail

# One line is enough here because the character name already lives in the card title
text="No Game No Life"

jq -nc --arg title "Shiro" --arg text "$text" '{api_version:1,title:$title,text:$text}'
```

</details>

<details>
<summary><strong>scripts/unixnotis-session-stat</strong></summary>


```bash
#!/usr/bin/env bash
set -euo pipefail

# Keep the card text compact so the top row stays balanced

now_hm="$(date '+%H:%M')"

# /proc/uptime is the cheapest source for session age
read -r uptime_seconds _ < /proc/uptime
uptime_minutes=$(( ${uptime_seconds%.*} / 60 ))
uptime_hours=$(( uptime_minutes / 60 ))
uptime_remainder_minutes=$(( uptime_minutes % 60 ))

# Short uptime text reads better in the stat card than a full sentence
if (( uptime_hours > 0 )); then
  uptime_human="${uptime_hours}h${uptime_remainder_minutes}m"
else
  uptime_human="${uptime_remainder_minutes}m"
fi

text="${now_hm} | ${uptime_human}"

jq -nc --arg text "$text" '{api_version:1,text:$text}'
```

</details>

<details>
<summary><strong>scripts/unixnotis-thermal-stat</strong></summary>


```bash
#!/usr/bin/env bash
set -euo pipefail

# Emit CPU/package thermal data as a stat payload for widget plugin API v1.

best_temp_milli=""
best_label=""

for zone in /sys/class/thermal/thermal_zone*; do
  [[ -d "$zone" ]] || continue
  temp_file="$zone/temp"
  type_file="$zone/type"
  [[ -r "$temp_file" ]] || continue

  temp_raw="$(cat "$temp_file" 2>/dev/null || true)"
  [[ "$temp_raw" =~ ^[0-9]+$ ]] || continue
  (( temp_raw > 0 )) || continue

  zone_type="$(cat "$type_file" 2>/dev/null || echo "thermal")"
  zone_type="${zone_type,,}"

  # Prefer package/cpu zones where available, otherwise keep the hottest reading.
  if [[ "$zone_type" == *"pkg"* || "$zone_type" == *"cpu"* ]]; then
    best_temp_milli="$temp_raw"
    best_label="cpu"
    break
  fi

  if [[ -z "$best_temp_milli" ]] || (( temp_raw > best_temp_milli )); then
    best_temp_milli="$temp_raw"
    best_label="sys"
  fi
done

if [[ -z "$best_temp_milli" ]]; then
  text="n/a"
else
  temp_c="$(awk -v t="$best_temp_milli" 'BEGIN { printf "%.1f", t / 1000.0 }')"
  text="${best_label}:${temp_c}C"
fi

jq -nc --arg text "$text" '{api_version:1,text:$text}'
```

</details>

<details>
<summary><strong>scripts/unixnotis-net-rate-stat</strong></summary>


```bash
#!/usr/bin/env bash
set -euo pipefail

# Emit aggregate network throughput as a stat payload for widget plugin API v1.
# State is persisted under the runtime directory to derive a short-interval rate.

state_dir="${XDG_RUNTIME_DIR:-/tmp}/unixnotis"
state_file="${state_dir}/net-rate.state"
mkdir -p "$state_dir"

now_ns="$(date +%s%N)"
read -r rx_now tx_now <<DATA
$(awk -F '[: ]+' 'BEGIN { rx=0; tx=0 } $1 !~ /^lo$/ && $1 != "" { rx += $3; tx += $11 } END { print rx, tx }' /proc/net/dev)
DATA

format_rate() {
  local bytes_per_sec="$1"
  if (( bytes_per_sec >= 1048576 )); then
    printf '%.1fM' "$(awk -v b="$bytes_per_sec" 'BEGIN { print b / 1048576.0 }')"
  elif (( bytes_per_sec >= 1024 )); then
    printf '%.0fK' "$(awk -v b="$bytes_per_sec" 'BEGIN { print b / 1024.0 }')"
  else
    printf '%dB' "$bytes_per_sec"
  fi
}

if [[ -f "$state_file" ]]; then
  read -r prev_ns prev_rx prev_tx < "$state_file" || true
else
  prev_ns=0
  prev_rx="$rx_now"
  prev_tx="$tx_now"
fi

rate_rx=0
rate_tx=0
if [[ "$prev_ns" =~ ^[0-9]+$ ]] && (( prev_ns > 0 )) && (( now_ns > prev_ns )); then
  dt_ns=$(( now_ns - prev_ns ))
  drx=$(( rx_now - prev_rx ))
  dtx=$(( tx_now - prev_tx ))
  if (( drx < 0 )); then drx=0; fi
  if (( dtx < 0 )); then dtx=0; fi
  rate_rx=$(( drx * 1000000000 / dt_ns ))
  rate_tx=$(( dtx * 1000000000 / dt_ns ))
fi

printf '%s %s %s\n' "$now_ns" "$rx_now" "$tx_now" > "$state_file"

# The stat is compact, but it still needs to read as traffic in and traffic out
text="$(printf '%s/s↓ %s/s↑' "$(format_rate "$rate_rx")" "$(format_rate "$rate_tx")")"
jq -nc --arg text "$text" '{api_version:1,text:$text}'
```

</details>

<details>
<summary><strong>scripts/unixnotis-power-stat</strong></summary>


```bash
#!/usr/bin/env bash
set -euo pipefail

# Power state uses sysfs first so the read stays fast and local

battery_dir=""
for candidate in /sys/class/power_supply/BAT*; do
  if [[ -d "$candidate" ]]; then
    battery_dir="$candidate"
    break
  fi
done

# Desktop systems without a battery still need a clean stat line
if [[ -z "$battery_dir" ]]; then
  jq -nc --arg text "AC online" '{api_version:1,text:$text}'
  exit 0
fi

capacity="$(cat "$battery_dir/capacity" 2>/dev/null || echo '?')"
status_raw="$(cat "$battery_dir/status" 2>/dev/null || echo 'Unknown')"
status_key="$(printf '%s' "$status_raw" | tr '[:upper:]' '[:lower:]')"

# Keep the status label short so the right half of the stat grid does not stretch
case "$status_key" in
  charging) status_short="chg" ;;
  discharging) status_short="use" ;;
  full) status_short="full" ;;
  not\ charging) status_short="idle" ;;
  *) status_short="unk" ;;
esac

text="${capacity}% | ${status_short}"

jq -nc --arg text "$text" '{api_version:1,text:$text}'
```

</details>

<details>
<summary><strong>scripts/unixnotis-studio-card</strong></summary>


```bash
#!/usr/bin/env bash
set -euo pipefail

# This card keeps the useful system bits in one place so the stat row can stay clean

read -r load_1 load_5 load_15 _ < /proc/loadavg

# Top process is trimmed to one row so the card stays quick to read
top_line="$(ps -eo comm=,%cpu= --sort=-%cpu | awk 'NR==1 { print $1, $2 }' 2>/dev/null || true)"
if [[ -n "$top_line" ]]; then
  top_name="$(awk '{print $1}' <<< "$top_line")"
  top_cpu="$(awk '{print $2}' <<< "$top_line")"
else
  top_name="n/a"
  top_cpu="0.0"
fi

root_line="$(df -h --output=used,pcent / | awk 'NR==2 { print $1, $2 }' 2>/dev/null || true)"
home_line="$(df -h --output=avail,pcent "$HOME" | awk 'NR==2 { print $1, $2 }' 2>/dev/null || true)"

root_used="$(awk '{print $1}' <<< "${root_line:-n/a n/a}")"
root_pct="$(awk '{print $2}' <<< "${root_line:-n/a n/a}")"
home_free="$(awk '{print $1}' <<< "${home_line:-n/a n/a}")"
home_pct="$(awk '{print $2}' <<< "${home_line:-n/a n/a}")"

text="$(printf 'hot  : %s %s%%\nroot : %s used %s\nhome : %s free %s\nload : %s %s %s' "$top_name" "$top_cpu" "$root_used" "$root_pct" "$home_free" "$home_pct" "$load_1" "$load_5" "$load_15")"

jq -nc --arg text "$text" '{api_version:1,text:$text}'
```

</details>
