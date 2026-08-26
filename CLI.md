# CLI (noticenterctl)

`noticenterctl` talks to the UnixNotis control plane over D-Bus.

These command families have local entry points and can report useful failures without a healthy
daemon:

- `css-check`
- `doctor`, including `doctor repair-session`
- `preset ...`
- `theme ...`
- `dev logs`

The `dev` family is intentionally hidden from normal top-level help so regular users get a cleaner
command surface. Show its technical commands explicitly with `noticenterctl dev --help`.

`preset reset-config` is local-only and uses the same transactional core operation as the installer.

The installer has its own small CLI. It is separate from `noticenterctl`:

```sh
unixnotis-installer --service-manager systemd
unixnotis-installer --service-manager dinit
unixnotis-installer --service-manager runit
unixnotis-installer --service-manager s6
```

When running from the source tree, pass installer flags after `--`:

```sh
cargo run --release -p unixnotis-installer -- --service-manager runit
```

The daemon also has a small operational CLI:

```sh
unixnotis-daemon --check
unixnotis-daemon --config "$HOME/.config/unixnotis-alt/config.toml" --check
unixnotis-daemon --trial --restore auto
unixnotis-daemon --trial --restore none --yes
```

Daemon flags:
- `--config <path>` loads a specific `config.toml` and passes it to child UIs.
- `--check` validates configuration and exits before opening Wayland or D-Bus surfaces.
- `--trial` temporarily takes over `org.freedesktop.Notifications`.
- `--restore <auto|none|systemd|process>` controls how trial mode restores the previous daemon.
- `--yes` skips the trial-mode confirmation prompt.
- `--restore-wait-ms <ms>` controls how long trial mode waits for the previous daemon to release
  or reacquire the notification bus name. Default: `2000`.
- `--run-seconds <seconds>` exits after a bounded run and is intended for profiling sessions.

## Common usage

```sh
# Open and close the panel
noticenterctl open-panel
noticenterctl close-panel

# Toggle DND
noticenterctl dnd toggle

# Enable DND for a bounded relative duration
noticenterctl dnd on --for 30m

# Enable DND until the next local 08:00
noticenterctl dnd on --until 08:00

# Clear all notifications and history
noticenterctl clear

# Clear only active notifications or only saved history
noticenterctl clear-active
noticenterctl clear-history
```

Workspace usage:

```sh
cargo run --release -p noticenterctl -- open-panel
```

## Commands

- `toggle-panel`
- `open-panel`
- `close-panel`
- `dnd <on|off|toggle> [--for <DURATION> | --until <HH:MM>]`
- `clear`
- `clear-all`
- `clear-active`
- `clear-history`
- `dismiss <id>`
- `list-active`
- `list-history`
- `inhibit <reason> [--scope <all|popups>]`
- `uninhibit <id>`
- `list-inhibitors`
- `css-check [--config <path>]`
- `doctor [--json] [--verbose] [--service-manager <auto|systemd|dinit|runit|s6|manual>] [--config <path>]`
- `preset export <name.unixnotis> [--except <path> ...] [--force]`
- `preset inspect <name.unixnotis>`
- `preset import <name.unixnotis> [--except <path> ...] [--dry-run] [--allow-exec] [--allow-external-css]`
- `preset reset-config [--yes]`
- `theme export-stock [--output <directory>]`
- `doctor repair-session [--service-manager <auto|systemd|dinit|runit|s6>]`

## Developer commands

The hidden `dev` family contains technical commands that are useful for diagnostics and
maintenance but are intentionally omitted from normal top-level help:

- `dev open-panel [--level <critical|warn|info|verbose>]`
- `dev refresh-applications`
- `dev explain-notification <id>`
- `dev dump-active`
- `dev dump-history`
- `dev logs`

The dump commands require diagnostic mode:

```sh
UNIXNOTIS_DIAGNOSTIC=1 noticenterctl dev dump-active
UNIXNOTIS_DIAGNOSTIC=1 noticenterctl dev dump-history
```

`dev logs` follows the UnixNotis daemon's user-service journal until interrupted. It requires
`journalctl` and an available user-journal stream; when those are unavailable, run the daemon in a
terminal to watch its output directly.

## Timed DND

`--for` accepts a positive integer followed by `s`, `m`, `h`, or `d`, with a maximum duration of
365 days. `--until` accepts a 24-hour local wall-clock time and selects the next valid occurrence,
including the later occurrence during a repeated daylight-saving hour. Timing flags are valid only
with `dnd on`; plain `dnd on` remains indefinite. The time is interpreted in the local timezone.
An already-passed `--until` value means the next local occurrence, not an immediate cancellation.
Invalid durations, missing units, invalid clock values, and timing flags on `dnd off` or `dnd toggle`
are rejected before the DND state changes.

## Session environment repair

Run this from the compositor session when a service manager cannot see the graphical environment:

```sh
noticenterctl doctor repair-session
noticenterctl doctor repair-session --service-manager systemd
```

It validates `WAYLAND_DISPLAY` and `XDG_RUNTIME_DIR`, imports the supported session variables, and
writes them through the selected service-manager backend. See [Service Managers and Session
Environment](Service-Managers-and-Session-Environment) for backend paths and restart commands.

## Reset configuration

```sh
# Interactive confirmation
noticenterctl preset reset-config

# Unattended reset
noticenterctl preset reset-config --yes
```

The command creates a recoverable snapshot before atomically replacing the stock target set:
`config.toml`, `base.css`, `panel.css`, `popup.css`, `widgets.css`, `media.css`, and the four
`scripts/unixnotis-blue-light-*` helpers. Non-interactive execution without `--yes` fails rather
than assuming consent. Files outside those fixed targets, including exported themes, `theme.toml`,
assets, and custom files at other paths, are not removed; an existing file at a fixed target is
overwritten with the current default and included in the snapshot. Restore is performed from the
installer UI and restores eligible bundled scripts with mode `0755`.

## Notification diagnostics

Use `dev explain-notification` for the daemon's attribution, interaction, popup-admission, renderer,
and delivery-stage decision for one active id:

```sh
noticenterctl dev explain-notification 42
```

The output is diagnostic only. It does not authorize an action or bypass a generation check. Read
`display_name` as the UI label, `desktop_id` and assurance as local association evidence, and
`claimed_name`/`badge_icon` as presentation input. `reason` and `diagnostic_detail` explain why a
sender is unresolved, conflicting, relayed, or denied. Action, default activation, and inline-reply
policies are independent. Run `dev refresh-applications` after changing desktop files or icon
themes.

## Refresh application associations

Rebuild the daemon's desktop-application index immediately after installing, removing, or editing a
`.desktop` file, changing an application badge association, or installing an icon theme:

```sh
noticenterctl dev refresh-applications
```

The command changes local association data only. It does not rewrite notification payloads or grant
an application new action authority.

## Doctor diagnostics

`doctor` runs independent checks for the active config path, config schema and adjustments, theme
paths, CSS, the session bus, notification and control owners, the control proxy and `GetState`, the
selected service artifact, service status, and persistent-log availability. One failed check does
not stop the remaining checks.

With `--verbose`, also read the categories separately: configuration/CSS, session D-Bus ownership,
private control authorization, compositor environment, service-manager state, and recent service
logs. A warning about unavailable persistent logs is expected for backends that do not install a
logger; an authorization or missing-environment failure requires repair.

```sh
noticenterctl doctor
noticenterctl doctor --verbose
noticenterctl doctor --json
noticenterctl doctor --service-manager dinit
noticenterctl doctor --config "$HOME/.config/unixnotis-alt/config.toml"
noticenterctl doctor repair-session
noticenterctl doctor repair-session --service-manager systemd
```

The JSON format contains a top-level `schema_version` value of `1` and preserves stable check IDs
and severities.
Warnings, config adjustments, and unavailable persistent logs keep exit status zero. Objective hard
failures such as rejected config or an unreachable required D-Bus service return exit status one.

Auto selection checks `UNIXNOTIS_SERVICE_MANAGER`, installed UnixNotis service artifacts, and active
status probes. If more than one backend matches, doctor lists every candidate and asks for an explicit
`--service-manager` instead of guessing.

With `--verbose`, systemd collection uses the resolved `UNIXNOTIS_DAEMON_UNIT` value and reads no
more than 30 sanitized journal lines, 512 characters per line, and 32 KiB total. The installed dinit,
runit, and s6-rc artifacts do not configure persistent manager logs, so their reports stay
status-only and provide a terminal-reproduction hint. Manual and unknown launches behave the same
way.

## Debug logging

`dev open-panel` enables panel debug rendering for the current session:

```sh
noticenterctl dev open-panel --level verbose
```

Without `--level`, `dev open-panel` uses `info`.

For panel-open performance work, `UNIXNOTIS_PERF_PROBE=1` can be added to the same
command. See the Performance wiki page for the profiling workflow.

## Listing notifications

The developer dump commands emit summaries and bodies when diagnostic mode is enabled.
The output stays single-line safe for terminal use, so control characters are stripped:

```sh
UNIXNOTIS_DIAGNOSTIC=1 noticenterctl dev dump-active
UNIXNOTIS_DIAGNOSTIC=1 noticenterctl dev dump-history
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

The D-Bus scopes are `0` for all notification output and `1` for popup presentation. The configured
`[inhibit].mode` is separate: `no_popups` retains notifications while hiding popups, while `drop_all`
discards incoming notifications during inhibition.

## CSS validation

`css-check` follows the active theme files from `config.toml`. Pass `--config <path>` to validate an
explicit profile instead of the active/default configuration:

```sh
noticenterctl css-check --config "$HOME/.config/unixnotis-alt/config.toml"
```

Theme slots:
- `[theme].base_css`
- `[theme].panel_css`
- `[theme].popup_css`
- `[theme].widgets_css`
- `[theme].media_css`

It validates those files the same way the live UI loads them. Relative theme paths resolve from
`$XDG_CONFIG_HOME/unixnotis` (or `$HOME/.config/unixnotis` when XDG is unset), but absolute paths
and non-`.css` file names are also allowed and are checked too.

The output is a grouped report instead of a flat log stream. The default order is:
- `css-check summary`
- `diagnostic categories`
- `top problem files` for large reports
- `active theme files`
- `notes`
- `errors`
- `warnings`
- `css-check result: clean|warnings found|failed`

Warnings and errors are grouped by file. Lint warnings include line and column information when
the source location is reliable, which makes duplicate selectors, duplicate properties, and GTK
layout-value issues easier to track down.

When `stdout` is a real terminal, `css-check` also colors section headers and result lines:
- errors in red
- warnings in yellow
- notes in cyan
- clean results in green

Pipes, redirected output, `NO_COLOR`, `CLICOLOR=0`, and `TERM=dumb` stay plain text.

Checks include:
- GTK parse errors
- cached GTK parse results for unchanged active CSS files and their local `@import` dependencies
- bounded `@import` discovery with regular-file, depth, file-count, and total-byte limits
- case-insensitive import discovery shared with preset inspection so cache invalidation matches GTK
- duplicate selectors and duplicate properties, including nested `@media`, `@supports`, `@layer`,
  `@container`, and `@document` blocks
- unsupported or risky GTK size expressions, especially percentage-based layout values and
  size rules the geometry model cannot safely resolve
- missing theme target files
- multiple theme slots that resolve to the same file
- extra `.css` files under the config tree that are not referenced by `config.toml`
- panel runtime floor warnings
- width-pressure warnings for toggle grids, stat grids, card grids, and media rows
- complex tracked UnixNotis selectors that carry width or padding rules the geometry model cannot
  fully map
- descendant selectors aimed at GTK subnodes stay quiet, while descendant selectors whose final
  target is a UnixNotis hook still warn

Use `css-check` for both theme syntax mistakes and config/path mistakes. Modern GTK CSS is
supported when the syntax is valid for the active runtime.

```sh
noticenterctl css-check
```

Example warning output:

```text
css-check summary
  root: $HOME/.config/unixnotis
  checked: 5 files
  errors: 0
  warnings: 3

diagnostic categories
  lint: 3

active theme files
  [theme].base_css    -> $HOME/.config/unixnotis/base.css
  [theme].panel_css   -> $HOME/.config/unixnotis/panel.css
  [theme].popup_css   -> $HOME/.config/unixnotis/popup.css
  [theme].widgets_css -> $HOME/.config/unixnotis/widgets.css
  [theme].media_css   -> $HOME/.config/unixnotis/media.css

warnings

  $HOME/.config/unixnotis/widgets.css (1)
    lint: line 214, col 1: duplicate selector '.unixnotis-info-icon'

css-check result: warnings found
```

## Preset bundles

UnixNotis can export, inspect, and import a full setup as a single
`.unixnotis` bundle file.

Export the current setup:

```sh
noticenterctl preset export name.unixnotis
```

Inspect a bundle before importing:

```sh
noticenterctl preset inspect name.unixnotis
```

Preview an import without writing files:

```sh
noticenterctl preset import name.unixnotis --dry-run
```

Import for real:

```sh
noticenterctl preset import name.unixnotis
```

Keep a local file during import:

```sh
noticenterctl preset import name.unixnotis --except widgets.css
```

Skip files during export:

```sh
noticenterctl preset export name.unixnotis \
  --except installer.toml \
  --except assets/preview.png
```

Preset commands also do extra validation:

- export blocks outside theme paths and outside explicit command paths
- export can rewrite host-specific command paths in the bundled `config.toml`
- import blocks path traversal and config-root escapes
- import rejects CSS asset refs that leave the config root or use remote URLs unless
  `--allow-external-css` is supplied in an interactive terminal
- import pauses for an executable-content review when the bundle carries commands or scripts
- import creates backups for overwritten files
- import runs `css-check` after a real import

Interactive import behavior for executable content:

- if the bundle contains command-bearing config fields or bundled scripts, import warns before any write starts
- `Inspect executable content now?` opens a trusted fixed `less` command with secure mode enabled
- the import ignores `$PAGER` and removes pager startup hooks and history settings
- systems without trusted `less` fall back to bounded terminal-safe output on stderr
- the review inventories every recognized runtime command and every bundled file available to those
  commands, including file mode, byte length, and BLAKE3 metadata
- complete command and UTF-8 file bodies are shown up to 64 KiB each, with terminal and
  bidirectional controls rendered visibly
- complete review output is capped at 8 MiB; an oversized command, opaque file, oversized text
  file, or aggregate overflow marks the review incomplete and stops before final approval
- leaving the pager does not approve the import by itself
- `Import this preset anyway?` is the final trust decision

Non-interactive imports fail closed on executable content unless `--allow-exec` is passed.
An incomplete interactive review also requires a separate rerun with `--allow-exec`.
`--allow-exec` permits the files to be imported; it does not execute commands during import.

Local and embedded CSS images are decoded under bounded image limits and rewritten to validated
PNG assets before import. External CSS references remain disabled by default. The
`--allow-external-css` expert override still shows every external reference and requires terminal
confirmation; it does not make a non-interactive import approve those dependencies automatically.

For a full workflow guide, see `Presets`.

## Related

- D-Bus API reference: `D-Bus-API`
- Preset workflow guide: `Presets`
