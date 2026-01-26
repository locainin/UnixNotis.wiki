# Development

## Workspace layout

- `crates/unixnotis-daemon`: D-Bus daemon and store.
- `crates/unixnotis-center`: Control-center panel UI.
- `crates/unixnotis-popups`: Popup UI.
- `crates/unixnotis-ui`: Shared GTK/UI components and CSS loader.
- `crates/unixnotis-core`: Shared models and configuration.
- `crates/unixnotis-installer`: Installer and systemd integration.
- `crates/noticenterctl`: CLI control tool.

## Build and test

```sh
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets --all-features -- -D warnings
```

## CSS validation

```sh
cargo run --release -p css-check -- --config $XDG_CONFIG_HOME/unixnotis
```

## Logging

- `general.log_level` in `config.toml` sets the default.
- `UNIXNOTIS_DIAGNOSTIC=1` enables capped diagnostic output.

