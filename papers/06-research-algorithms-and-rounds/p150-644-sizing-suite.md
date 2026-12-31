[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Procrustes.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/p150-644-sizing-suite/)

# BCR-WP-091 · Procrustes

**P150 #644 Volatility Sizing Suite, Post-Sale Resets & 686-Arm Campaign History**

*Procrustes — The 686-Arm Sizing Calibration Bed*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-091` |
| **Designation** | **Procrustes** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC completed Kraken bars (14,400 s) for signal & sizing; 1-minute UTC bars for release-delay fills (+60 s, TTL 3600 s) and protective stop priority |
| **Universe** | Native BTC/USD; 7-altcoin Kraken transfer panel (ETH, LTC, XRP, ADA, LINK, DOT, SOL, 2022–2024 common & 2015–2024 full) |
| **Formal Equations** | 12 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Procrustes.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/p150-644-sizing-suite/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

The P150 `#644` campaign evaluated whether Black Candle's canonical 4-hour breakout engine (`150`-bar high entry, `75`-bar low exit, fixed `2 × Wilder ATR14` fill-anchored protective stop) could be improved into a deployable Kraken BTC/USD spot challenger via:

1. **Post-sale reset predicates & strong-candle entry filters** (Studies 1–2: `raw_reset`, `combined_reset`, `candle_raw`, `candle_combined`, continuous `allocation_score S`, plus `420` scanner overlays across `533` arms).
2. **Multi-horizon, downside-tilted, disagreement-discounted, and cost-budgeted position sizers** (Study 3: `Phase`, `Tilt`, `Discord`, `Cost1`, `Fee1`, alongside controls `Lag60`, `RV180`, `RV6`, `EW20`, `Haircut`, `constant_mean`, `constant_rms`, `fresh_half`, `fresh_risk1`) evaluated on the fixed 41-trade BTC schedule.
3. **Breakout-bar shock exclusion & cross-asset transfer** (Study 4: testing whether lagging the 60-bar volatility denominator by one bar (`Lag60`) genuinely beats `RV60` and a pre-fit `Uniform` scale control on BTC and transfers across 7 Kraken altcoins).

**Strict Holdout Seal:** All 686 P150 campaign records are strictly pre-2025 retrospective exploratory evidence (`< 2025-01-01T00:00:00Z`, `holdout_rows_parsed = 0`, `deployment_authority = false`).

## 2. Algorithm Specification

### 2.1 Core P150 4-Hour Engine & Execution Settlement

- **Inputs:** Contiguous 4-hour UTC OHLC bars $`(O_i, H_i, L_i, C_i)`$ with $`i \ge 180`$ and $`t_i - t_{i-150} = 150 \times 14{,}400\text{ s}`$.
- **Raw Breakout Entry:** $`C_i \gt \max_{m \in [i-150,\,i-1]} H_m`$ while flat (`btc == 0`, `pending == None`, `unlock_ts <= t_i`).
- **Post-Sale Reset Rule:**
- *First trade after account restart:* Exempt from the reset requirement (`has_prior_entry == False`).
- *`raw_reset` (canonical, Studies 2–6):* Requires `valid[i-1]`, adjacent bar $`t_i - t_{i-1} = 14{,}400\text{ s}`$, and `raw[i-1] == False`.
- *`combined_reset` (rejected, Studies 1–2):* Required `prev_strong_pulse == False` rather than `raw[i-1] == False`, which let a weak breakout bar (`2020-04-29T04:00Z`) re-arm the next bar (`2020-04-29T08:00Z`).
- **Ordinary Exit:** Valid 4-hour close strictly below the prior 75 lows, $`C_k \lt \min_{m \in [k-75,\,k-1]} L_m`$.
- **Protective Stop:** Unrounded fill-anchored stop $`\text{trigger} = p_{\text{fill}}^{\text{ask}} - 2 A_i`$ where $`A_i`$ is the capped 500-bar Wilder ATR14 computed through signal bar $`i`$ (Study 1 used tick-rounded 14-bar arithmetic ATR). Checked starting in the purchase minute itself; an earlier-minute stop cancels a pending ordinary sale.
- **Lead Cost Profiles (`standardized notional` start):**
- `paper` lead: `80 bp` fee per side (deducted in received BTC on buy, USD on sell), `2 bp` half-spread + `2 bp` slippage at `release = t_i + 60 s` (`TTL = 3600 s`), `exact-zero.10` tick rounding (`ROUND_CEILING` buy / `ROUND_FLOOR` sell), `1e-8 BTC` lots, `ordermin = 0.00006 BTC`, `costmin = exact-zero.50`.
- `base` lead: `40 bp` USD fee per side, `10 bp` buy / `5 bp` sell adverse pricing.
- **Stress Matrix:** `17` cost/delay/missingness profiles × `9` clock/priority/continuity stresses = `153` cells (`151` feasible; `2` impossible `release120` clocks).

### 2.2 Sizing Policies & Controls (`p150-sizing` & `p150-breakout-risk`)

- **Primary New Allocators (4):** `Phase`, `Tilt`, `Discord`, `Cost1`.
- **Key Comparators & Ablations:** `RV60` (`fresh_vol20`, offline benchmark), `Lag60` (1-bar lagged `RV60`), `Uniform` (embargoed prior `Lag60/RV60` scale multiplier), `RV180`, `RV6`, `EW20` (20-bar half-life EWMA), `Fee1` (zero-gap `Cost1`), `Haircut` (`0.16 / RV60`), `fresh_half` (`0.50`), `fresh` (`1.00`), `fresh_risk1` (`1%` stop-distance budget), `allocation_score` ($`S_i`$), `constant_mean`, `constant_rms`, plus `23` inherited passive/exposure/benchmark controls.
- **Frozen Parameters:** Annualization $`J = 365.25 \times 6 = 2191.5`$; target constant exact-zero.20$; integer basis-point floor $`B(f) \in [0.01, 1.00]`$; January 1 embargo cut `Jan 1 - 30 days` for `constant_mean`, `constant_rms`, `Uniform`, and `Cost1`'s `p99` minute-open gap.

## 3. Mathematical Formulation

Let $`r_m = \ln(C_m / C_{m-1})`$ be the completed 4-hour log return, $`J = 365.25 \times 6 = 2191.5`$ the annualization factor, and define the rolling mean squared return, RMS annualized volatility, and basis-point quantizer:

```math
v(k) = \frac{1}{k}\sum_{m=i-k+1}^{i} r_m^2, \qquad V(k) = \sqrt{J\,v(k)}, \qquad B(f) = \frac{\left\lfloor 10{,}000 \cdot \operatorname{clip}(f,\,0.01,\,1.00)\right\rfloor}{10{,}000}. \tag{1}
```

### 3.1 Capped 500-Bar Wilder ATR14 & Strong-Candle Filter

Over the trailing window $`m \in \{k_0, \dots, i\}`$ with $`k_0 = \max(0, i-499)`$:

```math
\text{TR}_{k_0} = H_{k_0} - L_{k_0}, \qquad \text{TR}_m = \max\!\big(H_m,\, C_{m-1}\big) - \min\!\big(L_m,\, C_{m-1}\big) \quad (m > k_0), \tag{2}
```

```math
A_{k_0+13} = \frac{1}{14}\sum_{m=k_0}^{k_0+13} \text{TR}_m, \qquad A_m = \frac{13 A_{m-1} + \text{TR}_m}{14} \quad (m \ge k_0 + 14). \tag{3}
```

For $`H_i \gt L_i`$, the strong-candle body ratio, close location, binary gate, and continuous allocation score are:

```math
B_{\text{bar}} = \frac{C_i - O_i}{H_i - L_i}, \qquad Q_{\text{loc}} = \frac{C_i - L_i}{H_i - L_i}, \qquad \text{Strong}_i = \mathbf{1}\!\left[B_{\text{bar}} \ge 0.50 \;\land\; Q_{\text{loc}} \ge 0.75\right], \tag{4}
```

```math
S_i = \max(0,\, B_{\text{bar}})\cdot Q_{\text{loc}}, \qquad w_i^{\text{score}} = \frac{\left\lfloor 10{,}000 \cdot \operatorname{clip}(S_i,\, 0,\, 1)\right\rfloor}{10{,}000}. \tag{5}
```

### 3.2 Benchmark `RV60`, `Lag60`, & Rolling Breakout-Shock Identity

Let $`R_i = \sqrt{J}\cdot\operatorname{SD}_{\text{ddof}=1}\!\left(r_{i-59 \dots i}\right)`$. Then:

```math
w_i^{\text{RV60}} = B\!\left(\frac{0.20}{R_i}\right), \qquad w_i^{\text{Lag60}} = B\!\left(\frac{0.20}{R_{i-1}}\right), \qquad w_i^{\text{Haircut}} = B\!\left(\frac{0.16}{R_i}\right), \qquad w_i^{\text{risk1}} = B\!\left(\frac{0.01\, C_i}{2 A_i}\right). \tag{6}
```

**Exact Breakout-Shock Identity (Study 4, verified to $`2.52 \times 10^{-18}`$ across $`2{,}899`$ signals):** Let $`S = \{r_{i-59 \dots i-1}\}`$ with mean $`m`$ and sum of squared deviations $`Q_S = \sum_{s \in S}(s-m)^2`$, outgoing return $`a = r_{i-60}`$, and breakout return $`b = r_i`$. Then the 60-bar sample variance as a function of the 60th observation $`x`$ is:

```math
V_{60}(x) = \frac{Q_S}{59} + \frac{(x - m)^2}{60} \implies V_{60}(b) - V_{60}(a) = \frac{(b-m)^2 - (a-m)^2}{60}, \tag{7}
```

allowing an exact telescoping decomposition around neutral weight $`w(m)`$: $`w(a) - w(b) = [w(m) - w(b)] + [w(a) - w(m)]`$.

### 3.3 `Phase`, `Tilt`, `Discord`, `EW20`, & `Cost1`/`Fee1`

1. **`Phase` (Fixed Multi-Horizon HAR Variance Blend):**

```math
P_i = \frac{6\,v(6) + 18\,v(42) + 18\,v(180)}{42}, \qquad w_i^{\text{Phase}} = B\!\left(\frac{0.20}{\sqrt{J\, P_i}}\right). \tag{8}
```

1. **`Tilt` (3:1 Downside-Weighted Semivariance Blend):** Split $`P_i = D_i + U_i`$ by replacing $`r_m^2`$ with $`r_m^2 \mathbf{1}[r_m \lt 0]`$ (for $`D_i`$) and $`r_m^2 \mathbf{1}[r_m \ge 0]`$ (for $`U_i`$), preserving full window divisors:

```math
q_m = r_m^2 \cdot \begin{cases} 1.5 & r_m < 0 \\ 0.5 & r_m \ge 0 \end{cases}, \qquad T_i = 1.5 D_i + 0.5 U_i = P_i + \frac{D_i - U_i}{2}, \qquad w_i^{\text{Tilt}} = B\!\left(\frac{0.20}{\sqrt{J\, T_i}}\right). \tag{9}
```

1. **`Discord` (Short-vs-Long Scale Disagreement Discount):**

```math
w_i^{\text{Discord}} = B\!\left(\frac{0.20}{R_i}\left[1 - \frac{\big|V(6) - V(180)\big|}{2\big(V(6) + V(180)\big)}\right]\right) \in \left[\tfrac{1}{2}\,w_i^{\text{RV60}},\, w_i^{\text{RV60}}\right]. \tag{10}
```

1. **`EW20` (20-Bar Half-Life EWMA Control):** Starting from the first $`r_m^2`$ with $`\ge 180`$ returns:

```math
\text{EW}_i = 2^{-1/20}\,\text{EW}_{i-1} + \big(1 - 2^{-1/20}\big) r_i^2, \qquad w_i^{\text{EW20}} = B\!\left(\frac{0.20}{\sqrt{J\,\text{EW}_i}}\right). \tag{11}
```

1. **`Cost1` & `Fee1` (Exact Cost- and $`p_{99}`$-Gap-Adjusted 1% Loss-Budget Bisection):** Let $`g_{99}`$ be the strictly prior embargoed empirical 99th percentile (`method="higher"`, fallback exact-zero.005$ if $`\lt 100`$ transitions) of strictly positive minute-open adverse gaps $`(C_{m-1}^{1\text{m}} - O_m^{1\text{m}})/C_{m-1}^{1\text{m}}`$ (`Fee1` sets $`g = 0`$). Compute tick-rounded adverse entry $`\hat{p}_{\text{ask}} = \text{price}_{\text{buy}}(C_i)`$ and gapped stop exit $`\hat{p}_{\text{bid}} = \text{price}_{\text{sell}}\!\big((\hat{p}_{\text{ask}} - 2A_i)(1-g)\big)`$. Bisect integer $`b \in \{100, \dots, 10{,}000\}`$:

```math
w_i^{\text{Cost1}} = \frac{1}{10{,}000}\max\!\left\{b \in \{100, \dots, 10{,}000\} \;:\; \mathcal{L}\!\left(W_0, \hat{p}_{\text{ask}}, \hat{p}_{\text{bid}}, c, \frac{b}{10{,}000}\right) \le 0.01\,W_0 + 10^{-10}\right\}, \tag{12}
```

subject to lot floor $`\ge 0.00006\text{ BTC}`$, notional floor $`\ge \`$0.50$, and nonnegative residual cash (continuous idealization $`\mathcal{L}/W_0 \approx f[1 - (\hat{p}_{\text{bid}}/\hat{p}_{\text{ask}})(1-c)^2]`$ for received-asset fees).

## 4. Symbol Glossary

| Symbol | Definition (Verified Against & ) |
| --- | --- |
| $`O_i, H_i, L_i, C_i`$ | Completed 4-hour UTC open, high, low, close in USD/BTC |
| $`r_m, v(k), V(k)`$ | 4h log return $`\ln(C_m/C_{m-1})`$, $`k`$-bar mean squared return, annualized RMS volatility $`\sqrt{J v(k)}`$ |
| $`J`$ | Annualization constant $`365.25 \times 6 = 2191.5`$ bars/year |
| $`R_i`$ | Annualized 60-bar sample SD ($`\text{ddof}=1`$) of 4h log returns, $`\sqrt{J}\cdot\text{SD}_{60}(r)`$ |
| $`A_i`$ | Capped 500-bar Wilder ATR14 in USD computed through signal bar $`i`$ |
| $`B(f)`$ | Integer basis-point floor quantizer $`\lfloor 10{,}000\cdot\text{clip}(f, 0.01, 1.00)\rfloor / 10{,}000`$ |
| $`P_i, T_i, D_i, U_i`$ | Fixed HAR variance blend (`Phase`), 3:1 downside-tilted variance (`Tilt`), negative/nonnegative split components |
| $`B_{\text{bar}}, Q_{\text{loc}}, S_i`$ | Candle body ratio, close-in-range location, and continuous strength score $`\max(0, B_{\text{bar}}) Q_{\text{loc}}`$ |
| $`g_{99}, \mathcal{L}(\cdot)`$ | Prior embargoed 99th-percentile positive 1m open gap and exact tick/fee/satoshi modeled stop-out loss |

## 5. Governance & Research Firewall

- **Status:** REJECTED (Tier D) for all proposed allocators, filters, and resets (0 / 56 sizing/breakout gates; 0 / 111 reset gates; 0 / 794 edge-r39 gates; 0 / 57 cumulative registered economic passes). RV60 (fresh_vol20) retained strictly as offline research benchmark (Tier X — Insufficient Evidence; NOT approved for deployment).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and HAR Models.* — (motivates `Phase` and signed `Tilt` decompositions).
2. **Caporin, M., Di Fonzo, T., & Girolimetto, D. (2024).** *Exploiting Intraday Decompositions in Realized Volatility Forecasting: A Forecast Reconciliation Approach.* *Journal of Financial Econometrics*, DOI `10.1093/jjfinec/nbae014`.
3. **Tokajuk, A., & Chudziak, J. (2026).** *Loss Choice or Model Choice? The Role of Forecast Level in Cryptocurrency Volatility Forecasting.* DOI `10.1007/978-981-92-7738-4_13`.
4. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* *International Journal of Theoretical and Applied Finance*, 8(1), 13–58, DOI `10.1142/S0219024905002767`.
5. **Blake, A. C., Gandhi, N. A., & Jakkula, A. (2025).** *Improving S&P 500 Volatility Forecasting through Regime-Switching Methods.* `arXiv:2510.03236`.
6. **Cesarone, F., Colucci, M., & Tardella, F. (2026).** *Semivariance and Semivolatility in Portfolio Selection: A Unified Framework.* `arXiv:2611.32638`.
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* *Journal of Portfolio Management*, 40(5), 94–107.
8. **Politis, D. N., & White, H. (2004)** & **Patton, A., Politis, D. N., & White, H. (2009).** *Automatic Block-Length Selection for the Dependent Bootstrap* (and Correction). —
9. **Moreira, A., & Muir, T. (2017)** & **Cederburg, S., O'Doherty, M. S., Wang, F., & Yan, X. (2020).** *Volatility-Managed Portfolios* & *On the Performance of Volatility-Managed Portfolios.* —
10. **Corsi, F. (2009).** *A Simple Approximate Long-Memory Model of Realized Volatility.* *Journal of Financial Econometrics*, 7(2), 174–196. DOI `10.1093/jjfinec/nbp001`.
11. **Wilder, J. W. (1978).** *New Concepts in Technical Trading Systems.* Trend Research, Greensboro, NC. (Original Wilder ATR14 recursion).
12. **Aganin, A., Manevich, V., Peresetsky, A., & Pogorelova, P. (2024).** *Comparison of Cryptocurrency and Stock Market Volatility Forecast Models.* (Checked locally in `p150-sizing/library/`, hash `33f185b3b109`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026procrustes,
  author      = {{Black Candle Research}},
  title       = {Procrustes: P150 #644 Volatility Sizing Suite, Post-Sale Resets \& 686-Arm Campaign History},
  institution = {Black Candle Research},
  number      = {BCR-WP-091},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/p150-644-sizing-suite/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-090 Prometheus](./issue-642-fifteen-model-suite.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-092 Rhadamanthus →](./p150-q-brt-quality-veto.md)
