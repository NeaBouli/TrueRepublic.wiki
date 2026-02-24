# Current Status

**Version:** v0.2.0-alpha
**Phase:** Pre-production (Testnet Ready, ~95% Whitepaper Coverage)
**Last Updated:** 2026-02-24

---

## Module Status

| Module | Messages | Tests | Status |
|--------|----------|-------|--------|
| x/truedemocracy | 15 tx, 4 query | 170 | Feature-complete governance (scoring, ratings, elections, domain interest) |
| x/dex | 4 tx, 2 query | 24 | Implemented (PNYX/ATOM only) |
| treasury/keeper | 5 equations | 31 | Implemented |
| CosmWasm contracts | governance + treasury | -- | Placeholder (integration planned v0.3) |

## DEX Status

**Current:** PNYX/ATOM pair only.

The DEX module implements a constant-product AMM (`x * y = k`) with:
- 0.3% swap fee (SwapFeeBps = 30)
- 1% PNYX burn on PNYX output (BurnBps = 100)
- CreatePool, Swap, AddLiquidity, RemoveLiquidity operations

**Not yet implemented:**
- BTC, ETH, LUSD pools -- requires IBC integration (planned v0.3)
- Cross-chain token transfers via IBC

## Frontend Status

| Component | Framework | Status |
|-----------|-----------|--------|
| Web Wallet | React 18 + Tailwind + Keplr | Implemented |
| Mobile Wallet | React Native + Expo 51 | Implemented |
| CLI | Cobra (truerepublicd) | Implemented |

## Infrastructure Status

| Component | Status |
|-----------|--------|
| CI/CD (GitHub Actions) | 5 workflows active |
| Docker support | Dockerfile available |
| Security scanning | cargo audit + govulncheck in CI |
| Documentation (Wiki) | 30 pages (all complete) |

## Dependencies

| Component | Version |
|-----------|---------|
| Cosmos SDK | v0.50.13 |
| CometBFT | v0.38.21 |
| cosmwasm-std | 3.x |
| Go | 1.24.13 |
| Rust | stable |

---

**Related:**
- [Roadmap](status-Roadmap) -- Future plans
- [Feature Matrix](status-Feature-Matrix) -- Feature completion
- [Known Bugs](status-Known-Bugs) -- Open issues
- [Module Deep-Dive](develop-Module-Deep-Dive) -- Implementation details

[Back to Home](Home)
