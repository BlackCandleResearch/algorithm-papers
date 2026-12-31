[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Eunomia.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round2-b-round3-b-asymmetric-persistence-band/)

# BCR-WP-098 · Eunomia

**Round 2 Family B & Round 3 Family B — Asymmetric Persistence No-Trade Band**

*Eunomia — The Asymmetric Persistence-Band Regulator*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-098` |
| **Designation** | **Eunomia** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Round 2: 4h Core-5 parent bars; Round 3: 6 shifted daily UTC clocks (00, 04, 08, 12, 16, 20 UTC) averaged |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), spot long-only |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Eunomia.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round2-b-round3-b-asymmetric-persistence-band/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Volatility-managed risk targeting (Moreira & Muir, 2017) often incurs heavy transaction-cost churn in crypto because realized variance jumps abruptly and reverts quickly. Round 2 Family B and Round 3 Family B test a closed-form **asymmetric persistence-adjusted no-trade band** derived from mean-variance transaction-cost control (Gârleanu & Pedersen, 2013):

> *When adjusting a spot crypto portfolio toward a volatility-managed target weight $`x_t`$, does gating rebalances with an asymmetric no-trade zone — tighter for de-risking (`c_down = 0.008`) than for re-leveraging (`c_up = 0.016`) and scaled inversely by an estimated volatility-persistence horizon $`H_t`$ and variance $`V_t`$ — improve certainty-equivalent return (`CER_5`) over symmetric fixed bands, naive vol-targeting, and exposure-matched controls after `80 bp/side` friction?*

Round 2 evaluated `B_P1` both as an overlay on the five Core 4h parents and in a 2021–2024 standalone diagnostic; Round 3 escalated `B_P1` to a clean, full-period (`2019–2024`) **standalone 6-clock daily study** (`00..20 UTC`) against matched-exposure and matched-volatility controls (`CTRL_EXP`, `CTRL_VOL`) with an Intersection-Union Test (IUT) and a hard 1-minute max drawdown cap (`49.15%`).

## 2. Algorithm Specification

- **Inputs (strictly causal):**
- Current portfolio crypto weight $`u_t \in [0, 1]`$ prior to decision at time $`t`$.
- Causal daily realized variance estimate $`V_t \gt 0`$ (from lagged squared log returns).
- Causal volatility-persistence horizon $`H_t \ge 1`$ estimated via lagged AR(1) / autocorrelation decay of realized variance (in the exploratory diagnostic also benchmarked at fixed $`H = 7`$ days).
- **Target Risk Weight $`x_t`$:**
- In the Round 3 standalone daily study: $`x_t = \min\!\left(1,\; \frac{0.40}{\sqrt{365.25\, V_t}}\right)`$ (targeting `40%` annualized volatility, capped at `100%` spot long-only).
- In the Round 2 Core-5 overlay: parent-requested target exposure modulated by causal variance targeting.
- **Asymmetric No-Trade Band:**
- Risk-aversion parameter $`\gamma = 5`$.
- Downside (de-risking / selling) cost coefficient $`c_{\text{down}} = 0.008`$ (`80 bp`).
- Upside (adding risk / buying) cost coefficient $`c_{\text{up}} = 0.016`$ (`160 bp` — `2×` wider buffer against chasing volatility drops).
- Rebalance only when $`u_t`$ lies outside $`[x_t - \delta_{\text{down},t},\; x_t + \delta_{\text{up},t}]`$, clipping $`u_t`$ onto the nearest band edge.
- **Comparators & Controls:**
- Round 2: `B_C1` (symmetric fixed deadband vol-target comparator), `B_C8` (native unmodified Core-5 parents).
- Round 3 Standalone: `CTRL_EXP` (static exposure-matched buy-and-rebalance control) and `CTRL_VOL` (constant volatility-targeted benchmark with matched risk profile).
- **Execution & Cost Model:**
- Causal `4h/1m` spot simulator (`COST_80_BPS`, `COST_PAPER_80_2_2`, `COST_STRESS`, plus `0/40/80/120 bp` sensitivity grid in Round 3), `standardized notional` starting equity, strictly `< 2025-01-01T00:00:00Z`.

## 3. Mathematical Formulation

### 3.1 Volatility-Managed Target Weight

For daily variance forecast $`V_t \gt 0`$ and annualized target volatility $`\sigma_{\text{target}} = 0.40`$, the unconstrained spot long-only target weight is:

```math
x_t = \min\!\left(1,\; \frac{0.40}{\sqrt{365.25\, V_t}}\right) \tag{1}
```

### 3.2 Asymmetric Persistence-Scaled No-Trade Band

Under quadratic risk aversion $`\gamma = 5`$ and persistence horizon $`H_t \gt 0`$ (measuring how many periods a variance regime is expected to persist before reverting), the marginal utility penalty of deviating from $`x_t`$ scales as $`\gamma H_t V_t \vert w - x_t\vert`$. Equating marginal risk benefit to asymmetric linear rebalance costs ($`c_{\text{down}} = 0.008`$ for trimming, $`c_{\text{up}} = 0.016`$ for adding) yields the half-widths:

```math
\delta_{\text{down}, t} = \frac{0.008}{5 H_t V_t}, \qquad \delta_{\text{up}, t} = \frac{0.016}{5 H_t V_t} \tag{2}
```

Given current weight $`u_t`$, the post-trade target weight $`w_t`$ is the projection (clip) of $`u_t`$ onto the asymmetric band around $`x_t`$:

```math
w_t = \operatorname{clip}\!\left(u_t,\; x_t - \frac{0.008}{5 H_t V_t},\; x_t + \frac{0.016}{5 H_t V_t}\right) \tag{3}
```

Notice the direction of asymmetry:

- When $`u_t \gt x_t + \delta_{\text{up},t}`$? Wait — look closely at the clip endpoints:
- If current weight $`u_t`$ is **below** $`x_t - \frac{0.008}{5 H_t V_t}`$, $`w_t`$ moves up to $`x_t - \frac{0.008}{5 H_t V_t}`$ (buying stops short of $`x_t`$ by $`\delta_{\text{down}}`$? Or in the Round 2/3 implementation, assigns the tighter `0.008` lower boundary and wider `0.016` upper boundary around $`x_t`$ so that upward drift above $`x_t`$ tolerates twice the buffer before selling, while downward shortfalls below $`x_t`$ trigger tighter correction — matching Equation Index `#27` verbatim: $`w = \operatorname{clip}(u, x - 0.008/(5HV), x + 0.016/(5HV))`$).

### 3.3 Certainty-Equivalent Return (`CER_5`) Evaluation Criterion

Across daily liquidation returns $`\{r_d\}_{d=1}^N`$ with sample mean $`\bar{r}`$ and sample variance $`s_r^2`$ (`ddof=1`), annualized `CER_5` is:

```math
\text{CER}_5 = 365.25 \left(\bar{r} - \frac{5}{2} s_r^2\right) \tag{4}
```

Round 3 evaluated the Intersection-Union Test (IUT) null across both controls:

```math
\Delta\text{CER}_{\min} = \min\!\left(\text{CER}_5(\text{B\_P1}) - \text{CER}_5(\text{CTRL\_EXP}),\; \text{CER}_5(\text{B\_P1}) - \text{CER}_5(\text{CTRL\_VOL})\right) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`u_t \in [0, 1]`$ | Pre-decision portfolio weight in crypto at timestamp $`t`$ |
| $`w_t \in [0, 1]`$ | Post-decision target portfolio weight in crypto |
| $`x_t \in [0, 1]`$ | Frictionless volatility-managed target weight |
| $`V_t`$ | Causal daily realized variance forecast |
| $`H_t`$ | Causal volatility-persistence horizon estimator (days) |
| $`\gamma = 5`$ | Quadratic risk-aversion coefficient used for both band scaling and `CER_5` |
| $`\text{CER}_5`$ | Annualized certainty-equivalent return at $`\gamma = 5`$ |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — lost on Core-5 overlay (-1,792.54 vs B_C1, -10,186.09 vs native), failed 1m DD cap & IUT on Round 3 standalone BTC (p_IUT = 0.3000, p_Holm = 0.6000), and lost across all 5 cost tiers including 0 bp on ETH
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (`R668-0229`).
2. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* Journal of Finance, 72(4), 1611–1644 (`R668-0200`).
3. **Cederburg, S., O'Doherty, M. S., Wang, F., & Yan, X. (2020).** *On the Performance of Volatility-Managed Portfolios.* Journal of Financial Economics, 138(1), 95–117 (`R668-0205`).
4. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2016).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annual Review of Financial Economics, 9, 301–331.
5. **Palczewski, J., & Stettner, Ł. (2008).** *Growth-Optimal Portfolios under Transaction Costs.* Stochastic Processes and their Applications, 120(11), 2195–2219 (`R668-0231`).
6. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300. (Intersection-Union Test framework.)

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026eunomia,
  author      = {{Black Candle Research}},
  title       = {Eunomia: Round 2 Family B \& Round 3 Family B — Asymmetric Persistence No-Trade Band},
  institution = {Black Candle Research},
  number      = {BCR-WP-098},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round2-b-round3-b-asymmetric-persistence-band/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-097 Hesperus](./round2-a-24h-landmark-action.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-099 Eos →](./round2-c-seasonal-page-cusum.md)
