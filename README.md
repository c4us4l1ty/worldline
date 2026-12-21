## License & Copyright

**Copyright (c) 2026 c4us4l1ty. All Rights Reserved.**

*This repository is strictly proprietary. You may 
NOT use, modify, sub-license, or redistribute this code for any purpose without permission.*

<div align="center">
<pre>
██╗    ██╗ ██████╗ ██████╗ ██╗     ██████╗ ██╗     ██╗███╗   ██╗███████╗
██║    ██║██╔═══██╗██╔══██╗██║     ██╔══██╗██║     ██║████╗  ██║██╔════╝
██║ █╗ ██║██║   ██║██████╔╝██║     ██║  ██║██║     ██║██╔██╗ ██║█████╗  
██║███╗██║██║   ██║██╔══██╗██║     ██║  ██║██║     ██║██║╚██╗██║██╔══╝  
╚███╔███╔╝╚██████╔╝██║  ██║███████╗██████╔╝███████╗██║██║ ╚████║███████╗
 ╚══╝╚══╝  ╚═════╝ ╚═╝  ╚═╝╚══════╝╚═════╝ ╚══════╝╚═╝╚═╝  ╚═══╝╚══════╝
       BY C4US4L1TY                                                                 
</pre>
</div>
## Welcome to Worldline!

You've just landed in a brand-new tool called **Worldline**. Here's what that means in plain English:

- **Local-first:** Everything runs on your own machine (or in the Tauri desktop app on Linux/macOS/Windows). No cloud, no remote server you have to manage.
- **Zero-knowledge:** No emails, no accounts, no lists. A single 12-word BIP-39 mnemonic is your identity — like a strong passphrase. Every sync operation is encrypted end-to-end, so even the relay never sees your plaintext.
- **One directive at a time:** The whole system is built around a single, non-negotiable command (called a *directive*). You type one thing, and the Master Architect figures out the goal, milestones, and plan. Think of it as a personal command center that handles the rest.
- **No API keys needed:** Manual goal creation works with no API key at all. OpenAI-compatible adapters (OpenRouter, Google, bytez.com) are available if you want AI planning.

In short: **Worldline is a simple, private command-line workspace that turns your one-line intent into real actions — offline, secure, and fully yours.**

### Quick start for newcomers
- Build the core once: `cargo test --workspace`
- Launch the desktop shell: `cd crates/wl-app && cargo tauri dev` (browser mock at http://localhost:1420)
- Run the blind relay locally: `./target/debug/wl-relay`

That's all you need to get going!

## Architecture

```
Worldline/
├── crates/
│   ├── wl-core/       Pure-Rust core: crypto identity, HLC, SQLite store,
│   │                  CRDT LWW engine, Tier-3 heuristic engine, AI dispatch
│   ├── wl-protocol/   Wire types shared by client & relay
│   ├── wl-relay/      Axum blind-blob relay (Ed25519 challenge auth,
│   │                  opaque ciphertext routing; sqlite dev / postgres prod)
│   ├── wl-sync/       Offline outbox drain + pull/apply + deterministic merge
│   └── wl-app/        Tauri v2 desktop shell (420×747, non-maximizable)
│       └── ui/        Shared Dioxus (wasm) single-directive canvas
```

**Identity (PRD §3):** 128-bit OS entropy → 12-word BIP-39 mnemonic →
HKDF-SHA256 with versioned labels → Ed25519 signing key (relay auth; pubkey
hex = Account ID) + ChaCha20-Poly1305 payload key (E2EE of every sync op).
The relay stores only opaque ciphertext it can never decrypt.

**Sync (US-4):** every local write lands in SQLite with HLC metadata and an
encrypted op in the durable outbox. Reconnection drains the outbox, pulls
remote ops after a cursor, decrypts, and merges deterministically (LWW with
device-id tie-break + tombstones). Convergence is property-tested.

**AI (PRD §4, BYOK):** Tier-1 Master Architect (raw intent → names the goal,
then milestones and directives) and Tier-3 local Rust engine (offline, timers,
phases, escape-hatch reactions, velocity EWMA). The Tier-2 Tactical Dispatcher
was removed 2026-09-27 along with its morning-briefing screen; the canvas is
the directive, and a second AI tier that authored a day of directives had no
surface left to justify it.
OpenAI-compatible adapters (OpenRouter, Google, bytez.com). The model list is
discovered live from the provider — a model released upstream is
selectable without a Worldline release. Manual goal creation works with no API
key at all.

## Build & run

### Core, relay, sync (any machine)
```bash
cargo test --workspace        # 283 tests: crypto vectors, HLC, CRDT convergence,
                              # engine invariants, relay auth/pull, two-device sync
cargo run -p wl-relay         # blind relay on 127.0.0.1:8080 (SQLite backend)
```

### Android client (Android 8.0+, no server needed to launch)

Use the **Android APK** workflow artifact for a debug build, or build and
install it locally with the [Android setup guide](docs/ANDROID.md). The app
bundles the UI and uses the same Rust engine, SQLite and Stronghold vault
as desktop. Manual goals and the task ledger work offline; AI planning and
cross-device sync require separate configuration in Settings.

### Desktop client (needs Tauri's Linux deps once)
```bash
bash scripts/setup-linux.sh   # sudo apt webkit/gtk headers + cargo install tauri-cli, dioxus-cli
cd crates/wl-app
cargo tauri dev               # 420×747 window, dark graphite theme (summon from the taskbar)
cargo tauri build             # bundle .deb/.AppImage
```

### Relay, Postgres backend (production parity)
```bash
docker compose up -d          # Postgres on :5433
cargo run -p wl-relay --no-default-features --features postgres \
    # with WL_RELAY_PG_URL=postgres://worldline:worldline@localhost:5433/worldline_relay
```

### UI in a browser (mock harness, no shell needed)
```bash
cd crates/wl-app/ui && dx serve   # mock command layer enables full UI development
```

## Development workflow (low-CPU)

First builds are heavy (Tauri pulls ~600 crates); everything after is
incremental. Rules of thumb:

```bash
export CARGO_BUILD_JOBS=4   # cap parallel codegen; add to your shell profile

# UI-only work: browser mock, zero Rust recompiles (~0 idle CPU)
cd crates/wl-app/ui && dx serve

# Full app, iterative: capped compile, no file watchers
CARGO_BUILD_JOBS=4 cargo tauri dev --no-watch   # run from crates/wl-app

# Full app, daily use: build once, run the binary (no watchers, no dev server)
cargo tauri build --no-bundle                   # from crates/wl-app
./crates/wl-app/target/release/wl-app

# Relay: already in target/ — run the binary directly, no cargo overhead
./target/debug/wl-relay                         # :8080, SQLite backend; ~0 idle CPU
```

> **Do not run `crates/wl-app/target/debug/wl-app` directly.** Tauri picks
> its frontend at compile time from the `custom-protocol` Cargo feature,
> which only `cargo tauri build` sets. A plain `cargo build` produces a
> binary that loads `http://localhost:1420`, so with no dev server running
> the window shows the browser's own error page —
> *"Could not connect to localhost: Connection refused"* — which looks
> like a broken app but is not one. Use the release binary above, or
> `cargo tauri dev`, which starts the server for you.

The UI is Rust/Dioxus compiled to wasm; building it does not require Node or
npm. The optional WebView bridge tests use Node's built-in test runner.

## Design system

UI follows `.opencode/skills/worldline/SKILL.md`: matte graphite `#131312`
canvas, `#20201F` directive card, cream `#DAD5C7` CTA, coral `#E26D52`
beacon (the active step badge and the create-goal button — the session timer
that used to be its headline use was removed 2026-09-26), DM Sans / Doppio
One / ui-monospace typography, zero-guilt velocity treatment. Exactly one
directive is rendered at any moment, over a single floating menu control.
The canvas is read-only; open the menu to resolve tasks in the Entropy Log
or run the evening check-in. No streaks, no alarm red.
Secondary pages centre their title over a floating back chevron;
appearance preferences are switches, and sync lives in Settings rather than
on the canvas. Goal creation is a compose screen: one bare free-text field
owns the page, you type intent in your own words, and the Master Architect
names the goal and builds the plan. "Create manually" takes the same text
and needs no API key.

## Environment

- Noise: none. No telemetry, no accounts, no identifiers.
- Secrets: mnemonic + API keys are process/Stronghold-resident; they never
  enter SQLite, the DOM, or the relay.
- PRD deltas are logged in `docs/PRD-DELTAS.md`.

## Verification commands

| Scope              | Command                                            | Status |
|--------------------|----------------------------------------------------|--------|
| Core/relay/sync    | `cargo test --workspace`                            | 283 pass |
| Lints              | `cargo clippy --workspace --all-targets`           | clean  |
| Formatting         | `cargo fmt --all -- --check`                        | clean  |
| UI wasm + tests    | `cd crates/wl-app/ui && cargo test -p wl-ui` + `cargo check --target wasm32-unknown-unknown` | 76 pass, clean |
| Desktop shell      | `cargo test/clippy --manifest-path crates/wl-app/Cargo.toml` | 32 pass, clean (live-relay handshake, vault round-trip, real-IPC arg-binding tests) |
| Desktop bundle     | `cd crates/wl-app && cargo tauri build` (after setup script) | by user |
| WebView bridge     | `node --test scripts/test-webview-bridge.cjs` | covers Android Back and mock/native separation |
| Android APK        | `cd crates/wl-app && cargo tauri android build --debug --apk` (see [Android setup](docs/ANDROID.md)) | Android APK workflow |
