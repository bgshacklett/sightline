# ADR-0005: Statedoc Contract & Versioning Policy

**Status:** Accepted
**Date:** 2026-07-18
**Deciders:** Brian

## Context

Statedocs are the sole integration surface for every current and future consumer (TUI, web, portals, MCP agents). Contract discipline determines whether frontends can evolve independently. Author has an established CONTRACT.md/CI-enforcement practice from IaC module versioning to apply here. Partial failure is routine in multi-API joins (throttling, per-account access denials) and must degrade loudly but never fatally (decided requirement).

## Decision

Adopt `SPEC-statedoc.md` as normative. Load-bearing points, recorded here:

1. Versioned envelope (`statedoc/{domain}/v{major}` in both `schema` field and schema artifact filename; `revision` for additive changes).
2. **Per-section degradation:** `ok | degraded | stale | unavailable` with section-level `observed_at`/`age_seconds` and machine-usable `errors[]` provenance. Renderers are *obligated* to flag any non-`ok` section in every frontend, including MCP responses. One `ok` section = a valid document.
3. **Enum openness rule:** every statedoc enum carries `#[serde(other)] Unknown`, converting variant-addition from breaking to additive. Readers ignore unknown fields universally.
4. **Schemas as CI-enforced artifacts:** `schemars` output committed per version; diff-without-revision-bump fails; narrowing-without-major-bump fails.
5. **Presentation-free rule:** semantic enums and raw values with units only; no strings/colors/glyphs. Violation test: a document that renders differently across frontends *because of its own content* is non-conforming.
6. `sequence` (monotonic, gap-tolerant) present from v1 so a Stage-2 change feed requires no schema break.

## Options considered

**Protobuf/gRPC contracts** — stronger codegen; hostile to the jq/pipeline/portal-annotation consumers and to human inspection. Rejected for the wire; JSON Schema chosen.
**All-or-nothing documents** — simpler; violates the loud-but-not-fatal requirement. Rejected.
**Per-field vs per-section status** — per-field is maximal fidelity but bloats every leaf; sections match API-call granularity, which is where failures actually occur. Per-section chosen.

## Consequences

- Easier: independent frontend/domain evolution; agent consumers get staleness signals they cannot ignore; contract review with clients.
- Harder: schema changes carry process weight from day one (accepted deliberately); envelope adds boilerplate to small views.
- Revisit: N-1 major support window when the daemon ships; error-message redaction before shared/serve contexts.

## Action items

1. [ ] `statedoc` crate: envelope types + schemars derivation + CI compat check.
2. [ ] `ecs-deploy.v1.json` as the first domain schema, pressure-testing the envelope.
