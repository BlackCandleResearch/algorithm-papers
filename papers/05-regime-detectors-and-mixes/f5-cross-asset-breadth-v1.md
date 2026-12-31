[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Helios.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/f5-cross-asset-breadth-v1/)

# BCR-WP-059 · Helios

**Discovery v2 F5 Cross-Asset EMA Breadth & Leader Rotation**

*Helios — The All-Surveying Cross-Asset Breadth Sun*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-059` |
| **Designation** | **Helios** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h multi-asset aligned panel (ema_len = 50, er_window = 36, mom_window = 24, min_dwell_bars = 24) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Helios.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/f5-cross-asset-breadth-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`F5CrossAssetBreadth` (Discovery v2 Family 5, arms `F5-01..04`) measures broad crypto-universe health across multiple spot majors (e.g., BTC, ETH, SOL, XRP, LINK, ADA) via the fraction of assets trading above their `EMA50` ($`B_t`$) and the cross-sectional median volatility-adjusted momentum ($`M_{\text{peer},t}`$). Whenever $`B_t \lt 0.50`$ or $`M_{\text{peer},t} \le 0`$, it raises `market_cash_shield` (`exposure_cap = 0.0`); during broad expansions it ranks eligible assets by Efficiency-Ratio-weighted momentum (`ER36 * z_mom24`) with a 24-bar dwell + `1.15x` challenger margin to eliminate rotation churn.

## 2. Algorithm Specification

### 2.1 Inputs

- Primary `RegimeBar` PLUS `peer_closes: Mapping[str, float]` (or batch `evaluate_panel(AlignedCrossAssetPanel)`).
- Requires at least `min_assets = 2` warmed-up symbols; returns `TriBool.UNKNOWN` otherwise.

### 2.2 State Variables & Config Defaults (`F5BreadthConfig`)

- Per-symbol `_anchors`, `_emas`, `_closes_hist` (`maxlen=37`), `_rets_hist` (`maxlen=24`); incumbent `_incumbent_leaders`, `_dwell_bars`.
- **Defaults**: `ema_len = 50`, `er_window = 36`, `mom_window = 24`, `breadth_min = 0.50`, `min_dwell_bars = 24`, `challenger_margin = 1.15`, `top_k = 1`, `min_assets = 2`.
- Gap (`contiguous_prev = False`) resets per-symbol EMAs and rolling histories.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`CRASH`**: `cash_shield` AND $`B_t \lt 0.25`$ AND $`M_{\text{peer},t} \lt -0.75`$ $`\Rightarrow`$ `p = (0.04, 0.34, 0.08, 0.54)`, `exposure_cap = 0.0`.
- **`BEAR`**: `cash_shield` ($`B_t \lt 0.50 \lor M_{\text{peer},t} \le 0`$) $`\Rightarrow`$ `p = (0.08, 0.62, 0.22, 0.08)`, `exposure_cap = 0.0`.
- **`BULL`**: $`B_t \ge 0.60`$ and clear cash shield $`\Rightarrow`$ `p = (0.70, 0.06, 0.22, 0.02)`, `exposure_cap = 1.0`.
- **`RANGE`**: $`0.50 \le B_t \lt 0.60`$ and $`M_{\text{peer},t} \gt 0`$ $`\Rightarrow`$ `p = (0.36, 0.16, 0.45, 0.03)`.
- **Protective-exit priority**: Exclusive to multi-coin rotation (`MIX-05`) and Meta-Bot Gate 2 bear-breadth admission; **never** applied to force-exit single-asset BTC trend positions (`R-37` guardrail).

## 3. Mathematical Formulation

For each warmed-up asset $`i \in \mathcal{U}_t`$ with anchor-normalized close $`c_{i,t}`$, recursive $`\text{EMA}_{50,i,t}`$, and 24-bar returns $`r_{i,t-23:t}`$:

```math
\text{ER}_{36,i,t} = \frac{|c_{i,t} - c_{i,t-36}|}{\sum_{j=0}^{35}|c_{i,t-j} - c_{i,t-j-1}|}, \qquad z_{\text{mom},i,t} = \frac{\ln(c_{i,t}/c_{i,t-24})}{\sqrt{\text{Var}_{24}(r_i) + \epsilon}\,\sqrt{24}}, \qquad S_{i,t} = \text{ER}_{36,i,t}\cdot z_{\text{mom},i,t}. \tag{1}
```

Universe breadth and median-peer momentum shield:

```math
B_t = \frac{1}{|\mathcal{U}_t|} \sum_{i \in \mathcal{U}_t} \mathbf{1}(c_{i,t} > \text{EMA}_{50,i,t}), \qquad M_{\text{peer},t} = \operatorname{median}_{i \in \mathcal{U}_t}(z_{\text{mom},i,t}), \qquad \text{shield}_t = \mathbf{1}(B_t < 0.50 \lor M_{\text{peer},t} \le 0). \tag{2}
```

Anti-churn leader replacement (when $`\text{shield}_t = 0`$): incumbent leaders $`L_{t-1}`$ are replaced by top-$`K`$ eligible assets $`L_t^*`$ (ranked by `m121c_quantize_int(S_{i,t})`) only if an incumbent drops below $`\text{EMA}_{50}`$, OR `dwell_bars >= 24` AND $`\bar{S}(L_t^*) \gt 1.15\,\max(\bar{S}(L_{t-1}), 0)`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`B_t, M_{\text{peer},t}`$ | `breadth_b`, `m_peer` | Cross-asset above-EMA50 breadth and median volatility-adjusted momentum |
| $`S_{i,t}`$ | `leader_score` | Efficiency-weighted momentum score $`\text{ER}_{36} \cdot z_{\text{mom}}`$ |
| $`\text{shield}_t`$ | `cash_shield` | Universe-wide cash shield halting rotation |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Liu, Tsyvinski & Wu (2022) — *Common Risk Factors in Cryptocurrency* (`Journal of Finance`, DOI: `10.1111/jofi.13119`)
2. Momentum in the Cryptocurrency Market under Realistic Assumptions
3. Grobys et al. (2025) — *Cryptocurrency Momentum Has (Not) Its Moments*
4. Antonacci, G. (2014). *Dual Momentum Investing*. McGraw-Hill (absolute trend shield + relative strength rotation).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026helios,
  author      = {{Black Candle Research}},
  title       = {Helios: Discovery v2 F5 Cross-Asset EMA Breadth \& Leader Rotation},
  institution = {Black Candle Research},
  number      = {BCR-WP-059},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/f5-cross-asset-breadth-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-058 Phobos](./f4-dual-speed-stress-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-060 Theia →](./f603-vol-skew-v1.md)
