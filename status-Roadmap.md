# Roadmap

Development roadmap for TrueRepublic.

---

## v0.1 -- Core Implementation

**Status:** Complete (v0.1.8, 24.02.2026)

- Governance: domains, proposals, systemic consensing, stones voting, lifecycle zones
- Person election voting: Simple Majority, Absolute Majority, Abstention (v0.1.8)
- Consensus: CometBFT + Proof of Domain with slashing
- Tokenomics: all 5 whitepaper equations with release decay
- DEX: PNYX/ATOM AMM pool (x*y=k), 0.3% swap fee, 1% PNYX burn
- Smart contracts: governance.rs + treasury.rs (CosmWasm 3.x)
- Frontend: web wallet (React 18 + Keplr) and mobile wallet (React Native + Expo)
- CI/CD: 5 GitHub Actions workflows with security scanning
- 197 unit tests across 3 modules

## v0.2 -- Feature Complete Governance

**Status:** Complete (v0.2.1, 24.02.2026)

- Systemic Consensing scoring algorithm (WP S3.2): ComputeSuggestionScore, RankSuggestionsByScore, FindConsensusWinner
- MsgRateProposal: anonymous suggestion rating with ed25519 domain key signature verification, RateToEarn reward (eq.2)
- MsgCastElectionVote: person election voting wired to on-chain messages and CLI
- Domain Interest payout (eq.4): DistributeDomainInterest in EndBlock, activity-gated, release-decayed
- 225 unit tests (+28 from v0.1.8), 15 tx message types, 16 CLI commands
- ~95% whitepaper feature coverage

## v0.3 -- Advanced Security & Platform Expansion

**Target:** Q3 2026
**Status:** Planned
**Full Spec:** `docs/V0.3.0_ROADMAP.md`

**P0 -- Zero-Knowledge Proofs (WP S4):**
- Replace ed25519 domain key signatures with ZK-SNARK proofs
- Membership proof without revealing which key is used
- On-chain verifier (Groth16 or PLONK)
- Client-side proof generation

**P1 -- CosmWasm Integration:**
- Wire x/wasm module into app.go
- Contract-to-keeper bindings for governance state
- Treasury interaction from smart contracts

**P1 -- Multi-Asset DEX via IBC:**
- BTC, ETH, LUSD pools via IBC bridges (Axelar/Gravity)
- IBC channel setup (Cosmos Hub, Osmosis, Juno)
- Cross-chain token transfers

**P2 -- UI Integration + Developer Tooling:**
- Update web/mobile frontends for v0.2.0 features
- Linting configs (golangci-lint, eslint, prettier)
- Vite migration for web-wallet
- Proto files for gRPC reflection

## v1.0 -- Mainnet Launch

**Target:** Q1 2027

- Professional security audit (smart contracts + Go modules)
- Proxy party functionality
- Network scalability tests (175+ validator nodes)
- Production deployment with monitoring and alerting
- Genesis ceremony and validator onboarding

---

**Related:**
- [Current Status](status-Current-Status) -- Where we are now
- [Feature Matrix](status-Feature-Matrix) -- What's implemented
- [Architecture Overview](develop-Architecture-Overview) -- System design

[Back to Home](Home)
