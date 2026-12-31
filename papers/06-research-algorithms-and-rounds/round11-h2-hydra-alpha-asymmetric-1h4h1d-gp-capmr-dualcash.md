[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round11-h2-hydra-alpha-asymmetric-1h4h1d-gp-capmr-dualcash.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round11-h2-hydra-alpha-asymmetric-1h4h1d-gp-capmr-dualcash/)

# BCR-WP-150 · Meleager

**Round 11 Head H2 (HYDRA-ALPHA) — Asymmetric 1h/4h/1d Clock Hierarchy, Gârleanu–Pedersen Alpha-Decay Aim (bb == 0), M106 Capitulation MR & C27 Dual-Accounting Cash**

*Meleager — The Asymmetric Multi-Clock Hunter of Unclipped Right Tails*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-150` |
| **Designation** | **Meleager** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Native 4-clock MultiClockPanel (1d macro bias, 4h core trend, 1h strictly entry & left-tail crash-brake — banned from right-tail profit clipping) + daily T+1 3M T-Bill sweep with 25% hot buffer (7-weekday mean) |
| **Universe** | Canonical 12-coin Kraken spot (trial-01/ + PIT-eligible trial-02/, < 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) + quarantined 2025–2026 retro diagnostic |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round11-h2-hydra-alpha-asymmetric-1h4h1d-gp-capmr-dualcash.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round11-h2-hydra-alpha-asymmetric-1h4h1d-gp-capmr-dualcash/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 10 Family `X1` (`R10_DISC_4`) proved that symmetric `1h` climax profit-locking truncated parabolic right tails by `standardized notional`. **Round 11 Head H2 (`HYDRA-ALPHA` / Meleager)** inverts that failure into an **Asymmetric Multi-Horizon Clock Hierarchy**: `1d` sets macro bias, `4h` drives core trend convexity, and `1h` is **strictly banned from clipping `4h/1d` right-tail profits** — acting exclusively on entry timing and left-tail crash braking. It adds Carver `2*tanh(z/2)` squashing, Gârleanu–Pedersen alpha-decay aiming (`bb == 0.0` strictly, zero minimum-turnover penalty), M106 $\theta=0$ capitulation-flush MR strictly inside `w_trend == 0`, and C27 Dual-Accounting Cash (`0%` USD vs `T+1` 3M T-Bill Sweep).

> *Does banning `1h` signals from right-tail profit clipping while retaining `1h` crash-braking and Gârleanu–Pedersen alpha-decay aiming cure Round 10 `X1`'s right-tail truncation and outperform `CTRL_BTC_P150_L2`?*

## 2. Algorithm Specification

- **Frozen New Parameters (`<= 3`):** `gp_decay_ratio_1d_4h = 0.25`, `cap_mr_max_weight = 0.20`, `hot_buffer_frac = 0.25`.
- **Asymmetric `1h/4h/1d` No-Clip Rule:** `1h` trend exits cannot reduce an active profitable `4h/1d` trend position; `1h` triggers only on entry confirmation or left-tail crash brake.
- **Gârleanu–Pedersen Aim (`bb == 0.0`) & Carver Squashing:** Smooths target portfolio toward multi-horizon alpha-decay aim $a_t$ without artificial minimum-turnover drag, bounding raw signals via $2\tanh(z/2)$.
- **M106 $\theta=0$ Capitulation-Flush MR & C27 Dual Cash:** Strictly orthogonal (`w_trend == 0`) flush rebound capped at `0.20`, reported under BOTH `0%` USD cash and realistic `T+1` T-Bill sweep (`25%` hot buffer).
- **Unpruned Matrix (`87` cells, `R11-H2-0001..0087`):** `611/611` global R11 reconciliation (`0` failed).

## 3. Mathematical Formulation

### 3.1 Carver Bounded Signal & Gârleanu–Pedersen Alpha-Decay Aim (`bb = 0`)

$$
s_{h,t} = 2\,\tanh\!\left(\frac{z_{h,t}}{2}\right), \qquad w_{\text{aim},t} = \frac{\phi_{1\text{d}}\,s_{1\text{d},t} + \phi_{4\text{h}}\,s_{4\text{h},t}}{\phi_{1\text{d}} + \phi_{4\text{h}}}, \qquad \frac{\phi_{1\text{d}}}{\phi_{4\text{h}}} = 0.25 \tag{1}
$$

### 3.2 Asymmetric `1h` No-Clip Constraint & C27 `T+1` Sweep Cash

$$
w_{\text{trend},t} = \begin{cases} \max\!\left(w_{4\text{h}/1\text{d},t},\; w_{1\text{h,entry},t}\right) & \text{if } r_{\text{open},t} \ge 0 \text{ (right-tail clipping banned)} \\ \min\!\left(w_{4\text{h}/1\text{d},t},\; w_{1\text{h,brake},t}\right) & \text{if } \text{CrashBrake}_{1\text{h},t} = 1 \end{cases}, \qquad \text{Sweepable}_{t} = \max\!\left(0,\; \text{Cash}_{t-1} - 0.25\,E_{t-1}\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $s_{h,t},\, z_{h,t}$ | Carver bounded signal (`2*tanh(z/2)`) and standardized trend z-score on clock $h \in \{1\text{h}, 4\text{h}, 1\text{d}\}$ |
| $\phi_{1\text{d}}/\phi_{4\text{h}}$ | Gârleanu–Pedersen alpha-decay ratio (`0.25`) weighting slower `1d` vs faster `4h` persistence (`bb == 0`) |
| $\text{Sweepable}_{t}$ | Idle USD above the `25%` hot trading buffer eligible for `T+1` 3M T-Bill accrual |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — DECISIVE ASYMMETRIC NO-CLIP PROOF (0/6 R11 OBJ-1/OBJ-2) — Objective-1 FAIL (Holm 60d = 1.0000, RW 60d = 0.9240); Objective-2 FAIL (3/5). Headline Empirical Breakthrough: Compounded to standardized notional (0% USD) / standardized notional (T+1 sweep, +5,095.70), CER_5 = +13.39% (STRESS +10.37%), Sharpe = 1.243, MaxDD_1m = 37.89% — beating CTRL_BTC_P150_L2 on BOTH ending wealth (+1,746.88) AND MaxDD_1m (-1.58 pp), crushing symmetric 1h climax clipping H2_S2 by +48,539.02 (+2.70 pp CER_5), and finishing net-positive10,499.94 (+5.00%, 27.27% DD) in quarantined 2025–2026 crash stress.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* J. Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
2. **Daniel, K., & Moskowitz, T. J. (2016).** *Momentum Crashes.* J. Financ. Econ., 122(2), 221–247 (DOI: `10.3386/w20439`).
3. **Cheng et al. (2021).** *Liquidation, Leverage, and Optimal Margin in Bitcoin Futures Markets.* Appl. Econ. (DOI: `10.1080/00036846.2021.1922597`).
4. **Adams, R. P., & MacKay, D. J. C. (2007).** *Bayesian Online Changepoint Detection.* Preprint (`arXiv:0710.3742`).
5. **Wood, K., Roberts, S., & Zohren, S. (2021).** *Slow Momentum with Fast Reversion: A Trading Strategy Using Deep Learning and Changepoint Detection.* J. Financ. Data Sci. (`arXiv:2105.13727`).
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
7. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
8. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
9. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
10. **Moskowitz, T. J., Ooi, Y. H., & Pedersen, L. H. (2012).** *Time Series Momentum.* J. Financ. Econ., 104(2), 228–250 (DOI: `10.1016/j.jfineco.2011.11.003`).
11. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026meleager,
  author      = {{Black Candle Research}},
  title       = {Meleager: Round 11 Head H2 (HYDRA-ALPHA) — Asymmetric 1h/4h/1d Clock Hierarchy, Gârleanu–Pedersen Alpha-Decay Aim (bb == 0), M106 Capitulation MR \& C27 Dual-Accounting Cash},
  institution = {Black Candle Research},
  number      = {BCR-WP-150},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round11-h2-hydra-alpha-asymmetric-1h4h1d-gp-capmr-dualcash/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-149 Iapetus](./round11-h1-hydra-sense-erlang2-thsmm-m106-signed-levy.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-151 Ladon →](./round11-h3-hydra-exit-gapfill-leungli-atropos-phoenix-quarantine.md)
