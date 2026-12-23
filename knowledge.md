So the pattern for §1 should be:

Requirement — what must be true
Consequence — what happens if it is not


Use a clean 3-role stack: Pair one trend tool (like a Moving Average), one momentum tool (like RSI or MACD), and one volatility/risk tool (like ATR for stop distance).
Conventional versions (all built into MT5):

Version	Character
SMA	calmest, slowest to react
EMA	standard choice, faster than SMA
SMMA	slowest, smoothest
LWMA	fastest, most nervous

At the same period, speed order is roughly: SMMA → SMA → EMA → LWMA. A 20-period SMA/EMA lags price by about 9–10 bars on a steady trend.

Modern versions — what the evidence says:

- Hull MA (HMA) — the famous "lag-free" average. It does react much faster (about 3 bars vs 10). But the price is overshoot and whipsaw: independent tests found it flips constantly in ranges and lost money on every timeframe tested in one large study (BTC, 5m–1D); a 960-stock-year Dow test beat buy-and-hold in only 17% of cases. One study measured price crossing a 20-bar Hull line nearly twice as often as a simple average. Verdict: not suitable as Unibot's direction core — exactly the "flip on noise" problem we want to avoid.
- KAMA (Kaufman Adaptive Moving Average) — speeds up in clean trends, nearly freezes in chop. Evidence is mixed but reasonable: it reduced whipsaws vs EMA in several tests, and a 2024 gold-price study found it the most accurate of SMA/EMA/KAMA. But it is late at the start of a new trend (it needs proof before speeding up), and broad backtests show no consistent edge. Good news: it is built into MT5 natively (iAMA) — no custom code.
- FRAMA (Fractal Adaptive MA) — same adaptive idea using a different math measure. Also native in MT5 (iFrAMA). Evidence is mixed; it adapts but still lags at turns and can flip more than expected in trends.
- McGinley Dynamic — claims to hug price better. On intraday forex it behaves almost exactly like a double-length EMA — i.e., not much new information. Verdict: skip.
- T3 / ALMA / ZLEMA — smoother or faster, but the 660k-test study found no universal advantage. Verdict: not worth the complexity.
2. ADX family

Conventional: Wilder's ADX(14) with +DI/−DI. It measures strength only — it never says up or down. The 20/25 thresholds come from Wilder's 1978 commodity book; they are conventions, not universal facts.

Important MT5 detail: MT5 has two built-in ADX functions — iADX and iADXWilder. They use different smoothing. For the conventional/classic behavior, iADXWilder is the correct one.

What the evidence says about the conventional version:

- It lags by design (smoothed twice), and it stays high after a trend has ended — so it lets you into a range just as the range begins.
- Fixed threshold 25 is asset- and timeframe-specific. In one 29-year S&P study, ADX was above 25 only ~34% of days; on 5-minute charts the typical level is different again.
- Several independent tests found a fixed ADX≥25 filter reduced the number of trades without improving win rate or average result (1,596 backtests; a gold study where the filter made results worse; a Korean 10-year study where win rate fell from 29.5% to 27.8%).
- One EUR/USD 17-year comparison found the Vortex indicator beat an ADX trend filter on return and risk-adjusted return.

Modern upgrades:

- Adaptive (percentile) threshold — instead of a fixed 25, require ADX above, say, its 70th percentile over the last 200 bars. This is the single most useful modern change: the same rule then works across M5/M15/M30 and across symbols. This is the upgrade I recommend.
- Alternatives: Aroon (time since high/low), Vortex (two directional lines, earlier but noisier), Choppiness Index (directly measures range structure), Kaufman Efficiency Ratio (net move ÷ total distance traveled — very cheap, directly answers "is this chop?"). There is no universal winner in the tests; each measures a slightly different thing.

My verdict for Unibot: Keep Wilder ADX (iADXWilder) as the strength gate — never as the direction picker — but use an adaptive percentile threshold rather than a fixed 25. If we want a second, simpler "is it sideways?" check, Kaufman ER is the best modern candidate (cheap to compute, directly meaningful).

3. MACD family

Conventional: MACD 12/26/9. Its known flaws: values are in price points, so they are not comparable across symbols, timeframes, or even years of the same chart; crossovers are late in strong trends and unreliable in low momentum.

What the evidence says:

- A 220-backtest study across 44 futures markets found only 6 of 220 combinations worth trading after costs.
- Another study across 91 assets: MACD beat buy-and-hold on only 36%, and the median result was worse than buy-and-hold.
- So as a standalone direction tool, conventional MACD is weak.

Modern version — MACD-V (volatility-normalized MACD):

- Formula: (EMA12 − EMA26) ÷ ATR(26) × 100. It won the 2022 Charles H. Dow Award and the NAAIM Founders Award.
- Why it matters: a reading of 100 means the same thing on gold, EURUSD, or BTC — momentum measured in units of the symbol's own volatility. Fixed bands become meaningful: ±50 = range edge, ±150 = overextended.
- Honest evidence: independent base-rate testing shows it is average, not superior, as a standalone signal; one sealed test of its oversold-rebound rule was "promising" but not conclusive. The normalization is a genuine measurement improvement — not a magic edge.

My verdict for Unibot: MACD is the weakest of the three for direction confirmation. If we use it, use it only as a momentum fade warning (price still rising but momentum shrinking), and use the MACD-V form so the same thresholds work across all 8 symbol types. It should never vote on direction.

MT5 reality check (this decides what's practical)

Tool	Native in MT5?
SMA/EMA/SMMA/LWMA	✅ iMA
KAMA (adaptive)	✅ iAMA
FRAMA (adaptive)	✅ iFrAMA
VIDyA, TEMA, DEMA	✅ native
Wilder ADX	✅ iADXWilder
MACD	✅ iMACD
ATR	✅ iATR
Hull MA, McGinley, T3, ALMA	❌ custom code needed
MACD-V, Choppiness, Efficiency Ratio, Aroon, Vortex	❌ custom code needed

This is the practical filter: the best modern upgrades that are free and native are KAMA and FRAMA. Everything else costs custom code and testing — and per the evidence, most of it doesn't earn that cost.
Agreed. same method on every timeframe, but each timeframe observes only its own candles. 
Agreed. for direction : 1. Candles = the boss. HH/HL vs LH/LL decides Up/Down; mixed or flat = Sideways.
Agreed. Moving Average: Standard EMA and KAMA (iAMA) will be used when market Sideway.
Agreed. ADX measure Strength: Wilder ADX (iADXWilder) as the strength gate — never as the direction picker — but use an adaptive percentile threshold rather than a fixed 25. for sidewasy pass to kama already selected.
Agreed. direction & momentum: MACD-V form so the same thresholds work across all 8 symbol types. It should never vote on direction
i agreed with your advise and above is my choice.
now read spec line 13 direction structure quality pace i think all can be define now by unibot by proper using of these item. am i right? just say yes, if no further suggest.

Yes — you're right. All three can now be defined from the agreed set. One small addition for Pace:

1. Direction — candles (HH/HL vs LH/LL) decide; EMA confirms position and slope; KAMA takes over the Sideways read; ADX percentile is only the strength gate, never a voter. ✅ Fully covered.
2. Structure Quality (Calm / Choppy) — the candles decide: how much the hills and valleys overlap, how deep the pullbacks go, and whether price respects the EMA/KAMA line. ADX percentile confirms it (low strength = Choppy). ✅ Covered — just needs those candle-side measures written down explicitly.
3. Pace (Slow / Fast) — MACD-V magnitude already gives momentum relative to the symbol's normal volatility, which is most of "pace." To make it exact, add one simple ruler: distance traveled per bar ÷ ATR (how many normal bar-ranges price covers each bar). Fast above a threshold, Slow below. ✅ Covered, with ATR as the ruler — and ATR is already inside MACD-V, so nothing new is needed, just read it separately.

Use these five:

1. Rejection wick — hammer / shooting star
2. Engulfing
3. Piercing / dark cloud
4. Outside / key reversal
5. Doji / spinning top — Watch only (not a real reversal signal by itself)
candidat: 1. Position check first — is the candle at a valid edge (swing level, leg extreme, range edge)?
2. Shape check second — does the candle match one of the reversal families?
3. Both pass → Candidate on that closed candle
so two closed candle first is candidate 2nd to  confirm/not confirm.
Detect shape + position → Candidate → Confirmed / Failed / Expired → Confirmed event goes to §2 context + Forecast/Entry engine
