[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round13-l7-regime-gated-bull-only-hwm-ratchet.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round13-l7-regime-gated-bull-only-hwm-ratchet/)

# BCR-WP-167 · Tethys

**Round 13 Family L7 — Regime-Gated Bull-Only HWM Recovery Ratchet**

*Tethys — The Tidal-Lock Keeper of Confirmed High-Water Marks*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-167` |
| **Designation** | **Tethys** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily causal HYDRA-SENSE (P_Bull >= 0.70 and M106 θ=1 < 0.20) streak detector governing Grossman–Zhou HWM ratchet across wf_2019_2024 7-schedule mean |
| **Universe** | 12-coin pre-2025 Kraken vaults (< 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round13-l7-regime-gated-bull-only-hwm-ratchet.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round13-l7-regime-gated-bull-only-hwm-ratchet/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Across Phases 11 and 12, two opposing truths about Grossman–Zhou drawdown throttling emerged: naive `75d` HWM decay re-risked fatally into `2022`'s crypto winter (`65.21%` DD), whereas permanently static HWM (`H4_S3`) slashed DD by `-27.4 pp` at the cost of slow re-entry after genuine bull rebounds (`HL5_S3` `+80.8%` in `2025–2026`). **Round 13 Family L7 (Tethys)** formalizes `BullOnlyHWMRatchet`, isolating whether gating `90d` exponential HWM recovery strictly on confirmed bull streaks (`P_Bull >= 0.70` and `M106 θ=1 < 0.20`) preserves bear protection while restoring bull elasticity.

> *Can a regime-gated `Bull-Only` HWM ratchet stay `>95%` static through prolonged bear winters while safely unlocking recovery on confirmed bull streaks?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `bull_unlock_prob = 0.70`, `break_block_prob = 0.20`, `bull_hwm_half_life_days = 90.0`.
- **Two-Mode HWM State Machine:** Enforces `HWM_t = max(HWM_{t-1}, E_t)` unconditionally whenever `P_Bull < 0.70` or `P_Break >= 0.20`; permits `HWM_t = max(E_t, lambda_90d * HWM_{t-1} + (1 - lambda_90d) * E_t)` strictly after consecutive confirmed bull bars.
- **Unpruned Matrix Coverage (`84` cells):** `82 VERIFIED` (`77` pre-2025 + `5` retro) + `2 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Regime-Gated `Bull-Only` High-Water-Mark Ratchet

$$
g_{\text{bull},t} = \mathbf{1}\!\left(P_t(\text{Bull}) \ge 0.70 \;\land\; P_t(\theta=1) < 0.20 \;\land\; \text{Streak}_t \ge k_{\text{confirm}}\right) \tag{1}
$$

$$
\text{HWM}_t = \begin{cases} \max\!\left(E_t,\; 2^{-1/90}\,\text{HWM}_{t-1} + (1 - 2^{-1/90})\,E_t\right) & \text{if } g_{\text{bull},t} = 1 \\ \max(\text{HWM}_{t-1}, E_t) & \text{if } g_{\text{bull},t} = 0 \end{cases} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $P_t(\text{Bull}), P_t(\theta=1)$ | Causal `t-HSMM` Bull posterior (`>= 0.70` unlock) and `M106` structural-break probability (`< 0.20` block) |
| $2^{-1/90}$ | Frozen `90`-day half-life bull-only HWM exponential relaxation factor |
| $\text{HWM}_t, E_t$ | Active high-water mark and portfolio equity (`96.17%` static-locked during `2022` bear) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_IUT (30d) = 0.9835, p_Holm (M_R13=8) = 1.0000, p_RW (30d) = 0.9923); Objective-2 NOT_QUALIFIED (1/5). Verified Drawdown-Control Invariant: Locked HWM 100% static on 96.17% (301 bars) of 2022 bear, unlocked strictly 12 confirmed bull bars in 2023–2024, and cut MaxDD_1m by -20.17 pp vs naive 75d decay (41.02% vs 61.18%), trading standardized notional vs pure static HWM for regime-gated recovery flexibility.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Muhle-Karbe, J., Reppen, A. M., & Soner, H. M. (2016).** *A Primer on Portfolio Choice with Small Transaction Costs.* (DOI: `10.48550/arxiv.1612.01302`)
2. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
3. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
4. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
5. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* (DOI: `10.1080/07474930802459016`)
6. **Grossman, S. J., & Zhou, Z. (1993).** *Optimal Investment Strategies for Controlling Drawdowns.* Mathematical Finance, 3(3), 241–276 (DOI: `10.1111/j.1467-9965.1993.tb00044.x`).
7. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
8. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
9. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026tethys,
  author      = {{Black Candle Research}},
  title       = {Tethys: Round 13 Family L7 — Regime-Gated Bull-Only HWM Recovery Ratchet},
  institution = {Black Candle Research},
  number      = {BCR-WP-167},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round13-l7-regime-gated-bull-only-hwm-ratchet/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-166 Sarpedon](./round13-l6-hydra-apex-grand-multipod-wic-soak-rvine100k.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-168 Vulcan →](./round13-l8-multiscale-aum-delay-5x5-placebo-audit.md)
