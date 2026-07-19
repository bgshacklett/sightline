# ADR-0003: Permanent Read-Only Posture, IAM-Enforced, with Artifact-Based Change Egress

**Status:** Accepted (declared permanent — supersession requires explicit revocation of this ADR)
**Date:** 2026-07-18
**Deciders:** Brian

## Context

The tool observes production infrastructure and will expose that observation to AI agents via MCP. Once agents can see deployment state, pressure to let them act (roll back, stop deployments) is predictable. Direct mutation from an observation tool creates a new incident class (e.g., an agent misreading an alarm and rolling back a healthy canary) and collapses the separation between observing and changing that change-management frameworks (NIST 800-53 CM-3/CM-4) exist to preserve.

## Decision

1. **sightline never mutates cloud resources.** No write API calls, in any mode, permanently.
2. **Enforced structurally, not behaviorally:** documented credential requirements are a viewer-class IAM policy. Even a bug, compromised dependency, or well-meaning PR cannot mutate — the API rejects it. The guarantee is a property of the deployment, verifiable by a client security review in one sentence.
3. **Change egress is artifact-based:** when a view suggests action, sightline emits a change-proposal artifact (future `change-proposal/v1` schema) carrying the triggering statedoc snapshot as evidence, pushed into a proper change workflow (ServiceNow/Jira/pipeline). Execution belongs to the change system, never to sightline.
4. MCP surface follows automatically: observation tools only; no mutation tool tier exists to gate.

## Options considered

**A. Read-only now, actions later behind approval gates** — keeps options open; erodes the security-review story ("read-only… mostly") and invites scope creep. Rejected.
**B. Read-write with human confirmation** — standard for ops TUIs (k9s); wrong for this tool's compliance-adjacent positioning and MCP exposure. Rejected.
**C. Permanent read-only + artifact egress (chosen)** — observation and change stay separated; the tool becomes an *evidence generator* whose proposals arrive pre-packaged with justification, which is exactly the shape auditable change records want.

## Consequences

- Easier: security review, client trust, MCP threat model (read-only tools are pure upside), FedRAMP-adjacent conversations.
- Harder: "fix it from the view" convenience is deliberately unavailable; users pivot to their existing change process with a sightline-generated artifact in hand.
- Creates: a future `change-proposal/v1` schema family and per-target adapters (Jira/ServiceNow) — still zero AWS-write.

## Action items

1. [ ] Publish the reference viewer IAM policy alongside the first release.
2. [ ] State the posture in README line one; add a CI check rejecting any `aws-sdk` write-operation import in the workspace.
