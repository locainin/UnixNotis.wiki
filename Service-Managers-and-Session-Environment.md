# Service Managers and Session Environment

UnixNotis runs as a user service. The service manager starts the daemon, while the daemon starts the
panel and popup processes when they are needed. The service must inherit the graphical session
environment, especially the Wayland and D-Bus values that identify the active session.

## Supported managers

The installer supports these backends:

| Backend | Selection | Main status command |
| --- | --- | --- |
| systemd user | `systemd` | `systemctl --user status unixnotis-daemon.service` |
| dinit user | `dinit` | `dinitctl --user status unixnotis-daemon` |
| runit user | `runit` | `sv status "$HOME/.config/service/unixnotis-daemon"` |
| s6-rc user | `s6` | `s6-rc -l "${UNIXNOTIS_S6RC_LIVE_DIR:-/run/$USER/s6-rc}" -a list` |

Automatic selection checks `UNIXNOTIS_SERVICE_MANAGER`, installed UnixNotis artifacts, and active
status probes. If more than one backend matches, select one explicitly instead of relying on a
guess.

Select a backend during installation:

```sh
unixnotis-installer --service-manager systemd
unixnotis-installer --service-manager dinit
unixnotis-installer --service-manager runit
unixnotis-installer --service-manager s6
```

The environment variable is useful for repeated repairs:

```sh
UNIXNOTIS_SERVICE_MANAGER=runit unixnotis-installer
```

The command-line option takes priority over `UNIXNOTIS_SERVICE_MANAGER`.

## Session values

The service needs the values from the compositor session that owns the graphical display:

- `WAYLAND_DISPLAY`
- `XDG_RUNTIME_DIR`
- `XDG_CURRENT_DESKTOP`
- `XDG_SESSION_TYPE`
- `XDG_SESSION_DESKTOP`
- `DISPLAY`, when an Xwayland display is available
- `PATH`
- `DBUS_SESSION_BUS_ADDRESS`, when the manager requires an explicit bus address

`WAYLAND_DISPLAY` and `XDG_RUNTIME_DIR` are required for a live graphical installation. Run the
synchronization command from that session, not from a root shell or an unrelated SSH session.

## Synchronize the environment

Use the CLI after logging into the compositor session or after changing the service manager:

```sh
noticenterctl sync-session-environment
noticenterctl sync-session-environment --service-manager auto
noticenterctl sync-session-environment --service-manager systemd
```

The command validates the compositor values, writes them through the selected backend, and reports
the files or manager properties that changed. It does not invent a Wayland socket or copy values from
an unrelated process.

The installer runs the same synchronization step before starting UnixNotis. Run it manually when:

- the daemon starts but cannot find the Wayland display;
- the service was enabled before the compositor session started;
- a compositor restart changed `WAYLAND_DISPLAY` or `XDG_RUNTIME_DIR`;
- a service-manager migration changed the environment-file location.

## Backend details

### systemd --user

The installer writes `unixnotis-daemon.service` under the user unit directory and runs
`systemctl --user daemon-reload` when the unit changes. Environment values are imported into the user
manager. Check the result with:

```sh
systemctl --user status unixnotis-daemon.service
systemctl --user show-environment
systemctl --user restart unixnotis-daemon.service
```

### dinit

The installer writes a user service and a `boot.d` enablement link. Environment values are imported
through the dinit user service. If the user boot service does not include `boot.d`, UnixNotis can
start in the current session but next-login autostart requires dinit user setup.

```sh
dinitctl --user status unixnotis-daemon
dinitctl --user restart unixnotis-daemon
```

### runit

The installer writes a managed service directory with a generated `run` script and an envdir
directory containing one file per imported variable.
`chpst` must be available. The service root is selected in this order:

1. `UNIXNOTIS_RUNIT_SERVICE_DIR`
2. `SVDIR`
3. `$HOME/.config/service`

```sh
sv status "$HOME/.config/service/unixnotis-daemon"
sv restart "$HOME/.config/service/unixnotis-daemon"
```

Use the actual configured service directory when `UNIXNOTIS_RUNIT_SERVICE_DIR` or `SVDIR` is set.

### s6-rc

The installer writes local s6-rc service sources, compiles the local database, updates the live user
database, and writes the session environment through an envdir under the selected data directory.
Override the source
and live roots with `UNIXNOTIS_S6_DATA_DIR` and `UNIXNOTIS_S6RC_LIVE_DIR`.

```sh
s6-rc -l "${UNIXNOTIS_S6RC_LIVE_DIR:-/run/$USER/s6-rc}" -a list
s6-rc -l "${UNIXNOTIS_S6RC_LIVE_DIR:-/run/$USER/s6-rc}" change unixnotis-daemon
```

The exact live root is installation-specific. Use `doctor --verbose` to see the selected path.

## Environment-file locations

Backend-owned environment files are intentionally kept outside the UnixNotis theme and notification
data. The selected backend reports its path during synchronization and in verbose diagnostics.
For runit and s6, inspect the generated service directory or data root rather than copying values
into `config.toml`. An empty envdir file removes a stale value on the next service start.

## Diagnostics and recovery

Start with:

```sh
noticenterctl doctor --verbose --service-manager auto
```

The report separates compositor variables, session-bus ownership, service artifacts, manager status,
and persistent logs. A missing variable is a setup error; a missing persistent log is informational for
backends that do not install a logger.

If synchronization fails:

1. Confirm `echo "$XDG_SESSION_TYPE"` reports `wayland`.
2. Confirm `echo "$WAYLAND_DISPLAY"` and `echo "$XDG_RUNTIME_DIR"` identify a live session.
3. Run `noticenterctl sync-session-environment --service-manager <backend>` from that session.
4. Restart the selected user service.
5. Run `noticenterctl doctor --verbose` again.

Do not run the installer as root to repair a user session. Root-owned service files and configuration
files can prevent the user service from reading its environment and make later repairs unsafe.
