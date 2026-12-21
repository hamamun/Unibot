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
