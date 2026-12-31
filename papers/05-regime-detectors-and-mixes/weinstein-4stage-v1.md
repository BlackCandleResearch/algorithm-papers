[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Persephone.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/weinstein-4stage-v1/)

# BCR-WP-085 · Persephone

**Weinstein 4-Stage Cycle Hysteresis**

*Persephone — The Four-Stage Cyclical Regime Tracker*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-085` |
| **Designation** | **Persephone** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 1d / 4h streaming (ma_window = 30, hysteresis_band = 0.05) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Persephone.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/weinstein-4stage-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`Weinstein4StageHysteresis` formalizes Stan Weinstein's classic 4-stage market cycle (`Stage1_Base` accumulation, `Stage2_Bull` advancing markup, `Stage3_Top` topping distribution, `Stage4_Bear` declining markdown) as a deterministic causal hysteresis finite-state machine. By requiring the **entire candle body** ($`\min(O_t, C_t)`$ or $`\max(O_t, C_t)`$) to clear a $`\pm 5\%`$ band around $`\text{SMA}_{30}`$ with confirming moving-average slope, it filters wick-driven false breakouts and tracks transitional basing/distribution phases cleanly.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `open`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`Weinstein4StageConfig`)

- `_anchor_close`, `_closes_rel` (`deque(maxlen=30)`), `_prev_ma_rel`, `_stage` (initialized `"Stage1_Base"`).
- **Defaults**: `ma_window = 30`, `hysteresis_band = 0.05` ($`\pm 5\%`$).
- Requires 31 contiguous bars (`ma_window + 1`) to compute both $`\text{MA}_t`$ and slope $`\text{MA}_t - \text{MA}_{t-1}`$. On `contiguous_prev = False`, clears `_closes_rel` and `_prev_ma_rel` while retaining `_stage`.

### 2.3 Stage-to-Regime Mapping & Protective-Exit Priority

| Stage | Primary Regime | 4-Simplex $`(p_{\text{BULL}}, p_{\text{BEAR}}, p_{\text{RANGE}}, p_{\text{CRASH}})`$ | Exposure Cap |
| --- | --- | --- | --- |
| `Stage2_Bull` | `BULL` | `(0.70, 0.06, 0.22, 0.02)` | `1.00` |
| `Stage4_Bear` | `BEAR` | `(0.06, 0.68, 0.19, 0.07)` | `0.50` |
| `Stage3_Top` | `RANGE` | `(0.24, 0.22, 0.50, 0.04)` | `0.75` |
| `Stage1_Base` | `RANGE` | `(0.24, 0.20, 0.53, 0.03)` | `0.75` |

- **Protective-exit priority**: Never blocks stops; `Stage4_Bear` caps directional exposure to `0.50`, while `Stage3_Top` / `Stage1_Base` moderate exposure to `0.75`.

## 3. Mathematical Formulation

With $`o_t = O_t / C_0`$, $`c_t = C_t / C_0`$, and contiguous moving average $`\text{MA}_t = \frac{1}{30}\sum_{j=0}^{29} c_{t-j}`$:

```math
r_{\min,t} = \frac{\min(o_t, c_t)}{\text{MA}_t}, \qquad r_{\max,t} = \frac{\max(o_t, c_t)}{\text{MA}_t}, \qquad r_{c,t} = \frac{c_t}{\text{MA}_t}, \tag{1}
```

```math
\text{rising}_t = \mathbf{1}(\text{MA}_t > \text{MA}_{t-1}), \qquad \text{falling}_t = \mathbf{1}(\text{MA}_t < \text{MA}_{t-1}). \tag{2}
```

With band $`b = 0.05`$, the deterministic stage transition is:

```math
\text{Stage}_t = \begin{cases}
\text{Stage2\_Bull} & \text{if } r_{\min,t} > 1 + b \;\land\; \text{rising}_t, \\ 
\text{Stage4\_Bear} & \text{if } r_{\max,t} < 1 - b \;\land\; \text{falling}_t, \\ 
\text{Stage3\_Top} & \text{if } \text{Stage}_{t-1} = \text{Stage2\_Bull} \;\land\; (r_{c,t} < 1 \lor \text{falling}_t), \\ 
\text{Stage1\_Base} & \text{if } \text{Stage}_{t-1} = \text{Stage4\_Bear} \;\land\; (r_{c,t} > 1 \lor \text{rising}_t), \\ 
\text{Stage}_{t-1} & \text{otherwise.}
\end{cases} \tag{3}
```

Confidence is $`\text{clip}\!\big(\vert r_{c,t} - 1\vert / (2b),\; 0.20,\; 1.0\big)`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`o_t, c_t`$ | `o_rel`, `c_rel` | Scale-anchored open and close |
| $`\text{MA}_t`$ | `ma_rel` | 30-bar contiguous simple moving average |
| $`r_{\min,t}, r_{\max,t}`$ | `body_min_ratio`, `body_max_ratio` | Lower and upper candle-body ratios to $`\text{MA}_t`$ |
| $`b`$ | `config.hysteresis_band` | Entry hysteresis band (`0.05`) |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing*
2. Moskowitz, Ooi & Pedersen (2012) — *Time Series Momentum*
3. Hudson & Urquhart (2021) — *The Effectiveness of Technical Trading Rules in Cryptocurrency Markets*
4. Weinstein, S. (1988). *Stan Weinstein's Secrets for Profiting in Bull and Bear Markets*. McGraw-Hill.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026persephone,
  author      = {{Black Candle Research}},
  title       = {Persephone: Weinstein 4-Stage Cycle Hysteresis},
  institution = {Black Candle Research},
  number      = {BCR-WP-085},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/weinstein-4stage-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-084 Pan](./vixfix-panic-blowoff-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-086 Briareus →](../06-research-algorithms-and-rounds/bc-63-campaign-277-studies.md)
