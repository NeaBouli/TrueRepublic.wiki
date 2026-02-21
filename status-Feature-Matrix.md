# Feature Matrix

Detailed feature completion matrix for TrueRepublic v0.1.0-alpha.

---

## Governance

| Feature | Status | Notes |
|---------|--------|-------|
| Domain creation | Done | With treasury funding |
| Domain membership | Done | Open or invite-only |
| Proposal submission | Done | PayToPut fee mechanism |
| Systemic Consensing (-5 to +5) | Done | In keeper + CosmWasm |
| Stones voting | Done | Issues, suggestions, members |
| Suggestion lifecycle (green/yellow/red) | Done | Auto-delete in EndBlock |
| Admin election | Done | Highest-stoned member |
| Member exclusion (2/3 vote) | Done | |
| Fast-delete suggestions (2/3 vote) | Done | |

## Consensus & Validators

| Feature | Status | Notes |
|---------|--------|-------|
| CometBFT consensus | Done | v0.38.21, ~5s blocks |
| Proof of Domain (PoD) | Done | Validators must be domain members |
| Validator registration | Done | Min 100,000 PNYX stake |
| Slashing (double-sign 5%, downtime 1%) | Done | |
| Jailing + unjail | Done | |
| Transfer limit (10% of domain payouts) | Done | WP S7 |

## Tokenomics

| Feature | Status | Notes |
|---------|--------|-------|
| PNYX token (21M max supply) | Done | |
| PayToPut fee | Done | eq.3 |
| VoteToEarn rewards | Done | eq.2 |
| Domain treasury interest (25% APY) | Done | eq.4 with decay |
| Staking rewards (10% APY) | Done | eq.5 with decay |
| Release decay | Done | `1 - released/SupplyMax` |

## DEX

| Feature | Status | Notes |
|---------|--------|-------|
| AMM (x*y=k) | Done | Constant product |
| PNYX/ATOM pool | Done | Default genesis pool |
| Swap (0.3% fee) | Done | |
| PNYX burn (1% on output) | Done | Deflationary |
| Add/Remove liquidity | Done | LP shares |
| BTC pool | Planned | v0.3, requires IBC |
| ETH pool | Planned | v0.3, requires IBC |
| LUSD pool | Planned | v0.3, requires IBC |

## Anonymity

| Feature | Status | Notes |
|---------|--------|-------|
| Domain key pairs (Ed25519) | Done | Unlinkable to master key |
| Permission register | Done | Join + purge |
| Anonymous ratings | Done | Via domain public key |
| Zero-Knowledge Proofs | Planned | v0.2 |

## Frontend

| Feature | Status | Notes |
|---------|--------|-------|
| Web wallet (React 18) | Done | Keplr integration |
| Mobile wallet (React Native) | Done | Expo 51 |
| Domain browsing | Done | 3-column layout |
| Proposal creation | Done | |
| DEX swap UI | Done | PNYX/ATOM |
| Real-time balance updates | Done | 10s polling |

## Infrastructure

| Feature | Status | Notes |
|---------|--------|-------|
| Go CI workflow | Done | Build + test + vet |
| Rust CI workflow | Done | Build + fmt + clippy + audit |
| Web Wallet CI | Done | Build + lint |
| Mobile Wallet CI | Done | Build + lint |
| Security Scan workflow | Done | govulncheck + cargo audit |
| Docker support | Done | |
| Wiki documentation | In Progress | |

---

**Related:**
- [Current Status](status-Current-Status) -- Development status
- [Testing Status](status-Testing-Status) -- Test coverage
- [Module Deep-Dive](develop-Module-Deep-Dive) -- Implementation details

[Back to Home](Home)
