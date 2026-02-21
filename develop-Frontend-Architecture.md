# Frontend Architecture

**Status:** Coming Soon

This section will cover the frontend architecture for both web and mobile wallets.

**Planned Content:**
- Web wallet (React 18 + Tailwind CSS + Keplr + CosmJS)
  - 3-column governance layout (domains / proposals / details)
  - Wallet page (balance, send tokens)
  - DEX page (pool display, token swaps)
  - Keplr integration (`useWallet` hook)
- Mobile wallet (React Native + Expo)
  - Bottom-tab navigation (Wallet / Governance / DEX)
  - Mnemonic-based wallet via `DirectSecp256k1HdWallet`
- Shared patterns
  - RPC/LCD endpoint configuration
  - CosmJS service layer (`api.js`)
  - State management approach

**Related:**
- [Architecture Overview](develop-Architecture-Overview) -- System design
- [User Manuals](users-User-Manuals) -- End-user guides
- [Frontend Guide](users-Frontend-Guide) -- Using the UI

[Back to Home](Home)
