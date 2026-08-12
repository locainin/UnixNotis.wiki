# Build Your Setup

UnixNotis can be a quiet notification list, a compact system dashboard, a media console, an
art-led side panel, or a mixture of all four. The most reliable way to build a theme is to make one
layer responsible for each decision:

| Layer | Owns | Main files |
| --- | --- | --- |
| Structure | placement, order, visibility, labels, columns, and media composition | `config.toml` |
| Presentation | color, type, spacing, borders, shadows, and state styling | `base.css`, `panel.css`, `popup.css`, `widgets.css`, `media.css` |
| Data and actions | values, local automation, and event-driven refreshes | built-in readers, `scripts/`, or widget plugins |
| Portable artwork | custom widget icons and theme images | `assets/` |

Keeping those boundaries intact makes a setup easier to invent, debug, and share. Use config to
move a region, CSS to change how it looks, and a script or plugin to decide what it says or does.

## Know the current boundaries

UnixNotis deliberately supplies building blocks rather than a visual editor:

- there is no drag-and-drop panel builder or separate component preview application
- CSS cannot reorder panel regions; section and media structure come from `config.toml`
- the weather card is a styled placeholder until a command or plugin supplies data
- `banner` and `image-row` card layouts add presentation chrome but do not invent artwork or content
- UnixNotis does not provide a hosted widget-data service; custom remote data belongs behind a local,
  bounded script or plugin
- presets package a setup but do not make host-specific commands portable automatically

These limits are useful design constraints. They keep local automation explicit and make a shared
theme understandable before it is allowed to run.

## Start with a recoverable baseline

Export the working setup before a redesign:

```sh
noticenterctl doctor
noticenterctl css-check
noticenterctl preset export baseline.unixnotis
```

The export captures the active config and theme files together. Inspect it once so the same review
flow used for downloaded presets is familiar:

```sh
noticenterctl preset inspect baseline.unixnotis
```

Theme and config changes hot-reload. A rejected config reload leaves the previous valid config in
place, and the panel reports the problem. Keep the panel open while editing so every change has an
immediate visual result.

## Pick a direction before picking values

A small design brief prevents a theme from becoming a collection of unrelated effects. Decide:

1. **Purpose** — notification feed, quick controls, telemetry, media, or a balanced mix
2. **Density** — a few large elements or many compact ones
3. **Visual language** — soft glass, hard industrial, terminal, editorial, arcade, or something else
4. **Information priority** — what should be readable in the first second
5. **State language** — how active, muted, critical, unavailable, and hovered elements differ
6. **Restraint** — one signature effect that carries the design instead of using every effect at once

Some useful starting directions:

| Direction | Config choices | CSS choices | Content ideas |
| --- | --- | --- | --- |
| Quiet minimal | narrow panel, compact density, one or two widget groups | low-contrast surfaces, one accent, little shadow | notifications, volume, one status row |
| Glass dashboard | 420–460 px panel, visible section labels, mixed widgets | translucent surfaces, soft border, shallow glow | CPU, memory, battery, network, media |
| Terminal deck | notifications first, monospace cards, compact grids | square corners, tight spacing, amber or green accent | load, storage, process, session, toolchain |
| Editorial | roomy panel, stacked sections, larger media shell | strong type scale, generous gaps, restrained color | calendar, now playing, focused feed |
| Arcade or cyber | segmented sliders, tile toggles, carousel media | bright state colors, hard outlines, one glow treatment | controls, player state, live counters |
| Art-led panel | full-width cards, `image-row` or `banner` chrome | palette sampled from local artwork | character cards, project status, custom icons |

These are ingredients, not presets. A terminal information hierarchy can use a paper palette; an
art-led layout can stay nearly monochrome.

## First pass: shape the panel

Start with structure and leave component CSS alone. The following is a valid partial schema-5
configuration; fields not shown use schema defaults:

```toml
config_version = 5

[panel]
anchor = "right"
width = 420
height = 84
title = "Control Room"
subtitle = "local status"
search_visible = false
notification_section_visible = true
notification_metadata_visible = false
notification_thumbnails_visible = false
notification_avatars_visible = true
quick_actions_label = "Controls"
system_status_label = "System"
recent_notifications_label = "Activity"
footer_label = ""
section_order = ["notifications", "widgets"]
widget_order = ["media", "sliders", "toggles", "stats", "cards"]
action_order = ["widgets", "dnd", "clear", "search"]

[widgets]
density = "compact"
toggle_layout = "horizontal"
toggle_columns = 2
stat_columns = 3
card_columns = 1

[media]
enabled = true
layout = "inline"
show_source = true
show_position = false
art_size_px = 48
text_width_floor_px = 100

[theme]
base_css = "base.css"
panel_css = "panel.css"
popup_css = "popup.css"
widgets_css = "widgets.css"
media_css = "media.css"
border_width = 1
card_radius = 18
```

Merge a partial example into the existing file rather than creating a second `[panel]`, `[widgets]`,
or `[media]` table. TOML permits each table only once.

Before styling, answer these questions in the live panel:

- Does the notification feed or the widget stack deserve the top position?
- Is the panel width comfortable with the selected grid columns?
- Are the action labels useful, or should some actions be icon-only?
- Should empty space feel intentional when there are no notifications or active media players?
- Does the layout still work with the widget stack collapsed?

Use `[panel].section_order` for the two main body regions and `[panel].widget_order` for the five
widget groups. Do not use margins or large translations in CSS to imitate structural reordering.

## Second pass: choose real content

Every visible item should earn its space. The stock setup is a menu of working examples, not a
required system layout:

- sliders turn a numeric command into a control
- toggles combine a state command with one action or separate on/off actions
- stats show a short built-in or command-produced value
- cards show richer text, a built-in calendar, or plugin output
- media follows admitted MPRIS players and uses a configurable structural shell

Built-in stat readers are the cheapest place to start:

```toml
[[widgets.stats]]
enabled = true
kind = "load"
label = "Load"
icon = "utilities-system-monitor-symbolic"
cmd = "builtin:load"
min_height = 72

[[widgets.cards]]
enabled = true
kind = "calendar"
layout = "default"
title = "Calendar"
icon = "x-office-calendar-symbolic"
min_height = 180
```

Declaring a `[[widgets.stats]]`, `[[widgets.toggles]]`, or `[[widgets.cards]]` list makes that list
explicit. Include every entry that should remain in the finished setup.

Good custom-widget ideas include:

- VPN, backup, recording, microphone, or focus-mode toggles
- repository state, package updates, build status, or upcoming tasks
- CPU temperature, GPU state, network rate, storage pressure, or service health
- a calendar, timer, scratchpad, weather source, or current project card
- local automation such as opening a mixer, launcher, terminal profile, or trusted dashboard

Prefer `builtin:*` readers when they cover the need. For custom commands, keep fast single-purpose
logic in `scripts/` and test it outside UnixNotis first. Add `watch_cmd` only when a real event source
can refresh more efficiently than polling.

## Third pass: build the palette

Edit the existing color definitions in `base.css` before changing individual component rules. A
small palette usually needs:

- one base surface
- one raised card surface
- primary and muted text
- a primary and optional secondary accent
- a separate urgent color
- border and shadow colors derived from those values

For example, these values create a graphite and sky direction:

```css
@define-color unixnotis-surface-base #101319;
@define-color unixnotis-surface-strong-base #161b24;
@define-color unixnotis-card-base #1c2330;
@define-color unixnotis-text #f2f5f8;
@define-color unixnotis-muted #9da8b8;
@define-color unixnotis-accent #78c7ff;
@define-color unixnotis-accent-2 #ad91ff;
@define-color unixnotis-urgent #ff667d;
```

Replace the matching definitions in the shipped `base.css`; do not replace the whole file with
this short fragment. The remaining shared colors are used by the component styles.

Check the palette in more than the idle state. Muted text should remain readable, urgent content
should not look like a normal accent, and active controls should not rely on color alone when an
icon, outline, or weight change can reinforce the state.

## Fourth pass: style by file ownership

Use the narrowest stylesheet that owns the element:

| Goal | File | Useful starting hooks |
| --- | --- | --- |
| Shared palette and fonts | `base.css` | `.unixnotis-panel-window`, `.unixnotis-popup-window` |
| Panel shell, header, feed, and empty state | `panel.css` | `.unixnotis-panel`, `.unixnotis-panel-header`, `.unixnotis-panel-card`, `.unixnotis-empty-label` |
| Toasts | `popup.css` | `.unixnotis-popup-card`, `.unixnotis-popup-action` |
| Sliders, toggles, stats, and cards | `widgets.css` | `.unixnotis-quick-slider`, `.unixnotis-toggle`, `.unixnotis-stat-card`, `.unixnotis-info-card` |
| Player shell and transport | `media.css` | `.unixnotis-media-card`, `.unixnotis-media-art-frame`, `.unixnotis-media-button` |

A focused first component pass might add these rules after the matching stock rules:

```css
/* panel.css */
.unixnotis-panel {
  border-radius: 20px;
}

.unixnotis-panel-title {
  font-size: 18px;
  letter-spacing: 0.08em;
}

.unixnotis-panel-card.critical {
  border-left: 3px solid @unixnotis-urgent;
}
```

```css
/* widgets.css */
.unixnotis-toggle:checked {
  border-color: @unixnotis-accent;
}

.unixnotis-stat-value {
  font-weight: 700;
  letter-spacing: 0.04em;
}
```

```css
/* media.css */
.unixnotis-media-card.playing {
  border-color: @unixnotis-accent;
}

.unixnotis-media-button.primary {
  background: alpha(@unixnotis-accent, 0.24);
}
```

Later rules override earlier rules. Avoid copying the entire shipped stylesheet into another file;
that creates two owners for the same component and makes future debugging much harder.

## Optional pass: add motion with a purpose

Motion belongs in CSS, not in `config.toml`. Use a transition when a real state changes and a
keyframe animation when a surface should move on its own:

```css
/* widgets.css: brief feedback between real toggle states */
.unixnotis-toggle {
  transition: border-color 150ms ease, box-shadow 150ms ease;
}

/* panel.css: one slow ambient signature for the whole shell */
@keyframes panel-breathe {
  0% {
    border-color: alpha(@unixnotis-accent, 0.25);
    box-shadow: 0 0 18px alpha(@unixnotis-accent, 0.12);
  }
  50% {
    border-color: alpha(@unixnotis-accent, 0.55);
    box-shadow: 0 0 30px alpha(@unixnotis-accent, 0.24);
  }
  100% {
    border-color: alpha(@unixnotis-accent, 0.25);
    box-shadow: 0 0 18px alpha(@unixnotis-accent, 0.12);
  }
}

.unixnotis-panel {
  animation: panel-breathe 4s ease-in-out infinite;
}
```

Keep ambient movement slow and limited to one or two surfaces. Continuous animation on every card
competes with notification urgency and does work even while nothing changes. Prefer explicit
transition properties over `transition: all`, and keep a static version of each state readable if
the animation is removed.

[Glitchy Glow](Example-Five-Glitchy-Glow) demonstrates the full motion range: a slow panel pulse,
card pulse, short glitch burst inside a longer idle cycle, and fast interaction transitions.
[Anime Styled](Example-Four-Anime-Styled) shows the restrained alternative with only brief toggle
transitions. Run `noticenterctl css-check` after adding motion because the installed GTK runtime is
the final parser for the theme.

## Fifth pass: design every state

A screenshot shows one moment. A usable theme also needs deliberate treatment for:

- normal, critical, active, and grouped notifications
- toggles at rest, hovered, checked, and unavailable
- sliders at low, middle, and high values
- media with and without artwork, artist, source, or multiple players
- an empty notification feed with widgets both visible and collapsed
- long application names, summaries, bodies, card values, and media titles
- focused controls and keyboard interaction

There is no separate visual theme editor or component sandbox. Exercise the real surfaces while the
CSS watcher reloads changes:

```sh
notify-send -u low "Low priority" "A quiet background event"
notify-send -u normal "Design check" "A normal notification with a longer body"
notify-send -u critical "Critical state" "Urgent colors and spacing should remain readable"
noticenterctl open-panel
```

Play and pause a local MPRIS-capable player to check media states. If browser media is enabled,
also check a browser player with and without remote artwork. Use `noticenterctl clear-all` when the
notification state pass is complete.

Stable state hooks are preferable to selectors based on position or visible text. Examples include
`:checked`, `.critical`, `.playing`, `.unixnotis-toggle-kind-<kind>`,
`.unixnotis-stat-kind-<kind>`, and `.unixnotis-info-card-kind-<kind>`.

## Make notification behavior part of the design

Presentation is only half of a notification system. Rules can keep background events in history,
promote a real failure, silence an app, or change expiration before the popup decision is made:

```toml
[[rules]]
name = "quiet-build-progress"
app = "build"
summary = "progress"
no_popup = true
silent = true

[[rules]]
name = "persistent-backup-failure"
app = "backup"
summary = "failed"
force_urgency = "critical"
expire_timeout_ms = 0
```

Matches are case-insensitive substrings and later rules can override earlier ones. Use broad rules
first and narrow exceptions later. See [Rules](Rules) before creating overlapping matches.

## Make local artwork portable

Keep custom widget icons under the config root and reference them through `icon_asset`:

```toml
[[widgets.stats]]
enabled = true
kind = "studio"
label = "Studio"
icon = "audio-card-symbolic"
icon_asset = "assets/studio.svg"
cmd = "scripts/studio-status"
```

`icon` remains a GTK icon-theme name and acts as the fallback. `icon_asset` supports bounded local
SVG, PNG, WebP, JPG, and JPEG files. Relative config-root paths keep presets portable; absolute,
remote, parent-traversing, executable, oversized, or unsafe embedded-image assets are rejected.

Artwork does not add behavior by itself. A banner or image-row card supplies layout chrome, while a
command, plugin, or built-in card still supplies its content.

## Remix an example without becoming trapped by it

The [Examples](Examples) page groups the shipped designs by what they are useful for learning. A
productive remix pass is:

1. Inspect the preset and identify its config, palette, component CSS, assets, and scripts
2. Decide which single idea is worth borrowing
3. Protect unrelated local files with `--except` during import
4. Replace theme-specific labels, commands, and assets with local choices
5. Remove rules that no longer have a purpose
6. Validate and export the result under a new name

For example, keep local widget behavior while studying another theme's visual files:

```sh
noticenterctl preset import example.unixnotis --dry-run
noticenterctl preset import example.unixnotis --except config.toml --except scripts --allow-exec
```

Only use `--allow-exec` after the executable-content review has made every recognized command and
every bundled file available to those commands understandable. More selective import patterns are
covered in [Presets](Presets).

## Validate each finished pass

Use the short feedback loop after structure, content, palette, and component changes:

```sh
noticenterctl doctor
noticenterctl css-check
```

For a custom shell script, check the exact file being added:

```sh
config_root="${XDG_CONFIG_HOME:-$HOME/.config}/unixnotis"
shellcheck "$config_root/scripts/my-widget"
shellharden --check "$config_root/scripts/my-widget"
```

Before sharing:

```sh
noticenterctl preset export my-setup.unixnotis
noticenterctl preset inspect my-setup.unixnotis
```

The final inspection should answer all of these:

- Does the panel work with zero, one, and many notifications?
- Are long and missing values still understandable?
- Are hover, checked, critical, playing, and empty states distinct?
- Do commands finish quickly and fail clearly?
- Are local paths represented by portable config-root-relative references?
- Does `css-check` report the intended active files and no unexplained layout pressure?
- Can every reviewed command and bundled file be explained before import approval?

## Where to go deeper

- [Configuration](Configuration) — every structural field and schema default
- [Styling](Styling) — theme tokens, selectors, state hooks, and load order
- [Widgets](Widgets) — commands, scripts, plugins, icons, and widget schemas
- [Rules](Rules) — per-application and per-notification behavior
- [Examples](Examples) — complete themes to inspect and remix
- [Presets](Presets) — export, inspection, selective import, and portability
- [Troubleshooting](Troubleshooting) — reload, sizing, media, asset, and command problems
- [Service Managers and Session Environment](Service-Managers-and-Session-Environment) — session
  variables and user-service backends
