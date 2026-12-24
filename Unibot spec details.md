# UNIBOT SPEC DETAILS

> Long-form rules for **Unibot spec.md**. Spec items reference this file as `Unibot spec details.md → §N <Section>`. Section numbers are stable: append new sections, never renumber.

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
3. `SymbolInfoTick`: last tick older than the symbol-level stale threshold `120 s` (two 1-minute bars) → `Closed`. This stale-tick check uses the fixed 1-minute time unit only; it is independent of the chart timeframe and engine timeframes, and M1 is never used for §2/§3/§4 analysis.

**Resume time:** first future session start in server time — scan `SymbolInfoSessionTrade()` forward from `TimeTradeServer()` (today's remaining sessions, then following weekdays, max 7 days). No schedule → `N/A`.

**Refresh:** every tick / closed bar and immediately before each order attempt. While `Closed`: no new entries; existing forecasts keep their §4 closed-bar lifecycle and linked trades keep their broker SL/TP, with pending modification/close retries governed by §5.3–§5.4 (close retries wait until Market State is `Open`). Log state transitions.

**Closed panel display (required when `Closed`):** replaces forecast/trade data. Contains exact Name (`_Symbol`), Type (§1.2), `Market Closed. Resume on <YYYY-MM-DD HH:MM>`, and current `TimeTradeServer()` as `Server Time <YYYY-MM-DD HH:MM>`. Single row if width fits, else split:
- single: `<Name> | <Type> | Market Closed. Resume on <resume> | Server Time <now>`
- double: row 1 `<Name> | <Type>`; row 2 `Market Closed. Resume on <resume> | Server Time <now>`

Both timestamps are server time. `<now>` updates live; resume recomputed on day/session rollover. Restore normal display when state returns to `Open`.

### 1.4 Spread

- `spread_points = round((Ask − Bid) / SYMBOL_POINT)` from live quotes (`SymbolInfoTick` or `SYMBOL_ASK`/`SYMBOL_BID`). `SYMBOL_SPREAD` = broker value in points; `SYMBOL_SPREAD_FLOAT == true` = floating spread.
- Refresh every tick; show live spread (points) on HUD.
- Spread enters the §4.7–§4.8 buffer and cost calculations; no separate abnormal-spread entry block or spread-based lot adjustment exists in the baseline. Any such gate requires an explicit entry/risk spec change.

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

- Compute immediately when the required history and indicator buffers are ready — `OnInit()` may create the handles before their buffers are synchronized, so if they are not ready yet show `Loading` and compute on the first tick (or short timer tick) as soon as `BarsCalculated()`/`CopyBuffer()` succeed. Do not wait for a new bar to start working. Then recompute all three values on every closed bar of each engine timeframe (`M5`, `M15`, `M30`); cache the last result per timeframe.
- **Use existing chart history.** MT5 charts normally carry years of bars. §2 needs at least `max(60, 200 + 2 × ADX_len)` closed bars — 224 for ADX 12, 228 for ADX 14, 232 for ADX 16, 236 for ADX 18 — using the category preset. The `2 × ADX_len` term covers the `iADXWilder` seeded warm-up, so the last 200 ADX values (needed for the percentile) are all settled values. Count available closed bars as `Bars() − 1` because `Bars()` includes the forming bar. This is a data-availability check, not a waiting period. Never wait for those bars to accumulate and never substitute a fixed ADX 25 or a guessed direction.
- **Status labels:** while history or indicator buffers are loading/synchronizing (detect readiness with `BarsCalculated(handle)` and the copied bar count), show `Loading` for that timeframe's panel section. While the first or a closed-bar calculation is running, show `Working` for that timeframe. These are plain status labels, not Direction/Quality/Pace values; a loading timeframe never hides or pauses the other timeframes' output.
- **Critical errors:** if the required history or an indicator buffer cannot be obtained (new symbol, broker gap, `CopyRates`/`CopyBuffer` failure, indicator handle failure), write one `CRITICAL` line with symbol, timeframe, component, required bars, available bars, and `GetLastError()`; keep that timeframe's panel section at `Loading`, retry on the next tick/bar, and resume normal output as soon as the data is ready; other ready timeframes continue independently. Never publish a placeholder market state.
- Log market values only on change, one line: `TF=M5 Dir=Up Quality=Calm Pace=Fast | structure=HH+HL EMA=up ADX=31.2/27.8 KAMA=n/a | overlap=0.22 pullback=0.38 body=0.52 crosses=1 speed=0.41 MACDV=+72`. Example critical line for the Forex preset: `CRITICAL SYMBOL=EURUSD TF=M5 Preset=Forex component=ADX required=228 available=142 last_error=<GetLastError()> action=request_history`.
- HUD/panel (when the panel exists and the chart timeframe is compatible, §5.8): show each engine timeframe's three values in its own labelled panel section (`M5`, `M15`, `M30`), e.g. `M5 Trend: Up | Calm | Fast`. While loading/working, show the plain status `Loading` or `Working` in that timeframe's section instead.

### 2.6 Timeframe isolation (mandatory)

- Each timeframe computes §2 from its own bars and its own indicator handles (`iMA` for the preset EMA and MACD-V EMAs, `iAMA` for KAMA 10/2/30, `iADXWilder` for the preset ADX, `iATR` for the ATR ruler 14 and ATR 26; MACD-V's signal EMA is computed on the MACD-V series). Create them with the category preset values for each engine timeframe (`M5`, `M15`, `M30`) in `OnInit()` and release them in `OnDeinit()`. No shared direction, no higher-timeframe veto, no lower-timeframe early read.
- The same rules and the same category preset apply on M5, M15 and M30. The self-configuring layer may refine preset values later only as allowed in §2.4.1; the rule set above is the baseline.
- Any future cross-timeframe display is context only and must never change that timeframe's `Up`/`Down`/`Sideways` result.

### 2.7 Boundaries

§2 defines direction, structure quality and pace only. It does not place orders, forecast targets, choose entry/SL/TP, or size lots — those are defined in §4 Forecast Engine and §5 Execution & Order Management.

## §3 Reversal Candle Detection

Ref: spec file → Fixed Requirements → **Detect Reversal Candle**. Used by: §4 Forecast Engine, §5 Execution & Order Management.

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

- Position label: `Swing Low` / `Swing High` (kept pivot; compact log tokens `SwingLow` / `SwingHigh`), `Leg Extreme` (20-bar extreme; log token `LegExtreme`), `Range Edge` (Sideways 60-bar range; log token `RangeEdge`). If the selected price comes from multiple sources, keep the label priority `Swing` → `Leg Extreme` → `Range Edge`.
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
- On a fresh EA start with no restored engine state, after a forced recovery reset (§5.10), or for a newly initialized engine state: no active candidate; evaluate the newest closed bar once when §2 is first ready, then continue on every newly closed bar. Never back-scan older history for past candidates. Exception: for an existing saved Active forecast, recovery catch-up runs only the transient confirmation-only pass over bars missed while Unibot was off defined in §5.10; its candidate state is discarded afterward and it never opens a forecast or trade. A chart-timeframe change, input change or other re-init while the EA continues running never resets candidates, forecasts, links or trades for any of `M5`/`M15`/`M30`; preserve/reload exact state and continue (§5.8).

### 3.5 Context & handoff (read-only §2)

On `Confirmed`, read the **same-timeframe** §2 values already computed for that bar (never another timeframe):

- §2 `Direction = Up` + Bearish event → `ctx = Against-Trend` (bearish reversal warning).
- §2 `Direction = Down` + Bullish event → `ctx = Against-Trend` (bullish reversal warning).
- §2 `Direction = Sideways` → `ctx = Range-Bounce`.
- §2 `Direction = Up` + Bullish event, or §2 `Direction = Down` + Bearish event → `ctx = With-Trend` (pullback/continuation context; not a trend reversal).
- Attach `Quality` and `Pace` from §2 to the confirmed event record.

**Never override §2 Direction.** §2 Direction changes only by §2's own structure rules (protected-swing close-break + fresh structure). A confirmed reversal event is warning/input for the §4 Forecast Engine, never an order and never a trend flip.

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
- HUD/panel (when the panel exists and the chart timeframe is compatible, §5.8): show the latest reversal status for each engine timeframe (`M5`, `M15`, `M30`) in its own labelled panel section, e.g. `M15 Reversal: Bullish Hammer (Confirmed)`. `Watch`, `Loading` and `Working` are plain labels; a Candidate or Confirmed event is not an instruction or an order. On a non-compatible chart timeframe the panel shows only the out-of-range message (§5.8).

### 3.8 Timeframe isolation & boundaries

- Each timeframe stores its own candidate, lifecycle state, event log and reads its own §2 context; no cross-timeframe candidate/confirmation, no higher-timeframe veto. Same rules and constants on M5, M15 and M30.
- §3 covers reversal candle detection, confirmation and context tagging only. It does not change §2 Direction/Quality/Pace, does not forecast targets, choose entry/SL/TP, size lots, or place orders — those are defined in §4 Forecast Engine and §5 Execution & Order Management.

## §4 Forecast Engine

Ref: spec file → Fixed Requirements → **Forecast Engine**. Used by: §5 Execution & Order Management.

Scope: one forecast per traded timeframe (M5 / M15 / M30), opened only from that timeframe's §3 `Confirmed` event and computed from that timeframe's own closed bars only. Never use the forming bar (`shift = 0`), never mix timeframes, no higher-timeframe veto. A forecast never changes §2 Direction/Quality/Pace or the §3 event. This section defines the forecast lifecycle, entry & Stop-Loss plan, risk-based lot sizing and pre-order risk gate; order handling and execution are defined in §5 Execution & Order Management.

**Principle:** do not predict an endpoint and a deadline upfront. Fix invalidation, start the single TP near and reachable, let price earn forward TP extensions by closed-bar structure proof within the learned lifespan (no fixed extension count), and define duration as one learned lifespan (`up to N closed bars`) from real confirmed-reversal outcomes.

Output per timeframe: one forecast record with `status` (`Active` | `Completed` | `Failed` | `Retired`), `dir` (`Bullish` | `Bearish`), reference price, fixed invalidation, current single TP, last TP, extension count, learned lifespan `N`, elapsed closed bars, event history, entry/Stop-Loss record (entry quote, SL, buffer, risk distance, reward check, status) and risk-based lot result (quality factor, raw lot, final lot, planned risk %, actual risk % after fill, block/clamp reason) and linked execution state (§5: order/position ticket, filled volume, TP sync state, protective SL state, close/cleanup state). While required data/lifespan is loading, show `Loading` / `Working` per §2.5; never publish a placeholder forecast, entry, SL or lot.

### 4.1 Opening a forecast (from §3 `Confirmed`)

At the close of the confirmation bar, on a `Confirmed` event:

- **Opening bar & lock:** the forecast's opening bar is its confirmation bar; it cannot become terminal on that bar (closed-bar evaluation starts on the next closed bar; immediate trade-closure sync per §5.3 applies only after a linked trade exists). If a linked position of the same timeframe closed during the confirmation bar, or is still open at the confirmation close and required to close at the next live quote (terminal/retiring old forecast with a still-open linked trade, whether or not `AutoTrading` is enabled), `order_close_bar_lock` (§5.3) suppresses opening this forecast: log `skipped` (`reason=order_close_bar_lock`) and open no forecast for that event (the §3 event and the old position close still proceed).
- **Direction:** the confirmed event direction (`Bullish` or `Bearish`).
- **Reference price:** confirmation bar close.
- **Invalidation (fixed for the forecast's life; never moved):** Bullish → candidate candle low; Bearish → candidate candle high. Only a closed bar matters: Bullish `close[1] < invalidation` → `Failed`; Bearish `close[1] > invalidation` → `Failed`. A wick beyond it does not fail the forecast — the model defines risk first.
- **Seed TP (single TP, near and reachable):** Bullish → `reference + 1.0 × ATR(14)[1]`; Bearish → `reference − 1.0 × ATR(14)[1]`, using same-timeframe closed-bar ATR(14) on the confirmation bar. This is an ATR travel budget — never seeded from an opposing swing high/low, range edge or far target. Larger structure is only a possible later extension reference. If `ATR(14)[1] ≤ 0`, treat it as a data failure per §2.5 (`CRITICAL`) and do not open a forecast.
- **Lifespan (learned, not calculated from distance ÷ pace):** a single limit in closed bars (`N`) derived from actual past qualifying §3-confirmed reversals on the same symbol and timeframe. Replay the same §3 + §4.1–4.4 forecast-lifecycle rules only (excluding Entry/SL/lot/risk rules in §4.7–4.8) on existing closed history (read-only, no live events/logs) without a lifespan cap to measure each past outcome's lifetime in closed bars from confirmation close to `Completed` / `Failed` / stalled / new-confirmed end; only finished outcomes are sampled (an outcome still `Active` at the end of history is excluded). `N` = nearest-rank 75th percentile (P75) of those observed lifetimes, minimum 1 whole closed bar, shown as `Lifespan: up to N closed bars`. If the ready history has zero finished outcomes, lifespan is `unlearned` (no numeric `N`): still open the forecast and use no lifespan-end limit for it; it ends by TP hit, invalidation, stall or new confirmed event. Never invent a numeric `N`; when later forecasts have finished historical outcomes, compute and apply `N` normally. When `N` is learned, the forecast retires at the close of bar `N` if still `Active`. Recompute from history ending before the current confirmation bar when a new forecast opens; never update a live forecast's lifespan and never let an extension reset it. If history/data is not ready, show `Loading`/`Working`; missing history/buffers follow §2.5 `CRITICAL`. Never substitute a fixed fallback lifespan.
- `extensions_used = 0`, `elapsed = 0`, `stall_count = 0`, `status = Active`. Evaluation begins on the next closed bar after the confirmation bar.

### 4.2 Lifecycle & closed-bar update order

Only one `Active` forecast per timeframe. **Immediate execution sync (§5):** when a linked position exists, a broker TP fill immediately sets a still-`Active` forecast to `Completed` (`reason=tp_hit`), a broker SL fill immediately sets it to `Failed` (`reason=sl_hit`), and any other closure of a linked position while the forecast is still `Active` (manual user close, stop-out, broker, or mandatory safety close) immediately sets it to `Retired` (`reason=trade_closed`), without waiting for the closed bar. Execution-synced terminal forecasts are never processed again by the closed-bar steps below, and an already-terminal forecast never changes status again. A linked-position close also sets the same-timeframe `order_close_bar_lock` for that closing bar: no new forecast opens from a §3 `Confirmed` event on the same bar (§5.3). A forecast that becomes terminal at a closed bar closes any still-open linked position per §5.

On every new closed bar of that timeframe, process in this order:

1. Update §2 for the bar, then run the §3 lifecycle for the bar.
2. For any existing `Active` forecast, increment `elapsed` by 1 at the start of the bar, then resolve in this order:
   1. **Invalidation break** → `Failed` (`reason=invalidation_break`): Bullish `close[1] < invalidation`; Bearish `close[1] > invalidation` — checked first.
   2. **Current TP reached** → `Completed` (`reason=tp_hit`): Bullish `high[1] ≥ current TP`; Bearish `low[1] ≤ current TP`. TP hit ends the forecast immediately as terminal success; never move TP after it is reached or after completion (a broker TP fill syncs immediately via §5).
   3. **New §3 `Confirmed` event on this bar:** retire the still-`Active` old forecast (`Retired`, `reason=new_confirmed`) and close any linked position per §5. If its linked position is still open (due to close at the next live quote) or an `order_close_bar_lock` applies (§5.3), log the new confirmed event as skipped (`order_close_bar_lock`) and open no forecast for it — the old linked position still closes. Otherwise step 3 opens the new forecast from the new event. Any fresh confirmed event supersedes the old forecast (opposite confirmed reversal is the normal case).
   4. **Lifespan end:** if `N` is learned and `elapsed ≥ N` → `Retired` (`reason=lifespan_end`) and close any linked position per §5; no TP extension is made on the terminal bar. If `N` is `unlearned`, skip lifespan end.
   5. Otherwise apply §4.3 extension check, then §4.4 stall check.
3. Open a forecast for any newly `Confirmed` event on this bar (§4.1), unless `order_close_bar_lock` suppresses it (§5.3: log the event as skipped and open no forecast) — including when a linked position closed during this confirmation bar or any linked position of this timeframe is still open at confirmation close and required to close at the next live quote.

`Completed`, `Failed` and `Retired` are terminal — log once and never re-open. A live forecast is not cancelled by a pending/expired/failed/superseded/watch §3 event.

### 4.3 Single TP extension (lifespan-bounded when learned)

- There is always exactly one live TP (no TP2). TP history keeps previous values only for log/display.
- Extension is allowed only while the forecast is `Active`, the current TP has not been hit, and either `N` is learned with `elapsed < N` (§4.2 checks lifespan end before extension) or `N` is `unlearned` (no lifespan-end check). There is no fixed extension-count cap. At most one extension per closed bar; when `N` is learned the theoretical ceiling is `N − 1` extensions, when `N` is `unlearned` there is no lifespan ceiling, and only bars passing the proof below extend.
- **Extension proof (closed-bar candle structure only):**
  - Bullish: `low[1] > low[2]` (new higher low) AND `high[1] > high[2]` (new favourable high) AND `cp[1] ≥ 0.65` (close in top 35% of the bar's range, `cp` per §3.1).
  - Bearish (mirror): `high[1] < high[2]` (new lower high) AND `low[1] < low[2]` (new favourable low) AND `cp[1] ≤ 0.35`.
  - One colour/favourable candle alone is not proof; the structure conditions above must pass. If the proof bar has `R ≤ 0` (`cp` undefined), proof fails — no extension.
- **Step size:** Bullish → step forward by the smaller of `1.0 × ATR(14)[1]` and the distance to the next kept §2 swing high above the current TP (nearest kept pivot high inside the §2 `L = 60` lookback); if no such pivot exists, use `1.0 × ATR(14)[1]`. Bearish → smaller of `1.0 × ATR(14)[1]` and distance to the next kept §2 swing low below the current TP; if none, use `1.0 × ATR(14)[1]`. The new TP must be strictly further in favour than the current TP; never jump straight to a far major swing. If `ATR(14)[1] ≤ 0` at the extension check, do not extend; handle as an ATR data failure per §2.5 (`CRITICAL`) without changing forecast status/TP.
- An extension does not change invalidation and does not reset the learned lifespan; it increments the extension count and updates the single live TP (and counts as progress for §4.4). Extensions may continue on any later closed bar that passes all conditions, with no fixed count, but never at or after learned lifespan end (`N` learned and `elapsed ≥ N`). When `N` is `unlearned`, no lifespan-end exit applies. The forecast still ends by TP hit, invalidation, stall, new confirmed event or (when learned) lifespan end (§4.2, §4.4).

### 4.4 Stall, lifespan expiry & retirement

- **Progress:** maintain one running favourable extreme per Active forecast, initialized on the confirmation bar to that bar's `high` (Bullish) / `low` (Bearish) and updated only when a later closed bar makes a new favourable extreme. A closed bar makes progress when `high[1]` is above the running extreme (Bullish; then set the extreme to `high[1]`) or `low[1]` is below it (Bearish; then set the extreme to `low[1]`), OR when the bar produces a successful TP extension. The confirmation bar itself is not a progress bar; evaluation starts on the next closed bar (§4.1).

- **Stall:** `2` consecutive closed bars without progress → `Retired` (`reason=stall`). A progress bar resets the stall counter to `0`.
- **Lifespan end:** when `N` is learned, at the close of bar `N` (`elapsed = N`), if still `Active` after the invalidation, TP and new-confirmed checks → `Retired` (`reason=lifespan_end`). When `N` is `unlearned`, there is no lifespan-end retirement. The learned lifespan is never extended or reset by TP extensions.
- Retirement statuses: `Retired` with reason `stall` | `lifespan_end` | `new_confirmed` | `trade_closed` | `external_intervention` | `recovery_reset`.
- Summary lifecycle: `Active` → `Completed` (TP hit) | `Failed` (invalidation break, or linked trade SL hit per §5) | `Retired` (stall, lifespan end when `N` is learned, new confirmed event, linked trade closed for any non-TP/SL reason per §5, external intervention §5.11, or forced recovery reset §5.10).

### 4.5 Rule constants (fixed for all categories and timeframes)

| Parameter | Value | Used in |
|---|---|---|
| Invalidation | Candidate low (Bullish) / candidate high (Bearish); close-break only, fixed | 4.1 |
| Seed TP distance | `1.0 × ATR(14)[1]` from confirmation close | 4.1 |
| TP extensions | No fixed count; one per closed bar only on bars passing proof and before learned lifespan end (`N` learned); max `N − 1` when learned, no lifespan ceiling when `N` is `unlearned` | 4.3 |
| Extension proof | Bullish: higher low + higher high + `cp ≥ 0.65`; Bearish mirror + `cp ≤ 0.35` | 4.3 |
| Extension step cap | smaller of `1.0 × ATR(14)[1]` and distance to next kept pivot in favour | 4.3 |
| TP hit | Closed-bar `high ≥ TP` (Bullish) / `low ≤ TP` (Bearish); linked trade broker TP fill completes immediately (§5) | 4.2, 5 |
| Trade sync | Bidirectional: linked trade follows forecast Entry, initial structural SL, current TP/TP extensions and terminal closure; forecast follows any linked-trade closure — broker TP fill → `Completed (tp_hit)`; broker SL fill → `Failed (sl_hit)`; any other closure while Active → `Retired (trade_closed)`; manual SL/TP change or partial close detaches → still-Active forecast `Retired (external_intervention)` (terminal keeps status), position never touched (§5.11); plus no close/retire on opening bar and no new forecast on order-closing bar (§5.3) | 4.2, 4.7, 5 |
| Protective SL (execution only) | User input `TrailStop` default `false`; only after broker-confirmed TP extension: ext1 arms ladder (no move), ext2 net minimum-profit floor `fill_price ± entry_spread ± commission_price ± swap_cost`, ext≥3 prior TP floor `TP[n−2]`; always tightest/never loosen; broker-valid deferred; never changes forecast structural SL/TP/lifespan | 5.7 |
| Stall | `2` consecutive closed bars without progress | 4.4 |
| Lifespan | `N` = nearest-rank P75 of historical confirmed-reversal lifetimes on same symbol/timeframe (minimum 1 closed bar); zero finished samples → `unlearned` (no lifespan cap, forecast still opens); expire at close of bar `N` only when learned | 4.1, 4.4 |
| Calibration | Read-only replay of existing closed history; same §3 + §4.1–4.4 forecast-lifecycle rules only (excluding Entry/SL/lot/risk rules in §4.7–4.8; same no-fixed-count extension rule) without a lifespan cap; no lookahead | 4.1 |
| Entry price | Planned `entry_price` = first live Ask (Buy) / Bid (Sell) after confirmation bar closes; never confirmation close; actual `fill_price` recorded after fill | 4.7 |
| Entry execution | Market order only (no limit orders); accept fill at planned entry or adverse within fixed slippage allowance; never require exact fill match | 5.2 |
| Pre-order risk entry | `risk_entry = entry_price + slippage allowance` (Bullish) / `entry_price − slippage allowance` (Bearish); used for lot-loss sizing | 4.8 |
| Actual risk after fill | Recompute loss from actual `fill_price` to structural SL for actual filled volume; record/display actual risk | 4.8 |
| SL anchor | Candidate candle high (Bullish) / candidate low (Bearish) = breakout level | 4.7 |
| SL buffer | `max(0.25 × ATR(14)[1], spread + commission + slippage allowance, broker minimum stop distance)` | 4.7 |
| SL validity | Entry stays on breakout side (Bullish `entry_price > candidate high` / Bearish `entry_price < candidate low`); SL correct side of entry; inside forecast invalidation; broker minimum stop distance respected | 4.7 |
| Reward check | `NetTPRoom` (signed TP distance in forecast direction − costs, defined 4.8) `≥ Entry-to-SL distance` (baseline ≥ 1:1); block otherwise | 4.7, 4.8 |
| Commission per lot | User input `CommissionPerLot`, default `0.00` account currency per `1.0` lot round turn; price distance = `CommissionPerLot × SYMBOL_TRADE_TICK_SIZE / SYMBOL_TRADE_TICK_VALUE` | 4.8 |
| Slippage allowance | Internal fixed baseline `max(1 point, 0.10 × ATR(14)[1])` in price distance | 4.7, 4.8 |
| Max risk per trade | User input `MaxRiskPercent`, default `0.50%` of account balance (recommended safe `0.25%–1.00%`) | 4.8 |
| Total open risk cap | User input `MaxTotalRiskPercent`, default `2.00%` of account balance (recommended `2.00%–3.00%`) | 4.8 |
| Market-quality lot factor | `Calm 1.00 / Choppy 0.50`; `With-Trend 1.00 / Range-Bounce 0.75 / Against-Trend 0.50`; `Fast 1.00 / Slow 0.75`; product, never above `1.00` (internal fixed) | 4.8 |
| Min-lot trap | Clamp to `SYMBOL_VOLUME_MIN`, declare planned risk; when `Risk Bypass = false` block if `PlannedRiskPercent > MaxRiskPercent` | 4.8 |

All default values and factors above are fixed baseline constants, not indicator parameters; `MaxRiskPercent`, `MaxTotalRiskPercent` and `CommissionPerLot` are user risk/cost inputs (with the listed defaults), `Risk Bypass` is the existing fixed input and `TrailStop` is the fixed execution input (default `false`, §5.7). Same rules on M5, M15 and M30; no timeframe scaling. Any change requires an explicit spec change.

### 4.6 Logging, state & errors

- Log forecast events on state change only, one line (`ext=<count>` is total successful extensions; no fixed maximum denominator):
  - Created: `Forecast TF=M15 status=active dir=Bullish ref=1.08420 invalidation=1.08000 tp=1.08620 lifespan=5 elapsed=0 ext=0 | ctx=Against-Trend Dir=Down Quality=Choppy Pace=Slow`
  - TP extended: `Forecast TF=M15 status=active dir=Bullish event=tp_extended ext=1 tp=1.08820 elapsed=2 proof=HL+HH+cp0.72`
  - Completed: `Forecast TF=M15 status=completed dir=Bullish tp=1.08820 elapsed=3 ext=1 reason=tp_hit`
  - Failed: `Forecast TF=M15 status=failed dir=Bullish invalidation=1.08000 elapsed=2 reason=invalidation_break|sl_hit`
  - Retired: `Forecast TF=M15 status=retired dir=Bullish elapsed=5 ext=1 reason=stall|lifespan_end|new_confirmed|trade_closed|external_intervention|recovery_reset`
  - Skipped: `Forecast TF=M15 status=skipped reason=order_close_bar_lock confirmation_bar=<time> confirmed_dir=<Bullish|Bearish>`
- Execution-synced terminal states (§5) use the same Completed/Failed/Retired formats (`reason=tp_hit`, `sl_hit`, `trade_closed`, or `external_intervention` per §5.11); order/execution logs are in §5.5.
- Missing history/buffers → `CRITICAL` line per §2.5 with symbol, timeframe, component (`ATR` / `lifespan calibration`), required, available and `GetLastError()`. Never publish a placeholder forecast, fixed TP or fixed numeric lifespan. A ready history with zero finished lifespan outcomes is not an error: use `lifespan=unlearned` in logs and `Lifespan: unlearned (no bar cap)` on HUD, and still open the forecast.
- HUD/panel (when the panel exists and the chart timeframe is compatible, §5.8): show the latest forecast for each engine timeframe (`M5`, `M15`, `M30`) in its own labelled panel section, e.g. `M15 Forecast: Bullish Active | TP 1.08620 | Lifespan: up to 5 bars | Elapsed 2` (or `Lifespan: unlearned (no bar cap)`); terminal state e.g. `Forecast: Bullish Completed (3 bars)`. `Loading` / `Working` are plain labels. A forecast is not an order. On a non-compatible chart timeframe the panel shows only the out-of-range message (§5.8).

### 4.7 Entry & Stop-Loss

Entry and Stop-Loss are determined together from the candidate candle structure, ATR volatility and trading costs at the first live quote after the confirmation bar closes. §2 indicators do not choose Entry or Stop-Loss and §3 context never changes either one. Entry/SL rules never change forecast direction, TP, lifespan or the §3 event. Forecast invalidation remains the separate failure boundary; trade SL is tighter.

**Entry price:**
- Forecast reference price = confirmation bar close (used for seed TP and lifespan start).
- Executable entry = first live quote after the confirmation bar closes: Buy at Ask, Sell at Bid. Never use the confirmation bar's past close as a fill price.
- Record `entry_price` from that first quote; it is fixed as the forecast's planned Entry for the trade plan. Also record `entry_spread = Ask − Bid` from that first quote for §5.7 protective SL sizing. When the entry market order fills, the broker's actual fill (`fill_price`) is recorded separately; actual risk after fill is computed from `fill_price` (§4.8); never assume a fill at `entry_price`.
- If the first quote fails structural validity below → no trade for this forecast (`reason=entry_invalid` for wrong-side entry; `reason=sl_invalid` for SL validity). Never chase or delay entry to a later bar for the same forecast.
- Only market entry is used in the baseline (§5); no limit orders. The market order is sent at that first live quote; a small adverse fill within the fixed slippage allowance is accepted automatically, and exact fill equality at `entry_price` is never required (§5.2).
- When an Active forecast has no linked open trade and `AutoTrading = false`: compute and display the entry/SL plan only; never place a new order, and never give that forecast a delayed entry after `AutoTrading` is re-enabled (§5.9). An already-linked open trade keeps full execution management regardless of `AutoTrading` (§5.9).

**Stop-Loss (breakout structure + noise/cost buffer):**
- Bullish: anchor = candidate candle **high**; `SL = anchor − Buffer`.
- Bearish: anchor = candidate candle **low**; `SL = anchor + Buffer`.
- `Buffer = max(0.25 × ATR(14)[1], spread + commission + slippage allowance, broker minimum stop distance)`, all in price distance; `ATR(14)[1]` from the closed confirmation bar; cost components (`spread`, `commission`, `slippage allowance`) and `broker minimum stop distance` are defined in §4.8.
- **Validity (all required):**
  - Entry stays on breakout side: Bullish `entry_price > candidate high`; Bearish `entry_price < candidate low` — otherwise block (`reason=entry_invalid`).
  - Bullish `SL < entry_price`; Bearish `SL > entry_price`.
  - Bullish `SL > candidate low`; Bearish `SL < candidate high` — SL must stay inside forecast validity.
  - Entry-to-SL distance must satisfy broker minimum stop distance; if invalid or too close → block (`reason=sl_invalid`), never guess or shift SL to fit.
- **Reward check:** `NetTPRoom = TP_distance_in_forecast_direction − (spread + commission + slippage allowance + swap for projected rollovers)`, where `TP_distance_in_forecast_direction = current TP − entry_price` for Bullish and `entry_price − current TP` for Bearish (using the §4.8 conversions). `NetTPRoom` must be `> 0` AND at least equal to Entry-to-SL distance (baseline `≥ 1:1`); otherwise block (`reason=reward_risk`). Never widen TP to pass.
- **Risk Bypass = true:** skip the `reward_risk` block and the risk gates in §4.8; the entry-on-breakout-side check, structural SL formula, correct-side/inside-invalidation checks and broker-valid stop distance still apply so a valid order can be sent.
- **Structural SL fixed; execution-only protective SL:** once computed with `entry_price`, the forecast structural SL is fixed for the forecast and never changes; it is not trailed or moved. An optional broker-side protective SL on the linked trade may only tighten per §5.7 after broker-confirmed TP extensions, without changing the forecast structural SL, TP, direction or lifespan. ATR sets the buffer; §2 Quality/Pace and §3 context only reduce lot size through the §4.8 market-quality factor — they never gate or move forecast SL, direction or TP.
- **SL hit:** a linked trade's SL fill (structural or §5.7 protective SL) immediately ends the forecast as `Failed` (`reason=sl_hit`) and clears the linked trade (§5.3). Without a linked trade (`AutoTrading = false` or no order), the forecast keeps its own closed-bar lifecycle (§4.1–4.4 invalidation / lifespan / TP).
- If required quote, ATR or broker stop-distance data is unavailable → `CRITICAL` per §2.5 and no trade; never fabricate an SL.
- Logs on change only:
  - Ready: `EntrySL TF=M15 status=ready dir=Bullish ref=1.08420 entry=1.08440 anchor=1.08350 buffer=0.00050 sl=1.08300 risk=14.0pips reward_net=14.0pips rr=1.00`
  - Blocked: `EntrySL TF=M15 status=blocked dir=Bullish reason=sl_invalid|reward_risk|entry_invalid entry=... sl=...`
- HUD/panel (when the panel exists): `Entry: 1.08440 | SL: 1.08300 | Risk: 14 pips | R:R 1.00`; blocked: `Entry/SL Blocked — <reason>`.

### 4.8 Lot sizing & risk gate

Lot size is part of the forecast result. It uses account balance, maximum risk, market-quality outcomes and the Entry/SL plan from §4.7. Recompute when the Entry/SL plan is computed and before every order attempt. Lot sizing and its gates never change forecast direction, TP, invalidation or lifespan — a blocked lot only blocks trading, not the forecast.

**User inputs:**
- `MaxRiskPercent` (`double`, default `0.50`): percent of account balance risked per trade; recommended safe range `0.25–1.00`.
- `MaxTotalRiskPercent` (`double`, default `2.00`): percent of account balance allowed across all open Unibot trades on this symbol/timeframes; recommended `2.00–3.00`.
- `CommissionPerLot` (`double`, default `0.00`): account-currency broker commission per `1.0` lot round turn (set actual broker charge; use `0` only if the account is commission-free).
- `Risk Bypass` (`bool`, default `false`; fixed input).

**Price-distance conversions used by §4.7 and §4.8 (per 1.0 lot where needed):**
- `spread = Ask − Bid` (live at entry).
- `commission = CommissionPerLot × SYMBOL_TRADE_TICK_SIZE / SYMBOL_TRADE_TICK_VALUE` (price distance for `1.0` lot; tick value is account currency per tick for `1.0` lot).
- `slippage allowance = max(1 point, 0.10 × ATR(14)[1])` (fixed baseline; point = `SYMBOL_POINT`).
- `broker minimum stop distance = SYMBOL_TRADE_STOPS_LEVEL × SYMBOL_POINT` (price distance).
- `swap` = sum of current broker swap charges (signed; negative is a credit) for the forecast side for each server-time rollover crossed from entry time through `entry_time + N × PeriodSeconds()` (projected holding through learned lifespan `N`), converted to price distance for `1.0` lot using the same tick-value/tick-size conversion; when `N` is `unlearned`, project through the next server-time rollover after entry; zero when no rollover is projected/crossed. Swap may be zero, positive or negative (credit).
- `risk_entry = entry_price + slippage allowance` for Bullish; `entry_price − slippage allowance` for Bearish (adverse planning entry used for pre-order lot sizing).
- If tick value, tick size or point is unavailable or `≤ 0`, or broker stop level is unavailable or `< 0`, or `CommissionPerLot < 0` → block/`CRITICAL` per §2.5. `SYMBOL_TRADE_STOPS_LEVEL = 0` is valid (no extra broker minimum). If swap data for any projected rollover is unavailable → block/`CRITICAL`. Never assume a missing value (only `CommissionPerLot` is an explicit input).

**Formula when `Risk Bypass = false`:**

1. `RiskMoney = AccountBalance × MaxRiskPercent / 100`.
2. `LossPerLot` = account-currency loss for `1.0` lot moving from `risk_entry` to fixed `SL`, computed with MT5 `OrderCalcProfit()` for the trade side. If `LossPerLot ≤ 0` or the calculation fails → block (`reason=risk_calc_failed`); log `CRITICAL` for real data failure. Never invent a lot.
3. `RawLot = RiskMoney / LossPerLot`.
4. **Market-quality factor** (internal fixed baseline; multiply only, never above `1.00`):
   - §2 `Quality`: `Calm 1.00`, `Choppy 0.50`.
   - §3 `ctx`: `With-Trend 1.00`, `Range-Bounce 0.75`, `Against-Trend 0.50`.
   - §2 `Pace`: `Fast 1.00`, `Slow 0.75`.
   - `QualityFactor = product of the three factors`; `AdjustedLot = RawLot × QualityFactor`.
   - Wider SL / higher volatility also reduces lot directly through `LossPerLot` (no separate vote).
5. **Broker volume rules:**
   - Floor to `SYMBOL_VOLUME_STEP`; cap at `SYMBOL_VOLUME_MAX` (`max_lot_cap` when hit).
   - If below `SYMBOL_VOLUME_MIN`: clamp up to the valid minimum lot (step-aligned), mark `min_lot_clamp`, and explicitly declare the planned risk.
   - `PlannedRiskMoney = LossPerLot × FinalLot`; `PlannedRiskPercent = PlannedRiskMoney / AccountBalance × 100`.
   - **Min-lot trap:** if the min-lot clamp makes `PlannedRiskPercent > MaxRiskPercent`, block the order (`reason=min_lot_risk`) and show both planned and max risk. Never silently exceed maximum risk.
6. **Margin gate:** final lot must pass `OrderCalcMargin()` against available free margin (`ACCOUNT_MARGIN_FREE`) at Entry; otherwise block (`reason=insufficient_margin`).
7. **Total exposure gate:** sum current open Unibot risk across open M5/M15/M30 trades + proposed `PlannedRiskMoney`; for an existing open trade, open risk = `max(0, account-currency loss for actual filled volume from fill_price to its current broker protective SL per §5.7)` so locked profit contributes 0 and never offsets another trade's risk; if the sum exceeds `AccountBalance × MaxTotalRiskPercent / 100` → block (`reason=total_risk_limit`).
8. **Cost viability gate:** `NetTPRoom = TP_distance_in_forecast_direction − (spread + commission + slippage allowance + swap)`, where `TP_distance_in_forecast_direction = current TP − entry_price` for Bullish and `entry_price − current TP` for Bearish, using the price-distance conversions above; must be `> 0`; otherwise block (`reason=cost_risk`). **Never widen or move TP to pass this gate.**
9. If account balance is `≤ 0`, `MaxRiskPercent` is `≤ 0`, `MaxTotalRiskPercent` is `≤ 0`, or required broker/account data is unavailable → block/`CRITICAL` per §2.5; never fall back to a fixed lot.

**After fill:** record actual broker `fill_price` and actual filled volume (a partial IOC fill uses the actual volume; never re-send the remainder; applies to any confirmed entry fill, including an order sent just before `AutoTrading` became false under §5.9). Compute `ActualLossPerLot` = account-currency loss for `1.0` lot from `fill_price` to the structural `SL` using `OrderCalcProfit()` for the trade side; `ActualRiskMoney = ActualLossPerLot × actual filled lot`; `ActualRiskPercent = ActualRiskMoney / AccountBalance × 100`. Record/log/display this actual risk; if the calculation fails → log `CRITICAL` and never invent a value. Pre-order lot sizing uses `risk_entry`, so a fill at or better than `risk_entry` stays within `MaxRiskPercent`. A fill worse than `risk_entry` is slippage beyond the fixed allowance: when `Risk Bypass = false`, §5.4 immediately closes the position at market, logs the failure, and on confirmed closure the linked forecast immediately becomes `Retired` (`reason=trade_closed`, §5.3); when `Risk Bypass = true`, the position stays open with actual risk recorded from `fill_price`. After a §5.7 protective SL move, current open risk uses the current broker protective SL as defined in gate 7. Never hide actual risk or assume planned risk.

**When `Risk Bypass = true`:** skip the §4.7 `reward_risk` block and all balance/quality/min-lot-risk/margin/total-risk/cost-viability gates; use the valid broker minimum lot (`SYMBOL_VOLUME_MIN`, step-aligned). Structural Entry/SL validity, broker volume/order validity and `AutoTrading = true` still apply to every new entry. After fill, still record `fill_price` and compute/report actual risk (reporting only, no block). If an Active forecast has no linked open trade and `AutoTrading = false`, compute and display the forecast and planned lot only — never place a new order; an already-linked open trade continues full §5 management under graceful off (§5.9).

- Log lot decisions on change only, one line using these field formats (placeholders only; compute values from the formulas above):
  - Ready (pre-order): `Lot TF=<tf> status=ready dir=<Bullish|Bearish> entry=<entry_price> risk_entry=<risk_entry> sl=<sl> qf=<quality_factor> raw=<raw_lot> final=<final_lot> planned_risk=<pct>% max_risk=<pct>%`
  - Filled: `Lot TF=<tf> status=filled dir=<Bullish|Bearish> fill=<fill_price> final=<final_lot> actual_risk=<pct>% max_risk=<pct>%`
  - Blocked: `Lot TF=<tf> status=blocked dir=<Bullish|Bearish> reason=<min_lot_risk|risk_calc_failed|insufficient_margin|total_risk_limit|cost_risk> final=<final_lot> planned_risk=<pct>% max_risk=<pct>%`
  - Bypass: `Lot TF=<tf> status=bypass dir=<Bullish|Bearish> final=<final_lot>`
  - Clamp: `Lot TF=<tf> status=ready dir=<Bullish|Bearish> final=<final_lot> clamp=min_lot planned_risk=<pct>% max_risk=<pct>%`
- HUD/panel (when the panel exists): before fill show `Lot: <final_lot> | Planned Risk: <pct>% (max <pct>%) | QF <quality_factor>`; after fill show `Lot: <final_lot> | Actual Risk: <pct>% | Entry: <fill_price> | QF <quality_factor>`; when blocked show `Lot: Blocked — <reason>`. Compute every field from the formulas above.

### 4.9 Timeframe isolation & boundaries

- Each timeframe keeps its own active forecast, invalidation, TP history, extension count, learned lifespan (`N` or `unlearned`) and event history; forecast lifecycle and signal values use only its own closed bars and §2/§3 values. Entry/SL/lot gates in §4.7–4.8 may also read the live quote, spread, account/broker data, post-fill `fill_price` and the read-only total open-risk sum; never another timeframe's forecast or direction. No cross-timeframe forecast, no higher-timeframe veto; same rules on M5, M15 and M30.
- The only cross-timeframe input is the read-only total open-risk sum in §4.8 (across Unibot trades on this symbol/timeframes); it can only block an order, never change forecast direction, TP or lifespan.
- §4 defines forecast lifecycle, entry/Stop-Loss, risk-based lot sizing and pre-order risk gates only. It does not alter §2 Direction/Quality/Pace or §3 events; order handling and execution are defined in §5. The forecast invalidation level is a failure boundary, not automatically the order Stop-Loss.
- Cost viability is checked in §4.8; it may block an order but never widen or move the seed/current TP. Live position management, market-entry execution and terminal synchronization are defined in §5; the forecast structural SL is fixed, while execution-only protective SL tightening is defined in §5.7. Pre-order risk uses `risk_entry` and post-fill actual risk uses `fill_price`; fills worse than the fixed slippage allowance, rejection, closure, logging and recovery are defined in §5 — never hide actual risk.

## §5 Execution & Order Management

Ref: spec file → Fixed Requirements → **Trading**; uses `Unibot spec details.md` → §1 Symbol Info, §4 Forecast Engine. Used by: live trading only.

Scope: turns an `Active` §4 forecast plus its §4.7–§4.8 Entry/SL/lot plan into native MT5 execution and keeps the forecast and its linked trade synchronized. Baseline entry is **market order only** — no limit orders, no averaging, no re-entry. Each forecast owns at most one linked position. Forecast lifecycle and closed-bar analysis stay per timeframe; execution never mixes timeframes. One running Unibot instance on `_Symbol` operates the three independent `M5`/`M15`/`M30` engines and their shared panel as defined in §5.8. `AutoTrading = false` is **graceful off for new entries only** (§5.9): no new entry may start, but every already-linked open trade and its forecast continue full §5 management (TP sync, TP extensions, §5.7 protective SL tightening, terminal closes, retries and immediate closure sync); forecasts with no linked trade are display-only and never receive a later entry. Re-enabling `AutoTrading` affects only a new forecast, never an old unlinked one.

### 5.1 Ownership, preconditions & single entry attempt

- **Ownership tag:** fixed internal magic number plus order comment `UNIBOT;<TF>;<confirmation_bar_time>`. Unibot manages only its own tagged positions/orders on `_Symbol`; never modify or close unrelated orders. The tag links a trade to its own timeframe forecast only.
- **Preconditions for the one entry attempt:**
  - `AutoTrading = true`;
  - §1 Market State is `Open` at the first live quote;
  - forecast is `Active` and the §4.7 Entry/SL plan is structurally valid (including `Risk Bypass` structural checks);
  - §4.8 lot result is ready with all required gates passed (or `Risk Bypass = true`);
  - no linked position exists for this forecast and no other linked Unibot position is active on this timeframe.
- The market entry is attempted **once**, immediately at the first live quote after the confirmation bar closes, for `FinalLot` with fixed structural §4.7 `SL` and current forecast `TP`. Never retry on a later bar, never chase price, never add to the position.
- If any precondition fails, or the order is rejected/not filled, log once and place no trade for that forecast. The forecast still follows its own §4 closed-bar lifecycle; no pending order is created. If `AutoTrading = false` at the entry point, that forecast stays unlinked/display-only and never receives an entry later, even after `AutoTrading` is re-enabled (§5.9).

### 5.2 Market entry & accepted fill tolerance

- **Order request:** market Buy at Ask / Sell at Bid; volume `FinalLot`; SL = fixed structural §4.7 SL; TP = current forecast TP.
- **Deviation:** from §4.8 `slippage allowance`, `slippage_points = max(1, floor(slippage allowance / SYMBOL_POINT))`, passed as the order's maximum price deviation. If `SYMBOL_POINT ≤ 0` or related broker data is unavailable/`≤ 0` per §4.8 → block/`CRITICAL` per §2.5, no order.
- **Filling mode:** choose only a broker-supported mode from `SYMBOL_FILLING_MODE`: prefer `ORDER_FILLING_FOK`, else `ORDER_FILLING_IOC`. If neither is supported → block (`reason=filling_mode_unavailable`), log, no order. Never send an unsupported filling mode or guess one.
- **Accepted fills (exact fill equality is never required):**
  - fill at `entry_price` or favorable, OR
  - adverse fill within the fixed allowance: Bullish `fill_price ≤ risk_entry`; Bearish `fill_price ≥ risk_entry` (`risk_entry` per §4.8).
  Accept automatically without rejecting or re-quoting merely because price moved slightly. Record actual `fill_price` and actual filled volume; compute actual risk per §4.8; attach/verify the fixed structural SL and current TP on the filled position.
- **Fill outside breakout side:** if an actual fill is no longer on the breakout side (Bullish `fill_price ≤ candidate high`; Bearish `fill_price ≥ candidate low`), the structural entry is invalid: immediately close the position at market per §5.4 and log `entry_invalid_fill`. This check takes precedence over the §5.4 adverse-slippage guard (a fill that is both outside the breakout side and worse than `risk_entry` is closed and logged once as `entry_invalid_fill`). This applies even when `Risk Bypass = true`.
- **Partial fill (IOC):** accept the actual filled volume; an unfilled remainder is canceled and never re-sent; actual risk uses the actual filled volume; SL/TP apply to the filled position.
- **Missing SL/TP after fill:** set the fixed structural SL and current TP immediately. If setting either is rejected, retry per §5.4 while the position remains open; if the fixed structural SL still cannot be set → close the position at market per §5.4 and log `sl_set_failed`; never leave a linked position without fixed structural SL. After entry, only §5.7 may tighten the broker protective SL.
- **Rejected or unfilled entry:** log the broker retcode/reason once; no retry and no later entry for this forecast. The forecast remains `Active` and follows its closed-bar lifecycle.

### 5.3 Forecast ↔ trade synchronization

**Bidirectional sync meaning:** the linked trade follows the forecast for Entry, initial structural SL, current TP and every TP extension, and terminal forecast closure; its broker protective SL may only additionally tighten per §5.7 without changing the forecast. The forecast follows the linked trade for any closure: TP fill → `Completed (tp_hit)`; SL fill (structural or §5.7 protective) → `Failed (sl_hit)`; any other closure while the forecast is still `Active` → `Retired (trade_closed)`.

- **While forecast `Active` — TP sync and §5.7 protective SL only:** on each successful §4.3 TP extension, modify the linked open position's TP to the new current TP immediately. Entry and the forecast structural SL never change; the linked position's broker SL changes only by the §5.7 protective ladder after the TP extension is broker-confirmed, never by any other trail/move; never recompute/reset `N`. If TP modification fails (temporary broker error, freeze/stops check), keep the old TP and current SL, log on change and retry on each subsequent live tick while the forecast stays `Active`; never assume a modification succeeded. If no linked position exists, ignore.
- **Terminal forecast → linked trade:** any forecast terminal state (`Completed`, `Failed`, `Retired`) clears any linked pending order (none exist in the market-only baseline) and closes any linked open position at market, except `Retired (reason=external_intervention)` where the user-managed position was already detached (§5.11) and is never touched by Unibot:
  - `Completed`: the trade is normally already closed by TP; if still open, close at market.
  - `Failed (reason=sl_hit)`: the trade is already closed by SL; no duplicate close.
  - `Failed (reason=invalidation_break)`: close any still-open linked position at market.
  - `Retired (reason=stall|lifespan_end|new_confirmed)`: close any linked open position at market. `lifespan_end` is evaluated at the close of bar `N` when `N` is learned and closes on the next live quote; when `N` is `unlearned`, no lifespan-end close occurs.
  - `Retired (reason=recovery_reset)`: forced reset per §5.10; discard the forecast and close the affected timeframe's linked open position at market as part of the forced cleanup.
  - `Retired (reason=external_intervention)`: the position was detached and is user-managed (§5.11); no close, modification or further management is sent.
  - `Retired (reason=trade_closed)`: the trade is already closed; no duplicate close.
  - Close with market order and `slippage_points`. If the close is rejected/fails (broker error, freeze level, market closed, terminal trading disabled), retry on each live quote when Market State is `Open` until the broker confirms the position closed; never assume it closed; the current broker SL (structural or §5.7 protective) remains active; log error on change.
- **Trade event → forecast (immediate):**
  - linked position closed by broker TP (any time, including intrabar) → if forecast still `Active`, immediately `Completed` (`reason=tp_hit`); log once; never process that forecast again on closed bars. An already-terminal forecast keeps its terminal status.
  - linked position closed by broker SL (any time, including intrabar; structural or §5.7 protective SL) → if forecast still `Active`, immediately `Failed` (`reason=sl_hit`); log once; never process that forecast again on closed bars. An already-terminal forecast keeps its terminal status.
  - linked position closed for any other reason while forecast still `Active` (manual user close, stop-out, broker, or mandatory safety close `entry_invalid_fill` / `sl_set_failed` / `excess_slippage`): immediately `Retired` (`reason=trade_closed`), log once, clear link; no re-entry for that forecast. If forecast was already terminal, it keeps its terminal status.
- **Lifespan clock:** learned `N` counts closed bars from confirmation close (§4.1) and is the only duration clock. Order placement/fill never starts another timer or resets `N`; TP extensions never reset `N`. If `N` is `unlearned`, there is no N-bar expiry for forecast or trade; the forecast still ends by TP hit, SL hit, invalidation, stall or new confirmed event.
- **Opening-bar rule:** a forecast opens at the close of its confirmation bar; that confirmation bar is its opening bar and the forecast cannot become terminal on it (§4.1; evaluation begins on the next closed bar, and no linked trade exists yet for that forecast). A linked trade's opening bar is the bar containing its entry fill. Unibot never sends a voluntary strategy close for that trade on its opening bar; a closed-bar forecast decision at the close of the trade's opening bar executes its close order on the first live quote after that bar closes (the next bar), never within the opening bar. Only closures that are not voluntary strategy actions — broker SL/TP fills, broker stop-out, external/manual user close, and mandatory safety closes (`entry_invalid_fill`, `sl_set_failed`, `excess_slippage`) — can close the trade on its opening bar; unavoidable protection/market events still sync the forecast immediately per §5.3.
- **Order-close bar lock:** when a linked position of a timeframe closes for any reason, record its closing bar `B` (bar open time of the live bar when the close is observed/executed; if the close happened while Unibot was off and is resolved on recovery from broker deal history per §5.10, `B` is the bar of that timeframe containing the actual broker closing deal time, never the recovery/open time). No new forecast may open on or for bar `B` on that timeframe: any §3 `Confirmed` event whose forecast opening/entry processing would occur on bar `B` is logged `skipped` (`reason=order_close_bar_lock`) and opens no forecast or trade. If a linked position is still open at a confirmation close and is required to close at the next live quote (terminal/retiring old forecast with a still-open linked trade, whether or not `AutoTrading` is enabled), the same lock suppresses opening the new forecast from that event at confirmation close, because that close defines the order-closing bar; log `skipped` and open no forecast. Processing on a later bar may open normally once no close is pending and its closing bar has passed. If the offline closing deal's bar has already closed by recovery, record `B` but it blocks no current or later bar. The lock is per timeframe; other timeframes are unaffected.
- **Same-bar handover:** if a new §3 `Confirmed` retires the old forecast while its linked position is still open, the old forecast retires and the old position closes first at the next live quote; no new forecast opens from that confirmed event (logged skipped, `order_close_bar_lock`) and no new entry is attempted. If the old forecast has no open linked position, open the new forecast normally at confirmation close, subject to any earlier closing-bar lock. When both a close and a new entry could otherwise occur on the same bar, close the old position first and never hold two Unibot-linked positions on one timeframe; a user-detached position (§5.11) is not linked and does not block a later new forecast or trade.

### 5.4 Adverse-slippage guard, retries & ownership recovery

- **Entry fill worse than `risk_entry` (beyond fixed allowance), after the breakout-side check in §5.2 passes:**
  - `Risk Bypass = false`: immediately close the filled position at market with `slippage_points`; log it per §5.5 (`reason=excess_slippage`) with `fill_price` and actual risk; never leave it open. Once the broker confirms the position closed, any still-`Active` linked forecast immediately becomes `Retired` (`reason=trade_closed`, §5.3) and is not re-entered; until confirmed, keep retrying the close and do not assume it closed. If this close fails, retry on each live quote while Market State is `Open` until closed; the structural SL remains attached.
  - `Risk Bypass = true`: keep the position (risk gates are bypassed); record/display actual risk from `fill_price`; log the bypassed adverse fill. Never silently treat it as equal to planned risk.
- **Retry discipline:** entry orders are never retried or sent twice. TP modification, protective SL modification (§5.7) and mandatory safety/terminal/adverse-slippage closes are idempotent and retried on live quotes until the broker confirms the result; log each distinct error on change only, never spam every tick; never invent a different price/lot/ticket to force a result.
- **Broker constraints:** respect `SYMBOL_TRADE_STOPS_LEVEL`, `SYMBOL_TRADE_FREEZE_LEVEL` and broker order validity on modifications/closes; if a requested change is rejected by a broker constraint, keep the current valid TP/SL and retry per the rules above; never widen TP or shift SL to fit.
- **Restart/reinit recovery:** identify Unibot positions by `_Symbol` + ownership magic/tag (`UNIBOT;<TF>;<confirmation_bar_time>`). Restore all three engine states and relink matching forecasts per §5.10; chart-timeframe changes and input-change reinitializations while the EA remains running are continuations, never fresh starts (§5.8). Recover the broker's actual current SL/TP as the trade state, preserve `current_SL` monotonically and never reset it to the forecast structural SL or loosen it (§5.7); never adopt unrelated or manual positions. If a tagged position cannot be matched or required broker data is unavailable → log `CRITICAL` per §2.5 and never invent a link, fill or risk value. If required broker deal history needed to resolve a linked position that closed while Unibot was off is unavailable → forced safe reset per §5.10.
- **Missing position / unknown close:** while running, if a linked position no longer exists and no TP/SL close event was observed, treat the trade as closed for an unknown reason: clear the link; if its forecast is still `Active`, immediately set it `Retired` (`reason=trade_closed`), log once; an already-terminal forecast keeps its terminal status; never reopen or re-enter. During restart/reopen recovery, first verify the broker position and, if it is gone, use broker deal history per §5.10 before changing any forecast status; if that history is unavailable/inconclusive, do not guess a status — run the forced safe reset per §5.10.

### 5.5 Logging & HUD

- Log execution events on change only, one line, placeholders only (values from the formulas above):
  - Entry filled: `Order TF=<tf> status=filled dir=<Bullish|Bearish> tag=<confirmation_bar_time> entry=<entry_price> fill=<fill_price> sl=<sl> tp=<tp> lot=<filled_lot> dev=<slippage_points>p actual_risk=<pct>%`
  - Entry rejected: `Order TF=<tf> status=rejected dir=<Bullish|Bearish> reason=<filling_mode_unavailable|market_closed|<broker_retcode>> entry=<entry_price>`
  - TP sync: `Order TF=<tf> status=tp_updated tp=<tp>`
  - SL moved: `Order TF=<tf> status=sl_moved ext=<n> stage=<min_profit|tp_milestone> prev_sl=<old_sl> sl=<current_sl>`
  - Detached (user takeover, §5.11): `Order TF=<tf> status=detached ticket=<ticket> reason=external_intervention volume=<remaining_volume> sl=<current_sl> tp=<current_tp>`
  - Closed: `Order TF=<tf> status=closed dir=<Bullish|Bearish> reason=<tp_hit|sl_hit|forecast_completed|forecast_failed|forecast_retired|trade_closed|entry_invalid_fill|sl_set_failed|excess_slippage|recovery_reset> sl_kind=<structural|min_profit|tp_milestone> fill=<fill_price> actual_risk=<pct>%` (`sl_kind` is the protective SL in force at closure; on `reason=sl_hit` it is the SL kind that was hit). `reason=trade_closed` is an observed manual/user/other full closure while linked; a detached user-managed position closure is only a `trade_event`/detached-record pruning event, never an Unibot `Order closed` or forecast sync.
- HUD/panel (when the panel exists): when a linked trade exists show `Trade: Open #<ticket> | <filled_lot> @ <fill_price> | TP <tp> | SL <current_sl>` (append `(struct <structural_sl>)` when current SL has moved; append `| AutoTrading Off` if `AutoTrading = false`); when no linked trade exists and `AutoTrading = false` show `Trade: Off`; when a close/modify is pending show `Trade: Working`; never show a trade as closed or an SL modification as done until broker confirmation, and never duplicate the forecast status lines in §4.6.
- Missing execution data/broker error → log with symbol, timeframe, component, required/available value and broker retcode/`GetLastError()`; data/buffer failures follow §2.5 `CRITICAL`; never fabricate a fill, order ticket or risk value.

### 5.6 Boundaries

- Baseline execution is market entry only: no limit/pending orders, no averaging, no re-entry for the same forecast, and no free-form trailing SL. Forecast structural SL anchors the trade; execution-only protective SL may only tighten per §5.7. Forecast entry, structural SL and `N` stay fixed; forecast TP changes only by §4.3 extensions, and §5.7 tightens only the broker protective SL.
- Forecast and order are linked bidirectionally only as defined here: the linked trade follows forecast Entry, initial structural SL, current TP/TP extensions and terminal forecast closure (plus execution-only §5.7 broker SL tightening that never changes the forecast); the forecast follows any linked-trade closure — broker TP fill → `Completed (tp_hit)`, broker SL fill (structural or protective) → `Failed (sl_hit)`, any other closure (manual/user, stop-out, broker, mandatory safety close, unknown close) → `Retired (trade_closed)`. No voluntary close or forecast retirement occurs on the opening bar, and no new forecast opens on an order-closing bar (§5.3). Forecast lifecycle remains closed-bar based except these immediate execution events.
- Execution never changes §2 Direction/Quality/Pace or §3 events, never crosses timeframes except the read-only §4.8 total open-risk sum, and never starts a new entry when `AutoTrading = false`. Under graceful off (`AutoTrading = false`), already-linked open trades remain fully managed per §5.9. Any change to execution rules, the §5.7 protective-SL ladder/input, or limit orders requires an explicit spec change.

### 5.7 Execution-only profit protection (`TrailStop`)

Ref: spec file → Fixed Requirements → Trading; uses §4 Forecast Engine and §5.1–§5.6. Scope: optional broker-side protective SL tightening for the linked open position only. It never changes the forecast record, direction, invalidation, TP/TP extensions, structural SL, lifespan `N` or elapsed bars. The forecast structural SL remains the original §4.7 value; the trade stores a separate protective `current_SL` on the broker position. No independent ATR/tick trailing calculation is performed: protective SL changes are driven only by successful §4.3 TP-extension events (already computed from closed bars). If any broker SL (structural or moved) is hit, §5.3 still immediately sets the active forecast to `Failed` (`reason=sl_hit`); execution logs `sl_kind` to distinguish the structural SL from protective stages.

- **Input:** `TrailStop` (`bool`, default `false`; fixed execution input, not an indicator parameter). `false` = no protective SL movement; the current broker SL is left unchanged (structural if never moved). `true` = enable the extension ladder below while the forecast is `Active` and the linked position is open, including while `AutoTrading = false` during graceful off (§5.9).
- **Ladder** (`n` = successful TP extensions; `TP1` = TP after extension 1, `TP2` after extension 2, etc.; `entry_spread = Ask − Bid` recorded at the first live entry quote per §4.7; `fill_price` = actual broker filled entry price; `commission_price` = the §4.8 `commission` price distance per `1.0` lot; `swap_cost` = the §4.8 signed `swap` price distance for the forecast side recorded for the entry plan, positive cost / negative credit):
  - `n = 0`: no move; structural SL.
  - `n = 1`: ladder armed; no SL move yet (first move is at `n = 2`).
  - `n = 2`: minimum-profit floor uses the actual fill price so an adverse fill within the allowed slippage does not shrink or break the locked profit: Bullish `fill_price + entry_spread + commission_price + swap_cost`; Bearish `fill_price − entry_spread − commission_price − swap_cost` (`stage=min_profit`).
  - `n ≥ 3`: floor = `TP[n − 2]` (extension 3 → `TP1`, extension 4 → `TP2`, extension 5 → `TP3`, …; `stage=tp_milestone`). The `n = 2` minimum-profit floor remains in force.
  - Effective candidate SL is the tightest of `current_SL` and every earned floor: Bullish = maximum, Bearish = minimum. It must strictly tighten (`new > current_SL` Bullish; `new < current_SL` Bearish); never loosen or reset, and send no modification when the tightest floor is not strictly tighter than `current_SL`.
- **Order of operations:** advance a ladder stage only after the linked position's broker TP has been successfully modified to the forecast's current TP for that extension (§5.3). If TP modification is pending/failed, keep the old TP and old SL and retry TP first; do not advance protective SL on an unconfirmed TP extension. Once TP is confirmed, compute and attempt the latest applicable protective SL; if multiple extensions occurred before TP confirmation, apply all earned floors in one tighten.
- **Broker validity & deferral:** the new SL must be strictly tighter, on the protective side of the live market (Bullish below Bid by the required distance; Bearish above Ask by the required distance), stay on the protective side of current TP (Bullish `SL < current TP`; Bearish `SL > current TP`), and respect `SYMBOL_TRADE_STOPS_LEVEL`, `SYMBOL_TRADE_FREEZE_LEVEL` and broker validation. If a floor is not yet broker-valid (for example, the TP milestone is not yet reached by price), keep the current valid SL, leave the floor pending, and retry on each live quote while eligible; never force it, widen SL or shift it to fit. If modification fails, keep the old SL, log the error on change and retry per §5.4; never assume success.
- **`AutoTrading = false`:** graceful off per §5.9; it never suspends management of an already-linked open trade. If `TrailStop = true`, that trade continues receiving TP sync and the ladder on every broker-confirmed TP extension while `AutoTrading = false`; its current broker SL remains unchanged only when no earned floor is strictly tighter/broker-valid. If no linked trade exists, no protective SL action is possible and an older unlinked forecast never receives an entry when `AutoTrading` is later re-enabled. Re-enabling `AutoTrading` never resets `current_SL`; for any already-linked trade it recomputes the latest applicable ladder stage from actual broker `current_SL` and extension count and applies only a strictly tighter broker-valid level.
- **Restart/recovery:** recover `current_SL` from the broker position, relink the matching forecast and sync its current TP per §5.3; once TP is broker-confirmed, compute the latest applicable ladder stage from the matching forecast's extension count; preserve `current_SL` monotonically and never overwrite a moved SL with structural SL. Missing/invalid data → `CRITICAL` per §2.5; never fabricate an SL or stage.
- **Missing data:** if `entry_spread`, commission conversion, swap cost, tick/point or broker stop data required for a floor is unavailable/invalid → log `CRITICAL` per §2.5, keep the current valid SL and never invent a floor; retry only when data becomes available. For some stages no move is required if the existing `current_SL` is already tighter.
- **Risk accounting:** the §4.8 total open-risk gate values each existing open trade with actual filled volume and its current broker protective SL: per-trade open risk = `max(0, account-currency loss for actual volume from fill_price to current_SL)`. A locked-profit position contributes `0`, never a negative offset to other trades' risk. Keep forecast structural SL and trade current SL separately for display/logs.
- **Logs/HUD:** log on broker-confirmed change only per §5.5 (`status=sl_moved`; `stage` names the floor that produced the applied tighter SL: `min_profit` or `tp_milestone`). The closed log always reports `sl_kind` per §5.5 (`structural`, `min_profit` or `tp_milestone`; on `reason=sl_hit` the SL kind that was hit). Forecast logs and §4.7 EntrySL logs continue to show the fixed structural SL. HUD shows the trade's current protective SL separately from the forecast structural SL; never show an unconfirmed modification as completed.

### 5.8 Three-timeframe runtime & panel

Ref: spec file → Fixed Requirements → **Attachment** and **Trading**. Used by: §1–§6 runtime behavior.

- **One engine set, three timeframes:** one running Unibot instance attached to a chart of `_Symbol` operates `M5`, `M15` and `M30` simultaneously as three independent engines. All three are always live and evaluate their own closed bars, indicators and state under §2–§5; the chart timeframe never selects, pauses or holds an engine. `AutoTrading`, `TrailStop` and the risk/cost inputs apply to all three engines of that instance; there are no separate per-timeframe inputs.
- **Single owner per account + symbol:** only one Unibot instance may be active for a given account login and `_Symbol` (across open charts and the shared `Common\Files` area). That owner alone runs the three engines and writes the ledger/snapshot files. Any duplicate instance for the same account+symbol must stay passive: it must not analyze, open/modify/close positions, run recovery or forced reset, or write/overwrite snapshot or ledger files; it writes a clear duplicate-owner warning only to the terminal journal and, when the chart timeframe is compatible, the panel (on non-compatible charts the panel still shows only the out-of-range text; exact panel wording deferred to panel design). Ownership is a live claim for that account login + symbol, released when the owner is removed/stops or its terminal closes (for example an exclusive shared-folder lock or a heartbeat with stale expiry), never a permanent marker; a newly started/re-attached instance may claim ownership only when no live owner exists, while an already-running passive duplicate never auto-takes over and must be reattached/restarted by the user before it can run.
- **Isolation:** each engine keeps its own candidate, forecast, learned lifespan `N`, elapsed/stall state, TP history, extension count, Entry/SL/lot state and linked trade. No direction mixing and no higher-timeframe veto; the only cross-timeframe reads remain the read-only total open-risk sum (§4.8) and shared symbol/account/broker context.
- **Panel on compatible charts:** when the chart timeframe is `M5`, `M15` or `M30`, one panel shows all three engines together in clearly labelled `M5`, `M15` and `M30` sections, each using its applicable §1–§5 status/forecast/trade display. A timeframe that is `Loading`, `Working` or blocked shows that only in its own section and never hides, pauses or blocks the other timeframes. While Market State is `Closed`, the §1.3 closed display applies on compatible charts.
- **Panel on non-compatible charts:** when the chart timeframe is any timeframe other than `M5`, `M15` or `M30`, the panel hides every trend, reversal, forecast, entry/SL, lot, trade, market-state and status section and displays only the exact text `Out of Range.. Return to M5/M15/M30`. All three engines continue normally behind it: closed-bar analysis, candidates, forecasts, new entries when eligible, TP/SL synchronization, protective SL, terminal closes, retries, and normal/ledger logging. The chart timeframe is display-only and never pauses, holds, resets, closes or blocks an engine.
- **Chart-timeframe change & re-init:** changing chart timeframe on the same chart — between M5/M15/M30 or to/from any other timeframe — is a continuation, never a fresh start. It does not change or reset any engine's candidate, forecast, `N`/elapsed/stall, extension count, links, positions, pending actions, `order_close_bar_lock` or inputs, and causes no historical back-scan or catch-up loop. If MT5 calls re-initialization for a chart-timeframe or input change, Unibot preserves/reloads the exact three-engine state and resumes without interruption. Returning to M5/M15/M30 simply shows the current full three-timeframe panel.
- **Leaving the symbol:** closing the chart, removing the EA, changing the chart symbol or closing the terminal stops that symbol's engines. Any open linked positions remain on the broker with their current SL and TP and are handled on return per §5.10.

### 5.9 Graceful off (`AutoTrading = false`)

Ref: spec file → Fixed Requirements → **Trading**. Applies to all three engines.

- **Meaning:** `AutoTrading = false` is graceful off: it prevents new entries only. It is not an emergency stop, never discards state, and never abandons an already-linked open trade.
- **No new entries:** after it takes effect, no timeframe may start a new entry. Any Active forecast with no linked open trade remains forecast/display-only under its normal §4 lifecycle and risk display; it never gets an entry while off and never gets a delayed or late entry after `AutoTrading` is re-enabled. Every forecast confirmed while off behaves the same way: it may open and display as a forecast, but no order is sent for it. An entry order already sent before the setting changed is never re-sent; if the broker confirms a fill it becomes an existing linked open trade and is managed under the next rule, while a rejected/unfilled order creates no position.
- **Existing linked trades & their forecasts continue:** every already-linked open trade (on any of `M5`, `M15`, `M30`) and its Active forecast continue full §4/§5 management without interruption while off: closed-bar forecast updates, TP modification and TP-extension sync, §5.7 protective SL tightening when `TrailStop = true`, terminal forecast market closes, pending TP/SL/close retries, opening-bar and order-close bar rules, and immediate forecast sync on broker TP/SL or any other closure. When a linked trade closes, its link clears and no new trade starts while off; other timeframes with linked open trades continue independently.
- **Re-enable:** setting `AutoTrading = true` restores eligibility for new entries only. It never revives or enters an older unlinked forecast and never resets current SL/TP; only a new §3 `Confirmed` event evaluated while `true` may open a new forecast and attempt entry under §5.1. Existing linked trades simply continue.
- **State preservation:** changing this input (including any MT5 re-initialization caused by the input change) preserves all three engine states, broker positions, current SL/TP, pending modifications/closes, pending ladder stages and locks exactly. It is not a fresh EA start and triggers no reset, lookback or missed-bar replay.

### 5.10 Restart/reopen recovery & forced reset

Ref: spec file → Fixed Requirements → **Recovery**. Scope: EA start after chart close/reattach, EA removal/re-attachment, terminal close/reopen, and recovery from saved state. (Input-change and chart-timeframe re-initializations while the EA stays attached are continuations under §5.8–§5.9.)

- **Recovery basis:** Unibot keeps local recoverable state for all three engines separately from the §6 diagnostic ledger using the per-timeframe recovery snapshot and companion detached-ticket registry defined in §5.12. On restart/reopen, restore saved state for `M5`, `M15` and `M30`, then verify it against current broker open positions and broker deal history before sending any action. Broker actual `fill_price`, filled volume, current SL and current TP are authoritative for an open position; recover them as-is and preserve `current_SL` monotonically (never reset it to the forecast structural SL or loosen it, §5.7). Never fabricate a fill, ticket, SL/TP, forecast state or outcome.
- **Saved pending entry attempt:** if the snapshot saves an entry intent/attempt whose broker fill was not yet confirmed, verify its outcome from broker orders/deals/positions (ownership tag/`action_id`/saved order ticket) before any recovery action; never re-send the market order. If it filled and the position is still open, treat the position as the saved linked trade below: adopt broker actual fill price and filled volume; verify SL/TP against the submitted fixed structural SL and current forecast TP and apply a missing one per §5.2, treating any unexplained external volume/SL/TP difference under §5.11. If it filled and the position has since closed, resolve the closure by the closed-trade rule below. If the broker confirms the order was rejected, unfilled/canceled and no position or filling deal exists, clear the pending attempt and leave the restored forecast Active but unlinked/display-only under its normal §4 lifecycle (never receive a late entry). If the order/position/fill outcome is unavailable or inconclusive, log `CRITICAL` per §2.5 and run the forced safe reset for that timeframe only below.
- **Linked trade still open:** if a matching tagged position still exists, first resolve any saved pending Unibot action against current broker state: a broker value equal to the saved pending target is broker-confirmed; one still equal to the prior state keeps the action pending/retry; never assume. After that, if broker actual volume, SL or TP still differs from the saved/now-confirmed Unibot state in a way not explained by the pending action, detach under §5.11 before any recovery action instead of forcing state. Otherwise relink the position to its saved timeframe forecast. For any restored Active forecast (linked or unlinked), process closed bars that completed while Unibot was off in chronological order under the normal §4.2–§4.4 closed-bar rules for that existing forecast only (per timeframe); never open a new forecast or trade from any missed event. During that catch-up, run a transient, non-persisted §3 closed-bar pass over only the missed bars (starting with no active candidate at the first missed bar) solely to detect a missed §3 `Confirmed` event (same rule as §4.2 step 3, any direction); if one occurs while the restored forecast is still Active in the chronological pass, retire that forecast (`Retired reason=new_confirmed`) and schedule its linked trade to close at the next live quote (§5.3). Candidate state from that pass is never saved, restored or continued. If the forecast is terminal after catch-up (including becoming terminal during replay) and its linked position is still open, schedule/resume its §5.3 terminal close at the next live quote. If the forecast is still `Active` after catch-up and has a linked trade, sync broker TP to the forecast's current TP first (§5.3); only once that TP is broker-confirmed, apply the latest earned §5.7 ladder stage if `TrailStop = true`; then resume/retry pending actions per §5.3–§5.4. An Active forecast with no linked trade is restored/display-only under its normal §4 lifecycle; it never receives a late entry. After catch-up, discard the transient §3 state; §3 resumes fresh per §5.12.
- **Linked trade closed while Unibot was off:** if the position is gone, resolve its closure from broker deal/order history for that saved position before changing any forecast status. Inspect the position's deals in chronological order from the last broker-confirmed snapshot state: if a partial close occurred while Unibot was off, or broker order history verifies an external SL/TP modification before the final closure, treat the position as externally taken over from that event under §5.11 (`Retired reason=external_intervention` for a still-Active forecast; an already-terminal forecast keeps its terminal status), set no `order_close_bar_lock` for that later detached closure (§5.11), and do not reclassify it from the later closing deal. Otherwise (no external intervention established), classify the final closing deal: a closing deal at TP → still-Active forecast `Completed` (`reason=tp_hit`); a closing deal at SL (structural or protective) → `Failed` (`reason=sl_hit`); any other closure (manual/user, stop-out, broker, unknown/other reason) → `Retired` (`reason=trade_closed`). In this non-intervention path, map the actual broker closing deal time to that timeframe's bar containing it and set `order_close_bar_lock` for that bar per §5.3 (never the recovery time; a bar already closed by recovery simply records the lock and blocks nothing further). Log once, clear the link and never re-enter; an already-terminal forecast keeps its terminal status. While the terminal was shut, broker SL/TP remained active on the server, so deal history is the record used to learn what happened.
- **Unverifiable recovery → forced safe reset for the affected timeframe only:** if a saved linked position of a timeframe (`<TF>`) is no longer open and required broker deal history is unavailable or inconclusive (cannot be read, missing/unsynchronized, or does not establish what closed it), or recovery otherwise cannot verify a saved linked position's broker state for that timeframe, log `CRITICAL` per §2.5 with symbol, timeframe, ticket, component and `GetLastError()`/broker error. **Never guess** whether, why or at what price it closed, and do not compute a guessed forecast status, risk or P&L. Then run forced safe reset for `_Symbol` **for that affected timeframe only**:
  1. Clear only the affected timeframe's saved forecast, link, pending-action state and any transient §3 catch-up state for the symbol (never the detached-ticket registry, §5.12), and block all new entries for that timeframe. Log any known Active forecast of that timeframe once as `Retired` (`reason=recovery_reset`); nothing from its pre-reset state is carried forward. The other two timeframes keep their forecasts, links, open trades and normal operation intact.
  2. Close at market every currently open position on `_Symbol` owned by that affected timeframe (ownership tag `UNIBOT;<TF>;...` and/or its verified saved ticket for that timeframe); never close positions of healthy other timeframes, even if they share Unibot's magic number. Never modify, close or adopt any position without Unibot's magic number — manual orders and unrelated trades are never touched — and never touch a ticket recorded in the detached-ticket registry (§5.11, §5.12; consult it even if the main snapshot is missing/corrupt). If the detached registry itself is unreadable/corrupt, send no tag-only close (§5.12). Submit/retry the affected timeframe's closes while Market State is `Open` until the broker confirms all of them closed; never assume a close succeeded. Existing broker SL/TP remain active while cleanup is pending; if a targeted position closes through SL/TP first, broker-confirmed flat ends cleanup and is logged per §5.3 without a duplicate close.
  3. Keep new entries blocked **only for the affected timeframe** while its reset cleanup is pending. Once the broker confirms that timeframe's targeted positions closed (or immediately if none are open), its reset is complete: that timeframe starts fresh from the newest closed bar when its data is ready, with no carried-over candidate/forecast/link, no historical back-scan for missed signals, and normal §3–§5 rules resumed under current inputs. Forced closes set the normal `order_close_bar_lock` for that timeframe's closing bars only (§5.3).
- **Fresh start:** if there is no saved state for a timeframe and no owned active open position belonging to that timeframe exists (positions listed in the detached-ticket registry are user-managed, not owned active positions), follow the normal fresh-start rules for that timeframe only (§3.4, §4.1–§4.2). A missing snapshot with an existing owned active open position is unverifiable recovery → forced safe reset above for that affected timeframe only (§5.12). Still never adopt unrelated/manual positions and never invent a state.

### 5.11 Manual intervention (user takeover)

Ref: §4 forecast/trade sync, §5.3–§5.5, §5.7, §5.10, §5.12.

- **External-change detection:** a broker-confirmed change to a linked open position's volume (partial close), SL or TP that was not requested and confirmed by Unibot is manual/external intervention. On recovery, the same applies when the actual broker volume/SL/TP differs from the last broker-confirmed saved snapshot. Unibot's own pending/confirmed TP modifications, protective SL moves, safety closes and terminal closes are never treated as intervention; a pending Unibot action is resolved by broker confirmation/retry rules first, not guessed.
- **User takes control — detach:** when external intervention is confirmed, Unibot immediately detaches that position: clear its link and remove it from active management. If its forecast is still `Active`, mark it `Retired` (`reason=external_intervention`) once per §4.6; an already-terminal forecast keeps its terminal status. Unibot thereafter never modifies, closes, adds to, syncs TP for, tightens SL on, or otherwise touches that position — including on later terminal closes, `AutoTrading` changes, recovery or forced reset. The position stays on the broker with the user's current remaining volume, SL and TP exactly as left; the user manages it from then on. No close order is sent merely because the forecast retires by external intervention (§5.3).
- **Persistent detached record:** the detached ticket is stored in the timeframe's companion detached-ticket registry (§5.12) and ignored by all Unibot management, open-risk sums, terminal-close logic and forced-reset cleanup until the position no longer exists on the broker; once closed, it is pruned from the registry. The registry write is atomic; if it fails, log `CRITICAL`, keep the ticket in the in-memory detached set (never re-manage, modify or close it), block new entries for that timeframe and retry saving (§5.12). Because the position did not close by Unibot, no `order_close_bar_lock` is set at detachment. If the user later closes a detached position, Unibot performs no forecast sync and sets no closing-bar lock; a full manual close while still linked continues to follow §5.3 (`Retired (trade_closed)` and closing-bar lock).
- **Risk/accounting:** a detached position is no longer an Unibot-managed open trade: it is excluded from the §4.8 total open-risk sum, §5.7 ladder, lot sizing, TP synchronization and terminal closes. It remains visible in broker account equity/margin reality only. Log the detach once (forecast `reason=external_intervention` plus a trade-observation line with ticket, remaining volume, current SL/TP); HUD wording for a user-managed position is deferred to panel design.
- **User intervention while Unibot was off:** on recovery, if the broker confirms that the saved linked position still exists but its volume/SL/TP differs externally from the saved broker-confirmed state, detach it under this section instead of overwriting broker values or running forced reset. If the position is completely gone, closure is resolved from deal history per §5.10.

### 5.12 Recovery snapshot: storage, scope & durability

Ref: §5.8–§5.11 and `Unibot spec.md` → **Recovery**. Scope: small current-state snapshot for restart/reopen recovery only; separate from the §6 diagnostic ledger and never used for audit history. Snapshot field/format details below are fixed; it is not a trade/forecast data source beyond resuming verified state.

- **Files:** recovery state for the current account login + symbol + engine timeframe lives in the MT5 Common Files sandbox: `Common\Files\Unibot\<acct>\<symbol>\<TF>\` (`<acct>` = `AccountInfoInteger(ACCOUNT_LOGIN)`; `<symbol>` exact with broker suffix; a safe filename token only if a character is illegal in a Windows filename, with exact `sym=` inside; `<TF>` = `M5`/`M15`/`M30`). Each engine writes only its own two files in that folder: the main snapshot `unibot_<symbol>_<TF>.state` and the companion detached-ticket registry `unibot_<symbol>_<TF>.detached`. There is one current snapshot per state file, overwritten atomically; the detached registry holds only this timeframe's user-detached ticket IDs and detached server times, is written atomically when detachment is recorded, is never cleared by forced reset, and is pruned only when the broker confirms that ticket no longer exists. It is consulted on recovery and during forced reset even when the main snapshot is missing/corrupt, so a user-detached position is never mistaken for an active linked position. Never monthly/daily, never shared with ledger files, and no retention rotation beyond keeping the last valid snapshot/registry.
- **Saved fields per timeframe:**
  1. Header: schema/version, account login, exact symbol `_Symbol`, engine timeframe, last-save server time, EA build/version.
  2. Engine continuation: last processed closed-bar time, `order_close_bar_lock` closing bar (if any), and forced-reset pending flag/target scope for that timeframe. Detached tickets live only in the companion detached-ticket registry (§5.11), never in the main snapshot.
  3. Forecast state: saved current forecast and terminal-pending-close state — status and terminal reason if any, direction, confirmation bar/time, reference price, fixed invalidation, seed/current TP, complete TP history `TP0..TPn`, extension count `n`, learned lifespan `N` or `unlearned`, elapsed closed bars, stall count, running favorable extreme used for §4.4 progress, and entry-plan snapshot (`entry_price`, `risk_entry`, fixed structural SL, `entry_spread`, `commission_price`, `swap_cost`, lot/planned-risk values and time).
  4. Linked-trade state: ticket/position ID, ownership tag, direction, recorded `fill_price` and filled volume (actual broker values are re-read and authoritative on recovery), recorded/current broker SL with `sl_kind`, broker TP and TP-sync state, fill/open time, pending actions (entry attempt, TP modification target, protective SL target/stage, terminal/safety close/retry), and latest applicable §5.7 stage. Detached tickets come from the companion detached-ticket registry and are never relinked. If a market entry order was sent or still pending when the snapshot was written, save its pending entry attempt (`action_id`, order ticket if any, requested lot/tag/fill mode, pre-send quoting state) so recovery verifies the broker order/position/deal outcome; a market entry is never re-sent, and an unverifiable entry position is handled by forced reset per §5.10.
- **Detached-ticket registry fields:** schema/version, account login, exact symbol, engine timeframe, and for each entry the position ticket/ID and detached server time. It carries no forecast/trade state and is never used to resume management of a detached position.
- **Deliberately excluded:** §3 candidate state is **not saved or restored**. On recovery, the only §3 processing over missed bars is the transient confirmation-only pass for an existing saved Active forecast defined in §5.10; it is discarded afterward and never opens a forecast or trade. After that catch-up (or immediately on fresh start/forced reset), each engine starts §3 fresh with no active candidate and evaluates the newest closed bar once when ready as its fresh §3 start; it never back-scans beyond the §5.10 catch-up range for missed candidates, confirmations or entries. Also excluded: raw bars/ticks, indicator buffers/caches, other symbols' state, ledger history and unnecessary credentials (never save passwords/secrets).
- **Write discipline:** persist before sending any broker request as pending/intent (`Working`); persist again only after broker confirmation and state update as confirmed. Never record an unconfirmed broker action as done. Write complete record to a temporary file in the same folder, flush/close/validate, then atomically replace the current snapshot; on replacement failure keep the last valid snapshot. Save on every state change/lifecycle step and pending action change. If a new entry's intent cannot be saved, block that new entry; protective TP/SL/close management is never blocked or delayed by snapshot failure (failure rule below). The ledger is never needed to reconstruct state. Apply the same atomic temporary-write/flush/validate/replace discipline to the detached-ticket registry; write it when detachment is confirmed before treating the detach as saved. If writing the detached registry fails → log `CRITICAL` per §2.5, keep the ticket in the in-memory detached set (never manage, modify or close it), block new entries for that timeframe, and retry saving on the next event until it succeeds; forced reset never clears the registry.
- **Load/verification & failure:** validate schema/account/symbol/timeframe of both the main snapshot and the detached-ticket registry; broker values override saved trade values on reconciliation. Load the detached registry first. A missing detached registry with no read error is an empty detached set; an unreadable/corrupt detached registry → log `CRITICAL`; in that case send no tag-only close (forced reset closes only tickets positively linked by a valid main snapshot) and block new entries for that timeframe until the registry is readable. A position whose ticket is in the detached registry is never an owned active position for the rules below. Missing snapshot for a timeframe with no owned active open position → fresh start for that timeframe only (any detached position stays untouched); missing snapshot but an owned active open position exists → unverifiable recovery, forced reset that timeframe only per §5.10. Unreadable/corrupt/inconsistent snapshot for a timeframe → log `CRITICAL`; if an owned active open position belonging to that timeframe exists, recovery is unverifiable → forced reset that affected timeframe only per §5.10; if none exists, start that timeframe fresh. Snapshot/registry write failure → log `CRITICAL` and block new entries for that timeframe until saving succeeds; never block or delay protective TP/SL/close management of an already-open trade because of snapshot failure; retry saving on the next state change/event.

## §6 Diagnostic Ledger

Ref: spec file → Fixed Requirements → **Behaviour & Diagnostic Ledger**. Used by: §1–§5 and all runtime behaviour.

Scope: universal, passive, append-only local ledger of every Unibot event, data read/derived, decision, action, state movement, broker response/event and error for diagnosis, audit and future improvement. The ledger never changes forecast, risk, order or protection behaviour and never creates, sends or modifies anything. It is separate from the normal change-only logs (§2.5, §3.7, §4.6, §5.5) and is **not** the recovery snapshot; recovery snapshot rules are separate.

### 6.1 Storage, filename & retention

- **Location:** MT5 Common Files folder `Common\Files\Unibot\<acct>\<symbol>\<TF>\` (`FILE_COMMON`; create subfolders as needed). `<acct>` = current account login (`AccountInfoInteger(ACCOUNT_LOGIN)`); `<symbol>` = `_Symbol` exact (broker suffix kept); use a safe filename token only if a character is illegal in a Windows filename, and always record the exact symbol in `sym=`. `<TF>` = engine timeframe token (`M5`, `M15`, `M30`); chart-level `init`/`deinit`/out-of-range events are recorded in each engine's ledger and include the attached chart timeframe in the event payload, never as a path/fixed-header `<TF>` replacement.
- **File:** `unibot_<symbol>_<YYYY-MM>.log` — one monthly file per account+symbol/timeframe, never per day; e.g. `Common\Files\Unibot\12345678\XAUUSD\M15\unibot_XAUUSD_2026-12.log`. `<YYYY-MM>` is the server-time (`TimeTradeServer()`) calendar month; first record of a new server month opens the new monthly file.
- **Retention:** rolling one year = keep the current server calendar month plus the 11 preceding server calendar months (at most 12 monthly files) for each symbol/timeframe. At init and month rollover, delete only files matching `unibot_<symbol>_<YYYY-MM>.log` in that same account+symbol/timeframe folder whose calendar month is outside that 12-month window; never delete the current month, other account/symbol/timeframe files or unrelated files. Cleanup failure → log `CRITICAL` to the terminal journal (and on a compatible-chart panel where shown, §5.8); never blocks trading.
- **Write discipline:** append-only; never rewrite or truncate existing records. One complete record per line, flushed after every record (including before and after every broker action). Only the single active owner (§5.8) writes the ledger; multiple writers for the same account+symbol/timeframe are never assumed; every record carries `chart=<ChartID>`; write complete lines only.
- **Write failure:** failure in `FolderCreate`, `FileOpen`, `FileWrite` or flush → write `CRITICAL` to the terminal journal (and on a compatible-chart panel where shown, §5.8) with operation, path and `GetLastError()`; log the same failure on change only and retry on later ledger events. **Never block, delay or alter forecast, risk, entry, protective SL/TP, close or recovery actions because the ledger failed.** Never write a fabricated success or record.

### 6.2 Record format

- One record per line as `key=value` fields separated by ` | `: fixed header first, then event payload.
- **Fixed header every record:** `v=1 | ts=<TimeTradeServer() as YYYY-MM-DDTHH:MM:SS> | gmt=<TimeGMT() as YYYY-MM-DDTHH:MM:SS> | local=<TimeLocal() as YYYY-MM-DDTHH:MM:SS> | acct=<login> | sym=<exact _Symbol> | tf=<TF> | chart=<ChartID> | event=<event_name>`
- **Values:** log numbers at the exact precision used in the decision/gate (prices at broker digits; ratios/percentages with enough precision to preserve the check); never log a rounded value as the value that passed or failed. Escape `\`, `|` and newlines in string values. For unavailable/non-applicable fields omit them or record `missing=<field> error=<GetLastError()>`; never invent a value. Use `status=`, `reason=`, `phase=` codes and correlation fields (`action_id=`, `tag=`, `ticket=`, `order=`, `deal=`) as applicable so intent, result and state updates can be linked.
- **Baseline granularity:** every closed-bar evaluation, every state change/movement, every broker action request/result/retry, every live quote snapshot used at entry/order/modify/close, and every failure/error. Do **not** write every raw tick or every price movement in the baseline; a future raw-tick trace requires an explicit spec change and is never enabled by default.

### 6.3 Required event coverage

- `init` / `deinit`: init/deinit reason, EA version/build, account/server mode, chart symbol/timeframe/id, out-of-range state, all inputs (Risk settings, AutoTrading, TrailStop, etc.; never secrets), history/buffer readiness.
- `context`: resolved symbol `Name`/`Type` with rule evidence, digits, point, tick size/value, volume min/step/max, stops/freeze levels, filling flags, swap mode, live spread, account balance/equity/free margin.
- `market_state`: `Open`/`Closed` transitions with reason (schedule or stale tick) and quote time.
- `bar_eval`: once per newly closed bar for each engine timeframe (`M5`, `M15`, `M30`) even when no state changes, whether or not the chart timeframe is compatible: bar time/OHLC, required history/indicator buffer readiness, §2 measures/values/thresholds and Direction/Quality/Pace, §3 candidate state before/after with shape/position evidence and terminal reason, §4 active forecast before/after (status, dir, reference, invalidation, current TP, last TP, ext count, lifespan `N`/`unlearned`, elapsed, stall), each ordered §4.2 check outcome (TP hit, invalidation, lifespan end, stall, extension proof with HL/HH/cp values), new-confirmed/lock/skip outcome.
- `forecast_event`: `created` / `tp_extended` / `completed` / `failed` / `retired` / `skipped` with all record fields, reason, triggering bar and new TP/ext values.
- `entry_sl`: every Entry/SL plan result: `entry_price`, `risk_entry`, candidate anchor, ATR, spread/commission/slippage/broker-min-stop buffer components, structural SL, invalidation, all validity checks, `NetTPRoom`/reward results, block reason or ready plan.
- `lot`: every lot/risk calculation and gate: risk money/balance, `LossPerLot`, quality-factor components and product, raw/adjusted/final lot, step/floor/clamp flags, planned risk, margin/free-margin check, total open-risk components, `Risk Bypass` state, actual `fill_price`/filled volume and actual risk after fill.
- `order`: every outgoing broker action — entry market order, TP modification, protective SL modification, close, and retries — with `action_id`, `phase` (`intent` before send / `result` / `error` / `retry`), operation, ticket/side/volume, request prices and SL/TP old→new, `slippage_points`, filling mode, pre-action broker state, result retcode/comment/order/deal IDs and post-action broker state. Write `confirmed` only after broker confirmation; log rejection/unfilled once.
- `trade_event`: every broker position/deal/closure observation: ticket/order/deal IDs, type/entry, price/volume, commission/swap/profit, deal reason (`TP`/`SL`/stop-out/client/web/mobile/expert/unknown), broker time, and resulting forecast sync status; external-change detection and user-detach ticket/remaining volume/current SL/TP per §5.11.
- `trail`: every §5.7 ladder evaluation after a broker-confirmed TP extension, `AutoTrading` re-enable, `TrailStop` change or recovery: extension count `n`, TP history `TP0..TPn`, `entry_spread`, `commission_price`, `swap_cost`, earned floors, current broker SL, target candidate, strict-tighten result, broker stop/freeze/distance validity checks, applied/pending/no-op reason; `sl_moved` only after broker confirmation.
- `recovery`: every start/re-attach/reopen/reconnect/restore attempt and result (snapshot and detached-ticket registry load/save, broker position/deal verification, missed-bar catch-up range/outcome including the transient §3 confirmation-only check, per-timeframe forced-reset trigger and each affected-timeframe cleanup close result, detached-ticket registry pruning); snapshot/registry field details are defined in §5.12.
- `error`: every data/buffer/indicator/broker/order/recovery/ledger failure not already attached to an action, with symbol, timeframe, component, required/available, `GetLastError()` and broker retcode; log on change only per §2.5, never once per tick.
- **Privacy/order:** local-only; never log passwords or API secrets; login/ticket/deal IDs, prices, P&L and broker messages are allowed for diagnosis; never upload the ledger anywhere.
