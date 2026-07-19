# SPEC: Entity Reference (`entity-ref/v1`) — DRAFT 0.1

Status: **draft for review** · Applies to: all statedoc schemas, daemon API paths, MCP tool parameters, portal catalog annotations

## Purpose

An entity ref is the canonical, stable identifier for a subject observed by the tool. It is the join key between statedocs and every external consumer (TUI targeting, web routes, Backstage catalog annotations, MCP tool arguments). It must be:

- **Deterministic** — the same AWS resource always produces byte-identical refs
- **Partition-complete** — GovCloud (`aws-us-gov`) and China (`aws-cn`) are first-class, not encoded exceptions
- **URL- and CLI-friendly** — usable as a path segment and a shell argument without quoting gymnastics
- **Parseable without a registry** — structure is recoverable from the string alone; only *semantics* of the resource path require the type registry

## Grammar

```
entity-ref     = type ":" partition "/" account "/" region "/" resource-path
type           = lower-kebab                ; from the type registry
partition      = lower-kebab                ; from the partition registry (open set)
account        = 1*acct-char                ; format validated per partition registry entry
acct-char      = ALPHA / DIGIT / "-"
region         = region-code | "global"    ; "global" for regionless resources (IAM, CloudFront)
resource-path  = segment *( "/" segment )  ; ordering = containment hierarchy, per type registry
segment        = 1*seg-char                ; case-preserving
seg-char       = %x21-7E excluding "/" ":" "*" "?" "#" "%"
```

Rules:

1. The **first `:`** splits `type` from the locator; `:` may not appear elsewhere.
2. `type`, `partition`, `region` are lowercase in canonical form. `resource-path` segments **preserve case** (AWS resource names are case-sensitive) and compare case-sensitively.
3. No empty segments, no trailing slash.
4. `*`, `?`, `#` are **reserved** for a future selector grammar (see Open Questions) and are invalid in a concrete ref.
5. Characters outside `seg-char` occurring in an underlying AWS name (rare; e.g. IAM's `+=,.@` set is allowed) are percent-encoded in the ref; `%` therefore only appears as an escape introducer.
6. Canonical equality = byte equality of canonical form. Producers MUST emit canonical form; parsers MAY accept and canonicalize uppercase partition/region.

## Partition registry

The partition slot names the **provider realm** and selects the account-format validation rule. The *grammar* is provider-neutral; the *registry* is where provider specificity lives. v1 defines only AWS partitions — other providers are future registry additions (additive, non-breaking), not grammar changes.

| partition | account format rule | status |
|---|---|---|
| `aws` | exactly 12 digits | defined |
| `aws-us-gov` | exactly 12 digits | defined |
| `aws-cn` | exactly 12 digits | defined |
| *(future, illustrative)* `azure`, `azure-gov` | subscription GUID | reserved concept, undefined |
| *(future, illustrative)* `gcp` | project ID | reserved concept, undefined |
| *(future, illustrative)* `self` | deployment-defined | reserved concept, undefined |

Entity types are provider-scoped by construction (`ecs-service` is meaningful only in `aws*` partitions); each type-registry entry lists its valid partitions. A future non-AWS provider arrives as: new partition registry entries + new type registry entries + a separate poller backend crate. Nothing in existing refs changes.

## Examples

```
ecs-service:aws/111122223333/us-east-1/prod-cluster/orders-svc
ecs-service:aws-us-gov/444455556666/us-gov-west-1/prod-cluster/orders-svc
cfn-stack:aws/111122223333/us-east-1/network-baseline
iam-role:aws/111122223333/global/service-role/orders-task-role
appsignals-service:aws/111122223333/us-east-1/orders-svc
sc-product:aws/111122223333/us-east-1/prod-a1b2c3d4e5f6
```

Note `iam-role`: IAM paths map naturally onto `resource-path` segments (`service-role/orders-task-role`), so hierarchical IAM names need no special casing.

## Relationship to ARNs

**Refs are not ARNs, but every ref carries its ARN(s).** Rationale (recorded for the ADR):

- ARNs are structurally inconsistent — S3 ARNs omit account and region; some ARNs use `:` and some `/` as the resource delimiter — which makes them unfit as a uniform join key.
- ARN colons are hostile to URLs and CLI ergonomics.
- One logical entity may aggregate several ARNs (an ECS service under deployment involves the service and its task sets).

Each type-registry entry defines a **bidirectional ARN↔ref mapping**. The ARN(s) live in the statedoc identity block:

```json
"identity": {
  "ref": "ecs-service:aws/111122223333/us-east-1/prod-cluster/orders-svc",
  "type": "ecs-service",
  "partition": "aws",
  "account_id": "111122223333",
  "region": "us-east-1",
  "resource_path": ["prod-cluster", "orders-svc"],
  "arns": [
    "arn:aws:ecs:us-east-1:111122223333:service/prod-cluster/orders-svc"
  ],
  "labels": { "account_alias": "prod-payments" }
}
```

`labels` is display-only, never identity: account aliases, friendly names, and tags may change without changing the ref.

## Type registry (initial)

| type | resource-path shape | primary ARN pattern |
|---|---|---|
| `ecs-cluster` | `{cluster}` | `arn:{p}:ecs:{r}:{a}:cluster/{cluster}` |
| `ecs-service` | `{cluster}/{service}` | `arn:{p}:ecs:{r}:{a}:service/{cluster}/{service}` |
| `codedeploy-deployment` | `{application}/{deployment-id}` | `arn:{p}:codedeploy:{r}:{a}:deploymentgroup:…` |
| `cfn-stack` | `{stack-name}` | `arn:{p}:cloudformation:{r}:{a}:stack/{name}/{id}` — stack *id* GUID recorded in `arns`, not in the ref (refs track the logical stack) |
| `sc-product` | `{provisioned-product-id}` | `arn:{p}:servicecatalog:…` |
| `appsignals-service` | `{service-name}` | (Application Signals service; ARN mapping TBD in domain schema work) |
| `iam-role` | `{path…}/{role-name}` | `arn:{p}:iam::{a}:role/{path…}/{name}` (region = `global`) |

Registry additions are **additive, non-breaking**. Changing an existing type's path shape is **breaking** and requires `entity-ref/v2`.

## Conformance tests

A conforming implementation MUST pass:

1. **Round-trip**: `format(parse(ref)) == ref` for all valid examples; property-tested over generated refs (proptest strategy per grammar).
2. **Rejection**: empty segments, trailing `/`, embedded `:`/`*`/`?`/`#`, accounts violating their partition's format rule, unregistered partitions → parse error, never panic (fuzz target).
3. **Partition coverage**: every valid/invalid fixture set includes `aws-us-gov` cases.
4. **ARN mapping**: for each registry type, ARN→ref→ARN fixtures for `aws` and `aws-us-gov`.
5. **Canonicalization**: mixed-case partition/region inputs canonicalize; resource-path case is preserved.

## Open questions (deliberately deferred)

- **Selector grammar** — patterns like `ecs-service:aws/111122223333/us-east-1/prod-cluster/*` for list operations. Reserved characters guarantee forward compatibility; grammar defined when the daemon list API exists.
- **Org-scoped entities** (Identity Center, Organizations resources): current position is "they live in the management/delegated-admin account's ID"; revisit when a view needs them.
- **Max length**: no limit specified; revisit if a consumer (catalog annotation value limits?) imposes one.
- **Registry location**: inline here for now; extract to `REGISTRY.md` when it outgrows a table.
