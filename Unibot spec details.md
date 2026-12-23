# ALGOBOT SPEC DETAILS

> Long-form rules for **Algobot spec file.md**. Spec items reference this file as `Algobot spec details.md → §N <Section>`. Section numbers are stable: append new sections, never renumber.

## §1 Symbol Info

Ref: spec file → Fixed Requirements → **About Symbol (`_Symbol`)**. Used by: Detection Pipeline steps 1–3, Self-Configuring Parameters.
Resolve in `OnInit()` for `_Symbol`; cache in a global symbol-info struct.

### 1.1 Name

- **Trading name** = `_Symbol` exact (broker prefix/suffix kept). Use it for all `SymbolInfo*`, `CopyRates`, `CopyBuffer`, and order calls.
- **Normalized core** (for §1.2 matching only; never mutate `_Symbol`): uppercase → strip leading `#`/`!` → strip trailing broker suffixes repeatedly (`.a .m .pro .raw .cash .ecn -ECN _i`, trailing `m`) → remove `/ - _ .` and spaces for pair matching.

### 1.2 Type — 8 fixed categories

`Forex` | `Metals/Mining` | `Energies` | `Indices` | `Crypto` | `Stocks/Equities` | `Commodities/Agriculture` | `Other/Unclassified`

| Category | Includes | Example tickers |
|---|---|---|
| `Forex` | fiat currency pairs | EURUSD, GBPUSD, USDJPY |
| `Metals/Mining` | precious/industrial metals | XAUUSD, XAGUSD, XPTUSD, COPPER |
| `Energies` | oil, gas | WTI, USOIL, UKOIL, NATGAS |
| `Indices` | stock-index CFDs/futures | US30, NAS100, SPX500, GER40, JP225 |
| `Crypto` | crypto / crypto CFDs | BTCUSD, ETHUSD, SOLUSD |
| `Stocks/Equities` | single-stock CFDs, shares | AAPL, TSLA, MSFT |
| `Commodities/Agriculture` | softs, agriculture | COFFEE, COCOA, CORN, WHEAT |
| `Other/Unclassified` | fallback — nothing matched | — |

**Precedence (first match wins):**

1. **Ticker tables** (data arrays in one place, broker-extensible) on normalized core, order: `Metals/Mining` → `Energies` → `Indices` → `Crypto` → `Stocks/Equities` → `Commodities/Agriculture` → `Forex`.
   `Forex` match = 6-letter core with both 3-letter halves in ISO fiat list (`USD EUR GBP JPY CHF AUD NZD CAD HKD SGD ZAR TRY MXN NOK SEK PLN CZK HUF CNH …`).
2. **`SYMBOL_TRADE_CALC_MODE`**: `CFDCRYPTO`→`Crypto`; `CFDINDEX`→`Indices`; `EXCH_STOCKS`/`EXCH_STOCKS_MOEX`→`Stocks/Equities`; `FOREX`/`FOREX_NO_LEVERAGE`→`Forex` (only after step 1 — XAUUSD often reports FOREX); `CFD`/`CFDLEVERAGE`/`FUTURES`/`EXCH_FUTURES`→continue.
3. **Metadata**: `SYMBOL_BASIS` ticker → step 1 tables. `SYMBOL_PATH` keyword match: `forex|fx|currencies`→Forex, `metal|gold|silver|mining`→Metals/Mining, `energ|oil|gas`→Energies, `indices|index|indexes`→Indices, `crypto|digital`→Crypto, `shares|equities|stocks`→Stocks/Equities, `commodit|agricultur|softs`→Commodities/Agriculture. Same keywords on `SYMBOL_CATEGORY`/`SYMBOL_SECTOR_NAME`/`SYMBOL_INDUSTRY_NAME` when non-empty.
4. **Fallback** → `Other/Unclassified`; never guess.

**Rules:** resolve once in `OnInit()` (re-evaluate only on re-init/symbol change); log `Type=<category> (rule: <evidence>)`; downstream handles `Other/Unclassified` explicitly — never default to Forex.

### 1.3 Market State

Values: `Open` | `Closed`. Time base: always `TimeTradeServer()` (never PC local time / `TimeGMT()`).

Evaluate in order:
1. `SymbolInfoInteger(sym, SYMBOL_TRADE_MODE) == SYMBOL_TRADE_MODE_DISABLED` → `Closed`.
2. `SymbolInfoSessionTrade(sym, weekday, index, from, to)` for the `TimeTradeServer()` weekday; loop `index = 0,1,…` until `false`. Inside any window → `Open`; outside all → `Closed`. If no session data at all → skip this step.
3. `SymbolInfoTick`: last tick older than stale threshold (default `2 × chart timeframe seconds`, e.g. 600 s on M5) → `Closed`.

**Resume time:** first future session start in server time — scan `SymbolInfoSessionTrade()` forward from `TimeTradeServer()` (today's remaining sessions, then following weekdays, max 7 days). No schedule → `N/A`.

**Refresh:** every tick / closed bar and immediately before each order attempt. While `Closed`: no new orders (existing forecast/order handling = lifecycle rules, WIP). Log state transitions.

**Closed panel display (required when `Closed`):** replaces forecast/trade data. Contains exact Name (`_Symbol`), Type (§1.2), `Market Closed. Resume on <YYYY-MM-DD HH:MM>`, and current `TimeTradeServer()` as `Server Time <YYYY-MM-DD HH:MM>`. Single row if width fits, else split:
- single: `<Name> | <Type> | Market Closed. Resume on <resume> | Server Time <now>`
- double: row 1 `<Name> | <Type>`; row 2 `Market Closed. Resume on <resume> | Server Time <now>`

Both timestamps are server time. `<now>` updates live; resume recomputed on day/session rollover. Restore normal display when state returns to `Open`.

### 1.4 Spread

- `spread_points = round((Ask − Bid) / SYMBOL_POINT)` from live quotes (`SymbolInfoTick` or `SYMBOL_ASK`/`SYMBOL_BID`). `SYMBOL_SPREAD` = broker value in points; `SYMBOL_SPREAD_FLOAT == true` = floating spread.
- Refresh every tick; show live spread (points) on HUD.
- Spread gates (e.g. block entries on abnormal spread) and lot/risk adjustments belong to entry & risk sections (TBD).

## §2 Market State & Pace Detection

Ref: spec file → Fixed Requirements → **Detect Trend**. Used by: Detection Pipeline step 4, Forecast Engine, Self-Configuring Parameters.

Scope: one independent read per traded timeframe (M5 / M15 / M30). Every value below is computed from that timeframe's own closed bars and its own indicator instances only — no cross-timeframe mixing, no higher-timeframe veto. Recompute on each closed bar; never use the forming bar (`shift = 0`). Indicator periods come from the category preset in §2.4; the same preset is used on M5, M15 and M30, because the timeframe itself already scales the clock horizon.

Output per timeframe: `Direction` (`Up` | `Down` | `Sideways`), `Structure Quality` (`Calm` | `Choppy`), `Pace` (`Slow` | `Fast`), plus diagnostic evidence for logs. While required data is loading, the panel status is `Loading` or `Working` instead of these values.

**Governing principle — no voting.** Candle structure is the only authority allowed to set `Up`/`Down`. EMA, KAMA, ADX and MACD-V may only confirm, gate, or downgrade; they never choose a direction. Failed confirmation → `Sideways`, never a forced guess (spec line 42: candle structure drives, indicators confirm). Missing or still-loading data is **not** a market state: show `Loading`/`Working`, never a placeholder direction.

### 2.1 Direction

Values: `Up` | `Down` | `Sideways`. Closed bars only (`shift >= 1`).

#### 2.1.1 Swing points (shared with §2.2)

- Pivot strength `k = 2` (default). Bar `i` is a **swing high** when `high[i] > high[i−1]`, `high[i] > high[i−2]`, `high[i] > high[i+1]`, `high[i] > high[i+2]`; a **swing low** is the mirror with `low[]` and `<`. Strict inequality: flat tops/bottoms produce no pivot.
- Evaluate pivots on closed bars only. The newest confirmable pivot is at `shift = 3` (two closed bars on each side).
- Structure lookback `L = 60` bars (default). Only pivots inside the last `L` closed bars count.
- Maintain the pivots in chronological order. Collapse consecutive same-type pivots: a newer swing high replaces the previous kept high only when it is higher; a newer swing low replaces the previous kept low only when it is lower. The kept list therefore alternates high/low.
- From the kept list take the two most recent highs (`H1` older, `H2` newer) and two most recent lows (`L1` older, `L2` newer). Keep the full kept list for §2.2.
- Noise tolerance: `tol_H = 0.25 × ATR(14)` at `H2`'s bar; `tol_L = 0.25 × ATR(14)` at `L2`'s bar.
- If fewer than two kept highs or two kept lows exist inside the lookback, the market has no clear swing structure → `Direction = Sideways` with `structure=flat`; this is a real candle read, not a loading state. Continue with §2.2/§2.3.

#### 2.1.2 Structure labels

- Highs: `HH` if `H2 > H1 + tol_H`; `LH` if `H2 < H1 − tol_H`; otherwise `FlatH`.
- Lows: `HL` if `L2 > L1 + tol_L`; `LL` if `L2 < L1 − tol_L`; otherwise `FlatL`.
- Candle structure verdict:
  - `Up` when `HH` and `HL`.
  - `Down` when `LH` and `LL`.
  - `Mixed` for every other combination (`HH+LL`, `LH+HL`, any `Flat*`).

**Protected swing & close-based flip rule (mandatory):**

- `Up` structure protects `L2` (the most recent higher low, i.e. the swing-low price at `L2`); `Down` structure protects `H2` (the most recent lower high, i.e. the swing-high price at `H2`). While the same structure stays active, the protected swing updates to the latest `L2`/`H2`.
- `Up` is `broken` only when a closed bar newer than `L2`'s pivot bar closes below the `L2` price (`close < L2`); a wick below `L2` does not break it. `Down` is `broken` only when a closed bar newer than `H2`'s pivot bar closes above the `H2` price (`close > H2`); a wick above `H2` does not break it.
- **Opposite structure without close-break = `blocked`:** if raw candle structure becomes `LH+LL` while an active `Up` structure still exists inside lookback `L` and no closed bar has closed below its protected low `L2`, resolve to `Sideways` and log `structure=blocked`; the `Up` structure and its flip lock stay active. Mirror: raw `HH+HL` while an active `Down` structure exists and no closed bar has closed above `H2` → `Sideways`, `structure=blocked`. A fresh opposite pattern does not unlock a blocked flip.
- **Close-break = `broken`:** when a closed bar closes below the active `Up` protected low (or above the active `Down` protected high), the old structure is invalidated and logged as `structure=broken`; resolve to `Sideways`. No `Up`/`Down` is published again until a fresh `HH+HL` or `LH+LL` forms from new pivots, meaning both highs and both lows of the new structure have pivot bars after the close-break bar. A flip from `Up` to `Down` is allowed only after a close below the `Up` protected low (then a fresh `LH+LL`); a flip from `Down` to `Up` only after a close above the `Down` protected high (then a fresh `HH+HL`).
- **Lock expiry:** the flip lock applies only while the active structure's protected swing pivot bar is still inside the last `L` closed bars. Once that pivot bar leaves the lookback, the old structure and its lock expire. A fresh first structure needs no prior break.
- A `blocked` or `broken` structure is treated as `Mixed` for §2.1.4.

#### 2.1.3 Confirmation layer (confirm/gate only — never vote)

**EMA** (`iMA`, `MODE_EMA`, period `EMA_len` from the §2.4 category preset, `ma_shift=0`, `PRICE_CLOSE`) — direction confirmer in all states. Let `atr = ATR(14)[1]` (closed bar):

- `EMA_up` = `close[1] > EMA[1] − 0.5×atr` AND `EMA[1] − EMA[4] > 0.10×atr`.
- `EMA_down` = `close[1] < EMA[1] + 0.5×atr` AND `EMA[4] − EMA[1] > 0.10×atr`.
- `EMA_flat` = `|EMA[1] − EMA[4]| ≤ 0.10×atr`.
- Any other state = neutral (no confirmation).
- The `0.5×atr` price tolerance allows a normal pullback to the EMA without cancelling an otherwise valid structure; the `0.10×atr` slope threshold separates a sloping EMA from a flat one.

**ADX strength gate** (`iADXWilder`, period `ADX_len` from the §2.4 category preset):

- `ADX_thr` = 70th percentile of ADX values over the last `200` closed bars (nearest-rank; includes `ADX[1]`). Sort ascending; threshold = value at 1-based rank `ceil(0.70 × 200) = 140` (0-based index 139).
- If fewer than 200 valid ADX values are available (after the `iADXWilder` warm-up; see §2.5), the EA is still loading or the symbol lacks history: show `Loading` (see §2.5), request/copy the missing history, and log `CRITICAL` if it cannot be obtained. Never substitute a fixed threshold. Otherwise `ADX_gate = ADX[1] > ADX_thr`.
- `+DI` / `−DI` are diagnostic only; they never set direction.

**KAMA** (`iAMA`, `ama_period=10`, `fast=2`, `slow=30`, `ama_shift=0`, `PRICE_CLOSE`; fixed in every preset) — Sideways reference only:

- Evaluated only when the resolved Direction is `Sideways`.
- `KAMA_flat` = `|KAMA[1] − KAMA[4]| ≤ 0.10×ATR(14)[1]`.
- `KAMA_up` = `KAMA[1] − KAMA[4] > 0.10×ATR(14)[1]`; `KAMA_down` is the mirror.
- Sideways substate (diagnostic/log only): `Range` when flat; `Transition Up` / `Transition Down` when sloping. It never upgrades `Sideways` to `Up`/`Down`.

#### 2.1.4 Resolution order (first match wins)

0. Required data or indicator buffers not ready → `Loading` (status only; do not publish Direction/Quality/Pace).
1. `ADX_gate == false` → `Sideways` (strength gate).
2. Structure `Up` AND `EMA_up` → `Up`.
3. Structure `Down` AND `EMA_down` → `Down`.
4. Structure `Up`/`Down` but EMA not confirming → `Sideways` (unconfirmed).
5. Otherwise → `Sideways`.

Log on change: `Dir=<value> | structure=<HH+HL|LH+LL|mixed|blocked|broken|flat> EMA=<up|down|flat|neutral> ADX=<value>/<threshold> gate=<pass|fail> KAMA=<flat|up|down|n/a>`. KAMA is reported only when `Direction = Sideways`; otherwise `n/a`.

### 2.2 Structure Quality

Values: `Calm` | `Choppy`. ADX is the gate; when the gate passes, candle measures decide; ADX direction (rising/falling) only breaks ties.

#### 2.2.1 Candle measures (closed bars)

- `overlap` — range overlap of the last two completed legs in the trend direction. An **up-leg** runs from a kept swing low to the next kept swing high; a **down-leg** runs from a kept swing high to the next kept swing low. A leg's interval is `[min(price_start, price_end), max(price_start, price_end)]`; its height is `R = |price_start − price_end|`.
  - Structure `Up`: use the two most recent completed up-legs. With older leg `[aL, aH]` and newer leg `[bL, bH]`: `overlap = max(0, min(aH, bH) − max(aL, bL)) / min(aH − aL, bH − bL)`.
  - Structure `Down`: use the two most recent completed down-legs, also as `[aL, aH]` (older) and `[bL, bH]` (newer); the same formula applies.
  - Structure `Sideways`/`Mixed` (including `blocked`/`broken`): compute each leg pair that is available; `overlap` = the maximum of the available pair values. Not applicable only if neither pair has two completed legs.
  - `0` = the new leg starts at or beyond the old leg's end (orderly progression); `1` = the new leg sits fully inside the old one (churn).
- `pullback` — depth of the most recent completed counter-trend leg, as a fraction of the trend leg that preceded it. Scan the kept pivot list:
  - `Up`: the most recent completed `high → low` leg `H_a → L_b`; the preceding leg is `L_a → H_a`; `pullback = (H_a − L_b) / (H_a − L_a)`.
  - `Down`: the most recent completed `low → high` leg `L_a → H_b`; the preceding leg is `H_a → L_a`; `pullback = (H_b − L_a) / (H_a − L_a)`.
  - `Sideways`/`Mixed` (including `blocked`/`broken`): compute the `Up` and `Down` pullbacks when available; `pullback` = the larger available value. Not applicable if neither is available.
  - Clamp to `[0, 1]`. No completed counter-trend leg, or no preceding trend leg → not applicable (skip this measure in the verdict).
- `ema_crosses` — number of close/EMA side changes over the last `20` closed bars (shifts 1–20), using the preset EMA from §2.4. `side = +1` when `close > EMA`, `−1` when `close < EMA`; a bar with `close == EMA` keeps the previous side (for the oldest bar in the window, take the side of the most recent bar before the window with `close != EMA`). Count changes between consecutive bars (19 comparisons).
- `body_ratio` — average `|close − open| / (high − low)` over the last `10` closed bars; skip zero-range bars. If all 10 are zero-range, set `body_ratio = 0` (dead-flat market; a real read, not a data error).
- Any zero denominator in a leg height or prior trend leg → that measure is not applicable; never divide by zero.

#### 2.2.2 Quality verdict

1. `ADX_gate == false` → `Choppy` (no trend strength).
2. `Choppy` if any: `overlap ≥ 0.60`; `ema_crosses ≥ 3`; `body_ratio ≤ 0.30`; `pullback ≥ 0.70` (when applicable).
3. `Calm` if all: `overlap ≤ 0.40`; `ema_crosses ≤ 1`; `body_ratio ≥ 0.40`; `pullback ≤ 0.50` (when applicable).
4. Otherwise → `Calm` when `ADX[1] > ADX[3]`, else `Choppy`.

Apply steps 2–4, ignoring not-applicable measures in steps 2–3. If every measure is not applicable, step 4 (ADX slope) decides.

#### 2.2.3 Rules

- Quality is independent of Direction: a strong trend with deep, overlapping pullbacks is `Choppy`; a strong trend with shallow pullbacks and orderly candles is `Calm`.
- KAMA and MACD-V are not used in the quality verdict.

### 2.3 Pace

Values: `Slow` | `Fast`. Measures net progress speed normalized by volatility, so one threshold fits every symbol and timeframe.

#### 2.3.1 Primary measure — ATR-normalized speed

- `speed = |close[1] − close[1+N]| / (N × ATR(14)[1])`, default `N = 10` bars.
- Meaning: fraction of one ATR traveled per bar. `0.10` = one-tenth ATR per bar; `0.50` = half an ATR per bar.
- If `ATR(14)[1] ≤ 0`, the market has no measurable range → `Pace = Slow` with `pace=flat`; do not divide by zero.
- Sign for logs only: positive when the move from `close[1+N]` to `close[1]` matches `Direction` (`Up` and `close[1] > close[1+N]`, or `Down` and `close[1] < close[1+N]`), negative when it goes against it; `Sideways` logs the absolute value (positive). The pace verdict always uses the absolute value.

#### 2.3.2 Confirmation — MACD-V

- `MACD-V = (EMA12[1] − EMA26[1]) / ATR(26)[1] × 100` (EMAs of close, shift 1). The EMA(9) of the MACD-V series is diagnostic only and is not used in the pace verdict; it is not `iMACD` buffer 1.
- If `ATR(26)[1] ≤ 0`, set `|MACD-V| = 0` for the pace verdict (`MACDV=flat`); do not divide by zero.
- Bands: `|MACD-V| < 50` = momentum inside normal volatility; `|MACD-V| ≥ 50` = outside normal; `|MACD-V| ≥ 150` = overextended.
- MACD-V confirms pace only; it never sets direction.

#### 2.3.3 Pace verdict

1. `Fast` when `speed ≥ 0.30` AND `|MACD-V| ≥ 50`.
2. `Slow` when `speed ≤ 0.15` AND `|MACD-V| < 50`.
3. Otherwise `Fast` when `|MACD-V| ≥ 50`, else `Slow` (MACD-V breaks the mixed case).
- If required bars/indicators are still loading → `Loading` (see §2.5); do not publish Pace. A zero ATR is handled by 2.3.1/2.3.2 as a real flat read.
- `0.30` / `0.15` are fixed §2 baseline constants (not user inputs) and also appear in §2.4.2. Any later refinement belongs to the Self-Configuring Parameters section and requires an explicit spec change.

### 2.4 Parameters — category presets & rule constants

Indicator parameters are internal, never user inputs. Resolve the category once in `OnInit()` via §1.2, select exactly one preset below, and use the same preset on M5, M15 and M30. Do not scale periods by timeframe: `EMA_len = 50` is about 4 hours on M5, 12.5 hours on M15 and 25 hours on M30, so the timeframe itself already gives each read its own horizon. Scaling the periods would make all three timeframes look at a similar amount of time and destroy their independence.

These category presets and the rule constants in §2.4.2 are the fixed §2 baseline for this build. `Unibot spec.md`'s Self-Configuring Parameters describe the future adaptive layer; it may refine these numbers only within the limits in §2.4.1, and changing this baseline requires an explicit spec change. No user inputs are exposed.

#### 2.4.1 Category presets (8 fixed sets)

| Category | `EMA_len` | `ADX_len` | KAMA (ER / fast / slow) | ATR ruler | ATR for MACD-V | MACD-V (fast / slow / signal) |
|---|---|---|---|---|---|---|
| `Forex` | 50 | 14 | 10 / 2 / 30 | 14 | 26 | 12 / 26 / 9 |
| `Metals/Mining` | 50 | 14 | 10 / 2 / 30 | 14 | 26 | 12 / 26 / 9 |
| `Energies` | 55 | 16 | 10 / 2 / 30 | 14 | 26 | 12 / 26 / 9 |
| `Indices` | 50 | 14 | 10 / 2 / 30 | 14 | 26 | 12 / 26 / 9 |
| `Crypto` | 40 | 12 | 10 / 2 / 30 | 14 | 26 | 12 / 26 / 9 |
| `Stocks/Equities` | 55 | 16 | 10 / 2 / 30 | 14 | 26 | 12 / 26 / 9 |
| `Commodities/Agriculture` | 60 | 18 | 10 / 2 / 30 | 14 | 26 | 12 / 26 / 9 |
| `Other/Unclassified` | 50 | 14 | 10 / 2 / 30 | 14 | 26 | 12 / 26 / 9 |

- Applied price: the preset EMA, KAMA and the MACD-V EMAs use `PRICE_CLOSE` (`iMA` with `ma_shift=0`; `iAMA` with `ama_shift=0`). `iADXWilder` and `iATR` have no applied-price parameter: they use OHLC with Wilder smoothing.
- **Fixed in every preset:** KAMA `10 / 2 / 30`, ATR ruler `14`, ATR for MACD-V `26`, MACD-V `12 / 26 / 9`. Only `EMA_len` and `ADX_len` differ by category.
- **Four profiles:** Standard = 50 / 14 (`Forex`, `Metals/Mining`, `Indices`, `Other/Unclassified`); Crypto = 40 / 12; Energies and Stocks/Equities = 55 / 16; Commodities/Agriculture = 60 / 18.
- **Why:** Standard covers deep, liquid markets where the conventional 50 / 14 is robust and the ADX percentile plus ATR normalization already handle volatility differences. Crypto trades 24/7 and moves faster, so it gets slightly quicker confirmation. Energies and single stocks carry more news spikes, opening gaps and one-bar shocks, so they get a little more smoothing. Agriculture is the thinnest and gappiest, so it gets the most smoothing. `Other/Unclassified` uses the neutral Standard set — it is never assumed to be Forex.
- **No trend/choppy preset switching.** Trend vs choppy is handled by the rules in §2.1–2.3: the ADX percentile gate, KAMA's built-in efficiency-ratio adaptation, ATR-normalized distances and MACD-V bands. Do not add separate trend/choppy indicator periods without an explicit spec change; a condition-based swap would be circular and can flap between presets.
- **Log once at init:** `Preset=Forex EMA=50 ADX=14 KAMA=10/2/30 ATR=14/26 MACDV=12/26/9`.
- These are the build/test baseline. The self-configuring layer may refine the numbers later, but it must preserve the category set, the fixed parameters, and the no-regime-switch rule.

#### 2.4.2 Rule constants (fixed for all categories and timeframes)

| Parameter | Value | Used in |
|---|---|---|
| Pivot strength `k` | 2 | 2.1.1 |
| Structure lookback `L` | 60 bars | 2.1.1 |
| Noise tolerance | 0.25 × ATR ruler (14) | 2.1.1 |
| EMA slope window | 3 bars | 2.1.3 |
| EMA flat threshold | 0.10 × ATR(14) | 2.1.3 |
| EMA price tolerance | 0.50 × ATR(14) | 2.1.3 |
| KAMA flat threshold | 0.10 × ATR(14) | 2.1.3 |
| ADX percentile | 70th over 200 bars | 2.1.3 |
| EMA crosses window | 20 bars | 2.2.1 |
| Body ratio window | 10 bars | 2.2.1 |
| Overlap calm / choppy | ≤ 0.40 / ≥ 0.60 | 2.2.2 |
| Pullback calm / choppy | ≤ 0.50 / ≥ 0.70 | 2.2.2 |
| EMA crosses calm / choppy | ≤ 1 / ≥ 3 | 2.2.2 |
| Body ratio calm / choppy | ≥ 0.40 / ≤ 0.30 | 2.2.2 |
| Pace window `N` | 10 bars | 2.3.1 |
| Pace fast / slow | ≥ 0.30 / ≤ 0.15 | 2.3.3 |
| MACD-V bands | ±50, ±150 | 2.3.2 |

### 2.5 Refresh, state & logging

- Compute immediately when the required history and indicator buffers are ready — `OnInit()` may create the handles before their buffers are synchronized, so if they are not ready yet show `Loading` and compute on the first tick (or short timer tick) as soon as `BarsCalculated()`/`CopyBuffer()` succeed. Do not wait for a new bar to start working. Then recompute all three values on every closed bar of the chart timeframe; cache the last result per timeframe.
- **Use existing chart history.** MT5 charts normally carry years of bars. §2 needs at least `max(60, 200 + 2 × ADX_len)` closed bars — 224 for ADX 12, 228 for ADX 14, 232 for ADX 16, 236 for ADX 18 — using the category preset. The `2 × ADX_len` term covers the `iADXWilder` seeded warm-up, so the last 200 ADX values (needed for the percentile) are all settled values. Count available closed bars as `Bars() − 1` because `Bars()` includes the forming bar. This is a data-availability check, not a waiting period. Never wait for those bars to accumulate and never substitute a fixed ADX 25 or a guessed direction.
- **Status labels:** while history or indicator buffers are loading/synchronizing (detect readiness with `BarsCalculated(handle)` and the copied bar count), show `Loading` on the panel. While the first or a closed-bar calculation is running, show `Working`. These are plain status labels, not Direction/Quality/Pace values.
- **Critical errors:** if the required history or an indicator buffer cannot be obtained (new symbol, broker gap, `CopyRates`/`CopyBuffer` failure, indicator handle failure), write one `CRITICAL` line with symbol, timeframe, component, required bars, available bars, and `GetLastError()`; keep the panel at `Loading`, retry on the next tick/bar, and resume normal output as soon as the data is ready. Never publish a placeholder market state.
- Log market values only on change, one line: `TF=M5 Dir=Up Quality=Calm Pace=Fast | structure=HH+HL EMA=up ADX=31.2/27.8 KAMA=n/a | overlap=0.22 pullback=0.38 body=0.52 crosses=1 speed=0.41 MACDV=+72`. Example critical line for the Forex preset: `CRITICAL SYMBOL=EURUSD TF=M5 Preset=Forex component=ADX required=228 available=142 last_error=<GetLastError()> action=request_history`.
- HUD (when the panel exists): show the chart timeframe's three values only, e.g. `Trend: Up | Calm | Fast`. While loading/working, show the plain status `Loading` or `Working` instead.

### 2.6 Timeframe isolation (mandatory)

- Each timeframe computes §2 from its own bars and its own indicator handles (`iMA` for the preset EMA and MACD-V EMAs, `iAMA` for KAMA 10/2/30, `iADXWilder` for the preset ADX, `iATR` for the ATR ruler 14 and ATR 26; MACD-V's signal EMA is computed on the MACD-V series). Create them with the category preset values for that chart timeframe in `OnInit()` and release them in `OnDeinit()`. No shared direction, no higher-timeframe veto, no lower-timeframe early read.
- The same rules and the same category preset apply on M5, M15 and M30. The self-configuring layer may refine preset values later only as allowed in §2.4.1; the rule set above is the baseline.
- Any future cross-timeframe display is context only and must never change that timeframe's `Up`/`Down`/`Sideways` result.

### 2.7 Boundaries

§2 defines direction, structure quality and pace only. It does not place orders, forecast targets, choose entry/SL/TP, or size lots — those belong to later sections.

## §3 Reversal Candle Detection

Ref: spec file → Fixed Requirements → **Detect Reversal Candle**. Used by: Forecast / Entry engine (later sections).

Scope: one independent reversal read per traded timeframe (M5 / M15 / M30), computed from that timeframe's own closed bars only — no cross-timeframe mixing, no higher-timeframe veto. Never use the forming bar (`shift = 0`). On every closed bar: update §2 first, then run §3. Detection and confirmation are **candle-only** (OHLC + price position); §2 indicators never choose, detect or confirm a reversal candle. §2 is read only after a candidate is `Confirmed`.

Output per timeframe: the latest reversal event (`Candidate` | `Pending` | `Confirmed` | `Failed` | `Expired` | `Superseded` | `Watch`) with direction, pattern family(ies), position level, candidate high/low, confirmation data, and (§2 context on confirmation). While required history is loading, follow §2.5 status/error rules; do not publish a reversal event.

**Governing principle:** a reversal candle exists only when **Position AND Shape both pass** on the same closed bar. Shape alone in the middle of a range is not a reversal; position alone without a rejection shape is not a reversal. Doji/spinning top is `Watch` only.

### 3.1 Candle shape (closed bars)

Measurements for the evaluated closed bar (`shift = 1`), with previous closed bar `shift = 2`:

- `R = high[1] − low[1]`. If `R ≤ 0` → zero-range/dead candle, skip (no shape).
- `B = |close[1] − open[1]|`; `b = B / R`.
- `U = high[1] − max(open[1], close[1])`; `u = U / R`.
- `Lw = min(open[1], close[1]) − low[1]`; `l = Lw / R`.
- `cp = (close[1] − low[1]) / R` (`0` = close at low, `1` = close at high).
- Color: `bull` if `close[1] > open[1]`, `bear` if `close[1] < open[1]`, `flat` if equal.
- **Minimum size:** `R ≥ 0.40 × ATR(14)[1]`. If `ATR(14)[1] ≤ 0` or the bar fails minimum size → no candidate/watch on this bar (not an error).
- Previous bar body: `prev_high_body = max(open[2], close[2])`, `prev_low_body = min(open[2], close[2])`, `prev_mid = (open[2] + close[2]) / 2`, `prev_body = |close[2] − open[2]|`.

**Strong families (any match creates a Candidate when position also passes):**

1. **Rejection wick**
   - Bullish (`Hammer`): `l ≥ 0.50` AND `b ≤ 0.35` AND `cp ≥ 0.65` AND `u ≤ 0.25`.
   - Bearish (`Shooting Star`): `u ≥ 0.50` AND `b ≤ 0.35` AND `cp ≤ 0.35` AND `l ≤ 0.25`.
2. **Engulfing**
   - Bullish: previous `bear`, current `bull`, `open[1] ≤ close[2]`, `close[1] ≥ prev_high_body`, `B > prev_body`, `b ≥ 0.40`.
   - Bearish: previous `bull`, current `bear`, `open[1] ≥ close[2]`, `close[1] ≤ prev_low_body`, `B > prev_body`, `b ≥ 0.40`.
   - A flat previous bar cannot be engulfed (color condition fails).
3. **Piercing / Dark Cloud**
   - Bullish (`Piercing`): previous `bear`, current `bull`, `low[1] < low[2]`, `close[1] > prev_mid`, `b ≥ 0.40`, `cp ≥ 0.65`.
   - Bearish (`Dark Cloud`): previous `bull`, current `bear`, `high[1] > high[2]`, `close[1] < prev_mid`, `b ≥ 0.40`, `cp ≤ 0.35`.
4. **Outside / Key Reversal**
   - Bullish: `high[1] > high[2]` AND `low[1] < low[2]` AND current `bull` AND `cp ≥ 0.65` AND `b ≥ 0.25`.
   - Bearish: `high[1] > high[2]` AND `low[1] < low[2]` AND current `bear` AND `cp ≤ 0.35` AND `b ≥ 0.25`.

**Watch-only family (never creates a Candidate):**

5. **Doji / Spinning Top**
   - `Doji`: `b ≤ 0.15`.
   - `Spinning Top`: `b ≤ 0.35` AND `u ≥ 0.25` AND `l ≥ 0.25`.

Rules:

- A bar can match multiple strong families; record all tags in this display priority order: `Engulfing` → `Outside` → `Rejection` → `Piercing` (e.g. `Engulfing+Outside`), never double-count the event. Bullish and Bearish strong families are mutually exclusive on one bar.
- A strong family must match the position direction: bullish families need a Bullish position; bearish families need a Bearish position.
- If any strong family matches, the Watch-only family is not reported. If only the Watch-only family matches at a valid position → log `Watch`, no Candidate. When both `Doji` and `Spinning Top` match, label it `Doji`.

### 3.2 Position — market edge

Reference levels come from prior closed bars only (exclude the evaluated bar `shift = 1`):

- Reuse the §2.1.1 kept pivot highs/lows computed on the same read (pivot strength `k = 2`, lookback `L = 60` closed bars). Bullish support candidates = kept swing lows; bearish resistance candidates = kept swing highs.
- Prior leg extreme: lowest low of shifts `2..21` (20 prior closed bars) for bullish support; highest high of shifts `2..21` for bearish resistance.
- When §2 `Direction = Sideways`: also include the 60-bar range low and range high (shifts `2..61`) as support/resistance.
- Zone tolerance: `tol = 0.25 × ATR(14)[1]`.

**Bullish position** passes if at least one support level `S` satisfies:

- `low[1] ≤ S + tol` (wick reaches/touches the zone), AND
- `close[1] > S` (closes back above the level).
- `mode = snapback` when `low[1] < S`; otherwise `mode = retest`.
- Pick the passing level closest to `low[1]`; ties → label priority `Swing` → `Leg Extreme` → `Range Edge`; remaining tie → most recent pivot/bar.

**Bearish position** passes if at least one resistance level `R` satisfies:

- `high[1] ≥ R − tol`, AND
- `close[1] < R`.
- `mode = snapback` when `high[1] > R`; otherwise `mode = retest`.
- Pick the passing level closest to `high[1]`; ties → label priority `Swing` → `Leg Extreme` → `Range Edge`; remaining tie → most recent pivot/bar.

- Position label: `Swing Low` / `Swing High` (kept pivot), `Leg Extreme` (20-bar extreme), `Range Edge` (Sideways 60-bar range). If the selected price comes from multiple sources, keep the label priority `Swing` → `Leg Extreme` → `Range Edge`.
- A bar in the middle of the range (no level within zone) fails position. A breakdown/breakout candle that closes beyond the level fails the close-back condition (that is continuation, not rejection).
- Missing history/no reference level → no candidate; loading/errors are governed by §2.5.

### 3.3 Candidate rule

On the newest closed bar (`shift = 1`), after §2 is updated:

- Bullish position AND a Bullish strong shape → `Bullish` Candidate.
- Bearish position AND a Bearish strong shape → `Bearish` Candidate.
- Strong shape without matching position, or position without matching strong shape → no Candidate.
- Watch-only shape at a valid position → `Watch` log only; no Candidate, no confirmation tracking. Watch direction is the passing position side (`Bullish` if only Bullish position passes; `Bearish` if only Bearish position passes). If both Bullish and Bearish positions pass on the same bar → no Watch event.
- Candidate record: `dir` (`Bullish`/`Bearish`), `pattern` (all matched tags), `pos` (level label), `level` (price), `mode` (`retest`/`snapback`), `candidate_bar_time`, `open/high/low/close`, `R`, and `age = 0`. Status becomes `Candidate`.

### 3.4 Confirmation lifecycle

One active candidate per timeframe. Only closed candles; no forming-bar checks.

On each closed bar, process in this order:

1. Update §2 for the bar.
2. Resolve any active candidate from an earlier bar using the new bar's close:
   - Bullish: `close[1] > candidate.high` → `Confirmed`; `close[1] < candidate.low` → `Failed`; otherwise unresolved.
   - Bearish: `close[1] < candidate.low` → `Confirmed`; `close[1] > candidate.high` → `Failed`; otherwise unresolved.
   - `age` = number of closed bars elapsed since the candidate bar (`+1`, `+2`, `+3`).
   - If unresolved and `age < 3` → status `Pending`.
   - If unresolved and `age = 3` → `Expired` (expiry is evaluated at the close of the third closed bar after the candidate).
   - Exact equality (`close == candidate.high/low`) counts as inside/unresolved.
3. Scan the same bar for a new Candidate:
   - If an unresolved active candidate (`Pending`) still exists and the new bar passes the Candidate rule → old event becomes `Superseded`, new one becomes active `Candidate` (`age = 0`).
   - If the old event was resolved (`Confirmed`/`Failed`/`Expired`) in step 2 → clear it; a new Candidate may start.
   - If no new Candidate → the active `Pending` candidate continues to the next closed bar.

- `Confirmed`, `Failed`, `Expired`, `Superseded` are terminal for that event; log once and never re-open.
- Confirmation requires only a close beyond the candidate's full high/low — not a new pattern, not an indicator, not a midpoint. No minimum size applies to the confirming bar.
- On EA init/re-init/timeframe change: no active candidate; evaluate the newest closed bar once when §2 is first ready, then continue on every newly closed bar. Never back-scan history for past candidates.

### 3.5 Context & handoff (read-only §2)

On `Confirmed`, read the **same-timeframe** §2 values already computed for that bar (never another timeframe):

- §2 `Direction = Up` + Bearish event → `ctx = Against-Trend` (bearish reversal warning).
- §2 `Direction = Down` + Bullish event → `ctx = Against-Trend` (bullish reversal warning).
- §2 `Direction = Sideways` → `ctx = Range-Bounce`.
- §2 `Direction = Up` + Bullish event, or §2 `Direction = Down` + Bearish event → `ctx = With-Trend` (pullback/continuation context; not a trend reversal).
- Attach `Quality` and `Pace` from §2 to the confirmed event record.

**Never override §2 Direction.** §2 Direction changes only by §2's own structure rules (protected-swing close-break + fresh structure). A confirmed reversal event is warning/input for the Forecast / Entry engine (later sections), never an order and never a trend flip.

Confirmed event record handed off: symbol, timeframe, event time, `dir`, `pattern`, `pos`, `level`, `mode`, candidate `open/high/low/close`/time, confirmation bar close/time, confirmation `age`, `ctx`, and §2 `Direction/Quality/Pace`.

`Failed`, `Expired`, `Superseded` and `Watch` events are logged only — no handoff, no forecast. §3 does no forecasting, entry/SL/TP, lot sizing or order placement.

### 3.6 Rule constants (fixed for all categories and timeframes)

| Parameter | Value | Used in |
|---|---|---|
| Pivot strength `k` | 2 (same as §2.1.1) | 3.2 |
| Swing lookback `L` | 60 closed bars (same as §2.1.1) | 3.2 |
| Position zone | ±0.25 × ATR(14)[1] | 3.2 |
| Leg extreme window | previous 20 closed bars (shifts 2..21) | 3.2 |
| Range edge window | previous 60 closed bars (shifts 2..61), `Sideways` only | 3.2 |
| Minimum candle range | ≥ 0.40 × ATR(14)[1] | 3.1 |
| Rejection wick | dominant wick ≥ 0.50 R; body ≤ 0.35 R; close in top/bottom 35%; opposite wick ≤ 0.25 R | 3.1 |
| Engulfing | full body cover + current body ≥ 0.40 R | 3.1 |
| Piercing / Dark Cloud | takes prior extreme + close past prior body midpoint + body ≥ 0.40 R + close in top/bottom 35% | 3.1 |
| Outside / Key Reversal | takes prior high & low + body ≥ 0.25 R + close in top/bottom 35% matching candle color | 3.1 |
| Doji | body ≤ 0.15 R | 3.1 |
| Spinning Top | body ≤ 0.35 R and both wicks ≥ 0.25 R | 3.1 |
| Confirmation | close beyond candidate extreme (high for Bullish / low for Bearish) | 3.4 |
| Confirmation window | next 3 closed bars; `Expired` at close of `+3` | 3.4 |

These are fixed baseline constants, not user inputs. No timeframe scaling: same rules and constants on M5, M15 and M30. Any later refinement requires an explicit spec change.

### 3.7 Logging, state & errors

- If §2 is `Loading` (history/ATR not ready) → §3 does not evaluate; show `Loading` and use §2.5 `CRITICAL` handling only for missing history/buffers. Never publish a placeholder reversal event. Show `Working` while evaluating.
- Log events on state change only, one line:
  - Candidate: `Reversal TF=M15 status=candidate dir=Bullish pattern=Engulfing+Outside pos=SwingLow level=1.08420 mode=snapback | high=1.08650 low=1.08290 close=1.08580`
  - Pending: `Reversal TF=M15 status=pending dir=Bullish age=1`
  - Confirmed: `Reversal TF=M15 status=confirmed dir=Bullish pattern=Engulfing+Outside pos=SwingLow level=1.08420 age=1 | ctx=Against-Trend Dir=Down Quality=Choppy Pace=Slow`
  - Failed: `Reversal TF=M15 status=failed dir=Bullish age=2 reason=close_below_candidate_low`
  - Expired: `Reversal TF=M15 status=expired dir=Bullish age=3`
  - Superseded: `Reversal TF=M15 status=superseded dir=Bullish by=new_candidate`
  - Watch: `Reversal TF=M15 status=watch dir=Bullish shape=Doji pos=SwingLow level=1.08420`
- HUD/panel (when the panel exists): show the latest reversal status for the chart timeframe, e.g. `Reversal: Bullish Hammer (Confirmed)`. `Watch`, `Loading` and `Working` are plain labels; a Candidate or Confirmed event is not an instruction or an order.

### 3.8 Timeframe isolation & boundaries

- Each timeframe stores its own candidate, lifecycle state, event log and reads its own §2 context; no cross-timeframe candidate/confirmation, no higher-timeframe veto. Same rules and constants on M5, M15 and M30.
- §3 covers reversal candle detection, confirmation and context tagging only. It does not change §2 Direction/Quality/Pace, does not forecast targets, choose entry/SL/TP, size lots, or place orders — those belong to later sections.

## §4 Forecast Engine

Ref: spec file → Fixed Requirements → **Forecast Engine**. Used by: Entry / Risk / Execution (later sections).

Scope: one forecast per traded timeframe (M5 / M15 / M30), opened only from that timeframe's §3 `Confirmed` event and computed from that timeframe's own closed bars only. Never use the forming bar (`shift = 0`), never mix timeframes, no higher-timeframe veto. A forecast never changes §2 Direction/Quality/Pace or the §3 event. This section defines the forecast only; entry/SL execution, lot sizing and order placement belong to later sections.

**Principle:** do not predict an endpoint and a deadline upfront. Fix invalidation, start the single TP near and reachable, let price earn at most 2 forward TP extensions by closed-bar structure proof, and define duration as one learned lifespan (`up to N closed bars`) from real confirmed-reversal outcomes.

Output per timeframe: one forecast record with `status` (`Active` | `Completed` | `Failed` | `Retired`), `dir` (`Bullish` | `Bearish`), reference price, fixed invalidation, current single TP, last TP, extension count, learned lifespan `N`, elapsed closed bars, and event history. While required data/lifespan is loading, show `Loading` / `Working` per §2.5; never publish a placeholder forecast.

### 4.1 Opening a forecast (from §3 `Confirmed`)

At the close of the confirmation bar, on a `Confirmed` event:

- **Direction:** the confirmed event direction (`Bullish` or `Bearish`).
- **Reference price:** confirmation bar close.
- **Invalidation (fixed for the forecast's life; never moved):** Bullish → candidate candle low; Bearish → candidate candle high. Only a closed bar matters: Bullish `close[1] < invalidation` → `Failed`; Bearish `close[1] > invalidation` → `Failed`. A wick beyond it does not fail the forecast — the model defines risk first.
- **Seed TP (single TP, near and reachable):** Bullish → `reference + 1.0 × ATR(14)[1]`; Bearish → `reference − 1.0 × ATR(14)[1]`, using same-timeframe closed-bar ATR(14) on the confirmation bar. This is an ATR travel budget — never seeded from an opposing swing high/low, range edge or far target. Larger structure is only a possible later extension reference. If `ATR(14)[1] ≤ 0`, treat it as a data failure per §2.5 (`CRITICAL`) and do not open a forecast.
- **Lifespan (learned, not calculated from distance ÷ pace):** a single limit in closed bars (`N`) derived from actual past qualifying §3-confirmed reversals on the same symbol and timeframe. Replay the same §3 + §4 rules on existing closed history (read-only, no live events/logs) without a lifespan cap to measure each past outcome's lifetime in closed bars from confirmation close to `Completed` / `Failed` / stalled / new-confirmed end; only finished outcomes are sampled (an outcome still `Active` at the end of history is excluded). `N` = nearest-rank 75th percentile (P75) of those observed lifetimes, minimum 1 whole closed bar, shown as `Lifespan: up to N closed bars`. The forecast retires at the close of bar `N` if still `Active`. Recompute from history ending before the current confirmation bar when a new forecast opens; never update a live forecast's lifespan and never let an extension reset it. If history/lifespan is not ready, show `Loading`/`Working`; missing history/buffers follow §2.5 `CRITICAL`. Never substitute a fixed fallback lifespan.
- `extensions_used = 0`, `elapsed = 0`, `stall_count = 0`, `status = Active`. Evaluation begins on the next closed bar after the confirmation bar.

### 4.2 Lifecycle & closed-bar update order

Only one `Active` forecast per timeframe. On every new closed bar of that timeframe, process in this order:

1. Update §2 for the bar, then run the §3 lifecycle for the bar.
2. For any existing `Active` forecast, increment `elapsed` by 1 at the start of the bar, then resolve in this order:
   1. **Invalidation break** → `Failed` (`reason=invalidation_break`): Bullish `close[1] < invalidation`; Bearish `close[1] > invalidation` — checked first.
   2. **Current TP reached** → `Completed` (`reason=tp_hit`): Bullish `high[1] ≥ current TP`; Bearish `low[1] ≤ current TP`. TP hit ends the forecast immediately as terminal success; never move TP after it is reached or after completion.
   3. **New §3 `Confirmed` event on this bar:** retire the still-`Active` old forecast (`Retired`, `reason=new_confirmed`); step 3 opens the new forecast from the new event. Any fresh confirmed event supersedes the old forecast (opposite confirmed reversal is the normal case).
   4. **Lifespan end:** if `elapsed ≥ N` → `Retired` (`reason=lifespan_end`); no TP extension is made on the terminal bar.
   5. Otherwise apply §4.3 extension check, then §4.4 stall check.
3. Open a forecast for any newly `Confirmed` event on this bar (§4.1).

`Completed`, `Failed` and `Retired` are terminal — log once and never re-open. A live forecast is not cancelled by a pending/expired/failed/superseded/watch §3 event.

### 4.3 Single TP extension (maximum 2)

- There is always exactly one live TP (no TP2). TP history keeps previous values only for log/display.
- Extension is allowed only while the forecast is `Active`, the current TP has not been hit, and `extensions_used < 2`. Maximum 3 TP values total: `seed → extension 1 → extension 2`. At most one extension per closed bar.
- **Extension proof (closed-bar candle structure only):**
  - Bullish: `low[1] > low[2]` (new higher low) AND `high[1] > high[2]` (new favourable high) AND `cp[1] ≥ 0.65` (close in top 35% of the bar's range, `cp` per §3.1).
  - Bearish (mirror): `high[1] < high[2]` (new lower high) AND `low[1] < low[2]` (new favourable low) AND `cp[1] ≤ 0.35`.
  - One colour/favourable candle alone is not proof; the structure conditions above must pass. If the proof bar has `R ≤ 0` (`cp` undefined), proof fails — no extension.
- **Step size:** Bullish → step forward by the smaller of `1.0 × ATR(14)[1]` and the distance to the next kept §2 swing high above the current TP (nearest kept pivot high inside the §2 `L = 60` lookback); if no such pivot exists, use `1.0 × ATR(14)[1]`. Bearish → smaller of `1.0 × ATR(14)[1]` and distance to the next kept §2 swing low below the current TP; if none, use `1.0 × ATR(14)[1]`. The new TP must be strictly further in favour than the current TP; never jump straight to a far major swing.
- An extension does not change invalidation, does not reset the learned lifespan, and consumes exactly one of the 2 allowed extensions. After 2 extensions, no more TP changes: wait for TP hit, invalidation, stall or lifespan end.

### 4.4 Stall, lifespan expiry & retirement

Progress on a closed bar = a new favourable extreme since forecast start (Bullish: `high[1]` above the highest high reached since the forecast confirmation bar; Bearish: `low[1]` below the lowest low reached since confirmation) OR a successful TP extension on that bar.

- **Stall:** `2` consecutive closed bars without progress → `Retired` (`reason=stall`). A progress bar resets the stall counter to `0`.
- **Lifespan end:** at the close of bar `N` (`elapsed = N`), if still `Active` after the invalidation, TP and new-confirmed checks → `Retired` (`reason=lifespan_end`). The learned lifespan is never extended or reset by TP extensions.
- Retirement statuses: `Retired` with reason `stall` | `lifespan_end` | `new_confirmed`.
- Summary lifecycle: `Active` → `Completed` (TP hit) | `Failed` (invalidation) | `Retired` (stall, lifespan end, new confirmed event).

### 4.5 Rule constants (fixed for all categories and timeframes)

| Parameter | Value | Used in |
|---|---|---|
| Invalidation | Candidate low (Bullish) / candidate high (Bearish); close-break only, fixed | 4.1 |
| Seed TP distance | `1.0 × ATR(14)[1]` from confirmation close | 4.1 |
| Max TP extensions | `2` (seed + extension 1 + extension 2 = max 3 TP values) | 4.3 |
| Extension proof | Bullish: higher low + higher high + `cp ≥ 0.65`; Bearish mirror + `cp ≤ 0.35` | 4.3 |
| Extension step cap | smaller of `1.0 × ATR(14)[1]` and distance to next kept pivot in favour | 4.3 |
| TP hit | Closed-bar `high ≥ TP` (Bullish) / `low ≤ TP` (Bearish) | 4.2 |
| Stall | `2` consecutive closed bars without progress | 4.4 |
| Lifespan | `N` = nearest-rank P75 of historical confirmed-reversal lifetimes on same symbol/timeframe (minimum 1 closed bar); expire at close of bar `N` | 4.1, 4.4 |
| Calibration | Read-only replay of existing closed history; same §3 + §4 rules without a lifespan cap; no lookahead | 4.1 |

These are fixed baseline constants, not user inputs. Same rules and constants on M5, M15 and M30; no timeframe scaling. Any change requires an explicit spec change.

### 4.6 Logging, state & errors

- Log forecast events on state change only, one line:
  - Created: `Forecast TF=M15 status=active dir=Bullish ref=1.08420 invalidation=1.08000 tp=1.08620 lifespan=5 elapsed=0 ext=0/2 | ctx=Against-Trend Dir=Down Quality=Choppy Pace=Slow`
  - TP extended: `Forecast TF=M15 status=active dir=Bullish event=tp_extended ext=1/2 tp=1.08820 elapsed=2 proof=HL+HH+cp0.72`
  - Completed: `Forecast TF=M15 status=completed dir=Bullish tp=1.08820 elapsed=3 ext=1/2 reason=tp_hit`
  - Failed: `Forecast TF=M15 status=failed dir=Bullish invalidation=1.08000 elapsed=2 reason=invalidation_break`
  - Retired: `Forecast TF=M15 status=retired dir=Bullish elapsed=5 ext=1/2 reason=stall|lifespan_end|new_confirmed`
- Missing history/buffers → `CRITICAL` line per §2.5 with symbol, timeframe, component (`ATR` / `lifespan calibration`), required, available and `GetLastError()`. Never publish a placeholder forecast, fixed TP or fixed lifespan.
- HUD/panel (when the panel exists): show latest chart-timeframe forecast, e.g. `Forecast: Bullish Active | TP 1.08620 | Lifespan: up to 5 bars | Elapsed 2`; terminal state e.g. `Forecast: Bullish Completed (3 bars)`. `Loading` / `Working` are plain labels. A forecast is not an order.

### 4.7 Timeframe isolation & boundaries

- Each timeframe keeps its own active forecast, invalidation, TP history, extension count, learned lifespan, event history and reads only its own closed bars and §2/§3 values. No cross-timeframe forecast, no higher-timeframe veto; same rules on M5, M15 and M30.
- §4 defines forecast lifecycle only. It does not alter §2 Direction/Quality/Pace or §3 events, does not choose order entry/SL, calculate lots or place orders — those belong to later sections. The invalidation level here is a forecast failure boundary, not an order stop-loss.
- Spread viability/order gating belongs to later Risk/Execution sections; spread cost is checked there and must never widen or move the seed/current TP.
