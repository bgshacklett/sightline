# ecs-deploy/v1 — Data Flow & API Stitching

Status: **draft for review** · Companion to `schemas/ecs-deploy.v1.json`

## Scope

v1 covers ECS services with `deploymentController = CODE_DEPLOY` (blue/green via CodeDeploy) — the primary use case. ECS-native service deployments (rolling, and the newer ECS-native blue/green with its own `ServiceDeploymentStatus` lifecycle including `ROLLBACK_*` states) are **out of scope for v1** — they observe different APIs and belong in a sibling domain (`ecs-service-deploy/v1`) or a v2 that adds sections. Recorded so nobody tries to shoehorn them into these sections later.

## The correlation key

The join between ECS and CodeDeploy is not documented where you'd look for it:

> **`ecs:TaskSet.externalId` carries the CodeDeploy deployment ID** (and `startedBy = "CODE_DEPLOY"`), verified against the published API shapes.

This means the poller **never needs the discovery join** (ListApplications → ListDeploymentGroups → BatchGetDeploymentGroups → match `ecsServices[]`) on the hot path — the service's own task sets point directly at the deployment. The discovery join is needed only for the **alarms** section (alarm configuration lives on the deployment group) and is cached aggressively (app/DG membership changes rarely; cache keyed by entity-ref, invalidated on miss).

## Call graph

```
entity-ref ──► {cluster, service}
     │
     ▼
ecs:DescribeServices ────────────────────────────────► [service] section
     │
     ├─ taskSets[] ──────────────────────────────────► [task_sets] section
     │      │ (per task set: externalId, status,
     │      │  stabilityStatus, scale, counts)
     │      │
     │      └─ externalId (deployment ID, deduped) ─┐
     │                                              ▼
     │                                codedeploy:GetDeployment ──► [deployment] section
     │                                              │   (status incl. Baking/Ready,
     │                                              │    rollbackInfo, errorInformation,
     │                                              │    deploymentConfigName, creator)
     │                                              │
     │                     codedeploy:GetDeploymentConfig ───────► deployment.traffic_routing
     │                                              │   (TimeBasedCanary / TimeBasedLinear
     │                                              │    / AllAtOnce + percent/interval)
     │                                              ▼
     │                     codedeploy:ListDeploymentTargets
     │                              └─► GetDeploymentTarget ─┬──► [lifecycle] section
     │                                   (ECSTarget)         │     lifecycleEvents[]
     │                                                       └──► [traffic] section
     │                                        taskSetsInfo[]: taskSetLabel (Blue/Green),
     │                                        trafficWeight, targetGroup, counts
     │
     └─ (cached discovery join, cold path only)
        ListApplications → ListDeploymentGroups → BatchGetDeploymentGroups
              └─ match ecsServices[{clusterName, serviceName}]
                    └─ alarmConfiguration.alarms[] ─► cloudwatch:DescribeAlarms ─► [alarms] section
```

## Section ↔ source mapping

| Section | Source API(s) | Failure isolation notes |
|---|---|---|
| `service` | `ecs:DescribeServices` | If this fails, the whole document is `unavailable` — it's the root. Everything else degrades independently |
| `task_sets` | same call (`taskSets[]`) | Shares fate with `service` |
| `deployment` | `codedeploy:GetDeployment` (+ `GetDeploymentConfig`) | Config sub-call failure → `degraded` (status present, routing plan absent) |
| `lifecycle` | `ListDeploymentTargets` → `GetDeploymentTarget` | Independent; ECS deployments have exactly one target — a missing target while `deployment.status = Created/Queued` is normal, not an error |
| `traffic` | `GetDeploymentTarget.taskSetsInfo[]` | Shares fate with `lifecycle`; weights meaningful only during/after `AllowTraffic` phases |
| `alarms` | cached DG discovery → `cloudwatch:DescribeAlarms` | Most throttle-prone (CloudWatch) and most cacheable; prime `stale` candidate |

## Vocabulary decision: preserve AWS literal values

Statedoc enum values are the **AWS literals, verbatim** (`InProgress`, `Baking`, `STEADY_STATE`, `Blue`), extracted from the published service models (botocore JSON / Smithy — the shapes are the vocabulary source of truth):

- `DeploymentStatus`: `Created | Queued | InProgress | Baking | Succeeded | Failed | Stopped | Ready`
- `LifecycleEventStatus`: `Pending | InProgress | Succeeded | Failed | Skipped | Unknown`
- `TrafficRoutingType`: `TimeBasedCanary | TimeBasedLinear | AllAtOnce`
- `TargetLabel`: `Blue | Green` · `StabilityStatus`: `STEADY_STATE | STABILIZING`
- ECS task set `status`: `PRIMARY | ACTIVE | DRAINING` (string in the model, not a shape enum — treated identically)

Rationale: the open-enum rule (`SPEC-statedoc.md` §Versioning rule 3) means unknown values pass through and render raw anyway, so a normalization layer would be a second value space that can drift and break, for cosmetic benefit only. Casing inconsistency across sections (`Baking` vs `STEADY_STATE`) is accepted as the honest price. Renderers map `(field, value) → severity`; schema fields carry `x-aws-enum-source` pointing at the originating shape.

Corollary for the Rust side: `aws-sdk-rust` types **are** these shapes at compile time — pollers consume SDK enums (which are already non-exhaustive) and pass values through. The botocore JSON is the *design-time* reference; no runtime dependency on it.

## Observation mechanics (poller notes, non-normative)

- **Which deployment?** Active deployment = the one referenced by a task set whose CodeDeploy status is non-terminal. If all referenced deployments are terminal, `deployment` reflects the most recent (deployment history beyond that is out of scope for v1).
- **`identifer`** — the CodeDeploy `ECSTaskSet` shape's task-set-ID field is literally misspelled in the official model. The poller maps it once; the statedoc field is `task_set_id`. Noted so nobody "fixes" the SDK field name and breaks deserialization.
- **Eventual consistency:** a just-created deployment may briefly yield `GetDeployment` = not found while `externalId` already references it → emit `deployment` as `unavailable` with `kind: not_found`; do not error the document.
- **Cadence (suggestion, not contract):** adaptive — fast (~5 s) while `deployment.status ∈ {Created, Queued, InProgress, Baking, Ready}`, slow (30–60 s) otherwise. CloudWatch `DescribeAlarms` on the slow cadence always.
- **Pagination:** `ListDeploymentTargets` pages; ECS blue/green has one target, but the poller MUST paginate anyway (contract: partial pagination failure → `degraded`, per SPEC-statedoc).

## Open questions

- Should `deployment` include `deploymentStatusMessages` (free-text) — useful, but free text risks client-identifying content in shared contexts; interacts with the redaction question in SPEC-statedoc.
- Target-group health (`elbv2:DescribeTargetHealth`) as an optional seventh section, or folded into `traffic`? Leaning: separate section, deferred to revision bump — it's another API family and another IAM permission.
