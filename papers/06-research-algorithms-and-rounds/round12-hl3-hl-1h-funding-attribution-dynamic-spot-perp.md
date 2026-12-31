[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round12-hl3-hl-1h-funding-attribution-dynamic-spot-perp.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round12-hl3-hl-1h-funding-attribution-dynamic-spot-perp/)

# BCR-WP-157 · Nisus

**Round 12 Family HL3 — Real 1h Hyperliquid Funding Attribution & Dynamic Spot-vs-Perp Crossover Law**

*Nisus — The Hourly-Tide Arbiter of Spot and Perpetual Passage*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-157` |
| **Designation** | **Nisus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Hourly real Hyperliquid funding attribution (8,783 pre-2025 hrs/coin) + daily causal DynamicSpotPerpSelector across wf_2019_2024 7-schedule mean |
| **Universe** | Real public Hyperliquid 1h funding (BTC, ETH, SOL, AVAX, LINK, strictly fail-closed < 1735689600 on qualifying runs) + 12-coin pre-2025 Kraken vaults |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round12-hl3-hl-1h-funding-attribution-dynamic-spot-perp.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round12-hl3-hl-1h-funding-attribution-dynamic-spot-perp/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Hyperliquid Perpetuals offer lower explicit trading fees (`1.5/4.5 bp`) than Hyperliquid Spot (`4.0/7.0 bp`), creating a tempting illusion that directional trend strategies should always execute on Perps. **Round 12 Family HL3 (Nisus)** tests that hypothesis honestly against real captured `1h` Hyperliquid funding rates (`8,783` pre-2025 hours/coin, `holdout_rows_parsed = 0`) and explicitly tagged pre-2025 regime-calibrated funding profiles (`base_interest = 0.00125%/hr = 10.95% APR`, 8h clamp `±0.05%`).

> *When perpetual funding rates are attributed honestly on Hyperliquid, what is the exact holding-period crossover between Spot and Perps, and does causal `DynamicSpotPerpSelector` outperform static Always-Perp and Always-Spot routing?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `bull_funding_apr = 0.22`, `chop_funding_apr = 0.1095`, `funding_switch_buffer_bps = 0.5`.
- **Dual-Provenance Honesty Contract:** Qualifying real-funding audits strictly reject any timestamp `>= 1735689600` (`holdout_rows_parsed == 0`); pre-2025 (`2019–2024`) continuous funding attribution is explicitly stamped `PROVENANCE_REGIME_CALIBRATED_PRE2025` with zero historical fabrication.
- **Routing Rule:** Selects Perp strictly when expected round-trip fee advantage minus expected holding-period funding drag exceeds `funding_switch_buffer_bps = 0.5 bp`; otherwise routes directional longs to Spot (`0` funding drag).
- **Unpruned Matrix Coverage (`91` cells):** `88 VERIFIED` (`83` pre-2025 + `5` retro) + `3 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Exact Spot-vs-Perp Breakeven Holding Period & Causal Selector

$$
T_{\text{BE}}(r_{\text{APR}}) = \frac{2 \left(f_{\text{spot}} - f_{\text{perp}}\right)}{r_{\text{APR}} / 8766} \quad \text{[hours]} \tag{1}
$$

$$
\text{Instrument}_t = \begin{cases} \text{PERP} & \text{if } 2(f_{\text{spot}} - f_{\text{perp}}) - \hat{H}_t \cdot \hat{r}_{\text{fund},t} > b_{\text{buf}} \\ \text{SPOT} & \text{otherwise} \end{cases} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $f_{\text{spot}}, f_{\text{perp}}$ | One-way Tier-0 maker fees (`4.0 bp` Spot, `1.5 bp` Perp -> `5.0 bp` round-trip Perp fee advantage) |
| $r_{\text{APR}}$ | Annualized continuous perpetual funding rate (empirical pre-2025 HL mean `18.57%–28.16%` APR) |
| $T_{\text{BE}}$ | Exact breakeven holding duration (`43.83h` @ `10%`, `39.85h` @ `11%`, `15.56–23.60h` @ empirical HL rates) |
| $\hat{H}_t, b_{\text{buf}}$ | Expected holding duration and frozen switching buffer (`0.5 bp`) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_Holm = 1.0000, p_RW (60d) = 0.9830); Objective-2 NOT_QUALIFIED (2/5). Actionable Empirical Law: Across 8,783 sealed pre-2025 real 1h Hyperliquid funding hours per coin (holdout_rows_parsed = 0), annualized funding averaged 18.57%–28.16% APR, producing a 15.56–23.60h Tier-0 maker Spot-vs-Perp breakeven: use Spot for multi-day directional longs and reserve Perps for delta-neutral funding carry (Round 13 L2) and short-horizon bear hedges (HL4).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.*
2. **He, S., Manela, A., Ross, O., & von Wachter, V.** *Fundamentals of Perpetual Futures.*
3. **Schmeling, M., Schrimpf, A., & Todorov, K. (2023).** *Crypto Carry (BIS Working Paper).*
4. **Kuang, K., Lu, Y., Luo, R., & Ran, C. (2026).** *Trading Cryptocurrency Perpetual Futures with Machine Learning: A Systematic Review.* (DOI: `10.5281/zenodo.19132841`)
5. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
7. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
8. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* (DOI: `10.1080/07474930802459016`)
9. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
10. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
11. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026nisus,
  author      = {{Black Candle Research}},
  title       = {Nisus: Round 12 Family HL3 — Real 1h Hyperliquid Funding Attribution \& Dynamic Spot-vs-Perp Crossover Law},
  institution = {Black Candle Research},
  number      = {BCR-WP-157},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round12-hl3-hl-1h-funding-attribution-dynamic-spot-perp/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-156 Nauplius](./round12-hl2-real-hl-l2-queue-sweep-markout-alo-ioc.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-158 Neoptolemus →](./round12-hl4-hl-bear-perp-hedge-hydra-sense-gapstop.md)
