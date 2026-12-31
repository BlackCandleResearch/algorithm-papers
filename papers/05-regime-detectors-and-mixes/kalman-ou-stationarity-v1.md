[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Halcyon.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/kalman-ou-stationarity-v1/)

# BCR-WP-063 · Halcyon

**Forward-Only Kalman Slope & ADF-Gated OU Stationarity**

*Halcyon — The Stationary Equilibrium Detector*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-063` |
| **Designation** | **Halcyon** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d streaming (ou_ema_len = 200, ou_window = 60, warmup_bars = 35) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 7 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Halcyon.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/kalman-ou-stationarity-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`KalmanOUStationarityRegime` combines two causal state-space filters from Black Candle's Issue `#642` econometric suite:

1. A strictly **forward-only 2D local-linear-trend Kalman filter** (zero Rauch–Tung–Striebel backward smoothing) operating on anchor-normalized log-price $`y_t = \ln(C_t / C_0)`$ to estimate trend level, trend slope, and slope $`z`$-statistic.
2. A rolling **Ornstein–Uhlenbeck (OU) mean-reversion residual** $`u_t = \ln(c_t / \text{EMA}_{200,t})`$ gated by an online **Augmented Dickey–Fuller (ADF) unit-root $`t`$-statistic** (`adf_t < -1.95`). Mean-reversion (`RANGE`) is asserted only when the residual is statistically stationary and directional Kalman slope evidence is weak ($`\vert z_{\text{slope}}\vert \lt 1.75`$).

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`KalmanOUConfig`)

- State vector $`(\hat{\mu}_t, \hat{\beta}_t)`$ (`_level`, `_slope`) and symmetric $`2\times 2`$ covariance $`(P_{00}, P_{01}, P_{11})`$ initialized to $`(10^{-2}, 0, 10^{-4})`$.
- `_ou_ema_rel` (`ou_ema_len = 200`), `_ou_resids` (`deque(maxlen=60)`).
- **Noise & thresholds**: `q_level = 1e-4`, `q_slope = 1e-6`, `obs_var_r = 4e-4`, `ou_window = 60`, `adf_t_threshold = -1.95`, `warmup_bars = 35`.
- On `contiguous_prev = False`: re-anchors Kalman level to $`y_t`$, resets slope to exact-zero$, resets covariance and `_ou_resids`, and emits `UNKNOWN`.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`RANGE` (Stationary OU)**: When `is_stationary` ($`0 \lt \hat{\phi} \lt 0.999 \land t_{\text{ADF}} \lt -1.95`$) and $`\vert z_{\text{slope}}\vert \lt 1.75`$: `p = (0.22, 0.18, 0.57, 0.03)`, `signal_score = -0.35 * tanh(z_ou / 2)`.
- **`BULL`**: $`y_t \gt \hat{\mu}_t \land \hat{\beta}_t \gt 0`$: `p = (0.65, 0.08, 0.25, 0.02)`.
- **`BEAR`**: $`y_t \lt \hat{\mu}_t \land \hat{\beta}_t \lt 0`$: `p = (0.08, 0.63, 0.22, 0.07)`.
- **Ambiguous `RANGE`**: `p = (0.28, 0.24, 0.45, 0.03)`.
- Flags: `ou_stationary`, `ou_mean_rev_entry` (`is_stationary and z_ou < -1.0`), `ou_overextended_block` (`z_ou > 2.0`).
- **Protective-exit priority**: Pure diagnostic/permission signal; never delays protective exits.

## 3. Mathematical Formulation

Let $`y_t = \ln(C_t / C_0)`$ (100% invariant to quote-currency scaling).

### 3.1 Forward Local-Linear-Trend Kalman Filter

State transition $`x_t = \begin{pmatrix}\mu_t \\ \beta_t\end{pmatrix} = \begin{pmatrix}1 & 1 \\ 0 & 1\end{pmatrix} x_{t-1} + \eta_t`$, $`\eta_t \sim \mathcal{N}(0, \text{diag}(q_\mu, q_\beta))`$, observation $`y_t = \mu_t + \varepsilon_t`$, $`\varepsilon_t \sim \mathcal{N}(0, R)`$:

```math
\hat{\mu}_{t|t-1} = \hat{\mu}_{t-1} + \hat{\beta}_{t-1}, \qquad \hat{\beta}_{t|t-1} = \hat{\beta}_{t-1}, \tag{1}
```

```math
Q_{00} = P_{00} + 2P_{01} + P_{11} + q_\mu, \qquad Q_{01} = P_{01} + P_{11}, \qquad Q_{11} = P_{11} + q_\beta, \tag{2}
```

```math
e_t = y_t - \hat{\mu}_{t|t-1}, \qquad S_t = Q_{00} + R, \qquad K_0 = \frac{Q_{00}}{S_t}, \qquad K_1 = \frac{Q_{01}}{S_t}, \tag{3}
```

```math
\hat{\mu}_t = \hat{\mu}_{t|t-1} + K_0 e_t, \qquad \hat{\beta}_t = \hat{\beta}_{t|t-1} + K_1 e_t, \tag{4}
```

```math
P_{00}' = (1 - K_0) Q_{00}, \qquad P_{01}' = (1 - K_0) Q_{01}, \qquad P_{11}' = Q_{11} - K_1 Q_{01}, \qquad z_{\text{slope},t} = \frac{\hat{\beta}_t}{\sqrt{P_{11}'}}. \tag{5}
```

### 3.2 ADF-Gated Discrete Ornstein–Uhlenbeck Residual

With $`u_t = \ln(c_t / \text{EMA}_{200,t})`$ over rolling window $`W = \min(n, 60)`$:

```math
z_{\text{OU},t} = \frac{u_t - \bar{u}_W}{\hat{\sigma}_{u,W}}, \qquad \Delta u_k = \alpha + \gamma u_{k-1} + \xi_k \quad (k = 1,\dots,m), \tag{6}
```

```math
\hat{\gamma} = \frac{\sum (u_{k-1} - \bar{u}_{\text{lag}})(\Delta u_k - \overline{\Delta u})}{\sum (u_{k-1} - \bar{u}_{\text{lag}})^2}, \qquad t_{\text{ADF}} = \frac{\hat{\gamma}}{\text{SE}(\hat{\gamma})}, \qquad \hat{\phi} = 1 + \hat{\gamma}, \qquad \tau_{1/2} = -\frac{\ln 2}{\ln \hat{\phi}}. \tag{7}
```

Stationarity holds iff $`0 \lt \hat{\phi} \lt 0.999`$ and $`t_{\text{ADF}} \lt -1.95`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`y_t`$ | `y` | Scale-anchored log price $`\ln(C_t / C_0)`$ |
| $`\hat{\mu}_t, \hat{\beta}_t`$ | `_level`, `_slope` | Forward-filtered Kalman level and drift slope |
| $`q_\mu, q_\beta, R`$ | `q_level`, `q_slope`, `obs_var_r` | Process and observation noise variances |
| $`z_{\text{slope},t}`$ | `slope_z` | Kalman slope significance statistic |
| $`u_t, z_{\text{OU},t}`$ | `u_t`, `z_ou` | Log-EMA200 residual and rolling OU $`z`$-score |
| $`t_{\text{ADF}}, \tau_{1/2}`$ | `adf_t`, `half_life` | OLS Dickey–Fuller $`t`$-stat and OU mean-reversion half-life |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Leung & Li (2015) — *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit* (`International Journal of Theoretical and Applied Finance`)
2. Greenberg, Yannay & Mannor (2023) — *Optimization or Architecture: How to Hack Kalman Filtering*
3. Engle & Granger (1987) — *Co-Integration and Error Correction: Representation, Estimation, and Testing* (`Econometrica`, DOI: `10.2307/1913236`)
4. Kim, Koh, Boyd & Gorinevsky (2009) — *$`\ell_1`$ Trend Filtering* (`SIAM Review`, DOI: `10.1137/070690274`)
5. Kalman, R. E. (1960). "A new approach to linear filtering and prediction problems." *Journal of Basic Engineering*, 82(1), 35–45. DOI: `10.1115/1.3662552`.
6. Dickey, D. A., & Fuller, W. A. (1979). "Distribution of the estimators for autoregressive time series with a unit root." *JASA*, 74(366a), 427–431. DOI: `10.1080/01621459.1979.10482531`.
7. Uhlenbeck, G. E., & Ornstein, L. S. (1930). "On the theory of the Brownian motion." *Physical Review*, 36(5), 823–841.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026halcyon,
  author      = {{Black Candle Research}},
  title       = {Halcyon: Forward-Only Kalman Slope \& ADF-Gated OU Stationarity},
  institution = {Black Candle Research},
  number      = {BCR-WP-063},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/kalman-ou-stationarity-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-062 Nemesis](./h-disc-c3-range-semivol-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-064 Dike →](./law1-normative-v1.md)
