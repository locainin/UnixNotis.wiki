# Configuration

UnixNotis loads `config.toml` from the XDG config directory and hot-reloads it on change.
The default file is a working starting point, not a fixed product shape. Most panel widgets
are meant to be edited in config: swap commands, point entries at scripts, change icons,
hide sections, or add new toggles/stats/cards for local workflows.

## Config file

Locations:
- `$XDG_CONFIG_HOME/unixnotis/config.toml`
- fallback: `$HOME/.config/unixnotis/config.toml`

Current configurations should declare the schema at the document root:

```toml
config_version = 5

[general]
log_level = "info"
```

UnixNotis requires the current schema marker. An unversioned file or a file declaring any older or
newer schema is rejected instead of being silently migrated or guessed. A partial file that wants
current defaults must still declare `config_version = 5`; omitted fields then receive the current
defaults. Keep a copy of the old file before adding the marker because a schema change can also
change the meaning of existing fields.

If the file is missing, built-in defaults are used. Unknown keys are ignored and logged. A misspelled
key can therefore leave its default active; check the logs or run `noticenterctl doctor --verbose`
after changing configuration. Runtime CSS always comes from the configured stylesheet paths; the
exported theme manifest is not needed to activate local files.
Runtime sanitization clamps out-of-range values to safe limits.
Some layout values are also clamped at runtime. For example, the panel keeps a minimum
usable width even if `config.toml` asks for something smaller.

The daemon also accepts a custom config path:

```sh
unixnotis-daemon --config "$HOME/.config/unixnotis-alt/config.toml"
```

When a custom config is used, the daemon passes that path to `unixnotis-center` and
`unixnotis-popups` through `UNIXNOTIS_CONFIG_PATH`. Normal user config should still live under
the XDG config directory unless a test or temporary profile needs a separate file.

The local diagnostics accept the same kind of explicit profile without starting the daemon:

```sh
noticenterctl doctor --config "$HOME/.config/unixnotis-alt/config.toml"
noticenterctl css-check --config "$HOME/.config/unixnotis-alt/config.toml"
```

An explicitly requested file must exist and parse successfully; the commands do not silently fall
back to built-in defaults when that path is missing or invalid.

Configuration files larger than 1 MiB are rejected before their contents are read or parsed. This
bound applies at startup, reload, `doctor`, and other config-loading entry points. A rejected reload
keeps the previous valid configuration active.

## Reload behavior

- The daemon, panel, and popup UIs watch for config changes.
- Updates are applied without restarting the service.
- Reload failures keep the previous valid configuration.
- Rejected panel reloads show a dedicated notice below the header. Dismissing one failure keeps the
  same failure hidden until its sanitized fingerprint changes, and a later successful reload clears it.
- Accepted warnings and runtime adjustments are logged without replacing the current panel content.
- Empty active CSS files intentionally use embedded fallback styling without a warning. Unreadable
  active CSS files use the same safe fallback and show a low-severity panel notice.
- Popup reload failures remain log-only so toast surfaces do not gain diagnostic UI.
- Watcher setup happens before the UI reports startup complete. Registration failures are logged
  by the panel or popup process instead of leaving hot reload silently inactive.

Config loading also produces structured diagnostics with stable codes and key paths. Safe numeric
and Boolean changes may include original and effective values; command text and sensitive free-form
strings are represented only by counts or lengths. `noticenterctl doctor` renders these diagnostics
in text or schema-versioned JSON.

## Runtime bounds

Out-of-range values are sanitized before the daemon and UI use them:

- non-zero widget refresh intervals are clamped to `100..=60000` ms for the fast interval and
  up to `120000` ms for the slow interval; `0` keeps that interval disabled
- `refresh_interval_slow_ms` is never allowed to be lower than `refresh_interval_ms`
- `panel.width` is capped at `4096` logical pixels and also has a runtime minimum
- `panel.height` is capped at `100` percent, and `height_override` is capped at `4096` pixels
- `popups.width` is capped at `2048` logical pixels
- popup spacing is capped at `256`; margins are capped at `512`
- history is capped at `5000` saved entries and `12` active entries
- grid columns are clamped to `1..=8`
- widget card/stat `min_height` and media `card_height_px` are capped at `2048`
- media artwork is capped at `512` pixels
- media `title_char_limit` is clamped to `1..=256`
- media `text_width_floor_px` is clamped to `48..=2048`
- `border_width` is capped at `16`; `card_radius` is capped at `64`
- theme alpha values are clamped to `0.0..=1.0`

Invalid zero or negative dimensions usually reset to the default before clamping. Optional
`height_override` is removed when it is zero or negative.

## Minimal example

```toml
config_version = 5

[general]
log_level = "info"
dnd_default = false

[inhibit]
mode = "no_popups"

[panel]
anchor = "right"
width = 420
# Vertical size as a percent of usable monitor height after margins
# and reserved work area
height = 84

# Exact pixel height override for advanced users
# height_override = 1487
empty_text = "NO NOTIFICATIONS"
no_matching_text = "NO MATCHING NOTIFICATIONS"
empty_offset_top = 24

[popups]
anchor = "top-right"
width = 360

[theme]
base_css = "base.css"
popup_css = "popup.css"
panel_css = "panel.css"
widgets_css = "widgets.css"
media_css = "media.css"
```

## Widget starting point

The default panel includes:
- Sliders: Volume, Brightness
- Toggles: Wi-Fi, Bluetooth, Airplane, Night
- Night uses shipped config-local helper scripts so backend fallback logic stays editable
- Stats: CPU, RAM, Battery
- Available cards: Calendar and Weather, both disabled in the compact first-install layout
- Weather remains static until a command or plugin supplies data

Use this as a template. For custom controls, add or edit `[[widgets.toggles]]`,
`[[widgets.stats]]`, and `[[widgets.cards]]` blocks. See `Widgets` for schemas,
command fields, helper-script examples, and default command backends.
For a complete design workflow, see [Build Your Setup](Build-Your-Setup).

## Section reference

### [general]
- `log_level`: tracing filter syntax (`RUST_LOG` compatible).
- `dnd_default`: default DND state when no persisted state exists.

### [inhibit]
- `mode`: `no_popups` (store notifications, suppress popups) or `drop_all`.

### [panel]
- `anchor`: `top-right`, `top-left`, `bottom-right`, `bottom-left`, `top`, `bottom`, `left`, `right`.
- `width`: requested width in logical pixels.
  On smaller displays, runtime caps this to a monitor-aware maximum so the panel remains usable.
  This is not a hard ceiling. GTK may keep the live panel wider when child widgets need more
  horizontal space than the requested width.
- `height`: vertical size as a percent of usable monitor height.
  The usable area starts from monitor height and subtracts panel margins and Hyprland reserved
  work area when `respect_work_area = true`.
  This is a target height, not a forced clip height. Visible header, media, and widget sections
  still keep their natural minimum size, so very small percentages can look identical until the
  requested height grows past that content floor.
- `height_override`: optional exact pixel height for advanced layouts.
  When this is set, `height` is ignored.
  This still does not force the panel smaller than the visible content minimum.
- `keyboard_interactivity`: `none`, `on-demand`, `exclusive`.
- `output`: optional Wayland output name.
- `close_on_blur`: hide when the panel loses focus.
- `close_on_click_outside`: hide on outside click (Hyprland only).
- `respect_work_area`: respects compositor reserved area (Hyprland only).
- `empty_text`: empty-state label text (supports `\n` for multi-line).
- `no_matching_text`: label shown when notifications exist but the active search matches none.
- `empty_offset_top`: top offset when widgets are visible. When no widgets are visible,
  the empty state is centered in the list area.
- `empty_alignment`: `auto`, `start`, `center`, or `end`.
  `auto` preserves the widget-aware behavior. Explicit alignment keeps the selected placement
  whether the widget stack is visible or collapsed. `empty_offset_top` applies only to `start`.
- `title`: main panel header text.
- `subtitle`: optional secondary header text. Empty hides it.
- `search_placeholder`: placeholder shown in the panel search entry.
- `search_magnifier_icon`: GTK icon name for the search field's UnixNotis-owned magnifier.
- `search_visible`: show the search entry by default instead of only after using the search action.
  While search is active, the header count changes from the total (for example `42`) to matching
  results over total (for example `3 / 42` or `0 / 42`). Searching an actually empty list keeps
  `empty_text`; only a zero-result search over existing notifications uses `no_matching_text`.
- `action_row_visible`: show or hide the compact utility action row below the header.
- `notification_section_visible`: wrap the notification list in a titled card-like section.
- `notification_list_expand`: let the notification list consume remaining vertical panel space.
- `notification_metadata_visible`: show optional metadata lanes on panel notification cards.
- `notification_thumbnails_visible`: show optional content/decorative image thumbnails on panel
  notification cards. Default: `false`.
- `notification_avatars_visible`: show daemon-validated conversation avatars in the 56×56 px lead
  image slot. Default: `true`. This is independent from `notification_thumbnails_visible`.
- `reduced_motion`: disable panel, row, inline-reply, and media marquee transitions. This is an
  explicit UnixNotis preference; it is not inferred from a desktop setting. Default: `false`.
- `clear_button_placement`: `action-row`, `notification-header`, or `hidden`.
- `quick_actions_label`: heading above toggle buttons. Empty hides the heading.
- `system_status_label`: heading above stat cards. Empty hides the heading.
- `recent_notifications_label`: notification-list heading. Empty hides the heading.
- `clear_label`: label for the clear-all action.
- `footer_label`: optional passive footer text. Empty hides the footer.
  It is not clickable; use a custom toggle with `toggle_cmd` for user-defined actions.
- `section_order`: top-to-bottom panel body order using `widgets`, `notifications`.
  Use `["notifications", "widgets"]` for layouts that place controls below the feed.
- `widget_order`: top-to-bottom section order using `sliders`, `media`, `toggles`, `stats`, `cards`.
- `action_order`: left-to-right header action order using `widgets`, `dnd`, `clear`, `search`, `close`.
- `focus_action`, `dnd_action`, `clear_action`, `search_action`, `close_action`: per-action
  label/icon/tooltip/icon-only settings.
- `dnd_menu_triggers`: gestures that open the timed-DND menu. Supported values are `right-click`,
  `long-press`, and `keyboard`. The default is only `right-click`; an empty list disables the menu.
- `dnd_menu_choices`: ordered timed-DND entries. An empty list disables the menu without changing
  the normal left-click DND toggle.
- `[panel.notification_metadata]`: runtime text and format strings for notification metadata.
- `[panel.margin]`: margins in logical pixels.

Action customization example:

```toml
[panel]
action_order = ["search", "widgets", "dnd", "clear"]

[panel.focus_action]
label = "Tools"
icon = "applications-system-symbolic"
tooltip = "Toggle widget visibility"
icon_only = false

[panel.search_action]
label = "Find"
icon = "system-search-symbolic"
tooltip = "Toggle search"
icon_only = true
```

Timed-DND menu example:

```toml
[panel]
dnd_menu_triggers = ["right-click"]

[[panel.dnd_menu_choices]]
mode = "duration"
label = "Focus block"
minutes = 45

[[panel.dnd_menu_choices]]
mode = "tomorrow"
label = "Until tomorrow morning"
hour = 8
minute = 0

[[panel.dnd_menu_choices]]
mode = "indefinite"
label = "Until disabled"
```

`duration` choices accept `1..=525600` minutes. `tomorrow` choices accept a 24-hour `hour` and
`minute` and always target the next calendar day. Blank labels are removed. Duplicate triggers are
ignored, and at most 16 choices are retained after sanitization.

The timed-DND menu can also be restyled in `panel.css` through stable UnixNotis hooks:

```css
/* Popover shell; the stock menu keeps its arrow disabled */
.unixnotis-dnd-menu > contents { }

/* Layout, heading, rows, indefinite row, and its separator */
.unixnotis-dnd-menu-content { }
.unixnotis-dnd-menu-title { }
.unixnotis-dnd-menu-choice { }
.unixnotis-dnd-menu-choice-indefinite { }
.unixnotis-dnd-menu-separator { }
```

GTK themes often give buttons a stock `background-image`. A custom row background should set both
`background-color` and `background-image` so the system-theme layer does not remain visible.

Notification metadata and search icon example:

```toml
[panel]
notification_metadata_visible = true
search_magnifier_icon = "edit-find-symbolic"

[panel.notification_metadata]
critical_label = "PRIORITY"
low_label = "LOW"
normal_label = "INFO"
relative_now = "now"
relative_minutes = "{value}m"
relative_hours = "{value}h"
relative_days = "{value}d"
transient_label = "TRANSIENT"
live_label = "LIVE"
history_label = "ARCHIVE"
action_count_one = "{count} ACTION"
action_count_many = "{count} ACTIONS"
```

`{value}` receives the relative-time count and `{count}` receives the visible action count. Empty
metadata values hide their optional badge. The search glyph and clear button are UnixNotis-owned
controls, so themes can target `.unixnotis-panel-search-magnifier` and
`.unixnotis-panel-search-clear` without depending on GTK's private search-entry structure.

Commented panel controls example:

```toml
[panel]
# Put notifications first, with controls below the feed
section_order = ["notifications", "widgets"]

# Reorder the widget groups inside the controls area
widget_order = ["toggles", "sliders", "media", "stats", "cards"]

# Place the close button inside the compact action row
action_order = ["search", "widgets", "dnd", "clear", "close"]

# To keep close outside the action row, omit "close" from action_order
# action_order = ["search", "widgets", "dnd", "clear"]

# Show clear in the notification section header instead of the action row
clear_button_placement = "notification-header"

# Other options:
# clear_button_placement = "action-row"
# clear_button_placement = "hidden"

# Show metadata lanes and optional content thumbnails on panel notification cards
notification_metadata_visible = true
notification_thumbnails_visible = false
notification_avatars_visible = true

# Optional passive footer label; leave empty to hide it
footer_label = "synced from desktop"

[panel.close_action]
label = "Close"
icon = "window-close-symbolic"
tooltip = "Close panel"
icon_only = true

[panel.clear_action]
label = "Clear feed"
icon = "user-trash-symbolic"
tooltip = "Clear all notifications"
icon_only = false
```

Width behavior notes:
- A smaller `panel.width` request does not force the panel narrower than its current natural width
  if widget content still needs more room
- Widget grid columns are a common cause: current defaults use 2 toggle columns, 3 stat columns,
  and 1 card column, but `[widgets].toggle_columns`, `[widgets].stat_columns`, and
  `[widgets].card_columns` can tune that without CSS hacks
- The media row clamps itself to the panel body width, so it usually becomes a width driver only
  when media CSS adds aggressive sizing
- Theme CSS can also widen the live panel when controls use large `min-width`, padding, margins,
  or other horizontal sizing
- `noticenterctl css-check` warns when toggle/stat/card/media sizing looks likely to exceed the
  requested panel width
- If a width change appears ignored, inspect widget CSS before assuming config reload is broken

Defaults:
- `anchor = "right"`
- `width = 420`
- `keyboard_interactivity = "on-demand"`
- `empty_text = "NO NOTIFICATIONS"`
- `no_matching_text = "NO MATCHING NOTIFICATIONS"`
- `empty_offset_top = 24`
- `empty_alignment = "auto"`
- `height = 84`
- `title = "Notifications"`
- `subtitle = ""`
- `search_placeholder = "Search app, title, or message"`
- `search_magnifier_icon = "system-search-symbolic"`
- `search_visible = false`
- `action_row_visible = true`
- `notification_section_visible = false`
- `notification_list_expand = true`
- `notification_metadata_visible = false`
- `notification_thumbnails_visible = false`
- `clear_button_placement = "action-row"`
- `quick_actions_label = "Quick settings"`
- `system_status_label = "System health"`
- `recent_notifications_label = "Notifications"`
- `clear_label = "Clear"`
- `footer_label = ""`
- `section_order = ["notifications", "widgets"]`
- `widget_order = ["media", "sliders", "toggles", "stats", "cards"]`
- `action_order = ["widgets", "dnd", "clear", "search"]`
- `dnd_menu_triggers = ["right-click"]`
- `dnd_menu_choices` contains 30-minute, 1-hour, 2-hour, tomorrow-at-08:00, and indefinite entries
- `close_on_blur = false`
- `close_on_click_outside = true`
- `respect_work_area = true`
- `margin = { top = 16, right = 10, bottom = 14, left = 10 }`
- `close_action = { label = "Close", icon = "window-close-symbolic", tooltip = "Close panel", icon_only = true }`

Section titles:
- `quick_actions_label` titles the toggle section.
- `system_status_label` titles the stat section.
- `recent_notifications_label` titles the notification list.
- Empty labels are hidden. This keeps compact layouts clean while still allowing descriptive
  headings in denser themes.

Height behavior notes:
- The header row always reserves space for the title and action buttons
- Visible widgets and media also reserve their own natural height and any configured `min_height`
- Because of that, low `height` values such as `1` through `20` can appear almost the same on a
  widget-heavy panel
- Hiding widgets lowers that floor, which is why the same `height` can look much smaller when the
  widget stack is collapsed
- If the panel still looks taller than expected, check widget `min_height` values and theme CSS
  padding before assuming the percentage math is wrong

### [popups]
- `anchor`, `width`, `spacing`, `max_visible`.
- `width`: requested width in logical pixels.
  On smaller displays, runtime caps this to a monitor-aware maximum so popup cards do not dominate the screen.
- `default_timeout_ms`, `critical_timeout_ms`.
- `pause_on_hover`: pauses the popup hide timer while the pointer is over the popup. The remaining
  timeout resumes when the pointer leaves. Default: `true`.
- `allow_click_through`: disables input handling when `true`. Hover pausing has no effect when this
  is `true`, because click-through popups do not receive pointer interaction.
- `output`: optional Wayland output name.
- `[popups.margin]`: margins in logical pixels.

Defaults:
- `anchor = "top-right"`
- `width = 360`
- `spacing = 12`
- `max_visible = 3`
- `default_timeout_ms = 5000`
- `critical_timeout_ms = none`
- `pause_on_hover = true`
- `allow_click_through = false`

Expiration behavior uses separate banner and active-record clocks:
- a notification timeout of `0` means no automatic banner hide and no automatic active close
- a positive timeout hides the popup after the requested duration and closes the active record after
  the same duration for non-critical notifications, whether or not they are resident
- a positive timeout hides a critical popup after the requested duration but leaves its active record
  available
- a negative notification timeout asks UnixNotis to use config defaults
- normal and low urgency use `default_timeout_ms`
- critical urgency uses `critical_timeout_ms`; an unset value leaves the critical popup visible and
  the active record open
- under the negative/default policy, non-critical transient notifications close after the configured
  popup duration when that duration is positive, even when resident; ordinary non-transient records
  remain active after the banner hides
- `resident` controls dismissal after actions and replies. It does not cancel an explicit positive
  expiration timeout

### [history]
- `max_entries`: history capacity.
- `max_active`: active list capacity.
  Runtime clamps this to `12` so the panel and popup stack stay bounded under bursts.
  It is also capped to `max_entries`; setting `max_entries = 0` disables history and makes the
  active list drain immediately.
- `transient_to_history`: includes transient notifications in history.

Defaults:
- `max_entries = 200`
- `max_active = 12`
- `transient_to_history = false`

### [media]
- `enabled`, `include_browsers`.
- `layout`: structural media card preset.
  - `carousel`: nav buttons outside the card
  - `inline`: nav buttons folded into the card
  - `stacked`: vertical card with a lower control strip
  - `showcase`: wide card with a dedicated action rail
  - `player`: centered player shell with top art, a lower transport dock, and nav hidden by default
- `browser_tokens`: case-insensitive browser-family tokens used to classify browser players.
  Matching is segment-based, not raw substring matching, so short tokens such as `edge` match
  names like `microsoft-edge` without also matching unrelated names like `knowledge`.
- `title_char_limit`: marquee starts after this length.
- `show_source`: show the source badge row above the title.
- `show_source_when_single_player`: keep the source badge visible when only one player exists.
- `show_position`: show the player counter.
- `show_position_when_single_player`: keep the counter visible even when only one player exists.
- `show_title`, `show_artist`, `show_art`, `show_controls`, `show_navigation`: hide or show each
  major media shell region without switching layouts.
- `collapse_missing_artist`: remove the artist lane when the active player supplies no artist.
  The default is `false` so changing metadata does not make stable cards jump in height.
- `collapse_missing_art`: remove the artwork slot when the active player supplies no artwork.
  The default is `false` so stable carousel and player shells retain their alignment.
- `title_fallback`: fallback used when the active player has no title.
  - `identity`: show the player identity
  - `artist`: show the artist name
  - `empty`: leave the title lane blank
- `position_format`: how the player counter is rendered.
  - `fraction`: `current/total`
  - `current`: just the current slot number
- `source_aliases`: optional lowercase token map that rewrites noisy player names into friendlier
  labels.
- `allowlist` / `denylist`: case-insensitive substrings for player identities.
- `art_position`: artwork placement override layered on top of the preset.
  - `auto`, `start`, `top`, `hidden`
- `controls_position`: transport placement override layered on top of the preset.
  - `auto`, `inline`, `bottom`, `side`, `hidden`
- `navigation_position`: player-switch placement override layered on top of the preset.
  - `auto`, `external`, `with_controls`, `hidden`
- `art_size_px`: preferred artwork edge length.
- `text_width_floor_px`: minimum width reserved for the title lane.
- `card_height_px`: optional exact media card height override.
- `content_spacing_px`: spacing between major shell regions such as art, text, and rails.
- `control_spacing_px`: spacing between prev, play, and next buttons.
- `navigation_spacing_px`: spacing between player nav buttons and between nav and transport when
  they share one rail.
- `remote_art_policy`: controls which players may fetch remote album art.
  - `disabled`: never fetch remote art
  - `native_only`: allow remote `https` art only for non-browser players
  - `browsers_too`: also allow browser media sessions to fetch remote `https` art
- `local_art_policy`: controls native player `file://` artwork.
  - `disabled`: never read local artwork
  - `exact_executable_only`: require a device/inode-verified executable in
    `local_art_executable_allowlist`
  - `all_admitted`: allow bounded local artwork for admitted non-browser players
- `local_art_executable_allowlist`: absolute executable paths used by
  `exact_executable_only`; browser players never receive local-file artwork

Defaults:
- `enabled = true`.
- `include_browsers = true`.
- `browser_tokens` includes common desktop browsers (Firefox, Chromium, Chrome, Brave, Vivaldi,
  Edge, Opera, Epiphany, Midori, Zen, Librewolf, Waterfox, Floorp).
- `denylist = ["playerctld"]`.
- `allowlist = []`.
- `layout = "carousel"`.
- `title_char_limit = 32`.
- `show_source = true`.
- `show_position = true`.
- `show_source_when_single_player = true`.
- `show_position_when_single_player = false`.
- `show_title = true`.
- `show_artist = true`.
- `collapse_missing_artist = false`.
- `show_art = true`.
- `collapse_missing_art = false`.
- `show_controls = true`.
- `show_navigation = true`.
- `title_fallback = "identity"`.
- `position_format = "fraction"`.
- `art_position = "auto"`.
- `controls_position = "auto"`.
- `navigation_position = "auto"`.
- `art_size_px = 48`.
- `text_width_floor_px = 100`.
- `card_height_px = none`.
- `content_spacing_px = 8`.
- `control_spacing_px = 4`.
- `navigation_spacing_px = 4`.
- `remote_art_policy = "native_only"`.
- `local_art_policy = "all_admitted"`.
- `local_art_executable_allowlist = []`.
- Layout-specific automatic placement and card heights are listed in [Widgets](Widgets).

Notes:
- Layout presets change the real GTK shell, not just the CSS classes.
- The preset acts as a default shell, and the position toggles can override it. For example,
  `layout = "showcase"` can still use `controls_position = "bottom"` and `art_position = "top"`.
- The centered player presentation is an explicit preset, not a side effect of
  `art_position = "top"`. Other top-art shells keep their own alignment rules unless the preset or
  manual overrides say otherwise.
- `show_art = false`, `show_controls = false`, or `show_navigation = false` remove those regions
  from the shell entirely and lower width pressure.
- Local file artwork from native players such as `mpv` and `smplayer` is still allowed. It must be
  a regular, non-symlink file no larger than 8 MiB; metadata and bytes are read from one descriptor
  so a later path swap cannot change the validated input.
- Remote art is limited to credential-free, fragment-free `https` URLs on port 443. DNS answers
  are capped at 16 and every address must be publicly routable; the accepted addresses are pinned
  into the transfer so a later lookup cannot change the destination. Proxies and redirects are
  disabled, connection/total timeouts are 2/3 seconds, and response bodies are capped at 2 MiB.
  Remote artwork is skipped when a trusted system `curl` executable is unavailable.
- Browser remote art stays off by default because webpage-controlled metadata can choose the art URL.
- Browser bridge records are collapsed using process identity first. A Plasma bridge may provide a
  validated `kde:pid` source hint for the real browser process; the helper's owner PID is not used
  as the browser identity when a source hint exists.
  Complete title-and-artist metadata is used only as a bounded fallback when no browser process
  identity is available, so separate known processes remain separate even when they play the same
  track.
- Native local artwork is read only from regular files, with bounded bytes and dimensions; browser
  players remain denied local-file artwork under every policy mode.
- The source label and player counter still respect the single-player flags, so those labels can be
  hidden on single-player setups without changing multi-player behavior.
- `allowlist` and `denylist` also accept the legacy aliases `whitelist` and `blacklist`.
- `allowlist`, `denylist`, and `browser_tokens` are trimmed, lowercased, deduplicated, and stripped
  of empty entries during sanitization.
- `source_aliases` keys are lowercased and empty or duplicate-normalized aliases are ignored.
- Manual `show_* = false` settings win over layout defaults and hide that region completely.

Example:

```toml
[media]
layout = "player"
show_source = false
show_position = false
title_fallback = "artist"
art_size_px = 56
text_width_floor_px = 220
card_height_px = 176
content_spacing_px = 4
control_spacing_px = 8

[media.source_aliases]
spotify = "Spotify"
firefox = "Firefox"
```

Enable browser remote art only when that tradeoff is acceptable:

```toml
[media]
remote_art_policy = "browsers_too"
```

### [sound]
- `enabled`.
- `allow_file_hints`: allow sender-provided `sound-file` hints when the directory policy also allows
  them.
- `allowed_file_hint_dirs`: config-relative or absolute directories that contain permitted hint files.
- `default_name`: freedesktop sound theme name.
- `default_file`: sound file path (relative to config dir when not absolute).
- `default_dir`: directory containing sound files.

Defaults:
- `enabled = true`
- `allow_file_hints = false`
- `allowed_file_hint_dirs = []`
- `default_name = "message-new-instant"`
- `default_file = none`
- `default_dir = none`

Sound source order:
- an allowed notification `sound-file` hint
- notification `sound-name` hint
- configured `default_file`
- first supported file in `default_dir`, sorted by file name
- configured `default_name`

Configured default files may use `wav`, `ogg`, `oga`, `mp3`, `flac`, `m4a`, or `aac`. All sound
files must be regular files and are ignored when larger than `16 MiB`. Sender-provided
`sound-file` hints are disabled by default; enabling them still requires the resolved path to stay
under one of `allowed_file_hint_dirs`, use a local regular file, remain within the size limit, and
be an uncompressed PCM WAV file. Invalid or disallowed hints fall back to `sound-name` and then the
configured defaults.

Backends are detected once at daemon startup:
- `canberra-gtk-play`: supports sound names and files
- `pw-play`: supports files only
- `paplay`: supports files only

Playback is skipped when `[sound].enabled = false`, when a notification has `suppress-sound`, when
a rule sets `silent = true`, or when bursts arrive faster than the built-in sound cooldown.

### [theme]
Theme CSS file names resolve relative to the config directory. Alpha values are clamped to
`0.0..=1.0` and dimensions are clamped to safe ranges.

- `base_css`, `panel_css`, `popup_css`, `widgets_css`: theme file paths loaded by the live UI
- `media_css`: media-widget-only theme layer loaded above `widgets.css`
  Relative paths resolve from the config directory. Absolute paths are also allowed
- Active theme files do not have to end in `.css`, but using the standard names keeps output and
  troubleshooting easier to follow
- `style_css` is accepted as a legacy alias for `base_css`
- UnixNotis does not automatically migrate a standalone legacy `style.css` file; copy any wanted
  rules into the configured `base_css` file
- `border_width`: card/control border thickness.
- `card_radius`: card corner radius.
- `[theme.notification_corners]`: true diagonal cuts for panel notification cards and popup cards.
  Each of `top_left`, `top_right`, `bottom_right`, and `bottom_left` is a logical-pixel cut capped at
  `512`. The default is `0` for every corner.
- `surface_alpha`, `surface_strong_alpha`, `card_alpha`.
- `shadow_soft_alpha`, `shadow_strong_alpha`.

Defaults:
- `base_css = "base.css"`
- `popup_css = "popup.css"`
- `panel_css = "panel.css"`
- `widgets_css = "widgets.css"`
- `media_css = "media.css"`
- `border_width = 1`
- `card_radius = 22`
- `notification_corners = { top_left = 0, top_right = 0, bottom_right = 0, bottom_left = 0 }`
- `surface_alpha = 0.88`
- `surface_strong_alpha = 0.96`
- `card_alpha = 0.94`
- `shadow_soft_alpha = 0.30`
- `shadow_strong_alpha = 0.64`

Theme behavior notes:
- configured CSS files are always the runtime source; no theme manifest opt-in is needed
- GTK 4.18+ supplies the custom-property theme contract
- those runtime values stay aligned with the `[theme]` config knobs instead of forcing
  theme authors to duplicate the same numbers by hand
- shared hook classes are available on panel cards, popup cards, and media cards for
  more targeted styling
- `.unixnotis-cut-corner` identifies the shared angled clipping primitive; existing card hooks stay
  on the clipped child content

Theme path notes:
- `noticenterctl css-check` follows the active theme paths from `config.toml` instead of blindly
  scanning every `.css` file under the config tree
- The active path list includes `[theme].media_css`
- It warns when a configured theme target is missing
- It warns when multiple theme slots resolve to the same file
- It prints the active resolved theme file list before validation so it is clear which files were
  actually checked
- It accepts valid modern GTK CSS such as supported `var(...)` and `calc(...)` usage
  instead of treating them like blanket bad input
- Missing, empty, unsafe, oversized, or unreadable files use the embedded fallback for that layer;
  the process continues running and the watcher remains active

### [widgets]
- `density`: `comfortable` or `compact`. Default: `compact`. Compact mode reduces section and non-interactive card
  padding while preserving usable control targets. Themes can target
  `.unixnotis-widget-density-comfortable` and `.unixnotis-widget-density-compact`.
- `toggle_tooltips`: enables GTK hover tooltips for toggle buttons. Default: `false`.
- `toggle_layout`: `horizontal` or `vertical`. Default: `horizontal`. Controls icon/label placement inside toggle cards.
- `toggle_columns`: fixed toggle grid column count. Default: `2`.
- `stat_columns`: fixed stat grid column count. Default: `3`.
- `card_columns`: fixed info-card grid column count. Default: `1`.
- `refresh_interval_ms`: base refresh interval for widget polling.
- `refresh_interval_slow_ms`: slower interval used during stable periods.
- `watch_cmd`: optional per-widget event command. Known stock watchers filter startup/noise output
  before refreshing; custom watchers refresh when they print a non-empty line.
- `icon`: GTK icon theme name for toggle/stat/card widgets.
- `icon_asset`: optional config-root-relative SVG/PNG/WebP/JPG/JPEG file for toggle/stat/card
  widgets. Invalid assets fall back to `icon`.
- `[[widgets.stats]].plugin`: optional external plugin for stat values.
- `[[widgets.cards]].plugin`: optional external plugin for card content.

Plugin block fields:
- `api_version`: plugin contract version (currently `1`).
- `command`: simple executable command (no shell metacharacters).
- `timeout_ms`: plugin runtime timeout in milliseconds.
- `max_output_bytes`: maximum accepted plugin stdout payload size.

See `Widgets` for the widget schema and command examples.

### [[rules]]
Rules match notification fields and apply overrides. See `Rules` for details and examples.
