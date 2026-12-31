[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round12-hl5-hl-lowfee-h3-exit-h2-alpha-staticbear-hwm.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round12-hl5-hl-lowfee-h3-exit-h2-alpha-staticbear-hwm/)

# BCR-WP-159 · Orestes

**Round 12 Family HL5 — Hyperliquid Low-Fee H2 + H3 Unlock & StaticBearBullOnlyHWM**

*Orestes — The Unrelenting Exactor of Low-Fee Exits and Frozen Watermarks*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-159` |
| **Designation** | **Orestes** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Multi-clock 1m/1h/4h/1d H2 Asymmetric No-Clip + H3 Leung–Li gap-fill trailing exits + daily StaticBearBullOnlyHWMController on wf_2019_2024 7-schedule mean |
| **Universe** | 12-coin pre-2025 Kraken vaults evaluated under Hyperliquid 4.0/7.0 bp Spot / 1.5/4.5 bp Perp vs Kraken 80 bp comparator (holdout_rows_parsed == 0) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round12-hl5-hl-lowfee-h3-exit-h2-alpha-staticbear-hwm.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round12-hl5-hl-lowfee-h3-exit-h2-alpha-staticbear-hwm/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

In Phase 11, `H3` (`Leung–Li` trailing exits) was punished by Kraken's `80 bp` retail turnover wall, while `H4`'s naive `75d` HWM decay prematurely re-risked into the `2022` bear market (`65.21%` DD). **Round 12 Family HL5 (Orestes)** unlocks `H2 + H3` at real Hyperliquid `1.5–7.0 bp` fees and replaces naive HWM decay with `StaticBearBullOnlyHWMController`, keeping high-water marks frozen during bear/crisis regimes and permitting slow decay only during confirmed bull markets.

> *Does Hyperliquid's `10x–20x` fee reduction unlock `H2 + H3` active exit management, and how sharply does `StaticBearBullOnlyHWM` compress bear-market drawdown versus naive `75d` HWM decay?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `k_base_sigma = 3.2`, `dd_max_static_bear = 0.22`, `bull_hwm_half_life_days = 120.0`.
- **Static-Bear / Bull-Only HWM Lock:** Whenever `p_bull < 0.70` or `p_break >= 0.20`, `HWM_t = max(HWM_{t-1}, E_t)` (100% static); only on confirmed bull bars does HWM smoothly relax at a `120d` half-life.
- **Ablation Grid:** Isolates `HL5_S1` (`H3` at HL `4 bp`), `HL5_S2` (`H3` at Kraken `80 bp`), `HL5_S3` (naive `75d` HWM decay), `HL5_S4` (no-`H3` exit / `H2`-only), and `HL5_S5` (retail `80 bp` gate).
- **Unpruned Matrix Coverage (`88` cells):** `85 VERIFIED` (`80` pre-2025 + `5` retro) + `3 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 `StaticBearBullOnlyHWM` Recursion & `Leung–Li` Volatility-Scaled Trailing Floor

$$
\text{HWM}_t = \begin{cases} \max(\text{HWM}_{t-1}, E_t) & \text{if } P_t(\text{Bull}) < 0.70 \;\lor\; P_t(\text{Break}) \ge 0.20 \\ \max\!\left(E_t,\; \lambda_{120\text{d}} \text{HWM}_{t-1} + (1 - \lambda_{120\text{d}}) E_t\right) & \text{otherwise} \end{cases} \tag{1}
$$

$$
S^{\text{floor}}_t = P^{\text{peak}}_t \cdot \exp\!\left(-k_{\text{base}} \hat{\sigma}_t\right), \qquad m^{\text{GZ}}_t = \operatorname{clip}\!\left(1 - \frac{1 - E_t / \text{HWM}_t}{\text{DD}_{\max}},\; 0,\; 1\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\text{HWM}_t, \lambda_{120\text{d}}$ | Regime-locked high-water mark and bull-only `120d` exponential decay factor $2^{-1/120}$ |
| $k_{\text{base}}, \text{DD}_{\max}$ | Frozen `Leung–Li` trailing floor width (`3.2 sigma`) and static-bear drawdown cushion (`22%`) |
| $m^{\text{GZ}}_t$ | Grossman–Zhou drawdown cushion multiplier governing active portfolio exposure |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_Holm = 1.0000, p_RW (60d) = 0.9830); Objective-2 NOT_QUALIFIED (3/5 checks passed, clearing the >= 2.5 pp DD cut). Verified Friction & HWM Law: Dropping fees from Kraken 80 bp (HL5_S2: 14,569.34) to Hyperliquid unlocked +10,820.33 (+5.47 pp CER_5), H3 exits cut MaxDD_1m by -12.85 pp vs no-H3 (HL5_S4), and StaticBearBullOnlyHWM cut MaxDD_1m by -18.06 pp vs 75d HWM decay (HL5_S3: 52.74% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Leung, T., & Li, X. (2015).** *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit.*
2. **Lipton, A., & López de Prado, M. (2020).** *A Closed-Form Solution for Optimal Mean-Reverting Trading Strategies.*
3. **Muhle-Karbe, J., Reppen, A. M., & Soner, H. M. (2016).** *A Primer on Portfolio Choice with Small Transaction Costs.* (DOI: `10.48550/arxiv.1612.01302`)
4. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
5. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
6. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
7. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* (DOI: `10.1080/07474930802459016`)
8. **Grossman, S. J., & Zhou, Z. (1993).** *Optimal Investment Strategies for Controlling Drawdowns.* Mathematical Finance, 3(3), 241–276 (DOI: `10.1111/j.1467-9965.1993.tb00044.x`).
9. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
10. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
11. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026orestes,
  author      = {{Black Candle Research}},
  title       = {Orestes: Round 12 Family HL5 — Hyperliquid Low-Fee H2 + H3 Unlock \& StaticBearBullOnlyHWM},
  institution = {Black Candle Research},
  number      = {BCR-WP-159},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round12-hl5-hl-lowfee-h3-exit-h2-alpha-staticbear-hwm/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-158 Neoptolemus](./round12-hl4-hl-bear-perp-hedge-hydra-sense-gapstop.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-160 Orion →](./round12-hl6-hydra-hl-prime-shadow-router-copula20k.md)
