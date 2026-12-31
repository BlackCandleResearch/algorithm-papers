[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Pan.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/vixfix-panic-blowoff-v1/)

# BCR-WP-084 · Pan

**Larry Williams VixFix & Inverse VixFix Panic / Blow-Off Detector**

*Pan — The Panic-and-Blowoff Extremes Detector*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-084` |
| **Designation** | **Pan** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d streaming (short_lookback = 22, long_lookback = 66, bb_window = 20, percentile_window = 50) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Pan.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/vixfix-panic-blowoff-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`VixFixPanicBlowoffRegime` implements Larry Williams' **VixFix** synthetic volatility panic index (measuring downside low excursion from the 22-bar highest close) alongside its symmetric upside counterpart (**Inverse / Buy VixFix** measuring high excursion above the 22-bar lowest close). Dynamic Bollinger-band + 85%-of-50-bar-high thresholds identify acute capitulation spikes (`CRASH` / `panic_capitulation_spike`) and parabolic blow-off exhaustion (`blowoff_exhaustion_trim`).

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `high`, `low`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`VixFixConfig`)

- `_prior_closes_rel` (`maxlen=66`), `_panic_hist` (`maxlen=50`), `_euphoria_hist` (`maxlen=50`).
- **Defaults**: `short_lookback = 22`, `long_lookback = 66`, `bb_window = 20`, `bb_mult = 2.0`, `percentile_window = 50`, `range_high_frac = 0.85`.
- Requires `22 + 20 = 42` contiguous bars before emitting `TriBool.TRUE`. Gap clears all three histories.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`CRASH` (`panic_capitulation_spike`)**: $`\text{WVF}_{22,t} \gt \theta_{\text{pan},t} \land \text{WVF}_{22,t} \gt 4.0`$ $`\Rightarrow`$ `p = (0.06, 0.24, 0.08, 0.62)`, `score = -1.0`.
- **`RANGE` (`blowoff_exhaustion_trim`)**: $`\text{VFB}_{22,t} \gt \theta_{\text{eup},t} \land \text{VFB}_{22,t} \gt 6.0`$ $`\Rightarrow`$ `p = (0.36, 0.14, 0.44, 0.06)`, `score = 0.20`.
- **Normal**: `BULL` if $`\text{VFB}_{22,t} \gt \text{WVF}_{22,t}`$ (`p = (0.48, 0.16, 0.33, 0.03)`), else `RANGE` (`p = (0.28, 0.24, 0.44, 0.04)`).
- **Protective-exit priority**: During `CRASH`, `panic_capitulation_spike = TRUE` is the sole authorized gate permitting dedicated `CRASH_CAPITULATION` strategies in `RegimeArchetypeRouter`, while directional sleeves remain vetoed and stops stay unconditional.

## 3. Mathematical Formulation

Let $`M_{22,t} = \max(c_{t-22}, \dots, c_t)`$, $`m_{22,t}^{\text{prior}} = \min(c_{t-22}, \dots, c_{t-1})`$, and $`M_{22,t}^{\text{prior}} = \max(c_{t-22}, \dots, c_{t-1})`$:

```math
\text{WVF}_{22,t} = 100 \cdot \frac{M_{22,t} - l_t}{M_{22,t}}, \qquad \text{VFB}_{22,t} = 100 \cdot \frac{h_t - m_{22,t}^{\text{prior}}}{m_{22,t}^{\text{prior}}}, \qquad \text{IVF}_{22,t} = 100 \cdot \frac{l_t - M_{22,t}^{\text{prior}}}{M_{22,t}^{\text{prior}}}. \tag{1}
```

Dynamic panic and blow-off thresholds over the trailing 20-bar Bollinger window and 50-bar high window:

```math
\theta_{\text{pan},t} = \max\!\Big(\mu_{20}(\text{WVF}) + 2.0\,\sigma_{20}(\text{WVF}),\; 0.85 \max_{j < 50} \text{WVF}_{22,t-j}\Big), \tag{2}
```

```math
\theta_{\text{eup},t} = \max\!\Big(\mu_{20}(\text{VFB}) + 2.0\,\sigma_{20}(\text{VFB}),\; 0.85 \max_{j < 50} \text{VFB}_{22,t-j}\Big). \tag{3}
```

Panic fires iff $`\text{WVF}_{22,t} \gt \theta_{\text{pan},t} \land \text{WVF}_{22,t} \gt 4.0`$; blow-off fires iff $`\text{VFB}_{22,t} \gt \theta_{\text{eup},t} \land \text{VFB}_{22,t} \gt 6.0`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`\text{WVF}_{22,t}`$ | `wvf_panic_22` | 22-bar Larry Williams VixFix downside panic index (%) |
| $`\text{VFB}_{22,t}`$ | `vixfix_buy_22` | 22-bar upside blow-off excursion above prior lowest close (%) |
| $`\text{IVF}_{22,t}`$ | `inv_vixfix_sell_22` | Diagnostic inverse sell excursion (%) |
| $`\theta_{\text{pan},t}, \theta_{\text{eup},t}`$ | `pan_thresh`, `eup_thresh` | Dynamic Bollinger / 85%-range-high thresholds |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Cheng (2019) — *The VIX Premium* (`Review of Financial Studies`, DOI: `10.1093/rfs/hhy062`)
2. Chen & Yang (2024) — *Price Dynamics and Volatility Jumps in Bitcoin Options* (`Financial Innovation`, DOI: `10.1186/s40854-024-00653-z`)
3. Williams, L. (2007). "Fix the VIX." *Active Trader Magazine* (December 2007) — original VixFix synthetic implied-volatility formula.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026pan,
  author      = {{Black Candle Research}},
  title       = {Pan: Larry Williams VixFix \& Inverse VixFix Panic / Blow-Off Detector},
  institution = {Black Candle Research},
  number      = {BCR-WP-084},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/vixfix-panic-blowoff-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-083 Janus](./sma100-hysteresis-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-085 Persephone →](./weinstein-4stage-v1.md)
