# Test Coverage

Testing documentation and coverage statistics for TrueRepublic.

## Overall Statistics

| Module | Tests | Lines of Test Code | Coverage |
|--------|-------|-------------------|----------|
| x/truedemocracy | 419 | ~6,500 | 72.3% |
| x/dex (+ multi_asset + analytics + querier) | 68 | ~1,200 | 68.5% |
| treasury/keeper | 31 | ~500 | 97.0% |
| Root (IBC) | 15 | ~300 | 61.0% |
| **Total Backend (Go)** | **533** | **~8,500** | **72.8%** |
| Rust (CosmWasm contracts) | 26 | ~800 | -- |
| Frontend (React components) | 18 | ~400 | -- |
| **Grand Total** | **577** | **~9,700** | -- |

**Goal:** 80% coverage across all codebases

---

## Test Types

### Tests (577 total)

**Running Tests:**

```bash
# Run all tests
make test

# Run with coverage
go test ./... -cover -count=1 -timeout=600s

# Run with race detector
go test ./... -race -cover -count=1 -timeout=600s

# Specific module
go test ./x/truedemocracy/... -v

# Specific test
go test ./x/truedemocracy/... -run TestCreateDomain -v
```

**Test Structure:**

```go
func TestCreateDomain(t *testing.T) {
    // Setup
    keeper, ctx := setupKeeper(t)

    // Execute
    err := keeper.CreateDomain(ctx, "test-domain", coins)

    // Assert
    require.NoError(t, err)

    domain := keeper.GetDomain(ctx, "test-domain")
    require.Equal(t, "test-domain", domain.Name)
}
```

### Test Breakdown by Module

**x/truedemocracy (419 tests):**

| Test File | Tests | What It Covers |
|-----------|-------|---------------|
| stones_test.go | 20 | Stone placement, VoteToEarn, list sorting |
| lifecycle_test.go | 22 | Green/yellow/red zones, auto-delete, fast-delete |
| governance_test.go | 27 | Admin election, member exclusion, inactivity cleanup |
| anonymity_test.go | 15 | Permission register, domain key pairs, purge |
| validator_test.go | 26 | PoD registration, staking, transfer limits |
| slashing_test.go | 6 | Double-sign (5%), downtime (1%), jailing |
| scoring_test.go | 15 | Systemic Consensing score computation, ranking |
| election_test.go | 15 | Person election voting modes, tally logic |
| crypto_test.go | 5 | Ed25519 dual-key derivation, onboarding |
| big_purge_test.go | 9 | EndBlock Big Purge, permission reg cleanup |
| onboarding_test.go | 7 | Two-step member onboarding flow |
| merkle_test.go | 16 | MiMC Merkle tree, commitment computation |
| zkp_test.go | 9 | Groth16 circuit setup, prove, verify |
| zkp_voting_test.go | 28 | MsgRateWithProof, E2E ZKP voting flow |
| zkp_identity_test.go | 17 | Identity commitments, nullifier store |
| query_zkp_test.go | 8 | ZKP queries (nullifier, purge, state) |
| genesis_test.go | 8 | Genesis round-trip, state export/import |
| wasm_bindings_test.go | 15 | CosmWasm custom query + msg encoder |
| treasury_bridge_test.go | 8 | Deposit, withdraw, round-trip accounting |
| domain_interest_test.go | 5 | Domain interest eq.4, decay, EndBlock |
| querier_test.go | 6 | Legacy ABCI query routes |
| msg_server_test.go | ~85 | gRPC message handlers, all 23 msg types |

**x/dex (68 tests):**

| Test File | Tests | What It Covers |
|-----------|-------|---------------|
| keeper_test.go | 24 | Pool creation, swaps, liquidity, fees, burn |
| asset_registry_test.go | 14 | Register, deregister, validation, genesis |
| multi_asset_test.go | 10 | Trading validation, symbols, multi-pool |
| analytics_test.go | 12 | Volume tracking, fee analytics, liquidity depth |
| querier_test.go | 8 | Legacy ABCI query routes for DEX |

**treasury/keeper (31 tests):**

| Test File | Tests | What It Covers |
|-----------|-------|---------------|
| rewards_test.go | 31 | Equations 1-5, domain interest, staking rewards, decay |

---

## Coverage by File

### x/truedemocracy

```
keeper.go         78%  - Domain CRUD, proposals, ratings
stones.go         72%  - VoteToEarn, stone voting, list sorting
lifecycle.go      68%  - Green/yellow/red zones, auto-delete
governance.go     65%  - Admin election, exclusion, cleanup
anonymity.go      61%  - Permission register, domain keys
validator.go      23%  ⚠️ - PoD registration, staking, transfer limits
slashing.go       18%  ⚠️ - Double-sign, downtime, jailing
msgs.go           85%  - Message validation
msg_server.go     42%  - gRPC message handlers
querier.go        91%  - ABCI query routes
query_server.go   88%  - gRPC query handlers
types.go          95%  - Data structures
module.go         35%  - Module wiring, EndBlock
```

### x/dex

```
keeper.go         45%  ⚠️ - CreatePool, Swap, Add/RemoveLiquidity
msgs.go           82%  - Message validation
msg_server.go     38%  ⚠️ - gRPC message handlers
querier.go        82%  - ABCI query routes
query_server.go   85%  - gRPC query handlers
types.go          92%  - Data structures
module.go         30%  - Module wiring
```

### treasury/keeper

```
rewards.go        97%  - All 5 equations fully tested
```

---

## Frontend Tests

### Component Tests

**React Testing Library:**

```javascript
test('DomainList displays domains', () => {
  const domains = [
    { name: 'tech', members: 42 },
    { name: 'climate', members: 18 }
  ];

  render(<DomainList domains={domains} />);

  expect(screen.getByText('tech')).toBeInTheDocument();
  expect(screen.getByText('42 members')).toBeInTheDocument();
});
```

**Running Tests:**

```bash
cd web-wallet
npm test

# With coverage
npm test -- --coverage
```

### Smart Contract Tests

**Rust Tests:**

```rust
#[test]
fn test_submit_proposal() {
    let mut deps = mock_dependencies();

    // Instantiate contract
    let info = mock_info("creator", &[]);
    instantiate(deps.as_mut(), mock_env(), info.clone(), msg).unwrap();

    // Submit proposal
    let msg = ExecuteMsg::SubmitProposal {
        issue: "Test".to_string(),
        suggestion: "Solution".to_string(),
    };

    let res = execute(deps.as_mut(), mock_env(), info, msg).unwrap();
    assert_eq!(res.attributes[0].value, "proposal_created");
}
```

**Running:**

```bash
cd contracts/governance
cargo test
```

---

## CI/CD Testing

### GitHub Actions

**Go CI (.github/workflows/go-ci.yml):**

```yaml
name: Go CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-go@v2
        with:
          go-version: 1.24
      - run: make test
      - run: go test ./... -cover -count=1 -timeout=600s -coverprofile=coverage.out
```

**React CI (.github/workflows/react-ci.yml):**

```yaml
name: React CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: 18
      - run: cd web-wallet && npm ci
      - run: npm test -- --coverage
```

**Rust CI (.github/workflows/rust-ci.yml):**

```yaml
name: Rust CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions-rs/toolchain@v1
        with:
          toolchain: stable
      - run: cd contracts && cargo test
```

---

## Test Improvements Needed

> **Note:** Coverage has significantly improved since these targets were originally set (from 182 to 577 tests). Many of the files below now have substantially higher coverage than listed. The targets remain as aspirational goals.

### High Priority

| File | Current | Target | Action Items |
|------|---------|--------|-------------|
| x/dex/keeper.go | 45% | 80% | Edge cases, AMM precision, slippage |
| x/truedemocracy/validator.go | 23% | 80% | PoD validation, stake provenance |
| x/truedemocracy/slashing.go | 18% | 80% | Slashing conditions, unjail flow |
| x/dex/msg_server.go | 38% | 80% | Handler error paths |

### Medium Priority

| File | Current | Target | Action Items |
|------|---------|--------|-------------|
| x/truedemocracy/msg_server.go | 42% | 70% | Handler edge cases |
| x/truedemocracy/module.go | 35% | 70% | EndBlock processing |
| x/dex/module.go | 30% | 70% | Module wiring |

### Low Priority

| File | Current | Target | Action Items |
|------|---------|--------|-------------|
| Frontend hooks | 54% | 70% | Connection errors, auto-refresh |
| Frontend components | 72% | 80% | Loading states, edge cases |

---

## Manual Testing Checklist

### Before Each Release

**Backend:**
- [ ] All unit tests pass (`make test`)
- [ ] No race conditions (`go test -race ./...`)
- [ ] Coverage threshold met (>50%)
- [ ] Linting passes (`go vet ./...`)

**Frontend:**
- [ ] Component tests pass (`npm test`)
- [ ] Manual smoke test (create domain, submit proposal, vote)
- [ ] Mobile responsive check
- [ ] Browser compatibility (Chrome, Firefox, Brave)

**Smart Contracts:**
- [ ] All Rust tests pass (`cargo test`)
- [ ] Clippy warnings resolved
- [ ] Contract builds cleanly

**Security:**
- [ ] Dependency scan (`npm audit`, `go mod tidy`)
- [ ] Static analysis (`gosec`, ESLint)
- [ ] Manual security review of changes

---

## Next Steps

- [Known Issues](security-Known-Issues) -- Current bugs
- [Audit Reports](security-Audit-Reports) -- Security audits
- [Best Practices](security-Best-Practices) -- Development guidelines
