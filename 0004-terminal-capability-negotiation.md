# ADR-0004: Query-Based Terminal Capability Negotiation (Sentinel Pattern)

**Status:** Accepted
**Date:** 2026-07-18
**Deciders:** Brian

## Context

Raster output (Kitty graphics protocol, Sixel, iTerm2 IIP) is a progressive enhancement over glyph rendering (octants/braille/half-blocks). Emitting a protocol the terminal doesn't support sprays escape garbage into scrollback — the worst failure mode for a tool run on client bastions. Environment variables identify the terminal that *started* a session, not the one currently rendering (fail under SSH, tmux, reattachment); tty queries round-trip through the real terminal.

## Decision

1. **Interrogate the tty; treat env vars as pre-filters and hints only.**
2. **Sentinel pattern:** batch all probes (XTVERSION, kitty graphics query, XTSMGRAPHICS, cell-size `CSI 16 t`, OSC 11 background) in one write, terminated by DA1 (`CSI c`), which every terminal answers; read until the DA1 response (outer cap ~2 s). One round trip, latency-adaptive, no guessed timeouts. Sixel is advertised in the DA1 response itself (attribute 4).
3. **Ladder:** not-a-tty → structured output; explicit override (`--graphics` / `SIGHTLINE_GRAPHICS`) → forced; `TERM=dumb`/`CI`/`NO_COLOR` → degraded; cache hit (keyed on XTVERSION identity + TERM + TMUX/SSH markers) → reuse; else probe. Selection: kitty ► iterm2 ► sixel ► glyph tier.
4. **Quirk table** keyed by XTVERSION identity overrides probe results (e.g., Windows Terminal: sixel ≥1.22, no kitty; VS Code: gated by `enableImages`). Disagreements between probe and table are logged as field data.
5. **tmux policy (documented limitation):** trust tmux's own DA1; attempt kitty unicode-placeholder mode via passthrough (the one raster path that survives tmux's grid model); otherwise glyphs. No round-trip probing through tmux — responses aren't reliably forwarded.
6. Output is a serializable **CapabilityRecord** with per-capability `provenance` (`probe` | `quirk-table` | `env` | `override`), consumed by renderers; probe internals never leak upward. Implementation wraps `ratatui-image::Picker::from_query_stdio()` rather than reimplementing the probe.

## Options considered

**Env-var detection** — simple; structurally wrong under SSH/tmux. Rejected as primary (retained as hints).
**Fixed-timeout probing** — either slow locally or broken over high-latency links. Rejected.
**Sentinel-pattern querying (chosen).**

## Consequences

- Easier: correct behavior over SSH; debuggability (`sightline caps` prints the record + renders a test card); "no garbage on the bastion" stated as a testable invariant — for any (Scene, CapabilityRecord), dispatch never selects a protocol the record doesn't claim (proptest).
- Harder: raw-mode discipline (probe before TUI init; restore-on-panic guard); Windows `SetConsoleMode` handling; parser must be total on untrusted stdin bytes (cargo-fuzz target — terminal graphics parsers have a documented crash history).
- Revisit: kitty-placeholder/tmux support scoped behind a flag for v1.

## Action items

1. [ ] `termcaps` crate + `sightline caps` as the first shippable milestone, before any AWS surface.
2. [ ] Fuzz target on the response parser; raw-mode `Drop` guard with panic-path coverage.
