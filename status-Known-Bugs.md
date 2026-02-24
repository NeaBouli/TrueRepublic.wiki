# Known Bugs

**Version:** v0.1.8
**Last Updated:** 2026-02-24

---

## Critical Bugs (P0)

**None.** All previously identified critical issues have been resolved:

| Bug | Resolution | Version |
|-----|-----------|---------|
| Max supply 22M instead of 21M | Corrected in code + all docs | v0.1.2 |
| "Tendermint" naming in INSTALL/DEPLOYMENT | Renamed to CometBFT | v0.1.4 |
| PNYX/USDC in wiki System-Overview | Corrected to PNYX/ATOM | v0.1.4 |

---

## High Bugs (P1)

**None currently identified.**

---

## Medium Bugs (P2)

### B-1: Election voting not wired to CLI/messages

**Component:** x/truedemocracy

**Description:**
`CastElectionVote()` and `TallyElection()` are implemented as keeper functions with full test coverage (15 tests), but no `MsgCastElectionVote` message type or CLI command exists yet. The election logic cannot be invoked via transactions on-chain.

**Impact:**
- Person election voting (WP §3.7) works at keeper level but is not accessible via CLI or frontend
- Admin elections still use stone-based ranking (unchanged)

**Workaround:** Admin election via stones ranking continues to work as before.

**Planned Fix:**
- Add `MsgCastElectionVote` + `MsgTallyElection` message types
- Add CLI commands (`tx truedemocracy cast-election-vote`, `query truedemocracy tally-election`)
- Wire to msg_server.go handlers
- Target: v0.2.0

**Status:** Planned

---

## Low Bugs (P3)

### B-2: Go version discrepancy between go.mod and CI

**Component:** Build system

**Description:**
`go.mod` declares `go 1.23.5` but CI (`go-ci.yml`) runs `1.24.13`. This is intentional (minimum supported vs CI target) but may confuse contributors.

**Impact:** Cosmetic only. Both versions compile and test successfully.

**Workaround:** None needed. Go's forward compatibility handles this.

**Status:** Won't Fix (by design)

---

### B-3: No linting configuration files

**Component:** Developer tooling

**Description:**
No `.eslintrc`, `.prettierrc`, or `golangci-lint.yml` exist. Go uses `go vet` in CI, Rust uses `cargo fmt` + `clippy`. JavaScript has no enforced linting.

**Impact:**
- Inconsistent code style in JavaScript contributions
- No automated style enforcement for Go beyond `go vet`

**Planned Fix:**
- Add `golangci-lint.yml` with standard linters
- Add `.eslintrc` + `.prettierrc` for web/mobile wallets
- Target: v0.2.0

**Status:** Planned

---

### B-4: No protobuf generation pipeline

**Component:** Build system

**Description:**
The Makefile has a `proto-gen` stub target but no `.proto` schema files or generation pipeline exist. All messages are defined as Go structs with Amino codec registration.

**Impact:**
- No gRPC reflection or auto-generated clients
- Manual message type maintenance

**Workaround:** Direct Go struct definitions work for the alpha phase. Amino codec handles serialization.

**Planned Fix:**
- Add `.proto` files for all message types
- Implement proto-gen pipeline
- Target: v0.3.0 (with IBC integration)

**Status:** Planned

---

### B-5: Web wallet requires Node.js polyfills

**Component:** web-wallet

**Description:**
`@cosmjs/crypto` requires Node.js built-ins (`crypto`, `buffer`, `stream`) that webpack 5 removed. Handled by `react-app-rewired` with `config-overrides.js`.

**Impact:**
- Extra build configuration required
- `react-app-rewired` dependency instead of standard CRA

**Workaround:** Already mitigated via `config-overrides.js`. Works in production.

**Planned Fix:**
- Migrate to Vite (drops CRA + polyfill workaround)
- Target: v0.2.0

**Status:** Planned

---

## Resolved Bugs

| ID | Bug | Severity | Resolution | Version |
|----|-----|----------|-----------|---------|
| R-1 | Max supply 22M in code | Critical | Changed to 21M | v0.1.2 |
| R-2 | Max supply 22M in PDF whitepaper | Critical | PDF removed, Markdown corrected | v0.1.3 |
| R-3 | "Tendermint" in INSTALL.md | Medium | Renamed to CometBFT | v0.1.4 |
| R-4 | "Tendermint" in DEPLOYMENT.md | Medium | Renamed to CometBFT | v0.1.4 |
| R-5 | "PNYX/USDC" in wiki | Medium | Corrected to PNYX/ATOM | v0.1.4 |
| R-6 | index.html showed 261 tests | Low | Updated to 197 | v0.1.8 |
| R-7 | index.html showed v0.1.1 | Low | Updated to v0.1.8 | v0.1.8 |

---

## Reporting Bugs

1. Check [GitHub Issues](https://github.com/NeaBouli/TrueRepublic/issues)
2. Search existing issues to avoid duplicates
3. Create a new issue with:
   - Steps to reproduce
   - Expected vs actual behavior
   - Version (`truerepublicd version`)
   - Logs or screenshots

For security vulnerabilities, see [Security Architecture](security-Security-Architecture).

---

**Related:**
- [Known Issues](security-Known-Issues) -- Security-related issues and limitations
- [Testing Status](status-Testing-Status) -- Test coverage
- [Troubleshooting](operations-Troubleshooting) -- Operational issues

[Back to Home](Home)
