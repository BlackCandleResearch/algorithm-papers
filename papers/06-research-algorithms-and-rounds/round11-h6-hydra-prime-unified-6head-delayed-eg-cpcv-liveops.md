[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round11-h6-hydra-prime-unified-6head-delayed-eg-cpcv-liveops.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round11-h6-hydra-prime-unified-6head-delayed-eg-cpcv-liveops/)

# BCR-WP-154 · Mentor

**Round 11 Head H6 (HYDRA-PRIME) — Unified 6-Head Organism, Causal <= 2021 Prefix G3 Gate, Flaspohler 14d Delayed Proximal-EG, V7 E-Values, Purged CPCV/PBO & 6/6 Live-Ops Chaos**

*Mentor — The Supreme Arbiter of the Six-Head HYDRA-PRIME Organism*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-154` |
| **Designation** | **Mentor** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Native 4-clock MultiClockPanel + causal <= 2021-12-31 Stage-1 prefix gate + Flaspohler 14d delayed-credit Proximal-EG meta-controller (bull_core_floor >= 0.50) + Shiryaev–Roberts/CUSUM decay kill-switch + shadow_paper_r11/ live-ops guards |
| **Universe** | Canonical 12-coin Kraken spot (trial-01/ + PIT-eligible trial-02/, < 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) + quarantined 2025–2026 retro diagnostic |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round11-h6-hydra-prime-unified-6head-delayed-eg-cpcv-liveops.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round11-h6-hydra-prime-unified-6head-delayed-eg-cpcv-liveops/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Hand-picking winning component heads after viewing `2019–2024` leaks backtest overfitting (`PBO`) directly into the composite meta-portfolio, while `1`-bar bandit updates chase noise. **Round 11 Head H6 (`HYDRA-PRIME` / Mentor)** closes **all `27/27` institutional gaps** by coupling Heads `H1–H5` under a **Two-Arm Pre-Registered G3 Contract** (`H6_P1` automated causal `<= 2021-12-31` prefix gate + mandatory unpruned `H6_S1` + exact `exact-zero`-residual LOO bridge), Deterministic Flaspohler `14d` Delayed-Credit `Proximal-EG` (`bull_core_floor >= 0.50`), Shiryaev–Roberts/CUSUM Alpha-Decay monitoring, `V7` Anytime-Valid E-Values, Purged `CPCV/PBO`, and `6/6` live-ops chaos certification in `shadow_paper_r11/`.

> *Does causally gating HYDRA's `5` sub-heads on `<= 2021-12-31` prefix data eliminate selection snooping, survive `COST_STRESS` better than `BTC P150`, and pass all `6/6` production live-ops chaos tests under `50 ms/tick`?*

## 2. Algorithm Specification

- **Frozen New Parameters (`<= 3`):** `eg_delay_days = 14`, `bull_core_floor = 0.50`, `alpha_decay_cusum_warn = 3.5`.
- **Two-Arm G3 Causal Selection Contract:** `evaluate_stage1_prefix_head_gate(..., prefix_max_ts <= 1640995199)` strictly on `<= 2021-12-31` (`zero_post_2021_peeking = True`) admitted `{'H1': True, 'H2': True, 'H3': False, 'H4': True, 'H5': True}`; always reported alongside unpruned `H6_S1` and `6`-arm LOO bridge (`H6_S2..S7`).
- **Delayed-Credit Proximal-EG, E-Values & Purged CPCV:** `14d` delayed reward credit with `bull_core_floor >= 0.50`; `V7` Anytime-Valid E-Value sequential test; Purged `CPCV` (`n_splits=10, n_test_groups=5 -> C(10,5)=252`, `purge=5d`, `embargo=5d`).
- **Live-Ops Production Guards (`shadow_paper_r11/`):** `6/6` chaos scenarios (`G6/T12/B18`) PASS at `p99 = 0.0639 ms << 50 ms` (`LIVE_ENABLED = False`, `SHADOW_PAPER_ONLY`).
- **Unpruned Matrix (`100` cells, `R11-H6-0001..0100`):** `611/611` global R11 reconciliation (`0` failed).

## 3. Mathematical Formulation

### 3.1 Flaspohler `14d` Delayed-Credit `Proximal-EG` Meta-Weights & `V7` E-Value

$$
\tilde{q}_{j,t} = q_{j,t-1}\exp\!\left(\eta\,g_{j,t-14}\right), \qquad q_t = \Pi_{\Delta,\, q_{\text{core}} \ge 0.50}\!\left(\frac{\tilde{q}_t}{\mathbf{1}^\top \tilde{q}_t}\right), \qquad E_t = \prod_{\tau=1}^{t}\left(1 + \lambda_\tau\, r_\tau\right),\; p_{\text{anytime}} = \min\!\left(1, \frac{1}{\max_{s \le t} E_s}\right) \tag{1}
$$

### 3.2 Purged Combinatorial Symmetric Cross-Validation (`CPCV` / `PBO`)

$$
\text{PBO} = \frac{1}{\binom{10}{5}}\sum_{c=1}^{252} \mathbf{1}\!\left(\operatorname{logit}\!\left(\bar{w}_{\text{OOS}}(c)\right) \le 0\right), \qquad \text{purge} = 5\text{d},\; \text{embargo} = 5\text{d} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $q_t,\, g_{j,t-14}$ | Simplex meta-weights across admitted HYDRA heads and `14`-day delayed credit gradient |
| $E_t,\, p_{\text{anytime}}$ | `V7` Anytime-Valid sequential E-Value martingale (`H6_P1` achieved `E = 26.633`) and safe sequential p-value |
| $\text{PBO},\, \bar{w}_{\text{OOS}}(c)$ | Probability of Backtest Overfitting across `252` purged/embargoed `CPCV` splits (`PBO_6 = 33.73%`, `PBO_106 = 47.22%`) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — ALL 27/27 GAPS CLOSED, COST-STRESS WINNER & LIVE-OPS CERTIFIED (0/6 R11 OBJ-1/OBJ-2) — Objective-1 FAIL (Holm 60d = 1.0000, RW 60d = 0.8957); Objective-2 FAIL (3/5). Headline Results: Causal <= 2021-12-31 prefix gate admitted 4/5 heads (H1, H2, H4, H5; pruned H3), lifting H6_P1 over unpruned H6_S1 by standardized notional (+5.73 pp). Retained +14.40% CER_5 at COST_STRESS (beating P150 +11.90% by +2.50 pp), held 2025–2026 crash DD to 21.17% (H6_S1: 17.87%), cleared 6/6 live-ops chaos at p99 = 0.0639 ms << 50 ms, and isolated H6_EG dilution at residual 3.64e-12.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Zinkevich, M. (2003).** *Online Convex Programming and Generalized Infinitesimal Gradient Ascent.* ICML 2003, 928–936.
2. **Herbster, M., & Warmuth, M. K. (1998).** *Tracking the Best Expert.* Mach. Learn., 32(2), 151–178 (DOI: `10.1023/a:1007424614876`).
3. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (DOI: `10.1214/23-STS894`).
4. **Adams, R. P., & MacKay, D. J. C. (2007).** *Bayesian Online Changepoint Detection.* Preprint (`arXiv:0710.3742`).
5. **Gneiting, T., Balabdaoui, F., & Raftery, A. E. (2007).** *Probabilistic Forecasts, Calibration and Sharpness.* J. R. Stat. Soc. B, 69(2), 243–268 (DOI: `10.1111/j.1467-9868.2007.00587.x`).
6. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (DOI: `10.1007/s10107-017-1172-1`).
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
8. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
9. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
10. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econom. Rev., 23(1), 53–70 (DOI: `10.1081/ETC-120028836`).
11. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
12. **Hansen, P. R., Lunde, A., & Nason, J. M. (2011).** *The Model Confidence Set.* Econometrica, 79(2), 453–497 (DOI: `10.3982/ecta5771`).
13. **Flaspohler, G. E., Orabona, F., Cohen, J., et al. (2021).** *Online Learning with Optimism and Delay.* ICML 2021 (`arXiv:2106.10306`).
14. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026mentor,
  author      = {{Black Candle Research}},
  title       = {Mentor: Round 11 Head H6 (HYDRA-PRIME) — Unified 6-Head Organism, Causal <= 2021 Prefix G3 Gate, Flaspohler 14d Delayed Proximal-EG, V7 E-Values, Purged CPCV/PBO \& 6/6 Live-Ops Chaos},
  institution = {Black Candle Research},
  number      = {BCR-WP-154},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round11-h6-hydra-prime-unified-6head-delayed-eg-cpcv-liveops/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-153 Melicertes](./round11-h5-hydra-exec-ridgemlofi-hawkes-cj-laggedvip-capacity.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-155 Nausicaa →](./round12-hl1-hyperliquid-14d-weighted-vip-spot-perp.md)
