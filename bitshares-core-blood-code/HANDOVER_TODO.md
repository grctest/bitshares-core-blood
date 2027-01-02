# BitShares Core → Blood port — Handover TODO

Focus: **what to do next**. Past work is only referenced where it sets up the next step.

## Environment / commands

```sh
cd /workspace/bitshares-core-blood/bitshares-core-blood-code
export PATH="$HOME/.blood/bin:$PATH"          # blood 0.0.30 lives in ~/.blood/bin
blood check src/<file>.blood                  # fast type check of one file
blood test --engine vm .                      # full suite: 262 pass, 2 skipped
blood test --engine vm tests/<file>.blood     # one file
blood test --engine vm -k '<name>'            # one test
```

- C++ reference tree: `/workspace/bitshares-core-blood/bitshares-core-develop`
- Blood language guide: `/workspace/bitshares-core-blood/blood-dev/skills/blood/SKILL.md`
- `clang` IS installed (19.1.7) and `--engine native` works, but only with `TMPDIR` on an
  exec-mounted dir (default `/tmp` is `noexec`):
  `mkdir -p /workspace/.bloodtmp && TMPDIR=/workspace/.bloodtmp blood test --engine native -k 'range proof' .`
  Confirmed: both Borromean range-proof reference vectors pass natively.
- VM has a hard 50M step cap per test (cannot be raised). Anything doing >100 EC scalar mults
  (range proofs) must stay `@skip("...")`: blood 0.0.30 has no native-only test attribute
  (`@tag`/`@skip` only), and a `@tag("native")` test still runs in the default VM lane.

### Blood language traps hit while porting

- No `use` statements — always write the full path (`bitshares.protocol.X`).
- `let mut` was removed: `let` locals are mutable.
- `catch` must be exhaustive: list every error type of the call, or write a final `_ => ?` to re-raise.
- A helper that can raise needs `fails { ... }` in its signature; inside `test "..."` blocks `?` is allowed without a `fails` row.
- Non-`Copy` types (`BigInt`, `Database`, `Map`, `Vec` element structs) must be `.clone()`d before a move; `x[i] = v` on a `Vec<T>` works.
- Static functions are called as `Type.func(x)`; methods as `x.func()`.
- Cannot write `if a == Type {} {` — bind `let null_x = Type {}` to a local first.
- `mut` is written **at the call site**: `f(mut db)`.
- `@budget` is not allowed on `test`; `@skip("reason")` is.
- Lint: `blood lint <file>` reports `unwired_export` for public helpers not called from prod code — wire them up or make them `priv`.

---

## P0 — Close the Phase 1 consensus gaps (cheapest correctness wins)

### P0.2 Remaining Phase 1.13 evaluator details — DONE
Implemented and verified in `tests/p0_2_tests.blood`:
- `withdraw_permission` create/update/claim/delete parity in `governance_evaluator.blood`
  plus protocol validation checks (`withdraw_permission.blood`).
- `custom_authority` create/update predicates: typed restriction validation in
  `src/protocol/restriction_predicate.blood`, exact member indices/extensions/variants,
  counter/lifetime/auth checks (`modern_evaluator.blood`, `custom_authority.blood`).
- `CustomAuthorityData`/`RejectedPredicateMap` + `custom_lookup` in
  `sign_state.blood::verify_authority_ops` and `SignedTransaction.verify_authority`;
  `Database.get_custom_authority_lookup`, app authority check wiring.
- `vesting_balance` policies, `deposit_lazy_vesting` `start_claim` parity,
  `deposit_cashback` reserve burn vs normal account VBO (tested).
- `asset_settle` global fund and individual settlement pool branches (fees, rounding,
  feed refresh/check_call_orders), `bid_collateral` validate/update/cancel and
  `process_bids` fund/debt invariant (`market_evaluator.blood`, `db_maint.blood`,
  `asset_evaluator.blood`).
- `samet_fund` audit: C++ `samet_fund_evaluator.cpp` has no interest/share accrual; Blood
  already matches create/delete/update/borrow/repay/fee rounding.

### P0.3 BSRM / black-swan / force-settlement — DONE
Ported and tested in `tests/bsrm_tests.blood`: `check_for_blackswan`,
`globally_settle_asset`/`_impl`, `check_call_orders` (all five flags),
`match_force_settlements`, `apply_force_settlement`, `check_settled_debt_order`,
`revive_bitasset`, derived/capped `update_bitasset_current_feed` and
feed-triggered revival.

### P0.4 Voting / maintenance exactness — DONE
Ported and tested in `tests/voting_tests.blood`: C++ `perform_account_maintenance`
balance maintenance flags + `core_in_balance`; `vote_tally_helper` (`_vote_tally_buffer`,
witness/committee histograms, total voting stake) with PoB adjustment, hf2103 vote
decay, delegator/opinion-account handling and `vp_*` stats; active witness/committee
counts from histograms, vote_id tie-breaks, vote-counter authority rebuild and hf533
old weighting; worker votes with hf607 against cutoff; exact `pay_workers` u128 proration
and refund/burn/vesting payout semantics; `process_budget` u128 worker budget, witness
budget, unused witness budget rollover and supply delta; account update `last_vote_time`
and `verify_account_votes` hf143 existence + hf607 against-worker checks; C++ maintenance
cadence for `next_maintenance_time` and `last_vote_tally_time`.

### P1.1/P1.2/P1.3 initial persistence & live API — DONE (fully)
- `BlockDatabase.save_to_bytes` / `load_from_bytes` (magic "BTSD", index entries and
  signed block payloads) with tests in `tests/persistence_tests.blood`.
- `PeerDatabase.save_to_bytes` / `load_from_bytes` in `src/net/node.blood`.
- `Database` change tracking fields and `take_changed_objects` /
  `clear_changed_objects` / `record_changed_object` / `record_removed_object`, populated
  from `record_operation` and operation results.
- `DatabaseApi` subscription fields and `broadcast_updates` /
  `broadcast_market_updates` / `on_changed_objects` / `on_applied_block` /
  `on_pending_transaction`, tested in `tests/live_api_tests.blood`.
- Superseded by the P1.1 / P1.2 / P1.3 sections below (all three now DONE).

### P0.5 Deep audit consensus-parity fixes — DONE (first batch)
Applied findings from `AUDIT_REMAINING.md`: fee-schedule transaction check; all
operation validators wired; asset/bitasset/chain-parameter/fee-schedule validation
parity; sign-state committee gate/get_required_signatures; confidential Pedersen and
ownership validation; expired force settlement/feed margin-call/median feed semantics;
buyback cancel; expired HTLC virtual op; pay_order core-in-orders; proposal dedup and
validation; FBA split/configuration; wallet blind commitment handling. See
`tests/consensus_parity_tests.blood`, `tests/wallet_missing_tests.blood`.

Still remaining from `AUDIT_REMAINING.md`: full `db_snapshot` JSON/restore, live API
callback dispatch and plugin lifecycle wiring, real P2P transport, C++ JSON wallet/AES
format and full blind wallet, remaining plugin/program/utility stubs, and the large C++
test-suite/golden-vector port.

## P1 — Phase 2: persistence, app lifecycle, live API, P2P

### P1.1 File-backed persistence (Phase 2.14) — DONE
- `BlockDatabase.save_to_bytes` / `load_from_bytes` (magic "BTSD", index entries and
  signed block payloads) + `save_to_file` / `load_from_file` via `std.sys.Fs`.
- `PeerDatabase.save_to_bytes` / `load_from_bytes` + file wrappers in `src/net/node.blood`.
- `src/chain/db_snapshot.blood`: whole-database `Database.snapshot_json()` /
  `restore_snapshot_json(str)` covering every object map (magic `BTSNAP2`, hex payload,
  `Writer`/`Reader` codecs); malformed input restores an empty `Database`. Tested in
  `tests/persistence_tests.blood`.

### P1.2 Database API live behaviour (Phase 2.16) — DONE
- `Database` change tracking (`changed_objects`/`removed_objects`, pending
  transactions) populated from `record_operation` and block/tx application; block
  application emits applied-block + changed-object notifications.
- `DatabaseApi.subscribe_to_item` / `subscribe_account` / `is_impacted_account`,
  filtered update counters, automatic subscription in account/asset/object lookups,
  `on_changed_objects` subscription + removal + market filtering, `on_applied_block`
  consumes database notifications.
- `NetworkBroadcastApi` tracks pending-transaction callbacks and emits
  pending-transaction notifications during broadcasts. Tested in
  `tests/live_api_tests.blood`.

### P1.3 Real P2P transport (Phase 2.17) — DONE
- `src/net/transport.blood`: pure `TransportMachine` handshake/rate-limit state machine.
- `src/net/downloader.blood`: `InventoryDownloader` (pending/in-flight/known, batch pop,
  timeout retry, failure window, disconnect requeue, counters).
- `src/net/tcp_transport.blood`: `tcp_connect_once` / `tcp_can_listen` / `tcp_exchange`
  over `std.sys.Net` (syscall glue, unusable in the VM lane).
- `src/net/node.blood`: peer handshake state constants, peer reputation/bans, malformed
  message bookkeeping, inventory-driven fetch requests + `ItemNotAvailable`, per-second
  bandwidth windows with deferred-message queue and upload/download limits,
  `network_get_usage_stats` counters. `PeerDatabase` serializes to bytes/file.
- 4 regression tests in `tests/net_tests.blood`; note the window sentinel fix
  (`*_window_active` flags instead of `window_start == 0`).

## P2 — Phase 3: wallet file compatibility and blind wallet

### P2.1 C++ JSON wallet file format (Phase 3.18)
- `src/wallet/wallet_api_impl.blood` saves a custom `BLOOD_WALLET_V1` text file; C++ writes
  `wallet_data::to_json()` with fields `chain_id`, `cipher_keys` (hex), `key_label`,
  `recently_used_keys`, `pending_*`, `checksum`.
- Port: `wallet_data::checksum()` = sha512 of `password_hash + chain_id + wallets fields`
  (see C++ `wallet.cpp` — check the exact `fc::sha512::encoder` inputs), `set_password`
  with salted concatenation (`salt` in the JSON), AES-256-CBC via `AesCipher` in
  `src/protocol/aes.blood` (already implemented; use `sha512(password+salt)` as key/iv).
- Then `import_accounts` / `import_account_keys` / `copy_wallet_file` reload semantics.
- Tests: add `tests/wallet_file_tests.blood` currently only `wallet_tests.blood` /
  `wallet_missing_tests.blood` exist.

### P2.2 Blind / confidential wallet APIs (Phase 3.19)
- `src/wallet/` has no blind wallet implementation. Add `src/wallet/wallet_blind.blood`:
  - `get_blind_balances`, `blind_transfer_help`, `receive_blind_transfer` receipts,
    input selection and blind-factor tracking.
  - Use `src/protocol/pedersen.blood` (`blind`, `blind_sum`, `verify_sum`) and
    `src/protocol/rangeproof.blood` (`range_proof_sign`, `verify_range_proof_rewind`).
  - Note `CryptoApi` in `src/app/api.blood` already delegates to the real protocol functions.

### P2.3 Wallet operation parity (Phase 3.20)
- `src/wallet/wallet_missing.blood` (760 lines) has many builders; audit against C++
  `wallet.cpp` for: voting (witness/committee/worker ballots), worker create, HTLC,
  credit, liquidity pool, ticket, custom authority calls, fee-pool conversion and
  `operation_printer` (`src/wallet/operation_printer.blood`) / `reflect_util.blood`.

## P3 — Phase 4: plugins

- `src/plugins/account_history.blood`: partial operations, tracked accounts,
  extended history by account/registrar, pruning + `max_ops_per_account`
  (C++ `plugins/account_history/`).
- `src/plugins/market_history_plugin.blood` (372 lines) + `market_history.blood`: **DONE (core)**
  incremental bucket updates, ticker/order-history aggregation, liquidity pool history,
  time bucket boundaries, limits (C++ `plugins/market_history/`).
  `on_applied_block` now ports C++ `update_market_histories` (fill_order -> order-history
  object + rolling retention cut, ticker update, per-bucket create/update/prune, 24 h
  ticker roll-out via `rollout_ticker_window`); plugin objects live in `Database`
  (`market_tickers`, `market_buckets`, `order_history_objects`, `market_ticker_meta`,
  space-5 ids via `Database.next_id`). Still TODO from that C++ function:
  `update_liquidity_pool_histories` (LP history objects / LP ticker 24 h counters,
  `lp_ticker_meta_object` roll-out). Test in `tests/plugins_tests.blood`.
- `src/plugins/api_helper_indexes.blood`: next-object-id tracking, collateral/pool index
  maintenance (the new pure indexes live in `src/db/secondary_indexes.blood`).
- `src/plugins/grouped_orders.blood`: exact grouping algorithm, price ordering, limits, rounding
  (C++ `plugins/grouped_orders/`).
- `src/plugins/elasticsearch.blood` / `es_objects.blood`: real HTTP adaptor (needs `std.sys`),
  index mapping/queue, object JSON serialization.
- `src/plugins/delayed_node.blood`, `witness.blood` (block production scheduling),
  `debug_witness.blood` (object streaming), `custom_operations.blood` (pending data),
  `template_plugin.blood`, `snapshot.blood` (real save/load).

## P4 — Phase 5: programs, egenesis, utilities

- `src/programs/witness_node.blood`, `cli_wallet.blood`: CLI/config parsing,
  logging, genesis init, DB open/reindex, P2P startup, plugin init/shutdown; full
  `cli_wallet` command set + JSON output + help text (C++ `programs/`).
- `src/programs/genesis_util.blood`: `convert_address`, `genesis_update`, `get_dev_key`.
- `js_operation_serializer`, `network_mapper`, `size_checker`, `member_enumerator`.
- `src/egenesis/egenesis.blood`: real genesis JSON and hash generation.
- `src/utilities/`: key conversion/WIF edge cases, string escaping, tempdir behavior,
  word-list APIs (the 49k word list is already in `words.blood`), Elasticsearch helpers,
  padding output streams, git revision, base58/hash edge cases.

## P5 — Phase 6: test parity

Port the C++ test suites into `tests/` following the C++ names. Existing Blood test files
are `tests/{chain,wire,app,database_api,market_extra,net,plugins,programs,utilities,wallet,wallet_missing,fork,settled_debt,credit_offer,fee,lp,samet_fund,bsrm}_tests.blood` + `app_api_extra`, `feature_checklist`, `parity_extra`.

Still missing (C++ `tests/tests/*`): `api_limit_tests`, `app_util_tests`, `asset_api_tests`,
`asset_tests`, `authority_tests`, `basic_tests`, `bitasset_tests`, `block_tests`,
`bsip48_75_tests`, `call_order_tests`,
`confidential_tests`, `custom_authority_tests`, `custom_operations`,
`database_api_tests`, `database_tests`, `grouped_orders_api_tests`, `history_api_tests`, `htlc_tests`,
`login_api_tests`, `margin_call_fee_tests`,
`market_fee_sharing_tests`, `market_rounding_tests`, `market_tests`,
`operation_tests`, `operation_tests2`,
`oso_take_profit_order_tests`, `p2p_node_tests`, `pob_tests`,
`simple_maker_taker_fee_tests`,
`swan_tests`, `uia_tests`, `voting_tests`, `wallet_tests`, performance/Elasticsearch
tests, `generate-empty-blocks` tests.

Ported since the last handover: `api_limit_tests`, `asset_tests`/`asset_api_tests`,
`app_util_tests`, `basic_tests`, `bsip85_tests`, `bsip86_tests`, `call_order_tests`,
`database_tests`, `force_settle_fee_tests`, `force_settle_match_tests`, `grouped_orders_api_tests`,
`login_api_tests`, `network_broadcast_api_tests`, `serialization_tests`, `settle_tests`,
`smartcoin_tests` (CORE-518 feed expiry cases; full witness-voting fixture not ported)
(`tests/settle_tests.blood`, 8 tests: cancel-due-to-gs / no-feed / zero-amount /
100%-percent-offset, settlement vs least-collateralized short, max volume cap,
not-yet-due order, no call order).

Plus golden vectors: byte-for-byte wire vectors per operation and fee schedule,
signature/authority vectors, market-matching and settlement vectors, wallet/memo
interoperability, P2P message vectors. Range-proof reference vectors are already
present as `@skip`ped tests in `src/protocol/{pedersen,rangeproof}.blood` — run them
once `clang` is available.

---

## Definition of done for each task
1. Implementation in `src/...` matching the C++ function names and semantics.
2. `blood check <file>` clean (no warnings you introduced; run `blood lint <file>`).
3. A test in `tests/<area>_tests.blood` that fails before and passes after.
4. `blood test --engine vm .` still all green (208+ passing, 2 skipped).
5. Update `PORTING_NOTES.md`.
