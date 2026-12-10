# Pair

**Source:** `contracts/pair/`

## Purpose

The constant product pool: holds both reserves, mints and burns its own LP token on the same address, and enforces the K invariant on every swap. Deployed only by the factory. It holds all protocol funds, so it is the highest risk crate in the repo.

## Gotchas & invariants

- **The pair never pulls tokens.** `deposit`, `swap` and `withdraw` derive amounts from balance minus reserve, so they assume the caller already transferred value in. Calling them without a preceding transfer in the same transaction either errors or lets someone else claim the funds. The router is the safe caller.
- **No pool function calls `require_auth`.** Access control is positional: whoever moved tokens in gets the result. Never add a pool function that pays out based on an argument alone.
- `initialize` requires `token_0 < token_1` (`InitializeTokenOrderInvalid`); the factory guarantees this through `Pair::new`.
- First deposit mints `MINIMUM_LIQUIDITY` (1000) LP shares to the pair itself, permanently. Total supply never returns to zero once seeded, which blocks the first depositor inflation attack. `withdraw` subtracts these locked shares from the pair's LP balance, so they are never burned.
- `swap` is optimistic: it sends the requested outputs first, then infers the inputs from the resulting balances. `to` may not be either pool token (`SwapInvalidTo`).
- The 0.3% fee is `ceil(amount_in * 3 / 1000)` (`CheckedCeilingDiv`), charged per input side, rounding in the pool's favor. The K check is `(balance_0 - fee_0) * (balance_1 - fee_1) >= reserve_0 * reserve_1`. `soroswap-library`'s `get_amount_out` mirrors this exact rounding; keep the two in step.
- `mint_fee` runs before every deposit and withdraw and makes two cross contract reads on the factory (`fees_enabled`, `fee_to`). When on, it mints one sixth of the growth in `sqrt(K)` since `k_last` to `fee_to`; when off it zeroes `k_last`. `swap` never collects the protocol fee.
- `get_reserves` returns only the two reserves. Its doc comment mentions a block timestamp, but there is no timestamp, price accumulator or TWAP in this contract.
- LP token decimals are hardcoded to 7, whatever the underlying tokens use.
- LP name and symbol are built in fixed stack buffers in `strings.rs` (100 bytes in `take_first_n_chars`, 35 in `concat`), from underlying symbols truncated to six characters. A longer LP suffix overflows `concat` and panics at `initialize`.
- `put_reserve_0` / `put_reserve_1` panic on a negative amount instead of returning an error.
- `UpdateOverflow` (118) is declared and named in a doc comment but never constructed. Do not tell integrators it is reachable.
- `DataKey` serializes as a bare `u32` through a manual `TryFromVal` impl, so the on chain instance keys are integers, not symbols. Reordering the enum moves existing pools' storage.
- LP balances are persistent storage, allowances temporary, total supply instance; LP balance TTL (120 days) is longer than the pool's instance TTL (30 days).
- Every `deposit`, `withdraw`, `swap` and `sync` emits a `sync` event through `update`.

## Contracts with other modules

- Reads the fee switch through `SoroswapFactoryClient` from `factory-interface`. A signature change there changes these calls without a compile error in the factory.
- Talks to underlying tokens through a client generated from the test token WASM (`contractimport!` of `../token/target/.../soroban_token_contract.wasm`, with a TODO to replace it with a generic token interface). `contracts/token` must be built first.
- The factory deploys this WASM by stored hash, and the router and library import its WASM to build clients. Changing a pool function signature breaks both.

## Testing

`make test` in `contracts/pair` builds `../token` first, then runs `cargo test`. Tests import the factory WASM from `../factory/target`, but the pair Makefile does not build the factory, so a stale factory build makes this suite test old factory behavior (and a clean checkout needs the factory built once first).
