# Mevent

**Every Event. Accounted For.**

Developing event continuity infrastructure for blockchain applications, with Robinhood Chain as the intended first ecosystem.

Our goal is to help developers capture events, verify their integrity against trustworthy sources, and recover interrupted delivery.

[Website & Studio](https://meventwork.github.io/mevent/) · [Developer documentation](https://github.com/meventwork/mevent-docs) · [Protocol specifications](https://github.com/meventwork/mevent-specs) · [X](https://x.com/MeventWorks)

## Start building

1. Follow the [local quickstart](https://github.com/meventwork/mevent-docs/blob/main/quickstart.md) to run the API and Core.
2. Explore the [architecture](https://github.com/meventwork/mevent-docs/blob/main/architecture.md) and [security model](https://github.com/meventwork/mevent-docs/blob/main/security.md).
3. Run the [pinned integration examples](https://github.com/meventwork/mevent-examples), including the two-RPC discrepancy audit.

## Repositories

| Repository | Purpose |
| --- | --- |
| [Mevent](https://github.com/meventwork/mevent) | Website and interactive Studio preview |
| [Core](https://github.com/meventwork/mevent-core) | Reconciliation and block continuity |
| [API](https://github.com/meventwork/mevent-api) | Local reconciliation service |
| [SDK](https://github.com/meventwork/mevent-sdk) | Developer client |
| [MCP](https://github.com/meventwork/mevent-mcp) | Read-only agent tools |
| [Indexer](https://github.com/meventwork/mevent-indexer) | EVM RPC log adapter |
| [Verifier](https://github.com/meventwork/mevent-verifier) | Receipt root comparison |
| [CLI](https://github.com/meventwork/mevent-cli) | Command-line client |
| [Node](https://github.com/meventwork/mevent-node) | Signed operator attestations |
| [Contracts](https://github.com/meventwork/mevent-contracts) | Local commitment registry prototype |
| [Infra](https://github.com/meventwork/mevent-infra) | Local container tooling |
| [Examples](https://github.com/meventwork/mevent-examples) | Local integration tests |
| [Docs](https://github.com/meventwork/mevent-docs) | Developer guide |
| [Specs](https://github.com/meventwork/mevent-specs) | Protocol boundaries |

## Development status

The local API, SDK, CLI and MCP have a shared interface. The Indexer audit example compares two RPC sources through the local API. The Rust Core and receipt-root verifier are separate foundations; their production integration, canonical chain authentication and persistent replay remain open work. Studio uses simulated events.

[Core CI](https://github.com/meventwork/mevent-core/actions) · [Integration CI](https://github.com/meventwork/mevent-examples/actions) · [Website CI](https://github.com/meventwork/mevent/actions)

Local fixtures and supplied reference sets are not authenticated chain data. No official Robinhood partnership, token launch or production protocol deployment is claimed.
