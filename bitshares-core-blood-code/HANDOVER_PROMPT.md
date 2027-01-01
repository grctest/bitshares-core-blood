# Handover prompt — BitShares Core (C++) → Blood port

Paste everything below the line into a fresh session.

---

You are continuing a port of **BitShares Core** (C++) to the **Blood** programming language.
The port already compiles and its test suite is green; your job is to close the remaining
behaviour gaps, starting with consensus-critical market/settlement logic.

## Paths

| What | Where |
| --- | --- |
| Blood port (work here) | `/workspace/bitshares-core-blood/bitshares-core-blood-code` |
| C++ reference | `/workspace/bitshares-core-blood/bitshares-core-develop` |
| Blood language guide (read first) | `/workspace/bitshares-core-blood/blood-dev/skills/blood/SKILL.md` |
| Full task list | `/workspace/bitshares-core-blood/bitshares-core-blood-code/HANDOVER_TODO.md` |
| Session notes / conventions | `/workspace/bitshares-core-blood/bitshares-core-blood-code/PORTING_NOTES.md` |

## Toolchain

```sh
cd /workspace/bitshares-core-blood/bitshares-core-blood-code
export PATH="$HOME/.blood/bin:$PATH"      # blood 0.0.30, must be exported in every shell
blood check src/chain/db_market_matching.blood     # fast type check of one file
blood lint src/chain/db_market_matching.blood      # lint one file
blood test --engine vm tests/bsrm_tests.blood      # one test file
blood test --engine vm .                           # whole suite
```

Baseline right now: **250 passed, 2 skipped, 0 failed**. Keep it that way.
`blood` is v0.0.30; `blood --help` if you need a new subcommand.

## Hard constraints

- `clang` **is installed** (19.1.7) so `--engine native` runs, but it needs an exec-mounted
  `TMPDIR` (default `/tmp` is `noexec`):
  `mkdir -p /workspace/.bloodtmp && TMPDIR=/workspace/.bloodtmp blood test --engine native -k 'range proof' .`
  Both Borromean range-proof reference vectors are verified green there (they stay
  `@skip`ped because the default VM lane still hits the 50M step cap and blood has no
  native-only test attribute).
- The VM has a hard **50M step cap per test** that cannot be raised. Anything doing more than
  ~100 secp256k1 scalar mults (range proofs, big signature batches) is native-only — skip it
  and say why in the skip message.
- Do **not** delete tests to make the suite pass; skip them with a reason string.
- Keep consensus code (matching, settlement, hardfork gates, fees) exact against the C++
  source. When in doubt, port the C++ line for line, including rounding direction.
- One task per commit-sized change: implementation + test + `blood test --engine vm .` green
  + a note appended to `PORTING_NOTES.md`.

## Blood language traps (already paid for — do not rediscover)

- No `use` statements. Always write full paths: `bitshares.protocol.Price`.
- `let mut` does not exist; `let` locals are mutable.
- `catch` must be exhaustive — list every error type, or end with `_ => ?`.
- Any function that can fail needs `fails { ... }` listing the error types.
  Inside a `test "..."` block `?` is allowed without a `fails` row.
- Non-`Copy` values (structs, `Vec`, `Map`, `Database`) must be `.clone()`d before a move.
- Static functions: `Type.func(x)`. Methods: `x.func()`.
- `if a == Type {} {` is a parse error — bind `let null_x = Type {}` first.
- `mut` is written at the **call site**: `f(mut db)`.
- `@budget` is not allowed on `test`; `@skip("reason")` is (the reason string is required).
- `blood lint` flags `unwired_export` for public helpers nobody calls in production code —
  wire them up or make them `priv`.
- Error messages you will meet: `step_budget_exceeded`, `non_exhaustive_match`,
  `use_after_move`, `cannot_mutate_immutable_borrow`, `convention_mismatch`,
  `moved_read_param`, `unknown_field`, `no method .X`.
- `priv` is a keyword — name the parameter `privkey`.

## Layout

- `src/protocol/` — operation definitions, wire/`Reader`/`Writer` serialization, crypto
  (`secp256k1`, `aes`, `sha512`, `pedersen`, `rangeproof`, `memo`, `sign_state`), `words.blood`
  (50k word list, do not open it in an editor).
- `src/chain/` — `database.blood` (the `Database` object plus every object map),
  evaluators (`*_evaluator.blood`), market/settlement (`db_market_matching.blood`,
  `db_settled_debt.blood`, `db_update.blood`, `db_maint.blood`), hardforks
  (`hardfork.blood`, `hardfork_checks.blood`), block push/pop (`db_push_block.blood`).
- `src/app/` — `application.blood`, `api.blood`, database API plugins.
- `src/net/`, `src/plugins/`, `src/wallet/`, `src/programs/`, `src/db/`, `src/utilities/`.
- `tests/` — 26 test files, one per area. Run `ls tests/` before adding a new one.

## What is done (do not redo)

Protocol ops + wire serialization for the full op set, real crypto (AES, SHA-512, EDH memo
with a golden vector, Pedersen blinds, Borromean range proofs), hardfork gates wired into the
asset/governance/modern evaluators, fork/block push/pop with undo snapshots, settled-debt
matching (BSIP-74), secondary indexes, `limit_order_update` deferred fees (CORE-604 /
BSIP-85) with `tests/fee_tests.blood`, liquidity pool, credit offer/deal, ticket, HTLC,
custom authority CRUD, samet fund evaluators, and **P0.3 BSRM / black swan / force
settlement** (`tests/bsrm_tests.blood`): `check_for_blackswan`, `globally_settle_asset` /
`_impl`, `check_call_orders` (all flags), `match_force_settlements`,
`apply_force_settlement`, `check_settled_debt_order`, `revive_bitasset`, derived/capped
`update_bitasset_current_feed`, and feed-triggered revival.

**P0.2 evaluator audit is done** (`tests/p0_2_tests.blood`, 6 tests):
restriction predicate runtime + typed validation in
`src/protocol/restriction_predicate.blood` (exact reflected member indices, extension
attributes, variant assertions, container IN/NOT_IN/HAS_ALL/HAS_NONE, optional void),
`Local` `CustomAuthorityData`/`RejectedPredicateMap` and `custom_lookup` parameter in
`verify_authority_ops` / `SignedTransaction.verify_authority`, custom authority create/update
validation (`validate_restrictions`, counters, lifetimes, auth account checks), withdraw
permission claim/update/delete rules, vesting linear/CDD/instant policies + CDD
`deposit_lazy_vesting` start_claim fix, `asset_settle` global-fund and individual-pool
branches with market/collateral fees, `bid_collateral` cancel/update rules and `process_bids`
revival, and `samet_fund` audit (C++ has no interest accrual; already parity).

## Your next task — P0.4 is done; continue with P1

**P0.4 voting/maintenance is done** (`tests/voting_tests.blood`, 8 tests): vote tally
buffers with incremental CORE balance maintenance, PoB-adjusted stake, hf2103 vote decay,
delegation to opinion accounts, witness/committee histograms and vote_id tie-breaks,
witness/committee account authority rebuild (hf533 split + vote counter), worker votes
with hf607 against cutoff, worker pay types (refund/burn/vesting), budget witness/worker
pay, unused witness budget rollover, and account vote validation (hf143 existence,
hf607 against-worker). `process_maintenance` now advances the next maintenance time on
the C++ cadence and records `last_vote_tally_time`.

**P1 partial progress is done**:
- `BlockDatabase.save_to_bytes`/`load_from_bytes` (`tests/persistence_tests.blood`).
- `PeerDatabase.save_to_bytes`/`load_from_bytes` in `src/net/node.blood`.
- Change tracking on `Database` (`changed_objects`, `removed_objects`,
  `impacted_accounts`, `take_changed_objects`, `clear_changed_objects` populated from
  `record_operation`/results) and live `DatabaseApi` subscription/broadcast/block hooks
  (`broadcast_updates`, `broadcast_market_updates`, `on_changed_objects`,
  `on_applied_block`, `on_pending_transaction`) tested in `tests/live_api_tests.blood`.

Continue with the remaining P1 work from `HANDOVER_TODO.md`:

1. **P1.1 full database snapshot** `src/chain/db_snapshot.blood` with
   `snapshot_json`/`restore_snapshot_json` covering every object map (including all
   chain objects, properties, and protocol state).
2. **P1.2 remaining** live market/account subscription filtering and wiring into block
   application (`notify_applied_block`/`notify_changed_objects` production paths).
3. **P1.3 remaining** P2P transport state machine glue (`std.sys`), inventory/downloader,
   bandwidth limits and peer reputation.

### Remaining later phases (see `HANDOVER_TODO.md` for detail)

- **P1** persistence (`BlockDatabase.save_to_bytes`/`load_from_bytes`, a full
  `db_snapshot.blood`), live database API change tracking + subscriptions, real P2P
  transport (pure state machine + `std.sys` glue).
- **P2** C++ JSON wallet file format with `cipher_keys`/`checksum`/AES-256-CBC, blind wallet
  on top of `pedersen.blood`/`rangeproof.blood`, wallet operation parity.
- **P3/P4/P5** plugins, programs (`witness_node`, `cli_wallet`), egenesis, utilities edge
  cases, then the ~50 missing C++ test suites and golden wire/fee vectors.

## Definition of done for each task

1. Implementation in `src/...` using the C++ function names and semantics.
2. `blood check <file>` clean and `blood lint <file>` shows nothing new you introduced.
3. A test in `tests/<area>_tests.blood` that fails before your change and passes after.
4. `blood test --engine vm .` still green (never fewer passing tests than before).
5. `PORTING_NOTES.md` updated with what you changed and any trap you hit.

Report at the end: what you implemented, the test count before/after, and what you did not
verify (e.g. anything needing the native engine).
