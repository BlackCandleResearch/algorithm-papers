[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Phaethon.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round2-f-kronos-latency-path-variation/)

# BCR-WP-102 · Phaethon

**Round 2 Family F — Kronos Latency-Aligned 6-Step Path Variation**

*Phaethon — The Six-Step Path-Variation Challenger*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-102` |
| **Designation** | **Phaethon** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC bars with τ = 360s (6-minute) execution latency alignment (S2 post-execution window [t_exec, t_0 + 24h]) |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), 4h OHLCV (context = 256 bars) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Phaethon.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round2-f-kronos-latency-path-variation/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

In Round 1 (`H2` downside probability and `H3` forecast disagreement), `NeoQuasar/Kronos-base` failed both probabilistic and economic falsification gates at Core-5 parent entry proposals. A subsequent exploratory diagnostic found that summing the six squared 4-hour log returns along each of $`S = 10`$ sampled Kronos trajectories modestly reduced all-clock 24-hour QLIKE loss (`1.67%–2.15%`, Holm `p = 0.0128`) against a simple variance baseline.

Family F subjected that exploratory signal to a **harder, execution-realistic Stage-1 predictive gate** before permitting any Stage-2 trading backtests:

> *When evaluated strictly on the actionable post-execution variance window $`[t_{\text{exec}}, t_0 + 24\text{h}]`$ ($`\tau = 360\text{s}`$ latency delay, removing the first 6 minutes that cannot be traded) and benchmarked against a strong causal 22-feature statistical variance baseline (`B5`) plus a 24h-stale placebo, does `NeoQuasar/Kronos-base` (`zerovol_ctx256`) improve QLIKE by at least `+1.50%` with Holm-adjusted significance?*

## 2. Algorithm Specification

- **Foundation Model & Conditioning:**
- Model: `NeoQuasar/Kronos-base` financial time-series foundation model (Shi et al., 2025).
- Input context: Trailing $`L = 256`$ completed 4-hour bars (`zerovol` conditioning — volume channels zeroed out to prevent exchange-volume drift).
- Sampled trajectories: $`S = 10`$ stochastic 6-step (24-hour) forward 4-hour price paths $`\{P_{j,h}\}_{h=1}^6`$ per decision timestamp $`t_0`$.
- **Latency-Aligned Path-Variation Estimator:**
- Because `COST_80_BPS` enforces a $`\tau = 360\text{s}`$ (6-minute) execution release delay out of a 14,400s (4-hour) first bar, the remaining fraction of bar 1 is standardized notional - 360 / 14{,}400 = 0.975$.
- Weight the squared first-step log return by `0.975` and add the full squared log returns of steps $`h = 2, \dots, 6`$, averaging across all $`S = 10`$ sampled paths.
- Combine with the 22-feature causal baseline `B5` in a strictly causal expanding log-variance regression (`K_zerovol_ctx256_path_B5`) to test incremental predictive skill.
- **Comparators & Placebos:**
- `B5`: 22-feature causal statistical variance baseline (multi-horizon HAR-RV, semivariances, range/Parkinson, ATR, time-of-week seasonality).
- 24-hour stale Kronos placebo (shifting Kronos forecasts back by 24h to test genuine freshness vs. low-frequency smoothing).
- `T2` post-bar-1 diagnostic window ($`[t_0 + 4\text{h}, t_0 + 24\text{h}]`$, removing bar 1 completely).
- **Stage-1 Predictive Gate (`GATE_F_PREDICTIVE`):**
- Required $`\ge +1.50\%`$ QLIKE improvement over `B5` on actionable `S2`, beating the 24h-stale placebo, with Holm-adjusted block-bootstrap significance. Failure automatically locked all `180` Stage-2 economic cells as `GATED_SKIPPED`.

## 3. Mathematical Formulation

### 3.1 Latency-Aligned 6-Step Kronos Path Variation

For each sampled trajectory $`j \in \{1, \dots, S\}`$ ($`S = 10`$) generated from context ending at $`t_0`$, let $`r_{j,h} = \ln(P_{j,h} / P_{j,h-1})`$ be the $`h`$-th forecasted 4-hour log return ($`h = 1, \dots, 6`$, with $`P_{j,0} = C_{t_0}`$). Adjusting the first 4-hour bar by the post-latency remaining fraction standardized notional - \tau / 14{,}400 = 1 - 360 / 14{,}400 = 0.975$:

```math
K_{t_0} = \frac{1}{S} \sum_{j=1}^{S} \left( 0.975\, r_{j,1}^2 + \sum_{h=2}^{6} r_{j,h}^2 \right) \tag{1}
```

### 3.2 Realized Post-Execution Variance Target (`S2`)

Using 1-minute spot prices inside $`[t_0 + \tau,\; t_0 + 24\text{h}]`$ ($`\tau = 360\text{s}`$), the realized post-execution variance target is:

```math
Y_{t_0}^{(S2)} = \sum_{u \in (t_0 + \tau,\; t_0 + 24\text{h}]} \left(\ln \frac{P_u}{P_{u-\Delta}}\right)^2 \tag{2}
```

### 3.3 Patton (2011) QLIKE Loss & Relative Skill

For positive realized variance proxy $`Y_t \gt 0`$ and strictly positive variance forecast $`h_t \gt 0`$, the robust quasi-likelihood (QLIKE) loss is:

```math
\operatorname{QLIKE}(Y_t, h_t) = \frac{Y_t}{h_t} - \ln\!\left(\frac{Y_t}{h_t}\right) - 1 \tag{3}
```

Relative skill over baseline `B5` ($`h_t^{(B5)}`$) is measured by percentage QLIKE reduction:

```math
\Delta\operatorname{QLIKE}_{\%} = 100 \times \frac{\overline{\operatorname{QLIKE}}(Y, h^{(B5)}) - \overline{\operatorname{QLIKE}}(Y, h^{(K+B5)})}{\overline{\operatorname{QLIKE}}(Y, h^{(B5)})} \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`S = 10`$ | Number of stochastic Kronos forecast trajectories sampled at $`t_0`$ |
| $`r_{j,h}`$ | Predicted $`h`$-th 4-hour log return on sampled path $`j`$ ($`h = 1, \dots, 6`$) |
| $`\tau = 360\text{s}`$ | Causal execution release delay (`0.025` of a 4-hour bar, leaving `0.975`) |
| $`K_{t_0}`$ | Latency-aligned Kronos expected 24-hour path variation |
| $`Y_{t_0}^{(S2)}`$ | Realized post-execution variance over $`[t_0 + 360\text{s}, t_0 + 24\text{h}]`$ |
| $`h_t`$ | Strictly positive causal variance forecast |
| $`\operatorname{QLIKE}(Y_t, h_t)`$ | Patton (2011) scale-invariant variance forecast loss |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D, Gated Off) — 0/8 actionable configurations passed GATE_F_PREDICTIVE (+1.00% < +1.50% QLIKE threshold, p_30d = 0.2632, p_Holm_M6 = 1.0); 180 Stage-2 economic cells GATED_SKIPPED (exact-zero added)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Patton, A. J. (2011).** *Volatility Forecast Comparison Using Imperfect Volatility Proxies.* Journal of Econometrics, 160(1), 246–256 (`S28`).
2. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in the Measurement, Modeling, and Forecasting of Return Volatility.* Review of Economics and Statistics, 89(4), 701–720 (`S20`).
3. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (`R668-0006`).
4. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`).
5. **Shi, Y., et al. (2025).** *Kronos: A Foundation Model for the Language of Financial Markets.* arXiv preprint `arXiv:2508.02739`.
6. **Corsi, F. (2009).** *A Simple Approximate Long-Memory Model of Realized Volatility.* Journal of Financial Econometrics, 7(2), 174–196. DOI: `10.1093/jjfinec/nbp001`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026phaethon,
  author      = {{Black Candle Research}},
  title       = {Phaethon: Round 2 Family F — Kronos Latency-Aligned 6-Step Path Variation},
  institution = {Black Candle Research},
  number      = {BCR-WP-102},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round2-f-kronos-latency-path-variation/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-101 Eirene](./round2-e-ledoit-wolf-erc-netting.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-103 Chronos →](./round3-a-p150-4clock-blend.md)
