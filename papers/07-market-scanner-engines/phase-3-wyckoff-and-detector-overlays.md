[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Sibyl.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/phase-3-wyckoff-and-detector-overlays/)

# BCR-WP-202 · Sibyl

**Phase 3 — Causal Wyckoff Campaigns, Two-Sided Equity Ranges & 20 Canonical Detector Overlays**

*Sibyl — The Twenty-Pattern Wyckoff Chart Oracle*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-202` |
| **Designation** | **Sibyl** |
| **Series** | [07 · Market Scanner Engines](./README.md) |
| **Decision Clock** | Multi-clock / Scanner pipeline |
| **Universe** | Phase 2 (2.0-PATCH243, orchestrator syswiz_ext.phase2_strategy_stack_ops) + Command Deck v2 chart overlay projection |
| **Formal Equations** | 6 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Sibyl.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/phase-3-wyckoff-and-detector-overlays/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

This engine family encodes Black Candle's strictly causal **structural price-action and Wyckoff market-structure engines** alongside the **canonical 20-family chart-pattern detector overlay schema**:

1. **Causal OHLCV Wyckoff Campaign State Machine :** Recognizes Phases A through E (`PS`/`PSY`, `SC`/`BC`, `AR`, `ST`, `SPRING`/`UTAD`/`CTEST`, `SOS`/`SOW`, `LPS`/`LPSY`, `MARKUP`/`MARKDOWN`) on chronologically ordered closed OHLCV bars. Every structural `Event` records *both* its historical `anchor_time`/`anchor_index` and its strictly later `confirmed_at`/`confirmation_index` (after pivot confirmation depth), ensuring Phases A/B remain unresolved hypotheses (`direction = 0`, `schematic = "unresolved"`) until a causal Phase C route selects direction (`accumulation_1/2`, `distribution_1/2`, `reaccumulation`, `redistribution`).
2. **Two-Sided Equity Range Scanner :** Runs independent bullish (`side = +1`) and bearish (`side = -1`) support/resistance hypotheses plus breakout/retest reserve trackers using explicit bar-scaled `RangeHorizons` (`SESSION_DAILY = (40, 200, 20, 180, 504, 125)` bars). Pivots are never revealed before four closed bars to the right (`j = i - 4`), preventing repainting.
3. **20 Canonical Chart-Pattern Detector Overlay Families :** Pure-stdlib schema, extractor (`extract_detector_overlays`), and closed-enum validator translating all 20 scanner pattern detectors into typed Deck v2 geometry (`zones`, `lines`, `polylines`, `markers`) anchored by UTC ISO-8601 timestamps and finite positive prices, with zero free-form or private text crossing the public boundary.

## 2. Algorithm Specification

### All 20 Canonical Detector Overlay Families (`DETECTOR_FAMILIES`)

| # | Family Enum | Underlying Detector | Allowed Geometry & Subtype Variants |
| --- | --- | --- | --- |
| 1 | `cup_and_handle` | `detect_cup_and_handle` | Zones: `cup`, `handle`; Line: `breakout`; Markers: `rim1`, `bottom`, `rim2`, `handle`, `cup_breakout`/`cup_candidate` |
| 2 | `flag` | `detect_flags` | Zone: `flag_box`; Lines: `flag_pole`, `flag_midline`; Variants: `bull_flag`, `bear_flag` |
| 3 | `double_top_bottom` | `detect_double_top_bottom` | Line: `neckline`; Markers: `peak`/`trough`; Variants: `double_top`, `double_bottom` |
| 4 | `triple_top_bottom` | `detect_triple_top_bottom` | Line: `neckline`; Markers: 3× `peak`/`trough`; Variants: `triple_top`, `triple_bottom` |
| 5 | `head_shoulders` | `detect_head_shoulders` | Line: `neckline`; Markers: `left_shoulder`, `head`, `right_shoulder`; Variants: `head_shoulders`, `inv_head_shoulders` |
| 6 | `rev_123` | `detect_123_reversal` | Polyline: `rev_123_legs`; Markers: `rev_1`, `rev_2`, `rev_3`; Variants: `rev_123_bull`, `rev_123_bear` |
| 7 | `triangle_wedge_range` | `detect_triangle_wedge_range` | Lines: `upper_bound`, `lower_bound`; Variants: `asc_triangle`, `desc_triangle`, `sym_triangle`, `rising_wedge`, `falling_wedge`, `rectangle`, `range` |
| 8 | `break_retest` | `detect_break_retest` | Line: `level`; Marker: `retest`; Variants: `break_retest_up`, `break_retest_down` |
| 9 | `fakeout` | `detect_fakeout` | Line: `level`; Marker: `fakeout`; Variants: `fakeout_up`, `fakeout_down` |
| 10 | `channel` | `detect_channel` | Lines: `upper_bound`, `lower_bound`; Variants: `asc_channel`, `desc_channel`, `horiz_channel`, `channel_{up,down,flat}` |
| 11 | `divergences` | `detect_divergences` | Line: `divergence`; Markers: `rsi_div`, `macd_div`; Variants: `rsi_div_{bull,bear}`, `macd_div_{bull,bear}` |
| 12 | `harmonics` | `detect_harmonics` | Zone: `prz`; Polylines: `harmonic_xabcd`, `harmonic_poly`; Markers: `X, A, B, C, D, D*`; Variants: `gartley`, `bat`, `alt_bat`, `butterfly`, `crab`, `deep_crab`, `cypher`, `shark` |
| 13 | `rounding` | `detect_rounding` | Polyline: `rounding_arc`; Marker: `rounding_trigger`; Variants: `rounding_bottom`, `rounding_top` |
| 14 | `elliott_wave` | `detect_elliott_wave` | Polylines: `elliott_impulse`, `elliott_abc`; Markers: `ew_0`..`ew_5`, `ew_a`..`ew_c`; Variants: `impulse_{bull,bear}`, `abc_{bull,bear}`, `impulse_and_abc` |
| 15 | `candles` | `detect_candles_talib` + `detect_candles_contextual` | Markers: `candle_talib`, `candle_contextual` (61 TA-Lib `cdl*` + 14 fallback tags; signal $`\in \{-200,-100,100,200\}`$) |
| 16 | `smc` | `detect_smc` | Zones: `fvg_{bull,bear}`, `ob_{bull,bear}`, `pd_{premium,discount,equilibrium}`; Lines: `bos`, `choch`, `eqh`, `eql`, `equilibrium` |
| 17 | `heikin_ashi` | `detect_heikin_ashi` | Polyline: `ha_close`; Markers: `ha_run`, `ha_doji`; Variants: `ha_{bull,bear}_run`, `ha_doji_reversal_{bull,bear}` |
| 18 | `wyckoff` | `detect_wyckoff` | Zone: `wyckoff_tr`; Lines: `wyckoff_tr_hi`, `wyckoff_tr_lo`; Markers: `wyckoff_event` (`PS, SC, AR, ST, Spring, SOS, LPS, PSY, BC, UT, UTAD, SOW, LPSY`) |
| 19 | `smc_advanced` | `detect_smc_advanced` | Zones: `breaker_{bull,bear}`, `mitigation_ob`, `propulsion_{bull,bear}`; Line/Marker: `inducement` |
| 20 | `liquidity_sweeps` | `detect_liquidity_sweeps` | Line: `sweep_level`; Marker: `liq_sweep`; Variants: `liq_sweep_bullish`, `liq_sweep_bearish` |

### Hard Overlay & Wyckoff Bounds

- **Overlay Caps:** `MAX_DETECTORS = 20`, `MAX_ZONES_PER_DETECTOR = 12`, `MAX_LINES_PER_DETECTOR = 16`, `MAX_POLYLINES_PER_DETECTOR = 4`, `MAX_POLYLINE_POINTS = 64` (uniformly resampled if longer), `MAX_MARKERS_PER_DETECTOR = 24`.
- **Wyckoff OHLCV Sanity:** `scan_equity_ranges` enforces finite positive OHLCV with $`0 \lt L \le \min(O, C) \le \max(O, C) \le H`$ and $`V \ge 0`$ on every bar, raising `ValueError` on corrupted candles.

## 3. Mathematical Formulation

### 3.1 Causal Pre-Campaign Trend Score (`wyckoff_campaign._trend`)

Over a trailing lookback window of length $`L = \operatorname{clip}(8 d, 25, 200)`$ ending at $`e = i - \operatorname{clip}(\lfloor 0.75 d + 0.5\rfloor, 2, 8)`$ (with pivot depth $`d`$, default $`d = 4`$, start $`s = e - L`$), define net move $`\Delta C = C_e - C_s`$ and path length $`P = \sum_{j=s+1}^e \vert C_j - C_{j-1}\vert`$:

```math
D_{\text{disp}} = 15 \cdot \operatorname{clip}\!\left(\frac{\Delta C}{\mathrm{ATR}_e \sqrt{L}},\; -3,\; 3\right), \qquad E_{\text{eff}} = 25 \cdot \frac{\Delta C}{P}, \tag{1}
```

```math
T_{\text{struct}} = 20 \cdot \frac{N_{\uparrow} - N_{\downarrow}}{\max(1, N_{\uparrow} + N_{\downarrow})} + 10 \cdot \operatorname{sgn}\!\big(\mathrm{MA}_e - \mathrm{MA}_s\big), \tag{2}
```

```math
\mathrm{TrendScore}_i = \operatorname{clip}\!\big(D_{\text{disp}} + E_{\text{eff}} + T_{\text{struct}},\; -100,\; 100\big), \tag{3}
```

where $`N_\uparrow, N_\downarrow`$ count consecutive advancing vs. declining confirmed pivot highs and lows in $`(s, e]`$.

### 3.2 Wyckoff Range Width, Cause, Maturity & Heuristic Validation Scores

Let trading-range width in seed-ATR units be $`W_{\mathrm{ATR}} = \vert H_{\mathrm{TR}} - L_{\mathrm{TR}}\vert / \mathrm{ATR}_{\text{seed}}`$ and Phase B age be $`A_B = i - i_{B,\text{start}}`$. Cause accumulation is scored as:

```math
\mathrm{Cause}_i = \frac{A_B}{6 d} + 0.5\, N_{\text{trav}} + 0.5 \cdot \mathbf{1}_{\{W_{\mathrm{ATR}} \ge 1.5\}}. \tag{4}
```

**Phase B Maturity Gate (`_Campaign.mature`):** Requires $`\text{phase} = 2`$, $`N_{\mathrm{ST}} \ge 2`$, $`A_B \ge \operatorname{clip}(\lfloor \max(6d, W_{\mathrm{ATR}} d) + 0.5\rfloor, 30, 60)`$, $`1.125 \le W_{\mathrm{ATR}} \le 16`$, and at least **2 of 4 structural clues**: (i) opposite-boundary pivot present ($`N_{\text{opp}} \ge 1`$), (ii) $`N_{\text{trav}} \ge 2`$ range traversals, (iii) no boundary violation within the last $`2d`$ bars, (iv) contracting secondary-test effort & spread ($`\mathrm{eff}_{\text{last}} \le \overline{\mathrm{eff}}_{\mathrm{ST}}`$ and $`\mathrm{spr}_{\text{last}} \le 1.05\,\overline{\mathrm{spr}}_{\mathrm{ST}}`$).

**Maturity & Heuristic Validation (`_Campaign.quality`):**

```math
M_i = 10 + 15\,\mathbf{1}_{\text{abs}} + 10\,\mathbf{1}_{\text{AR}} + 15\,\mathbf{1}_{\{N_{\mathrm{ST}} > 0\}} + 15\,\mathbf{1}_{\text{term}} + 15\,\mathbf{1}_{\text{SOS/SOW}} + 10\,\mathbf{1}_{\text{LPS}} + 10\,\mathbf{1}_{\{\text{phase}=5\}}, \tag{5}
```

```math
V_i = \min\!\Big(100,\; V_{\text{birth}} + 15\,\mathbf{1}_{\text{abs}} + V_{\text{width}} + V_{\mathrm{ST}} + V_{\text{opp/trav}} + 10\,\mathbf{1}_{\text{clean}} + V_{\text{cause}} + 10\,\mathbf{1}_{\text{term}} + 3\,\mathbf{1}_{\text{SOS/SOW}} + 2\,\mathbf{1}_{\text{LPS}}\Big). \tag{6}
```

*(Explicitly documented in code as heuristic stage/quality scores, never win probabilities.)*

### 3.3 Two-Sided Equity Range Horizons & Phase C/D/E Transitions

For side $`s \in \{+1, -1\}`$ (support $`= +1`$, resistance $`= -1`$), confirmed pivot bar $`j = i - 4`$, boundary $`B`$, and opposite edge $`E`$:

- **Seed Admission (`_seed`):** Local 40-bar extreme ($`s(p_j - p_{\text{ext}}) \le 0`$) following an approach displacement $`s(C_{j-40} - p_j) \ge 2\,\mathrm{ATR}_j`$.
- **Range Invalidation:** Two consecutive closes breaching $`B`$ beyond $`-0.75\,\mathrm{ATR}_k`$ (relaxed during Phase B to allow a bounded Phase C probe up to $`-2.5\,\mathrm{ATR}_k`$ for $`\lt 8`$ bars before reclaiming).
- **Phase C Route (`SPRING`/`UTAD` vs. `CTEST`):** Requires $`j - i_{\text{seed}} \ge 40`$, recovery $`s(C_i - p_j) \ge 0.60\,\mathrm{ATR}_j`$ and $`s(C_i - B) \gt 0`$, plus either a boundary excursion $`-2.5\,\mathrm{ATR}_j \le s(p_j - B) \lt -0.1\,\mathrm{ATR}_j`$ (`spring`/`utad`, schematic `_1`) or a quiet interior test $`0 \le s(p_j - B) \le 0.40\vert E - B\vert`$ with $`V_j \le 0.90 V_{\text{seed}}`$ and $`(H_j - L_j) \le 0.90\,\text{spread}_{\text{seed}}`$ (`terminal_test`, schematic `_2`).
- **Stage Markers:** Phase B $`\mapsto 45`$, Phase C $`\mapsto 65`$, Phase D (`SOS`/`SOW` + `LPS`/`LPSY`) $`\mapsto 80`$, Phase E (`MARKUP`/`MARKDOWN` after 2-bar outer-envelope acceptance) $`\mapsto 95`$.

## 5. Governance & Research Firewall

- **Status:** Production Foundation (strictly causal bar-close Wyckoff recognition + closed-enum DETECTOR_OVERLAY_SCHEMA_VERSION = 1 Deck v2 validator)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Black Candle Wyckoff #537 Validation Suite: [] & [].
2. Black Candle 20-Family Detector Accuracy Rulebook (#628): `rulebook.md`.
3. Lo, A. W., Mamaysky, H., & Wang, J. (2000). *Foundations of Technical Analysis: Computational Algorithms, Statistical Inference, and Empirical Implementation*. Journal of Finance 55(4), 1705–1765. Local PDF: `s08-foundations-of-technical-analysis.pdf`.
4. Park, C.-H., & Irwin, S. H. (2007). *What Do We Know about the Profitability of Technical Analysis?* Local PDF: `x02-what-do-we-know-about-the-profitability-of-technical-analysis-2006-m.pdf`.
5. Osler, C. L. (2003). *Currency Orders and Exchange Rate Dynamics: An Explanation for the Predictive Success of Technical Analysis*. Local PDF: `r02-currency-orders-and-exchange-rate-dynamics-an-explanation-for-the-pr.pdf`.
6. Zapranis, A., & Tsinaslanidis, P. E. (2012). *Evidence and Behaviour of Support and Resistance Levels in Financial Time Series*. Local PDF: `reference-levels__S6_evidence-and-behaviour-of-support-and-resistance-levels-in-financial-time.pdf`.
7. Kavajecz, K. A., & Odders-White, E. R. (2004). *Technical Analysis and Liquidity Provision*. Local PDF: `r06-technical-analysis-and-liquidity-provision-2002-working-paper.pdf`.
8. Wyckoff, R. D. (1931). *The Richard D. Wyckoff Method of Trading and Investing in Stocks*. Wyckoff Associates.
9. Pruden, H. (2007). *The Three Skills of Top Trading: Behavioral Systems Building, Pattern Recognition, and Mental State Management*. Wiley.
10. Bulkowski, T. N. (2021). *Encyclopedia of Chart Patterns* (3rd ed.). Wiley.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026sibyl,
  author      = {{Black Candle Research}},
  title       = {Sibyl: Phase 3 — Causal Wyckoff Campaigns, Two-Sided Equity Ranges \& 20 Canonical Detector Overlays},
  institution = {Black Candle Research},
  number      = {BCR-WP-202},
  series      = {Quantitative Algorithm White Paper Series (07 · Market Scanner Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/phase-3-wyckoff-and-detector-overlays/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-201 Ananke](./phase-2-stat-arb-kalman-ou-johansen.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-203 Nyx →](./phase-4-regime-hmm-har-harq.md)
