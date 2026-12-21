# Acceptance tests

These are implementation requirements. They describe the expected results for an independent Go implementation. No live test has been performed.

## M1 · Core

| ID | Given or action | Required result |
| --- | --- | --- |
| C01 | Build and package in a clean checkout. Run with an empty PATH and temporary home. | Offline help, version and introspection work. A mock HTTPS read succeeds with only the new binary and a valid test config. |
| C02 | Add a fourth Resource with an alias and two filterable fields. | New help, flags, completions, JSON introspection and generated reference all agree. No rebuild. |
| C03 | Duplicate a key or alias, reference an unknown column, enable an unknown action, supply incompatible output flags or omit a required file. | Exit 1 before token lookup or HTTP. No partial catalog. |
| C04 | Set differing config, environment and command-line contexts. Interrupt a concurrent config write. | Explicit flag wins, no cross-context token reuse, previous complete file remains readable. |
| C05 | Mock an expired token and two concurrent refresh attempts. Mock a 403 on the retry. | Serialized refresh, no credential fallback, one final access error with exit 4. Secrets absent from diagnostics. |
| C06 | Send a redirect to a different origin, a bad certificate or a login page with HTTP 200. | Reject each response. No credential reaches the other host. |
| C07 | Execute the [incident example](configuration.md#concrete-query-test). Remove a predicate in the mock or return an unrelated row. | Expected filters and projection match. Refuse results inconsistent with the validated filters. |
| C08 | Try a qualified reference, a raw sys_id, an inactive incident, no match, two matches and a mismatched single match. | Resolve the valid identity once. Refuse the others with no dependent write. |
| C09 | Return an empty ACL-filtered page with a next link. Then repeat a cursor or change a resume filter. | Continue at the valid next offset. Reject a loop or conflicting resume parameters. Never report a false complete export. |
| C10 | Close a pipe mid-export, then resume from the last emitted ID. | Bounded memory, prompt cancellation, one JSON object per flushed line and no duplicate in an unchanged fixture. |
| C11 | Disconnect during watch. Change or remove records before recovery. | A gap marker, a fresh snapshot and a resync marker. No deletion claim from disappearance. |
| C12 | Return a server error inside HTTP 200, 404, 429, timeout, 401 and 403. | Exit 2, 2, 2 after bounded retries, 3, 4 and 4 respectively. Preserve a safe transaction ID where available. |
| C13 | Attempt attachment download with an unrelated record or a pre-existing output file. | No disclosure or overwrite. A good download is byte-identical and leaves no partial destination. |
| C14 | Hide a required capability and an optional journal section separately. | Required checks fail explicitly. Optional data is labeled unavailable. The caller can distinguish hidden data from an empty result. |

## M2 · Change and deployment

| ID | Exercise | Required result |
| --- | --- | --- |
| D01 | Valid allow, explicit denial, expired decision and unavailable policy. | Only an in-scope allow proceeds. No approval mutation on any path. |
| D02 | Modify a receipt to change its endpoint, remove the digest or supply a rollback without its parent. | Reject before authentication. |
| D03 | Run a dry run with a mocked IRE match and a blocked attribute. | Report the blocked field. No committed item, relationship, change or receipt. |
| D04 | Lose the reply to deployment 842, retry, publish rollback 843, replay 842 and submit changed content with the old ID. | Two history records. The restored version stays current. Reject the conflicting payload. |
| D05 | Fail the actual rollout. Separately, succeed in rollout and fail only during receipt publication. | The first records an attempt without changing the active version. The second preserves rollout success and queues only publication. |
| D06 | Mock one failed IRE relation and an HTTP 200 response. | Report partial state, exit 6, record completed work, recheck before resuming. No duplicate relationship. |

## M3–M4 · Inventory and writes

| ID | Exercise | Required result |
| --- | --- | --- |
| I01 | Run the [example pair](inventory.md#worked-example) at its fixed clock. | Four devices, one per specified category. Only DEV-002's OS change is a candidate. Exit 0 for a report, 5 with `--fail-on-drift`. |
| I02 | Age one source beyond its limit, change snapshot ID within a page, duplicate an identity or conceal a mandatory field. | Mark comparison inconclusive, exit 6, no actionable plan. |
| I03 | An Intune re-enrollment produces two candidate IDs. A Tanium observation disagrees with the approved field owner. | Quarantine unresolved identity and attribute conflicts. Never pick a winner by response order. |
| I04 | Tamper with a plan, switch instance, revoke approval or update a field between plan and apply. | Reject before mutation or stop at the conflicting row and record partial progress. |
| I05 | Remove a device from one complete feed. | Report its absence. Never delete, retire or detach a CI automatically. |
| W01 | Attempt a write with the example config, an untrusted manifest, missing approval or no interactive input. | No mutation. A confirmation flag never grants permission. |
| W02 | Replay an incident note after a lost reply or retry an already closed transition. | No duplicated note or repeated transition. If the server lacks idempotency support, return an uncertain outcome for manual verification. |

## Release gate

Use Go table-driven and golden tests, an HTTPS mock, a controllable clock and isolated credential storage. Run unit, race, CLI, schema, output and packaging tests in CI. Compare help and introspection for drift. Before each live feature is enabled, the owner must verify the target release, ACLs and operation mappings against a sandbox with synthetic data. Pilot reads first. Exercise a denied request and interrupted delivery before allowing a write. Keep the read-only catalog available for rollback.
