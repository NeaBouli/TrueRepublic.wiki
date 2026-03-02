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
**Status:** In Progress (100% complete, 12/12 weeks)
**Full Spec:** `docs/V0.3.0_ROADMAP.md`

### Weeks 1-4: ZKP Anonymity Layer (P0) -- COMPLETE

**Commit:** 2b0cd35 | **Tests:** 225 -> 377 (+152)

- Groth16 ZK-SNARK membership circuit (BN254/MiMC)
- MiMC Merkle tree (depth 20) for set membership proofs
- Identity commitment registration + nullifier store (double-vote prevention)
- Dual-key crypto (global + domain keys, WP S4)
- Two-step onboarding flow (member request + admin approval)
- Big Purge mechanism (periodic permission register cleanup, WP S4)
- MsgRateWithProof: on-chain anonymous voting with ZKP
- Merkle root history window (size 10) for proof stability
- 3 ZKP query endpoints + ExportGenesis with VK persistence
- 123 new tests across 9 test files

### Week 5: CosmWasm Integration (P1) -- COMPLETE

**Commit:** a45160f | **Tests:** 377 -> 404 (+27)

- x/auth + x/bank foundation wired into app.go
- wasmd v0.53.0 integration with WasmKeeper + 8 stub keepers
- 7 custom queries (Domain, Members, Issues, Suggestions, Purge, Nullifier, Treasury)
- 5 custom messages (Stone on Issue/Suggestion, Election Vote, Deposit, Withdraw)
- CustomQueryHandler + CustomMessageEncoder for CosmWasm contracts
- 15 test functions (27 subtests)

### Week 6: Domain-Bank Bridge -- COMPLETE

**Commit:** b930441 | **Tests:** 404 -> 437 (+33)

- treasury_bridge.go: DepositToDomain + WithdrawFromDomain keeper methods
- BankKeeper interface + module account registration in maccPerms
- MsgDepositToDomain / MsgWithdrawFromDomain with gRPC handlers
- CosmWasm bindings extended (DomainTreasury query, deposit/withdraw messages)
- CLI commands: deposit-to-domain, withdraw-from-domain
- Deposit flow: user wallet (x/bank) -> module account -> Domain.Treasury increment
- Withdraw flow: Domain.Treasury decrement -> module account -> recipient (admin-only, with rollback)
- 11 new test functions (25 subtests): bridge tests + wasm binding tests

### Week 7: IBC Integration (P1) -- COMPLETE

**Commits:** 19f774a, 1f3935e | **Tests:** 437 -> 452 (+15)

**Milestone 7.1 -- IBC Transfer Module:**
- IBC Core (ibc-go v8.4.0) + ICS-20 Transfer module
- ParamsKeeper, CapabilityKeeper, IBCKeeper, TransferKeeper wired in app.go
- IBCStakingKeeper stub (3-week unbonding) + IBCUpgradeKeeper stub (no-op)
- IBC Router with transfer route
- BeginBlocker for IBC client updates
- Refactored InitChainer to use module manager with default genesis filling
- Wasm keeper updated with real IBC keepers (replaces 5 stubs)
- 9 new tests (IBC stubs, module config, macc perms)

**Milestone 7.2 -- Relayer Configuration & Testing:**
- `docs/IBC_RELAYER_SETUP.md` (complete Hermes relayer guide, ~300 lines)
- Genesis configuration with default filling for IBC modules
- Transfer port binding at InitGenesis
- 6 integration tests (denom trace, escrow, genesis, params, keys, port)
- README.md updated with IBC section

### Week 8: Multi-Asset DEX (P1) -- COMPLETE

**Commits:** 63a5405, be004ff, 402420f | **Tests:** 452 -> 481 (+29)

**Milestone 8.1 -- Asset Registry System (63a5405):**
- RegisteredAsset type with full metadata (IBCDenom, Symbol, Name, Decimals, OriginChain, IBCChannel, TradingEnabled)
- RegisterAsset, DeregisterAsset, GetAssetByDenom, GetAssetBySymbol, GetAllAssets keeper methods
- UpdateAssetTradingStatus for runtime trading halts
- ValidateBasic for asset validation (denom, symbol, decimals 0-18)
- MsgRegisterAsset + MsgUpdateAssetStatus with gRPC handlers
- 5 new query endpoints (RegisteredAssets, AssetByDenom, AssetBySymbol)
- CLI: register-asset, update-asset-status tx commands; registered-assets, asset query commands
- DefaultGenesisState includes PNYX + ATOM
- 19 new tests (asset registry, genesis round-trip, validation)

**Milestone 8.2 -- DEX Integration for Multi-Asset Trading (be004ff):**
- validateAssetForTrading: CreatePool + Swap require registered + trading-enabled assets
- GetSymbolForDenom: human-readable symbol resolution (PNYX native, registry lookup, raw fallback)
- Pool.AssetSymbol display field populated in query responses
- CLI symbol resolution: resolveSymbolOrDenom queries chain to resolve "BTC" -> "ibc/BTC"
- All 4 tx commands accept symbols or denoms (create-pool, swap, add-liquidity, remove-liquidity)
- Event enrichment: asset_symbol in create_pool, input_symbol/output_symbol in swap
- 10 new tests (trading validation, symbol resolution, multi-asset pools, query enrichment)

**CI Fix (402420f):**
- Cosmos SDK v0.50.13 -> v0.50.14, wasmd v0.53.0 -> v0.53.3, xz v0.5.11 -> v0.5.15
- Test timeout 300s -> 600s in go-ci.yml

### Week 9: Cross-Chain Liquidity (P1) -- COMPLETE

**Commits:** 1f0fdda, fe1da0d | **Tests:** 481 -> 519 (+38)

- Multi-hop swap routing across multiple pools
- Pool analytics: volume tracking, fee collection stats, liquidity depth
- Slippage protection and route estimation
- SpotPrice queries with reverse routing
- LP position tracking and value calculation
- 38 new tests

### Week 10: UI Components (P2) -- COMPLETE

**Commit:** fac91f6 | **Tests:** 519 -> 551 (+32)

**ZKP Components (3):**
- ZKPVotingPanel: Rating slider, proof generation, anonymous voting
- MembershipStatus: Merkle tree info, commitment counts
- NullifierStatus: Nullifier checker (voted/available)

**DEX Analytics (5):**
- PoolStats, SpotPriceDisplay, LiquidityDepthChart, LPPositionInfo, SwapEstimate

**Backend:** Legacy querier extensions (+8 routes)
- 14 Go querier tests + 18 frontend component tests

### Week 11: Developer Tooling (P2) -- COMPLETE

**Commit:** 815e897 | **Tests:** 551 -> 577 (+26 Rust)

**Cargo Workspace (7 crates):**
- packages/bindings/ -- TrueRepublic custom query/msg types (7 queries, 5 messages)
- packages/testing-utils/ -- Mock querier, AMM pool, test fixtures (4 tests)
- examples/governance-dao/ -- DAO voting with TrueDemocracy integration (5 tests)
- examples/dex-bot/ -- Automated trading and limit orders (6 tests)
- examples/zkp-aggregator/ -- Anonymous vote aggregation (5 tests)
- examples/token-vesting/ -- Time-locked vesting schedules (6 tests)

CI updated: cargo clippy/build/test --workspace

### Week 12: Final Documentation (P2) -- COMPLETE

**Commit:** 49d875e | **Docs:** 5 new files, ~1,200 lines

- API_REFERENCE.md: Complete API overview, all endpoints, CosmWasm bindings, error codes
- DEPLOYMENT.md: Production setup, systemd, security hardening, IBC relayer
- ARCHITECTURE.md: Module architecture, ZKP circuit, data flow, security
- CONTRIBUTING.md: Development workflow, testing, code review, community guidelines
- QUICKSTART.md: 5-minute getting started, local chain, example transactions

## v0.4.0 -- Optional Indexer Stack

**Target:** Q2 2026
**Status:** Planned
**Full Spec:** `docs/V0.4.0_OPTIONAL_INDEXER_STACK.md` (pending)

**CRITICAL:** Entire stack is OPTIONAL. Zero consensus impact. Fail-safe architecture.

**Phase 1 -- Snapshot Indexer (P0):**
- Separate `truerepublic-indexer` service (Go)
- Postgres schema: Domains, Memberships, Proposals, Votes
- Event consumption via RPC/gRPC
- Idempotent upserts, restart-safe
- Docker Compose integration (INDEXER_ENABLED=false default)
- Prometheus metrics (+15-20 tests)

**Phase 2 -- Full-History Mode (P1, Optional):**
- History tables: Events, Changes, Timeline
- Rebuild/Backfill CLI (--start-height, --end-height)
- Deterministic replay (+10-15 tests)

**Phase 3 -- Read-Only API (P0):**
- Separate `truerepublic-api` service (Go/REST)
- OpenAPI spec
- Endpoints: /v1/domains, /v1/proposals, /v1/votes
- Rate limiting + CORS, read-only DB user (+8-10 tests)

**Phase 4 -- Minimal Explorer (P1):**
- `truerepublic-explorer` (Next.js)
- Dashboard: KPIs, Recent Proposals, Indexer Lag
- Domain/Proposal browser (read-only, NO wallet) (+5 tests)

**Phase 5 -- Wallet Actions (P2, Security Review Required):**
- NOT before external security review + 10-point threat model
- Keplr/Leap integration, TX signing, anti-phishing UX (+20 tests)

**Security:** 10-point threat model required. DB/API failure → chain unaffected. Read-only by default.

## v0.5.0 -- DEX Expansion

**Target:** Q3 2026
**Status:** Planned

- BTC/ETH/LUSD pools via IBC
- Cross-chain swaps
- Liquidity analytics dashboard

## v1.0.0 -- Production Release

**Target:** Q4 2026

- External security audit (full scope)
- Mainnet launch preparation
- Genesis ceremony and validator onboarding
- Production deployment with monitoring and alerting

---

**Related:**
- [Current Status](status-Current-Status) -- Where we are now
- [Feature Matrix](status-Feature-Matrix) -- What's implemented
- [Architecture Overview](develop-Architecture-Overview) -- System design

[Back to Home](Home)
