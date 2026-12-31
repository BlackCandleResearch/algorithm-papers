[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round12-hl4-hl-bear-perp-hedge-hydra-sense-gapstop.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round12-hl4-hl-bear-perp-hedge-hydra-sense-gapstop/)

# BCR-WP-158 · Neoptolemus

**Round 12 Family HL4 — Liquidation-Immune HYDRA-SENSE Bear-Market Perp Hedge with 1m Gap Squeeze-Stop**

*Neoptolemus — The Armored Vanguard of Unlevered Bear Counter-Thrusts*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-158` |
| **Designation** | **Neoptolemus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily HYDRA-SENSE (t-HSMM Bear/Crisis posterior + M106 θ=1) gating + 1m intrabar gap squeeze-stop monitoring across wf_2019_2024 7-schedule mean |
| **Universe** | 12-coin pre-2025 Kraken vaults with Hyperliquid Perp 1.5/4.5 bp short execution and honest short-side funding attribution (holdout_rows_parsed == 0) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round12-hl4-hl-bear-perp-hedge-hydra-sense-gapstop.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round12-hl4-hl-bear-perp-hedge-hydra-sense-gapstop/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Spot-only trend engines can only retreat to cash during prolonged crypto winters (`2018`, `2022`, `2025–2026`). However, naive crypto shorting suffers catastrophic short-squeeze liquidations and sideways-chop whipsaws. **Round 12 Family HL4 (Neoptolemus)** constructs a strictly unlevered, volatility-scaled, `1m`-gap-stop-protected Hyperliquid Perp bear hedge gated exclusively by `HYDRA-SENSE` sustained Bear/Crisis confirmation.

> *Can a strictly liquidation-immune (`leverage <= 1.0x`, `margin >= 50%`) `HYDRA-SENSE`-gated bear-perp hedge with `1m` gap squeeze stops compress deep crypto drawdowns without destroying bull-market compounding?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `max_short_weight = 0.35`, `bear_gate_prob = 0.65`, `squeeze_stop_pct = 0.08`.
- **Hard Liquidation-Immunity Invariants:** Short notional never exceeds `35%` of collateral equity (`observed max_short_leverage = 0.1501x`, `observed min_margin_ratio = 6.6625x >> 0.50`), making margin liquidation mathematically impossible under unlevered single-day moves.
- **Squeeze Protection & Funding:** Continuous `1m` high-bar gap-stop closes shorts at `max(stop_price, bar_high)` if an `+8%` counter-trend squeeze triggers (`27` triggers saved `standardized notional` vs `HL4_S4`), while honest short-side funding is debited/credited hourly.
- **Unpruned Matrix Coverage (`88` cells):** `85 VERIFIED` (`80` pre-2025 + `5` retro) + `3 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 `HYDRA-SENSE` Bear Gate, Unlevered Short Sizing & Liquidation-Immunity Invariant

$$
g_{\text{bear},t} = \mathbf{1}\!\left(P_t(\text{Bear}) + P_t(\text{Crisis}) \ge 0.65 \;\land\; \text{ConfirmedBreak}_t\right) \tag{1}
$$

$$
w_{\text{short},t} = -g_{\text{bear},t} \cdot \min\!\left(w_{\max},\; \frac{\sigma_{\text{target}}}{\hat{\sigma}_t}\right), \qquad \text{Leverage}_t = \lvert w_{\text{short},t} \rvert \le 1.0, \qquad \text{MarginRatio}_t = \frac{E_t}{\lvert N_{\text{short},t} \rvert} \ge 0.50 \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $P_t(\text{Bear}) + P_t(\text{Crisis})$ | Causal `HYDRA-SENSE` `t-HSMM` Bear/Crisis posterior probability (`>= 0.65` gate) |
| $w_{\max}, \text{squeeze\_stop}$ | Frozen short cap (`0.35`, realized max `0.1501x`) and `1m` gap squeeze-stop (`8.0%`) |
| $E_t, N_{\text{short},t}$ | Account collateral equity and short perp notional (`min MarginRatio = 6.6625x`) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_Holm = 1.0000, p_RW (60d) = 0.9830); Objective-2 NOT_QUALIFIED (2/5). Verified Risk-Engineering Finding: Hard unlevered short invariants (max_short_leverage = 0.150x <= 1.0x, min_margin_ratio = 6.662x >= 0.50, zero liquidation possible) cut wf_2019_2024 MaxDD_1m by -8.86 pp vs Long-Only (38.67% vs 47.53%), preserved substantial capital via 27 1m-gap squeeze stops, and delivered +35.34% in segregated 2025–2026 crash stress.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.*
2. **He, S., Manela, A., Ross, O., & von Wachter, V.** *Fundamentals of Perpetual Futures.*
3. **Leung, T., & Li, X. (2015).** *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit.*
4. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
5. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
6. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
7. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* (DOI: `10.1080/07474930802459016`)
8. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
9. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
10. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).
11. **Grossman, S. J., & Zhou, Z. (1993).** *Optimal Investment Strategies for Controlling Drawdowns.* Mathematical Finance, 3(3), 241–276 (DOI: `10.1111/j.1467-9965.1993.tb00044.x`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026neoptolemus,
  author      = {{Black Candle Research}},
  title       = {Neoptolemus: Round 12 Family HL4 — Liquidation-Immune HYDRA-SENSE Bear-Market Perp Hedge with 1m Gap Squeeze-Stop},
  institution = {Black Candle Research},
  number      = {BCR-WP-158},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round12-hl4-hl-bear-perp-hedge-hydra-sense-gapstop/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-157 Nisus](./round12-hl3-hl-1h-funding-attribution-dynamic-spot-perp.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-159 Orestes →](./round12-hl5-hl-lowfee-h3-exit-h2-alpha-staticbear-hwm.md)
