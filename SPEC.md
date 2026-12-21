# snctl build specification

**Draft 0.1 · proposed interface `snctl/v1alpha1` · intended for a private repository**

A responder should be able to look up an incident without knowing a table name. A release pipeline should be able to record a verified rollout without editing CMDB fields. A platform engineer should be able to trace why Jamf, Intune, Tanium and ServiceNow disagree about a device.

The [core design](docs/core.md) maps the supplied Rust project to independent Go components. The [configuration contract](docs/configuration.md) defines which behaviors operators can change through YAML. [Deployments](docs/deployments.md) and [inventory](docs/inventory.md) describe the two automation workflows.

## 1. Product decisions

- Ship a standalone Go executable named `snctl`. This repository owns its client, authentication, configuration, schemas, tests, packaging and versioning. All ServiceNow calls use native Go HTTP. No other CLI, source checkout, shell adapter, shared profile store or hosted companion process is required.
- Use `snctl <resource> <action> [identifier] [flags]`. Each operation has one canonical spelling. Short resource aliases resolve to the same handler and appear in help.
- A reviewed YAML catalog defines public fields, selectors, default queries and presentation for each context. Standard data access requires no per-table Go code.
- Go handles repeatable workflows, validation and failure recovery. The instance decides access, approvals, transitions, source precedence and permitted writes. Organization-specific operations require a configured, authorized server contract. Disable an operation if its contract is unavailable.
- Keep existing internal collectors and ingestion schedules. Compare their results against ServiceNow. The CLI never needs Jamf, Intune or Tanium administrator credentials.
- Put people and pipelines on the same implementation path. Both see the same decision, source time, record identity and error reason.

**Outside the first release** — generic raw REST and background script execution, a persistent agent, automatic deletion or retirement, deployment orchestration, a new discovery system, and a replacement for the ServiceNow UI.

## 2. Delivery order

Each milestone is independently releasable. Ship a read-only catalog before enabling any remote mutation. If a required internal endpoint is missing, keep that capability disabled and deliver the independent work.

| Milestone | Deliverable | Exit condition |
| --- | --- | --- |
| M1 · Read access | Native client, auth, doctor, schema cache, resource reads, aggregates, journals, attachments, watch, help, output, introspection and completion | An operator adds a second custom resource entirely in YAML. A clean machine needs only the binary, its config and an authorized identity. |
| M2 · Release records | Change verification, deployment registration, status, history, recovery and an IRE-backed CMDB projection | A test deployment is safely replayed after a lost response. A late event cannot replace a newer version. |
| M3 · Inventory | Health of internal integrations, complete snapshot comparison, source attribution, drift reports and review plans | A fixture for each enabled source separates missing, conflicting, stale and ambiguous data. Incomplete input never produces a clean result. |
| M4 · Controlled actions | Incident operations, change transitions and applying approved inventory corrections | Every action has server authorization, a preview, an audit trail and a tested retry policy. |

The [acceptance matrix](docs/acceptance.md) is the definition of done. The [command reference](docs/commands.md) scopes each release. Existing workflows can adopt the binary one command at a time.

## 3. Runtime structure

```text
terminal or CI runner
  └─ snctl
     ├─ startup      resolve trusted context → validate catalog → construct Cobra tree
     ├─ command      parse typed flags → authorize local capability → choose operation
     ├─ operation    table query | change decision | deployment receipt | inventory diff
     ├─ transport    credentials → Go HTTP client → selected ServiceNow instance
     └─ result       typed data or error → renderer → stdout / stderr / exit code
```

| Proposed package | Responsibility |
| --- | --- |
| `cmd/snctl` | Construct dependencies, handle cancellation and set the final exit status. |
| `internal/cli` | Build the Cobra command tree, merge generated read verbs with explicit workflows, provide help and shell completion. |
| `internal/config`, `internal/catalog` | Strict YAML loading, schema and semantic validation, catalog fingerprinting, context selection. |
| `internal/auth`, `internal/servicenow` | Store tokens securely, implement OAuth, enforce origin restrictions, encode requests, handle pagination and classify errors. |
| `internal/query` | Compile validated filters into an immutable query and normalize response fields. |
| `internal/incident`, `internal/change`, `internal/deployment`, `internal/inventory` | Implement typed actions and compare observations using injected interfaces for transport, time and storage. |
| `internal/output` | Versioned JSON, YAML, terminal tables, CSV, JSON Lines, diagnostics and redaction. |

Use Cobra for parsing and completion. Prefer Go's standard HTTP client, structured logging and context cancellation. Choose a maintained strict YAML decoder. Decode into typed Go structs. Do not merge arbitrary environment keys into configuration. A full-screen TUI, embedded scripting language and plugin execution are unnecessary for M1.

## 4. Operational constraints

**Boundaries.** The catalog lives outside untrusted application checkouts. A manifest supplied to `-f` carries data only. It cannot select a host, override a credential, modify a query policy, select an executable, grant a permission or introduce an endpoint. An origin or identity change invalidates cached credentials for that context. Reject TLS verification failures and redirects to other origins. Keep raw request bodies, tokens, notes and employee attributes out of diagnostics and telemetry.

**Reliability.** A control-plane outage must never produce a successful approval or a clean inventory report. Treat a rollout and publication of its receipt as separate outcomes. Preserve the release evidence durably before the first publication attempt. Restrict remote writes to explicit commands and fail closed on incomplete evidence. [Pipeline recovery](docs/deployments.md) defines replay and partial results.

**Proposed performance targets.** Help and local validation perform zero network calls. Target under 200 ms p95 for warm local help with 100 definitions on a named CI runner. A normal unfiltered page requests 50 records with one table request after any required metadata check. Exercise a 100,000-row inventory comparison with a 256 MiB memory budget using bounded page buffers and a sorted merge. Record hardware, data shape, timings and peak memory with the results.

**Distribution.** Produce signed, checksummed artifacts from this repository for macOS and Linux on arm64 and amd64. Confirm Windows demand before committing to support. Keep the private module path configurable until the repository host is chosen. Pin dependencies, generate an SBOM, run Go tests and dependency checks, and test packaged binaries with an empty PATH. Publish versioned schemas alongside the executable. Install into an explicit internal location and use an absolute binary path in CI. Check for a conflicting `snctl` on developer machines before adding it to PATH.

**Compatibility.** Version the executable, input schemas, catalog bundle and output contract separately. Expose their versions through `snctl version -o json`. Reject unsupported schema versions before any remote call. Require a new contract version for removed fields, altered meanings or exit code changes. Keep previous signed builds and matching catalogs available for rollback. Disable writes first if a rollout regresses.

## 5. Decisions before enabling production

| Owner | Evidence required |
| --- | --- |
| ServiceNow platform | Approved origins, authentication methods, ACL tests, field dictionary, custom tables, reference lookups, state choices and supported API versions. |
| Change management | Authoritative decision operation and reason codes, window semantics, exception handling, service and environment mapping. |
| Release engineering | Stable workload identity, deployment sequence authority, observed rollout evidence, durable replay store and retention. |
| CMDB owners | Target CI class and identifiers, allowed relationships, IRE data source, field ownership, read-back and repair policy. |
| Endpoint integrations | Exact snapshot contracts, populations, durable device identifiers, feed cadence, grace periods and ownership by attribute. |
| SRE maintainers | Internal module and artifact location, binary naming conflicts, supported platforms, audit retention and on-call escalation. |

Example mappings and operation paths are placeholders. No approval, production access, endpoint availability or live test result is implied.
