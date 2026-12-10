# Deploy Tooling

**Source:** `scripts/`, `utils/`, `configs.json`

## Purpose

The TypeScript pipeline that installs the contract WASMs, deploys and initializes the factory and router, seeds test tokens and liquidity, and records addresses and hashes in `.soroban/<network>.contracts.json`. It is the only code here that talks to a live network, and its output is what `public/` and the address API serve.

## Gotchas & invariants

- **`utils/contract.ts` reads `process.argv[2]` as the network at import time** and calls `config(network)`. Any script that imports it, directly or transitively, must get the network as its first argument or it throws.
- **Scripts run from `dist/`, not from source.** `utils/env_config.ts` loads `.env` from `../../.env` relative to its own file, which is the repo root only for `dist/utils/env_config.js`.
- `yarn upload` runs `node dist/...` without `yarn build`, unlike `deploy`, `test`, `trustline` and `seeTrustline`. Build first or it runs a stale `dist/`.
- `installContract` and `deployContract` read `*.optimized.wasm` paths, which exist only after `soroban contract optimize`. `make build` per contract does it; a bare `cargo build` does not.
- `deployContract` uses a **random** 32 byte salt, so every redeploy of factory, router or tokens gets a new address. Only pairs are deterministic, and the factory deploys those.
- `deployAndInitContracts` deploys and initializes the factory and router in the same run. Keep it that way: both `initialize` functions are unauthenticated and first caller wins.
- The test token, random token and liquidity seeding in `deployAndInitContracts` runs unconditionally, including on mainnet. The README says it is skipped on mainnet; the code does not skip it.
- Airdrops are skipped on mainnet, so a mainnet run assumes the admin and test tokens accounts are already funded.
- For mainnet the RPC URL comes from the `MAINNET_RPC_URL` env var, not `configs.json`. An unknown network name throws.
- `AddressBook.loadFromFile` takes a folder (`.soroban` default, or `public`), but `writeToFile` always writes to `.soroban/`. Only `yarn upload` copies into `public/`.
- `yarn upload` also writes a `public/backup-<date>/` copy of the files it replaces.
- `.soroban/` and `.env` are gitignored. Deployment output is durable only once `yarn upload` copies it into `public/` and it is committed.
- Secret keys live only in `.env` (names in `.env.example`); never in `configs.json` or `public/`.
- `scripts/old_bash/` holds superseded bash implementations. Do not extend it.

## Contracts with other modules

- Needs every contract built and optimized first (`make build` in `contracts/`).
- `public/*.contracts.json` shape (`{ ids, hashes }`) is read by the address API by key name (`factory`, `router`).
- Trustline scripts fetch the external `soroswap/token-list` repo's `tokenList.json`.

## Testing

No unit tests. `yarn test <network> [public]` runs `scripts/manual_testing/all.ts` end to end against a real network (mint, add liquidity, swap, remove liquidity); `public` reads addresses from `public/` instead of `.soroban/`. The README's `bash scripts/manual_testing/all.sh` does not exist.
