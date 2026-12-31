[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Arachne.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/scanner-btc-pattern-studies/)

# BCR-WP-141 · Arachne

**Scanner-BTC Pattern Studies & 16-Hour BTC Fibonacci Research Mission**

*Arachne — The Pattern-Weaving Chart Study*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-141` |
| **Designation** | **Arachne** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Scanner-BTC: 4-hour UTC completed Kraken bars + completed daily EMA200 gate + 1-minute execution (80 bp paper fee, 2+2 bp spread/slippage); 16h Fib Mission: 4-hour & daily decision clocks with 1-hour and 1-minute execution + k=3 right-confirmed pivots & 365d/1,460d trailing ranges |
| **Universe** | Kraken spot BTC/USD |
| **Formal Equations** | 7 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Arachne.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/scanner-btc-pattern-studies/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

This folder archives two complementary Black Candle pattern-recognition and classical technical-structure investigations on Kraken BTC/USD spot:

1. **Scanner-BTC Patterns & Indicators Study (`scanner-btc-20261215`):** Tested whether overlays from Black Candle's 20-family market scanner — **cup-and-handle** (prior forming cup before 20/10 breakout, standalone confirmed rim, cup structural exit), **failed-breakout & bearish vetoes**, **Wyckoff phases**, **double bottoms**, **bull flags/pennants**, **inverse head-and-shoulders**, **MACD**, and **break-and-retest** — genuinely improve the BTC breakout bot after Kraken spot costs, or whether apparent gains are merely turnover reduction. The study also uncovered and quantified the **Dec 6 legacy stopped buy-and-hold benchmark bug** (`+1,052.45%` legacy stopped vs `+2,277.14%` genuine passive).
2. **16-Hour BTC/USD Fibonacci & Kronos Distribution Mission (`BTC-16H-RESEARCH-`):** Tested **48 causal Fibonacci retracement/extension policies** (`0.382/0.618` retracements, `1.0/1.618` extensions) directly paired against **48 matched generic-level controls** (`0.40/0.60` retracements, `1.0/1.60` extensions), alongside `24` existing strategy comparators, `24` entry-sizing overlays (`144` fixed policies total), and corrected 24-hour Kronos CRPS/Brier & 10/20/30-path seed-stability audits.

**Strict Holdout Seal:** Scanner-BTC strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `deployment_authority = false`).

## 2. Algorithm Specification

### 2.1 Scanner-BTC Primary Arms (`A–F`) & Pattern Use Cases

- **Anchor Bot & Controls:**
- `A`: `20/10` 4h breakout ($`C_t \gt \max_{1\le i\le 20} H_{t-i}`$, exit $`C_t \lt \min_{1\le i\le 10} L_{t-i}`$) with fixed `2 × ATR14` protective stop;
- `B`: `A` gated by prior **forming cup-and-handle**;
- `C`: `A` gated by completed daily `EMA200` ($`C_{\text{daily}} \gt \text{EMA}_{200}`$);
- `D`: `C` gated by prior **forming cup-and-handle**;
- `E`: Standalone **first confirmed cup rim** breakout;
- `F`: Simple buffered `120`-bar high `+ 0.25%` control (same native exit & stop).
- **Additional Tested Overlays:** Lost-breakout-level early exit (close below frozen $`R_j`$ within 6 bars), cup structural floor exit, mechanical & scanner swing-level retests, bearish/failed-breakout vetoes, Wyckoff (phase B onward), double bottoms, bull flags (`1` annual trade), pennants (`3` trades), inverse H&S (`22` trades), MACD, and incremental 24h Ridge forecast blocks (`simple`, `geometry`, `volume`, `momentum`, `scanner`, `all`).
- **ATR14 Convention Audit:** Documented three distinct `ATR14` formulas across the ecosystem: (i) bot Wilder average seeded by 14 bars, (ii) research ledger arithmetic 14-bar mean TR (`ROUND_HALF_UP` to `exact-zero.10`), and (iii) scanner recursive EMA with weight $`1/14`$ ($`A_t`$).

### 2.2 16-Hour BTC Causal Fibonacci Matrix (`48` Fib vs `48` Matched Generic Controls)

- **Factorial Grid (`2 × 3 × 2 × 2 × 2 = 48` Fibonacci policies):**
- *Decision clock:* `4h` or `1d` (`2`);
- *Causal anchor:* `k = 3` right-confirmed swing pivots (available strictly on 3rd right-hand bar close, 30d setup expiry), trailing `365`-day daily range, or trailing `1,460`-day daily range (`3`);
- *Retracement depth $`r`$:* `0.382` or `0.618` vs matched generic `0.40` or `0.60` (`2`);
- *Extension target $`e`$:* `1.0` or `1.618` vs matched generic `1.0` or `1.60` (`2`);
- *Daily EMA200 gate:* `off` or `on` (`2`).
- **Causal Trading Semantics:** Enter long strictly after a close $`\le R`$ followed by a reclaim close $`\gt R`$ on the same immutable `(L, H)` anchor ID (one attempt per anchor; close $`\lt L`$ invalidates); interval-matched `2 × ATR14` stop; completed-close exit at target $`T`$ or 90-day holding-time trigger.

## 3. Mathematical Formulation

### 3.1 Scanner-BTC Breakout Geometry, Ridge Forecast & Follow-Up Scores (`F1–F3`)

Using completed 4h bars $`(O_t, H_t, L_t, C_t, V_t)`$, channel bounds $`R_t = \max_{1\le i\le 20} H_{t-i}`$, $`S_t = \min_{1\le i\le 10} L_{t-i}`$, and scanner exponential ATR14 $`A_t`$:

```math
\text{Strength}_t = \frac{C_t - R_t}{A_t}, \qquad \text{SupportDist}_t = \frac{C_t - S_t}{A_t}, \qquad \text{CloseLoc}_t = \frac{C_t - L_t}{H_t - L_t}. \tag{1}
```

**Incremental 24h Ridge Forecast Test (`Y_{t,6} = C_{t+6}/C_t - 1`, penalty $`\lambda = 10`$):**

```math
\min_{\alpha, \beta} \sum_{i \in \text{train}} \left(Y_{i,6} - \alpha - Z_i^\top \beta\right)^2 + 10\|\beta\|_2^2, \qquad \text{RelMSEGain} = 1 - \frac{\text{MSE}_{\text{aug}}}{\text{MSE}_{\text{simple}}}. \tag{2}
```

**Registered Follow-Up Mathematical Proposals (`F1–F3`, `docs/math.md`):**

1. **`F1` (Cup Rounded-Recovery Curvature vs V-Shape):** For confirmed bullish cup with left rim $`l`$, bottom $`b`$, right rim $`r`$, $`P = \max(H_l, H_r)`$, $`D = P - L_b \gt 0`$, $`u_i = (i-l)/(r-l)`$, $`y_i = (C_i - P)/D`$, and quadratic vs piecewise-linear RMS residuals $`(e_Q, e_V)`$:

```math
s = 1 - |2u_b - 1|, \qquad h = \frac{P - \min_{r < i \le t} L_i}{D}, \qquad F_1 = s\,(1 - h)\,\frac{e_V - e_Q}{e_V + e_Q}. \tag{3}
```

1. **`F2` (Shallow Fast Reclaim Decay):** On first bar $`t`$ within $`k = t - j \le 6`$ bars of breakout $`j`$ with $`L_t \le R_j + 0.25 a_j`$, $`C_t \ge R_j`$, and no intervening close $`\lt R_j - 0.5 a_j`$ ($`a_j = A_{j-1}`$):

```math
F_2 = \exp\!\left(-\frac{k}{3}\right)\left[\frac{C_t - R_j}{a_j} - \frac{\max\!\big(0,\; R_j - \min_{j < i \le t} L_i\big)}{a_j}\right]. \tag{4}
```

1. **`F3` (High-Volume Breakout-Failure Exit Score):** On first post-fill close $`C_t \lt R_j`$ within 6 bars with relative volume $`q_t = V_t / \overline{V}_{t-24:t-1}`$ and upper-wick share $`w_t = (H_t - C_t)/(H_t - L_t)`$:

```math
F_3 = \max(0,\, \ln q_t)\cdot w_t \cdot \frac{R_j - C_t}{a_j}. \tag{5}
```

### 3.2 Causal Fibonacci Retracement & Extension Levels (`BTC-16H-RESEARCH-`)

For a confirmed causal upward impulse from anchor low $`L`$ to later anchor high $`H \gt L`$:

```math
R_{\text{Fib}} = H - r\,(H - L) \quad (r \in \{0.382, 0.618\} \text{ vs } \{0.40, 0.60\}), \tag{6}
```

```math
T_{\text{Fib}} = L + e\,(H - L) \quad (e \in \{1.0, 1.618\} \text{ vs } \{1.0, 1.60\}). \tag{7}
```

## 4. Symbol Glossary

| Symbol |
| --- |
| $`R_t, S_t, A_t`$ |
| $`e_Q, e_V, s, h`$ |
| $`F_1, F_2, F_3`$ |
| $`L, H, R_{\text{Fib}}, T_{\text{Fib}}`$ |

## 5. Governance & Research Firewall

- **Status:** NO CANDIDATE QUALIFIED (Tier D / Tier X Insufficient Evidence) — Scanner-BTC cup-and-handle missed all 3 top winners (adj_p = 1.0, 43.15% > 40% DD), failed-breakout exit cut linked return +76.20% -> +14.28%, retest portfolio lost -90.48%, and 48 causal Fibonacci policies did not outperform 48 matched generic-level controls (0.40/0.60/1.60).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Hudson, R., & Urquhart, A. (2021).** *Technical Trading and Cryptocurrencies.* *Annals of Operations Research*, 297.
2. **Sullivan, R., Timmermann, A., & White, H. (1999).** *Data-Snooping, Technical Trading Rule Performance, and the Bootstrap.* *Journal of Finance*, 54(5), 1647–1691.
3. **Tukmirzaev, K. M. (2026).** *Development of an Adaptive Fibonacci Structural Analysis Model.* DOI `10.5281/zenodo.20919601`.
4. **Brock, W., Lakonishok, J., & LeBaron, B. (1992).** *Simple Technical Trading Rules and the Stochastic Properties of Stock Returns.*
5. **Rink, K. (2023).** *The Predictive Ability of Technical Trading Rules.*
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.*
7. **Gneiting, T., Balabdaoui, F., & Raftery, A. E. (2007).** *Probabilistic Forecasts, Calibration and Sharpness* (CRPS & Brier scoring for Kronos audit).
8. **Lo, A. W., Mamaysky, H., & Wang, J. (2000).** *Foundations of Technical Analysis: Computational Algorithms, Statistical Inference, and Empirical Implementation.* *Journal of Finance*, 55(4), 1705–1765. NBER WP 7613, DOI `10.1111/0022-1082.00265`.
9. **Liu, Y., & Tsyvinski, A. (2021).** *Risks and Returns of Cryptocurrency.* *Review of Financial Studies*, 34(6), 2689–2727. DOI `10.1093/rfs/hhaa113`.
10. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* *JASA*, 89(428), 1303–1313. DOI `10.1080/01621459.1994.10476870`.
11. **O'Neil, W. J. (1988).** *How to Make Money in Stocks.* McGraw-Hill (Cup-and-handle morphology).
12. **Wyckoff, R. D. (1931).** *The Richard D. Wyckoff Method of Trading and Investing in Stocks.* Wyckoff Associates (Accumulation/Distribution phases).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026arachne,
  author      = {{Black Candle Research}},
  title       = {Arachne: Scanner-BTC Pattern Studies \& 16-Hour BTC Fibonacci Research Mission},
  institution = {Black Candle Research},
  number      = {BCR-WP-141},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/scanner-btc-pattern-studies/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-140 Melampus](./round9-z6-rough-vol-hurst-and-adaptive-conformal-tail.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-142 Alcyoneus →](./holdout-unseal-2025-2026-single-shot-oos-evaluation.md)
