# ADR-0006: Entity Reference Grammar (Custom Refs, Not ARNs; Partition-Registry Multi-Cloud Stance)

**Status:** Accepted
**Date:** 2026-07-18
**Deciders:** Brian

## Context

Every statedoc, daemon route, MCP tool argument, and portal catalog annotation needs one canonical join key per observed entity. GovCloud (`aws-us-gov`) is a day-one requirement given the author's FedRAMP work. Multi-cloud (Azure, GCP, self-hosted) is plausible-someday but explicitly not being built.

## Decision

Adopt `SPEC-entity-ref.md` as normative:

```
{type}:{partition}/{account}/{region}/{resource-path}
```

1. **Custom grammar, not ARNs**, because ARNs are structurally inconsistent (S3 omits account+region; delimiter varies), URL/CLI-hostile, and one logical entity may span several ARNs. Every identity block carries the ARN(s); each type-registry entry defines a bidirectional ARN↔ref mapping.
2. **Partition is mandatory and comes from an open registry** that also owns the account-format rule per partition (`aws*` = 12 digits). This is the multi-cloud stance: the *grammar* is provider-neutral; provider specificity lives entirely in registries. A future provider = new partition entries + new type entries + a separate poller backend crate — additive, never a grammar change. Building any non-AWS support now: rejected (YAGNI); precluding it via a hardcoded 12-digit account rule: also rejected (needless future break for zero present benefit).
3. `global` region sentinel for regionless resources; resource-path case preserved and significant; `* ? #` reserved for a future selector grammar; type registry additions additive, path-shape changes breaking.

## Options considered

**Raw ARNs as refs** — zero invention; fails uniformity, ergonomics, and multi-ARN entities. Rejected.
**Backstage-style `kind:namespace/name`** — proven shape but namespace conflates account/region/partition, which the tool must keep distinct for GovCloud correctness. Informed the design; not adopted.
**Custom grammar with partition registry (chosen).**

## Consequences

- Easier: GovCloud is structural; URL/CLI/MCP ergonomics; selector grammar can arrive without v2; provider extension without breaking existing refs.
- Harder: a parser, canonicalization rules, and an ARN mapping per type must be built and conformance-tested (proptest round-trip + fuzz rejection, GovCloud fixtures mandatory).
- Revisit: selector grammar at daemon list-API time; org-scoped entities when a view needs them.

## Action items

1. [ ] `EntityRef` type in the `statedoc` crate with the conformance suite from the spec.
2. [ ] GovCloud fixtures in every type's ARN-mapping tests from the first commit.
