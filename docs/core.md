# Shared Go core and reference behavior

The design reference is the user-supplied `sn` source tree at commit `369806b33cac5dbd6d982abf95a2bb408f09dc28` (Cargo package 0.18.0). The local executable inspected earlier reported 0.17.0. The source tree defines the comparison below. Both are independent of the new build. No code generation, import, invocation, linked library, installation, profile migration or shared release is planned.

## One path through the CLI

```text
parse → validate → resolve context → check capability → acquire identity
      → resolve record → execute → verify → render → exit
```

Construct the catalog command tree after the initial config flag pass. Validate all command arguments and files before contacting a server. Help, completion, introspection, schema validation and invalid invocations need no identity. Run confirmations before remote mutation. A single executor owns cancellation, logging, rendering, redaction, final error classification and the terminal exit code. Operation handlers receive typed dependencies and return typed results. They never parse environment variables, print, exit or construct their own clients.

### Behavior to reproduce in Go

Paths below are landmarks in the reference tree. Write independent Go tests around the observable behavior.

| Reference | Contract for snctl |
| --- | --- |
| `src/cli/kernel.rs`, `main.rs` | One command lifecycle with validation and side-effect checks. Each leaf declares local, read, preview or write before dispatch. |
| `src/config.rs`, `oauth.rs`, `external_token.rs` | Named settings, separate credential store, deterministic resolution, atomic config writes and serialized token refresh. Use snctl contexts and its own environment namespace. |
| `src/client.rs`, `tls.rs`, `observability.rs` | Shared transport, proxy and CA support, deadlines, session isolation, safe error details, request correlation, bounded reads and decompression. |
| `src/cli/record_ref.rs`, `get_record.rs` | Parse references locally. Resolve a validated unique key or sys_id, verify the result, reuse the resolved ID for journals, attachments and links. |
| `src/query.rs`, `body.rs`, `cli/args.rs` | Shared list, read and write options. Use typed filters and typed YAML or JSON bodies from file or stdin. Keep type coercion explicit. |
| `src/cli/table.rs`, `aggregate.rs`, `gr.rs` | Common record and aggregate clients. Allow declared reference paths. Retain raw typed values separately from presentation labels. |
| `src/cli/schema.rs`, `schema_cache.rs` | Per-instance dictionary, inheritance-aware lookups, freshness indicators, offline completion, explicit partial visibility. |
| `src/cli/journal.rs`, `attachment.rs`, `open_record.rs` | Distinguish customer comments and internal work notes. Resolve attachment ownership and stream file contents. Return a trusted form URL on request. |
| `src/cli/cmdb.rs`, `identify.rs`, `change.rs`, `import.rs` | Separate typed adapters for configuration items (CIs), relationships, IRE, changes and import status. Keep read operations independent of mutation APIs. |
| `src/cli/ping.rs`, `auth.rs`, `doctor.rs` | Distinguish reachability, verified identity and authorization. A local username cannot establish remote identity. Report unavailable checks. |
| `src/amb.rs`, `cli/watch.rs` | Flush each event, retry with bounds, announce gaps and resynchronize. Start with polling. Evaluate AMB separately if the instance supports it. |
| `src/output.rs`, `output_table.rs`, `error.rs` | Distinct batch and streaming paths, stable machine output, redacted JSON errors on stderr and familiar exit codes 0–4. |
| `src/cli/introspect.rs`, `completion.rs`, `tests/docs_reference.rs` | Derive help, completions, JSON introspection and the published reference from the same resolved command tree. Test for drift. |

### Small internal interfaces

| Interface | Operations and ownership |
| --- | --- |
| `CredentialProvider` | Acquire or refresh credentials for a single trusted origin and identity. No caller-supplied authorization headers. |
| `Transport` | Execute a typed, same-origin request through one shared `http.Client`. Propagate Go context, status, transaction ID and rate-limit metadata. |
| `Records` | Get by sys_id, find by public key, list a page, aggregate, retrieve journal entries, stream an attachment, perform an authorized typed update. |
| `Dictionary` | Read approved classes, columns and choices, follow parents with cycle detection, cache by context, origin, identity and catalog revision. |
| `Changes`, `CIs`, `Identification` | Read schedules, conflicts and relationships. Build IRE payloads and inspect preview, commit and read-back outcomes separately. |
| `Policies`, `Receipts`, `Snapshots` | Translate organization-specific wire shapes to versioned decisions, deployment evidence and complete inventory streams. A missing mapping returns unavailable. |
| `Sink` | Write one batch or consume a bounded stream. Never materialize a complete export merely to print the first record. |

Use small Go interfaces where callers need a seam for tests. Build one client per invocation. Set request deadlines, reject oversized or malformed JSON, inspect the expected success envelope and any operation-level errors even on HTTP 200. Stream binary content separately. A change field with a display label, a CI under `attributes` and a Table API reference do not have interchangeable wire shapes. Normalize them at the adapter boundary. Use mock responses to prove each mapping.

For read-only requests allow at most two retries after a temporary network failure, 429, 502, 503 or 504. Honor `Retry-After` within the remaining deadline. Otherwise use exponential backoff with jitter. Never retry a TLS validation failure, rejected policy, 403 or malformed payload. Limit the refresh path to one attempt after a 401 for refreshable credentials. Never blindly replay an operation with side effects. Resolve the existing operation ID or require operator verification.

Separate the CLI layer from the native client. The initial service client owns request building for list, get, aggregate, create and patch, plus binary transfer and operation-specific adapters. Only registered actions can reach a writer. Never expose an arbitrary table update as a shortcut around the catalog.

## Standard endpoints and private capabilities

| ServiceNow contract | Client behavior |
| --- | --- |
| [Table API](https://www.servicenow.com/docs/r/api-reference/rest-apis/c_TableAPI.html) | `GET /api/now/table/{table}` and `/{sys_id}`. Select fields explicitly. Validate predicates because an unrecognized filter can be discarded. Page limits precede ACL filtering. |
| [Aggregate API](https://www.servicenow.com/docs/r/api-reference/rest-apis/c_AggregateAPI.html) | `GET /api/now/stats/{table}` for grouped and ungrouped counts. Report the identity and scope used. |
| [Attachment API](https://www.servicenow.com/docs/r/api-reference/rest-apis/c_AttachmentAPI.html) | Read metadata first. Download with verified ownership, byte limit, explicit output destination and no overwrite by default. |
| [Change Management](https://www.servicenow.com/docs/r/api-reference/rest-apis/change-management-api.html) | `GET /api/sn_chg_rest/change/{sys_id}` and the schedule, conflict, ci, task and nextstates subresources when supported. The approvals API uses PATCH and changes state. |
| [CMDB Instance](https://www.servicenow.com/docs/r/api-reference/rest-apis/cmdb-instance-api.html) | Read a class and sys_id under `/api/now/cmdb/instance` for CI attributes and relationships. |
| [Identification and Reconciliation](https://www.servicenow.com/docs/r/api-reference/rest-apis/c_IdentifyReconcileAPI.html) | Preview with `POST /api/now/identifyreconcile/query`. Commit via the authorized operation using `/api/now/identifyreconcile`. Supply a valid discovery source. Inspect each item and relationship. |

These paths describe API families. Select a tested route and version for each target instance. An approved identity probe, a change gate, ordered receipt storage, source snapshots and plan approval are deployment-specific contracts. The examples use fictitious paths. Bind them through the trusted context after checking authenticated access and [endpoint ACLs](https://www.servicenow.com/docs/r/api-reference/rest-api-explorer/t_WbSvcOpRqACL.html).

**Documentation baseline.** The supplied [Brazil archive](https://github.com/ServiceNow/ServiceNowDocs/tree/dff7819f4a01c67f4e70280c9180be76b94f07c3/markdown) pins the platform references. Under `markdown/api-reference/rest-apis/`, the files above are `c_TableAPI.md`, `c_AggregateAPI.md`, `c_AttachmentAPI.md`, `change-management-api.md`, `cmdb-instance-api.md` and `c_IdentifyReconcileAPI.md`. Confirm the actual instance release and installed capabilities in a sandbox.

## Deliberate differences

- Human tables on a terminal, JSON in a pipe and JSON Lines for streams. Use `-o json` in scripts. The schema belongs to this CLI. This is behavioral inspiration without wire compatibility.
- Default to catalog-scoped reads. The typed client can support new workflows without exposing arbitrary URL, table, header or script execution.
- Allow an externally supplied bearer token, browser OAuth with PKCE and machine OAuth where approved. Basic auth, user impersonation and arbitrary token commands are outside the initial scope.
- Keep Flow Designer diagnostics, variables, catalog ordering, update sets, instance application management, scorecards, plugin installation and other administrator functions outside the shared core. Add them later only for a concrete operational need.
- Test for complete independence by building in a clean checkout and running the installed binary against mock HTTPS with a new home directory, no external command on PATH and no inherited reference-client variables.
