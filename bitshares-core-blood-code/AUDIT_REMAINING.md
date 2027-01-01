# BitShares Core → Blood — Deep remaining-task audit

Baseline verified before audit: `blood test --engine vm .` → **229 passed, 2 skipped**
(the two skipped tests are the Borromean range-proof tests that need the native engine).

## Applied in the follow-up session (baseline now 235 passed, 2 skipped)

Already fixed:
- Fee-schedule enforcement in transaction apply/validate (`Database.check_operation_fee`).
- `operation_validate` now calls validators for `AssetUpdateBitasset`, `AssetUpdateFeedProducers`,
  `AssetGlobalSettle`, `BalanceClaim`; added `BalanceClaimOperation.validate`.
- C++ `AssetOptions` / `BitassetOptions` / `ChainParameters` / `FeeSchedule` validation parity.
- `sign_state`: committee-approval gate (`verify_authority_ops_with_committee`), C++
  `get_required_signatures` filtering, custom-authority aware minimization helper.
- Confidential ops: Pedersen commitment validation for all three blind operations,
  owner/asset checks on inputs/outputs, confidential supply checks.
- Force-settlement expiry (`clear_expired_force_settlements`) wired to the settlement loop.
- Expired feed updates trigger `check_call_orders`; `update_median_feeds` now handles
  MCR/MSSR/ICR medians/extension overrides and CORE-1270 `refresh_cache` gate.
- Buyback orders are cancelled after creation; expired orders re-check call orders
  pre-CORE-606; expired HTLCs emit `htlc_refund_operation`; `pay_order` updates
  `total_core_in_orders`.
- Proposal create: owner-dedup active approvals and proposed transaction validation;
  proposal hardfork fallback check; per-block `process_tickets()`.
- FBA accumulator `is_configured` C++ checks and exact 20/60/20 split for the three
  confidential accumulators.
- Wallet blind paths use real commitments/blinding factors and persist them in storage;
  wallet `submit_transaction` preserves sufficient caller-supplied fees.
- Wallet `wallet_data` now serializes to C++-style JSON fields (`chain_id`,
  `cipher_keys`, `ws_server`, `ws_user`, `ws_password`, `labeled_keys`), encrypts
  private keys with AES-256-CBC + password checksum (no plaintext keys on disk),
  and reloads/unlocks with password verification (`WalletApi.new` now initialises
  `wallet.chain_id` from the database). Added `tests/wallet_file_tests.blood`.
- `process_limit_order_on_fill` is implemented for create-take-profit actions
  (expiration, spread/size rounding, fee in CORE or fee asset + CER, repeated
  on_fill, update of linked take-profit order, partial/full fill linking).
- Confidential operation fees route to the three FBA accumulators after HF563
  (`Database.charge_fee_to_fba`), falling back to generic fee routing when the
  accumulator is not configured; added FBA routing test.
- Added `tests/consensus_parity_tests.blood` and updated stale test fixtures.
- Added `src/chain/db_snapshot.blood` (`snapshot_json`/`restore_snapshot_json`) for
  accounts, account statistics/balances, assets dynamic data, balances, and chain/
  global/dynamic properties (roundtrip tested).
- Wallet `transfer` and `htlc_create` now encrypt memos via `sign_memo` instead of
  storing plaintext with nonce 0.
- `DatabaseApi.get_config` now emits real numeric constants; `LoginApi.login` checks
  configured API-access passwords, `logout` resets state, and
  `is_database_api_allowed` honours configured `allowed_apis`.
- `get_blind_balances` reads locally stored blind values instead of the temp account
  balance.
- `wif_to_key` strict double-SHA256 + 0x80 prefix; coherent egenesis JSON/hash/chain id;
  `get_objects` covers all object maps and singleton properties.
- `get_full_accounts` fills votes/cashback/orders/call/settle/proposals/withdrawals/HTLCs;
  order-book precision uses asset precision; history-derived returns detail entries.

This audit groups the remaining work by consensus risk and gives file:line pointers
into the Blood port (`src/...`) and the C++ reference tree.

## P0 — consensus / security parity gaps (fix first)

### 1. Fee-schedule enforcement is absent from operation application
- Blood `src/chain/database.blood:516` `apply_operation` calls `charge_fee(payer, fee)` but never checks
  `fee >= current_fees.calculate_fee(op)`; `src/chain/evaluator.blood:7`
  `TransactionEvaluationState.skip_fee_schedule_check` is never read.
- C++ `libraries/chain/evaluator.hpp:152-160` asserts required fee in
  `generic_evaluator::evaluate` (`INSUFFICIENT_FEE`).
- Consequence: transactions can underpay or pay zero fee.

### 2. Three protocol operations bypass their validators
- `src/protocol/operations.blood:325` `AssetUpdateBitasset`, `:331` `AssetGlobalSettle`,
  `:350` `BalanceClaim` only check fee amount and never call `o.validate()`.
- C++ calls `validate()` for every operation.
- Missing checks include `BitassetOptions.validate`, `asset_id` match in global settle,
  zero fee + non-null owner key in `balance_claim_operation::validate`.

### 3. Per-block force-settlement expiry is a no-op
- `src/chain/db_maint.blood:1014` `clear_expired_force_settlements` is `let _ = db`.
  It is called from `apply_block` (`database.blood:816`) and `process_maintenance`.
- C++ `db_update.cpp:357-537` does real settlement at the right block, including
  `force_settlement_offset_percent == 100%` cancel, max force-settlement volume,
  pre/post CORE-342/CORE-184 rounding, and retry logic.
- Blood `process_force_settlements` (`db_market_matching.blood:605-779`) only runs at
  maintenance and lacks those branches.

### 4. Expired feed updates do not re-run margin calls
- `src/chain/db_update.blood:364-410` `update_expired_feeds` rewrites feeds/CER but never calls
  `check_call_orders` after feed changes.
- C++ `db_update.cpp:539-598` calls `check_call_orders(asset, true, false, &bitasset, true)`
  for changed margin-call params and after CORE-2582 median changes.

### 5. Median feed update is incomplete and hardfork-unsafe
- `src/chain/asset_object.blood:122-168` `update_median_feeds` lacks:
  - median of `maintenance_collateral_ratio`, `maximum_short_squeeze_ratio`,
    `initial_collateral_ratio`, with `options.extensions` overrides;
  - CORE-1270 gate on `refresh_cache()` (currently unconditional).
- C++ `libraries/chain/asset_object.cpp:47-134`.

### 6. Authority / signature-state parity gaps
- `src/protocol/sign_state.blood:204` `verify_authority_ops` has no `allow_committee`
  gate; C++ rejects `1.2.0` approval when disallowed.
- `get_required_signatures` (`sign_state.blood:282-330`) returns all used provided keys;
  C++ returns only keys in `available_keys` that are not already in `signature_keys`.
- `minimize_required_signatures` (`sign_state.blood:353`) drops custom-authority
  lookup; custom lookup also does not filter by `valid_from/valid_to`.
- `operation_get_required_authorities` (`src/protocol/operations.blood:439-452`)
  removes owner from active per operation, while C++ does it once at transaction level.

### 7. Protocol validation gaps
- `src/protocol/asset_ops.blood:50-123`:
  - `AssetOptions.validate` missing max-market-fee bound, taker-fee bound, global-settle
    permission-only check, witness/committee exclusivity, core-exchange-rate,
    whitelist/blacklist authority rules, reward-percent bound;
  - wrong `get_enabled_issuer_permissions_mask` (`asset_ops.blood:47`) and extra
    `flags & ~mask` rejection;
  - `BitassetOptions.validate` has wrong MCFR bound and missing force-settle-fee bound.
- `src/protocol/chain_parameters.blood:56-79`: missing fee schedule validate, percentage
  sum, maintenance interval > & multiple of block interval, proposal lifetime checks,
  extension bounds; adds two C++-absent checks.
- `src/protocol/market.blood`: missing on_fill validation and take-profit rules.
- `src/protocol/htlc.blood` / `proposal.blood`: extra rejections not present in C++.
- `src/protocol/restriction.blood`: missing `extensions` field; extra `IdArg` variant.

### 8. Confidential operations are under-validated / under-checked
- `src/chain/transfer_evaluator.blood:76-129`: input lookup checks only commitment,
  not asset_id/owner; missing confidential supply assertion and output owner checks.
- `src/protocol/confidential.blood:54-89`: missing sorted input/output, impossible
  authority, Pedersen sum verification and range-proof max-value checks.
- `pay_fba_fee` is dead code; C++ routes blind fees to FBA accumulators.

### 9. Proposal execution / validation rules incomplete
- `src/chain/governance_evaluator.blood:79-130`: no required-active minus
  required-owner set difference, no nested proposal rules, no `_proposed_trx.validate`
  and incomplete hardfork visitor coverage (`hardfork_checks.blood:274-345`).

### 10. More consensus-sensitive divergences
- `src/chain/db_maint.blood:845-874` `create_buyback_orders` never cancels the order it
  creates (C++ does).
- `src/chain/db_update.blood:171-185` `clear_expired_orders` missing pre-CORE-606
  `check_call_orders` re-check.
- `src/chain/db_maint.blood:7-95` maintenance ordering differs: missing
  `update_bitasset_current_feeds`, uses `check_all_call_orders` where C++ uses
  `match_call_orders`, no pending-param ordering equivalent.
- `src/chain/db_maint.blood:789-843` `distribute_fba_balances` applies a 60/20/20 split
  to every accumulator; C++ splits exactly the three confidential accumulators.
- `src/chain/db_update.blood:201-218` expired HTLC refund swallows errors and emits no
  virtual op.
- `src/chain/database.blood:751-826` does not run `process_tickets()` per block (only at
  maintenance) and lacks full header/schedule validation (`db_push_block.blood:48-118`).
- `src/chain/modern_evaluator.blood` modern ops lack some hardfork gates (e.g. ticket
  create CORE-2103 check).
- `src/chain/db_market_matching.blood:1561-1570` `pay_order` doesn't decrement
  `total_core_in_orders`; `:1536-1541` `process_limit_order_on_fill` is a stub returning
  `.None`.
- `src/chain/database.blood:932-940` `push_proposal` dead code lacks undo/proposal guards.
- `src/chain/db_market_matching.blood:791-803` `calculate_market_fee` clamps fees where
  C++ lets `pay_market_fees` reject.

## P1 — persistence, app lifecycle, live API, networking

- **Missing `db_snapshot.blood`**: no `snapshot_json` / `restore_snapshot_json` covering
  all object maps. `src/plugins/snapshot.blood` only writes a partial JSON.
- `BlockDatabase.save_to_bytes/load_from_bytes` exists, but real file open/close/flush
  through `std.sys.Fs` wrappers is not implemented.
- `Database.notify_applied_block` / `notify_changed_objects` remain no-ops
  (`src/chain/database.blood:1014-1016`). New `DatabaseApi` broadcast helpers exist, but
  production block/apply paths do not call them; callbacks only record counters.
- `Application.initialize_plugins` / `startup_plugins` / `shutdown_plugins` do not call
  plugin lifecycle methods; many `plugin_*` / `on_applied_block` hooks are empty.
- `Application.p2p_node()` creates a fresh `Node` each call; `Application.set_program_options`
  and `set_api_limit` are no-ops / hardcoded.
- P2P surface (`src/net/stcp_socket.blood`, `message_oriented_connection.blood`,
  `node.blood`) is an in-memory simulation: no TCP syscall glue, no ECDH/AES transport
  handshake, no real bandwidth limiting, peer reputation, or full `peer_connection.cpp`
  state machine. `PeerConnection` is a small struct.
- `PeerDatabase.save_to_bytes/load_from_bytes` was added (done in this port session).

## P2 — wallet / blind wallet / fee/API fidelity

- `src/wallet/wallet_api_impl.blood:246-317` writes a custom `BLOOD_WALLET_V1` text file
  with plaintext private keys; cannot read C++ `wallet.json`; XOR encryption instead of
  C++ AES (`fc::aes_encrypt`). Needs C++ JSON `wallet_data` format and real encryption.
  Note: inspect actual C++ `wallet_structs.hpp/ wallet.cpp` for the exact format; the
  handover's `wallet_data::checksum()` description appears stale/misnamed — the C++
  checksum is in encrypted `plain_keys`.
- `src/wallet/wallet_transfer.blood:5-18` `transfer` puts plaintext memo with `nonce = 0`;
  existing `wallet_memo.blood:5 sign_memo` encryption path is not used.
- `src/wallet/wallet_api_impl.blood:329-338` `set_operation_fees` uses a hardcoded unit
  price instead of fee asset exchange rate.
- Blind wallet (`wallet_blind.blood`) is missing: `get_blind_balances`,
  `blind_transfer_help`, receipt tracking, input selection, blind factors.
- `src/app/api_extra.blood:143-163` `get_required_fees` drops nested proposal fees.
- API fidelity gaps:
  - `src/app/database_api.blood:201` `get_objects` only resolves 3 object types;
    `get_config` returns literal `${...}` placeholders; `get_full_accounts` omits
    limits/votes/call orders/settle orders/referrals/withdrawals/HTLCs.
  - `src/app/database_api_missing.blood:407` `get_order_book` hardcodes precision 5/5;
    `app/api.blood:35-41` `get_account_history_derived` discards details;
    `get_account_history` full-scans and returns wrong type.
  - `src/app/api.blood:414-443` `LoginApi.login` accepts anything and
    `is_database_api_allowed` hardcodes true; API-access passwords ignored.
- Plugin gaps:
  - `api_helper_indexes.blood:103` `about_to_modify` no-op;
  - `elasticsearch.blood` / `es_objects.blood` are request-recording stubs, not HTTP;
  - `market_history_plugin.blood` has no persistent bucket/order-history objects and
    `on_applied_block` is empty;
  - plugin `plugin_set_program_options` maps are empty placeholders;
  - `debug_witness`, `grouped_orders`, `template_plugin`, `snapshot`, etc. have empty
    hooks.
- `egenesis/egenesis.blood` is empty/stubbed; chain identity cannot match real networks.
- `programs/cli_wallet.blood` and `genesis_util.blood` only wire config; help/documentation
  is minimal; `network_mapper`, `member_enumerator`, `size_checker` are skeletons.
- Utilities: `git_revision` hardcoded; `key_conversion.wif_to_key` accepts extra checksum
  variants vs C++ double-SHA; `elasticsearch` helpers are I/O stubs.

## P3/P4/P5 — test parity and golden vectors

- C++ suite coverage is ~156 Blood tests vs 568 C++ cases; major suites absent or shallow:
  `custom_authority_tests` (6,283 L), `operation_tests/2`, `authority_tests`,
  `market_tests`, `margin_call_fee_tests`, `pob_tests`, `swan_tests`, `market_rounding_tests`,
  `market_fee_sharing_tests`, `bsip48_75_tests`, `oso_take_profit_order_tests`,
  `history_api_tests`, `api_limit_tests`, `block_tests`, `database_tests`, etc.
- Only ~1 explicit wire golden hex vector exists (`tests/wire_tests.blood:97`); most wire
  tests only roundtrip pack→unpack→pack, which cannot catch both-sided layout bugs.
  Same for fee schedules, signatures, market matching, wallet brain keys/memos, block
  merkle roots; need golden vectors from C++ `fc::raw::pack`.
- Two Borromean range-proof reference-vector tests are skipped because clang/native engine is absent.
- `HANDOVER_PROMPT.md` / `HANDOVER_TODO.md` should be updated to move the above discovered
  P0 gaps ahead of new feature work.

## Recommended execution order

1. P0 1–7: add fee schedule check, operation validators, force-settlement expiry,
   expired-feed margin calls, median feed semantics, sign_state authority rules,
   protocol option/chain-parameter validation. Add targeted tests first.
2. P0 8–10: confidential evaluator checks, proposal rules, buyback cancel, expired order
   re-check, maintenance ordering, FBA split, ticket per-block processing.
3. P1: `db_snapshot` full JSON/binary, real BlockDatabase/PeerDatabase file wrappers,
   wire live API callbacks into apply/block paths, plugin lifecycle dispatch.
4. P2: C++ wallet JSON + AES encryption + memo encryption, blind wallet, fee/API fidelity.
5. P3/P4: plugins real behavior, network transport, programs/egenesis/utilities.
6. P5: port C++ test suites and generate golden vectors.
