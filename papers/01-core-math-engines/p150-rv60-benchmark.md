[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Atlas.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/p150-rv60-benchmark/)

# BCR-WP-012 · Atlas

**P150 Donchian Breakout + RV60 Benchmark Sizer**

*Atlas — The Weight-Bearing Breakout Benchmark*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-012` |
| **Designation** | **Atlas** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | 4h completed UTC candles (14,400 s bar width; 2,191.5 bars/year on 365.25-day calendar) |
| **Universe** | Kraken BTC/USD (XBTUSD) spot, long-or-cash only |
| **Formal Equations** | 7 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Atlas.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/p150-rv60-benchmark/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`P150 + RV60` is Black Candle's canonical 4-hour Bitcoin trend-following benchmark against which all Phase 1.5, Phase 2, Black Candle `#668`, and Round 1–5 sizing/exit/regime challengers are measured. It pairs a slow, contiguous **150-bar high / 75-bar low Donchian breakout channel** (`25 days` entry lookback, `12.5 days` exit lookback on 4h bars) with an entry-frozen **$`2 \times \text{ATR}_{14}`$ protective stop** and a **20% annualized volatility-target sizer (`RV60`)** quantized to integer basis points.

Across multi-year pre-2025 Kraken spot studies (`2015–2024`), `RV60` established the high-water Tier-X reference bar: simpler lag/blend perturbations (`Lag60`, `RV180`, `Phase`, `Discord`) failed to beat `RV60` consistently after 80 bps retail fees, motivating the full `HarTiltM3Sizer` and `StagedConvexityBuyer` architectures.

## 2. Algorithm Specification

### Inputs

- Contiguous completed `4h` OHLCVT bars `CausalOHLCVT(open_ts, close_ts, open, high, low, close, volume, trades, contiguous_prev)`.
- Minimum warmup: `180` completed `4h` bars (strictly contiguous across the trailing `150` bars: `open_ts[t] - open_ts[t - 150] == 150 * 14400`).

### Step-by-Step Rules

1. **Channel Validity:** Require contiguous span over the prior `150` completed bars (`valid_channel[t] == True`) and finite Wilder `ATR14[t]`.
2. **Primary Breakout Signal (`raw_break`):** Enter when flat and `close[t] > max(high[t - 150 : t])` **and** `raw_reset_ok[t]` holds (prior bar was valid, contiguous, and **not** already in `raw_break`, preventing stale continuation re-entries).
3. **RV60 Entry Weight:** Compute 60-bar trailing annualized log-return volatility `R_t`, clip `0.20 / R_t` to `[0.01, 1.00]`, and floor to integer basis points (`1e-4`).
4. **Ordinary Signal Exit:** When holding, exit 100% on completed bar `t` if `valid_channel[t]` and `close[t] < min(low[t - 75 : t])`.
5. **Protective Stop:** Freeze protective stop at `fill_price - 2.0 * ATR14(t)` (monitored on 1m lows / live bid; unconditional `0 ms` market exit on breach).

### Invariants

- Strictly causal (`<= t`): entry uses `high[t - 150 : t]` (excluding bar `t`'s own high) and executes on the next available post-close quote (`+60 s` ordinary delay).
- Zero lookahead and zero gap interpolation: any missing 4h bar invalidates `valid_channel[t]` and suppresses new entries until 150 contiguous bars recover.

## 3. Mathematical Formulation

Let $`C_t, H_t, L_t`$ denote the close, high, and low of completed 4-hour bar $`t`$, and $`r_t = \ln(C_t / C_{t-1})`$ the contiguous bar log return.

**Donchian Channel Signals & Reset:**

```math
\text{HI}_{150,t} = \max_{1 \le k \le 150} H_{t-k}, \qquad \text{LO}_{75,t} = \min_{1 \le k \le 75} L_{t-k} \tag{1}
```

```math
b_t = \mathbf{1}\!\left\{\text{valid}_t \wedge C_t > \text{HI}_{150,t}\right\}, \qquad \text{enter}_t = \text{flat}_t \wedge b_t \wedge \neg b_{t-1} \wedge \text{contig}_t \tag{2}
```

```math
\text{exit}_t = \text{long}_t \wedge \text{valid}_t \wedge \mathbf{1}\!\left\{C_t < \text{LO}_{75,t}\right\} \tag{3}
```

**RV60 Annualized Volatility & Basis-Point Quantized Weight:**

```math
R_t = \sqrt{2191.5} \cdot \sqrt{\frac{1}{59} \sum_{j=0}^{59} \left(r_{t-j} - \bar{r}_{60,t}\right)^2}, \qquad \bar{r}_{60,t} = \frac{1}{60}\sum_{j=0}^{59} r_{t-j} \tag{4}
```

```math
w_t^{\text{RV60}} = \frac{1}{10000}\left\lfloor 10000 \cdot \operatorname{clip}\!\left(\frac{0.20}{R_t},\; 0.01,\; 1.00\right) \right\rfloor \tag{5}
```

**Wilder ATR(14) & Entry-Frozen Protective Stop:**

```math
\text{TR}_t = \max\!\left(H_t - L_t,\; |H_t - C_{t-1}|,\; |L_t - C_{t-1}|\right), \qquad \text{ATR}_{14,t} = \frac{13}{14}\text{ATR}_{14,t-1} + \frac{1}{14}\text{TR}_t \tag{6}
```

```math
P_{\text{stop}} = P_{\text{fill}} - 2.0 \cdot \text{ATR}_{14,t_0} \tag{7}
```

**Companion Baseline Schedules (`compute_baseline_sizing_schedules`):**

- **RV180:** $`R_{180,t} = \sqrt{2191.5 \cdot \frac{1}{180}\sum_{j=0}^{179} r_{t-j}^2}`$, $`w_t = \operatorname{bp}(0.20 / R_{180,t})`$.
- **Lag60:** $`R_t^{\text{Lag60}} = R_{t-1}`$ (one-bar lagged RV60).
- **Phase / Tilt / Discord (`#644` research benchmarks):** $`v_{\text{phase}} = \frac{6 v_6 + 18 v_{42} + 18 v_{180}}{42}`$; $`q_k = r_k^2 (1.5\,\mathbf{1}_{r_k\lt 0} + 0.5\,\mathbf{1}_{r_k\ge 0})`$; $`w_{\text{discord}} = \operatorname{bp}\!\left(\frac{0.20}{R_t}\left(1 - \frac{\vert V_6 - V_{180}\vert }{2(V_6 + V_{180})}\right)\right)`$.

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`C_t, H_t, L_t`$ | Completed 4h close, high, low prices |
| $`r_t`$ | Contiguous bar log return $`\ln(C_t/C_{t-1})`$ |
| $`R_t`$ | 60-bar annualized sample SD of log returns |
| $`\operatorname{bp}(\cdot)`$ | Integer basis-point floor in $`[0.01, 1.00]`$ |
| $`\text{ATR}_{14,t}`$ | 14-bar Wilder Average True Range (`seed_cap=500`) |

## 5. Governance & Research Firewall

- **Status:** Active Research Benchmark & Control Anchor (LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Moreira, A., & Muir, T. (2017). *Volatility-Managed Portfolios*. Journal of Finance
2. Cederburg, S., O'Doherty, M. S., Wang, F., & Yan, X. (2020). *On the Performance of Volatility-Managed Portfolios*. Journal of Financial Economics
3. Daniel, K., & Moskowitz, T. J. (2016). *Momentum Crashes*. Journal of Financial Economics
4. Grobys, K. (2025). *Cryptocurrency momentum has (not) its moments*
5. Donchian, R. D. (1960). *High Finance in Copper*. Financial Analysts Journal, 16(6), 133–142.
6. Wilder, J. W. (1978). *New Concepts in Technical Trading Systems*. Trend Research.
7. Hudson, R., & Urquhart, A. (2021). *Technical Trading and Cryptocurrencies*. Annals of Operations Research, 297, 191–220. DOI: `10.1007/s10479-019-03357-1`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026atlas,
  author      = {{Black Candle Research}},
  title       = {Atlas: P150 Donchian Breakout + RV60 Benchmark Sizer},
  institution = {Black Candle Research},
  number      = {BCR-WP-012},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/p150-rv60-benchmark/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-011 Hermes](./microstructure-router-and-hawkes.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-013 Zeus →](../02-composable-presets-and-meta/meta-bot-single-wallet-allocator.md)
