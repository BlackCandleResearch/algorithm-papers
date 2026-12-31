[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Argus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/00-orthogonal-regime-ensemble/)

# BCR-WP-052 · Argus

**Orthogonal Regime Ensemble (M58 + WS5 + M19 + M121c + Kleene TriBool)**

*Argus — The Hundred-Eyed Orthogonal Regime Ensemble*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-052` |
| **Designation** | **Argus** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | Multi-clock streaming (4h primary operational clock; timeframe-invariant standardized internals) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 12 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Argus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/00-orthogonal-regime-ensemble/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`OrthogonalRegimeEnsemble` is the master causal market-regime inference engine of the Black Candle Personal Bot . Rather than naively averaging collinear moving averages or technical indicators, it partitions 24 live causal sub-detectors (23 streaming regime detectors plus the Phase 2 `CausalRegimeModulator`) and real-time L2 order-book state into **7 orthogonal sensor channels** (`C1_MACRO` through `C7_L2_LIQUIDITY`), fuses them in log-odds space via the **Black Candle `M58` calibrator**, projects the resulting 4-state posterior onto an **exact IEEE-754 dyadic simplex** ($`\text{denom} = 2^{30}`$), verifies regime-switch economic clearance against an 81-node **Tauchen AR(1) `WS5` discrete clipped-wedge Bellman fixed point**, and enforces anti-churn state persistence via the **Black Candle `M19` 3-bar idempotent hysteresis gate** with 1-bar emergency `CRASH` and `M106` retained-shock bypass.

The output is an immutable `RegimePosterior` containing exact bit-conserving probabilities $`(p_{\text{BULL}}, p_{\text{BEAR}}, p_{\text{RANGE}}, p_{\text{CRASH}})`$, normalized Shannon entropy, `M106` retained vs. isolated shock probabilities, `M18` spell-age excess hazard, Kleene 3-valued L2 liquidity state, and continuous Law V execution/sizing/trailing-stop multipliers (`RegimeMultipliers`).

## 2. Algorithm Specification

### 2.1 Inputs

- **Required per-bar input**: Strictly completed `RegimeBar` (`close_ts`, `open`, `high`, `low`, `close`, `volume`, `trades`, `contiguous_prev`). Uncommitted bars with `provisional=True` raise `ValueError`.
- **Optional real-time / auxiliary inputs** (sanitized fail-closed via `finite_or_none`):
- `l2_spread_bps`: Live L2 bid-ask spread in basis points (absent $`\Rightarrow`$ `L2LiquidityState.UNKNOWN`).
- `l2_depth`: Live L2 order-book depth (absent $`\Rightarrow`$ `TriBool.UNKNOWN`).
- `book_walk_bps`: Marginal L2 book-walk slippage in bps (`+inf` triggers `L2LiquidityState.EXHAUSTED`).
- `r_1h`: Intra-4h 1-hour log-return for `OwnBTCCrashHazard4h1h`.
- `sub_hour_drop_frac`: Sub-hour peak-to-close drawdown fraction for `LawIClassifier`.

### 2.2 Seven Orthogonal Sensor Channels & Weights

| Channel | Channel Weight $`W_c`$ | Constituent Detectors (Holm-Bonferroni OOS Weight $`w_d`$) |
| --- | --- | --- |
| `C1_MACRO` | `1.15` | `ema200_context_v1` (`1.65`), `sma100_hysteresis_v1` (`1.65`), `weinstein_4stage_v1` (`1.50`), `law1_normative_v1` (`1.25`), `kalman_ou_stationarity_v1` (`1.20`), `f603_vol_skew_v1` (`1.10`) |
| `C2_EFFICIENCY` | `1.10` | `lo_mackinlay_vr_v1` (`1.60`), `h_disc_c3_range_semivol_v1` (`1.55`), `f104_multiscale_er_v1` (`1.45`), `ehlers_vhf_v1` (`1.35`), `m2_passage_contestation_v1` (`1.25`) |
| `C3_PHASE_GEOMETRY` | `0.45` | `m1_ordered_integrals_v1` (`0.90`), `m111_chord_orientation_v1` (`0.65`), `m60_complex_4state_phase_v1` (`0.45`) |
| `C4_LATENT_BOCPD` | `0.70` | `m106_retained_shock_bocpd_v1` (`1.60`), `m18_hsmm_spell_hazard_v1` (`0.65`), `forward_gaussian_hmm_2d_v1` (`0.55`) |
| `C5_CRASH_HAZARD` | `0.75` | `vixfix_panic_blowoff_v1` (`1.15`), `own_btc_crash_hazard_v1` (`1.00`), `causal_regime_modulator_m3_v1` (`0.95`) |
| `C6_VOL_CONVEXITY` | `0.55` | `f4_dual_speed_stress_v1` (`0.90`), `f3_quiet_coil_v1` (`0.85`), `f2_skew_vov_tail_v1` (`0.80`), `quantile_tail_q05_v1` (`0.70`) |
| `C7_L2_LIQUIDITY` | Gate | Live L2 spread / depth / book-walk (`NORMAL`, `THIN_PASSIVE`, `EXHAUSTED`, or strictly `UNKNOWN` if absent) |

*(Note: `f5_cross_asset_breadth_v1` (`1.45`) and `m6_cross_market_lead_lag_v1` require cross-asset inputs and are invoked by `RegimeArchetypeRouter` alongside the single-asset ensemble.)*

### 2.3 Key State Variables & Config Defaults (`EnsembleConfig`)

- **Prior**: $`\pi_0 = (0.42, 0.25, 0.30, 0.03)`$ for `(BULL, BEAR, RANGE, CRASH)`.
- **Switching costs**: `fee_buy_rate = 0.0025`, `fee_sell_rate = 0.0025`, `impact_bps_per_side = 2.0`.
- **Bellman grid**: 81-node Tauchen AR(1) (`mean_z = 0.0002`, `phi = 0.90`, `sigma_eps = 0.0020`, `bellman_horizon_bars = 36.0` $`\Rightarrow \beta = 1 - 1/36`$).
- **M19 Hysteresis**: `confirm_bars = 3`, `min_dwell_bars = 5`, `strong_entry_prob = 0.42`, `weak_hold_prob = 0.30`, `crash_bypass_prob = 0.45`, `retained_cp_fast_track_prob = 0.45`.
- **L2 Liquidity thresholds**: `l2_thin_spread_bps = 15.0`, `l2_exhausted_walk_bps = 45.0`; `max_crash_channel_llr = 1.45` caps single-channel crash log-likelihood dominance.
- **Warmup requirement**: `ensemble_known = TriBool.TRUE` iff at least 2 orthogonal channels report `TriBool.TRUE`.
- **Full checkpointing**: `to_checkpoint_dict` / `from_checkpoint_dict` round-trips every sub-detector, `CausalRegimeModulator`, and `M19IdempotentHysteresis` bit-for-bit.

### 2.4 Regime Outputs & Protective-Exit Priority

- Outputs `RegimePosterior` (`p_bull`, `p_bear`, `p_range`, `p_crash`, `dominant_regime`, `entropy_norm`, `retained_cp_prob`, `isolated_spike_prob`, `spell_age_excess_hazard`, `vr_persistence`, `p_stress`, `l2_liquidity_state`, `law1_low_liquidity`, `active_flags`, `multipliers`, `active_channels`).
- **Protective-exit priority**:
- `CRASH` bypasses the 3-bar confirmation and 5-bar dwell gates in **1 bar** whenever $`p_{\text{CRASH}} \ge 0.45`$.
- `UNKNOWN` bars never clear existing `dominant_regime` restrictions; they reset challenger streaks and preserve defensive caps.
- Downstream routing (`RegimeArchetypeRouter.authorize_protective_exit`) unconditionally returns `ContextPermission.ALLOW` with `0ms` market execution regardless of regime or L2 state.

## 3. Mathematical Formulation

### 3.1 Kleene Strong 3-Valued Logic (`TriBool`)

Every detector validity flag and L2 liquidity predicate takes values in $`\mathbb{K}_3 = \{\text{TRUE}, \text{FALSE}, \text{UNKNOWN}\}`$ with Kleene connectives:

```math
a \lor b = \begin{cases}\text{TRUE} & \text{if } a=\text{TRUE} \text{ or } b=\text{TRUE},\\ \text{FALSE} & \text{if } a=\text{FALSE} \text{ and } b=\text{FALSE},\\ \text{UNKNOWN} & \text{otherwise},\end{cases} \qquad a \land b = \begin{cases}\text{FALSE} & \text{if } a=\text{FALSE} \text{ or } b=\text{FALSE},\\ \text{TRUE} & \text{if } a=\text{TRUE} \text{ and } b=\text{TRUE},\\ \text{UNKNOWN} & \text{otherwise},\end{cases} \tag{1}
```

and $`\neg \text{UNKNOWN} = \text{UNKNOWN}`$. Absence of L2 order-book telemetry strictly remains `UNKNOWN` and is never substituted by OHLCV volume proxies.

### 3.2 `M121c` Integer Quantization & Exact Dyadic Simplex Projection

To eliminate IEEE-754 binary64 accumulation tie-flips under unit rescaling (Black Candle M121b $`\to`$ M121c), dimensionless comparisons quantize to scaled integers with $`S = 10^9`$:

```math
Q_S(x) = \left\lfloor S \cdot x + \tfrac{1}{2} \right\rfloor \in \mathbb{Z}. \tag{2}
```

Deterministic `m121c_argmax` orders candidates by $`(Q_S(s_k), -\text{prio}_k)`$ with safety-first priority $`\text{CRASH}(0) \succ \text{BEAR}(1) \succ \text{RANGE}(2) \succ \text{BULL}(3) \succ \text{UNKNOWN}(4)`$.

Any non-negative unnormalized 4-vector $`r = (r_0, r_1, r_2, r_3)`$ is projected onto the exact dyadic simplex using Hamilton largest-remainder allocation over $`D = 2^{30} \lt 2^{53}`$:

```math
s_k = D \cdot \frac{r_k}{\sum_{j=0}^{3} r_j}, \qquad n_k = \lfloor s_k \rfloor, \qquad R = D - \sum_{k=0}^{3} n_k. \tag{3}
```

The $`R`$ remainder ticks are assigned to the top-$`R`$ indices sorted descending by $`(Q_S(s_k - n_k), -\text{prio}_k)`$, yielding

```math
p_k = \frac{n_k^*}{2^{30}}, \qquad \sum_{k=0}^{3} p_k = 1.0 \quad \text{(bit-exact in IEEE-754 binary64)}. \tag{4}
```

### 3.3 Black Candle `M58` Multi-Channel Log-Odds Fusion & Calibration

Let $`\pi_0 = (\pi_{0,0}, \pi_{0,1}, \pi_{0,2}, \pi_{0,3})`$ be the normalized prior and $`\ell_{0,k} = \ln \pi_{0,k}`$. For each active channel $`c`$ containing valid detectors $`\mathcal{V}_c = \{d \in c : \text{is\_known}_d = \text{TRUE}\}`$:

```math
\tilde{w}_d = \max(0.05, \text{conf}_d) \cdot w_d^{\text{OOS}}, \qquad \alpha_d = \frac{\tilde{w}_d}{\sum_{j \in \mathcal{V}_c} \tilde{w}_j}, \tag{5}
```

```math
\Delta_{c,k} = \sum_{d \in \mathcal{V}_c} \alpha_d \Big(\ln \max(10^{-5}, p_{d,k}) - \ell_{0,k}\Big), \qquad \Delta_{c,\text{CRASH}} \leftarrow \min(\Delta_{c,\text{CRASH}}, 1.45). \tag{6}
```

With mean channel confidence $`\bar{c}_c = \min\!\big(1, \frac{1}{\vert \mathcal{V}_c\vert }\sum_{d \in \mathcal{V}_c}\max(0.05,\text{conf}_d)\big)`$ and effective weight $`W_c^{\text{eff}} = W_c (0.45 + 0.55\,\bar{c}_c)`$, the fused log-posterior is:

```math
\ell_k = \ell_{0,k} + \sum_{c:\,\mathcal{V}_c \neq \emptyset} W_c^{\text{eff}} \, \Delta_{c,k}, \qquad p_k^{\text{raw}} = \frac{\exp(\ell_k - \text{LSE}(\ell))}{\sum_j \exp(\ell_j - \text{LSE}(\ell))}, \tag{7}
```

projected via `project_to_exact_simplex_m121c` to $`(p_{\text{BULL}}, p_{\text{BEAR}}, p_{\text{RANGE}}, p_{\text{CRASH}})`$. Empty channels ($`\mathcal{V}_c = \emptyset`$) contribute $`\Delta_{c,k} = 0`$, shrinking smoothly toward $`\pi_0`$.

Unbiased `M58` binary-to-linear expected drift removes base-rate $`p \neq 0.5`$ distortion:

```math
m(P_t; \mu, d, p) = \mu + d \cdot \frac{P_t - p}{2p(1-p)}, \tag{8}
```

```math
g_t = m(p_{\text{BULL}}; 0.0003, 0.0055, \pi_{0,\text{BULL}}) + m(p_{\text{BEAR}} + p_{\text{CRASH}}; 0.0, -0.0070, \pi_{0,\text{BEAR}}+\pi_{0,\text{CRASH}}). \tag{9}
```

### 3.4 `WS5` Discrete Clipped-Wedge Bellman Switching Gate

With round-trip log switching cost $`\kappa_{\text{rt}} = -\ln(1 - f_{\text{buy}} - \iota) - \ln(1 - f_{\text{sell}} - \iota)`$ and 81-state Tauchen AR(1) Markov chain $`(G, P)`$ ($`\phi = 0.90`$, $`\beta = 1 - 1/36`$), the Bellman fixed-point switching score $`S(g_t)`$ is interpolated linearly on $`G`$:

- Switching **into** `BULL` from `{BEAR, CRASH, RANGE}` requires $`S(g_t) \gt \kappa_{\text{rt}}`$ (or $`p_{\text{BULL}} \ge 0.52`$).
- Switching **out of** `BULL` into `{BEAR, RANGE}` requires $`S(g_t) \lt 0`$ (or $`p_{\text{BEAR}} + p_{\text{CRASH}} \ge 0.48`$).

### 3.5 Black Candle `M19` Idempotent Dual-Predicate & 3-Bar Hysteresis

For binary predicates $`(b_t, h_t)`$ with $`b_t \Rightarrow h_t`$ (`weak_hold_prob <= strong_entry_prob`):

```math
q_t = F(q_{t-1}, b_t, h_t) = (1 - q_{t-1})(b_t \land h_t) + q_{t-1}(b_t \lor h_t), \qquad F(F(q, b, h), b, h) \equiv F(q, b, h). \tag{10}
```

Across the 4 regimes:

1. If $`p_{\text{CRASH}} \ge 0.45`$, immediately transition to `CRASH` (1-bar emergency bypass).
2. Otherwise, let $`w_t = \arg\max_k^{\text{M121c}} p_k`$. A challenger $`w_t \neq r_{t-1}`$ increments `challenger_streak` only if it clears the hold margin ($`p_{w_t} \gt p_{r_{t-1}} + 0.08`$ or incumbent fails `weak_hold_prob`) and strong-entry predicate ($`p_{w_t} \ge 0.42`$).
3. Transition commits when `challenger_streak` $`\ge K_{\text{req}}`$, `dwell_bars` $`\ge D_{\text{req}}`$, and `bellman_allows_switch = True`, where $`K_{\text{req}} = 1`$ (and dwell bypasses) if `M106` retained changepoint probability $`p_{\text{cp,ret}} \ge 0.45`$, else $`K_{\text{req}} = 3, D_{\text{req}} = 5`$.

### 3.6 Entropy-Modulated Continuous Law V Multipliers

```math
H_{\text{norm}}(p) = -\frac{1}{\ln 4} \sum_{k=0}^{3} p_k \ln p_k \in [0, 1], \qquad \text{certainty}_t = \max\!\big(0.35,\; 1 - 0.45 H_{\text{norm}}(p) - 0.40 p_{\text{cp,ret}}\big), \tag{11}
```

```math
\text{size\_mult}_t = \text{clip}\!\big(\text{mod.size\_mult}_t \cdot \text{certainty}_t,\; 0.25,\; 1.0\big). \tag{12}
```

Trailing ATR multiplier dynamically switches between calm (`4.0x`), flash-wick immunity ($`\max(\text{base}, 4.25\times)`$ when $`p_{\text{iso}} \gt 0.45 \land p_{\text{iso}} \gt p_{\text{cp,ret}}`$), and aging-break tightening ($`\min(\text{base}, 1.60\times)`$ when $`\Delta h_{\text{bull}} \gt 0.03 \land p_{\text{cp,ret}} \gt 0.35`$).

## 4. Symbol Glossary

| Symbol | Python Identifier | Description |
| --- | --- | --- |
| $`\pi_0`$ | `config.prior` | 4-state baseline prior `(0.42, 0.25, 0.30, 0.03)` |
| $`Q_S(x)`$ | `m121c_quantize_int(x, 10**9)` | M121c integer quantization eliminating binary64 tie-flips |
| $`D = 2^{30}`$ | `DYADIC_SIMPLEX_DENOM` | Dyadic denominator ensuring exact IEEE-754 simplex sum `== 1.0` |
| $`W_c, w_d^{\text{OOS}}`$ | `channel_weights`, `detector_weights` | Channel weight and Holm-Bonferroni OOS detector weight |
| $`\Delta_{c,k}`$ | `ch_delta[k]` | Confidence-weighted mean log-likelihood ratio for channel $`c`$, state $`k`$ |
| $`g_t, S(g_t)`$ | `expected_drift`, `bellman_s` | M58 unbiased per-bar drift and WS5 Bellman switching score |
| $`\kappa_{\text{rt}}`$ | `self._kappa_rt` | Round-trip log fee + impact switching cost |
| $`H_{\text{norm}}`$ | `entropy_norm` | Normalized Shannon entropy of the 4-state posterior |
| $`p_{\text{cp,ret}}, p_{\text{iso}}`$ | `retained_cp`, `isolated_cp` | M106 retained structural break vs. 1-bar flash-wick probability |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, 100% Pure Python Stdlib, CPython 3.12 & 3.15.2t GIL=0)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Gneiting, Balabdaoui & Raftery (2007) — *Probabilistic Forecasts, Calibration and Sharpness* (`JRSS-B`, DOI: `10.1111/j.1467-9868.2007.00587.x`)
2. Gârleanu & Pedersen (2013) — *Dynamic Trading with Predictable Returns and Transaction Costs* (`Journal of Finance`, DOI: `10.1111/jofi.12080`)
3. Adams & MacKay (2007) — *Bayesian Online Changepoint Detection* (`arXiv:0710.3742`)
4. Bailey & López de Prado (2014) — *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality* (`Journal of Portfolio Management`, DOI: `10.3905/jpm.2014.40.5.094`)
5. Leung & Zhou (2019) — *Optimal Dynamic Futures Portfolio in a Regime-Switching Market Framework* (`arXiv:1910.06432`)
6. Kleene, S. C. (1952). *Introduction to Metamathematics*. North-Holland (Strong 3-valued logic $`\mathbb{K}_3`$).
7. Tauchen, G. (1986). "Finite state Markov-chain approximations to univariate and vector autoregressions." *Economics Letters*, 20(2), 177–181. DOI: `10.1016/0165-1765(86)90168-0`.
8. Holm, S. (1979). "A simple sequentially rejective multiple test procedure." *Scandinavian Journal of Statistics*, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026argus,
  author      = {{Black Candle Research}},
  title       = {Argus: Orthogonal Regime Ensemble (M58 + WS5 + M19 + M121c + Kleene TriBool)},
  institution = {Black Candle Research},
  number      = {BCR-WP-052},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/00-orthogonal-regime-ensemble/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-051 Mnemosyne](../04-standalone-series-and-rotation-rules/v1-legacy-shortlist-baselines.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-053 Pegasus →](./ehlers-vhf-v1.md)
