# Release pipeline and CMDB updates

The release system deploys and verifies the workload. The CLI checks change policy and publishes an observation. The instance records the release and reconciles the current state. Each outcome remains visible separately.

## One rollout

1. **Preflight.** Immediately before deployment, run `snctl change verify CHG0012345 --service payments --environment sandbox --context sandbox --non-interactive -o json`. Validate the decision's change, target, scope and expiry. Only a current allow decision permits rollout. If a queue delays execution, check again.
2. **Deploy.** Use the team's normal release tooling. Observe the rollout and actual image digest. A planned tag, a merged commit or a successful submission alone does not establish the running version.
3. **Persist.** Render one [receipt](../examples/receipt.yaml) from verified evidence. Store it in the release system's durable artifact store before attempting delivery. Assign the event ID once. A failed rollout gets a failed receipt with the attempted digest.
4. **Publish.** Run the following as a separate, retryable CI job using a context that authorizes `deployment.register`. The distributed example context intentionally disables writes.

```sh
snctl deployment register -f receipt.yaml --context sandbox --non-interactive -o json
```

5. **Recover.** If confirmation is lost, query `snctl deployment status deploy-842 --context sandbox -o json`. Retry the same receipt after checking its state. Never rerun the rollout just to deliver metadata.

Use separate CI jobs for approval, rollout and publication. Configure publication even after a failed rollout if trustworthy evidence exists. Mark both the actual rollout result and the publication status in the job summary. If evidence is missing or ambiguous, keep the publication unresolved. Do not manufacture a successful receipt.

## Required service contracts

These are proposed capabilities for existing internal infrastructure or an approved ServiceNow operation. Route names are logical keys in the context. Confirm each binding with the instance owner before enabling M2. Where no operation can guarantee ordering and deduplication, ship preview and read access only.

| Request | Contract |
| --- | --- |
| `GET changeDecision` with change, service and environment | Return decision, reasons, checked time, expiry, target and policy revision. Validate approval, scope, timing, freezes and conflicts according to organization policy. A denial exits 5. Missing evidence or expired decisions exit 6. This call cannot modify approval state. |
| `POST deployments/preview` | Validate the receipt and target mapping. Simulate identification. Return intended effects and blocked fields without creating a release record or changing a CI. |
| `POST deployments` | Authenticate the publishing identity, enforce target scope, store the receipt once and return event ID, state, applied sequence, affected CI IDs and transaction ID. |
| `GET deployments/{eventId}` | Return the persisted outcome, including pending projection, conflicts or a terminal error. |
| `GET deployments` with service and environment | Page through history, ordered by target and sequence. Keep failed and superseded events visible. |

A registration is an observation, never a deployment authorization. If a window closes while a deployment is running, preserve observed evidence and flag a policy exception under organization rules.

### Ordering and idempotency

The target consists of service, environment, cluster, namespace, workload kind and workload name. The context identifies the instance. Use a target-specific monotonically increasing sequence allocated by the release authority. Wall clocks, mutable image tags and unrelated CI job counters cannot order concurrent releases.

- Atomically reserve the event ID for one immutable normalized payload in the instance. Same ID and same payload returns the existing result. Changed content under that ID is a conflict. Reject two different events claiming one target sequence.
- Serialize projection by target. Check the latest applied sequence again while holding the server-side guard. A delayed older success becomes historical only. An old pending retry must pass the same guard. A failed attempt never advances the applied sequence.
- A rollback is a new `rolled_back` event with a higher sequence, an observed restored digest and `rollbackOf` naming a prior event for the same target. Preserve both entries.
- A durable receipt may precede a completed projection. Track `pending`, `applied`, `historical`, `failed` and `conflict` separately from the workload outcome. A failed deployment whose evidence was durably recorded has publication state `historical`. A pending state exits 6. A confirmed terminal publication or historical-only event exits 0. A rejected or failed publication exits 2.

## CI projection

Resolve an allowlisted class, IRE discovery source, identification rules, service relationship and field mapping from approved server policy. The pipeline provides none of these settings. Update only release-owned facts such as observed version, digest and deployment timestamp. Never overwrite a device owner, physical serial, administrative state or unrelated discovery attributes.

Use the [IRE API](https://www.servicenow.com/docs/r/api-reference/rest-apis/c_IdentifyReconcileAPI.html) to preview and reconcile the mapped payload. Supply a valid `sysparm_data_source` choice from the instance. A preview is advisory. Recheck the actual result for item and relationship errors, skipped or unauthorized attributes and duplicates. Re-read the approved fields using resolved identities. Record partial effects and resume only missing steps. Never infer an applied release solely from HTTP 200.

**Recovery test.** Publish sequence 842 twice, interrupt the acknowledgement, apply rollback 843, then replay 842. Expect two history records, one current projection at 843, a stable result for the replay and no second rollout. Keep failed publications in the release system's retry queue with bounded backoff, alert on age and provide an audited manual replay path.
