# snctl

A standalone Go CLI for SREs working with ServiceNow. It lets engineers inspect production incidents, compare inventory with internal feeds and record what a pipeline actually deployed.

**Status — design proposal.** This repository contains the build specification, input schemas and example data. There is no executable yet. Everything under `examples/` is synthetic.

## A shift with snctl

```sh
snctl incident list --priority 1,2 --team platform
snctl incident get INC0012345 -o json
snctl incident watch --team platform
snctl change verify CHG0012345 --service payments --environment production
snctl deployment register -f receipt.yaml --context prod --non-interactive -o json
snctl integration status --all
snctl inventory diff --source jamf --fail-on-drift
```

These examples span several milestones. The [command reference](docs/commands.md) shows what to build first.

## Build documents

| Document | Decision it covers |
| --- | --- |
| [Specification](SPEC.md) | Scope, architecture, trust boundaries, release order and decisions the organization needs to make |
| [Shared Go core](docs/core.md) | Behaviors to reproduce from the supplied `sn` repository, native client interfaces and Brazil API references |
| [Command contract](docs/commands.md) | Syntax, aliases, output, exit codes and automation behavior |
| [Configuration and query rules](docs/configuration.md) | Contexts, authentication, custom tables, filters, pagination and watch behavior |
| [Deployment pipeline](docs/deployments.md) | Change gates, verified receipts, retries, CMDB updates and rollback |
| [Inventory and integration health](docs/inventory.md) | Jamf, Intune and Tanium comparisons through existing internal feeds |
| [Acceptance tests](docs/acceptance.md) | Offline fixtures, failure cases and rollout requirements |

## Start with one working slice

Load the [example context](examples/config.yaml) and [incident definition](examples/catalog/incident.yaml). Generate help and a structured query for `snctl incident list --priority 1,2 --team platform` against a mock HTTP server. Then add the [inventory definition](examples/catalog/inventory.yaml) without changing Go code.

The [schemas](schemas/) describe the files accepted by the proposed CLI. The [example guide](examples/README.md) explains how to validate them and what results to expect. No production mappings, credentials or endpoints are included.
