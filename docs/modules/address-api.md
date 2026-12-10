# Address API

**Source:** `api/`, `public/`, `vercel.json`

## Purpose

A minimal Express service on Vercel that serves deployed contract addresses and token lists as JSON. It is the protocol's address registry for consumers outside this repo, which the repo does not record. No logic beyond reading files from `public/`, populated by `yarn upload` (see [deploy-tooling.md](deploy-tooling.md)).

## Gotchas & invariants

- **`public/` is committed on purpose**: Vercel serves it from the repo. Editing it by hand desyncs it from `.soroban/`; use `yarn upload <network>`.
- The data directory switches on `process.env.VERCEL === "1"`: `<repo>/public` on Vercel, otherwise the absolute `/workspace/.soroban`, which exists only inside the docker container. Running `node api/server.js` on a host serves 404s for everything.
- `/api/:network/:contractName` reads only the `ids` map of `<network>.contracts.json`. `factory` and `router` work because they are keys there, not because the route special cases them. No route exposes WASM hashes.
- `vercel.json` builds only `api/*.js`; `/static/*` maps to `/public/*`, everything else to `api/server.js`.
- The `start` script in both `package.json` and `api/package.json` points at `scripts/api/server.js`, which does not exist. The entry point is `api/server.js`.
- `api/` has its own `package.json`; run `yarn` there as well as at the repo root.
- Pair addresses are never listed; they are derived (`pair_for` in `contracts/library`).

## Testing

No tests. Run `bash scripts/serve_with_docker.sh` and request the routes on port 8010.
