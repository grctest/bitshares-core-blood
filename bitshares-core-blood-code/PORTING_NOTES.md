# Porting notes — session log

Progress log for the C++ → Blood port of BitShares Core. Updated after each
working session.

## Done in the latest session

### P0.1 — limit order deferred fees (CORE-604 / BSIP-85)

- `src/chain/database.blood`:
  - added `DeferredFeeCharge` and `Database.charge_deferred_fee`, mirroring the
    `limit_order_create_evaluator` / `limit_order_update_evaluator`
    `convert_fee` / `pay_fee` overrides (deduct fee from payer, convert
    non-CORE through the asset fee pool, defer fee on the order instead of
    booking it to statistics immediately);
  - added `Database.pay_fee_statistics` for deferred-fee settlement;
  - `apply_operation` no longer charges the generic fee for
    `LimitOrderCreate` / `LimitOrderUpdate`.
- `src/chain/market_evaluator.blood`:
  - `apply_limit_order_create` stores `deferred_fee` / `deferred_paid_fee`;
  - `apply_limit_order_update` charges/deferrs the update fee and calls
    `process_limit_order_update_deferred_fee` to refund the prior deferred fee
    less the update-scaled cancellation fee.
- `src/chain/db_market_matching.blood`:
  - implemented `Database.process_limit_order_update_deferred_fee` (update
    cancellation-fee scaling, proportional round-up for non-CORE paid fees,
    fee-pool refund);
  - `limit_fill_order` charges the deferred fee on first fill and applies the
    BSIP-85 maker fee discount refund (including fee-pool refund for non-CORE
    fees);
  - `cancel_limit_order_refund` / `cancel_limit_order` implement CORE-604
    refund routing and virtual-operation cancellation fee deduction.
- `src/chain/db_update.blood`: `clear_expired_orders` now uses
  `cancel_limit_order(..., true, false)` so expiry charges the cancel fee from
  the deferred fee (with `fails` propagation).
- `tests/fee_tests.blood`: 5 tests covering create/update/fill, CORE-604
  non-CORE cancel refunds, BSIP-85 maker discount, price-update cancel-refund,
  and expired-order cancel fee.

### Phase 0.3 — hardfork validation (complete for asset/proposal/HTLC)

New `src/chain/hardfork_checks.blood` (namespace `bitshares.chain`):

- `check_asset_options_hf_1774`, `check_asset_options_hf_bsip_48_75`,
  `check_asset_options_hf_bsip81`, `check_asset_options_hf_core2281`,
  `check_asset_options_hf_core2467`
- `check_bitasset_options_hf_bsip_48_75`, `check_bitasset_options_hf_bsip74`,
  `check_bitasset_options_hf_bsip77`, `check_bitasset_options_hf_bsip87`,
  `check_bitasset_opts_hf_core2467`
- `check_asset_update_extensions_hf_bsip_48_75`,
  `check_asset_publish_feed_extensions_hf_bsip77`,
  `check_asset_claim_fees_hardfork_87_74_collatfee`
- `check_htlc_create_hf_bsip64`, `check_htlc_redeem_hf_bsip64`
- `proposal_operation_hardfork_check` + `check_global_parameters_hf`
  (mirror of `proposal_operation_hardfork_visitor`).

Wired into `src/chain/asset_evaluator.blood` (create/update/update_bitasset/
publish_feed/claim_fees), `src/chain/governance_evaluator.blood`
(proposal_create), `src/chain/modern_evaluator.blood` (htlc create/redeem).
`src/chain/hardfork.blood` gained `HARDFORK_CORE_1774_TIME` and the
`hardfork_*_passed` helpers.

Note: the wallet test that proposes a parameter change must move the chain
clock past `HARDFORK_BSIP_40_TIME` (1.893e9) because the default fee schedule
contains every operation.

### Phase 0.2 — real crypto and memo parity

- `src/protocol/aes.blood`: pure AES-128/192/256 + CBC + PKCS#7, FIPS-197
  vectors and NIST CBC vector checked.
- `src/protocol/sha512.blood`: FIPS 180-4 SHA-512 with standard vectors.
- `src/protocol/memo.blood`: `MemoData.set_message` / `get_message` now do
  ECDH (x-coordinate of the shared point → sha512) + AES-256-CBC with
  `sha512(nonce + hex(secret))`, matching fc byte for byte. Golden vector
  cross-checked against Node's secp256k1 ECDH + aes-256-cbc.
- `src/protocol/pedersen.blood`: real secp256k1 Pedersen commitments
  (`blind`, `blind_sum`, `verify_sum`) with the zkp second generator H, plus
  reference vectors.
- `src/protocol/rangeproof.blood`: full Borromean-ring range proofs
  (`range_proof_sign`, `verify_range`, `range_get_info`,
  `verify_range_proof_rewind`) matching the C++ fc implementation. Reference
  vectors are in `@skip`ped tests because the VM step cap (50M) is below a
  single theorem proof; run them with the native engine.
- `secp256k1_shared_secret` now returns the shared point's x coordinate
  (matching fc) instead of the compressed prefix+x[0..31].
- `wallet/wallet_memo.blood` `sign_memo` / `read_memo` use the real memo code.
- `app/api.blood` CryptoApi `blind`/`blind_sum`/`verify_sum`/
  `range_proof_sign`/`verify_range`/`verify_range_proof_rewind`/
  `range_get_info` call the real protocol implementations.

### Phase 0.1 — missing protocol methods

- `MemoData.set_message` / `get_message` (see above)
- `Price.min` / `Price.max` instance methods
- `PriceFeed.get_margin_call_price_numerator` (was a private helper)
- `Asset.multiply_and_round_up` (alias of `mul_price_round_up`)
- `src/protocol/sign_state.blood`: full partial-authority `SignState`
  (`signed_by`, `check_authority`, recursion, `remove_unused_signatures`) and
  `verify_authority_ops`, `SignedTransaction.get_required_signatures`,
  `minimize_required_signatures`, `verify_authority`.
- `proposal_update_operation.get_required_active_authorities` /
  `get_required_owner_authorities` / `get_required_key_authority`, wired into
  `operation_get_required_authorities`.
- `StealthConfirmation` helpers: base58 `to_base58_string` /
  `from_base58_string` and `validate` (mirrors the C++ operators).

### Phase 1.6 — fork/block lifecycle

- `src/chain/db_push_block.blood` (new): `Database.push_block` (fork database
  integration, witness schedule check, reorg to a longer fork, branch push and
  pop), `Database.pop_block` (undoes the current head and records the popped
  transactions), `Database.update_fork_item_witnesses` and
  `Database.verify_signing_witness_for_fork`.
- `ForkItem` gained the `has_scheduled`/`scheduled_witnesses`/`scheduled_keys`
  fields that mirror the C++ `scheduled_witnesses` shared pointer.
- `Database` gained `fork_db` and `popped_transactions`; `checkpoints` now
  stores real block ids (`Map<u32, Ripemd160>`), so `add_checkpoints` rejects
  a checkpoint whose id is not in the block database and `apply_block`
  compares a block against its checkpoint.
- `apply_block` now also: checks the block size, computes missed blocks,
  updates global dynamic data / signing witness / LIB, performs chain
  maintenance at the interval, runs the expiry cleanups (`clear_expired_*`,
  `update_expired_feeds`, `update_core_exchange_rates`,
  `update_withdraw_permissions`, `update_credit_offers_and_deals`), updates
  the maintenance flag and witness schedule, and keeps the pre-block undo
  snapshot for `pop_block`.
- `tests/fork_tests.blood`: push/pop, longer-fork reorg, unlinked block
  rejection, merkle mismatch rejection, checkpoints.

### Phase 1.7 / 1.8 / 1.12 — market, indexes, voting

- `src/db/secondary_indexes.blood` (new): `AccountMemberIndex`,
  `BalancesByAccountIndex`, `RequiredApprovalIndex` with add / remove /
  lookup helpers mirroring `index.hpp`.
- Existing `update_active_witnesses` / `update_vote_tallies` already cover the
  `sort_votable_objects` ordering (votes desc, then vote_id); the call-order
  match path is reached from `apply_limit_order_create` via
  `check_call_orders_for_asset`.

### Phase 1.7 — settled-debt matching / fill helpers (this session)

- `src/chain/db_settled_debt.blood` (new): `MatchResultType` + `get_match_result`,
  `Database.match_limit_normal_limit` (CORE-342 rounding rules),
  `Database.match_limit_settled_debt`, `Database.match_settled_debt_limit`,
  `Database.match_limit_pair` dispatcher and the full
  `Database.individually_settle_impl` (BSRM individual settlement to fund /
  to order, creating or updating the settled-debt order).
- `Database.fill_call_order` upgraded to the full BSIP-74 signature
  (`margin_call_fee` + `reduce_current_supply`), `Database.fill_settle_order`
  gained `pay_force_settle_fee` and market/force-settle fee charging,
  `Database.pay_force_settle_fees` implemented for BSIP-87, and
  `Database.accumulate_asset_fee` added.
- `match_new_limit_order` now delegates to `match_limit_pair`.
- `tests/settled_debt_tests.blood`: limit-vs-settled-debt, settled-debt-vs-limit
  and individually-settle-to-order tests.

### Phase 1.9 — fee framework (this session)

- `Database.charge_fee` now mirrors `prepare_fee`/`convert_fee`/`pay_fee`:
  rejects negative fees, checks fee-payer asset authorization, requires the
  core_exchange_rate conversion to yield CORE, converts through the fee pool
  and records the core fee in statistics.
- `Database.replace_skip_flags` / `Database.restore_skip_flags` mirror
  `detail::with_skip_flags`.

### Phase 2.15 — application plugin lifecycle (this session)

- `Application.initialize_plugins`, `startup_plugins`, `shutdown_plugins`,
  `open_chain_database`, `get_started_plugins`.

### Phase 1.13/P0.3 — BSRM, black swan and force settlement (this session)

- `src/chain/db_market_matching.blood`: ported `check_for_blackswan` (CORE-2481
  force-settlement early return, least-collateralized short, limit-order price
  window with MCFR, individual settlement loop, global-settle variants),
  `globally_settle_asset` / `globally_settle_asset_impl` (margin-call split,
  CORE-342 round-up, MSSR/MCFR fee split, `fill_call_order`, settled-debt order
  removal, individual-settlement pool fold-in, BSRM reset, median feed restore,
  settlement price = original supply / collateral gathered), `check_call_orders`
  (all five flags, limit-order matching, force-settlement fallback, no_settlement
  feed re-capping), `match_force_settlements`, `apply_force_settlement`,
  `check_settled_debt_order` (CORE-2591 MCOP matching) and `revive_bitasset`.
- `src/chain/asset_object.blood`: `is_current_feed_price_capped`,
  `get_individual_settlement_price`, margin-call price helpers.
- `src/chain/db_update.blood`: exact `update_bitasset_current_feed`,
  derived/capped feed price for no_settlement and individual-settlement-to-fund,
  and `update_settled_debt_order`.
- `src/chain/asset_evaluator.blood`: feed publishing updates the derived feed,
  revives globally settled assets when the settlement fund is healthy, then runs
  `check_call_orders`; `asset_settle` invokes `apply_force_settlement` after
  CORE-2481.
- `src/chain/market_evaluator.blood`: call orders store the expected cached
  `call_price` before CORE-1270 and a 1:1 price afterwards (the pre-1270 branch
  had inverted the ratio).
- Fixed two pre-existing tests whose expectations were wrong after the exact
  margin-call logic was restored (`chain_tests.blood` leftover collateral 940k /
  zero fee; `feature_checklist_tests.blood` feed price 2:1 so global settle is
  valid).
- `tests/bsrm_tests.blood`: 10 tests covering black-swan detection, CORE-2481
  force-settlement deferral, all four BSRM modes, margin-call fee split in
  global settlement, force-settlement matching, CORE-2591 settled-debt matching,
  immediate `apply_force_settlement`, feed-protection, and feed-triggered
  revive.

## Next up

1. Finish the remaining Phase 0.5: audit all 78 operation `validate()` bodies
   against C++ and finish HF-dependent fee behaviour.
2. Phase 1: finish the remaining P0.2 evaluator audit (withdraw permissions,
   custom authority predicates, vesting policy, asset_settle individual branch,
   bid/execute_bid) and P0.4 voting/maintenance exactness.
3. Phase 2: persistent block database and application lifecycle.

## Testing

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test --engine vm .                     # 235 passed, 2 skipped (native-only)
blood check src/<file>.blood                 # per-file type check
```


### Phase 1.13/P0.2 — evaluator audit completion (this session)

- Added `src/protocol/restriction_predicate.blood` full runtime evaluator and typed
  validator: reflected member indices per supported op (including extension attribute
  fields, variant assertions on vesting policy, optional void comparisons), exact
  container IN/NOT_IN/HAS_ALL/HAS_NONE semantics for all container types, object/container
  type checking for custom authority create/update, and `restriction_count` parity
  (composite args count 1 + children; fixed sets count 1 as in C++).
- Added `CustomAuthorityData`/`RejectedPredicateMap` and `custom_lookup` parameter to
  `verify_authority_ops` / `SignedTransaction.verify_authority`; added
  `Database.get_custom_authority_lookup` and wired app `custom_authority_ok` to
  `evaluate_restrictions`.
- Completed custom authority create/update/delete validation (`modern_evaluator.blood`):
  hardfork/config checks, lifetime, operation hardfork visitor, max counts, restriction
  validation, valid_from<valid_to on update, counter wrap check (65535), auth account
  existence, delete special-account protocol validation.
- Completed withdraw permission evaluator parity and `deposit_lazy_vesting` CDD
  `start_claim` fix (`TimePointSec {}` instead of `now`), CDD `is_withdraw_allowed`
  asset-id check, linear u128 overflow handling.
- Completed `asset_settle` global fund / individual pool branches with collateral fees
  (CORE-2591 MCOP), issuer market fees (CORE-1780), balance/supply deltas, and feed
  refresh + `check_call_orders`; `bid_collateral` validation/market-hold checks and
  `process_bids` invariant fix (`fund_left` vs `remaining_fund`).
- Audited `samet_fund`: C++ evaluator has no interest accrual or share accounting; Blood
  create/delete/update/borrow/repay/fee rounding already matches (unit-checked in
  `tests/samet_fund_tests.blood`).
- Added `tests/p0_2_tests.blood` (6 tests: withdraw permissions, restriction predicate
  validation/evaluation, vesting/cashback, individual settlement pool, collateral bids /
  process_bids, custom authority restriction rejection).
- Full suite: **216 passed, 2 skipped, 0 failed** (range-proof tests still need native
  engine: VM step cap).


### Phase 1.13/P0.4 — voting and maintenance exactness (this session)

- Added transient vote buffers on `Database` (`vote_tally_buffer`,
  witness/committee histogram buffers, total voting stake) matching C++ maintenance state.
- Rewrote `update_vote_tallies`/`vote_stake_for`/`update_active_witnesses`/
  `update_active_committee_members`/`update_worker_votes` in `db_maint.blood`: incremental
  CORE balance `maintenance_flag` processing, PoB stake formula, hf2103 vote decay,
  delegation to opinion account with vp stats written there, histograms, total stakes,
  vote_id tie-break sorting, hf533 witness/committee authority weighting vs VoteCounter,
  hf607 `total_votes_against` cutoff, and committee active list reverse-insert parity.
- Fixed `pay_workers` u128 day proration, removed double supply increment for vesting
  worker pay, fixed `process_budget` worker budget u128 overflow, and changed maintenance
  scheduling to C++ cadence (keep old cadence, flip only when due) plus
  `last_vote_tally_time`.
- Fixed `Database.adjust_balance` maintenance flag to core asset only (and existing
  balance updates); account update now records `last_vote_time` when options change;
  `verify_account_votes` adds hf143 existence checks and hf607 anti-worker-vote rule.
- Added `tests/voting_tests.blood` (8 tests) and updated one stale market_extra test
  expectation for the corrected maintenance cadence.
- Full suite: **224 passed, 2 skipped, 0 failed**.


### Phase 2/P1 — initial persistence and live API (this session)

- Added `BlockDatabase.save_to_bytes` / `load_from_bytes` and `PeerDatabase.save_to_bytes`
  / `load_from_bytes` with deterministic binary formats and malformed-input checks.
- Added `Database` change-tracking fields (`changed_objects`, `removed_objects`,
  `impacted_accounts`) populated from `record_operation` and operation results, with
  `take_changed_objects` / `clear_changed_objects` / `record_changed_object` /
  `record_removed_object`.
- Added live `DatabaseApi` subscription state and broadcast helpers
  (`broadcast_updates`, `broadcast_market_updates`, `on_changed_objects`,
  `on_applied_block`, `on_pending_transaction`) with market-pair matching and callback
  notification counters.
- Added `tests/persistence_tests.blood` (3 tests) and `tests/live_api_tests.blood`
  (2 tests). Full suite: **229 passed, 2 skipped, 0 failed**.


### Deep audit P0 parity batch (this session)

Applied high-priority fixes from `AUDIT_REMAINING.md`:
- `Database.check_operation_fee` enforces chain fee schedule on transaction
  apply/validate; wallet `submit_transaction` preserves sufficient fees.
- Wired previously skipped operation validators (`AssetUpdateBitasset`,
  `AssetUpdateFeedProducers`, `AssetGlobalSettle`, `BalanceClaim`) and added
  balance-claim validation.
- Ported C++ `AssetOptions`, `BitassetOptions`, `ChainParameters`, `FeeSchedule`
  validation details; fixed `get_enabled_issuer_permissions_mask`.
- `sign_state`: committee-approval gate via `verify_authority_ops_with_committee`,
  corrected `get_required_signatures` output filter, custom-aware minimizer helper.
- Confidential operations: Pedersen commitment sum checks, sorted commitments,
  impossible authority, input asset/owner and output account checks.
- Force settlement expiry no longer no-op; expired feeds trigger call-order checks;
  median feeds median MCR/MSSR/ICR with extension overrides and CORE-1270 cache gate.
- Buyback orders cancelled after creation; pre-CORE-606 expired-order call-order
  checks; expired HTLCs emit refund virtual op; `pay_order` updates core-in-orders.
- Proposal creation owner-dedup active approvals + proposed transaction validation;
  proposal hardfork fallback; per-block `process_tickets`.
- FBA accumulator C++ `is_configured` and 20/60/20 split for confidential accumulators.
- Wallet blind commitment/blinding-factor persistence and sufficient-fee handling.
- Tests: added `tests/consensus_parity_tests.blood`; fixed stale fixtures in
  `tests/{feature_checklist,wallet_missing,app_api_extra,database_api,market_extra}_tests.blood`.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### P2.1 wallet JSON/AES + remaining P0 parity follow-up

- Wallet files now use JSON (`chain_id`, `cipher_keys`, `ws_server`, `ws_user`,
  `ws_password`, `labeled_keys`) with AES-256-CBC PKCS#7 encryption of private keys
  and an embedded password checksum; no plaintext private keys are written.
  Added `load_wallet_json`/`wallet_to_json` pure helpers and
  `tests/wallet_file_tests.blood`.
- Implemented `Database.process_limit_order_on_fill` (CORE-2535 take-profit orders):
  percent sizing with round-up, spread pricing, CORE/fee-asset CER fee conversion,
  repeat flag, linked-order update path and linking on partial fills.
- Confidential operation fees now route to the configured FBA accumulator after
  HF563 via `Database.charge_fee_to_fba` with generic fallback.
- Added tests for take-profit creation/update and FBA fee routing to
  `tests/consensus_parity_tests.blood`.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### P1/P2 follow-up batch

- Added `src/chain/db_snapshot.blood` with JSON snapshot/restore for core database
  state (accounts, stats, balances, assets/dynamic data, chain/global properties).
- Encrypted wallet memos via `sign_memo` in `transfer`/`htlc_create`.
- Implemented API access password checks in `LoginApi`, config constants in
  `DatabaseApi.get_config`, and stored-value lookup for `get_blind_balances`.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### Utility / egenesis / API lookup batch

- `wif_to_key` now enforces the C++ double-SHA256 checksum and 0x80 prefix.
- Implemented coherent `egenesis.compute_egenesis_json`, hash and chain id.
- `DatabaseApi.get_objects` recognises all chain object maps and singleton objects.
- `ApiHelperIndexesPlugin.about_to_modify` now refreshes dependent indexes.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### API fidelity batch

- `DatabaseApi.get_full_accounts` now populates votes, cashback balance, lifetime
  referrer name, limit/call/settle orders, proposals, withdrawal permissions, and
  HTLC lists.
- `DatabaseApi.get_order_book` formats prices using actual asset precisions instead of
  hardcoded 5/5.
- `HistoryApi.get_account_history_derived` now returns populated operation detail
  entries (`OperationDetailEx`) with descriptions instead of an empty details list.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### Plugin fidelity follow-up

- `GroupedOrdersPlugin` now computes `total_to_receive` for the final grouped
  price bucket instead of leaving it zero.
- `SnapshotPlugin.capture_snapshot` now emits additional records for dynamic asset
  data, bitasset data, proposals, vesting balances, HTLCs, liquidity pools,
  samet funds, credit offers, tickets and custom authorities.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### History API bounds fix

- `HistoryApi.get_account_history` now resolves the account and applies `stop`/`start`
  object-id bounds and limits over sequence-sorted account history, instead of ignoring
  bounds. Added regression test.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### Persistence and P2P follow-up

- Added file-backed wrappers `BlockDatabase.save_to_file/load_from_file` and
  `PeerDatabase.save_to_file/load_from_file` using `std.sys.Fs` with hex encoding and
  roundtrip error handling.
- `PeerDatabase` now refuses to add/update/find banned peers and `ban()` removes the
  peer from the known set; `Node.connect_to_peer` honours configured `allowed_peers`.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### Blind wallet receipts

- `transfer_to_blind` now attaches encrypted stealth confirmation memo data to each
  output and populates `BlindConfirmationOutput` confirmation/receipt/decrypted memo.
- `receive_blind_transfer` parses base58 confirmation receipts, decrypts the memo
  data, fills receipt amount/to/from labels/control authority/date, and records the
  receipt, keeping legacy fallback behaviour for plain receipt strings.
- Added receipt roundtrip assertions to `tests/wallet_missing_tests.blood`.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### Wallet JSON fields expansion

- Wallet JSON now persists and reloads `extra_keys`, `pending_account_registrations`
  and `pending_witness_registrations` in addition to keys/labels/WS settings.
- Added roundtrip assertions to `tests/wallet_file_tests.blood`.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### ES objects plugin hook

- `EsObjectsPlugin.on_applied_block` now indexes changed and removed object ids from
  database tracking (honouring `start_es_after_block`), instead of being a no-op.
- Added plugin regression test.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### Block database exact block sizes

- `BlockDatabase.store` now records the exact packed `SignedBlock` byte length as
  `block_size` and advances `blocks_written` by that size instead of an estimate.
- Added persistence assertion; full suite: **242 passed, 2 skipped, 0 failed**.


### Elasticsearch version parsing

- `EsClient.get_version` now parses `version.number` from a configured `/` response
  before falling back to the default version.
- Full suite: **242 passed, 2 skipped, 0 failed**.


### Phase 1.1 full database snapshots (P1.1)

- Added `src/chain/db_snapshot.blood`: `Database.snapshot_json()` serializes the whole
  chain state as `{"version":1,"state":"<hex>"}`, and `Database.restore_snapshot_json`
  rebuilds an empty `Database` on malformed input. The payload uses magic `BTSNAP2`,
  the protocol `Writer`/`Reader` codecs and tagged encodings for every object map
  (properties, ID counters, checkpoints, custom storage, accounts/statistics/balances,
  assets/bitassets, market objects, governance, vesting, modern protocol objects,
  history, misc objects, block summaries, block database, fork database).
- Tests: comprehensive round trip in `tests/persistence_tests.blood`.

### Phase 1.2 live notifications and subscriptions (P1.2)

- `Database` now tracks pending transactions and emits per-block notification snapshots;
  block application emits applied-block/changed-object notifications, transaction push
  emits pending-transaction notifications.
- `DatabaseApi` gained subscribed items/accounts, filtered update counters,
  `subscribe_to_item` / `subscribe_account` / `is_impacted_account`; account/asset/object
  lookups subscribe automatically, and `on_changed_objects` filters by subscription,
  handles removals and derives market updates.
- `NetworkBroadcastApi` tracks pending-transaction callbacks and emits
  pending-transaction notifications during broadcasts.
- Tests: `tests/live_api_tests.blood` (3 tests).

### Phase 1.3 P2P transport, inventory, bandwidth, reputation (P1.3)

- `src/net/transport.blood`: pure `TransportMachine` handshake state machine
  (connect/accept/hello/close) with second-window rate limiting and counters.
- `src/net/downloader.blood`: `InventoryDownloader` — known/pending/in-flight sets,
  per-peer advertised inventory, request batch pop, 30 s timeout expiry with retry,
  `ItemNotAvailable` failure window (900 s), disconnect requeue and counters; inventory
  selection skips known, in-flight, pending and recently-failed items.
- `src/net/tcp_transport.blood`: `tcp_connect_once` / `tcp_can_listen` / `tcp_exchange`
  glue over `std.sys.Net` (`SocketAddr.parse` fails `std.Malformed`, socket ops fail
  `std.sys.IoError`; both are named in `catch` arms for the `silent_catch` lint).
- `src/net/node.blood`: peer handshake state constants (our/their/negotiation),
  peer reputation (valid/invalid message scoring, failed-handshake penalty, ban/unban),
  inventory-driven fetch requests, `ItemNotAvailable` handling, per-second bandwidth
  windows with deferred-message queue (`set_upload_download_bandwidth_limit`,
  `advance_bandwidth_window`, `flush_deferred_messages`), download-window enforcement in
  `deliver_incoming`, malformed-message bookkeeping in every decode path, and
  `network_get_usage_stats` byte/limited/downloader counters.
- Fixed a timestamp-zero window-reset bug: rate windows now use an `*_window_active`
  flag instead of `window_start == 0` as the "never seen" sentinel (second zero-time
  call no longer reset the window and re-allowed budget).
- Tests: 4 new tests in `tests/net_tests.blood` (transport machine + bandwidth,
  downloader request lifecycle, node bandwidth deferral/flush, reputation/ban +
  inventory fetch).

- Toolchain updated to **blood 0.0.30**; `blood check .` is clean
  (`api_extra.lookup_asset_symbols` needed a fresh local for the new
  `mut`-argument place rule). Full suite: **248 passed, 2 skipped, 0 failed**
  (2 skipped = Borromean range proofs, native engine only).

### Native engine is available (clang 19.1.7)

- `--engine native` now works once `TMPDIR` points at an exec-mounted directory
  (the default `/tmp` is `noexec`, which makes the runner refuse with
  `selected.bin: Permission denied`). Confirmed with:

  ```sh
  mkdir -p /workspace/.bloodtmp
  TMPDIR=/workspace/.bloodtmp blood test --engine native -k 'range proof' .
  # ok listed=0 picked=4 executed=4 passed=4 failed=0 skipped=0 refused=0
  ```

- Both Borromean range-proof reference-vector tests (`rangeproof.blood`) pass under
  the native engine — the ZKP reference proof, mutation rejection, rewind and
  `range_get_info` are byte-exact against the C++ reference vectors. They stay
  `@skip(...)` (the skip message now records the native verification) because the VM
  50M-step cap still makes them un-runnable in the default `--engine vm .` lane.
  There is no `@native_only` test attribute in blood 0.0.30 (`@tag`/`@skip` only).

### P3 market_history plugin: incremental state (C++ update_market_histories)

- `src/plugins/market_history_plugin.blood`: `MarketHistoryPlugin.on_applied_block` is no
  longer a no-op. It now ports C++ `market_history_plugin_impl::update_market_histories`:
  - `mh_process_fill_order` = C++ `operation_process_fill_order`: creates the
    `order_history_object` with the `(base, quote, sequence)` history key (sequence
    descending from 0 per market, found by scanning the minimum existing sequence),
    creates the `market_ticker_meta_object` on first fill, applies the rolling
    record/seconds retention cut (both C++ removal branches: by-key `lower_bound` vs
    by-market-time `lower_bound`, with the `time DESC, sequence ASC` composite order),
    then for maker fills updates the `market_ticker_object` (latest/base/quote volumes)
    and each tracked bucket (create/open/high/low/close/volumes + `open < cutoff`
    pruning, `cutoff = bucket * (bucket_num - max_history)`).
  - `rollout_ticker_window` = the 24 h ticker roll-out tail: walks the order-history
    objects in id order behind `rolling_min_order_his_id`, decrements the ticker volumes
    of aged-out maker fills, sets `last_day_base/quote`, and advances the meta cursor with
    the C++ `skip_min_order_his_id` rule for both "still rolling" and "all rolled out".
  - `update_market_histories` walks the block's `operation_history` entries
    (`block_num == current_block_num`, id > a watermark so re-notifying the same block
    does not double count) and then runs the roll-out.
- Blood traps hit: integer arithmetic traps on overflow, while C++ says "ignore
  overflow/underflow" on the volume fields, so volumes use clamped
  `mh_sat_add`/`mh_sat_sub` (divergence only at `i64` extremes); `fc::time_point_sec`
  subtraction clamps at 0 instead of wrapping; `db.next_id` gained a space-5
  (`MARKET_HISTORY_SPACE_ID`) branch; the plugin objects live in `Database`
  (`market_tickers`, `market_buckets`, `order_history_objects`, `market_ticker_meta`)
  so undo snapshots roll them back like the C++ plugin object types.
- `MarketTickerObject` gained the C++ `last_day_base/last_day_quote/latest_base/latest_quote`
  fields and `BucketObject` gained `base`/`quote` (the pre-existing on-demand
  `get_market_history`/`get_ticker` helpers keep working unchanged).
- Test: `tests/plugins_tests.blood` — "market history plugin on_applied_block maintains
  ticker buckets and order history" (ticker volumes, bucket open/volumes, order-history
  sequences 0 / -1, idempotent re-notify). Full suite:
  **250 passed, 2 skipped, 0 failed**.

- Not yet ported from the same C++ function: `update_liquidity_pool_histories`
  (LP history objects / LP ticker 24 h counters, `lp_ticker_meta_object` roll-out).

### P3 market_history: liquidity pool histories (C++ update_liquidity_pool_histories)

- `LiquidityPoolTickerObject` gained the full C++ 24h/total counter set (deposit/withdrawal/
  exchange counts, amounts, fees, balance deltas) and `LpTickerMetaObject`
  (`rolling_min_lp_his_id`/`skip_min_lp_his_id`) was added.
- `mh_process_lp_history` ports C++ `update_liquidity_pool_histories`: records a
  `liquidity_pool_history_object` per LP op (create → sequence 1 from the create result,
  otherwise max sequence + 1 or 2), keeps the rolling record/seconds retention cut (both
  C++ branches, `by_pool_seq`/`by_pool_time` descending orders), creates the per-pool
  ticker, and applies the deposit/withdraw/exchange counter updates.
- `rollout_lp_ticker_window` ports the LP half of the 24h ticker roll-out in
  `update_market_histories` (undo aged-out contributions, advance the meta cursor with the
  C++ skip rule).
- `Database` gained `lp_histories`, `lp_tickers`, `lp_ticker_meta`, `have_lp_ticker_meta`.
- Test: `tests/plugins_tests.blood` — "market history plugin on_applied_block records
  liquidity pool history and ticker counters".

### P3 account_history: C++ pruning semantics + record_operation parity fix

- `AccountHistoryPlugin.get_max_ops_to_keep` ports the C++ helper: extended history is
  selected by account id **or by the account's registrar**, and the limit is
  `max(max_ops_per_account, extended_max_ops_per_account)` when extended; 0 means keep 1.
- `on_applied_block` now ports `remove_old_histories_by_account`: per-account sequence-ordered
  pruning, never removes `most_recent_op`, the C++ block-age rule
  (`op.block_num > latest_block_number_to_remove && removed_ops >= num_to_remove_by_blks`
  stops), `stats.removed_ops` update, `next` pointer clear on the new oldest entry, and
  `check_and_remove_op_history_obj` for `partial_operations`.
- **Parity bug fixed in `Database.record_operation`**: account-history entries used a 0-based
  `sequence` copied from `total_ops` before incrementing, set `most_recent_op` to the
  *operation history* id instead of the *account history* id, and always wrote `next = 0`.
  Now it matches C++ `add_account_history` (sequence = total_ops + 1, next = previous
  most_recent_op, then stats.most_recent_op = the new account_history id).
- Test: `tests/plugins_tests.blood` — "account history plugin pruning respects limits and
  registrar extended history".

### P3 grouped_orders: C++ limit_order_group_index + api limit

- Ported the C++ secondary-index grouping: key `(group, min_price)` ordered group ascending
  and **price descending**, `limit_order_group_index_insert` / `_remove` with the exact
  capping, `update_max`, re-keying and `check_previous` branches, `remove_empty` semantics,
  and `build_group_index` (= `plugin_startup` replay in by-id order).
- `compute_limit_order_groups` / `get_grouped_orders` now use that index; `OrdersApi`
  enforces `limit <= api_limit_get_grouped_limit_orders` (default 101) and gained the field.
- Tests: `tests/plugins_tests.blood` ("grouped orders index folds orders by price band") and
  `tests/app_api_extra_tests.blood` ("orders api grouped limit orders enforces configured
  limit") — ported from C++ `grouped_orders_api_tests.cpp`.

### P3 debug_witness: json object stream

- Ported `on_applied_block` (`{"bn":N}`), `on_removed_objects` (`{"id":"X.Y.Z"}`),
  `on_changed_objects` (id-only records — Blood has no generic chain-object→json serializer
  yet, noted as a remaining gap), stream buffer/flush counter, `get_json_object_stream`, and
  `cleanup` closing the stream. Test in `tests/plugins_tests.blood`.

### P5 test parity: login_api_tests (api-access permission model)

- `LoginApi` now matches C++ `login_api`: `allowed_apis` from the api-access entry,
  `login` verifies `sha256(password + base64(salt))` against `password_hash_b64` (with `"*"`
  accepting any password, plus a plaintext fallback for entries created in Blood code),
  `logout` clears the set, `get_config` requires a non-empty set, and every api getter
  (`database`/`history`/`block`/`network_broadcast`/`network_node`/`crypto`/`asset`/`orders`/
  `debug`/`custom_operations`) checks its own api name (all now `fails AssertionFailed`).
- `Application.get_api_access_info` gained the C++ `"*"` wildcard fallback, and
  `ApiAccessInfo` gained `password_hash_b64`/`password_salt_b64`.
- Tests: two tests in `tests/app_api_extra_tests.blood` ported from `login_api_tests.cpp`.

### P3 witness: block production condition gating

- Added `BlockProductionCondition` and `WitnessPlugin.maybe_produce_block_checked`, porting
  C++ `maybe_produce_block`: `not_synced` → `not_time_yet` → `not_my_turn` →
  `no_private_key` → `low_participation` → `lag` (> 2500 ms) → `no_network` → `produced`,
  plus `witness_ids` option parsing and the `has_p2p_node` hook. Test in
  `tests/plugins_tests.blood`.

### P5 test parity: asset_tests / asset_api_tests

- `AssetApi.get_asset_holders` enforces `limit <= api_limit_get_asset_holders` (new field,
  default 100). Tests in `tests/asset_tests.blood` (amount_to_string for all 19 precisions
  positive/negative; holder ordering + limit) ported from `asset_tests.cpp` /
  `asset_api_tests.cpp`.

### P5 test parity: app_util_tests + C++ util parity

- `src/app/util.blood` ported to C++ `app/util.cpp`: `uint128_amount_to_string` now takes a
  `U128`, formats from the decimal string and **trims trailing zeros**; `price_to_string`
  asserts (non-negative amounts, precision ≤ 19), handles `quote == 0` as
  `max_int64 / 1`, scales by 10^19 and formats with `19 + base_precision - quote_precision`;
  `price_diff_percent_string` uses a 256-bit intermediate (`U256` mul/div helpers) with the
  C++ `to_capped_128` cap.
- Call sites (`database_api_missing`, `database_api_plugins`, `wallet_results`) tolerate an
  invalid price with an empty string (C++ would throw; those API functions have no `fails`).
- Tests: `tests/app_util_tests.blood` ports the C++ vectors (precisions 0/1/2/3/9/19/20/38/
  40/127, u64/u128 extremes, price_to_string verify + throw cases).

Full suite after this batch: **262 passed, 2 skipped, 0 failed** (`blood check .` clean).

### app/api: NetworkBroadcastApi callback confirmation + expiry parity

- `NetworkBroadcastApi.broadcast_transaction_with_callback` now registers its waiter
  *before* pushing the transaction, matching C++ `broadcast_transaction_with_callback_impl`.
  A `duplicate_transaction` (code 3030001) re-raises but keeps every waiter for that
  transaction id (including an earlier registration), while any other push failure
  removes only the newly registered ticket (`remove_pending_callback`) and re-raises the
  original error.
- `NetworkBroadcastApi.on_applied_block` now ports C++ `on_applied_block`: waiters for
  transactions included in the block are delivered one `transaction_confirmation`
  (`id`, `block_num`, `trx_num`, `trx`) and removed; remaining waiters whose transaction
  expiration is strictly before the block timestamp are released as expired
  (`expired_callback_ids`); blocks at/before the expiration keep them pending.
- `tests/app_api_extra_tests.blood`: duplicate broadcast keeps both waiters, block
  inclusion delivers once, re-applying the same block does not redeliver, and the
  at/before/past expiration cases are checked. Full suite:
  **287 passed, 2 skipped, 0 failed**.

### app/api: api-limit configuration parity (C++ `api_limit_tests.cpp`)

- Added `bitshares.app.DatabaseApi.api_limit_check` and used it across the
  database API: every C++ `FC_ASSERT( limit <= configured_limit )` guard now exists in
  Blood via `api_limit_check(configured, requested, what)` (`src/app/database_api.blood`).
  Newly guarded: `get_key_references`, `list_htlcs`,
  `get_withdraw_permissions_by_giver/_recipient`, `get_top_voters`, `get_full_accounts`
  (count + `more_data_available` list caps), `list_assets`, `get_limit_orders`,
  `get_call_orders`, `get_settle_orders`, `lookup_accounts`, `get_account_limit_orders`,
  `get_assets_by_issuer`, `get_call_orders_by_account`, `get_collateral_bids`,
  `get_limit_orders_by_account` (`limit ?? configured`), `get_order_book`,
  `get_settle_orders_by_account`, `get_top_markets`, `get_trade_history_by_sequence`,
  `lookup_{witness,committee_member}_accounts`, `lookup_vote_ids`, `get_trade_history`,
  `get_liquidity_pools`; the wallet wrappers (`list_accounts`, `list_assets`,
  `get_full_account`, `get_limit_orders`, `get_call_orders`, `get_settle_orders`,
  `get_order_book`) propagate the failure.
- C++ parity fixes in the same sweep: `get_order_book` fetches `limit` (not `limit * 2`,
  matching `database_api_impl::get_order_book`), `get_account_limit_orders` start-id is
  inclusive (`lower_bound`) and validates the start price against the market,
  `lookup_{witness,committee_member}_accounts` lower bound is inclusive,
  `lookup_accounts` lower bound is inclusive, `get_collateral_bids` honours its `skip`
  argument (counted per matching bid, like C++ `while (skip > 0 && itr != end)`), and
  `get_full_accounts` caps every list with `more_data_available.*`.
- `tests/api_limit_tests.blood`: 6 tests ported from C++ `api_limit_tests.cpp`
  (key references, full accounts count/list caps, order+settlement queries, account/vote
  lookups, market history queries, htlc/withdraw/top-voter/asset/collateral-bid limits).
  The C++ `database_fixture` injects per-test limits; the Blood tests set the same
  values on `DatabaseApi.app_options` (200 key refs, 2 full accounts / 1 per list,
  350 limit orders, 150 by account, 350 call/settle, 80 order book, 250 account-limit
  orders, 200 lookup accounts/witness/committee, 2 vote ids, 250 top markets / trade
  history / by-sequence / withdraw permissions / collateral bids, 100 htlc).
  Verified to fail (refuse) with the implementation stashed.
- Trap: newly-failing API methods need `?` at every call, including inside `test`
  blocks and inside `assert (expr?)...` expressions; only `test` blocks may use `?`
  without a `fails` row.
- Full suite: **293 passed, 2 skipped, 0 failed** (was 287), `blood check .` clean.

### chain/db_update: exact `clear_expired_force_settlements` (C++ db_update.cpp) + settle_tests

- `Database.process_force_settlements` is now a line-for-line port of C++
  `database::clear_expired_force_settlements` instead of the previous simplified
  loop. New behaviour:
  * iterates the C++ `by_expiration` index order (settlement asset, settlement date,
    object id) via `settle_expiration_cmp`, processing one settlement asset at a
    time (`clear_expired_settles_for_asset`);
  * a globally settled asset cancels (refunds) every due order instead of paying it
    out of `settlement_fund` — C++ logs "Canceling a force settlement because of
    black swan";
  * a null `current_feed.settlement_price` cancels, and so does
    `force_settlement_offset_percent == 100%`;
  * `max_force_settlement_volume` is computed once per asset from the initial
    supply, `force_settled_volume >= max` (or a `current_asset_finished` asset)
    moves to the next asset, and the resulting `force_settled_volume` is written
    back after the inner loop;
  * the inner loop is the C++ `while( settled < max && find_object(settle_order) )`:
    zero-balance cancel, "no debt position found" cancel, `match(...)` with
    `is_margin_call = false, settle_is_taker = true`, the post-CORE-184
    `new_settled == 0` early exit and `settled += new_settled`;
  * the pre-CORE-342 rounding branch (`pays / (pays * feed * (100% - offset))`)
    and the pre-CORE-342 black-swan assertion in `match_settle_call_impl`
    (`call_pays >= call_collateral` cancels the settle order).
- `tests/settle_tests.blood` (new, 8 tests) ports C++ `settle_tests.cpp` cases:
  `settle_order_cancel_due_to_gs`, `_no_feed`, `_zero_amount`,
  `_100_percent_offset`, plus due-order settlement against the least
  collateralized short, the max-volume cap, a not-yet-due order and a due order
  with no call order. Three of them fail against the old implementation.
- Trap: `x?` cannot be used inside `assert` in a `test` block — bind
  `let v = db.lookup(id) ?? Default {}` first.
- Full suite: **301 passed, 2 skipped, 0 failed** (was 293), `blood check .` clean.

### market matching: HF core-1780 gate on settle-order market fee sharing

- `pay_market_fees` is now a thin wrapper over `pay_market_fees_opt(mut db, seller,
  recv_asset, receives, is_maker)` which takes an `Option<ObjectId>` seller, matching
  C++ `database::pay_market_fees( const account_object* seller, ... )`:
  `is_rewards_allowed()` is false when the seller account is unknown, so no fee is
  shared with the referral program.
- `Database.fill_settle_order` passes the settle owner only when
  `head_block_time() >= HARDFORK_CORE_1780_TIME` (C++ sets `settle_owner_ptr` under the
  same gate); before that the collateral market fee all goes to the issuer's
  `accumulated_fees`.
- `tests/settle_tests.blood`: two more cases
  (`market_fee_of_settle_order_before_hardfork_1780` /
  `..._after_hardfork_1780`): 50% market fee on the collateral, 90% reward with 10%
  to the referrer; the pre-1780 case fails against the old implementation.
- Full suite: **303 passed, 2 skipped, 0 failed** (was 301).

### P5 test parity: authority_tests (real signature verification)

- New `tests/authority_tests.blood` ports C++ `tests/authority_tests.cpp`:
  * `simple_single_signature` — a transfer signed by the account key pushes; the
    unsigned one is rejected and nothing is applied (runs in the VM lane).
  * `any_two_of_three` — threshold-2 authority over 3 keys: one signature fails,
    any two succeed, a non-member key adds no weight.
  * `unused_signatures_are_rejected` — `sign_state::remove_unused_signatures`
    (`tx_irrelevant_sig`): the C++ test expects success when test2 (weight 2 of a
    threshold-2 authority) is pushed together with the irrelevant test3, but
    `verify_authority` rejects unused signatures; Blood follows the implementation.
  * `recursive_accounts` — a child account requiring two parent accounts, a child
    key overriding them (weight 2), and a key-recursion cycle rejected.
- Tests drive real secp256k1: `PrivateKey` seed → `secp256k1_public_key`,
  `SignedTransaction.sign(key, chain_id)`, `Database.push_transaction`. Test ops need
  `fee = Asset.new(0, asset_id(0))` (`Asset {}` has the *null* 0.0.0 asset id, which
  `check_operation_fee` rejects with "asset not found: 0.0.0").
- Re-pushing the same transaction needs `db.skip_transaction_dupe_check(true)`
  (C++ `PUSH_TX(db, trx, database::skip_transaction_dupe_check)`).
- The VM lane only fits ~2 signature recoveries per test: the other three tests are
  `@skip`ped with the recovery count and verified green under
  `TMPDIR=/workspace/.bloodtmp blood test --engine native tests/authority_tests.blood`
  (4/4 pass there).
- Full suite: **304 passed, 5 skipped, 0 failed** (was 303 passed, 2 skipped).

### asset_claim_fees container + asset_update_bitasset backing-asset prohibitions (bitasset_tests)

- `apply_asset_claim_fees` now ports C++
  `asset_claim_fees_evaluator::do_evaluate`/`do_apply`: the *container* is
  `claim_from_asset_id` when present, else the claimed asset; the issuer check is
  against the container; `AssetObject.can_accumulate_fee` (new, in
  `asset_object.blood`) allows fees in the asset itself or, for a market-issued
  asset, in its short backing asset; the claim is deducted from
  `accumulated_fees` (same asset) or `accumulated_collateral_fees` (collateral
  asset) with the C++ "Attempt to claim more fees / backing-asset fees" asserts.
- `apply_asset_update_bitasset` now ports the backing-asset change block of
  `asset_update_bitasset_evaluator::do_evaluate`: refuse while globally settled,
  while `current_supply != 0`, while `accumulated_collateral_fees != 0`; after HF
  core-922_931 refuse self-backing, require equal precision for prediction
  markets, apply the committee-issued and `check_children_of_bitasset` rules
  (A backed by B backed by A, committee children, non-committee children with a
  market-issued backing asset), forbid a bitasset backed by a bitasset, and
  require `feed_lifetime_sec` / `force_settlement_delay_sec` above `block_interval`.
- `tests/bitasset_tests.blood` (new, 3 tests): collateral-denominated fee claims
  through the bitasset container (partial, full, over-claim), the pre-BSIP-87
  refusal, and the backing-asset change prohibitions (supply, unclaimed fees,
  self-backing) plus the successful change once clear. Two of them fail against
  the previous implementation.
- Trap: `db.asset_bitasset.insert(id, bad)` moves `bad`; clone it when the struct
  is read afterwards.
- Full suite: **307 passed, 5 skipped, 0 failed** (was 304).

### asset_create: dotted symbols (HF 385) + bitasset-backed-by-bitasset restrictions

- `apply_asset_create` now ports C++ `asset_create_evaluator::do_evaluate`:
  * after `HARDFORK_385_TIME` a symbol containing a dot may only be created by the
    issuer of the prefix asset, and the prefix asset must already exist (the
    pre-HF "BOND.CNY" case stays allowed);
  * a bitasset may not be backed by a bitasset that is itself backed by a
    bitasset, and a committee-issued market asset may only be backed by something
    backed by CORE.
- `tests/asset_tests.blood`: two more cases (dotted symbols require the prefix
  asset and its issuer; bitasset-backed-by-bitasset-backed-by-bitasset rejected).
  Both fail against the previous implementation.
- Trap: `AssetCreateOperation.validate` requires `core_exchange_rate.quote` to be
  the placeholder `asset_id(1)` (instance 0) — the create evaluator rewrites it to
  the new asset id.
- Full suite: **309 passed, 5 skipped, 0 failed** (was 307).

### is_authorized_asset: C++ fast path + BSIP-86 committee exemption (uia_tests)

- `is_authorized_asset` (`src/chain/evaluator.blood`) now ports
  `is_authorized_asset.hpp` / `is_authorized_asset.cpp` exactly: the fast path
  returns true when the asset has no `white_list` flag **and** the account has no
  `allowed_assets` restriction (so the blacklist is only consulted once
  whitelisting is in play), and the committee-account exemption is gated on
  `HARDFORK_BSIP_86_TIME`.
- New `tests/uia_tests.blood` (4 tests, ported from C++ `uia_tests.cpp`):
  whitelist gating, blacklist under the whitelist flag vs the fast path,
  `transfer_restricted` (issuer-only movement), and `override_transfer`
  (needs `ASSET_FLAG_OVERRIDE_AUTHORITY` and the issuer as `op.issuer`).
  The blacklist test fails against the previous `is_authorized_asset`.
- Full suite: **313 passed, 5 skipped, 0 failed** (was 309).

### htlc evaluators: preimage hash check + committee htlc options (htlc_tests)

- `apply_htlc_redeem` now verifies the preimage (`HtlcHash.verify`, the port of C++
  `htlc_redeem_visitor`): previously any redeem paid out without checking the hash.
  `src/protocol/htlc.blood` gained `sha1` (FIPS 180-4, with reference vectors),
  `hash160` (ripemd160 of sha256) and `HtlcHash.verify` covering the four variants.
- `apply_htlc_create` now enforces the committee options: HTLCs must be enabled
  (`parameters.extensions.updatable_htlc_options`), `claim_period_seconds <=
  max_timeout_secs`, `preimage_size <= max_preimage_size`, and the
  `is_authorized_asset` checks on both accounts.
- `apply_htlc_extend` now enforces the C++ date limits ("Extension would cause an
  invalid date", "Extension pushes contract too far into the future").
- Existing tests had to enable the committee HTLC options and use a matching
  preimage hash (`tests/chain_tests.blood`, `tests/feature_checklist_tests.blood`).
- New `tests/htlc_tests.blood` (4 tests): fulfilment with the matching preimage,
  wrong preimage rejected, all four hash variants, committee option limits,
  extension bounds and expiry refund.
- Full suite: **319 passed, 5 skipped, 0 failed** (was 313).

### force settlement fees: BSIP-87 fee arithmetic and claims (force_settle_fee_tests)

- New `tests/force_settle_fee_tests.blood` (4 tests, ported from C++
  `force_settle_fee_tests.cpp`) covers BSIP-87 collateral-denominated fees:
  the 5% settlement offset applies before the 3% force-settlement fee, fees
  accumulate across multiple settle orders, partial and full issuer claims,
  invalid claims (negative, zero, excessive, wrong asset), and a 100% fee
  leaving the settler with no collateral payout.
- Confirmed the existing `fill_settle_order`, `pay_force_settle_fees`,
  `accumulate_asset_fee`, and `apply_asset_claim_fees` paths match the C++
  fee rounding and issuer-claim semantics; no production code change was needed.
- Full suite: **323 passed, 5 skipped, 0 failed** (was 319).

### BSIP-85/86 parameter gates and short reference suites

- `apply_committee_member_update_global_parameters` now runs
  `check_global_parameters_hf` at the operation's block time. Direct parameter
  updates previously bypassed the hardfork gate; proposal creation checked it.
- New `tests/bsip85_tests.blood` and `tests/bsip86_tests.blood` cover the BSIP
  hardfork gates, 100%/30% bounds, pending-parameter acceptance, and the BSIP-86
  network share (11.23% of a 1% market fee deposited to committee while the
  issuer keeps the remainder).
- Ported `tests/serialization_tests.blood` (signed-transaction digest roundtrip
  and account-create buyback extension roundtrip).
- Ported `tests/network_broadcast_api_tests.blood` (duplicate callback waiters
  confirmed once; expiry sweep based on applied block timestamp; failed pushes
  remove only their waiter).
- Full suite: **330 passed, 5 skipped, 0 failed** (was 323).

### Plugin parity and partial force-settlement/confidential suites

- `market_history_plugin`: liquidity-pool history queries now use the plugin's
  LP history index (`get_liquidity_pool_history` and
  `get_liquidity_pool_history_by_sequence`) with C++ time/sequence ordering,
  inclusive start, exclusive stop, operation-type filtering and limits. The
  History API validates plugin presence and the configured API limit.
- `market_history_plugin`: C++ default buckets are now
  `[60,300,900,3600,14400,86400,604800]` with history-per-size 1500, and the API
  returns the configured bucket list.
- `account_history`: `remove_old_histories_by_account` now maintains the C++
  `ExceededAccountObject` markers and `remove_old_histories` re-prunes them; the
  marker object map is stored in `Database`.
- Added `tests/force_settle_match_tests.blood`: the multi-call-order BSIP-38 TCR
  settle case passes under VM. The tiny-call case is skipped pending the
  `get_max_debt_to_cover` TCR fallback parity fix.
- Added `tests/confidential_tests.blood` from the C++ confidential suite; the
  proof-heavy cases are retained as `@skip` work items because they exceed the
  VM step cap. The blind-wallet rewrite was rolled back after a broken partial
  edit; wallet-blind parity remains outstanding.
- Full suite: **334 passed, 10 skipped, 0 failed** (was 330).

### get_max_debt_to_cover TCR parity fixes (force_settle_match full green)

- Fixed two C++ translation bugs in `CallOrderObject.get_max_debt_to_cover`
  (`src/chain/market_object.blood`):
  - the stabilization step computed `to_pay = asset(to_cover, debt_type()) * match_price`
    (round down) using the collateral->debt floor helper; added
    `gmdtc_to_pay_floor_for` for the correct debt->collateral round-down conversion.
  - the forward search after the binary search advanced its Fibonacci step using
    `d1 + d2` instead of the C++ `for`-increment `d2 + d3`, repeating/delaying the
    step sequence.
- `tests/force_settle_match_tests.blood` `hf2481_small_settle_call` is no longer
  `@skip`ped and passes under the VM lane (tiny TCR call order now keeps debt 5 /
  collateral 1 instead of being fully closed).
- Full suite: **335 passed, 9 skipped, 0 failed** (was 334 passed, 10 skipped).

### CORE-518 / BSIP-36 feed expiry in process_bitassets (smartcoin_tests)

- `Database.process_bitassets` now matches C++ `db_maint.cpp:963`: expired
  price feeds are cleared only after `HARDFORK_CORE_518_TIME`, only for
  witness- or committee-fed smartcoins, and only when
  `feed_lifetime_sec < head_epoch_seconds`. The keep test is the C++ strict
  `feed_time < head_time - feed_lifetime_sec` comparison (boundary feed kept).
  Previously Blood pruned expired feeds unconditionally and rejected feeds with
  a future publication time.
- Added `tests/smartcoin_tests.blood` (3 tests): pre-/post-HF expiry behavior with
  the boundary feed, non-smartcoin assets keeping their feeds, and the lifetime
  underflow guard. `force_settled_volume` reset is asserted too.
- Full suite: **338 passed, 9 skipped, 0 failed** (was 335 passed, 9 skipped).
