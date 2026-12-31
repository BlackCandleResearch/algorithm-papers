[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Aegis.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/risk-and-runtime-guards/)

# BCR-WP-020 · Aegis

**Risk, Exit-Coverage, Protection, Admission & Production Runtime Guards**

*Aegis — The Fail-Closed Shield of Runtime Guards*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-020` |
| **Designation** | **Aegis** |
| **Series** | [02 · Composable Presets, Meta-Wallet & Guards](./README.md) |
| **Decision Clock** | CI/import time (strategy composition), startup (runtime & pre-start admission), 5 s independent observer polls (protection receipts) |
| **Universe** | All Black Candle personal-bot paper accounts (168 R41 candidate accounts), Meta-Bot V1, Rotation Trial, Black Candle668, DS-RVT v1/v2/v3 |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Aegis.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/risk-and-runtime-guards/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Black Candle enforces a **defense-in-depth, fail-closed safety architecture** separating strategy math from operational integrity so that neither a misconfigured strategy, a wrong Python runtime, a crashed worker, nor an incomplete release deployment can silently run unprotected or mutate live/paper state:

1. **Universal CI & Runtime Exit-Policy Guard (`assert_mandatory_exit_policy`, `assert_all_active_strategies_have_exits`, `is_banned_onesided_catalogue_arm`):** Proves every non-passive strategy has both an ordinary exit and a valid protective stop, enforces all 5 Phase 2 composition rules, and quarantines banned Class-2 one-sided `v1.3.0` churn arms.
2. **Paper-Only & Holdout Firewall (`assert_paper_only`, `HoldoutViolationError`, 10 SQLite Triggers):** Hard-codes `LIVE_ENABLED = False`, blocks any discovery timestamp `>= 2025-01-01T00:00:00Z`, and aborts any SQLite write attempting `live_enabled != 0` or `paper != 1`.
3. **Independent Paper Protection Observer & Supervisor :** A strictly read-only secondary process sharing the wallet's lock directory that verifies heartbeats (`<= 30 s`), marks (`<= 15 s`), inventory-vs-lot reconciliation, and (when explicitly run with `--watch --record-stops`) polls Kraken depth every `5 s` to write durable stop-crossing handoff receipts—retaining receipts in memory across `ENOSPC` storage failures.
4. **Strict Free-Threaded Runtime Guard :** Unconditionally refuses any production write unless running on exact CPython `3.15.2`, SOABI `cpython-315t*`, `Py_GIL_DISABLED=True`, and `sys._is_gil_enabled is False`.
5. **Pre-Start Installer Admission Gate & Frozen Recipe Admission :** Fails closed before `systemctl daemon-reload/start/restart` on any missing artifact, bad release SHA, forbidden `LD_LIBRARY_PATH`, wrong UMask (`0027` shared writers / `0077` private state), or unmigrated DB—with zero skip/bypass flags.
6. **Nested Venue Emergency Floor :** Provides an independent paper-only stop floor for nested Bellman comparison positions.

## 2. Algorithm Specification

### Guard Matrix & Fail-Closed Thresholds

| Guard Layer | Entry Point | Exact Fail-Closed Predicates | Failure Action |
| --- | --- | --- | --- |
| **Composition & Exit Guard** | `assert_mandatory_exit_policy(spec, symbol)` | Non-control `exit_config is not None`; `0 < min_stop <= catastrophic < 1`; no double-trimming (`has_external_50pct_trend_trim`); no `scale_out_tp` on trend/breakout; `btc_shock_trim` BTC-only; `target_portfolio_vol <= 0.25` or `CausalRegimeModulator`; `carry` `shadow_only=True` & `0 < emergency_margin < 1 - spot_share` | Raises `MandatoryExitPolicyError` / `TailoredExitCoverageError` |
| **Production Runtime Guard** | `require_production_runtime` | `implementation == "CPython"`, `version == "3.15.2"`, `soabi.startswith("cpython-315t")`, `free_threaded is True`, `gil_enabled is False` | Raises `ProductionRuntimeError` before opening state/locks/DB |
| **Independent Protection Observer** | / | Read-only SQLite snapshot; heartbeat age `<= 30 s` (non-future); mark age `<= 15 s`; `sum(lot.sats) == wallet_sats`; supervisor poll timeout `20 s` (`--startup-timeout` max `90 s`); strict causal stop receipts (`quote_ts > lot.opened_ts`) | Exits `2` on alert/stale; emits durable stop receipt (never mutates wallet DB) |
| **Pre-Start Admission Gate** |  | Strict `KEY=VALUE` env parse; `LD_LIBRARY_PATH` forbidden; exact 40-hex head/engine commit & 64-hex engine SHA; 8 unit files `root:root 0644` with zero `@PLACEHOLDER@`; guarded `--prepare-database` returning `ready:true` | Nonzero exit before `systemctl`; zero units started, zero DB mutations on pre-admission fail |
| **Frozen Recipe Admission** | `paper/` | Single authority validating `#552` recipe documents & rejecting `v1.0.0` dead-exit snapshots | Raises `RecipeRefusal` |

## 3. Mathematical Formulation

Each guard implements a deterministic Boolean safety predicate $`\mathcal{G} \in \{0, 1\}`$ with fail-closed semantics ($`\mathcal{G} = 0 \implies \text{ABORT}`$):

**1. Strategy Exit-Policy Completeness Predicate:**

```math
\mathcal{G}_{\text{exit}}(s, \text{sym}) = \mathbf{1}_{\text{control}}(s) \;\vee\; \Bigl(\bigl(0 < d_{\min} \le d_{\text{cat}} < 1\bigr) \wedge \neg(E_{50} \wedge (T_{\text{chand}} \vee T_{\text{shock}})) \wedge \neg(F_{\text{trend}} \wedge T_{\text{tp}}) \wedge \neg(\neg\text{BTC}(\text{sym}) \wedge T_{\text{shock}})\Bigr) \tag{1}
```

**2. Paper-Only & Holdout Invariant:**

```math
\mathcal{G}_{\text{safe}} = \bigl(\text{LIVE\_ENABLED} = 0\bigr) \;\wedge\; \bigl(\text{RELEASE\_APPROVED} = 0\bigr) \;\wedge\; \bigl(t_{\text{discovery}} < \text{2025-01-01T00:00:00Z}\bigr) \tag{2}
```

**3. Independent Observer Causal Receipt Condition:**

```math
\text{receipt\_valid}(r, \ell, t_{\text{exec}}) \;\iff\; \bigl(t_{\text{open}}(\ell) < t_{\text{obs}}(r) < t_{\text{exec}}\bigr) \;\wedge\; \bigl(b(r) \le S(\ell)\bigr) \;\wedge\; \bigl(t_{\text{now}} - t_{\text{hb}} \le 30\text{ s}\bigr) \tag{3}
```

**4. Exact Runtime Identity Predicate:**

```math
\mathcal{G}_{\text{rt}} = \bigl(\text{ver} = \text{3.15.2}\bigr) \;\wedge\; \bigl(\text{SOABI} \in \texttt{cpython-315t*}\bigr) \;\wedge\; \bigl(\text{Py\_GIL\_DISABLED} = 1\bigr) \;\wedge\; \bigl(\text{GIL\_enabled} = 0\bigr) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`d_{\min}, d_{\text{cat}}`$ | Minimum and catastrophic protective stop distances |
| $`E_{50}, T_{\text{chand}}, T_{\text{shock}}, T_{\text{tp}}`$ | External 50% trim, Chandelier, BTC shock, and scale-out TP flags |
| $`t_{\text{open}}(\ell), b(r), S(\ell)`$ | Lot open time, observed bid, lot stop price |

## 5. Governance & Research Firewall

- **Status:** Active Mandatory Safety Invariants across All Paper Services & CI (LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2014). *The Deflated Sharpe Ratio*
2. Howard, S. R., Ramdas, A., McAuliffe, J., & Sekhon, J. (2021). *Time-Uniform, Nonparametric, Nonasymptotic Confidence Sequences*
3. Hansen, P. R., Lunde, A., & Nason, J. M. (2011). *The Model Confidence Set*

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026aegis,
  author      = {{Black Candle Research}},
  title       = {Aegis: Risk, Exit-Coverage, Protection, Admission \& Production Runtime Guards},
  institution = {Black Candle Research},
  number      = {BCR-WP-020},
  series      = {Quantitative Algorithm White Paper Series (02 · Composable Presets, Meta-Wallet & Guards)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/risk-and-runtime-guards/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-019 Achilles](./preset-p150-har-tilt-asymmetric.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-021 Tiresias →](../03-tailored-v2-and-bc-strategies/ar-daily-v2.md)
