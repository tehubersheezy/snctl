# Example bundle

These files use reserved hosts, fictional values and a read-only sandbox. The operation paths show where a private adapter would connect. Nothing here should be pointed at a live instance without reviewing the mappings.

| File | Input contract | Purpose |
| --- | --- | --- |
| [config.yaml](config.yaml) | [Config](../schemas/config.schema.json) | A sandbox using the name of a bearer token environment variable. No credential is stored. |
| [catalog/incident.yaml](catalog/incident.yaml) | [Resource](../schemas/resource.schema.json) | List active incidents, include team names and filter priority codes. |
| [catalog/change.yaml](catalog/change.yaml) | [Resource](../schemas/resource.schema.json) | Read changes by number. No approval permission is implied. |
| [catalog/inventory.yaml](catalog/inventory.yaml) | [Resource](../schemas/resource.schema.json) | Map a fictional device inventory view. |
| [catalog/jamf.yaml](catalog/jamf.yaml) | [Source](../schemas/source.schema.json) | Match the enterprise device key in two snapshots and specify reportable fields. |
| [receipt.yaml](receipt.yaml) | [DeploymentReceipt](../schemas/deployment-receipt.schema.json) | Observed sandbox release with immutable identity, ordering and evidence. |
| [Source](snapshots/jamf.json) and [CMDB](snapshots/inventory.json) | [Comparison protocol](../docs/inventory.md) | Replay at 2026-12-02 12:10 UTC with a fixed test clock. |

## Validate before a binary exists

Use a YAML 1.2 parser and a JSON Schema Draft 2020-12 validator with date-time format checking. Each input must match exactly one schema as listed above. The snapshot pair is fixture data for a mock service, outside the input catalog.

1. Check the offline structure and versions. Change `auth` to contain a literal password or add a `server` key to the receipt. Both must fail schema validation.
2. Resolve `currentContext`, the catalog path and all aliases. Require unique names. Resolve all key, column, sort and filter references. Check the source mapping against the inventory definition.
3. Compare the request generated from the incident example with the [query test](../docs/configuration.md#concrete-query-test). Compare the snapshot pair with the [expected results](../docs/inventory.md#worked-example).
4. Exercise the [negative cases](../docs/acceptance.md) before accepting a production catalog.

The schema checks cover shape. The semantic and runtime tests remain part of the Go implementation. When M1 is available, run `snctl config validate --config examples/config.yaml` from the repository root.
