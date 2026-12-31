[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Themis.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/har-tilt-m3-sizer/)

# BCR-WP-008 · Themis

**HarTiltM3Sizer — Dynamic Vol-Target + Soft Loss-Ceiling Sizer**

*Themis — The Scales of Asymmetric Sizing*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-008` |
| **Designation** | **Themis** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | Bar-clock agnostic (primary: 4h 14,400 s and 1d 86,400 s completed UTC candles) |
| **Universe** | Single-asset spot (BTC/USD, ETH/USD, Kraken majors); 100% dimensionless / scale-invariant |
| **Formal Equations** | 8 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Themis.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/har-tilt-m3-sizer/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`HarTiltM3Sizer` (Phase 1.5A Algorithm 1) synthesizes five orthogonal, strictly causal sizing constraints into a single dimensionless target allocation fraction $`w_t \in [0, 1]`$ floored to integer basis points:

1. **Asymmetric Downside-Tilted HAR-RV (`1d / 7d / 28d`):** Weights negative squared log returns $`3\times`$ higher than positive returns ($`1.5D + 0.5U`$), remaining unbiased under symmetric distributions while preventing positive breakout candles from penalizing breakout size.
2. **Black Candle `M3` Shock-Clustering Multiplier:** Scales effective volatility upward only when volatility shocks cluster in time ($`Z_{M3} \gt 0`$), while staying provably invariant ($`Z_{M3} = 0`$) to isolated one-bar upside launches.
3. **Empirical-Bayes Baker–McHale Fractional Kelly Cap:** Solves exact continuous spot log-growth Kelly over matured closed-trade returns and shrinks it toward a cold prior using the signal-to-noise ratio $`\lambda = \mu^2 / (\mu^2 + \text{SE}^2)`$.
4. **Discrete Soft Loss-Budget Cap (Exact Integer-BP Bisection):** Solves for the largest integer basis-point weight whose exact worst-case stop-out loss—including entry/exit fees, half-spread, slippage, and a causally calibrated 99th-percentile contiguous open gap—does not exceed `loss_budget_frac` (`2.50%`).
5. **Dimensionless 1-Hour Volume-Capacity Ceiling:** Caps notional order size at `5%` of the trailing 36-bar median 1-hour equivalent quote volume.

## 2. Algorithm Specification

### Inputs

- `bars: CausalOHLCVT` (completed bars up to decision bar $`t`$).
- `current_equity` (USD), `fee_rate`, `spread_rate` (`0.0002`), `slippage_rate` (`0.0002`), `fee_in_received_asset` (`True` on Kraken spot buy), `matured_trade_returns` (closed prior trades for that sleeve only).

### Step-by-Step Rules

1. Compute contiguous bar log returns $`r_i = \ln(C_i / C_{i-1})`$ and asymmetric tilted squared returns $`\tilde{q}_i = (1.5\,\mathbf{1}_{r_i \lt 0} + 0.5\,\mathbf{1}_{r_i \ge 0})\,r_i^2`$.
2. Compute strict rolling means $`\bar{q}_{1d}, \bar{q}_{7d}, \bar{q}_{28d}`$ over $`L_1, L_7, L_{28}`$ bars (`6, 42, 168` bars on 4h) and combine with weights $`(1/7, 3/7, 3/7)`$.
3. Compute trailing 7-day rolling Black Candle `M3` clustering statistic $`Z_{M3}(t)`$ (trade-clock normalized when `trades >= 2`) and form $`\sigma_{\text{eff}}(t)`$.
4. Compute four candidate caps: $`w_{\text{vol}}`$, $`w_{\text{kelly}}`$, $`w_{\text{loss}}`$ (integer-bp bisection over `ATR14` stop distance + annual pre-embargo 99th-percentile open-gap `g_gap(t)`), and $`w_{\text{cap}}`$ (5% median quote-volume participation).
5. If $`w_{\text{loss}} \le 0`$ or $`w_{\text{cap}} \lt w_{\min}`$, return `0.0`; otherwise take $`w_t = \operatorname{bp}(\min(w_{\text{vol}}, w_{\text{kelly}}, w_{\text{loss}}, w_{\text{cap}}))`$.

### Invariants

- Zero dollar-denominated parameters (`100%` scale-invariant across BTC/ETH/altcoins and arbitrary quote scalings).
- Strictly causal gap calibration: year $`Y`$ uses only contiguous open drops from $`[Y-3, \text{Jan 1 } Y - 30\text{d})`$ (`embargo_days = 30`).
- Pure stdlib, deterministic Newton–bisection Kelly solver (`80` max iterations, exact convergence tolerance `1e-12`).

## 3. Mathematical Formulation

**1. Tilted HAR-RV & M3 Storm-Adjusted Volatility:**

```math
\tilde{q}_k = r_k^2 \cdot \begin{cases} 1.5, & r_k < 0 \\ 0.5, & r_k \ge 0 \end{cases}, \qquad \sigma_{\text{HAR-tilt}}^2(t) = \max\!\left(0.05^2,\; N_{\text{yr}} \cdot \frac{\bar{q}_{L_1,t} + 3\bar{q}_{L_7,t} + 3\bar{q}_{L_{28},t}}{7}\right) \tag{1}
```

```math
\sigma_{\text{eff}}(t) = \sigma_{\text{HAR-tilt}}(t) \cdot \sqrt{1 + \eta_{M3} \tanh\!\left(\frac{\max(0,\, Z_{M3}(t))}{2}\right)}, \qquad w_{\text{vol}}(t) = \min\!\left(1,\; \frac{\sigma^*}{\max(0.05,\, \sigma_{\text{eff}}(t))}\right) \tag{2}
```

where $`N_{\text{yr}} = 365.25 \times 86400 / \Delta t_{\text{bar}}`$ (`2191.5` on `4h`), $`\sigma^* = 0.20`$, and $`\eta_{M3} = 0.50`$.

**2. Empirical-Bayes Baker–McHale Continuous Spot Kelly:** Given $`M \ge 12`$ matured closed-trade net returns $`\{R_k\}_{k=1}^M`$ with sample mean $`\hat{\mu}`$ and variance $`\hat{s}^2`$:

```math
f^*_{\text{raw}} = \arg\max_{0 \le f \le w_{\max}} \frac{1}{M}\sum_{k=1}^{M} \ln(1 + f R_k), \qquad \lambda_{\text{BM}} = \frac{\hat{\mu}^2}{\hat{\mu}^2 + \hat{s}^2 / M} \tag{3}
```

```math
w_{\text{kelly}}(t) = \operatorname{clip}\!\left((1 - \lambda_{\text{BM}}) w_{\text{prior}} + \lambda_{\text{BM}} \cdot m_K f^*_{\text{raw}},\; w_{\text{floor}},\; w_{\max}\right) \tag{4}
```

with $`w_{\text{prior}} = 1.00`$, $`m_K = 0.90`$, $`w_{\text{floor}} = 0.35`$.

**3. Discrete Soft Loss-Budget Cap (Integer-BP Bisection):** Let $`m_{\text{ask}} = (1 + s_{\text{spr}})(1 + s_{\text{slip}})`$, $`d_{\text{stop}} = \frac{k_{\text{ATR}} \text{ATR}_{14,t}}{C_t}`$, $`m_{\text{trig}} = \max(0, m_{\text{ask}} - d_{\text{stop}})`$, and $`m_{\text{bid}} = m_{\text{trig}}(1 - g_{\text{gap},t})(1 - s_{\text{spr}})(1 - s_{\text{slip}})`$. Unit-notional retention and loss are:

```math
\rho_{\text{ret}} = \frac{m_{\text{bid}}}{m_{\text{ask}}} \cdot \begin{cases} (1 - f)^2, & \text{fee in received asset} \\ \frac{1 - f}{1 + f}, & \text{fee in quote} \end{cases}, \qquad u_{\text{loss}} = \max(0, 1 - \rho_{\text{ret}}) \tag{5}
```

```math
w_{\text{loss}}(t) = \max\!\left\{\frac{b}{10000} : b \in [100, 10000] \cap \mathbb{Z},\; \frac{b}{10000} u_{\text{loss}} \le L_{\text{budget}}\right\} \tag{6}
```

**4. Capacity Cap & Final Quantized Weight:**

```math
w_{\text{cap}}(t) = \min\!\left(1,\; \frac{p_{\text{cap}} \cdot \operatorname{median}_{36}(C_j V_j) \cdot \min(1, 3600/\Delta t_{\text{bar}})}{E_t}\right) \tag{7}
```

```math
w_t = \operatorname{bp}\!\left(\min\!\left(w_{\text{vol}}(t),\; w_{\text{kelly}}(t),\; w_{\text{loss}}(t),\; w_{\text{cap}}(t)\right)\right) \tag{8}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\tilde{q}_k`$ | Downside-tilted squared log return |
| $`Z_{M3}(t)`$ | Trailing 7-day Black Candle M3 shock-clustering z-score |
| $`\lambda_{\text{BM}}`$ | Baker–McHale signal-to-noise shrinkage weight |
| $`g_{\text{gap},t}`$ | Causal 99th-percentile contiguous open gap drop |
| $`L_{\text{budget}}`$ | Max modeled stop-out loss fraction (`0.0250`) |
| $`E_t`$ | Current account equity in USD |

## 5. Governance & Research Firewall

- **Status:** Active Phase 2 Core Engine & Meta-Bot Gate 4 Sizer (LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019). *Long Memory, Realized Volatility and HAR Models*
2. Caporin, M., Di Fonzo, T., & Girardi, A. (2024). *Exploiting Intraday Decompositions in Realized Volatility Forecasting*
3. Busseti, E., Ryu, E. K., & Boyd, S. (2016). *Risk-Constrained Kelly Gambling*
4. Moreira, A., & Muir, T. (2017). *Volatility-Managed Portfolios*
5. Cederburg, S., et al. (2020). *On the Performance of Volatility-Managed Portfolios*
6. Corsi, F. (2009). *A Simple Approximate Long-Memory Model of Realized Volatility*. Journal of Financial Econometrics, 7(2), 174–196. DOI: `10.1093/jjfinec/nbp001`.
7. Baker, R. D., & McHale, I. G. (2013). *Optimal Betting Under Parameter Uncertainty: Improving the Kelly Criterion*. Decision Analysis, 10(3), 189–199. DOI: `10.1287/deca.2013.0271`.
8. Patton, A. J., & Sheppard, K. (2015). *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility*. Review of Economics and Statistics, 97(3), 683–697. DOI: `10.1162/REST_a_00503`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026themis,
  author      = {{Black Candle Research}},
  title       = {Themis: HarTiltM3Sizer — Dynamic Vol-Target + Soft Loss-Ceiling Sizer},
  institution = {Black Candle Research},
  number      = {BCR-WP-008},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/har-tilt-m3-sizer/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-007 Atalanta](./f104-multiscale-efficiency.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-009 Hephaestus →](./m125-staged-convexity-buyer.md)
