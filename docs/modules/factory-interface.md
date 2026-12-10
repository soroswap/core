# Factory Interface

**Source:** `contracts/factory-interface/`

## Purpose

Defines the factory ABI once (`SoroswapFactoryTrait`), generates `SoroswapFactoryClient`, and holds `FactoryError` (201 to 206). Not deployable: a plain rlib. Both the factory and the pair depend on it, so a change here breaks two contracts at once.

## Gotchas & invariants

- `#![deny(warnings)]`: an unused import or a deprecation warning fails this crate and therefore the factory and pair builds.
- The pair uses only the client, not the trait. Adding a trait method forces the factory to implement it; changing an existing signature silently changes the calls the pair makes.
- `#[contractspecfn(name = "Spec", export = false)]` keeps the spec out of consumers' WASM.
- Consumers reference it by path plus `version = "0.0.1"`. Bumping the version here without updating those declarations breaks resolution.
- This is where the factory's on chain error numbers live. Renumbering breaks every off chain decoder.

## Testing

No tests here; exercised through the factory and pair suites.
