# Frontend Guide

User guide for the TrueRepublic web wallet and mobile wallet.

## Web Wallet

### Connecting Your Wallet

1. Install the [Keplr browser extension](https://www.keplr.app/)
2. Open the web wallet at `http://localhost:3001` (local) or the hosted URL
3. Click **Connect Wallet** in the header
4. Approve the connection in Keplr

### Pages

The web wallet has three main pages:

| Page | What You Can Do |
|------|----------------|
| **Governance** | Browse domains, view issues/suggestions, submit proposals, rate, vote with stones |
| **Wallet** | Check PNYX balance, send PNYX to other addresses |
| **DEX** | Swap tokens, view liquidity pools |

### Governance Page

The governance page uses a 3-column layout:

- **Left column** -- Domain list. Click a domain to select it.
- **Center column** -- Issues and suggestions for the selected domain.
- **Right column** -- Domain info, stats, and action forms (submit proposal, rate).

**Submitting a Proposal:**
1. Select a domain from the left column
2. In the right panel, enter the issue name and suggestion
3. Click **Submit Proposal**
4. Approve the transaction in Keplr
5. A PayToPut fee is deducted from your balance

**Rating a Suggestion:**
1. Find the suggestion in the center feed
2. Use the -5 to +5 slider to rate it (Systemic Consensing)
3. Approve the transaction in Keplr
4. You earn PNYX (VoteToEarn) for each rating

**Placing a Stone:**
1. Click the stone icon next to an issue, suggestion, or member
2. You can have one stone per list
3. Moving your stone earns PNYX (VoteToEarn)

### Wallet Page

- **Balance:** Displays your PNYX balance
- **Send:** Enter recipient address and amount, then click Send

### DEX Page

**Swapping Tokens:**
1. Select input token and amount
2. Select output token
3. Review the exchange rate (x * y = k formula)
4. Click **Swap** and approve in Keplr

**Fees:**
- 0.3% swap fee (goes to liquidity providers)
- 1% PNYX burn on PNYX output (deflationary)

---

## Mobile Wallet

### Getting Started

1. Download the TrueRepublic app (or build from source with Expo)
2. Create a new wallet or import existing mnemonic
3. Navigate using the bottom tab bar

### Screens

| Tab | What You Can Do |
|-----|----------------|
| **Wallet** | View balance, send PNYX |
| **Governance** | Browse domains, view proposals, vote |
| **DEX** | Swap tokens between pools |

### Key Differences from Web

- Uses **in-app key management** instead of Keplr
- **Single-column layout** with bottom navigation tabs
- Same blockchain interactions via CosmJS

---

## Suggestion Lifecycle Zones

Suggestions move through three color zones:

| Zone | Meaning | Duration |
|------|---------|----------|
| **Green** | Active -- included in evaluation | Permanent (with 5% approval) |
| **Yellow** | At risk -- needs more support | Configurable (default: 1 day) |
| **Red** | Expiring -- will be deleted soon | Configurable (default: 1 day) |

Suggestions need **5% approval** (stones from 5% of members) to stay in the green zone. Without enough support, they slide yellow -> red -> deleted.

## Troubleshooting

### Keplr not connecting
- Ensure Keplr extension is installed and unlocked
- Refresh the page
- Check that you're on the correct network

### Transaction failed
- Check you have enough PNYX for gas fees
- Ensure no pending transactions
- Try refreshing your balance

### Page not loading
- Verify the node is running (`curl http://localhost:26657/status`)
- Check browser console for errors
- Clear browser cache

**Related:**
- [How It Works](users-How-It-Works) -- Detailed mechanics
- [FAQ](users-FAQ) -- Common questions
- [System Overview](users-System-Overview) -- Platform overview

[Back to Home](Home)
