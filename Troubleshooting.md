# Troubleshooting

## Panel fails to open

- Confirm the session type is Wayland: `echo $XDG_SESSION_TYPE`.
- Confirm GTK4 + gtk4-layer-shell are installed.
- Confirm the compositor allows layer-shell surfaces.
- Run `noticenterctl open-panel --debug info` and review logs.

## Panel looks too large on laptop screens

- `panel.width` is now treated as a requested width and may be capped by monitor size at runtime.
- Very small widths can also hit the panel runtime floor. `noticenterctl css-check` now warns
  when `[panel].width` is below that floor because the center clamps it and the result can look
  like CSS or config edits were ignored.
- For tighter layouts, reduce `[panel].width` and adjust `[panel.margin]`.
- For side anchors, `respect_work_area = true` keeps the panel from overlapping reserved bars.

## Popups missing or delayed

- Confirm the daemon is running: `systemctl --user status unixnotis-daemon`.
- Verify `popups.output` matches the compositor output name when set.
- Ensure `inhibit.mode` is not set to `drop_all`.

## Icons missing

- Confirm icon themes are installed (`hicolor` is required).
- Confirm notification image hints contain valid paths.
- Popup file-backed icons are normalized to the popup icon target size; oversized source files should no longer render giant icons.
- Validate CSS changes with `noticenterctl css-check` if custom themes are used; warnings often
  indicate intentional overrides but are useful to catch accidental duplicates.

## Widgets not updating

- Confirm required external commands are installed for the widget.
- Prefer `watch_cmd` for event-driven widgets to reduce polling.
- Review `refresh_interval_ms` and `refresh_interval_slow_ms` under `[widgets]`.

## Installer permission errors

- Confirm `$HOME/.local/bin` is writable.
- Remove root-owned files created by a previous install.

## Restore config after a bad edit

- Run the installer and choose **Reset config** → **Restore backup**.
- Backups live under `$XDG_CONFIG_HOME/unixnotis/Backup-YYYY-MM-DD`.
- Fallback backup path: `$HOME/.config/unixnotis/Backup-YYYY-MM-DD`.
- Retention is controlled in `$XDG_CONFIG_HOME/unixnotis/installer.toml`.
