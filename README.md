### Zac de Lusignan

I build deterministic control planes, coding-agent harnesses, semantic data layers, and decision software that make autonomous software engineering and enterprise data platforms reliable in production. Rather than trusting raw prompts, stateless model routers, or manual review alone, my systems enforce role-separated multi-LLM execution with clean-room AST audits, Layer-3 least-privilege and holdout-vault locks, deflated multiple-testing hurdles, bounded host/ratchet compute campaigns, and anti-Goodhart worktree trial merges at tool lifecycle boundaries with zero LLM token overhead.

<p align="left">
  <a href="https://github.com/lusignan?tab=repositories"><img src="https://img.shields.io/badge/suite-5%20stdlib%20control%20planes-9FBBCD?style=flat-square&labelColor=1E292D" alt="5 Stdlib Control Planes"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/harnesses-Claude%20Code%20%7C%20Antigravity%20%7C%20Gemini%20CLI-9FBBCD?style=flat-square&labelColor=1E292D" alt="Harnesses: Claude Code | Antigravity | Gemini CLI"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/typing-mypy%20--strict-9FBBCD?style=flat-square&labelColor=1E292D" alt="mypy --strict"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/runtime%20deps-0%20(Python%203.9%2B)-9FBBCD?style=flat-square&labelColor=1E292D" alt="Zero Runtime Dependencies"></a>
</p>

---

#### Composable Agentic Control-Plane Suite (`Python 3.9+ stdlib` · `0 LLM tokens`)

Stateless routers fail to beat static single-model baselines; composing role-separated multi-LLM execution (`Architect` · `Builder` · `Fast Verifier`) with clean-room AST audits, Layer-3 POLA & holdout-vault locks, bounded compute/ratchet leases, and AST-verified trial merges inside a single-interpreter dispatcher (`suite_dispatch.py`) fuses at a lower compute threshold than any single model alone.

Five modular, zero-dependency packages (`38K+` `src/` LOC, `309` unit tests, `mypy --strict`) governing distinct failure modes of unattended multi-agent software engineering across **Claude Code**, **Google Antigravity**, **Gemini CLI**, and custom Python harnesses:

<p align="left">
  <img alt="Composable Agentic Control-Plane Pipeline" src="assets/pipeline.svg" width="100%">
</p>

| Package | Control Plane & Key Production Primitives | Latency & Tests |
|---|---|---:|
| [**<code>eutectic</code>**](https://github.com/lusignan/eutectic) | **Role-Separated Multi-LLM Alloy & Clean-Room Audit:** Fuses distinct model families (`Architect` · `Builder` · `Fast Verifier`) via code-span/negation-safe role assignment, role-calibrated worker context horizons, Layer-3 read-only POLA & locked-test isolation, bidirectional `Builder != Auditor` clean-room AST `--audit-packet` slicing (with static anti-Goodhart scanning), unchanged duplicate-read & anti-polling guards, cache-hysteresis step-down vetoes, monotonic pace-deficit quota floors & single-interpreter 5-plugin `suite_dispatch` | <code>0.476&nbsp;ms</code>&nbsp;p50<br><code>136</code>&nbsp;tests |
| [**<code>execution&#8209;governor</code>**](https://github.com/lusignan/execution-governor) | **Physical Compute, Campaign Ratchet & Preflight:** Cross-repo `fcntl`/`msvcrt` CPU/RAM lease broker with Apple Silicon P-core detection & live RSS `SIGTERM -> SIGKILL` watchdog, SHA-256 dirty-tree preflight gate, consecutive-discard ratchet stall circuit breaker, linked-worktree port/container isolation, heavy-stdout context-flood guard, immutable Dual-ETA slip clock & shell-hang firewall | <code>0.358&nbsp;ms</code>&nbsp;p50<br><code>41</code>&nbsp;tests |
| [**<code>epistemic&#8209;hooks</code>**](https://github.com/lusignan/epistemic-hooks) | **Holdout Vault, Deflated Trials & Epistemic Provenance:** `PreToolUse` holdout data vault lock (`unlock-vault` receipts), `git reset`-proof monotonic trial ledger with deflated multiple-testing `z`-hurdles (`compute_deflated_z_hurdle`), session tool-output decimal provenance & citation checks, `Stop` query-first absence/attribution guards & a 15-check `check-report` Git commit-ancestry, source-independence & temporal-cutoff auditor | <code>0.313&nbsp;ms</code>&nbsp;p50<br><code>72</code>&nbsp;tests |
| [**<code>ast&#8209;merge&#8209;gate</code>**](https://github.com/lusignan/ast-merge-gate) | **AST Test Selection, Anti-Goodhart Gate & Trial Merge:** Comment/docstring-invariant AST symbol differ, 1-hop reverse test index (capturing `mock.patch` & `monkeypatch` targets), AST anti-Goodhart test-integrity scanner (blocking `sys.exit(0)`, unconditional `__eq__`, and loosened `atol`/`rtol` tolerances), simplicity LOC delta budgets (`--max-loc-delta`), ephemeral detached `git worktree` trial-merge runner with `NEW SKIP` detection & atomic merge receipts | <code>&lt;25&nbsp;ms</code>&nbsp;p50<br><code>36</code>&nbsp;tests |
| [**<code>git&#8209;ledger&#8209;rotate</code>**](https://github.com/lusignan/git-ledger-rotate) | **Multi-Branch Ledger Rotation & Cryptographic Seal:** Lossless archival rotation for `merge=union` append-only Markdown ledgers enforcing the Retained Anchor Invariant across `<merge-base(HEAD, B)>` for active worktrees and unmerged branches, traversal-safe path containment, zero-import hook fast-paths, atomic 3-file swap & SHA-256 `ledger_frozen.toml` immutability guards | <code>&lt;15&nbsp;ms</code>&nbsp;p50<br><code>24</code>&nbsp;tests |

---

#### Enterprise & Quantitative Engineering

- **Enterprise Semantic Architecture, Harnesses & Decision Software (`Link Logistics / Blackstone`):** Hands-on technical lead across semantic layers (`dbt`, `Snowflake`), full-stack decision applications (`React`, `TypeScript`, `Streamlit` on `Databricks`), `Entra ID` row-level security, and repository-level coding-agent harnesses with automated ground-truth evals and failed-task replay gates serving `700+` users.
- **Mechanistic Simulation & Forecasting R&D (`APEX`):** Independent Python MLB player-development simulation and forecasting engine built on 15 years of raw, non-imputed MiLB and MLB Statcast and bat-tracking data via a sequential physical skill chain and context-neutral implied-value target, iterated atop `eutectic` behind strict full-season holdouts (`78.36` Top-50 RMSE across nine public benchmarks).
