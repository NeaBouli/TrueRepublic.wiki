# Current Status

**Version:** v0.4.0 (Released March 4, 2026)
**Phase:** v0.4.0 complete — Web Client release
**Last Updated:** 2026-03-04

---

## Module Status

| Module | Messages | Tests | Status |
|--------|----------|-------|--------|
| x/truedemocracy | 23 tx, 7 query | 419 | ZKP anonymity + CosmWasm + Bank Bridge + querier |
| x/dex | 6 tx, 5 query | 68 | Multi-asset DEX with analytics + querier |
| treasury/keeper | 5 equations | 31 | Implemented |
| root (IBC) | -- | 15 | IBC stubs + integration tests |
| Rust contracts | -- | 26 | 4 example contracts + testing utils |
| Frontend | -- | 18 | 6 React component test suites |
| **Total** | **29 tx, 12 query** | **577** | |

## v0.4.0 Progress (Web Client)

| Week | Feature | Status | Commit |
|------|---------|--------|--------|
| 1 | Wallet Foundation | Complete | fe2f128 |
| 2 | Transactions & Governance | Complete | 00d7434, 2783df3 |
| 3 | DEX Swap | Complete | bd03ea9 |
| 4 | ZKP Anonymous Voting | Complete | 797c815 |
| 5 | Domain Membership | Complete | b3095c5 |
| 6 | Advanced Governance | Complete | e1994e8 |
| 7 | DEX Liquidity | Complete | 45847a4 |
| 8 | Admin Dashboard | Complete | 2ef332b |
| 9 | Network Explorer | Complete | b50b669 |
| 10 | Final Polish | Complete | 928b697 |

## v0.3.0 Progress (Blockchain)

| Week | Feature | Status | Commit | Tests Added |
|------|---------|--------|--------|-------------|
| 1-4 | ZKP Anonymity Layer | Complete | 2b0cd35 | +152 |
| 5 | CosmWasm Integration | Complete | a45160f | +27 |
| 6 | Domain-Bank Bridge | Complete | b930441 | +33 |
| 7 | IBC Integration | Complete | 19f774a, 1f3935e | +15 |
| 8 | Multi-Asset DEX | Complete | 63a5405, be004ff | +29 |
| 9 | Cross-Chain Liquidity | Complete | 1f0fdda, fe1da0d | +38 |
| 10 | UI Components | Complete | fac91f6 | +32 |
| 11 | Developer Tooling | Complete | 815e897 | +26 |
| 12 | Final Documentation | Complete | 49d875e | 5 docs |

## Test Breakdown

| Language | Tests | Packages |
|----------|-------|----------|
| **Go** | 533 | Root (15) + Treasury (31) + DEX (68) + TrueDemocracy (419) |
| **Rust** | 26 | governance-dao (5) + dex-bot (6) + zkp-aggregator (5) + token-vesting (6) + testing-utils (4) |
| **Frontend** | 18 | ZKPVotingPanel (4) + MembershipStatus (3) + NullifierStatus (3) + PoolStats (3) + SpotPrice (2) + SwapEstimate (3) |
| **Total** | **577** | **All passing** |

## DEX Status

**Current:** Multi-asset DEX with asset registry, trading validation, analytics, and multi-hop routing.

The DEX module implements a constant-product AMM (`x * y = k`) with:
- 0.3% swap fee (SwapFeeBps = 30)
- 1% PNYX burn on PNYX output (BurnBps = 100)
- CreatePool, Swap, AddLiquidity, RemoveLiquidity operations
- Asset registry: RegisterAsset, DeregisterAsset, UpdateAssetTradingStatus
- Trading validation: CreatePool + Swap require registered + trading-enabled assets
- Symbol resolution: CLI accepts symbols (BTC) or denoms (ibc/BTC)
- Multi-hop routing and slippage protection
- Pool analytics: volume, fees, liquidity depth
- Default genesis includes PNYX + ATOM assets

## Frontend Status

| Component | Framework | Status |
|-----------|-----------|--------|
| **Web Client (v0.4.0)** | React 18.2 + TypeScript 5.9 + Vite 7.3 + CosmJS 0.32.4 | 20+ components, 22 routes, 7 stores, 10 services |
| Web Wallet (legacy) | React 18 + Tailwind + Keplr | 8 ZKP + DEX components (18 tests) |
| Mobile Wallet | React Native + Expo 51 | Implemented |
| CLI | Cobra (truerepublicd) | 24 tx + 7 query commands |

### Web Client Features (v0.4.0)

| Feature | Components |
|---------|-----------|
| Wallet | Create/Import/Unlock, Balance display, Send PNYX |
| Governance | Domain browser, Issue list, Suggestion list, Create suggestion, Place stones |
| DEX | Swap interface, Pool list, Add/Remove liquidity, LP positions |
| ZKP | Identity management, Mock proof generation, Anonymous voting |
| Membership | Invite handler, Onboarding flow |
| Admin | Domain stats, Member management, Invite generation |
| Network | Network overview, Validator list, Recent blocks, IBC channels |
| Common | Mobile nav, Error boundary, Toast notifications, Skeletons |

## Infrastructure Status

| Component | Status |
|-----------|--------|
| CI/CD (GitHub Actions) | 5 workflows active (CGO_ENABLED=1 for wasmvm) |
| Docker support | Dockerfile available |
| Security scanning | cargo audit + govulncheck in CI |
| Documentation (Wiki) | 30 pages (all complete) |

## Dependencies

| Component | Version |
|-----------|---------|
| Cosmos SDK | v0.50.14 |
| CometBFT | v0.38.21 |
| ibc-go | v8.4.0 |
| wasmd | v0.53.3 |
| cosmwasm-std | 3.x |
| Go | 1.24 (CI: 1.24.13) |
| Rust | stable |

---

**Related:**
- [Roadmap](status-Roadmap) -- Future plans
- [Feature Matrix](status-Feature-Matrix) -- Feature completion
- [Known Bugs](status-Known-Bugs) -- Open issues
- [Module Deep-Dive](develop-Module-Deep-Dive) -- Implementation details

[Back to Home](Home)
