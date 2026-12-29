# Contributing to Vloxximity

Find or open an [issue](https://github.com/DeandreT/vloxximity/issues)
for the change. For a voice bug, describe the room, voice mode and what
each player heard. For a proposal, explain what you want players to be
able to do. Keep unrelated fixes separate.

## Build and check the affected side

Use stable Rust from the workspace root. See the [README](README.md) for
client setup, audio devices and relay configuration. The [CI builds](.github/workflows/ci.yml)
use `RUSTFLAGS="-D warnings"`.

For the Linux relay:

```sh
cargo fmt --all --check
cargo check -p vloxximity-server
cargo test -p vloxximity-server --locked
cargo build -p vloxximity-server --release --locked
```

For the Nexus addon, use the Windows MSVC toolchain and target:

```sh
rustup target add x86_64-pc-windows-msvc
cargo build -p vloxximity-client --target x86_64-pc-windows-msvc --release --locked
```

On Linux, follow the README's `cargo-xwin` setup to cross-compile.
Load `target/x86_64-pc-windows-msvc/release/vloxximity_client.dll` in Nexus
for Guild Wars 2 to try the client.

For a local spatial audio check, run
`cargo run -p vloxximity-server -- --testpeer=grid` on a trusted network.
The default relay binds to all interfaces on port 8080 without TLS.
Connect a local client to `ws://localhost:8080/ws` and compare the sound
at different distances. Use `--testpeer=orbit` for motion. For claims about
two players, check both ends with real clients and describe what each heard.

## Send a focused pull request

Link the issue with `Fixes #N` if merging resolves it or `Part of #N` if
work remains. Explain the old and new behavior, why it changed and what
you deliberately left alone.

- Identify the affected client and relay behavior. The client interprets
  `map:`, `party:` and `squad:` prefixes; the relay treats room IDs as opaque.
  Explain any wire compatibility or saved settings and mute changes.
- Give commands and results for the current revision. For each runtime path
  you claim works, name the OS, client or relay setup, action and observation.
  For example, reconnect and check whether a saved mute still applies.
  Distinguish synthetic peers from live players and flag untested paths.
- Attach native before/after screenshots for UI changes or a short recording
  for interactions in the PR description. Keep evidence out of Git and remove
  account names, keys and private audio. For latency or CPU claims, compare
  measurements with the same peer count and audio setup.
- Refresh evidence after relevant changes. Describe any remaining problem
  and how to reproduce it. For documentation alone, check links, commands
  against their source and `git diff --check`.
