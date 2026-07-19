# SPEC: Statedoc Envelope & Contract Policy (`statedoc-envelope/v1`) — DRAFT 0.2

Status: **draft for review** · Consumers: TUI, JSON output, web serve, daemon API, MCP server, portal plugins

## Purpose

Every observation sightline produces is a **statedoc**: a versioned, presentation-free JSON document describing the state of one entity at one moment. The envelope defined here is common to all domains; domain payloads (`ecs-deploy/v1`, `appsignals/v1`, …) live inside envelope sections and are versioned independently.

## Envelope shape

```json
{
  "schema": "statedoc/ecs-deploy/v1",
  "revision": 3,
  "produced_by": "sightline 0.4.1",
  "observed_at": "2026-07-18T14:02:11Z",
  "sequence": 17,
  "identity": {
    "ref": "ecs-service:aws/111122223333/us-east-1/prod-cluster/orders-svc",
    "type": "ecs-service",
    "partition": "aws",
    "account_id": "111122223333",
    "region": "us-east-1",
    "resource_path": ["prod-cluster", "orders-svc"],
    "arns": ["arn:aws:ecs:us-east-1:111122223333:service/prod-cluster/orders-svc"],
    "labels": { "account_alias": "prod-payments" }
  },
  "sections": {
    "service":    { "status": "ok",    "observed_at": "2026-07-18T14:02:11Z", "data": { } },
    "deployment": { "status": "ok",    "observed_at": "2026-07-18T14:02:10Z", "data": { } },
    "alarms":     { "status": "stale", "observed_at": "2026-07-18T13:58:40Z",
                    "age_seconds": 211, "data": { } },
    "traffic":    { "status": "unavailable", "data": null }
  },
  "errors": [
    { "section": "alarms",  "source_api": "cloudwatch:DescribeAlarms",
      "kind": "throttled", "message": "Rate exceeded", "at": "2026-07-18T14:02:11Z" },
    { "section": "traffic", "source_api": "elbv2:DescribeTargetHealth",
      "kind": "access_denied", "message": "…", "at": "2026-07-18T14:02:11Z" }
  ]
}
```

Field rules:

- `schema` — `statedoc/{domain}/v{major}`. Appears here **and** in the schema artifact filename (`schemas/{domain}.v{major}.json`).
- `revision` — monotonically increasing integer per schema major; bumped on any additive change. Committed schema artifacts embed it.
- `observed_at` — envelope-level: when this document was assembled. Section-level: when that section's data was actually observed (they differ exactly when a section is `stale`).
- `sequence` — monotonic per `(identity.ref, producer)`; consumers MUST tolerate gaps (a missed poll is not an error) and MUST discard out-of-order documents. Exists so a Stage-2 change feed needs no schema break.
- `identity` — per `SPEC-entity-ref.md`. `labels` is display-only and never used for equality or joins.
- `sections` — domain-defined names; each section is independently sourced from one or more API calls and independently degradable.
- `errors` — machine-usable provenance for every non-`ok` section. `kind` is a closed-with-`unknown` enum: `throttled | access_denied | not_found | timeout | api_error | unknown`.

## Section status semantics

| status | meaning | data field |
|---|---|---|
| `ok` | fresh observation succeeded | present |
| `degraded` | observation partially succeeded (e.g. one page of a paginated call failed) | present, incomplete |
| `stale` | fresh observation failed; showing last-known-good with `age_seconds` | present, old |
| `unavailable` | no data, fresh or cached | `null` |

**Renderer obligation (normative):** every frontend MUST visibly flag any non-`ok` section — TUI badge/color on the affected region, web banner, and MCP tool responses MUST include section status so agents cannot silently consume stale data. Degradation is loud. It is never fatal: a statedoc with one `ok` section is a valid, renderable statedoc.

## Section boundary rule (normative)

Section boundaries MUST be justified semantically — each section is a coherent aspect of the entity's state, meaningful to a consumer who knows nothing about how it was observed. Alignment between sections and source API calls (as in `docs/ecs-deploy-data-flow.md`) is a present-day implementation convenience, never a constraint on section design. Re-stitching the observation call graph behind unchanged sections is always a non-breaking change; conversely, an AWS API restructuring is never, by itself, justification for a section change. (Rationale: sections are part of the frozen contract; the call graph is a hidden design decision that must remain free to change — see ADR-0001 and Parnas, *On the Criteria to Be Used in Decomposing Systems into Modules*, 1972.)

## Versioning policy (ratified 2026-07-18)

1. **Breaking** (requires new major, new schema file): removing or renaming a field; changing a field's type; narrowing semantics; changing a section's name; changing entity-ref shape for the domain.
2. **Additive** (revision bump only): adding an optional field; adding a section; **adding an enum variant** — made additive by rule 3.
3. **Every statedoc enum carries `#[serde(other)] Unknown`** in Rust and documents the open-set contract in JSON Schema. Consumers MUST treat `Unknown` as renderable (display raw string, severity-neutral).
4. **Readers ignore unknown fields.** No `deny_unknown_fields`, anywhere, ever.
5. **CI contract check:** generated schema (via `schemars`) is diffed against the committed artifact. Any diff without a `revision` bump fails the build. Any removal/type-change/narrowing without a major bump fails the build. Majors are supported N-1 once the daemon exists; until then, latest-only.

## Presentation-free rule (normative)

Statedocs contain **no** pre-rendered strings, colors, glyphs, icons, or layout hints. State is expressed as semantic enums (`Severity`, `HookState`, `TrafficShiftPhase`, …) and raw values with units (`age_seconds`, `bytes`, `ratio`). Mapping semantics to visuals is exclusively a renderer concern (scene layer and below). A statedoc that would render differently in two frontends *because of its own content* is a spec violation.

## Open questions (deferred)

- Compression/size budget for `data` payloads when the daemon serves fleets (revisit at Stage 2).
- Whether `errors[].message` should be redacted-by-default in shared contexts (client-name leakage via API error strings) — revisit before daemon mode; likely a serve-time filter, not a schema change.
- Retention/location of last-known-good cache backing `stale` (implementation detail of the poller, but the `age_seconds` contract depends on it existing).
