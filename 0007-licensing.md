# ADR-0007: Licensing — Dual MIT OR Apache-2.0, Personal Open-Source Project

**Status:** Accepted
**Date:** 2026-07-18
**Deciders:** Brian

## Context

Personal project, no employer involvement or IP entanglement. Requirement: permissive open source, explicitly no copyleft. The tool is consulting-adjacent — clients and their security teams will evaluate it, and pieces may be vendored.

## Decision

Dual-license **`MIT OR Apache-2.0`** (SPDX expression), the Rust ecosystem convention. Apache-2.0 supplies the explicit patent grant; MIT preserves maximal vendoring compatibility. Contributions accepted under the same dual license (inbound = outbound), stated in the README; no CLA.

## Options considered

**MIT only** — simplest; no patent grant. **Apache-2.0 only** — patent grant; excludes rare MIT-only-compatible contexts and diverges from Rust norms. **BSD-3** — no advantage over MIT here. **Dual (chosen)** — costs nothing, removes every objection, matches ecosystem expectations for crates.

## Consequences

- Easier: adoption in any client context; crates.io publication; drive-by contributions.
- Constrains: dependencies must remain permissive-compatible (enforce with `cargo-deny` license allowlist in CI).

## Action items

1. [ ] `LICENSE-MIT`, `LICENSE-APACHE`, SPDX field in every `Cargo.toml`.
2. [ ] `cargo-deny` license check in CI from commit one.
