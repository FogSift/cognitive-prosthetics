# cognitive-prosthetics

Cognitive prosthetics toolkit with modular routes that can evolve independently.

## Upstream

- Canonical upstream: `FogSift/cognitive-prosthetics`

## Initial Structure

- `cli/` - command-line surfaces (starting home for the `cprost` flow)
- `partner_prosthetics/` - integration-oriented routes and partner adapters
- `docs/` - roadmap and architecture notes

## Working Model

This repo starts as scaffold-first so modules can be added iteratively:

1. stabilize CLI baseline
2. expand partner prosthetics routes
3. add additional module paths as needed

## Next Actions

- move or reimplement `cprost` here from `waft` when ready
- define module interface boundaries and shared contracts
