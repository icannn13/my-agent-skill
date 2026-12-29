---
name: crypto-futures-analyzer
description: Complete Crypto Futures Market Analysis & Execution Suite (BTC, ETH, Top Alts). Combines real-time OHLCV market data, RSI (14), EMA (20/50/200), Funding Rates, Open Interest (OI) expansion/contraction analysis, Long vs Short Liquidation maps, Whales vs Retail Long/Short Ratios, and a self-improving trading journal.
---

# 📊 Super-Skill: Crypto Futures Market Analyzer

A unified, high-precision skill for analyzing Crypto Futures markets (Binance, OKX, Bybit, Gate.io), calculating optimal entry setups, and enforcing strict risk management.

---

## 🛠️ Integrated Execution Tools

1. **Futures Data Fetcher Script**: [`execution/crypto_futures_fetcher.py`](file:///c:/agent/execution/crypto_futures_fetcher.py)
   - Features: Multi-exchange API (Binance, OKX, Gate.io fallback), Real-time OHLCV, RSI, EMA, Funding Rate, Open Interest (OI) Change %, Liquidations Map, and Top Traders Long/Short Ratio.

---

## 🎯 Analytical Framework & Entry Rules

### 1. Long Entry Confirmation (Bullish Setup)
- **RSI (14)**: Oversold (< 35) or recovering from oversold with bullish divergence.
- **EMA Crossover**: Price above EMA 20, or EMA 20 crossing above EMA 50 (Golden Cross momentum).
- **Funding Rate**: Negative or near zero (indicates short squeeze potential).
- **Open Interest (OI)**: **OI Meningkat (+)** bersamaan dengan kenaikan harga menandakan **Kontrak Baru Terbuka (Uang Masuk)** mendukung tren Bullish.
- **Order Book Depth**: **Order Book Imbalance Ratio > 1.3x** (Volume Bids / Tembok Beli jauh lebih tebal dibanding Asks/Jual).
- **Whale Sentiment & Liquidations**: Top Traders Long/Short Ratio > 1.2 dan terjadi Short Liquidations.

### 2. Short Entry Confirmation (Bearish Setup)
- **RSI (14)**: Overbought (> 65) or showing bearish divergence.
- **EMA Crossover**: Price below EMA 20, or EMA 20 crossing below EMA 50 (Death Cross momentum).
- **Funding Rate**: Excessively positive (indicates long liquidation risk).
- **Open Interest (OI)**: **OI Meningkat (+)** saat harga turun menandakan posisi Short baru mendominasi.
- **Order Book Depth**: **Order Book Imbalance Ratio < 0.7x** (Volume Asks / Tembok Jual jauh lebih tebal dibanding Bids/Beli).
- **Whale Sentiment & Liquidations**: Top Traders Long/Short Ratio < 0.8 dan terjadi Long Liquidations.

## 🎭 Trading Strategy Modes

### ⚡ 1. Mode Scalping (Intraday Scalping)
- **Timeframe Minimal**: `15m` *(User Rule: Never use 1m or 5m timeframes!)*
- **Karakter**: Cepat & Terukur. Target profit 1% - 3%, Stop Loss terukur.
- **Fokus Utama**: Lonjakan Volume 15m, EMA 20/50 momentum, **Order Book Imbalance Ratio (> 1.3x)**, dan RSI 14 (15m).
- **Kapan Masuk**: Saat Order Book Bids/Asks berpihak pada tren & OI bertambah pada konfirmasi candle 15m.


### 📈 2. Mode Day Trading / Intraday (Seimbang)
- **Timeframe Ideal**: `15m`, `1h`
- **Karakter**: Moderat & Terukur. Target profit 2% - 5%, R:R ratio min 1:2.
- **Fokus Utama**: EMA 20/50 Crossover, RSI 14 divergence, Funding Rate sentiment.

## 🧮 Leverage & Liquidation Calculator Rules

When the user specifies their Margin ($), Entry Price, Position (Long/Short), and Leverage (e.g. 10x - 50x):

### 1. Leverage Advisory Guidelines
- **Low-Medium Leverage (5x - 10x)**: Recommended for **Swing Trade (4H/1D)** or high-volatility events. Prevents premature liquidation from sudden wicks/whipsaws.
- **High Leverage (20x - 50x)**: Allowed for **Scalping (Minimal TF 15m)** with strict tight Stop Loss. Never recommended for swing holds due to high liquidation sensitivity.


### 2. Liquidation Distance Formula & Risk Warnings
- **Estimated Liquidation Distance (%)**: $\approx \frac{100\%}{\text{Leverage}}$ (adjusted for maintenance margin ~0.5%).
  - Example at **10x**: Liquidation is $\approx 9.5\%$ away from Entry.
  - Example at **20x**: Liquidation is $\approx 4.7\%$ away from Entry.
  - Example at **50x**: Liquidation is $\approx 1.8\%$ away from Entry (⚠️ **HIGH DANGER: Extremely Close!**).

### 3. Liquidation Safety Status:
- 🟢 **SAFE**: Liquidation distance > 8% away from Entry.
- 🟡 **MODERATE**: Liquidation distance 3% - 8% away from Entry.
- 🔴 **HIGH LIQUIDATION DANGER**: Liquidation distance < 2.5% away from Entry (Single 1m candle wick can liquidate position!).



---

## 📈 Learning & Self-Improvement Journal (Winning Setup Memory)

> **Continuous Improvement Rule:** Whenever the user confirms a trade setup hit Target Profit (TP) or failed (SL), record the strategy pattern below. In future analyses, prioritize setups that have a proven high win-rate!

### Proven Winning Setups (Learned Patterns)
- *Pattern 1: RSI 1H oversold (< 35) + Price touching EMA 200 + Negative Funding Rate + Open Interest (+) + Whales LSR > 1.3.*

### Failed Setups / Edge Cases to Avoid
- *Avoid opening Longs when Funding Rate > 0.05% during EMA 200 rejection.*

---

## 🚀 How to Execute Reports
Deliver a clear, structured report in Indonesian:
1. **Live Market Data Summary** (Current Price, Mark Price, 24h High/Low)
2. **Technical Indicator Status** (RSI 14, EMA 20/50/200)
3. **Open Interest & Sentiment Analysis** (OI Change %, Liquidation Map, Whales vs Retail Ratio)
4. **Market Bias** (Strong Bullish / Weak Bullish / Neutral / Bearish)
5. **Actionable Trade Plan** (Entry Zone, Stop Loss, Take Profit 1 & 2, Risk-to-Reward Ratio)
