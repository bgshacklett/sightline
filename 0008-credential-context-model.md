# ADR-0008: Credential & Context Model — Identity Center Bootstrap with Context Indirection

**Status:** Accepted
**Date:** 2026-07-18
**Deciders:** Brian

## Context

Target users live in AWS Identity Center orgs with `~/.aws/config` profiles — named arbitrarily per user, which makes "point the tool at prod-payments" unportable. Multi-account fan-out is a future need. The eventual daemon must run on task roles/IRSA with zero interactive assumptions.

## Decision

1. **Context indirection:** sightline's own config (`contexts.toml`) maps stable context names → profile names (and later, fleets of them). Views and CLI arguments reference contexts, never profiles. This respects existing hand-named profiles instead of fighting them.
2. **`sightline config bootstrap`:** using an SSO-OIDC token, enumerate `sso:ListAccounts` + `sso:ListAccountRoles`; generate any missing profiles deterministically (`sightline-{account-alias}-{permission-set}`) inside a **fenced managed block** in `~/.aws/config` (idempotent re-runs; user-owned profiles never touched), using modern `[sso-session]` blocks (one session, N thin profiles); write/update the context map. Where suitable profiles already exist, bootstrap maps contexts onto them rather than duplicating.
3. **Strict provider-chain discipline in `aws-core`:** all credential resolution via `aws-config`'s chain; no code path may assume an interactive SSO login exists. The daemon inherits everything by construction.
4. Fan-out orchestration (concurrency, throttle budgets across accounts) deferred; the context map's shape leaves room for context-groups.

## Options considered

**Profiles as the identity layer** — zero new concepts; unportable across machines/users and collides with existing naming. Rejected.
**Tool-owned credential store** — bypasses `~/.aws/config` entirely; fights every other AWS tool the user runs. Rejected.
**Context indirection + managed-block bootstrap (chosen).**

## Consequences

- Easier: shareable runbooks/docs reference contexts; greenfield machines bootstrap in one command; daemon migration.
- Harder: one more config file; managed-block writer must be conservative and reversible (marker comments, backup on write).
- Revisit: context-groups and fan-out budgets at multi-account view time; GovCloud Identity Center endpoints in bootstrap fixtures.

## Action items

1. [ ] `contexts.toml` schema + resolution precedence (flag > env > default context).
2. [ ] Bootstrap dry-run mode showing the exact diff before writing.
