# Router

**Source:** `contracts/router/`

## Purpose

The only contract end users and integrators should call. It wraps the pair's positional, unauthenticated primitives in a safe flow (authorize, check deadline, compute amounts, move tokens, call the pair) and re-exports the library math as `router_*` read functions so off chain callers can quote without a second contract.

## Gotchas & invariants

- **The router uses the published `soroswap-library` 0.3.0 from crates.io, not `contracts/library`.** It calls `soroswap_library::get_reserves`, a name the in repo crate (2.0.0) does not export. Editing `contracts/library` has no effect here until it is published and the pin in `Cargo.toml` is bumped.
- **Guard order in every state changing function:** `check_initialized`, `check_nonnegative_amount` on each amount, `extend_instance_ttl`, `to.require_auth()`, `ensure_deadline`. Keep it when adding a function; auth and deadline both come before any token movement.
- `ensure_deadline` rejects `ledger_timestamp >= deadline`, so a deadline equal to the current ledger time fails.
- The router never holds user funds: `add_liquidity`, `remove_liquidity` and swaps transfer from `to` straight to the pair, then call `deposit` / `withdraw` / `swap` on it.
- `add_liquidity` silently creates the pair when `pair_exists` is false, so the first provider pays for the deployment. On an empty pool it takes the desired amounts as is.
- `add_liquidity_amounts` has `assert!(amount_a_optimal <= amount_a_desired)`, which panics instead of returning a contract error.
- Multi hop: the `swap` helper sends each intermediate output to the *next* pair (computed with `pair_for`), only the last hop pays `to`. That is why only the first pair is funded up front.
- Neither swap function checks that the first pair exists (deliberate, saves a cross contract call). A missing pair fails inside the token transfer, not as `PairDoesNotExist`.
- The router does not check `path.len()` itself; it relies on the library's `get_amounts_out` / `get_amounts_in`.
- `remove_liquidity` does check `pair_exists`, then reorders the pair's `(amount_0, amount_1)` to the caller's token order before enforcing the minimums.
- `initialize` has no `require_auth`: the first caller sets the factory, and there is no setter afterwards.
- **Errors:** the contract returns `CombinedRouterError` 501 to 515. `SoroswapRouterError` (401 to 409) and `SoroswapLibraryError` (301 to 306) are mapped through `From` impls and never surface. Pair and factory errors bubble up unchanged from the sub-invocation.

## Contracts with other modules

- Imports `../factory/target/.../soroswap_factory.optimized.wasm` (optimized) and `../pair/target/.../soroswap_pair.wasm` (unoptimized) at compile time. The factory must be built *and* optimized before the router compiles; the Makefile builds `../token`, `../pair`, `../factory` first.
- Depends on pair semantics (no pull, positional accounting) and on the library's fee math matching the pair's K check.

## Testing

`make test` in `contracts/router`. Budget profiling: `cargo test budget -- --nocapture`, which runs `src/test/budget.rs` (the root README names the wrong path). `src/test/swap.rs` exists but its `mod` line in `src/test.rs` is commented out, so it never runs.
