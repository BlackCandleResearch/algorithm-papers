[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round12-hl1-hyperliquid-14d-weighted-vip-spot-perp.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round12-hl1-hyperliquid-14d-weighted-vip-spot-perp/)

# BCR-WP-155 · Nausicaa

**Round 12 Family HL1 — Hyperliquid 14-Day Rolling Weighted-Volume VIP Engine & Multi-Venue Spot/Perp Showdown**

*Nausicaa — The Phaeacian Hostess of Low-Toll Sea Passages*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-155` |
| **Designation** | **Nausicaa** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC causal 1-day-lagged 14-day rolling Hyperliquid weighted-volume VIP tier lookup ([t - 15d, t - 1d)) + 7-weekday Mon..Sun mean on aligned 2,192-day wf_2019_2024 pure-Decimal multi-coin ledger |
| **Universe** | 12-coin point-in-time eligible crypto universe (XBTUSD, ETHUSD from trial-01/ + 10 unseen Kraken coins from trial-02-multiasset-pre2025/, < 2025-01-01T00:00:00Z, holdout_rows_parsed = 0) + Hyperliquid public meta/spotMeta universe (235 Perps, 528 Spot Tokens / 363 Pairs) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round12-hl1-hyperliquid-14d-weighted-vip-spot-perp.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round12-hl1-hyperliquid-14d-weighted-vip-spot-perp/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Phase 11 (`PROJECT HYDRA v5.0`) proved that retail `80 bp` friction eroded intermediate-frequency multi-head overlays even when their underlying mechanics were sound. **Round 12 Family HL1 (Nausicaa)** rigorously models **Hyperliquid L1's native zero-gas fee architecture** (`4.0/7.0 bp` Tier-0 Spot, `1.5/4.5 bp` Tier-0 Perp, 14-day rolling `2x`-Spot weighted volume VIP ladder, and optional `HYPE` staking discounts `0% / 10% / 20% / 40%`) head-to-head against Kraken Pro (`16/26 bp` 30-day VIP) and retail `80 bp` taker friction across `multi-scale institutional notional` AUM.

> *How much net wealth and `CER_5` utility does Hyperliquid's causal 14-day rolling weighted-volume VIP structure recover versus Kraken Pro and retail `80 bp` across `multi-scale institutional notional` AUM, and does venue fee compression alone clear Objective-1 or Objective-2 under `Holm M_R12 = 6`?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `hl_spot_maker_bps = 4.0`, `hl_perp_maker_bps = 1.5`, `hype_staking_discount = 0.0` (with inherited `core_budget_floor = 0.80`, `dd_max = 0.22`, `hot_buffer_frac = 0.25`).
- **Causal 1-Day Lagged Volume Window:** VIP volume is summed strictly over completed days `[t - 15d, t - 1d)` with zero intraday or future lookahead; Spot volume receives Hyperliquid's native `2.0x` multiplier toward tier qualification.
- **Venue & Discount Arms:** `HL1_P1` (Hyperliquid Spot/Perp 14d VIP, `0%` HYPE discount), `HL1_S1` (`4/7 bp` Spot no staking), `HL1_S2` (`1.5/4.5 bp` Perp no-funding reference), `HL1_S3` (`20%` HYPE staking discount), `HL1_S4` (Kraken Pro `16/26 bp` 30d VIP comparator), `HL1_S5` (Kraken retail `80 bp` gate check).
- **Unpruned Matrix Coverage (`94` cells):** `91 VERIFIED` (`86` pre-2025 qualifying + `5` segregated `2025–2026` retro) + `3 BLOCKED` (`0` failed, `0` silent drops, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Causal 14-Day Weighted-Volume VIP Schedule & HYPE Staking Compression

$$
\text{WeightedVol}_{14\text{d}}(t) = \sum_{\tau = t - 15\text{d}}^{t - 1\text{d}} \left( V^{\text{perp}}_\tau + 2.0 \cdot V^{\text{spot}}_\tau \right) \tag{1}
$$

$$
f^{\text{eff}}_{v,m}(t) = (1 - d_{\text{HYPE}}) \cdot \operatorname{TierFee}_{v,m}\!\left(\text{WeightedVol}_{14\text{d}}(t)\right), \qquad \text{gas}_{\text{L1}} = \mathrm{C}_{\mathrm{notional}} \tag{2}
$$

### 3.2 AUM-Scaled Venue Fee Savings Differential

$$
\Delta \text{Fee}_{\text{Kraken} - \text{HL}}(\text{AUM}) = \sum_{k} Q_k(\text{AUM}) \cdot \left( f^{\text{Kraken}}_{30\text{d}}(t_k) - f^{\text{HL}}_{14\text{d}}(t_k) \right) \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\text{WeightedVol}_{14\text{d}}(t)$ | Strictly 1-day causally lagged 14-day Hyperliquid qualifying volume (`Perp + 2x Spot`) |
| $V^{\text{perp}}_\tau, V^{\text{spot}}_\tau$ | Completed daily USD traded notional on Perpetual and Spot books on day $\tau$ |
| $d_{\text{HYPE}} \in \{0, 0.10, 0.20, 0.40\}$ | Optional HYPE staking fee discount sensitivity tier (`0.0` pinned on `HL1_P1`) |
| $f^{\text{eff}}_{v,m}(t)$ | Effective one-way fee rate for venue $v$ and mode $m \in \{\text{maker}, \text{taker}\}$ |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 Full Replacement FAIL (p_Holm (M_R12=6) = 1.0000, p_RW (60d) = 0.9830, live_enabled = false, deployment_authority = false); Objective-2 Drawdown Specialist NOT_QUALIFIED (2/5 checks passed). Actionable Microstructure Law: Hyperliquid Spot (4.0/7.0 bp, 0 gas, 2x spot volume weighting) beat Kraken Pro (16/26 bp, HL1_S4) by +2,320.10 (+1.82 pp CER_5) and retail 80 bp (HL1_S5) by standardized notional (+5.15 pp), preserving positive fee compression at every AUM tier from standardized notional (12.86 bp / 475.88) up to10M.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.*
2. **He, S., Manela, A., Ross, O., & von Wachter, V.** *Fundamentals of Perpetual Futures.*
3. **Barbon, A., & Ranaldo, A. (2024).** *On The Quality Of Cryptocurrency Markets: Centralized Versus Decentralized Exchanges.*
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
@techreport{blackcandle2026nausicaa,
  author      = {{Black Candle Research}},
  title       = {Nausicaa: Round 12 Family HL1 — Hyperliquid 14-Day Rolling Weighted-Volume VIP Engine \& Multi-Venue Spot/Perp Showdown},
  institution = {Black Candle Research},
  number      = {BCR-WP-155},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round12-hl1-hyperliquid-14d-weighted-vip-spot-perp/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-154 Mentor](./round11-h6-hydra-prime-unified-6head-delayed-eg-cpcv-liveops.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-156 Nauplius →](./round12-hl2-real-hl-l2-queue-sweep-markout-alo-ioc.md)
