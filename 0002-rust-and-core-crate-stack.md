# ADR-0002: Rust Implementation and Core Crate Stack

**Status:** Accepted
**Date:** 2026-07-18
**Deciders:** Brian

## Context

Multi-OS targets (Linux, macOS, Windows/PowerShell environments), single-binary distribution to client bastions, mature TUI requirements including terminal raster graphics, and long-lived daemon mode later. Author preference: Rust.

## Decision

Rust, with: `crossterm` (backend; only option with first-class Windows console-mode handling), `ratatui` (TUI; `Marker::Braille` charts as glyph fallback), `ratatui-image` (raster protocols, wrapped — never exposed — by the `termcaps` crate), `image` (decode), `aws-sdk-rust` + `aws-config` with pinned `BehaviorVersion` (official SDK; SSO/Identity Center chain), `tokio`, `serde` + `schemars` (schemas as CI-enforced artifacts), `thiserror`/`anyhow`, `insta` + `proptest` + `cargo-fuzz` (see ADR-0004 consequences), `cargo-dist` for release artifacts with `x86_64-unknown-linux-musl` among targets.

Cargo workspace, one crate per architectural layer (`termcaps`, `statedoc`, `scene`, `render-tui`, `render-json`, `aws-core`, `view-*`, bin), dependency arrows pointing down only.

## Options considered

**Go** — comparable distribution story; TUI ecosystem (bubbletea) strong but terminal-graphics protocol support is thinner and hand-rolled. Viable, not preferred.
**Python/Textual** — fastest iteration; distribution to bastions and startup latency unacceptable for the target contexts.
**Rust (chosen)** — best-in-class TUI + graphics ecosystem, static binaries, author preference; slower initial velocity accepted.

## Consequences

- Easier: distribution (one file per OS), fearless refactoring across the workspace as layers evolve, fuzzing the probe parser natively.
- Harder: contributor pool smaller than Go/Python; async + TUI event-loop learning curve.
- Verify early: whether ratatui has an octant marker (Unicode 16); if not, candidate upstream PR.

## Action items

1. [x] Reserve `sightline` on crates.io before the repo is public. (Published placeholder 0.0.0 on 2026-07-18.)
2. [ ] Pin MSRV and `BehaviorVersion`; wire clippy + rustfmt in CI from commit one.
