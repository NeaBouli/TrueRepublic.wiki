# Contributing Guide

How to contribute to TrueRepublic.

## Getting Started

1. Fork the [repository](https://github.com/NeaBouli/TrueRepublic)
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/TrueRepublic.git
   cd TrueRepublic
   ```
3. Set up your development environment (see [Development Setup](develop-Development-Setup))

## Development Workflow

1. Create a feature branch from `main`:
   ```bash
   git checkout -b feature/my-feature
   ```
2. Make your changes
3. Write tests for new functionality
4. Ensure all tests pass:
   ```bash
   make test          # Backend (182 tests)
   cd web-wallet && npm test   # Frontend
   cd contracts && cargo test  # Smart contracts
   ```
5. Ensure code passes lint:
   ```bash
   make lint           # go vet + staticcheck
   ```
6. Commit with a descriptive message
7. Push and submit a pull request

## Commit Message Conventions

Use conventional commit format:

```
type: short description

Longer explanation if needed.
```

**Types:**
- `feat:` -- New feature
- `fix:` -- Bug fix
- `docs:` -- Documentation changes
- `test:` -- Adding or updating tests
- `refactor:` -- Code restructuring without behavior change
- `ci:` -- CI/CD pipeline changes
- `deps:` -- Dependency updates
- `security:` -- Security fixes

**Examples:**
```
feat: add domain treasury interest calculation
fix: correct stone placement duplicate check
docs: update API reference with new DEX endpoints
test: add edge cases for slashing conditions
```

## Pull Request Process

1. Fill out the PR template with a description of changes
2. Link any related issues
3. Ensure CI checks pass (Go CI, React CI, Rust CI)
4. Request a review
5. Address review feedback
6. PR is merged after approval

## Code Style

### Go (Blockchain)
- Follow standard Go formatting (`gofmt`)
- Use `go vet` and `staticcheck` for linting
- Write table-driven tests where possible
- Keep functions focused and well-named

### Rust (Smart Contracts)
- Follow standard Rust formatting (`rustfmt`)
- Use `clippy` for linting: `cargo clippy`
- Write unit tests in the same file using `#[cfg(test)]`

### JavaScript/React (Frontend)
- Use functional components with hooks
- Follow Tailwind CSS utility patterns
- Use ESLint for linting

## Testing Requirements

All PRs must:
- Not decrease overall test coverage
- Include tests for new functionality
- Pass all existing tests

### Current Coverage

| Module | Tests | Coverage |
|--------|-------|----------|
| x/truedemocracy | 116 | 45.5% |
| x/dex | 24 | 26.2% |
| treasury/keeper | 31 | 97.0% |
| **Total** | **182** | **52.1%** |

**Target:** 80% coverage

## CI/CD Pipelines

Every PR triggers these GitHub Actions:

| Workflow | File | What It Checks |
|----------|------|---------------|
| Go CI | `.github/workflows/go-ci.yml` | `make test`, coverage |
| React CI | `.github/workflows/react-ci.yml` | `npm test -- --coverage` |
| Rust CI | `.github/workflows/rust-ci.yml` | `cargo test` |
| React Native CI | `.github/workflows/react-native-ci.yml` | Mobile build check |

## Issue Reporting

- Use [GitHub Issues](https://github.com/NeaBouli/TrueRepublic/issues) to report bugs or request features
- Include steps to reproduce for bug reports
- Label issues appropriately (bug, enhancement, documentation)

## Community

- **Telegram:** [t.me/truerepublic](https://t.me/truerepublic)
- **Email:** p.cypher@protonmail.com

**Related:**
- [Development Setup](develop-Development-Setup) -- Environment setup
- [Code Structure](develop-Code-Structure) -- Repository layout
- [Testing Status](status-Testing-Status) -- Test coverage details

[Back to Home](Home)
