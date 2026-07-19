# ADR-0001: Layered State-Observation Architecture (statedoc → scene → renderer)

**Status:** Accepted
**Date:** 2026-07-18
**Deciders:** Brian

## Context

The project began as a reaction to AWS console resource cost (500–700 MiB per tab) but the real goal is a family of views over AWS state: ECS/CodeDeploy deployments, Application Signals, CloudFormation/Service Catalog, and more. Anticipated frontends over time: CLI/JSON, TUI (with progressive terminal-graphics enhancement), local web serve mode, developer portal plugins (Backstage/Port), and an MCP server for agents. The architecture must let views be written once and consumed everywhere.

## Decision

Three strictly separated layers:

1. **Statedoc** — versioned, presentation-free JSON documents per entity (see `SPEC-statedoc.md`), produced by domain pollers. The wire contract and the only integration surface external consumers ever see.
2. **Scene** — semantic render primitives (`Table`, `Gauge`, `StateMachine`, `TimeSeries`, `Badge`, …) with layout *hints*, produced by views from statedocs. Never serialized to the wire.
3. **Renderer** — consumes `(Scene, CapabilityRecord)` and chooses concrete representation. Implementations: `render-tui`, `render-json` (bypasses scene, serializes statedoc), future `render-web`.

Views depend on statedoc + scene only; never on renderers or terminal capabilities.

## Options considered

**A. Views render directly (k9s-style monolith)** — fastest first view; every subsequent frontend requires touching every view; portal/MCP integration requires retrofitting a data layer. Rejected: optimizes the least important milestone.

**B. Statedoc-only, no scene layer** — renderers interpret domain documents directly; every renderer must understand every domain. Rejected: N×M coupling between domains and frontends.

**C. Three layers (chosen)** — one extra abstraction (scene) buys N+M coupling: a new domain writes one statedoc→scene mapping; a new frontend writes one scene interpreter.

## Consequences

- Easier: adding frontends (web, portal, MCP are adapters); testing (snapshot Scenes, not screens); contract-first consulting reuse.
- Harder: the first view costs more than a monolith would; scene primitive design must generalize (accepted risk: revisit primitives when the second view lands).
- Revisit: scene layout-hint semantics once two views exist.

## Action items

1. [ ] Workspace skeleton with crate boundaries enforcing the dependency direction.
2. [ ] Scene primitive set drafted against the ecs-deploy view, reviewed against appsignals before freezing.
