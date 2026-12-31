[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Phoenix.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/c2c-reentry-state-machine/)

# BCR-WP-004 · Phoenix

**ReentryStateMachineC2c — Non-Latching Post-Sale Re-Entry Reset DFA**

*Phoenix — The Reset-Gated Re-Entry Automaton*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-004` |
| **Designation** | **Phoenix** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | Native strategy completed-bar boundary (1d 86,400 s in Meta-Bot Gate 5 & daily strategies; 4h / 15m / 5m in channel/shortlist rules) |
| **Universe** | All active spot trading strategies (passive cash/hold benchmarks exempt) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Phoenix.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/c2c-reentry-state-machine/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`ReentryStateMachineC2c` is a **pure, stateless-evaluation, non-latching deterministic finite automaton (DFA)** that eliminates the two classic post-stop whipsaw failure modes identified during Issue `#644` audits:

- **`C2a` 1-bar shortcut defect:** Immediately re-buying on the very next bar after a protective stop while the same stale bullish condition is still true (producing serial stop-outs inside a crash).
- **`C2b` sticky-latch defect:** Permanently caching a past reset flag so that a stale `True -> True` signal continuation (or a missing-bar outage gap) triggers a delayed re-entry without a fresh live transition.

`C2c` arms identically after **both** ordinary full exits and protective full stops (`arm_after_full_sale`), never blocks exits or protective stops, enforces strict bar contiguity across outages, and re-evaluates purely from the post-sale completed-bar sequence at every `decision_ts`.

## 2. Algorithm Specification

### Inputs

- `sold_epoch`: execution timestamp of the most recent full liquidation (`None` if no pending reset).
- `decision_ts`: completed-bar close timestamp at which re-entry eligibility is evaluated.
- `bar_open_times`, `bar_closes`, and (for `off_then_on` mode) `bar_raw_signals`.

### Step-by-Step Rules

1. **No Prior Sale:** If `sold_epoch is None`, return `(True, READY, "no_prior_full_sale")`.
2. **Whole Post-Sale Bar & Gap Check:** Reject if `bar_open_times[-1] < sold_epoch` (bar opened before the sale) or if `bar_open_times[-1] + bar_width_seconds != decision_ts` (outage gap at the decision boundary).
3. **Mode 1 — `"decline_then_rise"` (Fractional / Daily Target Roles):**
4. Require contiguous last two bars both opened at or after `sold_epoch`.
5. Require **at least one strict contiguous close decline** ($`C_k \lt C_{k-1}`$ with $`t_{\text{open},k-1} \ge t_{\text{sold}}`$) strictly prior to the decision bar, **and** a **live strict close rise** ($`C_n \gt C_{n-1}`$) *at* `decision_ts`.
6. Note: requires $`\ge 3`$ whole post-sale bars in total (1 reference bar + 1 decline bar + 1 live rise bar).
7. **Mode 2 — `"off_then_on"` (Binary / Channel Breakout Roles):**
8. Require two contiguous post-sale bars (`bar_open_times[-2] >= sold_epoch` and `bar_open_times[-1] - bar_open_times[-2] == bar_width_seconds`).
9. Require `bar_raw_signals[-2] == False` **and** `bar_raw_signals[-1] == True` *at* `decision_ts` (explicitly rejecting stale `True -> True` continuations even if an earlier post-sale `False` occurred).
10. **Clear on Confirmed Entry:** `clear_on_confirmed_entry` resets `sold_epoch = None` only after an actual buy fill commits.

### Invariants

- **Exit Immunity:** `C2c` governs *opening* flat exposure only; protective stops and ordinary exits are never gated by `C2c`.
- **Wall-Clock Alignment ( §8):** In wall-clock workers , `C2c` is evaluated at the latest completed daily bar close (`c2c_decision_ts`) rather than arbitrary wall-clock ticks, preventing permanent lockout between bar boundaries.

## 3. Mathematical Formulation

Let $`\Delta = \text{bar\_width\_seconds}`$, $`t_{\text{sold}} = \text{sold\_epoch}`$, and let completed bars $`1, \dots, n`$ have open times $`o_k`$, closes $`C_k`$, and raw signals $`s_k \in \{0, 1\}`$. Define boundary validity:

```math
\mathcal{V}(t_d) \;\equiv\; \bigl(o_n \ge t_{\text{sold}}\bigr) \;\wedge\; \bigl(o_n + \Delta = t_d\bigr) \;\wedge\; \bigl(o_{n-1} \ge t_{\text{sold}}\bigr) \;\wedge\; \bigl(o_n - o_{n-1} = \Delta\bigr) \tag{1}
```

**Mode `"decline_then_rise"`:**

```math
\text{eligible}_{\text{dtr}}(t_d) = \mathcal{V}(t_d) \;\wedge\; \Bigl(\exists\, k \in \{2, \dots, n-1\}:\; o_{k-1} \ge t_{\text{sold}} \wedge o_k - o_{k-1} = \Delta \wedge C_k < C_{k-1}\Bigr) \;\wedge\; \bigl(C_n > C_{n-1}\bigr) \tag{2}
```

**Mode `"off_then_on"`:**

```math
\text{eligible}_{\text{oto}}(t_d) = \mathcal{V}(t_d) \;\wedge\; \bigl(s_{n-1} = 0\bigr) \;\wedge\; \bigl(s_n = 1\bigr) \tag{3}
```

**Combined Flat Entry Gate:**

```math
\text{entry}_t = \text{flat}_t \;\wedge\; \bigl(t_{\text{sold}} = \varnothing \;\vee\; \text{eligible}(t_d)\bigr) \;\wedge\; \text{fresh\_signal}_t \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`t_{\text{sold}}`$ | Epoch timestamp of last full exit or full stop |
| $`t_d, \Delta`$ | Decision bar close timestamp and bar width (seconds) |
| $`o_k, C_k, s_k`$ | Bar $`k`$ open timestamp, close price, raw boolean signal |

## 5. Governance & Research Firewall

- **Status:** Active Phase 2/3/4 Core Gate (used in AsymmetricTrimExitPolicy, all Tailored V2 strategies, and Meta-Bot Gate 5; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005). *Drawdown Measure in Portfolio Optimization*
2. Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015). *The Probability of Backtest Overfitting*

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026phoenix,
  author      = {{Black Candle Research}},
  title       = {Phoenix: ReentryStateMachineC2c — Non-Latching Post-Sale Re-Entry Reset DFA},
  institution = {Black Candle Research},
  number      = {BCR-WP-004},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/c2c-reentry-state-machine/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-003 Terminus](./bellman-no-trade-wedge.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-005 Proteus →](./causal-regime-modulator.md)
