# Soroswap Core

Soroswap's AMM contracts on Stellar (factory, pair, router), their deploy tooling, and the JSON files
other repos read addresses from. The contracts are live on mainnet and have no upgrade function: a
source change reaches users only through a new deployment at new addresses.

## Build and test

Work inside the pinned container: `bash scripts/quickstart.sh standalone` in one terminal,
`bash scripts/run.sh` in another. The Makefiles call the old `soroban` binary and read WASM from
`target/wasm32-unknown-unknown`; the current `stellar` CLI writes to `wasm32v1-none`, so a plain host
setup does not build.

- Everything: `make build`, then `make test`, from `contracts/`. Both stop at the first crate that fails
  but still exit 0, so read the output or run `make test` inside each crate.
- One test: `cargo test <name>` inside `contracts/<crate>`, after a build. Crates import each other's
  compiled WASM, so rebuild a dependency before testing the crate that uses it.
- There is no cargo workspace; every crate has its own lockfile.
- Typecheck the scripts: `yarn && yarn build` at the repo root.
- No CI runs on PRs. The only workflow is a manual release build.

`yarn test`, `yarn deploy`, `yarn trustline` and `yarn seeTrustline` are not local checks. They use the
keys in `.env` against the network you name.

## Misleading code

- The router does not use `contracts/library`. It pins the published `soroswap-library` 0.3.0 from
  crates.io; the in-repo crate is 2.0.0 with a different API. Editing it does not affect the router,
  but DeFindex's vault uses the published 2.0.0.
- `contracts/router/src/test/swap.rs` never runs: its `mod` line in `test.rs` is commented out. The
  `swap_exact_tokens_for_tokens` and `swap_tokens_for_exact_tokens` test files do run.
- `yarn deploy` creates test tokens and seeds liquidity on every network, mainnet included. The README
  says it skips mainnet; it does not.
- `contracts/token` is only a test token, not part of the protocol.

## Releasing addresses

`public/*.contracts.json`, `public/tokens.json` and `public/random_tokens.json` are production data: the
Soroswap API reads them from `main` on GitHub at runtime, so merging a change there publishes it.

Order after a deploy: `yarn build`, `yarn upload <network>` (copies `.soroban/` to `public/`), commit
`public/`, merge. After a testnet redeploy, also copy the new `public/tokens.json` into the
`soroswap/faucet` catalog. `public/mainnet-deployment-2024-03/` holds the deployed mainnet WASM
(hashes match `mainnet.contracts.json`).

## Module docs

`docs/modules/README.md` routes each source path to one doc. Read only the doc of the module you change.
They hold what the code can't tell you: quirks, invariants, contracts with other modules. When your
change alters one of those, rewrite that line in the same change. No file maps, changelogs or dates,
150 lines max per doc, and never business or private information (partner terms, prices, people, deals).
