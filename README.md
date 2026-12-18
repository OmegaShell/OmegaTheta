<p align="center">
  <img src="assets/omega-theta.svg" alt="OmegaTheta logo" width="120" />
</p>

<!-- omega-product-overview -->
# Ω.Θ — OmegaTheta

### Blockchain Wallets & Digital Asset Management

Powered by CID Wallet. OmegaTheta is the official wallet distribution of the OmegaShell ecosystem, designed to connect users, digital assets and blockchain applications.

## Capabilities & Development Goals

- Blockchain wallet management
- Digital asset transfers and transaction signing
- Multi-blockchain connectivity
- Cryptographic identity integration
- Authorized AI-assisted wallet interaction
- Offline and cold-wallet workflows.

## Ecosystem Integration

OmegaTheta is designed to connect with OmegaPi, OmegaIota, OmegaTau and Omega AI.

## Current Status

CID Wallet distribution with Omega-specific branding and an automated upstream synchronization workflow.

## Origin & License

Powered by MoneyLab's [CID Wallet](https://github.com/MoneyLab-Finance/CIDWallet), originally derived from [PlainWallet](https://github.com/backmeupplz/plainwallet). MIT licensing and upstream attribution are preserved.

[OmegaShell ecosystem](https://github.com/OmegaShell)

---
<!-- end omega-product-overview -->

# OmegaTheta (Ω.Θ)

Official Omega Ecosystem Wallet distribution — **Powered by [CID Wallet](https://github.com/MoneyLab-Finance/CIDWallet)**.

## Architecture

- **Upstream Base:** `backmeupplz/plainwallet` (MIT)
- **Core Wallet:** `MoneyLab-Finance/CIDWallet` (MIT) — all core wallet, E2EE (`omega-e2ee-v1`), CID v2 identity/messaging, AI Agent MCP bridge, and Tardi cold QR code lives here.
- **This Repository (`OmegaShell/OmegaTheta`):** Applies the official `Ω.Θ` Bitcoin-orange (`#F7931A`) branding overlay, RAAKH L2 / Omega Pi defaults, and explicit `Powered by CID Wallet` attribution, and automatically syncs from `MoneyLab-Finance/CIDWallet` via GitHub Actions.

## Local Sync, Build & Verification

```bash
node scripts/sync-from-cid-wallet.mjs
cd wallet && npm ci && npm run build && npm test
cd .. && node --test test-omegatheta-distribution.js
```
