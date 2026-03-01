# Testing Status

Testing documentation and coverage statistics for TrueRepublic.

## Overall Statistics

| Module | Tests | Lines of Test Code | Coverage |
|--------|-------|-------------------|----------|
| x/truedemocracy | 367 | ~7,000 | ~60% |
| x/dex | 54 | ~900 | ~45% |
| treasury/keeper | 31 | ~500 | 97.0% |
| root (IBC) | 15 | ~400 | IBC stubs + integration |
| **Total Backend** | **481** | **~9,000** | **~58%** |

**Goal:** 80% coverage across all codebases

---

## Running Tests

```bash
# Run all tests
make test

# Run with coverage
go test ./... -cover

# Run with race detector
go test ./... -race -cover -count=1 -timeout=300s

# Specific module
go test ./x/truedemocracy/... -v

# Specific test
go test ./x/truedemocracy/... -run TestCreateDomain -v
```

## Test Breakdown by Module

### x/truedemocracy (367 tests)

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
| msg_server_test.go | ~85 | gRPC message handler validation |

### root / IBC (15 tests)

| Test File | Tests | What It Covers |
|-----------|-------|---------------|
| ibc_test.go | 15 | IBC stubs (staking, upgrade), module config, denom trace, escrow, genesis, params, store keys |

### x/dex (54 tests)

| Test File | Tests | What It Covers |
|-----------|-------|---------------|
| keeper_test.go | 24 | Pool creation, swaps, liquidity, fees, burn |
| asset_registry_test.go | 14 | RegisterAsset, deregister, validation, genesis, IBC pools |
| multi_asset_test.go | 10 | Trading validation, symbol resolution, multi-pool, query enrichment |

### treasury/keeper (31 tests)

| Test File | Tests | What It Covers |
|-----------|-------|---------------|
| rewards_test.go | 31 | Equations 1-5, domain interest, staking rewards, decay |

---

## Test Growth Over Versions

| Version | Tests | Delta | Key Features Tested |
|---------|-------|-------|---------------------|
| v0.1.7 | 182 | -- | Core governance, PoD, DEX, tokenomics |
| v0.1.8 | 197 | +15 | Person election voting modes |
| v0.2.0 | 225 | +28 | Scoring, MsgRateProposal, domain interest |
| v0.3.0 W1-4 | 377 | +152 | ZKP anonymity layer (Groth16, Merkle, nullifiers) |
| v0.3.0 W5 | 404 | +27 | CosmWasm integration, custom bindings |
| v0.3.0 W6 | 437 | +33 | Domain-Bank bridge, treasury bridge tests |
| v0.3.0 W7 | 452 | +15 | IBC Transfer module, relayer integration |
| v0.3.0 W8 | 481 | +29 | Asset registry, multi-asset DEX, trading validation |

---

## CI/CD Pipelines

| Workflow | Trigger | What It Does |
|----------|---------|-------------|
| Go CI | push/PR (.go, go.mod) | `CGO_ENABLED=1 go build/vet/test -race -cover -timeout=600s` |
| React CI | push/PR (web-wallet/) | `npm install + build + test` |
| Rust CI | push/PR (contracts/) | `cargo fmt + clippy + build + test` |
| React Native CI | push/PR (mobile-wallet/) | `npm ci + jest` |
| Security Scan | weekly + push/PR (main) | `govulncheck + cargo audit + npm audit` |

---

## Frontend Tests

### Component Tests (React Testing Library)

```bash
cd web-wallet
npm test

# With coverage
npm test -- --coverage
```

### Smart Contract Tests (Rust)

```bash
cd contracts
cargo test
```

---

**Related:**
- [Known Bugs](status-Known-Bugs) -- Current issues
- [Audit Reports](security-Audit-Reports) -- Security audits
- [Feature Matrix](status-Feature-Matrix) -- Feature completion

[Back to Home](Home)
