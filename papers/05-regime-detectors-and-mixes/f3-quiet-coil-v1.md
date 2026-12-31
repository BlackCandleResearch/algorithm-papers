[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Python.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/f3-quiet-coil-v1/)

# BCR-WP-057 · Python

**Discovery v2 F3-01..04 Quiet-Compression Coil-to-Expansion**

*Python — The Coiled Pre-Launch Compression Watcher*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-057` |
| **Designation** | **Python** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h default (ATR14/60, BBW20, arm_lookback_bars = 8, breakout_window = 20) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Python.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/f3-quiet-coil-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`F3QuietCoilRegime` (Discovery v2 Family 3, arms `F3-01..04`) detects **quiet volatility compression coils** — bars where short-horizon Wilder ATR drops below 80% of slow ATR (`ATR14 / ATR60 < 0.80`) simultaneously with Bollinger Band Width below its strictly prior 40th percentile (`BBW20 < Q40`). Arming a coil over the prior 8 bars primes a high-convexity upside breakout (`coil_breakout_launch`) when close breaks above the prior 20-bar high.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `high`, `low`, `close`, `volume`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`F3QuietCoilConfig`)

- SMA-seeded recursive Wilder `_atr_fast` (`14`) and `_atr_slow` (`60`), `_closes_rel`, `_highs_rel` (`maxlen=21`), `_vols_rel` (`maxlen=20`), `_prior_bbw` (`maxlen=120`), `_coil_flags` (`maxlen=9`).
- **Defaults**: `atr_fast = 14`, `atr_slow = 60`, `bb_window = 20`, `bbw_quantile_window = 120`, `min_prior_bbw = 25`, `cr_threshold = 0.80`, `bbw_quantile = 0.40`, `arm_lookback_bars = 8`, `breakout_window = 20`, `vol_surge_mult = 1.35`.
- Gap (`contiguous_prev = False`) resets Wilder seeds, ATRs, price/volume windows, and coil flags.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`BULL` (Coil Launch)**: `coil_armed and upper_breakout` $`\Rightarrow`$ `p = (0.74, 0.05, 0.19, 0.02)`, `signal_score = 0.85`.
- **`RANGE` (Coiled / Armed)**: `coil_now or coil_armed` $`\Rightarrow`$ `p = (0.28, 0.14, 0.56, 0.02)`, `signal_score = 0.10`.
- **`RANGE` (Neutral)**: Otherwise $`\Rightarrow`$ `p = (0.30, 0.24, 0.42, 0.04)`, `signal_score = 0.0`.
- Explicitly names volume surge diagnostic flag `volume_proxy_not_orderbook` (honoring Law I separation of OHLCV volume from L2 order-book liquidity).
- **Protective-exit priority**: Entry convexity trigger; never delays stops.

## 3. Mathematical Formulation

With SMA-seeded recursive Wilder $`\text{ATR}_{14,t}`$ and $`\text{ATR}_{60,t}`$ on relative true range:

```math
\text{CR}_t = \frac{\text{ATR}_{14,t}}{\max(\text{ATR}_{60,t}, \epsilon\max(c_t,1))}, \qquad \text{BBW}_{20,t} = \frac{4\,\hat{\sigma}_{20}(c_t)}{\text{SMA}_{20}(c_t)}, \tag{1}
```

```math
\text{coil\_now}_t = \mathbf{1}\!\left(\text{CR}_t < 0.80 \;\land\; \text{BBW}_{20,t} < Q_{0.40}^{\text{Type-7}}(\text{BBW}_{20,\,t-120:t-1})\right), \tag{2}
```

```math
\text{coil\_armed}_t = \bigvee_{k=1}^{8} \text{coil\_now}_{t-k}, \qquad \text{launch}_t = \text{coil\_armed}_t \;\land\; \mathbf{1}\!\left(c_t > \max_{k=1,\dots,20} h_{t-k}\right). \tag{3}
```

Confidence is $`\text{clip}(\vert 1 - \text{CR}_t\vert , 0.20, 1.0)`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`\text{CR}_t`$ | `cr` | Volatility compression ratio $`\text{ATR}_{14}/\text{ATR}_{60}`$ |
| $`\text{BBW}_{20,t}`$ | `bbw_20` | 20-bar normalized $`4\sigma`$ Bollinger Band Width |
| $`\text{coil\_armed}_t`$ | `coil_armed` | True if any of the prior 8 bars was in quiet compression |
| $`\text{launch}_t`$ | `coil_breakout_launch` | Armed coil breaking above prior 20-bar high |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Moreira & Muir (2017) — *Volatility-Managed Portfolios*
2. Bicki & Akdogan (2026) — *How Market Volatility Responds to a Preceding Price Trend* (`arXiv:2611.04533`)
3. Bollinger, J. (2001). *Bollinger on Bollinger Bands*. McGraw-Hill.
4. Crabel, T. (1990). *Day Trading with Short Term Price Patterns and Opening Range Breakout*. Traders Press (NR7 / volatility contraction breakout).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026python,
  author      = {{Black Candle Research}},
  title       = {Python: Discovery v2 F3-01..04 Quiet-Compression Coil-to-Expansion},
  institution = {Black Candle Research},
  number      = {BCR-WP-057},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/f3-quiet-coil-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-056 Scylla](./f2-skew-vov-tail-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-058 Phobos →](./f4-dual-speed-stress-v1.md)
