[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Charon.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/bellman-carry-controller/)

# BCR-WP-002 · Charon

**BellmanCarryController — 81-Node Tauchen AR(1) Clipped-Wedge Spot-Perp Carry**

*Charon — The Ferryman of Funding Carry*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-002` |
| **Designation** | **Charon** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | 4h funding/basis snapshot (14,400 s bar width; Hyperliquid / cross-venue perp funding cadence) |
| **Universe** | Cross-venue BTC/USD Spot-Long + Perpetual-Short delta-neutral spread |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Charon.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/bellman-carry-controller/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`BellmanCarryController` solves the **exact discrete-state optimal switching problem** for a delta-neutral Spot-Long + Perpetual-Short funding carry trade under bidirectional switching costs $`\kappa_{\text{carry,rt}}`$. Because perpetual funding rates are persistent (AR(1) with $`\phi \approx 0.88`$) yet mean-reverting and costly to enter/exit across two legs, naive zero-threshold rules churn away all carry yield in fees.

By discretizing the funding-rate AR(1) process onto an **81-node Tauchen (1986) Markov chain** and iterating the **clipped-wedge Bellman contraction** $`\tilde{D} = \operatorname{clip}(m + \beta P \tilde{D},\; 0,\; \kappa_{\text{carry,rt}})`$ to tolerance $`10^{-14}`$, the controller obtains exact hysteresis thresholds: open carry only when the continuation-adjusted score $`S(z) \gt \kappa_{\text{carry,rt}}`$, hold inside $`[0, \kappa_{\text{carry,rt}}]`$, and close only when $`S(z) \lt 0`$ (or immediately on an emergency perp-margin circuit breaker). At retail `80 bps` spot fees, the fixed-point score naturally fails to clear $`\kappa_{\text{carry,rt}}`$, so the controller **automatically abstains**.

## 2. Algorithm Specification

### Inputs

- `observed_funding_per_bar` (4h funding rate $`z_t`$), `current_hedged_weight`, `perp_margin_ratio` (default `0.35`).
- Configuration `SpotPerpCarryConfig` (spot & perp fee/impact rates, collateral split, AR(1) funding parameters, basis vol, risk aversion, Tauchen node count).

### Step-by-Step Rules

1. **Four-Leg Log Switching Cost:** Compute $`\kappa_{\text{open}} = \kappa_{\text{buy,spot}} + \kappa_{\text{sell,perp}}`$, $`\kappa_{\text{close}} = \kappa_{\text{sell,spot}} + \kappa_{\text{buy,perp}}`$, and $`\kappa_{\text{carry,rt}} = \kappa_{\text{open}} + \kappa_{\text{close}}`$.
2. **Collateral & Liquidation-Safe Hedged Cap:** With spot share $`s_{\text{spot}} = 0.65`$ and perp collateral standardized notional - s_{\text{spot}} = 0.35$, bound max hedged notional by $`w_{\max}^{\text{carry}} = \min\bigl(s_{\text{spot}},\; (1 - s_{\text{spot}}) / (m_{\text{maint}} + b_{\text{spike}})\bigr)`$ (`= min(0.65, 0.35 / 0.50) = 0.65`).
3. **81-Node Tauchen Grid & Contraction Fixed Point:** Discretize $`z_{t+1} = (1-\phi)\bar{z} + \phi z_t + \sigma_\varepsilon \varepsilon_{t+1}`$ over $`\bar{z} \pm 4.5\sigma_z`$ using pure-stdlib `math.erf` normal CDF; form net per-bar flow $`m_i = \mathbb{E}[z_{t+1} \mid z_i] - \frac{1}{2}\gamma \sigma_{\text{basis}}^2 w_{\max}^{\text{carry}}`$; iterate $`\tilde{D}^{(k+1)} = \operatorname{clip}(m + \beta P \tilde{D}^{(k)}, 0, \kappa_{\text{carry,rt}})`$ with $`\beta = 1 - 1 / E[\text{bars}]`$ until $`\Vert \Delta \tilde{D}\Vert _\infty \le 10^{-14}`$ (cached in thread-safe LRU of size 64).
4. **Online Decision (`decide_carry_weight`):**
5. **Emergency Margin Circuit Breaker (Rule 0):** If `current_hedged_weight > 0` and `perp_margin_ratio <= emergency_margin_ratio` (`0.12`), immediately return `EMERGENCY_DELEVERAGE` (`target_hedged_weight = 0.0`, `score_s = None`).
6. Linearly interpolate $`S(z_t)`$ on the 81-node grid (`_interp_1d`).
7. If flat: `OPEN_CARRY` (`w = max_hedged_fraction`) iff $`S(z_t) \gt \kappa_{\text{carry,rt}}`$, else `WAIT_FLAT`.
8. If active: `CLOSE_CARRY` (`w = 0.0`) iff $`S(z_t) \lt 0.0`$, else `HOLD_CARRY_IN_WEDGE`.

### Invariants

- Composition Rule 5 (`assert_mandatory_exit_policy`): carry strategies **must** set `shadow_only = True` and `0 < emergency_margin_ratio < 1 - spot_collateral_share`.
- Contraction mapping guarantee: because $`0 \le \beta \lt 1`$ and $`\operatorname{clip}(\cdot, 0, \kappa)`$ is 1-Lipschitz, Banach's fixed-point theorem guarantees a unique global fixed point $`\tilde{D}^*`$ in $`\Vert \cdot\Vert _\infty`$.

## 3. Mathematical Formulation

**AR(1) Funding Process & Tauchen Transition Matrix ($`N = 81`$):**

```math
z_{t+1} = (1 - \phi)\bar{z} + \phi z_t + \sigma_\varepsilon \varepsilon_{t+1}, \qquad \sigma_z = \frac{\sigma_\varepsilon}{\sqrt{1 - \phi^2}}, \qquad z_k = \bar{z} - 4.5\sigma_z + k\,\Delta z \tag{1}
```

```math
P_{ij} = \Phi\!\left(\frac{z_j + \tfrac{1}{2}\Delta z - \mu_i}{\sigma_\varepsilon}\right) - \Phi\!\left(\frac{z_j - \tfrac{1}{2}\Delta z - \mu_i}{\sigma_\varepsilon}\right), \qquad \mu_i = (1 - \phi)\bar{z} + \phi z_i \tag{2}
```

**Risk-Adjusted One-Step Flow & Clipped-Wedge Bellman Equation:**

```math
m_i = (1 - \phi)\bar{z} + \phi z_i - \frac{1}{2}\gamma \sigma_{\text{basis}}^2 w_{\max}^{\text{carry}}, \qquad \beta = 1 - \frac{1}{E[\text{bars}]} \tag{3}
```

```math
\tilde{D}_i = \operatorname{clip}\!\left(m_i + \beta \sum_{j=1}^{N} P_{ij}\tilde{D}_j,\;\; 0,\;\; \kappa_{\text{carry,rt}}\right), \qquad S_i = m_i + \beta \sum_{j=1}^{N} P_{ij}\tilde{D}_j \tag{4}
```

**Optimal Hysteresis Switching Policy ($`\tilde{D}_i = V_1(i) - V_0(i) + \kappa_{\text{close}}`$ shifted wedge):**

```math
a^*(z_t, q_{t-1}) = \begin{cases} 1 \;(\text{OPEN}), & q_{t-1} = 0 \;\wedge\; S(z_t) > \kappa_{\text{carry,rt}} \\ 0 \;(\text{CLOSE}), & q_{t-1} = 1 \;\wedge\; \bigl(S(z_t) < 0 \;\vee\; \text{MR}_t \le 0.12\bigr) \\ q_{t-1} \;(\text{HOLD}), & \text{otherwise} \end{cases} \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`z_k, P_{ij}`$ | Tauchen 81-node funding grid & Markov transition matrix |
| $`m_i`$ | Risk-adjusted expected next-bar net carry flow |
| $`\tilde{D}_i, S_i`$ | Clipped-wedge value differential & continuation score |
| $`\kappa_{\text{carry,rt}}`$ | Four-leg round-trip log switching cost |
| $`\text{MR}_t`$ | Observed perp margin ratio (circuit breaker $`\le 0.12`$) |

## 5. Governance & Research Firewall

- **Status:** Shadow-Only (shadow_only = True, LIVE_ENABLED = False, disabled in V1 spot-only Meta-Bot pending perp-leg support)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Ackerer, D., Hugonnier, J., & Jermann, U. (2024). *Perpetual Futures Pricing*
2. He, S., Manela, A., Ross, O., & von Wachter, V. (2022). *Fundamentals of Perpetual Futures*
3. Cheng, I.-H., et al. (2021). *Liquidation, Leverage and Optimal Margin in Bitcoin Futures Markets*
4. Makarov, I., & Schoar, A. (2020). *Trading and Arbitrage in Cryptocurrency Markets*
5. Tauchen, G. (1986). *Finite State Markov-Chain Approximations to Univariate and Vector Autoregressions*. Economics Letters, 20(2), 177–181. DOI: `10.1016/0165-1765(86)90168-0`.
6. Dixit, A. K., & Pindyck, R. S. (1994). *Investment Under Uncertainty*. Princeton University Press.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026charon,
  author      = {{Black Candle Research}},
  title       = {Charon: BellmanCarryController — 81-Node Tauchen AR(1) Clipped-Wedge Spot-Perp Carry},
  institution = {Black Candle Research},
  number      = {BCR-WP-002},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/bellman-carry-controller/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-001 Atropos](./asymmetric-trim-exit-and-hamilton.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-003 Terminus →](./bellman-no-trade-wedge.md)
