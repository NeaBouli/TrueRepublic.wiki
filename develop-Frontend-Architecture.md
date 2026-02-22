# Frontend Architecture

Architecture documentation for the TrueRepublic web and mobile wallets.

## Web Wallet

### Tech Stack

| Technology | Purpose |
|-----------|---------|
| React 18 | UI framework |
| React Router 6 | Client-side routing |
| Tailwind CSS 3.4 | Styling |
| CosmJS 0.32-0.38 | Blockchain interaction |
| Keplr Wallet | User key management |
| react-app-rewired | Webpack config overrides |

### Project Structure

```
web-wallet/
├── src/
│   ├── index.js              # Entry point, router setup
│   ├── index.css             # Tailwind directives + globals
│   ├── App.js                # Main governance layout
│   ├── components/
│   │   ├── ThreeColumnLayout.js   # Responsive 3-column layout
│   │   ├── Header.js             # Navigation + wallet connect
│   │   ├── DomainList.js         # Left sidebar: domain list
│   │   ├── ProposalFeed.js       # Center: issues + suggestions
│   │   └── DomainInfo.js         # Right sidebar: stats + forms
│   ├── pages/
│   │   ├── Wallet.js             # Send/receive PNYX
│   │   ├── Dex.js                # Token swaps
│   │   └── Governance.js         # Redirect to /
│   ├── hooks/
│   │   └── useWallet.js          # Keplr wallet management
│   └── services/
│       └── api.js                # Blockchain API abstraction
├── public/
│   ├── index.html
│   └── logo.svg
├── config-overrides.js       # Webpack Node.js polyfills
├── tailwind.config.js        # Custom color theme
├── postcss.config.js
└── package.json
```

### 3-Column Layout

The governance page uses a responsive 3-column layout:

```
┌────────────┬──────────────────┬─────────────┐
│  Domains   │   Issues &       │  Domain     │
│  List      │   Suggestions    │  Info &     │
│  (left)    │   Feed (center)  │  Forms      │
│            │                  │  (right)    │
└────────────┴──────────────────┴─────────────┘
```

### Keplr Wallet Hook

The `useWallet` hook handles all wallet interactions:

| Property/Method | Type | Description |
|----------------|------|-------------|
| `address` | string | Connected wallet address |
| `balance` | object | `{ amount, denom }` |
| `connected` | boolean | Whether wallet is connected |
| `loading` | boolean | Connection in progress |
| `error` | string | Error message |
| `connect()` | function | Connect to Keplr |
| `disconnect()` | function | Disconnect wallet |
| `refreshBalance()` | function | Manually refresh balance |

### API Service

The `api.js` service centralizes blockchain interactions:

| Function | Parameters | Description |
|----------|-----------|-------------|
| `getQueryClient()` | none | Read-only Stargate client |
| `getSigningClient()` | none | Signing client (requires Keplr) |
| `fetchDomains()` | none | Get all domains |
| `submitProposal(sender, domain, issue, suggestion)` | 4 strings | Submit proposal |
| `castVote(sender, domain, issue, suggestion, stones)` | 4 strings + number | Cast vote |
| `getBalance(address)` | address string | Get PNYX balance |
| `sendTokens(sender, recipient, amount)` | 3 strings | Send PNYX |
| `fetchPools()` | none | Get all DEX pools |
| `swapTokens(sender, inputDenom, inputAmt, outputDenom)` | 4 args | Swap tokens |

### Design System

Two custom Tailwind palettes:

- **`republic-*`** -- Blues for primary actions and accents (50-950)
- **`dark-*`** -- Slate grays for backgrounds and text (50-950)

### Webpack Configuration

`config-overrides.js` provides Node.js polyfills required by CosmJS:
- `crypto-browserify` (for @cosmjs/crypto)
- `stream-browserify` (for @cosmjs/stargate)
- `buffer` (global Buffer)

---

## Mobile Wallet

### Tech Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| React Native | 0.74 | Mobile framework |
| Expo | 51.0 | Build toolchain |
| React | 18.2 | UI framework |
| React Navigation | 6.5 | Navigation (bottom tabs) |
| CosmJS | 0.32-0.38 | Blockchain interaction |

### Project Structure

```
mobile-wallet/
├── src/
│   └── screens/
│       ├── WalletScreen.js       # Balance + send PNYX
│       ├── GovernanceScreen.js   # Domains + voting
│       └── DexScreen.js          # Token swaps
├── App.js                        # Navigation setup
├── app.json                      # Expo configuration
└── package.json                  # Dependencies
```

### Navigation

Bottom-tab navigator with three screens:

```
┌──────────────────────────────┐
│                              │
│        Screen Content        │
│                              │
├──────────────────────────────┤
│  Wallet  │ Governance │ DEX  │
└──────────────────────────────┘
```

### Screens

- **WalletScreen** -- Connect wallet, display balance, send PNYX
- **GovernanceScreen** -- Browse domains, view issues, submit proposals, vote
- **DexScreen** -- View liquidity pools, swap tokens

---

## Web vs Mobile Comparison

| Feature | Web | Mobile |
|---------|-----|--------|
| Wallet | Keplr browser extension | In-app key management |
| Layout | Three-column desktop | Single-column with tabs |
| Styling | Tailwind CSS | React Native StyleSheet |
| Navigation | React Router | React Navigation |
| Build | Webpack (react-scripts) | Metro (Expo) |

## Building for Production

### Web
```bash
cd web-wallet
npm run build
# Output: build/ directory ready for static hosting
```

### Mobile
```bash
cd mobile-wallet
npx eas build --platform android
npx eas build --platform ios
```

**Related:**
- [Architecture Overview](develop-Architecture-Overview) -- System design
- [Development Setup](develop-Development-Setup) -- Build instructions
- [Frontend Guide](users-Frontend-Guide) -- User walkthrough

[Back to Home](Home)
