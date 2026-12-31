[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Lachesis.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/m18-hsmm-spell-hazard-v1/)

# BCR-WP-069 · Lachesis

**Black Candle M18 Regularized AR(1) HSMM Spell-Age Hazard**

*Lachesis — The Measurer of Regime Spell-Age*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-069` |
| **Designation** | **Lachesis** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d streaming (max_age = 60, Weibull duration shapes k > 1) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Lachesis.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/m18-hsmm-spell-hazard-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`M18HSMMSpellHazard` overcomes the memoryless geometric dwell-time assumption of ordinary HMMs by tracking the full **joint state-and-spell-age posterior** $`p_t(j, a)`$ over $`j \in \{\text{BEAR}, \text{RANGE}, \text{BULL}\}`$ and spell age $`a \in \{1,\dots,60\}`$ with increasing Weibull duration hazards ($`k_j \gt 1.5`$) and AR(1) conditional Gaussian emissions. Its key output is the **excess regime-ending hazard** $`\Delta h_t(j) = \bar{h}_t(j) - h_{\text{base}}(j)`$, distinguishing young, fresh bull trends ($`\Delta h \lt 0`$) from exhausted, aging spells ($`\Delta h \gt 0.02`$).

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`M18HSMMConfig`)

- Joint $`3 \times 60`$ probability matrix `_joint[j][a]` (initialized at age 1 with marginal `(0.25, 0.35, 0.40)`), `_prev_ret`, `_ewma_var`.
- **Emission & Weibull defaults**:
- `mu_ret = (-0.0040, 0.0000, 0.0040)`, `ar1_phi = (0.12, -0.15, 0.14)`, `sigma_base = (0.0200, 0.0100, 0.0135)`.
- `weibull_scale = (18.0, 20.0, 24.0)`, `weibull_shape = (1.65, 1.55, 1.75)` (strictly increasing hazard with age!).
- Off-diagonal transition matrix `off_diag_switch`: `BEAR -> (0, 0.75, 0.25)`, `RANGE -> (0.42, 0, 0.58)`, `BULL -> (0.22, 0.78, 0)`.
- On `contiguous_prev = False`: preserves marginal state probabilities, resets spell age to $`a = 1`$, clears `_prev_ret`, and emits `UNKNOWN`.

### 2.3 Regime Outputs & Protective-Exit Priority

- Flags `bull_spell_aging` ($`\Delta h_{\text{bull}} \gt 0.02`$) and `young_bull_launch` (`BULL` and $`\Delta h_{\text{bull}} \lt 0`$).
- Partitions `p_crash = p_bear_3 * (0.20 if ret < -2*causal_std else 0.05)`.
- **Protective-exit priority**: Supplies `spell_age_excess_hazard` directly to `OrthogonalRegimeEnsemble` and `MIX-06` to tighten profit-locked trailing stops (`1.60x` ATR) when an aging bull spell experiences an `M106` retained structural break.

## 3. Mathematical Formulation

Discrete Weibull survival and age-dependent ending hazard for state $`j \in \{0,1,2\}`$ and age $`a \in \{1,\dots,60\}`$:

```math
S_j(a) = \exp\!\left(-\left(\frac{a - 1}{\lambda_j}\right)^{k_j}\right), \qquad h_j(a) = \text{clip}\!\left(1 - \frac{S_j(a+1)}{S_j(a)},\; 0.005,\; 0.95\right), \qquad h_{\text{base}}(j) = \frac{1}{\sum_{a=1}^{60} S_j(a)}. \tag{1}
```

AR(1) conditional emission likelihood with hybrid causal volatility $`\tilde{\sigma}_{j,t} = \frac{1}{2}\sigma_{\text{base},j} + \frac{1}{2}\hat{\sigma}_{\text{EWMA},t-1}`$:

```math
L_j(r_t) = \mathcal{N}\!\Big(r_t;\; \mu_j + \phi_j(r_{t-1} - \mu_j),\; \tilde{\sigma}_{j,t}^2\Big). \tag{2}
```

Forward semi-Markov state-age recursion (with exiting mass $`E_{t-1}(i) = \sum_{a=1}^{60} p_{t-1}(i, a)\,h_i(a)`$):

```math
p_t(j, 1) \propto L_j(r_t) \sum_{i \neq j} E_{t-1}(i)\,P_{ij}^{\text{off}}, \qquad p_t(j, a+1) \propto L_j(r_t)\,p_{t-1}(j, a)\big(1 - h_j(a)\big) \tag{3}
```

. Posterior expected hazard and excess ending hazard:

```math
P_t(j) = \sum_{a=1}^{60} p_t(j, a), \qquad \bar{h}_t(j) = \frac{1}{P_t(j)} \sum_{a=1}^{60} p_t(j, a)\,h_j(a), \qquad \Delta h_t(j) = \bar{h}_t(j) - h_{\text{base}}(j). \tag{4}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`p_t(j, a)`$ | `self._joint[j][a-1]` | Joint filtered posterior of being in state $`j`$ at spell age $`a`$ |
| $`h_j(a), h_{\text{base}}(j)`$ | `self._hazards[j]`, `self._baseline_hazards[j]` | Weibull age hazard and unconditional baseline ending hazard |
| $`\Delta h_t(j)`$ | `excess_hazard_bull` / `excess_dom` | Excess ending hazard signaling spell exhaustion ($`\gt 0`$) vs. youth ($`\lt 0`$) |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Fodra & Pham (2015) — *Semi-Markov Model for Market Microstructure* (`Applied Mathematical Finance`, DOI: `10.1080/1350486x.2015.1037963`)
2. Leung & Zhou (2019) — *Optimal Dynamic Futures Portfolio in a Regime-Switching Market Framework*
3. Yu, S.-Z. (2010). "Hidden semi-Markov models." *Artificial Intelligence*, 174(2), 215–243. DOI: `10.1016/j.artint.2009.11.011`.
4. Bulla, J., & Bulla, I. (2006). "Stylized facts of financial time series and hidden semi-Markov models." *Computational Statistics & Data Analysis*, 51(4), 2192–2209. DOI: `10.1016/j.csda.2006.07.021`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026lachesis,
  author      = {{Black Candle Research}},
  title       = {Lachesis: Black Candle M18 Regularized AR(1) HSMM Spell-Age Hazard},
  institution = {Black Candle Research},
  number      = {BCR-WP-069},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/m18-hsmm-spell-hazard-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-068 Urania](./m111-chord-orientation-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-070 Ares →](./m2-passage-contestation-v1.md)
