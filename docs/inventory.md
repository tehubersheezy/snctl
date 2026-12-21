# Inventory and integration health

**Inventory** answers what exists and which facts are known. **Integration** describes the jobs that supplied those facts. A successful import can still produce wrong data. An unavailable import makes some comparisons inconclusive.

## Existing feed boundary

Read the output of the existing Jamf, Intune and Tanium pipelines. Map each source independently using a [Source definition](../examples/catalog/jamf.yaml). Do not install a connector, poll vendor APIs or infer an organization's source of truth from a product name.

| Input | Required decisions before comparison |
| --- | --- |
| Jamf | Define the precise managed Apple population, stable enterprise key, handling of reassigned devices and reporting cadence. |
| Intune | Separate enrollment identifiers from physical identity. Resolve re-enrollment and tenant scope using organization mappings. |
| Tanium | Confirm the endpoint population, agent replacement behavior, observation timestamp and fields it may contribute. |
| CMDB | Select a canonical inventory view, matching inclusion rules, key normalization and fields with approved ownership. |

`integration status --all` reads one summary per configured source with last attempt, last complete run, source observation time, counts, errors and lag. `runs SOURCE` and `logs SOURCE --follow` require additional history and log access. A job with errors is degraded. A missed freshness limit is stale. Insufficient data is unknown. Report denied access explicitly. Never turn a missing count into zero.

## Comparison protocol

1. Read immutable source and CMDB snapshot metadata from the configured `snapshots` operation. The logical shape is shown in [the example pair](../examples/snapshots/). An adapter may page large inputs. Require a consistent snapshot ID, scope, UTC observation time, expected count, completeness assertion, stable ordering and terminal page from both sides.
2. Validate scope and the caller's coverage. Reject mixed snapshots, mismatched scope, partial access, future timestamps, excessive age, excessive time skew, inconsistent totals or a sudden unconfirmed empty feed. A clean HTTP response is insufficient. Fail closed with exit 6 and no actionable plan on incomplete inputs.
3. Map each configured public field to a source property using `mapping`. Resolve the other side through the catalog's inventory projection. Verify every key, scope field and compared attribute. Require an agreed stable identity. A missing key, duplicate key or unresolved crosswalk is ambiguous. Never guess from a hostname.
4. Merge the sorted identity streams. Preserve raw values and provenance. Match types and canonical values exactly unless a reviewed mapping explicitly defines a normalization. Unknown, blank and zero are distinct. Never let an empty source value clear a populated attribute by default.
5. Report per-key status, per-field deltas, both snapshot IDs and summary totals. Finalize totals only after verifying counts and stream completeness. A normal, complete diff exits 0. With `--fail-on-drift`, any confirmed discrepancy exits 5. Indeterminate coverage or identity takes precedence and exits 6.

| Status | Meaning | Allowed next step |
| --- | --- | --- |
| `match` | One key on each side with equal compared fields | None |
| `drift` | Same key, differing known values | Report, or propose eligible corrections |
| `source_only` | Source observation with no matching CI in the scoped snapshot | Investigate missing inventory and identification rules |
| `cmdb_only` | CI absent from the scoped source | Investigate lifecycle and coverage. Never retire automatically. |
| `ambiguous` | Duplicate, missing or uncertain identity | Quarantine, resolve the crosswalk and re-run |
| `unknown` | Incomplete evidence or conflicting authoritative values | Resolve evidence gaps before proposing changes |

### Worked example

At the fixture time **2026-12-02 12:10 UTC**, compare [Jamf](../examples/snapshots/jamf.json) with [inventory](../examples/snapshots/inventory.json). The two inputs each contain three rows, yet they disagree on three of the four devices.

| Device | Status | Evidence |
| --- | --- | --- |
| DEV-001 | match | mac-01 runs 26.1 on both sides |
| DEV-002 | drift | Source OS 26.2, CMDB OS 26.1 |
| DEV-003 | source_only | No matching CI |
| DEV-004 | cmdb_only | No observed source record |

Only DEV-002's OS field is a candidate for an update under the example policy. An equal row count cannot establish accuracy.

## Review and apply

```sh
snctl inventory diff --source jamf --context prod --plan-out plan.json
snctl inventory reconcile --plan plan.json --context prod --dry-run
snctl inventory reconcile --plan plan.json --context prod --yes
```

The example assumes a configured production context and an independent review before applying. Plans are sensitive. Create them atomically with owner-only access. Include schema version, context and instance, scope, source, catalog revision, snapshot IDs, creation and expiry times, resolved CI IDs, expected prior values, proposed values, reasons and a stable plan identifier. Only fields marked `propose` may appear in the action list. No deletes, retirements, auto-merges or implicit creation.

Before mutation, verify the exact content against an independent server-side approval, the actual caller, current context, immutable snapshots, expiry, catalog revision, target identity and fresh field values. Reject edited or stale plans. A local file or `--yes` cannot authorize a change. Submit through the configured reconciliation operation using the approved IRE source and scope. Enforce server-side compare-before-write, replay protection and read-back. Report per-item outcomes and stop on uncertain state. Resume only after reconciling already committed effects. Review and apply belong to M4.
