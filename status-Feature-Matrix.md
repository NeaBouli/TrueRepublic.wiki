# Feature Matrix

Detailed feature completion matrix for TrueRepublic v0.3.0-dev (Week 8/12).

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
| Asset registry | Done | Register/deregister IBC assets, trading status |
| Trading validation | Done | CreatePool + Swap require registered + enabled assets |
| Symbol resolution | Done | CLI resolves BTC -> ibc/BTC via chain query |
| BTC pool | Done | v0.3.0 Week 8, asset registry |
| ETH pool | Done | v0.3.0 Week 8, asset registry |
| LUSD pool | Done | v0.3.0 Week 8, asset registry |

## Anonymity & ZKP

| Feature | Status | Notes |
|---------|--------|-------|
| Domain key pairs (Ed25519) | Done | Unlinkable to master key |
| Permission register | Done | Join + purge |
| Anonymous ratings (ed25519) | Done | Via domain public key |
| Zero-Knowledge Proofs (Groth16) | Done | v0.3.0 Week 1-4 |
| MiMC Merkle tree (depth 20) | Done | BN254 set membership |
| Identity commitments | Done | Merkle tree leaves |
| Nullifier store | Done | Double-vote prevention |
| MsgRateWithProof (ZKP voting) | Done | On-chain anonymous voting |
| Big Purge mechanism | Done | Periodic key rotation (WP S4) |
| Two-step onboarding | Done | Member request + admin approval |

## CosmWasm & Smart Contracts

| Feature | Status | Notes |
|---------|--------|-------|
| x/wasm module wired | Done | wasmd v0.53.3, v0.3.0 Week 5 |
| x/auth + x/bank foundation | Done | Module accounts, transfers |
| Custom query handler (7 queries) | Done | Domain, Members, Issues, Suggestions, Purge, Nullifier, Treasury |
| Custom message encoder (5 msgs) | Done | Stones, Election Vote, Deposit, Withdraw |
| Domain-Bank Bridge | Done | v0.3.0 Week 6 |
| DepositToDomain | Done | User wallet -> Domain.Treasury |
| WithdrawFromDomain | Done | Domain.Treasury -> recipient (admin-only) |
| governance.rs contract | Done | Placeholder |
| treasury.rs contract | Done | Placeholder |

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
| Wiki documentation | Done | 30 pages |

---

**Related:**
- [Current Status](status-Current-Status) -- Development status
- [Testing Status](status-Testing-Status) -- Test coverage
- [Module Deep-Dive](develop-Module-Deep-Dive) -- Implementation details

[Back to Home](Home)
