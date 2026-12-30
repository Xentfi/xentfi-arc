# XentFi — Arc (Circle) Stablecoin Infrastructure

**One API for wallets, checkout, fiat on/off-ramps, agent payments, treasury operations, and USDC-native settlement on Arc by Circle.**

[Website](https://app.xentfi.com) · [Developer Docs](https://docs.xentfi.com) · [API Reference](https://docs.xentfi.com/api-reference) · [Dashboard](https://dash.xentfi.com) · [GitHub](https://github.com/xentfi)

---

## Overview

XentFi is a stablecoin infrastructure platform built in Africa for African payment corridors, with an architecture designed to expand into global markets. It gives fintechs, payment companies, platforms, and developers a unified integration layer for building stablecoin-powered financial products without having to assemble and maintain separate blockchain, wallet, and payment integrations.

On **Arc**—Circle's open, EVM-compatible Layer 1 blockchain purpose-built for stablecoin finance (Mainnet Chain ID `5042`, Testnet `5042002`)—XentFi leverages **native USDC gas**, **sub-second deterministic finality (Malachite BFT)**, and **native Circle stack interoperability (CCTP V2, EURC, Gateway, and USYC)** to power cross-border B2B clearing, real-time merchant settlement, and automated machine-to-machine commerce.

XentFi is designed around a single API and operating layer spanning:

- **Wallet-as-a-Service (WaaS):** create and manage master wallets and customer deposit addresses.
- **Checkout and payment links:** accept digital-asset payments through hosted checkout flows.
- **On-ramps and off-ramps:** connect fiat payment flows with stablecoin settlement.
- **Agent infrastructure:** provision and manage agents, agent wallets, and agent payment activity.
- **Treasury and settlement automation:** configure rules to consolidate and distribute funds.
- **Transfers and swaps:** move assets across supported networks and execute supported swaps.
- **Order-book and liquidity services:** provide access to trading and liquidity workflows as part of the broader XentFi platform.

The goal is to make stablecoin infrastructure usable as a practical payment and treasury layer—not just a way to hold digital assets.

---

## Why XentFi on Arc (Circle)

Businesses building across African and emerging-market payment corridors often need to connect multiple providers, blockchain networks, wallets, compliance processes, and settlement systems. Each additional integration increases engineering and operational overhead.

By anchoring institutional-grade settlement and cross-border liquidity routing natively on **Arc**, XentFi solves key enterprise challenges:
- **Predictable USDC-Denominated Gas:** Eliminates the operational friction of holding volatile native gas tokens. Businesses fund, settle, and pay sub-cent network fees from a single USDC balance.
- **Sub-Second Deterministic Finality:** Powered by Malachite BFT consensus with zero reorg risk—removing multi-block confirmation delays for real-time B2B payouts, FX quoting, and merchant clearing.
- **Native Circle Ecosystem & CCTP V2 Mobility:** Connects African local-currency rails directly to Circle's core assets (USDC, EURC, and USYC) and seamless cross-chain settlement via CCTP V2 and Circle Gateway.
- **Unified API Abstraction:** Teams can build customer-facing products and backend financial workflows on the same infrastructure, then extend those workflows seamlessly across Arc and other supported EVM and non-EVM corridors.

**Market approach:** Africa-first, with planned and ongoing expansion toward corridors including the United States, Brazil, and Mexico.

---

## Arc Integration & Execution

XentFi integrates **Arc** as a core production network for USDC-native settlement, automated treasury rebalancing, and programmatic payment workflows.

- **Network:** Arc Mainnet (`https://rpc.mainnet.arc.io`, Chain ID `5042`) / Testnet (`5042002`)
- **Native Gas & Settlement Asset:** USDC (shared balance: 18 decimals native / 6 decimals ERC-20)
- **Cross-Chain & Circle Stack:** Native support for CCTP V2, Circle Gateway, and EURC rails

This connects Arc-based stablecoin settlement directly to real-world payment use cases: moving value into digital dollars, running compliant treasury sweeps without volatile gas overhead, and converting back toward local fiat rails.

---

## Traction

- **$10M+ in cumulative transaction volume** across XentFi's supported infrastructure.
- **Mainnet operations:** XentFi is live on mainnet.
- **Multi-chain infrastructure:** Robust support across major networks, anchored by deep integration with Arc, Ethereum, Base, Arbitrum One, Optimism, Polygon, BNB Chain, and Solana.

---

## Developer Resources

| Resource | Link |
|---|---|
| Main website | https://app.xentfi.com |
| Documentation | https://docs.xentfi.com |
| Quickstart | https://docs.xentfi.com/quickstart |
| API reference | https://docs.xentfi.com/api-reference |
| Authentication | https://docs.xentfi.com/api-reference/authentication |
| API errors | https://docs.xentfi.com/api-reference/errors |
| Development environment | https://docs.xentfi.com/development |
| Sample projects | https://docs.xentfi.com/projects |
| Release notes | https://docs.xentfi.com/release-notes/changelog |
| Dashboard | https://dash.xentfi.com |
| GitHub | https://github.com/xentfi |
| Support | mailto:support@xentfi.com |

### Product Documentation

- [Master wallets](https://docs.xentfi.com/essentials/master-wallets)
- [Customer deposit addresses](https://docs.xentfi.com/essentials/addresses)
- [Payment links and checkout](https://docs.xentfi.com/essentials/payment-links)
- [Automated settlement](https://docs.xentfi.com/essentials/auto-settlement)
- [Transfers and swaps](https://docs.xentfi.com/essentials/transfers-swaps)
- [AML and compliance](https://docs.xentfi.com/essentials/aml-compliance)
- [Webhooks](https://docs.xentfi.com/essentials/webhooks)
- [Security](https://docs.xentfi.com/essentials/security)
- [Asset recovery](https://docs.xentfi.com/essentials/asset-recovery)

### SDKs and Packages

Public developer packages:

- **Agent / MCP SDK:** [`@xentfi/mcp-sdk`](https://www.npmjs.com/package/@xentfi/mcp-sdk) — `npm install @xentfi/mcp-sdk`. Adds policy-governed XentFi wallet and payment tools to MCP-compatible agent runtimes. [Source repository](https://github.com/xentfi/xentfi-mcp-server).
- **x402 payment facilitator:** [`@xentfi/x402-facilitator`](https://www.npmjs.com/package/@xentfi/x402-facilitator) — `npm install @xentfi/x402-facilitator`. TypeScript package for XentFi's x402 payment facilitator.

---

## Getting Started

1. Create an account through the [XentFi dashboard](https://dash.xentfi.com).
2. Generate sandbox API credentials.
3. Follow the [Quickstart](https://docs.xentfi.com/quickstart) to authenticate and make your first API request.
4. Build and test with the SDKs or REST API, targeting Arc testnet (`5042002`) / mainnet (`5042`).
5. Configure webhooks, validate your integration in the supported test environment, and request production access when ready.

---

## Built for Africa, Designed for Global Corridors

XentFi's initial focus is solving payment and settlement infrastructure challenges across African markets. Its multi-chain and API-first architecture on Arc is designed to support expansion into additional corridors—including the US, Brazil, and Mexico—through local payment integrations, Circle-aligned liquidity partners, and regulatory-compliant operating models.

---

## Contact

- Website: https://app.xentfi.com
- Documentation: https://docs.xentfi.com
- Developer support: dev@xentfi.com
- General support: support@xentfi.com
- X: https://x.com/xentfi
- GitHub: https://github.com/xentfi
- LinkedIn: https://linkedin.com/company/xentfi
