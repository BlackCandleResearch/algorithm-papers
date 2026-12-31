[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Janus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/sma100-hysteresis-v1/)

# BCR-WP-083 · Janus

**Daily SMA100 ±2% Hysteresis Defensive Trend**

*Janus — The Two-Threshold Hysteresis Gate*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-083` |
| **Designation** | **Janus** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 1d canonical (sma_window = 100 bars; also streamed on 4h inside OrthogonalRegimeEnsemble) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Janus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/sma100-hysteresis-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`SMA100HysteresisRegime` implements the proven `simple_trend__trim` defensive macro-trend latch. It monitors the ratio of close price to the 100-bar simple moving average inside a $`\pm 2\%`$ deadband hysteresis channel. Breaking below `0.98 * SMA100` latches `defensive_active = True` and caps directional exposure at `50%` (`exposure_cap = 0.50`); clearing back to `100%` exposure (`exposure_cap = 1.00`) requires an explicit upside breakout above `1.02 * SMA100`. This eliminates whipsaw churn around the SMA boundary while retaining 50% core upside participation during choppy bottoms.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`SMA100HysteresisConfig`)

- `_anchor_close`: First bar close for scale-invariant relative price $`c_t = C_t / C_0`$.
- `_window`: `dequefloat` of contiguous relative closes.
- `_defensive_active`: Persistent boolean latch (initialized `False`).
- **Config defaults**: `sma_window = 100`, `hysteresis_band = 0.02`, `defensive_exposure_cap = 0.50`, `normal_exposure_cap = 1.00`.

### 2.3 Regime Outputs & Protective-Exit Priority

- **Gap / Warmup Honesty**: On `contiguous_prev = False`, clears `_window` and re-seeds with the post-gap close, emitting `RegimeState.UNKNOWN` while **strictly preserving** `_defensive_active` and its `exposure_cap` (`0.50` if previously defensive — never silently clearing an active risk restriction!).
- **Defensive Active (`BEAR`)**: `p = (0.10, 0.66, 0.19, 0.05)`, `exposure_cap = 0.50`, `signal_score = clip(dist/0.15, -1.0, -0.10)`.
- **Normal (`BULL`)**: Outside deadband `p = (0.68, 0.08, 0.22, 0.02)`; inside deadband `p = (0.50, 0.14, 0.34, 0.02)`, `exposure_cap = 1.00`, `signal_score = clip(dist/0.15, 0.10, 1.0)`.
- **Protective-exit priority**: Never delays or blocks protective stops; defensive cap applies monotonically to new/held directional sizing and feeds directly into `MIX-04` capital recycling and Meta-Bot Gate 2.

## 3. Mathematical Formulation

With scale-normalized close $`c_t = C_t / C_0`$ and contiguous 100-bar rolling mean

```math
\text{SMA}_{100,t} = \frac{1}{100} \sum_{j=0}^{99} c_{t-j}, \qquad \rho_t = \frac{c_t}{\max(\text{SMA}_{100,t}, \epsilon)}, \qquad \delta_t = \rho_t - 1, \tag{1}
```

the persistent defensive latch $`D_t \in \{0, 1\}`$ updates via `M121c` quantized inequalities with band $`b = 0.02`$:

```math
D_t = \begin{cases} 1 & \text{if } D_{t-1} = 0 \;\land\; \rho_t < 1 - b, \\ 0 & \text{if } D_{t-1} = 1 \;\land\; \rho_t > 1 + b, \\ D_{t-1} & \text{otherwise (including gap/warmup bars).}\end{cases} \tag{2}
```

The exposure cap and confidence score are:

```math
\text{cap}_t = 0.50\, D_t + 1.00\,(1 - D_t), \qquad \text{conf}_t = \text{clip}\!\left(\frac{|\delta_t|}{3b},\; 0.15,\; 1.0\right), \tag{3}
```

with deadband indicator $`\text{in\_deadband}_t = \mathbf{1}(1 - b \le \rho_t \le 1 + b)`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`c_t`$ | `c_rel` | Anchor-normalized close $`C_t / C_0`$ |
| $`\text{SMA}_{100,t}`$ | `sma_rel` | 100-bar contiguous simple moving average |
| $`\rho_t, \delta_t`$ | `ratio`, `dist` | Close-to-SMA ratio and percentage distance $`\rho_t - 1`$ |
| $`b`$ | `config.hysteresis_band` | Deadband half-width (`0.02` = $`\pm 2\%`$) |
| $`D_t`$ | `self._defensive_active` | Persistent defensive trim latch |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing* (`Journal of Portfolio Management`)
2. Gerritsen et al. (2020) — *Are Simple Technical Trading Rules Profitable in Bitcoin Markets?* (`Finance Research Letters`)
3. Anagnostakis & Mazzonetto (2025) — *On the Number of Crossings and Bouncings of a Diffusion at a Sticky Threshold*
4. Bruder, Dao, Richard & Roncalli (2011) — *Trend Filtering Methods for Momentum Strategies*
5. Faber, M. T. (2007). "A quantitative approach to tactical asset allocation." *The Journal of Wealth Management*, 9(4), 69–79. DOI: `10.3905/jwm.2007.674809`.
6. Moskowitz, T. J., Ooi, Y. H., & Pedersen, L. H. (2012). "Time series momentum." *Journal of Financial Economics*, 104(2), 228–250. DOI: `10.1016/j.jfineco.2011.11.003`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026janus,
  author      = {{Black Candle Research}},
  title       = {Janus: Daily SMA100 ±2% Hysteresis Defensive Trend},
  institution = {Black Candle Research},
  number      = {BCR-WP-083},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/sma100-hysteresis-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-082 Charybdis](./quantile-tail-q05-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-084 Pan →](./vixfix-panic-blowoff-v1.md)
