# Testing Status

Testing documentation and coverage statistics for TrueRepublic.

## Overall Statistics

| Language | Tests | Category |
|----------|-------|----------|
| Go | 533 | Backend (blockchain, modules) |
| Rust | 26 | Smart contracts |
| Frontend | 18 | React components |
| **Total** | **577** | **100% passing** |

**Goal:** 80% coverage across all codebases

---

## Running Tests

```bash
# Run all Go tests
make test

# Run with coverage
go test ./... -cover -timeout=600s

# Run with race detector
go test ./... -race -cover -count=1 -timeout=600s

# Specific module
go test ./x/truedemocracy/... -v

# Rust contract tests
cd contracts && cargo test --workspace

# Frontend tests (legacy)
cd web-wallet && npm test

# Web client (v0.4.0)
cd client-web && npm run build   # TypeScript + Vite build
```

## Go Tests (533)

### x/truedemocracy (419 tests)

| Test File | Tests | What It Covers |
|-----------|-------|---------------|
| stones_test.go | 20 | Stone placement, VoteToEarn, list sorting |
| lifecycle_test.go | 22 | Green/yellow/red zones, auto-delete, fast-delete |
| governance_test.go | 27 | Admin election, member exclusion, inactivity cleanup |
| anonymity_test.go | 16 | Permission register, domain key pairs, purge, onboarding |
| validator_test.go | 26 | PoD registration, staking, transfer limits |
| slashing_test.go | 6 | Double-sign (5%), downtime (1%), jailing |
| scoring_test.go | 15 | Systemic Consensing score computation (WP S3.2) |
| election_test.go | 15 | Person election voting modes |
| crypto_test.go | 5 | Dual-key derivation, signature verification |
| big_purge_test.go | 9 | Big Purge execution, scheduling (WP S4) |
| onboarding_test.go | 7 | Two-step onboarding flow |
| merkle_test.go | 16 | MiMC hash, Merkle tree, proofs |
| zkp_test.go | 9 | Groth16 circuit, setup, prove, verify |
| zkp_voting_test.go | 28 | MsgRateWithProof, E2E flow, root history |
| zkp_identity_test.go | 17 | Identity commitments, nullifier store |
| query_zkp_test.go | 8 | ZKP query endpoints |
| genesis_test.go | 8 | ExportGenesis, VK round-trip |
| wasm_bindings_test.go | 15 | CosmWasm custom queries + message encoding |
| treasury_bridge_test.go | 8 | Domain-Bank bridge: deposit, withdraw, round-trip |
| domain_interest_test.go | 5 | Domain interest payout (eq.4) |
| querier_test.go | 6 | Legacy querier: ZKP state, nullifier, purge schedule |
| msg_server_test.go | ~85 | gRPC message handler validation |

### root / IBC (15 tests)

| Test File | Tests | What It Covers |
|-----------|-------|---------------|
| ibc_test.go | 15 | IBC stubs (staking, upgrade), module config, denom trace, escrow, genesis, params, store keys |

### x/dex (68 tests)

| Test File | Tests | What It Covers |
|-----------|-------|---------------|
| keeper_test.go | 24 | Pool creation, swaps, liquidity, fees, burn |
| asset_registry_test.go | 14 | RegisterAsset, deregister, validation, genesis, IBC pools |
| multi_asset_test.go | 10 | Trading validation, symbol resolution, multi-pool, query enrichment |
| analytics_test.go | 12 | Volume tracking, fee stats, liquidity depth, LP positions |
| querier_test.go | 8 | Legacy querier: pool stats, spot price, depth, LP, estimate |

### treasury/keeper (31 tests)

| Test File | Tests | What It Covers |
|-----------|-------|---------------|
| rewards_test.go | 31 | Equations 1-5, domain interest, staking rewards, decay |

## Rust Tests (26)

| Contract | Tests | Focus |
|----------|-------|-------|
| governance-dao | 5 | Instantiate, create/vote proposal, execute with custom msg, duplicate vote rejection, domain query |
| dex-bot | 6 | Instantiate, place/cancel orders, fill orders, AMM math (3 tests) |
| zkp-aggregator | 5 | Create round, vote aggregation, duplicate nullifier, stone messages, rating range |
| token-vesting | 6 | Create schedule, cliff enforcement, partial/full vesting, cancel, treasury query |
| testing-utils | 4 | MockPool AMM: equal pool, large trade, PNYX burn, unknown denom |

## Frontend Tests (18)

| Component | Tests | Focus |
|-----------|-------|-------|
| ZKPVotingPanel | 4 | Slider default, generate proof button, submit button, disconnect state |
| MembershipStatus | 3 | Connected state, member count, disconnected state |
| NullifierStatus | 3 | Available nullifier, used nullifier, loading state |
| PoolStats | 3 | Volume display, fee display, reserve display |
| SpotPriceDisplay | 2 | Price calculation, reverse price |
| SwapEstimate | 3 | Estimate display, slippage warning, route display |

## Web Client (v0.4.0)

The web client at `client-web/` is a React 18.2 + TypeScript 5.9 application built with Vite 7.3.

| Category | Count | Details |
|----------|-------|---------|
| Components | 20+ | Auth, Wallet, Governance, DEX, ZKP, Membership, Admin, Network, Common |
| Routes | 22 | Full routing via React Router v6 |
| Stores | 7 | Zustand: wallet, governance, dex, identity, membership, admin, network |
| Services | 10 | CosmJS-based blockchain interaction services |
| Build size | 693 kB | Gzipped production build |

**Known Limitations:**
- ZKP: Mock implementation (SHA-256, 2s proof gen) — real gnark-wasm in v0.4.1
- Transaction history: Not yet implemented
- IBC: Query support only (no cross-chain transfers in UI)

## Test Growth Over Versions

| Version | Go | Rust | Frontend | Total | Delta |
|---------|-----|------|----------|-------|-------|
| v0.1.7 | 182 | 0 | 0 | 182 | -- |
| v0.1.8 | 197 | 0 | 0 | 197 | +15 |
| v0.2.0 | 225 | 0 | 0 | 225 | +28 |
| v0.3.0 W1-4 | 377 | 0 | 0 | 377 | +152 |
| v0.3.0 W5 | 404 | 0 | 0 | 404 | +27 |
| v0.3.0 W6 | 437 | 0 | 0 | 437 | +33 |
| v0.3.0 W7 | 452 | 0 | 0 | 452 | +15 |
| v0.3.0 W8 | 481 | 0 | 0 | 481 | +29 |
| v0.3.0 W9 | 519 | 0 | 0 | 519 | +38 |
| v0.3.0 W10 | 533 | 0 | 18 | 551 | +32 |
| v0.3.0 W11 | 533 | 26 | 18 | 577 | +26 |
| v0.3.0 W12 | 533 | 26 | 18 | 577 | 5 docs |
| **v0.4.0** | **533** | **26** | **18** | **577** | **+20 components** |

---

## CI/CD Pipelines

| Workflow | Trigger | What It Does |
|----------|---------|-------------|
| Go CI | push/PR (.go, go.mod) | `CGO_ENABLED=1 go build/vet/test -race -cover -timeout=600s` |
| React CI | push/PR (web-wallet/) | `npm install + build + test` |
| Rust CI | push/PR (contracts/) | `cargo fmt + clippy --workspace + build --workspace + test --workspace` |
| React Native CI | push/PR (mobile-wallet/) | `npm ci + jest` |
| Security Scan | weekly + push/PR (main) | `govulncheck + cargo audit + npm audit` |

---

**Related:**
- [Known Bugs](status-Known-Bugs) -- Current issues
- [Audit Reports](security-Audit-Reports) -- Security audits
- [Feature Matrix](status-Feature-Matrix) -- Feature completion

[Back to Home](Home)
