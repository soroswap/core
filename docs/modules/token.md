# Token

**Source:** `contracts/token/`

## Purpose

A standard mintable Soroban token, **not part of the AMM protocol**. It exists for test tokens in deployments and so the other suites have a real token WASM. No crate depends on it as Rust; others import its compiled WASM.

## Gotchas & invariants

- It is the root of the build graph: first in `contracts/Makefile` `SUBDIRS`, and the pair, factory, router and library Makefiles build `../token` first.
- Do not treat it as the token interface the protocol targets. The pair imports this WASM only because there is no shared token interface crate yet (TODO in `contracts/pair/src/lib.rs`).
- `initialize` is unauthenticated: the first caller sets the admin.
- No `contracterror` enum; failures panic (`"already initialized"`, `"Decimal must fit in a u8"`, negative amount).
- TTLs differ from the pair's LP token: instance 7 days and balances 30 days here, against 30 and 120 days on the LP token.
- Its Makefile uses `soroban contract build`; every other contract uses `cargo build --target wasm32-unknown-unknown --release`.

## Contracts with other modules

- The pair builds its token client from this WASM. The deploy tooling installs the optimized build for test tokens.

## Testing

`make test` in `contracts/token`. `src/test.rs` asserts the exact `e.auths()` shape for `mint`, so changing the admin auth model breaks it immediately.
