# Magnus revm-37 Port Notes

This fork ports `Galxe/grevm` from the Galxe revm 29 fork onto **upstream revm 37 / alloy-evm 0.32 / Rust 1.93**, the same versions used by [magnus-foundation/magnus](https://github.com/Magnus-Foundation/magnus).

## Upstream

- Forked from: `Galxe/grevm@7c2aeb0c` (branch `main`, latest as of 2026-05-10)
- Working branch: `revm-37-port`

## What changed

| File | Change | Reason |
|--|--|--|
| `Cargo.toml` | All `revm-*` deps repointed from `Galxe/revm` git → upstream crates.io exact-pinned versions matching Magnus's lockfile | Resolves the build conflict between Galxe revm 29 and Magnus's revm 37 |
| `Cargo.toml` | `alloy-evm` repointed to upstream 0.32.0 | Same |
| `rust-toolchain.toml` | 1.88 → 1.93 | revm 37 requires rustc 1.91+ |
| `src/parallel_state.rs` | `DatabaseCommit::commit` signature: `HashMap<Address, Account>` → `AddressMap<Account>` | revm 37 changed the trait to use a typed-hasher map |
| `src/parallel_state.rs` | Removed `has_state_clear` field, `set_state_clear_flag`, dead `touch_create_pre_eip161`, removed pre-EIP-161 branch | revm 37 hard-codes EIP-161 (Spurious Dragon); the API to run pre-Dragon was removed upstream |
| `src/parallel_state.rs` | `CacheState::new(bool)` → `CacheState::new()` | Same — the state-clear flag was removed |
| `src/async_commit.rs` | Removed `lazy_reward` from `ResultAndState` destructure | Galxe-specific patch (`bfa048c6`); not in upstream revm |
| `src/async_commit.rs` | Removed coinbase `increment_balances` call (lazy reward post-pass) | Per Magnus port plan: deferred fee crediting moves to the Magnus adapter |
| `src/scheduler.rs` | Removed `cfg.lazy_reward = true` | Same — `lazy_reward` field doesn't exist on `CfgEnv` upstream |
| `src/test_utils/common/storage.rs` | `StorageBuilder.dict: HashMap<U256, U256>` → `StorageKeyMap<U256>` | revm 37's `PlainStorage = StorageKeyMap<StorageValue>` uses `FbBuildHasher<32>` |
| `src/test_utils/common/account.rs` | Added `account_id: None` to `AccountInfo` literals | New required field added in revm 30+ |
| `src/test_utils/common/execute.rs` | `Success { gas_used, gas_refunded }` → `Success { gas, .. }` with `gas.tx_gas_used()` / `gas.total_gas_spent()` | revm 32 introduced `ResultGas` struct grouping the gas fields |
| `src/test_utils/common/execute.rs` | `EthPrecompiles::default()` → `EthPrecompiles::new(spec)` | Default impl removed; spec must be passed |
| `src/test_utils/common/execute.rs` | Added `.map_err(|e| e.map_db_err(\|d\| d.into_external_error()))` to `transact_raw` | revm 37 wraps DB errors in `EvmDatabaseError` for BAL support |
| `src/test_utils/uniswap/contract.rs` | Added `account_id: None` to 3 `AccountInfo` literals | Same |
| `src/test_utils/erc20/erc20_contract.rs` | Added `account_id: None` to `AccountInfo` literal | Same |
| `benches/gigagas.rs` | Removed unused imports | Cleanup |

## Lazy reward — Option C (adapter-side deferral)

Upstream Galxe grevm uses a `cfg.lazy_reward = true` flag (Galxe-only patch
[`bfa048c6`](https://github.com/Galxe/revm/commit/bfa048c6)) to defer beneficiary
fee crediting to a final commit pass. This eliminates the coinbase-account
contention bottleneck for parallel execution.

Upstream revm 37 has no `lazy_reward` flag. Re-porting the Galxe patch onto
upstream revm 37 was rejected (would require a parallel revm fork to maintain).

**Replacement strategy (Option C):** The fee-deferral logic is moved to the
Magnus-side adapter. The adapter:

1. Routes parallel-batch txs through a sentinel beneficiary address (e.g.
   `0x0000…dead`) for the duration of grevm's parallel pass.
2. After the batch completes, sums fees from each tx receipt.
3. Applies a single `increment_balances` to the real beneficiary at commit time.

This preserves grevm's parallelism advantage (no coinbase contention during
parallel execution) without requiring a revm fork.

The adapter implementation lives in the
[Magnus-Foundation/magnus](https://github.com/Magnus-Foundation/magnus)
repository, not in this fork.

## What works

- ✅ Library compiles clean (`cargo check`)
- ✅ All targets compile (`cargo check --all-targets --features test-utils`)
- ✅ All upstream tests pass:
  - `tests/erc20.rs` — 4/4 pass
  - `tests/native_transfers.rs` — 9/9 pass
  - `tests/uniswap.rs` — 1/1 pass
  - **Total: 14/14 pass**
- ✅ Benchmark binary compiles

## What's different vs. upstream Galxe grevm

1. **Coinbase contention.** Without `lazy_reward`, txs in the same parallel
   batch will write to the beneficiary balance. This re-introduces a
   write-conflict on the beneficiary slot, reducing the parallelism benefit
   on workloads where many txs target the same beneficiary. The Magnus
   adapter's sentinel-beneficiary routing restores parallelism for Magnus's
   actual use case.
2. **Pre-EIP-161 path removed.** Was dead code upstream too — Spurious Dragon
   has been live on Ethereum mainnet for years. Removed entirely.

## Sync policy

- This fork is **vendor-only**. No automatic sync from `Galxe/grevm` upstream.
- Upstream bugfixes can be cherry-picked manually onto `revm-37-port`.
- If Galxe rebases their own `grevm` onto modern revm, re-evaluate whether to
  abandon this fork.
