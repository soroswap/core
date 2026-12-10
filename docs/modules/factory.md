# Factory

**Source:** `contracts/factory/`

## Purpose

Deploys pair instances at addresses derived from the sorted token pair, keeps the pair registry, and owns the protocol fee switch (`fee_to`, `fee_to_setter`, `fees_enabled`). Every pair reads the fee switch on each deposit and withdraw, and the router asks it whether a pair exists, so a change here is protocol wide.

## Gotchas & invariants

- **`initialize` has no `require_auth`.** The only guard is `has_total_pairs`, so on a fresh deployment the first caller wins. The deploy script initializes in the same run as the deploy.
- `initialize` sets `fee_to = setter`, so the setter receives protocol fees until `set_fee_to` is called.
- `TotalPairs` doubles as the initialized flag (`has_total_pairs`). Removing or renaming that key breaks every entrypoint's guard.
- `get_fee_to` and `get_fee_to_setter` `.unwrap()`. They are safe only because every caller checks `has_total_pairs` first; keep that ordering.
- `get_fees_enabled` defaults to `false` when unset, so the protocol fee is off until explicitly enabled.
- `PairWasmHash` is written only by `initialize`; there is no setter. Shipping a new pair WASM means deploying and initializing a new factory, which yields different pair addresses.
- `create_pair` is permissionless by design.
- `Pair::new` rejects identical tokens and sorts ascending, so `(a, b)` and `(b, a)` share one storage key and one address.
- **`Pair::salt` is `sha256(token_0.to_xdr() || token_1.to_xdr())`.** The inline comment warns that simplifying the XDR encoding changes the hash. Any change to the salt or sort order changes every pair address and desyncs `soroswap-library`'s `pair_for`.
- The pair address depends only on the factory address and the salt (`deployer().with_current_contract(salt)`), not on the pair WASM hash.
- `PairError::CreatePairIdenticalTokens = 901` is local; the `From` impl maps it to `FactoryError` 202, so 901 never surfaces on chain.
- `add_pair_to_all_pairs` writes `PairAddressesNIndexed(total_pairs)` before incrementing, so `all_pairs(n)` is 0 based.

## Contracts with other modules

- Trait, client and `FactoryError` live in `factory-interface`; the factory implements the trait.
- Imports `../pair/target/wasm32-unknown-unknown/release/soroswap_pair.wasm` at compile time, so the pair must be built first (the Makefile does it).
- The pair calls `fees_enabled` and `fee_to`; the router calls `pair_exists` and `create_pair`. `soroswap-library`'s `pair_for` reproduces the salt and deploy derivation off chain.

## Testing

`make test` in `contracts/factory` builds `../token` and `../pair` first, then `cargo test`. Tests register the real pair and token WASM. `src/test/deterministic.rs` locks in the salt to address derivation, so a change to `Pair::salt` fails there first.
