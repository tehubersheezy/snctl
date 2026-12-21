# Configuration and queries

## Bootstrap and trust

Find the config via `--config`, then `SNCTL_CONFIG`, then the user's platform configuration directory under `snctl/config.yaml`. Resolve the context via `--context`, then `SNCTL_CONTEXT`, then `currentContext`. Unknown explicit names are errors. CI jobs pin both the config and context. Never discover an application repository's config implicitly. Resolve catalog and CA bundle paths relative to the trusted config file. Load only direct YAML files from the catalog directory in lexical order. Reject symlink escapes.

Parse one YAML 1.2 document or JSON object per file. Treat timestamps as strings and identifiers as strings even when they look numeric. Reject duplicate keys, unknown properties, custom tags, anchors, aliases, merges, shell execution, environment interpolation and unsupported versions. Enforce a 1 MiB per-input limit and depth 32 for configuration and receipts. A stream of inventory observations is a separate protocol. Load all definitions or none. Derive a revision from canonicalized, sorted definitions and the contract version, without including credentials.

Use the four [input schemas](../schemas/) first, then run semantic checks. Config and catalog changes use restricted file permissions and an atomic replace under a lock. A pinned, reviewed CI catalog is mounted read-only. Config, authorization and deployment manifests have separate types. A user cannot add a write operation by naming it in a manifest.

### Context and identity

| Config property | Rule |
| --- | --- |
| `server` | One validated HTTPS origin without username, password, path, query or fragment. Restrict roots to the operator's approved trust store and configured CA bundle. |
| `auth.type: tokenEnv` | Fetch a pre-issued bearer token from exactly the named environment variable. No token in arguments, logs or config. Missing or empty value fails without another credential fallback. |
| `auth.type: pkce` | Use a registered public OAuth client and browser login, per-attempt state and PKCE S256, an approved loopback callback and a bounded wait. Store refresh tokens in the OS credential store. |
| `auth.type: clientCredentials` | Obtain a machine token using a dedicated client ID and secret environment reference. Check instance support before rollout. Mint a fresh token when needed. |
| `operations` | Fixed same-origin paths for approved integration contracts. Values are literal path segments. Reject absolute URLs, encoded separators, dot segments, query strings, redirects and fragments. |
| `writes` | Explicit remote operation allowlist, empty by default. An enabled client operation still needs server permission. |

The [Brazil authorization guide](https://www.servicenow.com/docs/r/platform-security/authentication/authorization-code-grant.html) describes public clients with PKCE. [Inbound client credentials](https://www.servicenow.com/docs/r/platform-security/authentication/client-credentials.html) depend on instance configuration. The target team must confirm the actual registration, grants and network policy. Never assume an issuer or client ID from another application.

`auth status` inspects local state. `auth whoami` uses the mapped identity operation. Do not echo a configured name as a verified principal. Serialize refresh per context and account. Never retry a permission denial by switching accounts. Support standard HTTPS proxy and bypass settings. A proxy cannot replace the configured ServiceNow origin. Redact access tokens, cookies, authorization headers, private keys, signed links and free-form record text from diagnostics.

## Resource compiler

The [incident definition](../examples/catalog/incident.yaml) is the reference. The [inventory definition](../examples/catalog/inventory.yaml) demonstrates a custom table. The implementation must work for an additional resource with a different name and columns, without a hardcoded table branch.

1. Reject duplicate resource names, aliases, reserved command words, collisions with built-in flags, and duplicated binding of the same verb. A known domain such as incident extends its shared verbs with native actions.
2. Resolve `key`, `columns`, `wide`, `listWhere` and `orderBy` against public field names. Keys must be stable nonempty string fields. Sort prefixes may use a single leading minus for descending order. Wide adds columns to the normal view.
3. Validate types, allowed choices and single-hop reference paths. Use raw values for matching and retain labels only for display. Column aliases such as `team` can resolve to reviewed paths such as `assignment_group.name`. Validate the reference target as well as the parent field.
4. Generate a long flag for each filterable field, converting camelCase to kebab-case. A comma-separated set within one filter means membership. Independent fields use AND. Reject conflicting filters and unknown keys. Mandatory scope is independent of list defaults. `listWhere` applies only to list, count and watch. A key lookup can find an inactive record.
5. Compile an allowlisted predicate tree. A selector is data only. Reject encoded-query separators, control characters, dynamic query expressions, ambiguous delimiters and unsupported operators. Validate before encoding query parameters exactly once. Never append arbitrary encoded query text from user input.
6. Before the first remote query, verify the mapped columns and types against an approved metadata manifest or the identity-scoped dictionary. On a missing field, stale metadata with no refresh or unreadable required column, abort. Validate the returned fields and predicate values too. Operation-specific queries with joins or time windows beyond this grammar belong in a reviewed typed operation.

### Concrete query test

```sh
snctl incident list --priority 1,2 --team platform --limit 50 -o json
```

For the example catalog the decoded Table API request contains the following parameters. Equivalent predicate ordering is fine.

```text
GET /api/now/table/incident
sysparm_query=active=true^priorityIN1,2^assignment_group.name=platform^ORDERBYpriority^ORDERBYnumber^ORDERBYsys_id
sysparm_fields=sys_id,number,priority,state,assignment_group.name,short_description,active
sysparm_limit=50
sysparm_display_value=false
sysparm_exclude_reference_link=true
```

Always include identity, filter and sort fields in the wire request. Remove internal validation fields from the rendered projection unless requested. Parse raw choice codes as strings and platform boolean strings as booleans. Surface invalid input values as errors. Validate all visible predicates before releasing a page. Refuse a broadened response even if it contains just one row.

### Identity, pagination and streams

- Accept `incident:INC0012345` in cross-resource commands. A domain command already supplies the resource. Validate a sys_id as 32 hex characters. A key lookup uses exact equality with a two-match limit and validates the returned key. If ACL filtering leaves a next page, continue until a second match or exhaustion. Zero visible records is a scoped not-found error. Two matches are ambiguous. Never select the first of several records.
- Use the configured order with a sys_id tiebreaker for ordinary lists. Use server paging metadata for `hasMore`. A short or empty page can precede accessible rows. Follow validated same-origin next offsets with an unchanged query and a loop guard. Do not assert completeness when the page boundary is unknown.
- `--all` streams in ascending sys_id order for eligible resources. Rebuild the predicate using the validated last emitted ID and require strict advancement. For an ACL-empty page follow server offsets within that cursor window. No silent fallback from an invalid cursor. Resume tokens bind context, identity, catalog revision, resource, field projection and filter fingerprint. Treat tokens as untrusted data and revalidate every component. The export reads a moving table. Use frozen snapshots for reconciliation.
- M1 watch polls authorized filtered snapshots every 15 seconds with bounded backoff. Require a stable key and revision field such as `sys_updated_on`. Emit initial records, then `added`, `updated` and `left_scope` events after complete polls. A disappeared record does not prove deletion. Emit `gap` on interruption and `resynced` after a fresh complete baseline. Polling can miss transient changes. A watch cannot be used as an audit log.
- Namespace the dictionary cache by origin, context, caller and catalog revision. Default freshness is 24 hours. Record inherited columns, partial visibility and last refresh. A cache never grants access. Offline completion reads local definitions and allowed metadata only.

[Table API behavior and documentation baseline](core.md#standard-endpoints-and-private-capabilities) explain why the extra checks matter.
