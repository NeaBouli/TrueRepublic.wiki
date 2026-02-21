# Roadmap

Development roadmap for TrueRepublic.

---

## v0.1 -- Core Implementation (Current)

**Status:** Alpha complete

- Governance: domains, proposals, systemic consensing, stones voting, lifecycle zones
- Consensus: CometBFT + Proof of Domain with slashing
- Tokenomics: all 5 whitepaper equations with release decay
- DEX: PNYX/ATOM AMM pool (x*y=k), 0.3% swap fee, 1% PNYX burn
- Smart contracts: governance.rs + treasury.rs (CosmWasm 3.x)
- Frontend: web wallet (React 18 + Keplr) and mobile wallet (React Native + Expo)
- CI/CD: 5 GitHub Actions workflows with security scanning

## v0.2 -- Full UI Integration + Privacy

**Target:** Q2 2025

- Zero-Knowledge Proofs (ZKP) for anonymous voting (replacing domain key pairs)
- Enhanced mobile/web app UX
- Improved real-time updates (WebSocket subscriptions)

## v0.3 -- Scalability + Multi-Asset DEX

**Target:** Q3 2025

- Network scalability tests (175+ validator nodes)
- **Multi-asset DEX expansion via IBC:**
  - BTC pool (via IBC bridge or wrapped BTC)
  - ETH pool (via IBC bridge or wrapped ETH)
  - LUSD pool (via IBC bridge)
- IBC channel setup with Cosmos Hub, Osmosis, Juno
- Cross-chain token transfers

**IBC dependency:** Multi-asset pools require functional IBC relayers and counterparty chain connections. BTC and ETH require bridge protocols (e.g., Gravity Bridge, Axelar) since they are not native Cosmos chains.

## v1.0 -- Mainnet Launch

**Target:** Q4 2025

- Full IBC support and tested cross-chain operations
- Security audits completed (smart contracts + Go modules)
- Proxy party functionality
- Production deployment with monitoring and alerting
- Genesis ceremony and validator onboarding

---

**Related:**
- [Current Status](status-Current-Status) -- Where we are now
- [Feature Matrix](status-Feature-Matrix) -- What's implemented
- [Architecture Overview](develop-Architecture-Overview) -- System design

[Back to Home](Home)
