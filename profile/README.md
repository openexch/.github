# Open Exchange

Open-source exchange infrastructure: a replicated matching engine and a replicated order and ledger core, built on Aeron Cluster.

- Website: https://openexchange.dev
- Documentation: https://openexchange.dev/docs (introduction, quickstart, architecture, configuration, API, operations, security, benchmarks)
- Releases: published in each repository's GitHub Releases

## Status

Current prerelease: `v1.0.0-rc.1` (`cluster-kit` is still tagged `v1.0.0-nightly.20261105`). It is not intended for production use or for real funds.

## v1 repositories

These repositories make up v1. To try the whole exchange on one machine, start with [`openexchange`](https://github.com/openexch/openexchange).

| Repo | Language | Role |
| ---- | -------- | ---- |
| [`match`](https://github.com/openexch/match) | Java 21, Aeron Cluster | Matching engine on a Raft-replicated cluster |
| [`core`](https://github.com/openexch/core) | Java 21, Aeron Cluster | Order and ledger core: order lifecycle, risk, holds and the ledger in one replicated cluster |
| [`cluster-kit`](https://github.com/openexch/cluster-kit) | Java 21 | Cluster machinery shared by both engines: snapshot bundles, staging archives, log housekeeping |
| [`cluster-tools`](https://github.com/openexch/cluster-tools) | C++20 | Cluster client, matching engine forwarder and settlement bridge |
| [`gateway`](https://github.com/openexch/gateway) | C++20 | REST API, WebSocket streams, market data and order history |
| [`trading-ui`](https://github.com/openexch/trading-ui) | TypeScript, React | Web trading interface |
| [`tools`](https://github.com/openexch/tools) | mixed | Probe and test tooling |
| [`openexchange`](https://github.com/openexch/openexchange) | Docker Compose | The whole exchange on one machine, for evaluation |

The live demo at https://trade.openexchange.dev runs this stack with test funds. [`oms`](https://github.com/openexch/oms) belongs to the earlier v0.5 stack and is no longer used.

## Contributing

The issue templates, pull request template and community files in this `.github` repository apply to every repository in the organization that does not define its own. Security reports go to info@openexchange.dev, not to public issues.

## License

Apache License 2.0, unless a repository states otherwise.
