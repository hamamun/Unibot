# PROJECT SPECIFICATION: ALGOBOT

> Key requirements live in this file. Long-form implementation rules live in **Algobot spec details.md** and are referenced by section (e.g. `Algobot spec details.md → §1 Symbol Info`).

## A. FIXED REQUIREMENTS (NEVER CHANGE WITHOUT ASKING)
- Application Name: Unibot
- Platform: MetaTrader 5 (MT5) Terminal — Native MQL5
- Account Mode: Retail hedging only. At initialization, read `AccountInfoInteger(ACCOUNT_MARGIN_MODE)`; if it is not `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING`, return `INIT_FAILED` (netting and exchange accounts are blocked).
- Detect Account Number and Account Type: account number from `AccountInfoInteger(ACCOUNT_LOGIN)`; account type from `ACCOUNT_TRADE_MODE` = Demo / Contest / Real.
- Detect Server Time: `TimeTradeServer()` for the current server clock; `TimeGMT()` is based on the PC clock, not broker server time.
- Attachment: any symbol; any chart timeframe, but trading allow only on M5 / M15 / M30 — other timeframes Algobot panel show "Out of Range.. Return to M5/M15/M30"
- About Symbol (`_Symbol`): resolve **Name** (`_Symbol` exact, broker suffix kept), **Type** (fixed 8-category set), **Market State** (`Open` / `Closed`, vs `TimeTradeServer()`), and **Spread** (live, points). Exact rules: see `Algobot spec details.md` → §1 Symbol Info.
- Detect Trend: (1) **Direction** (`Up` / `Down` / `Sideways`), (2) **Structure Quality** (`Calm` / `Choppy`), (3) **Pace** (`Slow` / `Fast`). Exact rules: see `Algobot spec details.md` → §2 Market State & Pace Detection.
- Detect Reversal Candle: detect a reversal candle by reading candle **Shape** (reversal candle family) and candle **Position** (market edge) only, then track `Candidate` → `Confirmed` / `Failed` / `Expired`; a `Confirmed` event reads §2 context as warning/input and never overrides §2 `Direction`. Exact rules: see `Algobot spec details.md` → §3 Reversal Candle Detection.
- Forecast Engine : after a reversal event is `Confirmed`, open one forecast per timeframe with fixed invalidation, a near seed TP, at most 2 structure-proven single-TP extensions, a learned lifespan (up to N closed bars), and lifecycle `Active` → `Completed` / `Failed` / `Retired`; never changes §2 `Direction`. Exact rules: see `Algobot spec details.md` → §4 Forecast Engine.


\ working on above




it got symbol its type, market condition, spread, trend 
what will detection do once forecast active

Unibot will recognize a reversal candle much like a person reading a chart: first ask “is the candle in the right place?”, then ask “does the candle look like a rejection?”



\- AutoTrading Input: User input `AutoTrading` (`bool`, default `false`). When `false`, Algobot operates in \*\*Forecast-Only Mode\*\* (computes and displays forecasts, dynamic TP updates, and retirements, and \*\*never\*\* places market or limit orders). Orders are placed \*\*only\*\* when `AutoTrading = true`.

\- Risk Bypass Input: User input `Risk Bypass` (`bool`, default `false`). When `false`, all account-balance maximum risk rules and risk gates apply; when `true`, Algobot ignores all risk calculations/blocks and places the order \*\*if `AutoTrading = true`\*\* (if `AutoTrading = false`, Algobot still only forecasts).



\- Trade Limit: Maximum 1 active trade per timeframe per symbol (across M5, M15, and M30)

\- Candle-Driven Detection Pipeline (Fixed Sequence on Candle Read):


\- 




\- Candle-Led Reversal \& Forecast Engine (Core Priority):

&#x20; 1. \*\*Candle Base + Indicator Confirmation:\*\* Candle structure and location drive the read first; indicators confirm validity rather than replacing candle reading.

&#x20; 2. \*\*Combined Entry \& Stop-Loss:\*\* Entry price and Stop-Loss are determined together from candle structure and confirming indicators.

&#x20; 3. \*\*Single Dynamic Take-Profit:\*\* Uses \*\*only one Take-Profit\*\* (no TP2). The target is realistic and achievable, and dynamically adjusts as market movement/pace changes on each closed bar.

&#x20; 4. \*\*Indicator-Measured Lot Size \& Risk Gate:\*\* Calculates lot size from account balance, maximum risk, and indicator/volatility outcomes; clamps to and explicitly declares the symbol's minimum supported lot (`SYMBOL\_VOLUME\_MIN`) when below minimum. When `Risk Bypass = true`, ignores all risk calculations/blocks and allows trade execution if `AutoTrading = true`.

&#x20; 5. \*\*Forecast Duration:\*\* Every forecast provides an expected duration/time window for the projected move.

\- Order Type \& Execution Rules:

&#x20; 1. \*\*Market vs. Limit Placement (`AutoTrading = true` only):\*\* Based on the forecast, if `AutoTrading = true`, Algobot places either a market order or a limit order; if `AutoTrading = false`, Algobot outputs the forecast on the HUD/chart without placing orders.

&#x20; 2. \*\*Limit Order Lifecycle:\*\* When a limit order is active, on each closed bar Algobot re-checks the forecast: if the forecast changes enough, the limit order is closed/canceled and replaced with a fresh one; if roughly 40%–50% of the forecast duration passes without filling, the limit order is closed/canceled; and as the forecast updates, the limit order's TP is dynamically adjusted alongside it.

&#x20; 3. \*\*Market Order Same-Candle \& Old-Forecast Lock:\*\* For market orders, once a trade closes, Algobot \*\*never\*\* places a new trade on the \*\*same candle\*\* or on an \*\*old forecast\*\*.

\- Forecast Retirement / Expiration Conditions:

&#x20; 1. Market did not meet the forecast.

&#x20; 2. Before TP is reached or duration expires, the market flips.

&#x20; 3. The user manually closes an open trade, retiring/expiring the related forecast.

&#x20; 4. Market enters a dilemma against the forecast, moves counter to the forecast, or weakens by roughly 50% relative to the expected move.

\- Trade Closure Conditions:

&#x20; 1. Whenever a forecast expires/retires for any of the reasons above, related active trades (both market and limit orders) close/cancel.

&#x20; 2. TP or SL is hit.

&#x20; 3. Forecast duration expires.


