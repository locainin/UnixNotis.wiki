# Development

## Workspace layout

- `crates/unixnotis-daemon`: D-Bus daemon and store.
- `crates/unixnotis-center`: Control-center panel UI.
- `crates/unixnotis-popups`: Popup UI.
- `crates/unixnotis-ui`: Shared GTK/UI components and CSS loader.
- `crates/unixnotis-core`: Shared models and configuration.
- `crates/unixnotis-installer`: Installer and systemd integration.
- `crates/noticenterctl`: CLI control tool.

## Internal module layout

- `crates/unixnotis-center/src/dbus/`: D-Bus backoff, command, seed, and type helpers.
- `crates/unixnotis-popups/src/app/`: popup startup, reload coalescing, runtime glue, and startup tests.
- `crates/unixnotis-installer/src/main/`: Installer UI flow, event handlers, and worker actions.
- `crates/unixnotis-ui/src/css/`: CSS loading, overrides, and watcher helpers.
- `crates/unixnotis-core/src/model/`: notification model helpers split into image, notification, and type modules.
- `crates/unixnotis-core/src/config/`: config loading, defaults, schemas, media settings, widget schemas, and runtime cleanup.
- `crates/unixnotis-core/src/config/runtime/sanitize/`: runtime sanitize passes and focused sanitize tests.
- `crates/unixnotis-center/src/media/`: MPRIS discovery, cache, event loop, metadata, policy, schedule, and snapshot handling.
- `crates/unixnotis-daemon/src/daemon/control/`: panel control, DND, inhibitors, auth, query, and clear-all helpers.
- `crates/unixnotis-daemon/src/daemon/notifications/`: freedesktop notification payload, sender, and limit helpers.

## Build and test

```sh
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets --all-features -- -D warnings
```

## Optional build acceleration

The installer can optionally write a local `.cargo/config.toml` that points to a
wrapper script under `.cargo/unixnotis-rustc-wrapper.sh`. The wrapper uses
`sccache` (compiler output caching) and `mold` (fast linker) when available,
and falls back to plain `rustc` if either tool is missing.

Manual install on Arch:

```sh
sudo pacman -S sccache mold
```

Remove `.cargo/config.toml` and the wrapper script to disable build acceleration.

## CSS validation

```sh
noticenterctl css-check
```

## Logging

- `general.log_level` in `config.toml` sets the default.
- `UNIXNOTIS_DIAGNOSTIC=1` enables capped diagnostic output.
