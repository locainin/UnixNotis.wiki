# Troubleshooting

## Start with doctor

Run the complete independent diagnostic set in the affected graphical session:

```sh
noticenterctl doctor --verbose
```

Use `noticenterctl doctor --json` when attaching a machine-readable report. Doctor checks config,
active theme paths, CSS, session-bus ownership, the UnixNotis control interface, service artifacts,
service status, and log availability without stopping after the first failure.

Systemd verbose reports include at most 30 sanitized user-journal lines and 32 KiB total output.
Dinit, runit, s6-rc, manual, and unknown launches are status-only because the installed UnixNotis
service artifacts do not configure persistent manager logging. That limitation is an informational
note and does not make doctor fail. Reproduce those failures by running `unixnotis-daemon` in a
terminal, or configure logging through the selected service manager.

If doctor reports `UnixNotis control access denied`, confirm that the command comes from the same
installed UnixNotis build as the running daemon. The daemon intentionally rejects uninstalled
development clients such as `target/debug/noticenterctl`; use `$HOME/.local/bin/noticenterctl` after
installing the current build through the normal installer path. On Linux, the session bus must also
provide a stable `ProcessFD` credential for the caller. UnixNotis rejects the control call instead of
falling back to a PID-only lookup when that credential is unavailable.

## Validate config without opening the UI

Use the daemon check path when the config may be broken:

```sh
unixnotis-daemon --check
unixnotis-daemon --config "$HOME/.config/unixnotis-alt/config.toml" --check
```

`--check` loads and sanitizes the config, then exits before Wayland detection and D-Bus ownership.
This is the fastest way to separate config problems from compositor or service-manager problems.

## Panel fails to open

- Run `noticenterctl doctor --verbose` and start with the first error-severity check.
- Confirm the session type is Wayland: `echo $XDG_SESSION_TYPE`.
- Confirm GTK 4.18 or newer and gtk4-layer-shell are installed:
  `pkg-config --modversion gtk4`.
- The installer refuses GTK 4.17 and older before installing services or changing configuration.
- Confirm the compositor allows layer-shell surfaces.
- Run `noticenterctl dev open-panel --level info` and review logs.
- If `noticenterctl open-panel` reports that `unixnotis-center` is unavailable, restart the daemon
  or inspect the selected user service. The daemon only sends panel requests after the center marks
  itself ready.

## Daemon says Wayland is not detected

- Run from the target Wayland session when possible.
- `WAYLAND_DISPLAY` must point at a real socket under `XDG_RUNTIME_DIR`.
- If `WAYLAND_DISPLAY` is unset, the daemon scans `XDG_RUNTIME_DIR` for `wayland-*` sockets for a
  short startup window and prefers `wayland-0`.
- If `XDG_SESSION_TYPE` is set to a non-Wayland value, startup fails instead of guessing.
- Use `unixnotis-daemon --check` when only config validation is needed.

## Panel looks too large on laptop screens

- `panel.width` is a requested width and may be capped by monitor size at runtime.
- Very small widths can also hit the panel runtime floor. `noticenterctl css-check` warns
  when `[panel].width` is below that floor because the center clamps it and the result can look
  like CSS or config edits were ignored.
- `panel.width` also does not override GTK natural width. If widgets need more horizontal space,
  the live panel can stay wider than the requested width.
- The most common width drivers are:
  - toggle rows, controlled by `[widgets].toggle_columns`
  - stat rows, controlled by `[widgets].stat_columns`
  - card rows, controlled by `[widgets].card_columns`
  - theme rules with large `min-width`, padding, or margins
- The media row is clamped to the panel body width, so if width still looks wrong after a
  reload, check toggle/stat/card sizing and theme CSS first.
- If lowering `panel.width` appears to do nothing, inspect widget CSS before assuming config reload
  is broken.
- For tighter layouts, reduce `[panel].width` and adjust `[panel.margin]`.
- For tighter widget-driven layouts, reduce horizontal sizing in `widgets.css` and then retest
  `panel.width`.
- For side anchors, `respect_work_area = true` keeps the panel from overlapping reserved bars.

## Panel height keeps changing

- `[panel].height` is a percentage of usable monitor height, not a pixel value.
- Small values such as `1`, `5`, or `20` mean `1%`, `5%`, or `20%` of usable height.
- Visible widgets, media, and the panel header still keep a minimum natural height.
- That means small percentage values can look almost identical until the requested height grows
  past the current content floor.
- If the panel looks correct after collapsing widgets, the widget stack is setting that floor.
- Widget `min_height` values and theme CSS padding are the first things to check.
- If a truly exact pixel height is needed, use `[panel].height_override`.
- `height_override` takes priority over `height` whenever it is set.
- `height_override` is still bounded by the visible content minimum. It does not clip controls.

## Theme edits do not seem to apply

- Run `noticenterctl css-check` and read the `active theme files` section first.
- The live UI follows the active paths from `[theme].base_css`, `[theme].panel_css`,
  `[theme].popup_css`, `[theme].widgets_css`, and `[theme].media_css`.
- Start with the `css-check summary` line so it is clear whether the theme is fully clean,
  warning-only, or failed.
- Read grouped `errors` and `warnings` by file instead of scanning for single log lines.
- Lint warnings include line and column information when the source location is reliable, which
  makes duplicate selectors, duplicate properties, and GTK-incompatible layout values faster to fix.
- Valid modern GTK CSS such as supported `var(...)` and `calc(...)` usage should stay quiet, so
  repeated warnings usually mean a real layout or parser issue.
- Extra `.css` files under the config tree that are not referenced by `config.toml` are
  reported in `notes`.
- Missing theme targets and multiple theme slots pointing at the same file are also reported.
- Absolute paths and non-`.css` file names are allowed, but they make it easier to edit the wrong
  file by accident.
- Terminal runs use color for errors, warnings, notes, and final results. Redirected output stays
  plain text.

Editing an active configured stylesheet should trigger the watcher without changing the config or
manifest. Restart the panel or popup
process after changing Rust/layout code; CSS hot reload cannot rebuild a GTK widget hierarchy.

If a configured file is missing, empty, invalid UTF-8, oversized, a symlink, a directory, or another
unsafe file, the affected layer uses embedded CSS. For an intentional full reset, use
`noticenterctl preset reset-config --yes`; it backs up the fixed stock targets first: `config.toml`,
the five standard CSS files, and the four `scripts/unixnotis-blue-light-*` helpers. Restore the
snapshot from the installer. Restored bundled scripts are written with mode `0755`; if an expected
target is unsafe or escapes the configuration root, that target is skipped rather than followed.
Other eligible files continue restoring.

## Notification avatars or thumbnails are missing

- `panel.notification_avatars_visible` defaults to `true` and controls conversation/contact images
  independently from `panel.notification_thumbnails_visible`, which defaults to `false`.
- Conversation avatars use the 56×56 px lead slot. Content attachments and decorative application
  visuals use the optional thumbnail setting and never replace a valid conversation avatar.
- Historical rows intentionally clear sender pixels and visual roles, so an old notification can
  show no image even when its active predecessor showed one.
- Sender paths are materialized and bounded by the daemon. A rejected path, unsafe file, or missing
  pixel payload falls back to no image; clients never read sender paths themselves.

## Notification actions disappear when a timeout elapses

A sender-provided positive timeout closes a non-resident notification at the same deadline that
hides its popup, so its actions correctly disappear. With `expire_timeout = -1`, UnixNotis uses its
own display policy: an ordinary notification can remain active after the banner hides, while a
transient non-resident notification closes after the configured duration. Resident notifications
remain active until explicitly closed. Use `noticenterctl dev explain-notification <id>` to inspect the
resolved policy and exact active generation. Archived rows never replay historical D-Bus actions.

## Notification cards overlap or look clipped

- Restart the center after Rust/layout changes; CSS reload cannot rebuild rows.
- Current stacks use a measured same-cell grid with positive offsets. Do not restore negative CSS
  margins or an overlay-wide clipping workaround.
- Structural row separation is owned by GTK layout, while CSS owns surfaces, shadows, and hooks.
- Run `noticenterctl css-check` after stylesheet edits. A stale `panel.css` can change the visual
treatment, but it cannot repair a stale running widget hierarchy.

## Inline reply is missing or rejected

Inline reply is a KDE-compatible extension. It appears only when the notification advertises a
supported reply action and the resolved interaction policy allows it.

- Check the active generation with `noticenterctl dev explain-notification <id>`.
- A same-id replacement creates a new generation and invalidates an older reply editor.
- Empty, oversized, stale, or unauthorized replies are rejected without closing the notification.
- A successful reply removes a non-resident notification after delivery; resident notifications stay
  active.
- If the original application has lost its bus ownership, the daemon rejects the reply safely.
- Reconnect the daemon and panel before retrying a stale editor; do not reuse an old generation value.

## SVG icons are rejected

The bundled `unixnotis-svg-renderer` helper is required for SVG rasterization. It accepts at most
1,024,000 SVG bytes and produces no more than 2048×2048 pixels. SVGs that reference secondary or
external images are rejected. The helper applies CPU, address-space, and file-size limits and clears
the inherited environment; it is a constrained helper, not a complete filesystem sandbox.

- Confirm the helper is installed beside the other UnixNotis binaries.
- Re-run `noticenterctl doctor --verbose` after repairing a release installation.
- Keep preset SVG assets local, regular, and within the documented size limits.
- Use a PNG fallback when an SVG depends on external or embedded secondary images.

## Shared preset import fails

- Run `noticenterctl preset inspect <bundle.unixnotis>` first.
- Then run `noticenterctl preset import <bundle.unixnotis> --dry-run` to view the write plan.
- If import is blocked, read the path in the error carefully. Import rejects:
  - theme paths outside the UnixNotis config root
  - explicit command paths outside the UnixNotis config root
  - archive path traversal
  - symlink escape paths
  - conflicting file/parent payload paths
  - SVG icon assets that reference secondary images
- If import warns that the preset contains executable commands or bundled scripts:
  - choose `Inspect executable content now?` to open the bounded review in UnixNotis's trusted
    secure `less` command
  - `$PAGER` is intentionally ignored; without trusted `less`, the review prints safely to stderr
  - inspect every runnable config slot and every bundled file available to those commands
  - if the review is marked incomplete, ordinary approval is disabled; inspect the bundle
    independently before deciding whether to rerun with `--allow-exec`
  - quit `less` with `q`; closing it never counts as import approval
  - only continue when the source is trusted
- Non-interactive imports fail on executable content unless `--allow-exec` is passed.
- Relative and embedded CSS images are decoded and rewritten to validated PNG assets during import.
  Missing, unsupported, malformed, executable, or oversized image inputs fail before writes begin.
- If import rejects outside-root, host-local, or remote CSS references, decide whether those
  dependencies are intentional. Only a trusted interactive rerun with `--allow-external-css` can
  reach the confirmation prompt; non-interactive imports remain fail-closed.
- Quoted and `url(...)` imports are checked, including escaped `url` and `@import` token names.
  Ambiguous escaped payloads are rejected rather than guessed.
- CSS files with more than 4,096 URL or import references are rejected rather than building an
  unbounded review list.
- Compressed bundles above 96 MiB, decompressed streams above 80 MiB, extension metadata above
  1 MiB, individual payloads above 16 MiB, or combined payloads above 64 MiB are rejected before
  import writes begin.
- Real imports run `noticenterctl css-check` afterwards, so a successful import can still end with
  a CSS validation failure if the shared theme itself is broken.

## Shared preset export fails

- Confirm `config.toml` exists under the UnixNotis config root.
- If export cannot verify a script dependency, check the full error; `--force` only replaces an
  existing output bundle and does not bypass dependency validation:
  - shell entries and sourced helpers must be no larger than 1 MiB
  - direct local helpers should use `$script_dir/...` or `${script_dir}/...`
  - safe parent paths such as `$script_dir/../lib/common.sh` are supported when they remain inside
    the config root
  - bare and `./` source paths are rejected because their meaning depends on the runtime working
    directory
  - missing, non-regular, symlinked, non-UTF-8, or escaping shell helpers stop export
- If export warns about host-specific command paths, let `noticenterctl` rewrite them in the
  bundled `config.toml` unless the preset is intentionally machine-local.
- If export warns about outside CSS asset references, check whether the theme depends on images
  or imported stylesheets outside `$XDG_CONFIG_HOME/unixnotis`.
- `--except` paths are relative to the UnixNotis config root. Good examples:
  - `installer.toml`
  - `widgets.css`
  - `assets/bg.png`
- `config.toml` cannot be excluded because the bundle would not be importable.

## Media card does not show the expected labels

- `[media].show_source` controls the source badge row above the title.
- `[media].show_source_when_single_player` can hide that badge on single-player setups.
- `[media].show_position` controls the player counter pill.
- `[media].show_position_when_single_player` can keep the counter visible even when only one
  player exists.
- `[media].show_title` and `[media].show_artist` can hide those lanes without disabling the card.
- `[media].title_fallback` controls what appears when a player exposes no title.
- `[media].source_aliases` can rewrite noisy player names into stable labels for theming.
- Media-specific ricing belongs in `[theme].media_css`; editing only `widgets.css` can miss the
  active media layer.

## Popups missing or delayed

- Confirm the daemon is running with the selected service manager:
  - `systemctl --user status unixnotis-daemon.service`
  - `dinitctl --user status unixnotis-daemon`
  - `sv status "$HOME/.config/service/unixnotis-daemon"`
  - `s6-rc -l "${UNIXNOTIS_S6RC_LIVE_DIR:-/run/$USER/s6-rc}" -a list | grep unixnotis-daemon`
- Verify `popups.output` matches the compositor output name when set.
- Ensure `inhibit.mode` is not set to `drop_all`.
- DND still allows critical urgency popups. If only critical notifications appear, check
  `noticenterctl dnd off`.
- Inhibitors hide all popups. Check `noticenterctl list-inhibitors` and remove stale tokens with
  `noticenterctl uninhibit <id>`.
- With `inhibit.mode = "no_popups"`, notifications are still stored while popups are hidden.
- With `inhibit.mode = "drop_all"`, incoming notifications are ignored while inhibited.
- Rules can also suppress popups with `no_popup = true`.

If a renderer restarts, a generation that was already visible is not seeded again. A candidate that
was admitted but never became visible remains eligible for one later delivery.

## Attribution output is confusing

Run:

```sh
noticenterctl dev explain-notification <id>
```

Read the output in this order:

1. `display_name` is the label shown in the UI;
2. `claimed_name` and `badge_icon` are sender-provided presentation hints;
3. `desktop_id` and launch evidence describe the local application association;
4. `assurance` and `status` describe how strongly the daemon associated the sender;
5. `interactions` lists independent policy for default activation, buttons, and inline reply;
6. `reason` and `diagnostic_detail` explain unresolved, conflicting, relayed, or denied states;
7. `group_key` controls grouping and is not an authorization credential.

An unverified name or icon can still be displayed, but it never grants action authority or permission
to read a sender-controlled host path. Run `noticenterctl dev refresh-applications` after installing,
removing, or editing desktop files or icon associations.

## CSS-check duplicate-selector warnings

Use the narrow source-range directive only for a deliberate cascade override:

```css
/* unixnotis-css-check allow-duplicate-selectors:start */

/* intentional cascade overrides */

/* unixnotis-css-check allow-duplicate-selectors:end */
```

The directive applies only to the enclosed source range. An unterminated directive does not suppress
the rest of the stylesheet. `css-check` still parses the file, checks supported `var(...)` and
`calc(...)` expressions, validates paths, and reports other lint errors. Use the directive sparingly.

## Notification sound does not play

- Confirm `[sound].enabled = true`.
- Confirm at least one playback backend is available: `canberra-gtk-play`, `pw-play`, or `paplay`.
- `canberra-gtk-play` supports both sound names and files. `pw-play` and `paplay` support files only.
- Check whether a notification or rule is suppressing sound:
  - notification hint `suppress-sound`
  - rule field `silent = true`
- Sender-provided `sound-file` hints are disabled unless `[sound].allow_file_hints = true` and the
  resolved path is beneath one of `[sound].allowed_file_hint_dirs`.
- Allowed sender hints must be local regular uncompressed PCM WAV files no larger than `16 MiB`.
  Invalid, remote, out-of-directory, symlinked, or unsupported hints fall back to `sound-name` and
  then the configured defaults. Configured default files may also use `ogg`, `oga`, `mp3`, `flac`,
  `m4a`, or `aac`.
- Rapid bursts are rate-limited, so some sounds can be skipped while notifications still appear.

## Icons missing

- Confirm icon themes are installed (`hicolor` is required).
- For widget icons, keep theme names in `icon` and local files in `icon_asset`.
- Confirm `icon_asset` paths are relative to the UnixNotis config directory, for example
  `assets/ram.svg`.
- Widget icon assets must be regular, non-executable SVG/PNG/WebP/JPG/JPEG files no larger than
  2 MiB. Invalid widget assets fall back to the configured `icon` theme name.
- Confirm notification image hints contain valid paths.
- Popup file-backed icons are normalized to the popup icon target size, so oversized source files
  should not render giant icons.
- Very large raster sources are rejected before full decode, so broken or unusually large PNG/WebP/JPEG
  artwork may fail closed instead of spiking memory during popup rendering.
- Validate CSS changes with `noticenterctl css-check` if custom themes are used; warnings often
  indicate intentional overrides but are useful to catch accidental duplicates, theme path mistakes,
  and GTK-incompatible layout values.

## Widgets not updating

- Confirm required external commands are installed for the widget.
- Prefer `watch_cmd` for event-driven widgets to reduce polling.
- Known noisy watchers are filtered before they trigger refreshes. For example, `pactl subscribe`
  only refreshes on sink/server events, and startup banners from `nmcli monitor`,
  `udevadm monitor`, and `dbus-monitor` are ignored.
- Review `refresh_interval_ms` and `refresh_interval_slow_ms` under `[widgets]`.
- Fast non-zero refresh values below `100` ms are clamped up. A value of `0` keeps that interval
  disabled.
- Plugin widgets are disabled when `api_version` is unsupported, `command` is empty, the command
  uses shell syntax, output is oversized, or JSON is invalid.
- Normal `cmd` widgets can use shell syntax, but plugin `command` fields cannot.

## Installer permission errors

- Confirm `$HOME/.local/bin` is writable.
- Confirm the selected service artifact directory is writable.
- Remove root-owned files created by a previous install.
- If uninstall reports an unsafe service artifact path, inspect that path manually. UnixNotis
  refuses to remove symlinks, special files, or unmarked service directories automatically.

## Installer service-manager errors

- Run `noticenterctl doctor --verbose --service-manager <manager>` so artifact, status, D-Bus, and
  log-availability results stay in one report.
- `systemd --user` is the default. If the machine does not use systemd user services, rerun the
  installer with `--service-manager dinit`, `--service-manager runit`, or `--service-manager s6`.
- For repeated runs, set `UNIXNOTIS_SERVICE_MANAGER` to the chosen backend.
- For runit, confirm `sv` and `chpst` are available and that the selected service directory is the
  one watched by the user supervisor.
- For dinit, confirm `dinitctl --user list` works. If install warns about `boot.d`, UnixNotis can
  start in the current session but next-login autostart may need user dinit setup.
- For s6, confirm `s6-rc-compile`, `s6-rc-update`, `s6-rc`, `s6-envdir`, and `s6-svstat` are
  available. Also confirm the live root exists, or set `UNIXNOTIS_S6RC_LIVE_DIR`.
- If session environment sync fails, run the installer from the target Wayland session. The
  installer requires `WAYLAND_DISPLAY` and `XDG_RUNTIME_DIR`.
- If a source install fails while preparing release binaries, use the final lines in the TUI log
  pane. The pane follows the newest Cargo output automatically.

## Hyprland startup block is missing

- UnixNotis updates an existing Hyprland config. If no config exists, it logs a warning and skips
  startup edits.
- Current Hyprland Lua config is preferred at `$XDG_CONFIG_HOME/hypr/hyprland.lua`.
- Legacy `$XDG_CONFIG_HOME/hypr/hyprland.conf` is still supported when the Lua file is absent.
- If both files exist, check `hyprland.lua` first.
- Uninstall removes only the managed UnixNotis block. User-managed `exec-once` or `hl.exec_cmd`
  lines are left in place.

## Restore config after a bad edit

- Run the installer and choose **Reset config** → **Restore backup**.
- Reset backups live under `$XDG_CONFIG_HOME/unixnotis/Backup-YYYY-MM-DD-HHMMSS[-NNN]`.
- Fallback reset backup path: `$HOME/.config/unixnotis/Backup-YYYY-MM-DD-HHMMSS[-NNN]`.
- The optional `-NNN` suffix is added only for same-second reset collisions.
- Retention is controlled in `$XDG_CONFIG_HOME/unixnotis/installer.toml`.
