# Command contract

```text
snctl <resource> <action> [identifier] [flags]
snctl incident list --team platform --priority 1,2
snctl inc get INC0012345 --context prod -o json
snctl inventory diff --source jamf --fail-on-drift
```

Use a singular resource name. `list` returns a collection, `get` returns one record, `describe` adds related context and `watch` streams changes. Reserve top-level commands for client operations. A bare group prints scoped help. An unknown verb exits 1 and lists valid actions.

## M1 · Shared core and catalog reads

| Command | Result |
| --- | --- |
| `snctl version -o json` | Executable version, build commit, contracts and available catalog revision. Works without configuration. |
| `snctl init` | Set up a context interactively without storing a secret in YAML. |
| `snctl config list-contexts` | Show names, origins and selected context. |
| `snctl config set-context sandbox` | Change only the local default, using a locked, atomic write. |
| `snctl config validate --config examples/config.yaml` | Validate schema, catalog links, flags and operation bindings offline. |
| `snctl auth login`, `status`, `logout` | Manage the selected identity. Status displays credential kind and expiry only. Logout clears local session material. |
| `snctl auth whoami` | Fetch the instance's view of the caller. |
| `snctl ping` | Authenticate a bounded probe and report server, latency and identity source. |
| `snctl doctor --resource incident` | Report each required capability as pass, fail or unavailable. Keep the report even when the exit code is nonzero. |
| `snctl resource list`, `snctl resource explain incident` | Inspect catalog names, aliases, keys, columns, filters and enabled verbs. |
| `snctl schema columns incident`, `snctl schema choices incident state` | Inspect mapped fields and choice codes. Use `--offline` for cached metadata. |
| `snctl cache refresh`, `snctl cache status` | Refresh metadata for configured resources or show visibility, scope and age. |
| `snctl incident list --team platform --priority 1,2` | Active incidents matching both filters. |
| `snctl incident get INC0012345` | Resolve a number or sys_id without limiting to active tickets. |
| `snctl incident describe INC0012345` | Record plus authorized related fields, work notes and linked CI summary. Mark unavailable optional sections. |
| `snctl incident watch --team platform --duration 10m` | Stream changes in the selected population. |
| `snctl incident count --group-by priority` | Aggregate within the same scope as list. |
| `snctl incident journal INC0012345 --work-notes --limit 10` | Internal entries. `--comments` selects customer-visible entries. Never merge the two without labels. |
| `snctl attachment list incident:INC0012345` | Attachment names, size and IDs visible to the caller. |
| `snctl attachment download ATTACHMENT_ID --record incident:INC0012345 --out logs.txt` | Verify ownership and stream into a new local file. |
| `snctl incident url INC0012345` | Return the form URL without launching a browser. |
| `snctl inventory list -l platform=macos` | Read the catalog's inventory view. |
| `snctl inventory get DEV-001` | Resolve a durable device identifier. |
| `snctl completion zsh`, `snctl introspect` | Shell completion for Bash, Zsh, Fish or PowerShell and JSON command metadata for agents. |

Generate `list/get/describe/count/watch/url` from a Resource's permitted actions. Domain actions such as journal retrieval require an explicit handler. Help must identify disabled workflows and missing capabilities. Introspection includes binary version, catalog revision, canonical paths, aliases, flags, required inputs, conflicts, output type and side effects. Never include live credentials or returned records.

## M2–M4 · Operational workflows

| Stage | Command | Result |
| --- | --- | --- |
| M2 | `snctl change get CHG0012345` | Resolve a change using its number. |
| M2 | `snctl change conflicts CHG0012345` | Read known scheduling conflicts. |
| M2 | `snctl change verify CHG0012345 --service payments --environment production` | Read an authoritative decision, including reason and validity window. |
| M2 | `snctl deployment register -f receipt.yaml --dry-run` | Preview identification and planned CMDB effects. |
| M2 | `snctl deployment register -f receipt.yaml --context prod --non-interactive -o json` | Submit an immutable rollout receipt. **Writes.** |
| M2 | `snctl deployment status deploy-842` | Resolve an uncertain publication by event ID. |
| M2 | `snctl deployment history --service payments --environment production` | List successful, failed and rollback events. |
| M3 | `snctl integration status --all` | Read feed health for each configured source. |
| M3 | `snctl integration runs jamf --since 24h` | Inspect imports, counts, lag and errors. |
| M3 | `snctl integration logs jamf --follow` | Stream sanitized integration diagnostics. |
| M3 | `snctl inventory describe DEV-001` | Add provenance and observation timestamps by source. |
| M3 | `snctl inventory diff --source jamf --plan-out plan.json` | Compare immutable snapshots and save a local review plan. No remote writes. |
| M3 | `snctl inventory validate --source tanium` | Check scope, key uniqueness, required fields and freshness. |
| M3 | `snctl service dependencies payments`, `snctl service owner payments` | Read directed dependencies and responsible teams for a mapped service. |
| M4 | `snctl incident create -f incident.yaml` | Submit a typed incident request. **Writes.** |
| M4 | `snctl incident claim INC0012345` | Request assignment to the verified operator. **Writes.** |
| M4 | `snctl incident note INC0012345 -f -` | Append an internal note from stdin. **Writes.** |
| M4 | `snctl incident resolve INC0012345 -f resolution.yaml` | Request resolution with approved codes and required evidence. **Writes.** |
| M4 | `snctl change approve CHG0012345` | Explicit human approval where authorized. **Writes.** Disabled for pipeline identities. |
| M4 | `snctl inventory reconcile --plan plan.json --context prod --yes` | Apply reviewed fields after fresh validation. **Writes.** |

M4 payload schemas require instance-specific decisions before implementation. Reject an incomplete contract. A service account cannot obtain human approval by passing `--yes`.

## Flag conventions

| Flags | Contract |
| --- | --- |
| `--config PATH`, `--context NAME` | Global context controls. One invocation uses one context. |
| `-o, --output table\|wide\|json\|yaml\|csv\|jsonl` | Tables on an interactive terminal, JSON in pipes. Wide adds declared columns. CSV requires flat rows. Streams emit JSON Lines when piped. Reject incompatible modes before authentication. |
| `--fields a,b`, `-l, --selector key=value` | Allowed public names only. Repeat selectors to add conditions. |
| `--limit 50`, `--all`, `--resume-from CURSOR` | Limit and all conflict. All uses a bounded-memory JSON Lines export. Resume requires all. |
| `-f, --file PATH` | One manifest or action body. `-` reads stdin once. Use the long `--follow` for logs. |
| `--timeout 30s`, `--duration 10m` | Per-request timeout and separate total stream lifetime. |
| `--non-interactive`, `--yes`, `--dry-run` | Disable prompts, confirm an allowed action, or preview effects. Only expose the latter two on supported actions. |
| `--quiet`, `--verbose`, `--no-color` | Silence progress, enable redacted diagnostics, disable color. Quiet and verbose conflict. Honor `NO_COLOR`. |

## Mutation rules

Every remote write requires an explicit `--context`, an allowed operation, authenticated server permission and fresh target validation. A preview may issue a read or a documented simulation request only. When preview support is unavailable, fail without sending the mutation. Reject `--dry-run` combined with `--yes`.

- Deployment registration is designed for automation. The explicit register command plus a deployment-scoped identity, verified evidence and a permitted target are sufficient. It never prompts.
- Inventory reconciliation requires a valid approved plan and `--yes`. Incident actions require either an interactive confirmation or `--yes`. An automation identity must have explicit permission for the action. Any interactive confirmation identifies the target and context first.
- Change approval requires a human identity and interactive confirmation. Reject `--yes` and unattended execution. Never let the same pipeline use verification as an approval request.
- Treat redirected stdin as non-interactive. Stdin reserved for an input file cannot also be a prompt. Missing required consent exits 1 before a write.

## Automation contract

Single results go to stdout as one object. Collections use `items`, `hasMore` and a context name. Include `apiVersion` and `kind` for both. JSON Lines writes one complete object per line and flushes immediately. Never mix progress into stdout. Machine mode emits one terminal JSON error on stderr, with diagnostics separately identifiable. Error fields include a stable code, message, retryability and optional HTTP status, transaction ID, affected field or resume cursor. Never dump an upstream body.

```json
{"apiVersion":"snctl/v1alpha1","kind":"ChangeDecision","change":"CHG0012345","service":"payments","environment":"production","decision":"deny","reasons":["outside_window"]}
```

| Exit | Meaning |
| --- | --- |
| 0 | Operation completed. A report-only diff can contain findings. |
| 1 | Invalid usage, input, unknown mapping, missing config or required confirmation. |
| 2 | API, response contract or record error, including in-band failures, ambiguous records and not found. |
| 3 | Network, TLS or transport failure before a known result. |
| 4 | Authentication or authorization failure, including HTTP 401 and 403. |
| 5 | Explicit policy denial, failed capability check, or confirmed drift with `--fail-on-drift`. |
| 6 | Indeterminate decision, incomplete comparison, pending write, partial commit or unknown write outcome. |
| 130 | Operator interrupt. Preserve event identity and committed progress. |

Prefer a specific transport, API or access error for failed reads. Use 6 when a valid response is inconclusive or a write may already have taken effect. A gate continues only on 0 with a matching, unexpired allow decision. A nonzero exit may accompany a structured decision or diagnostic report on stdout. Consumers must check the exit code.
