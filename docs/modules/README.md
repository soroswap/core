# Module docs

One doc per module, read only the one you are about to change. Rules: the "Module docs" section of `CLAUDE.md`.

| Doc | Source | One line |
|---|---|---|
| [factory.md](factory.md) | `contracts/factory/` | Deploys pairs at deterministic addresses, keeps the pair registry and the protocol fee switch |
| [factory-interface.md](factory-interface.md) | `contracts/factory-interface/` | Shared rlib: `SoroswapFactoryTrait`, `SoroswapFactoryClient`, `FactoryError` |
| [pair.md](pair.md) | `contracts/pair/` | Constant product pool with an embedded LP token, 0.3% swap fee, optional protocol fee |
| [router.md](router.md) | `contracts/router/` | User facing entrypoint: add/remove liquidity and multi hop swaps with deadline and slippage checks |
| [library.md](library.md) | `contracts/library/` | `soroswap-library` crate and deployable contract: token sorting, pair address, quote math |
| [token.md](token.md) | `contracts/token/` | Standard Soroban token used only for tests and test deployments |
| [deploy-tooling.md](deploy-tooling.md) | `scripts/`, `utils/`, `configs.json` | TypeScript install, deploy, initialize and seed pipeline plus the address book |
| [address-api.md](address-api.md) | `api/`, `public/`, `vercel.json` | Express service on Vercel serving contract addresses and token lists as JSON |
