[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Theseus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round4-pilot-14-weekly-intraday-rules/)

# BCR-WP-110 · Theseus

**Round 4 Pilot — 14 Exploratory Intraday & Weekly Allocation Rules**

*Theseus — The Fourteen-Rule Seven-Day Pilot Explorer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-110` |
| **Designation** | **Theseus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Batch 1 (6 rules): 4-hour UTC bars (or 1-hour shifted 4h phase clock for hourly); Batch 2 & 3 (8 weekly rules): weekly UTC 20:00 rebalance averaged across all 7 weekdays (Mon..Sun) |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), spot long-only |
| **Formal Equations** | 14 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Theseus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round4-pilot-14-weekly-intraday-rules/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Before freezing Round 4's formal six-family protocol (`Families A–F`), Black Candle ran a broad, fully auditable **14-rule exploratory pilot** spanning `522` independent simulated account paths (`60` intraday/4h paths + `378` weekly paths + `84` shape-control paths, totaling `36,742` causal spot fills) under exact Round 3 accounting parity:

> *Across six alternative 4-hour/1-hour trend & volatility-clock triggers (`#33–#38`), six weekly risk/capital-preservation/drift allocators (`#39–#44`), and two post-hoc diagnostic shape controls (`#45–#46`), do any clean, low-parameter rules outperform Native P150 (`standardized notional`, `CER_5 = +15.16%`) or static weekly `50/50` (`week50`, `standardized notional`, `CER_5 = +10.22%`) on BTC and ETH after `80 bp/side` friction and multiple-testing correction — and what structural mechanisms explain any apparent winners?*

Two pivotal discoveries from this pilot directly shaped Round 4 and Round 5:

1. **The `mixture` Algebraic Collapse Discovery:** The apparent weekly winner `mixture` (`#41`, `standardized notional`, `CER_5 = +12.06%` on BTC) collapsed algebraically to a smooth, monotone function of the single unweighted sum $`S_t = \sum_{i=39}^{51} z_i`$ — and its linearized first-order Taylor tangent at $`S = 0`$ (`tangent`, `#45`) actually produced **higher** BTC wealth (`standardized notional`), while both trailed `week50` on ETH (`standardized notional` vs `standardized notional`). This directly motivated Round 4 Family A (online Bayesian changepoint detection testing whether *return order* carries information beyond the sum $`S_t`$).
2. **Every One of the 12 Proposed Rules Had `Holm-12 p = 1.0`:** Not a single exploratory rule achieved multiple-testing-adjusted statistical significance over the retained baseline.

## 2. Algorithm Specification

### 2.1 Intraday / 4-Hour Rules (Batch 1 — , Eq. `#33–#38`)

All six intraday rules use the exact P150 `RV60` position sizing and `ATR14` stop infrastructure from the Round 3 simulator (`4h/1m` causal tape, `COST_80_BPS`, `COST_PAPER_80_2_2`, `COST_STRESS`):

- **`hourly` (`#33` — Hourly Channel):** Single wallet (`standardized notional`) consulting the newly completed shifted 4-hour phase $`\text{phase}(t) = \text{UTC hour} \bmod 4`$ every hour; enters on breakout above `prior_hi`, and **any** completed phase may trigger an exit.
- **`variance` (`#34` — Variance Clock):** Dynamic lookback lengths $`(n_{\text{up}}, n_{\text{dn}})`$ chosen by accumulating lagged squared 4h log returns backward until reaching the pre-2019 BTC median 150-bar variance budget $`B = 0.04385821017`$ (clamped to `[36, 360]` bars for entry highs; half-budget $`B/2`$ clamped to `[18, 180]` bars for exit lows).
- **`directional` (`#35` — Directional Change):** Intrinsic-time state machine tracking running log-price extrema with volatility $`\sigma`$ frozen at the extremum; switches bullish on rise $`\ge \max(0.08, 6\sigma)`$ and bearish on decline $`\ge \max(0.12, 8\sigma)`$.
- **`rank` (`#36` — Rank Trend):** Kendall's $`\tau`$ over 12 subsampled 4h log prices spaced every 42 bars (1 week apart across 462 bars $`\approx 11`$ weeks); enters when $`\tau \gt 0.6`$ and exits when $`\tau \le 0`$.
- **`compression` (`#37` — Compression Breakout):** Enters when recent 60-bar realized variance is strictly less than half of the preceding 120-bar realized variance AND close breaks the prior 60-bar high; exits below prior 60-bar low.
- **`robust` (`#38` — Robust Growth):** Splits the trailing 180 four-hour returns into 6 non-overlapping 30-bar blocks, takes the median block Sharpe-like ratio $`g_t`$, enters on $`g_t \gt 0.6 \land \ln C_t \gt \ln C_{t-180}`$, and exits on $`g_t \lt -0.2`$.

### 2.2 Weekly Allocation Rules (Batches 2 & 3 — & , Eq. `#39–#46`)

All eight weekly rules trade once per week at `20:00 UTC` (averaged across all 7 weekday schedules `Mon..Sun`), enforce a `5 pp` no-trade deadband (`|target - w| < 0.05` when `target > 0`), and allocate spot crypto weight $`w_t \in [0, 0.80]`$:

- **`floor` (`#39` — High-Water Floor):** CPPI-style cushion above a `60%` all-time peak equity floor, multiplier `2`, capped at `0.80`.
- **`rolling` (`#40` — Rolling Floor):** Identical CPPI floor rule using a rolling 26-week peak equity rather than all-time peak.
- **`mixture` (`#41` — Weekly Drift Mixture):** 3-state posterior mean weight (`0.10, 0.40, 0.80`) over weekly drift hypotheses $`d \in \{-0.35, 0, +0.35\}`$ given the last 13 causally volatility-standardized, $`\pm 3`$-clipped weekly returns.
- **`slope` (`#42` — Robust Slope):** Theil–Sen median pairwise log-price slope across 27 weekly closes scaled by $`\sqrt{26}/\sigma_{26}`$ and mapped via $`0.4(1 + \tanh(\cdot))`$.
- **`underwater` (`#43` — Underwater Severity):** Exponential decay $`0.8 \exp(-5 \times \text{mean}_8 \ln(\max_{26}(C)/C))`$ penalizing persistent drawdown depth over the trailing 8 weeks.
- **`loggrowth` (`#44` — Robust Log Growth):** Discrete grid search over $`w \in \{0, 0.1, \dots, 0.8\}`$ maximizing mean minus `0.5 × sd` of 4 quarterly (13-week) mean weekly log growth rates, net of a linear turnover penalty `0.008 |w - u| / 13`.
- **`tangent` (`#45` — Linear Drift Control, Post-Hoc):** First-order linear Taylor expansion of `mixture` around $`S = 0`$, clipped to `[0.10, 0.80]`.
- **`sign13` (`#46` — 13-Week Sign Control, Post-Hoc):** Binary 13-week momentum switch: `0.80` if $`C_t \gt C_{t-13}`$, else `0.10`.

## 3. Mathematical Formulation

### Batch 1 — Intraday / 4-Hour Rules (`#33–#38`)

Let $`C_i, H_i, L_i`$ be 4-hour OHLC prices, $`\ell_i = \ln C_i`$, $`r_i = \ell_i - \ell_{i-1}`$, and $`\sigma_i = \text{RV60}_i / \sqrt{\text{BARS\_PER\_YEAR}_{4\text{h}}}`$.

1. **Hourly Channel (`#33`):** At every UTC hour $`t`$, evaluate phase $`k(t) = \text{hour}(t) \bmod 4`$ on its completed 4-hour grid:

```math
\text{Enter} \iff C_{k(t)}(t) > \max_{1 \le j \le 150} H_{k(t)}(t - j), \qquad \text{Exit} \iff \exists\, k \text{ completing at } t \text{ with } C_k(t) < \min_{1 \le j \le 75} L_k(t - j) \tag{1}
```

1. **Variance Clock (`#34`):** With frozen pre-2019 BTC variance budget $`B = 0.04385821017`$:

```math
n_{\text{up}}(i) = \operatorname{clip}\!\left(\min\Bigl\{j \ge 1 : \sum_{m=1}^j r_{i-m}^2 \ge B\Bigr\},\; 36,\; 360\right), \quad n_{\text{dn}}(i) = \operatorname{clip}\!\left(\min\Bigl\{j \ge 1 : \sum_{m=1}^j r_{i-m}^2 \ge \frac{B}{2}\Bigr\},\; 18,\; 180\right) \tag{2}
```

```math
\text{Enter} \iff C_i > \max_{1 \le m \le n_{\text{up}}} H_{i-m}, \qquad \text{Exit} \iff C_i < \min_{1 \le m \le n_{\text{dn}}} L_{i-m} \tag{3}
```

1. **Directional Change (`#35`):** Let $`\ell^\star`$ be the running log-extremum and $`\sigma^\star`$ the bar volatility frozen when $`\ell^\star`$ was last updated:

```math
\text{Switch to Bull (+1): } \ell_i - \ell^\star \ge \max(0.08,\; 6\sigma^\star), \qquad \text{Switch to Bear (-1): } \ell^\star - \ell_i \ge \max(0.12,\; 8\sigma^\star) \tag{4}
```

1. **Rank Trend (`#36`):** Sample $`x_m = \ell_{i - 462 + 42m}`$ for $`m = 0, \dots, 11`$ :

```math
\tau_i = \frac{1}{66}\sum_{0 \le a < b \le 11} \operatorname{sign}(x_b - x_a), \qquad \text{Enter} \iff \tau_i > 0.6, \quad \text{Exit} \iff \tau_i \le 0 \tag{5}
```

1. **Compression Breakout (`#37`):**

```math
\text{Comp}_i = \mathbf{1}\!\left\{2 \sum_{m=1}^{60} r_{i-m}^2 < \sum_{m=61}^{180} r_{i-m}^2\right\}, \qquad \text{Enter} \iff \text{Comp}_i \land \Bigl(C_i > \max_{1 \le m \le 60} H_{i-m}\Bigr), \quad \text{Exit} \iff C_i < \min_{1 \le m \le 60} L_{i-m} \tag{6}
```

1. **Robust Growth (`#38`):** Partition $`r_{i-179:i}`$ into 6 consecutive 30-bar blocks $`u_b \in \mathbb{R}^{30}`$ ($`b = 1, \dots, 6`$):

```math
g_i = \operatorname{median}_{b \in \{1,\dots,6\}} \frac{\sum_{j=1}^{30} u_{b,j}}{\sqrt{\max(\sum_{j=1}^{30} u_{b,j}^2,\; 10^{-20})}}, \qquad \text{Enter} \iff g_i > 0.6 \land \ell_i > \ell_{i-180}, \quad \text{Exit} \iff g_i < -0.2 \tag{7}
```

### Batch 2 & 3 — Weekly Allocation Rules (`#39–#46`)

Let $`p_0, \dots, p_{52}`$ be 53 trailing weekly closes (`20:00 UTC`), $`q_k = \ln p_k`$, $`r_k = q_k - q_{k-1}`$ ($`k = 1, \dots, 52`$), and $`u_t`$ the pre-decision portfolio weight. All weekly rules skip rebalancing if $`\vert w_t - u_t\vert \lt 0.05`$ and $`w_t \gt 0`$.

1. **High-Water Floor (`#39`) & Rolling Floor (`#40`):** With $`E_t^{\text{hi}} = \max_{\tau \le t} E_\tau`$ (`floor`) or $`E_t^{\text{hi}} = \max_{t-25 \le \tau \le t} E_\tau`$ (`rolling`):

```math
w_t = \operatorname{clip}\!\left(2\left(1 - 0.60\,\frac{E_t^{\text{hi}}}{E_t}\right),\; 0,\; 0.80\right) \tag{8}
```

1. **Weekly Drift Mixture (`#41`):** For $`i \in \{39, \dots, 51\}`$, $`z_i = \operatorname{clip}\!\left(r_i / \max(\operatorname{sd}(r_{i-26:i-1}), 10^{-8}),\; -3,\; +3\right)`$, $`S_t = \sum_{i=39}^{51} z_i`$, and $`d = (-0.35, 0, +0.35)`$:

```math
\ell_k = d_k S_t - \frac{13}{2} d_k^2, \qquad w_t = \frac{\sum_{k=1}^3 w_k^{(0)} e^{\ell_k}}{\sum_{k=1}^3 e^{\ell_k}} = \frac{0.4 + a(0.1 h^{-1} + 0.8 h)}{1 + a(h^{-1} + h)} \tag{9}
```

where $`w^{(0)} = (0.10, 0.40, 0.80)`$, $`a = \exp(-13 \cdot 0.35^2 / 2)`$, and $`h = \exp(0.35 S_t)`$.

1. **Robust Slope (`#42`):** Over the trailing 27 weekly log prices $`q_{26:52}`$:

```math
\hat{m}_t = \operatorname{median}_{0 \le a < b \le 26} \frac{q_{26+b} - q_{26+a}}{b - a}, \qquad w_t = 0.4\left(1 + \tanh\!\left(\frac{\sqrt{26}\,\hat{m}_t}{\max(\sigma_{26}, 10^{-8})}\right)\right) \tag{10}
```

1. **Underwater Severity (`#43`):**

```math
w_t = 0.8 \exp\!\left(-5 \cdot \frac{1}{8}\sum_{k=45}^{52}\left(\max_{k-25 \le j \le k} q_j - q_k\right)\right) \tag{11}
```

1. **Robust Log Growth (`#44`):** For each grid weight $`w \in \{0, 0.1, \dots, 0.8\}`$, define the 4 quarterly mean weekly log growth rates $`g_b(w) = \frac{1}{13}\sum_{\tau=13b+1}^{13b+13} \ln(1 + w(e^{r_\tau} - 1))`$ ($`b = 0, 1, 2, 3`$):

```math
w_t = \arg\max_{w \in \{0, 0.1, \dots, 0.8\}} \left[ \operatorname{mean}(g(w)) - 0.5\,\operatorname{sd}(g(w)) - \frac{0.008}{13}|w - u_t| \right] \tag{12}
```

1. **Linear Drift Control (`#45`, Post-Hoc):** Tangent of `#41` at $`S_t = 0`$ with $`a = \exp(-13 \cdot 0.35^2 / 2)`$:

```math
w_t = \operatorname{clip}\!\left(\frac{0.4 + 0.9 a + 0.245 a S_t}{1 + 2a},\; 0.10,\; 0.80\right) \tag{13}
```

1. **13-Week Sign Control (`#46`, Post-Hoc):**

```math
w_t = \begin{cases} 0.80 & \text{if } p_{52} > p_{39} \\ 0.10 & \text{otherwise} \end{cases} \tag{14}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`B = 0.04385821017`$ | Frozen pre-2019 BTC median 150-bar 4h realized variance budget |
| $`\tau_i \in [-1, 1]`$ | Kendall rank correlation across 12 weekly-spaced log prices |
| $`E_t, E_t^{\text{hi}}`$ | Current liquidation equity and peak reference equity (all-time or 26-week rolling) |
| $`z_i \in [-3, 3], S_t`$ | Causally 26-week-standardized, clipped weekly return and its trailing 13-week sum |
| $`a = e^{-13(0.35^2)/2}`$ | Prior likelihood attenuation constant ($`\approx 0.45099`$) |
| $`g(w) \in \mathbb{R}^4`$ | Vector of four 13-week quarterly mean weekly log-growth rates at weight $`w`$ |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY PILOT — ALL 12 PROPOSED BTC RULES FAILED HOLM-12 (p_Holm = 1.0); served as the empirical diagnostic launchpad for formal Round 4 Families A–F (and later Round 5 Family J maker diagnostic on tangent)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* International Journal of Theoretical and Applied Finance, 8(1), 13–58 (`R668-0203`).
2. **Busseti, E., Ryu, E. K., & Boyd, S. (2016).** *Risk-Constrained Kelly Gambling.* Journal of Investing, 25(3), 118–134 (`R668-0207`).
3. **Garlappi, L., Uppal, R., & Wang, T. (2007).** *Portfolio Selection with Parameter and Model Uncertainty: A Multi-Prior Approach.* Review of Financial Studies, 20(1), 41–81 (`R668-0232`).
4. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015).** *The Probability of Backtest Overfitting.* Journal of Computational Finance, 20(4), 39–69 (`R668-0002`).
5. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (`R668-0006`).
6. **Black, F., & Jones, R. (1987).** *Simplifying Portfolio Insurance.* Journal of Portfolio Management, 14(1), 48–51. DOI: `10.3905/jpm.1987.409131`.
7. **Sen, P. K. (1968).** *Estimates of the Regression Coefficient Based on Kendall's Tau.* Journal of the American Statistical Association, 63(324), 1379–1389. DOI: `10.1080/01621459.1968.10480934`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026theseus,
  author      = {{Black Candle Research}},
  title       = {Theseus: Round 4 Pilot — 14 Exploratory Intraday \& Weekly Allocation Rules},
  institution = {Black Candle Research},
  number      = {BCR-WP-110},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round4-pilot-14-weekly-intraday-rules/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-109 Deimos](./round4-f-minimax-log-growth-allocator.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-111 Achelous →](./round5-g-bipower-gas-cross-vol.md)
