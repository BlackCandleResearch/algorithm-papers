[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Kairos.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/bcr-644-e115-shock-timing/)

# BCR-WP-088 · Kairos

**BCR #644 E115 Intraday Shock Timing (WS4) & Bellman M125c Switching (WS5)**

*Kairos — The Intraday Shock-Ordering Timing Test*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-088` |
| **Designation** | **Kairos** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | WS4 (E115): 5-minute UTC bars ([5m, 1380m] intraday window, max span 120m, release delays R0..R5, 1m execution); WS5 (Bellman M125c): Daily UTC 00:00Z decisions on fixed 1h->96h NDLinear (M125c) forecasts, +60s release on 1m tape |
| **Universe** | Primary Kraken spot BTC/USD & ETH/USD; 6 untouched Kraken altcoins (LTC, XRP, ADA, LINK, DOT, SOL); shared standardized notional ALL-8 portfolio (WS5) |
| **Formal Equations** | 9 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Kairos.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/bcr-644-e115-shock-timing/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

This folder documents the two high-turnover/switching experiments of the `#644` Full Walk-Forward Backtest campaign, both independently verified to `0` satoshi and `exact-zero.000000000` discrepancy by WS7's clean-room 50-digit `Decimal` `ReferenceLedger`:

1. **Experiment 1 (`WS4` — `E115` Intraday Post-Shock Timing Statistic $`C`$):** Earlier Black Candle 6.3 daily study `E115` showed apparent gross intraday shock timing effects. WS4 built a strictly causal streaming 5-minute detector across release schedules `R0` (immediate) through `R5` (next UTC midnight) to test whether the discrete time-price Lévy-area ordering statistic $`C`$ adds real economic value over simpler unconditional momentum (`S > 0`) after Kraken spot fees (`80 bp/side + 4 bp`).
2. **Experiment 2 (`WS5` — Cost-Aware Buy/Wait/Hold/Sell Bellman Inventory Switching on Fixed `M125c` Forecast):** Earlier Black Candle 6.3 study `M125c` (`96.NDLinear.robust`, `336h -> 96h`) bled out from excessive daily turnover (`298` RTs under memoryless sign trading). WS5 derived an exact **clipped-wedge Bellman fixed-point controller** with zero double-charging of buy/sell switching costs to test whether dynamic programming turns the fixed `M125c` forecast into a profitable spot strategy—or merely abstains from trading.

**Strict Holdout Seal:** Strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `deployment_authority = false`).

## 2. Algorithm Specification

### 2.1 Experiment 1 (`WS4` — `E115` Causal 5m Shock Detector)

- **Trigger Conditions (`DetectorConfig`):** On contiguous 5-minute log returns $`r_1, \dots, r_n`$ with span $`L \cdot 5\text{ min} \le 120\text{ min}`$ ($`n \le 24`$) inside intraday UTC window `[5m, 1380m]`:
- Absolute magnitude threshold: $`\vert S\vert \gt 0.02`$;
- Causal joint volatility threshold: $`N_{\text{hist}} \ge 30`$ strictly prior UTC days (trailing 60-day window) and $`\vert S\vert \gt 6.0 \cdot \text{normal\_vol}`$;
- First qualifying event per UTC day (`emit_duplicates = False`); unresolved $`\vert C\vert \le 10^{-12}`$ maps to cash (`0`).
- **Policies Evaluated (`7` arms):** `clock` (primary: long iff $`C \gt 0`$, equivalent to following $`\operatorname{sign}(S)`$ when $`SC \gt 0`$ and fading when $`SC \lt 0`$), `opposite` ($`C \lt 0`$), `momentum` (primary simple rival: long iff $`S \gt 0`$), `fade` ($`S \lt 0`$), `timing_removed` (always long), `coherent` ($`C \gt 0 \land S^2 \gt Q`$), `late` ($`S \gt 0 \land CS \gt 0`$).
- **Release Schedules (`R0..R5`):** `R0_IMMEDIATE` ($`t_{\text{event}}`$), `R1` ($`+5\text{m}`$), `R2` ($`+15\text{m}`$), `R3` ($`+60\text{m}`$), `R4` (next 4h boundary), `R5` (next UTC midnight); execution window `+60s` latency, `840s` TTL; 24h holding horizon (`H1_24H`).

### 2.2 Experiment 2 (`WS5` — Cost-Aware Bellman Optimal Switching on `M125c`)

- **Fixed Forecast Input:** Chronological annual-refit `M125c` (`96.NDLinear.robust`, rebuilt from Kraken 1h CSVs to `max_w_diff <= 1.27e-14`), emitting scalar forecast $`g_t`$ at each daily decision.
- **Strictly Causal Pre-Embargo Calibrator:** Fitted solely on matured pre-embargo training pairs to estimate linear gross $`H`$-day return map $`\mu_H(g) = \alpha_H + \beta_H g`$ ($`\beta_H \ge 0`$) and forecast $`\text{AR}(1)`$ transition law $`g_{t+1} = (1-\phi)\bar{g} + \phi g_t + \sigma_\eta \varepsilon_{t+1}`$, discretized onto an **81-node Tauchen Markov grid** with transition matrix $`P`$.
- **Two Views:**
- **View (b) (`EXP2-P1-PRIMARY-VIEWB` — Switching with Re-Entry):** Solves the exact clipped-wedge Bellman contraction to produce state-dependent `BUY / WAIT / HOLD / SELL` thresholds.
- **View (a) (`EXP2-A0-VIEWA-EXIT` — Fixed-Entry Optimal Stopping, No Re-Entry):** Tested on 68 identical BTC entry episodes against `HOLD_TO_EPISODE_END`.
- **Simple Controls:** `C1` (training-calibrated memoryless constant threshold), `C4` (zero-sign $`g_t \gt 0`$, `298` RTs), **`C6` (`EXP2-C6-EQUAL-TURN`, memoryless threshold calibrated on training to match the Bellman DP's exact training switch rate)**.

## 3. Mathematical Formulation

### 3.1 Experiment 1 (`E115` Intraday Shock Ordering Statistic $`C`$)

For contiguous 5-minute log returns $`r_1, \dots, r_n`$ ($`1 \le n \le 24`$):

```math
S = \sum_{j=1}^{n} r_j, \qquad Q = \sum_{j=1}^{n} r_j^2, \qquad C = \sum_{j=1}^{n} (2j - n - 1)\, r_j. \tag{1}
```

**Three Algebraic Identities Verified in (to $`10^{-11}`$):**

1. **Cauchy–Schwarz Bound:**

```math
C^2 \le \left(Q - \frac{S^2}{n}\right)\frac{n(n^2 - 1)}{3}. \tag{2}
```

1. **Cumulative-Return Prefix Identity** (with $`R_m = \sum_{j=1}^m r_j`$):

```math
C = (n - 1)S - 2\sum_{m=1}^{n-1} R_m. \tag{3}
```

1. **Discrete Time–Price Lévy-Area Identity** (with piecewise-linear path $`X_t`$):

```math
C = \int_0^n t\, dX_t - \int_0^n X_t\, dt. \tag{4}
```

Spot long-or-cash mapping for `clock` ($`\vert C\vert \gt 10^{-12}`$, $`S \ne 0`$) vs `momentum`:

```math
a_{\text{clock}} = \mathbf{1}\!\left[C > 10^{-12}\right], \qquad a_{\text{momentum}} = \mathbf{1}\!\left[S > 0\right]. \tag{5}
```

### 3.2 Experiment 2 (Clipped-Wedge Bellman Optimal Switching Theorem)

Let $`f_b, f_s`$ be fractional buy/sell fees and $`i_b, i_s`$ be fractional buy/sell adverse impacts. Define exact one-way and round-trip log switching costs (zero double-charging):

```math
\kappa_b = -\ln(1 - f_b) + \ln(1 + i_b), \qquad \kappa_s = -\ln(1 - f_s) - \ln(1 - i_s), \qquad \kappa_{\text{rt}} = \kappa_b + \kappa_s. \tag{6}
```

At `legacy_base` (`80 bp` fee + `4 bp` impact per side), $`\kappa_{\text{rt}} \approx 168.64\text{ bp}`$. Let $`m(g) = \mu_H(g)/H`$ be the per-day expected gross log-return flow and $`\beta = 1 - 1/H`$ be the geometric continuation probability .

**View (b) Coupled Switching Contraction (Re-Entry Permitted):** Defining the shifted continuation wedge $`\widetilde{D}(g) = V(1, g) - V(0, g) + \kappa_s`$, the coupled variational inequalities reduce to a unique $`\beta`$-contraction fixed point on $`[0, \kappa_{\text{rt}}]`$:

```math
\widetilde{D}^*(g) = \operatorname{clip}\!\left(m(g) + \beta\,\mathbb{E}\!\left[\widetilde{D}^*(g') \mid g\right],\; 0,\; \kappa_{\text{rt}}\right), \tag{7}
```

with continuation option $`\Omega(g) = \beta\,\mathbb{E}\!\left[\widetilde{D}^*(g') \mid g\right]`$ and total score $`S(g) = m(g) + \Omega(g)`$. On the 81-node Tauchen grid with transition matrix $`P`$: $`\widetilde{D}^{(k+1)} = \operatorname{clip}(m + \beta P \widetilde{D}^{(k)}, 0, \kappa_{\text{rt}})`$. The optimal long-only spot policy is:

```math
\pi^*(q = 0, g) = \begin{cases} \text{BUY} & \text{if } S(g) > \kappa_{\text{rt}}, \\ \text{WAIT} & \text{otherwise}, \end{cases} \qquad \pi^*(q = 1, g) = \begin{cases} \text{SELL} & \text{if } S(g) < 0, \\ \text{HOLD} & \text{otherwise}. \end{cases} \tag{8}
```

**View (a) Fixed-Entry Optimal Stopping (No Re-Entry, $`V_{\text{exit}}(0, g) \equiv 0`$):**

```math
\widetilde{D}_{\text{exit}}^*(g) = \max\!\left(0,\; m(g) + \beta\,\mathbb{E}\!\left[\widetilde{D}_{\text{exit}}^*(g') \mid g\right]\right), \qquad \text{SELL iff } m(g) + \beta\,\mathbb{E}\!\left[\widetilde{D}_{\text{exit}}^*(g') \mid g\right] < 0. \tag{9}
```

## 4. Symbol Glossary

| Symbol |
| --- |
| $`S, Q, C`$ |
| $`\kappa_b, \kappa_s, \kappa_{\text{rt}}`$ |
| $`g_t, \mu_H(g), m(g)`$ |
| $`\beta, P`$ |
| $`\widetilde{D}^*(g), \Omega(g), S(g)`$ |

## 5. Governance & Research Firewall

- **Status:** BOTH REJECTED (Tier D) — E115 lost -87.33% on BTC (1,266.91) and -91.06% on ETH (893.58) with Holm p = 1.0000 vs momentum; Bellman M125c ended at reduced equity on 1 closed RT (<30 activity X), lost to simpler equal-turnover control C6, and lost -31.01% on ETH.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Ngo, M.-M., & Pham, H. (2016).** *Optimal Switching for the Pairs Trading Rule: A Viscosity Solutions Approach.* *JMAA*, DOI `10.1016/j.jmaa.2016.03.060`.
2. **Leung, T., & Li, X. (2015).** *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit.*
3. **Muhle-Karbe, J., Reppen, A. M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* `arXiv:1612.01302`.
4. **Palczewski, J., & Stettner, Ł. (2008).** *Growth-Optimal Portfolios Under Transaction Costs.* *Applicationes Mathematicae*, 35(1), 1–31, DOI `10.4064/am35-1-1`.
5. **Scaillet, O., Treccani, A., & Trevisan, C. (2018).** *High-Frequency Jump Analysis of the Bitcoin Market.* *Journal of Financial Econometrics*, DOI `10.1093/jjfinec/nby013`.
6. **Hansen, P. R., Kim, C., & Kimbrough, W. (2022).** *Periodicity in Cryptocurrency Volatility and Liquidity.* *Journal of Financial Econometrics*, DOI `10.1093/jjfinec/nbac034`.
7. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.*
8. **Tauchen, G. (1986).** *Finite State Markov-Chain Approximations to Univariate and Vector Autoregressions.* *Economics Letters*, 20(2), 177–181. DOI `10.1016/0165-1765(86)90168-0`.
9. **Zeng, A., Chen, M., Zhang, L., & Xu, Q. (2023).** *Are Transformers Effective for Time Series Forecasting?* (DLinear / NLinear lineage of `M125c` `NDLinear`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026kairos,
  author      = {{Black Candle Research}},
  title       = {Kairos: BCR #644 E115 Intraday Shock Timing (WS4) \& Bellman M125c Switching (WS5)},
  institution = {Black Candle Research},
  number      = {BCR-WP-088},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/bcr-644-e115-shock-timing/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-087 Talos](./bcr-644-daily-defensive-and-breadth.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-089 Sisyphus →](./bcr-644-erva-excursion-recovery.md)
