---
name: degen-memecoin-scanner
description: Complete Degen Meme Coin & On-Chain Intelligence Suite (Solana, Base, BSC, Ethereum). Combines DexScreener scanning, GMGN.ai API analytics, Smart Money & KOL tracking, Holder/Cabal structure analysis, Rat Trader detection, 5-Min Trending Token radar, Token Security Audit, Portfolio P&L tracking, and DEX Trading.
---

# 🏴‍☠️ Super-Skill: Degen Meme Coin & On-Chain Intelligence

A unified, all-in-one skill for Degen meme coin analysis, on-chain smart money tracking, insider/cabal detection, and trading execution across Solana, Base, BSC, and Ethereum.

---

## 🛠️ Integrated Execution Tools

1. **GMGN CLI Tool**: `gmgn-cli` (v1.5.7+, authenticated with GMGN API Key)
2. **Local DEX Scanner Script**: [`execution/gmgn_market_scanner.py`](file:///c:/agent/execution/gmgn_market_scanner.py)
3. **Local Degen Fetcher**: [`execution/degen_memecoin_fetcher.py`](file:///c:/agent/execution/degen_memecoin_fetcher.py)

---

## 🔍 Core Capabilities & Commands

### 1. Token Deep Dive, Security Audit & Smart Money Exposure
> Command: `gmgn-cli token info --chain <sol|base|bsc|eth> --address <TOKEN_ADDRESS>`
> Local Tool: `python execution/gmgn_market_scanner.py info <TOKEN_ADDRESS>`

- **Price, Liquidity & Market Cap (FDV)**
- **FDV / Liquidity Ratio Audit**: Alert if > 20x.
- **Developer Status (`dev`)**: 
  - `creator_hold` (Dev holding) vs `creator_close` (Dev dumped 100% / CTO potential).
  - Dev's historic ATH token record (`ath_token_info`).
- **Wallet Tag Breakdown (`wallet_tags_stat`)**:
  - `smart_wallets`: Count of profitable Smart Money traders.
  - `renowned_wallets`: Count of KOL / Influencer wallets.
  - `rat_trader_wallets`: Count of Insider / Rat Traders.
  - `sniper_wallets`: Count of Sniper Bots at launch.
  - `bundler_wallets`: Count of bot-bundled buys.

### 2. Holder & Cabal Structure Analysis
> Command: `gmgn-cli token holders --chain <chain> --address <TOKEN_ADDRESS>`
> Tag Filter: `gmgn-cli token holders --chain <chain> --address <address> --tag <smart_degen|rat_trader|sniper|renowned>`

- Top 10 Holders concentration rate (Alert if > 50%).
- Detection of Rat Traders, Snipers, and Bundled Cabal wallets.

### 3. 5-Min Trending Tokens & Market Radar
> Local Tool: `python execution/gmgn_market_scanner.py trending <solana|base>`
> Command: `gmgn-cli market trending --chain <chain>`

- Scans 5-minute volume surges & real-time transaction activity before listing on major sites.

### 4. Smart Money & KOL Live Tracking
> Command: `gmgn-cli track activity --chain <chain>`
> Command: `gmgn-cli portfolio --address <WALLET_ADDRESS>`

- Tracks real-time buy/sell trades from top Smart Money & Influencer wallets.
- Analyzes any wallet's Win Rate %, Realized/Unrealized P&L, and trade history.

### 5. DEX Trading & Token Launch (Optional Execution)
> Command: `gmgn-cli swap --chain <chain> --address <address> --amount <amount>`
> Command: `gmgn-cli launch --chain <chain> --name <name> --symbol <symbol>`

---

## 🏴‍☠️ Learning & Self-Improvement Journal (Winning Degen Patterns)

> **Continuous Improvement Rule:** Whenever a Degen trade call succeeds or hits target profit, log the token metrics (Liquidity, FDV/Liquidity ratio, Smart Money count, Chain) below to continuously refine future gem detection!

### Proven Winning Degen Patterns
- *Pattern 1: Token with CTO flag (dev_close) + Smart Money > 20 + Top 10 Holder Rate < 25% + FDV/Liquidity < 8x.*

### Blacklisted / High-Rug Risk Patterns
- *Avoid tokens with FDV/Liquidity ratio > 25x or 5m Sell volume > 3x Buy volume.*

---

## 🚀 How to Execute Reports
Deliver a structured GMGN-formatted report in Indonesian:
1. **Token Summary & DEX Metrics** (Price, FDV, Liquidity, 5m/1h Volume)
2. **Developer & Security Audit** (Dev balance status, CTO flag, Renounced status)
3. **Smart Money & Cabal Breakdown** (Smart Money count, KOL count, Rat Traders, Bundlers, Snipers)
4. **Safety Score & Risk Assessment** (Low Risk / Moderate Risk / High Degen Danger)
5. **Actionable Trading Recommendation & Caution Notes**
