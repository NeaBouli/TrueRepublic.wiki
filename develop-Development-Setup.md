# Development Setup

Complete guide to setting up a TrueRepublic development environment.

## Prerequisites

| Component | Requirement | Check |
|-----------|-------------|-------|
| **Docker** (Option A) | Docker 24.0+, Compose v2.20+ | `docker --version` |
| **Go** (Option B) | Go 1.23.5+ | `go version` |
| **Node.js** (web wallet) | Node.js 20+ | `node --version` |
| **Rust** (smart contracts) | Rust 1.75+ | `rustc --version` |

## Option A: Docker (Recommended)

Run the complete stack (node + web wallet + monitoring):

```bash
git clone https://github.com/NeaBouli/TrueRepublic.git
cd TrueRepublic
cp .env.example .env    # Edit: set MONIKER, GRAFANA_PASSWORD
make docker-build
make docker-up
```

**Verify:**
```bash
curl http://localhost:26657/status          # Node
open http://localhost:3001                   # Web Wallet
open http://localhost:3000                   # Grafana (admin / your-password)
```

**Stop:** `make docker-down`

### Docker Services

| Service | Port | URL |
|---------|------|-----|
| Blockchain Node | 26656 (P2P), 26657 (RPC) | `http://localhost:26657` |
| Web Wallet | 3001 | `http://localhost:3001` |
| Grafana | 3000 | `http://localhost:3000` |
| Prometheus | 9091 | `http://localhost:9091` |
| REST API | 1317 | `http://localhost:1317` |
| gRPC | 9090 | `localhost:9090` |

## Option B: Build from Source

```bash
git clone https://github.com/NeaBouli/TrueRepublic.git
cd TrueRepublic

# Build blockchain
go mod tidy
make build                    # Binary: ./build/truerepublicd

# Start node
./build/truerepublicd start

# Build web wallet (separate terminal)
cd web-wallet
npm install
npm start                     # Development server: http://localhost:3000
```

## Option C: Web Wallet Only

```bash
cd web-wallet
npm install
npm start
```

## Build Commands

| Command | Description |
|---------|-------------|
| `make build` | Build blockchain binary |
| `make install` | Install to $GOPATH/bin |
| `make test` | Run 182 tests with race detector |
| `make lint` | Run vet and staticcheck |
| `make clean` | Remove build artifacts |
| `make docker-build` | Build Docker images |
| `make docker-up` | Start Docker Compose stack |
| `make docker-down` | Stop Docker Compose stack |

## Building Smart Contracts

```bash
cd contracts
rustup target add wasm32-unknown-unknown
cargo build --release --target wasm32-unknown-unknown
```

## Building Mobile Wallet

```bash
cd mobile-wallet
npm install
npm start           # Start Expo dev server
npm run android     # Build for Android
npm run ios         # Build for iOS
```

## Running Tests

```bash
# All backend tests
make test

# With coverage report
go test ./... -cover

# With race detector
go test ./... -race -cover

# Specific module
go test ./x/truedemocracy/... -v

# Frontend tests
cd web-wallet && npm test

# Smart contract tests
cd contracts && cargo test
```

## Project Structure

```
TrueRepublic/
├── app.go                  # Cosmos SDK application entry point
├── go.mod                  # Go module (SDK v0.50.13)
├── Makefile                # Build targets
├── Dockerfile              # Multi-stage Docker build
├── docker-compose.yml      # Full stack deployment
├── x/
│   ├── truedemocracy/      # Governance module (13 msg types)
│   └── dex/                # DEX module (4 msg types)
├── treasury/
│   └── keeper/
│       └── rewards.go      # Tokenomics equations 1-5
├── contracts/              # CosmWasm smart contracts (Rust)
├── web-wallet/             # React web frontend
├── mobile-wallet/          # React Native mobile app
├── docs/                   # Documentation
└── .github/                # CI/CD workflows
```

## Troubleshooting

### Go build fails
- Ensure Go 1.23.5+ is installed: `go version`
- Run `go mod tidy` to resolve dependencies
- Check `GOPATH` is set correctly

### Node modules fail to install
- Ensure Node.js 20+: `node --version`
- Clear cache: `rm -rf node_modules && npm install`

### Docker build fails
- Ensure Docker 24.0+ and Compose v2.20+
- Try: `docker system prune` to free disk space

### Rust/WASM build fails
- Add WASM target: `rustup target add wasm32-unknown-unknown`
- Update Rust: `rustup update`

**Related:**
- [Architecture Overview](develop-Architecture-Overview) -- System design
- [Code Structure](develop-Code-Structure) -- Repository layout
- [Contributing Guide](develop-Contributing-Guide) -- How to contribute

[Back to Home](Home)
