# BitShares Core — Blood Port

This repository contains a clean-room port of the C++ BitShares Core protocol,
chain, database, API, wallet, plugin, networking, utility and program modules to
the [Blood](https://blood-lang.org) programming language.

## Layout

- `src/protocol/` — protocol types, operations, assets/prices, authorities,
  transactions, blocks, chain parameters, fee schedules, consensus structures.
- `src/chain/` — chain object model, in-memory object database, evaluators for
  all operation families, maintenance, order-book helpers, witness scheduling,
  voting power, hardfork tables, fork/block databases and genesis state.
- `src/db/` — object database, indexes and undo-session primitives.
- `src/app/` — application lifecycle, plugins, database/history/broadcast APIs,
  API objects and formatting helpers.
- `src/wallet/` — wallet data, key derivation, transaction signing/broadcast,
  account, asset, transfer, voting, builder, market, memo and debug methods.
- `src/net/` — P2P message definitions, framing, peer database and node state.
- `src/plugins/` — account history, API helper indexes, custom operations,
  debug witness, delayed node, Elasticsearch, ES objects, grouped orders,
  market history, snapshot, template and witness plugins.
- `src/utilities/` — WIF/key conversion, string escaping, padding streams,
  temporary paths, word list and Elasticsearch helpers.
- `src/egenesis/` — embedded genesis helpers.
- `src/programs/` — witness node, CLI wallet, genesis utilities, operation
  serializer, network mapper, size checker and member enumerator entry points.
- `tests/` — protocol, chain, wallet, app, net, utilities, plugins and program
  test suites.

## Building and testing

The package is defined by `package.blood` and uses the Blood standard library
only.

```sh
blood check .
blood test --engine vm .
```

The test suite exercises consensus arithmetic, protocol validation, ledger
operations (transfers, account/asset creation, orders, HTLC, liquidity pools,
SameT funds, credit offers, tickets, custom authorities), wallet transaction
building, application APIs, networking frames and utility helpers.

## Feature parity checklist

| C++ area | Blood implementation | Verification |
| --- | --- | --- |
| protocol types, operations, assets, authority, transaction/block wire | `src/protocol/*.blood` (`wire.blood`, `wire_ops.blood`, `wire_fee.blood`, `wire_tx.blood`, `secp256k1.blood`, `hash.blood`) | `tests/wire_tests.blood` |
| chain object model and evaluators | `src/chain/*.blood` (account, asset, market, governance, modern evaluators, matching, maintenance) | `tests/chain_tests.blood`, `tests/feature_checklist_tests.blood` |
| database, indexes, undo, fork/block storage | `src/db/object.blood`, `src/chain/database.blood`, `fork_database.blood`, `block_database.blood` | `tests/chain_tests.blood`, `tests/feature_checklist_tests.blood` |
| application APIs | `src/app/*.blood` (database, history, block, broadcast, node, crypto, asset, orders, custom operations, login) | `tests/app_tests.blood`, `tests/database_api_tests.blood`, `tests/app_api_extra_tests.blood` |
| wallet APIs | `src/wallet/*.blood` | `tests/wallet_tests.blood`, `tests/wallet_missing_tests.blood` |
| plugins | `src/plugins/*.blood` (account history, market history, grouped orders, snapshot, witness, delayed node, debug witness, API helper indexes, Elasticsearch, custom operations) | `tests/plugins_tests.blood` |
| P2P networking | `src/net/*.blood` (message wire framing, core messages, node handshake/inventory/broadcast, peer database, connections) | `tests/net_tests.blood` |
| utilities | `src/utilities/*.blood` (full 49,744-word list, WIF conversion, string escaping, padding stream, tempdir, Elasticsearch helpers) | `tests/utilities_tests.blood` |
| programs and egenesis | `src/programs/*.blood`, `src/egenesis/egenesis.blood` | `tests/programs_tests.blood` |

The complete Blood suite runs under the VM engine with `blood test --engine vm .`.
