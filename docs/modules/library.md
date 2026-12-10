# Library

**Source:** `contracts/library/`

## Purpose

The `soroswap-library` crate (also deployable as the `SoroswapLibrary` contract): token sorting, deterministic pair address, and constant product quote math. Because `pair_for` reproduces the factory's salt off chain, a change to the salt or sort order silently points every quote at the wrong address.

## Gotchas & invariants

- **This source is not what the router runs.** The router pins `soroswap-library = "0.3.0"` from crates.io and calls `get_reserves`, which this crate (2.0.0) does not export; it has `get_reserves_with_factory` and `get_reserves_with_pair`. Changes here reach the router only after `cargo publish` and a version bump there.
- **SDK skew:** soroban-sdk 22.x here, 20.2.0 in every other crate. This source will not compile as a path dependency of those crates without alignment.
- **`pair_for` must stay byte for byte identical to the factory:** sort, `sha256(token_0.to_xdr() || token_1.to_xdr())`, then `deployer().with_address(factory, salt).deployed_address()`, matching `Pair::salt` and `with_current_contract` in `contracts/factory/src/pair.rs`.
- `get_amount_out` charges `ceil(amount_in * 3 / 1000)`, the same rounding as the pair's swap fee; that match is what makes the pair's K check pass.
- `get_amount_in` is a ceiling division plus 1, rounding in the pool's favor, so `get_amount_out(get_amount_in(x))` does not return exactly `x`.
- `quote` has no fee; it is for liquidity ratios only.
- `get_amounts_out` / `get_amounts_in` require `path.len() >= 2` (`InvalidPath`).
- `get_reserves_with_pair` does not check that `pair` holds `token_a` and `token_b`; it only sorts them to order the result. An unrelated pair returns plausible garbage.
- The reserves client imports `./src/soroswap_pair.wasm`, a checked in copy. The Makefile overwrites it from `../pair/target` before building; a build that skips that step compiles against whatever copy was last committed.
- Tests import the *optimized* pair and factory WASM, so `soroban contract optimize` must have run for those crates (the Makefile builds them).
- `publish = true` and `license = "GPL-3.0"`, unlike the repo. Publish steps are in `contracts/library/README.md`.

## Contracts with other modules

- Mirrors the factory's pair address derivation and the pair's fee rounding. Changing either side without the other breaks quotes and routing.
- Error codes 301 to 306 are remapped by the router to 510 to 515.

## Testing

`make test` in `contracts/library`. `src/test/tokens.rs` guards `sort_tokens` and `pair_for`, `src/test/quote.rs` the fee math, `src/test/get.rs` the path helpers.
