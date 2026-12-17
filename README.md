# STS Trading Tools

Live trend screeners that run in your browser, and free TradingView indicators (Pine Script v6).

**[Open the website](https://finland93.github.io/GemHunter/)**

[![Bitcoin screener](assets/preview.png)](https://finland93.github.io/GemHunter/screeners/btc-dashboard.html)

| Tool | What it is |
|---|---|
| **[Screener dashboard](https://finland93.github.io/GemHunter/screener-dashboard.html)** | **Search any symbol** and see its trend, four charts and STS signals on one page. |
| [Live screeners](#live-screeners) | 17 web pages with a live price, trend and four charts. No account needed. |
| [STS](#sts-indicator) | **The recommended TradingView indicator.** Signals, trend and market hours. |
| [GemHunter v4](#legacy-indicator-gemhunter-v4) | Older trend indicator, still available. |
| [MACD+](#companion-macd-integration-macd) | Older MACD companion for GemHunter. |

> Educational tools, not financial advice. No indicator can predict the market reliably.

---

# Screener Dashboard

**[Open the dashboard](https://finland93.github.io/GemHunter/screener-dashboard.html)**

Type a symbol or a name, for example `AAPL`, `tesla`, `BTC` or `brent`, and press Enter. The page changes the market without reloading.

- **Symbols:** cryptocurrencies, US stocks and ETFs, metals, oil and natural gas that are listed on Binance futures, more than 700 in total.
- **STS signals** on every chart: BUY / SELL, early turns, ATR lines and the trend background, with the same rules and default settings as the TradingView indicator. The **STS SIGNALS** button turns them on and off. They are information about the trend, not orders to buy or sell.
- **Both Fear & Greed meters:** stocks and crypto.
- **Direct links:** add the symbol to the address, for example [`screener-dashboard.html#AAPL`](https://finland93.github.io/GemHunter/screener-dashboard.html#AAPL).
- **New listings** can show *NOT ENOUGH DATA* for the long term trend until there are 120 days of history.

Signals can differ slightly from TradingView, because the prices come from a different source.

---

# Live Screeners

| Market | Screeners |
|---|---|
| Metals | [Gold](https://finland93.github.io/GemHunter/screeners/xauusd-dashboard.html) · [Silver](https://finland93.github.io/GemHunter/screeners/xagusd-dashboard.html) |
| Crypto | [BTC](https://finland93.github.io/GemHunter/screeners/btc-dashboard.html) · [ETH](https://finland93.github.io/GemHunter/screeners/eth-dashboard.html) · [SOL](https://finland93.github.io/GemHunter/screeners/sol-dashboard.html) · [XRP](https://finland93.github.io/GemHunter/screeners/xrp-dashboard.html) · [BNB](https://finland93.github.io/GemHunter/screeners/bnb-dashboard.html) · [HYPE](https://finland93.github.io/GemHunter/screeners/hype-dashboard.html) |
| Stocks | [NVDA](https://finland93.github.io/GemHunter/screeners/nvda-dashboard.html) · [TSLA](https://finland93.github.io/GemHunter/screeners/tsla-dashboard.html) · [PLTR](https://finland93.github.io/GemHunter/screeners/pltr-dashboard.html) · [AMD](https://finland93.github.io/GemHunter/screeners/amd-dashboard.html) · [HOOD](https://finland93.github.io/GemHunter/screeners/hood-dashboard.html) · [AVGO](https://finland93.github.io/GemHunter/screeners/avgo-dashboard.html) · [MU](https://finland93.github.io/GemHunter/screeners/mu-dashboard.html) · [RKLB](https://finland93.github.io/GemHunter/screeners/rklb-dashboard.html) · [MSTR](https://finland93.github.io/GemHunter/screeners/mstr-dashboard.html) |

**Each screener shows**

- **Short term trend:** five indicators (MACD, RSI, RSI MA, EMA 20/50 and EMA 200) on the 1 min, 5 min, 30 min and 1 hour charts, 20 votes in total.
- **Long term trend:** the same indicators on the 4 hour and daily charts (no EMA 200 on the daily chart), and the direction of the last 20, 60 and 120 days, 12 votes in total.
- **Strength:** STRONG, MODERATE or WEAK tells how many indicators agree. **It is not a probability.**
- **Four charts:** 1 min, 5 min, 15 or 30 min, and 1 or 4 hours. Changing a chart does not change the trend.
- **Market hours** and **Fear & Greed** for information only. They do not affect the trend.
- **FULLSCREEN** shows only the four charts, which is handy with several monitors.

The trend uses closed candles only and updates automatically.

**Data:** candles from Binance futures, shifted to the spot price with the Hyperliquid oracle. Fear & Greed from alternative.me (crypto) and CNN (stocks). The page does not get data in countries where Binance is blocked. Stock prices also move outside New York trading hours, so they can differ from other charts. Charts by [TradingView Lightweight Charts](https://github.com/tradingview/lightweight-charts).

---

# STS Indicator

**Scalping Trend & Sessions (STS)** is a standalone TradingView indicator for trend, signals and market hours. Source: [sts.pine](https://github.com/Finland93/GemHunter/blob/main/sts.pine)

## Install

1. Open the [source code](https://github.com/Finland93/GemHunter/blob/main/sts.pine) and copy all of it.
2. Open a chart in [TradingView](https://www.tradingview.com/chart/) and open the **Pine Editor**.
3. Paste the code, click **Add to chart** and save.

## How to Read It

| On the chart | Meaning |
|---|---|
| **BUY** / **SELL** label | Confirmed: the slower ATR line and the KER trend point the same way. They always alternate. |
| Small triangle | Early: the faster ATR line turned. By default only in the direction of the trend. |
| Green / red background | KER trend up / down. |
| Dashed vertical line | A market opens or closes. |

**Signals appear only after the candle has closed**, so a printed signal does not disappear. The lines themselves still move while the candle is open.

## Settings

| Setting | Default | What it does |
|---|---:|---|
| ATR Period | 10 | Length of the ATR |
| Early Line (x ATR) | 0.8 | Smaller = faster and more markers |
| Confirmed Line (x ATR) | 1.6 | Larger = slower and fewer signals |
| Early Signals | With trend only | All, with trend only, or off |
| KER Main / Fast Lookback | 14 / 7 | Length of the trend measurement |
| Trend Entry / Reversal Threshold | 0.25 / 0.16 | Larger = the trend changes less often |
| Hide Lines Above Timeframe | 15 min | Hides market lines on longer timeframes |

## Market Hours

| Market | Local time |
|---|---|
| Tokyo | 9:00–15:30 |
| London | 8:00–16:30 |
| New York FX | 8:00–17:00 |
| US stocks | 9:30–16:00 |

Daylight saving time is automatic. Holidays and short days are built in from late 2026 to the end of 2027 (US holidays for all of 2026) and can be edited in the settings.

## Alerts

Right-click the chart, choose **Add alert**, pick **STS** as the condition and use **Once Per Bar Close**. Available: confirmed BUY and SELL, early buy and sell, trend turned UP and DOWN. If you used alerts in the previous version, create them again.

## Credits

- **[Triex](https://github.com/Triex/TriexDev-SuperBuySellTrend-TradingView-Trend-Indicator):** the original Super Buy & Sell Trend ATR lines. The licence text is at the top of `sts.pine`.
- **Finland93:** KER trend, confirmed signals, market hours, tables and alerts.

---

# Legacy Indicator: GemHunter v4

**GemHunter** is an earlier-generation free Pine Script **v6** indicator for TradingView that classifies the market into **bullish**, **bearish**, and **neutral** regimes. It combines **EMA alignment**, **MACD momentum**, and **RSI strength**, adds an optional **ADX/DMI trend-strength filter**, and confirms everything against a **higher timeframe** — so you spend less time staring at chop and more time on charts that are actually trending.

It ships with a companion oscillator, **MACD Integration (“MACD+”)**, for momentum, multi-timeframe confirmation, and divergence.

> **Legacy status:** GemHunter remains available as an alternative and its original functionality and documentation are retained below. However, STS is the recommended primary indicator in this repository because it combines its main functionality into one standalone script.

> Educational tool, not financial advice. It gives you **trend context and alerts** — not guaranteed entries. Always confirm with price action and your own risk management.

---

## What You See on the Chart

| On the chart | What it means |
|---|---|
| **Teal line** | EMA 50: the average price of about the last 50 candles. Reacts faster. |
| **Orange line** | EMA 200: the slower average, the bigger direction. Teal above orange usually means an uptrend, below it a downtrend. |
| **Green / red / gray background** | Trend up / trend down / no clear trend. |
| **Bull ▲ / Bear ▼** | The trend turned up / down at this candle. It is not an order to buy or sell. |
| **Boxes** | Support and resistance: price areas where the price has turned before. Green box = below the price (support), red box = above it (resistance). |
| **1x, 2x, 8x next to a box** | How many times the price has turned in that area. A bigger number means a more tested level. |
| **Two numbers after the name** | The current prices of the teal and the orange line. |

| In the tables | What it means |
|---|---|
| **Higher TF** | Trend on a higher timeframe, 4 hours by default. |
| **This chart** | Trend on the timeframe you are looking at. |
| **ADX strength** | How strong the trend is, not its direction. Green (18 or more) = strong enough, orange = weak. |
| **Trend now / Lasted, bars** | The current trend and how many candles it has lasted. On a 1 min chart 50 bars = 50 minutes. |
| **Avg uptrend / downtrend, bars** | Average length of past trends in candles. It does not tell when the current trend ends. |

You can also hold the mouse over the blue table cells and the box numbers to read the same explanations on the chart.

## What GemHunter Does

- **Tints the chart background** by regime: green (bullish), red (bearish), gray (neutral).
- **Marks regime flips** on the chart with ▲ *Bull* / ▼ *Bear* triangles so reversals are easy to spot.
- **Draws support & resistance zones** from confirmed swing pivots, merges nearby ones, and labels each with a touch count — so you see which levels actually matter.
- **Shows three compact tables**: higher-timeframe vs chart status + live ADX, average up/down trend durations, and the current regime with its bar count.
- **Filters noise** with EMA-separation (ATR), slow-EMA slope, RSI hysteresis, MACD-histogram strength, a debounce, and a minimum hold time — all tunable.
- **Confirms against a higher timeframe** without repainting (values update only when the HTF bar closes).
- **Fires alerts** on regime flips and on chart/HTF bull-bear transitions, so you can screen a whole watchlist instead of watching one chart.

---

## Quick Start

1. Open [TradingView](https://www.tradingview.com/) and load the symbol and timeframe you want.
2. Open the **Pine Editor** (bottom panel).
3. Paste in the [GemHunter script](https://github.com/Finland93/GemHunter/blob/main/GemHunter/gemhunter.pine).
4. Click **Add to Chart**, then save it to your account for reuse.
5. (Optional) Repeat with the [MACD Integration script](https://github.com/Finland93/GemHunter/blob/main/GemHunter/MACD-integration.pine) — it opens in a separate pane.

---

## Inputs Reference

### Trend Engine (EMA + MACD + RSI)
- **EMA Fast / EMA Slow** — the two trend EMAs (default 50 / 200). Fast = responsiveness, Slow = macro bias.
- **RSI Length / Bull / Bear Thresholds** — momentum band (default 14, 55 / 45).
- **MACD Fast / Slow / Signal** — classic MACD (12 / 26 / 9).
- **Votes Needed (of 3)** — how many of EMA / MACD / RSI must agree (default 2). Set to 3 for the strictest, fewest signals.
- **Bars to Confirm Regime** — a raw signal must persist this many bars before it counts (debounce, default 3).

### Noise Filters (Anti-Chop / Hysteresis)
- **Min EMA Separation (×ATR)** — EMAs must be this far apart, in ATRs, to count as trending. Higher = fewer chop flips.
- **EMA Slow Slope Lookback / Min Slope (×ATR)** — the slow EMA must have moved this many ATRs (default 0.3 in 20 bars). Works the same way on every market and timeframe. Filters flat, sideways markets.
- **RSI Hysteresis (±)** — widens the RSI bands so price has to commit before a flip.
- **MACD Hist Strength (Window / ×StDev)** — the MACD histogram must exceed this many standard deviations to count. Filters weak momentum.
- **Require ADX Trend Strength** *(new)* — blocks signals when ADX is weak or +DI/−DI disagree with the trade side. Excellent for cutting ranges. Default **on**; turn off to revert to pure voting.
- **ADX / DI Length, ADX Smoothing, ADX Min Threshold** — DMI settings (default 14 / 14 / 18). Typical threshold 18–25; higher = only strong trends pass.

### Higher Timeframe Confirmation
- **Enable HTF Confirmation** — on by default.
- **HTF** — the higher timeframe to check (e.g. `60`, `240`, `D`, `W`). It must be higher than the chart timeframe. Otherwise the check is off and the table shows *Off (HTF too low)*.
- **HTF Mode**
  - *Display Only* — show HTF status, don’t filter.
  - *Filter* — block chart signals that fight the HTF (default).
  - *Strict* — require full chart + HTF agreement.

### Background & Signals
- **Background Uses** — drive the tint from `LTF` (chart only), `Gated` (chart after HTF gating, default), or `HTF` (higher timeframe only).
- **Min Bars to Hold Trend** — the regime can’t flip again until this many bars pass since the last flip.
- **Bars Until Neutral** — the regime returns to Neutral when its conditions have been missing this many bars in a row (default 10).
- **Show Flip Markers** — the ▲/▼ regime-change triangles (default on).

### Support & Resistance
- **Show S/R Zones** — draw the pivot-based zones (default on).
- **Pivot Left / Right** — bars on each side that define a swing (default 15 / 15). Larger = stronger, fewer levels, but each appears later (this lag is confirmation, not repainting).
- **Max Levels Kept** — once this many zones exist, the oldest un-retested one is dropped (default 8).
- **Zone Half-Width (×ATR)** — zone thickness as a multiple of ATR (default 0.25).
- **Merge Distance (×ATR)** — a new pivot this close to an existing zone reinforces it (touch count +1) instead of drawing a duplicate (default 0.5).
- **Extend Right / Show Touch Count** — project zones forward and label each with how many times they’ve been tested.

### Style
- Background tint, tables, EMAs, and optional MACD zero-line dots can each be toggled.

---

## How to Read It

**1. Background colour — the headline bias.** Green favours longs, red favours shorts/hedges, gray means no clear edge.

**2. Flip markers — the moment it changed.** A green ▲ *Bull* prints when the regime turns up; a red ▼ *Bear* when the regime turns down. These are the events worth reacting to.

**3. Tables.** Explained in [What You See on the Chart](#what-you-see-on-the-chart).

**4. Support & resistance zones.** Green zones are support (price above), red zones are resistance (price below); a level that breaks flips colour automatically, the way old support becomes new resistance. The number on each zone is its touch count — higher means a more significant, more-tested level. Watch for reactions at zones, and treat a close *through* a strong zone (with the regime agreeing) as a breakout.

**5. Align with the higher timeframe.** In *Filter* or *Strict* mode the strongest reads are when chart and HTF agree (e.g. chart background green + `HTF: Bullish`).

**6. Combine with price action.** GemHunter gives context; entries are stronger with confluence — support/resistance breaks, candle patterns, volume.

---

## Tuning Guide

**Seeing too many flips in a range?** Increase *Bars to Confirm Regime*, *Min EMA Separation*, or *Min Bars to Hold Trend*, keep *Require ADX* on, and/or raise *Votes Needed* to 3.

**Crypto / volatile assets:** consider slightly shorter EMAs, a wider ATR separation, and ADX on — volatile markets fake out narrow filters.

**Stocks / forex:** the defaults (50 / 200 EMA, RSI 14, ADX 18) are a sensible starting point.

Always backtest parameter changes on the specific symbol and timeframe you trade.

---

## Alerts

The script defines named alert conditions, so they show up directly in TradingView’s alert dialog:

1. Right-click the chart (or use the top toolbar) → **Add Alert**.
2. Under **Condition**, pick **GemHunter** and choose one:
   - ▲ Flip to Uptrend / ▼ Flip to Downtrend
   - LTF Bullish (gated) / LTF Bearish (gated)
   - HTF turned Bullish / HTF turned Bearish
   - Broke a Level up / Broke a Level down (price closes past the far edge of an S/R zone)
3. Set the trigger to **Once Per Bar Close** to match the non-repainting logic, and save.

Each alert message includes the ticker and interval, so the same alert works across an entire watchlist.

---

## Companion: MACD Integration (“MACD+”)

GemHunter already uses MACD internally; **MACD+** is a separate, deeper momentum layer you can run in its own pane.

**What you see on the chart**

| On the chart | What it means |
|---|---|
| **Purple line** | MACD: the difference between a fast and a slow average of the price. Rising = the price is gaining upward speed. |
| **Blue line** | Signal line: a smoothed, slower copy of the purple line. |
| **Dashed line** | Zero. Above it the fast average is above the slow one, below it the other way round. |
| **Green dot** | The purple line crossed above the blue one: momentum turned up. |
| **Red dot** | The purple line crossed below the blue one: momentum turned down. |
| **Green / red columns** | The distance between the lines. Bright = growing, faded = shrinking. |
| **DIV** (off by default) | The price made a new high or low but the MACD did not, so the move may be losing strength. |
| **MACD** in the table | Uptrend = purple above blue and above zero. Downtrend = below both. Otherwise Neutral. |
| **Higher TF** in the table | The same on a higher timeframe, if you choose one in the settings. A dash means it is not in use. |

Crosses are common when the price moves sideways, so do not use a dot alone.

**What it adds**
- **Selectable smoothing** — EMA, DEMA, TEMA, RMA, or Ehlers **SuperSmoother** (default). SuperSmoother gives low lag with little noise; pick EMA for a textbook MACD.
- **Volume-aware MACD (optional)** — scales the MACD by relative volume and safely ignores instruments that have no volume (no division-by-zero).
- **Multi-timeframe confirmation** — require crosses to agree with a higher timeframe’s MACD.
- **Four-colour histogram** — always MACD minus signal; bright when momentum is expanding, faded when it’s fading, so you can read strength at a glance.
- **Divergence detection** — optional markers drawn on the MACD line at the pivot. They appear 5 bars late, because a pivot is known only afterwards.
- **Trend label** — a live `Uptrend / Downtrend / Neutral` tag plus the MTF state.
- **Built-in alerts** — bullish/bearish cross and bullish/bearish divergence (under **Condition: MACD+**).

**Using it with GemHunter**
1. Add MACD+ beneath GemHunter and match the Fast/Slow/Signal settings for consistency.
2. Treat a MACD+ cross **in the direction of GemHunter’s background** as confirmation.
3. Watch for divergence as an early heads-up before the regime itself flips.
4. Use the MTF row to keep lower-timeframe trades on the right side of the larger trend.

**Strongest setups** tend to line up: GemHunter background green/red, a MACD+ cross the same way, and no opposing divergence.

---

## Educational References

- [MACD – Investopedia](https://www.investopedia.com/terms/m/macd.asp)
- [RSI – Investopedia](https://www.investopedia.com/terms/rsi.asp)
- [EMA – Investopedia](https://www.investopedia.com/terms/ema.asp)
- [ADX / DMI – Investopedia](https://www.investopedia.com/terms/a/adx.asp)
- [Support & Resistance](https://www.investopedia.com/terms/s/support.asp)
- [Divergence Trading](https://www.investopedia.com/terms/d/divergence.asp)

---

## Disclaimer

> The screeners, STS, GemHunter and MACD Integration are **educational tools**, not financial advice.
> Trading and investing involve risk, and you are responsible for your own decisions.
> Backtest and adjust the settings for your strategy, and seek professional advice if needed.

---

## License

[Mozilla Public License 2.0](LICENSE). The ATR lines in `sts.pine` are based on code by Triex under its own licence, included in the file.
