### Zac de Lusignan

I build deterministic control planes, coding-agent harnesses, semantic data layers, and decision software that make autonomous coding workflows and enterprise data platforms reliable in production. Rather than trusting raw prompts or manual review alone, my systems enforce role routing, host resource bounds, numeric provenance, and AST-scoped verification at lifecycle boundaries with zero LLM token overhead.

<p align="left">
  <a href="https://github.com/lusignan?tab=repositories"><img src="https://img.shields.io/badge/suite-5%20stdlib%20control%20planes-9FBBCD?style=flat-square&labelColor=1E292D" alt="5 Stdlib Control Planes"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/harnesses-Claude%20Code%20%7C%20Antigravity%20%7C%20Gemini%20CLI-9FBBCD?style=flat-square&labelColor=1E292D" alt="Harnesses: Claude Code | Antigravity | Gemini CLI"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/typing-mypy%20--strict-9FBBCD?style=flat-square&labelColor=1E292D" alt="mypy --strict"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/runtime%20deps-0%20(Python%203.9%2B)-9FBBCD?style=flat-square&labelColor=1E292D" alt="Zero Runtime Dependencies"></a>
</p>

---

#### Composable Agentic Control-Plane Suite (`Python 3.9+ stdlib` · `0 LLM tokens`)

Five modular, zero-dependency packages (`38K+` `src/` LOC, `309` unit tests, `mypy --strict`) governing distinct failure modes of unattended multi-agent software engineering across **Claude Code**, **Google Antigravity**, **Gemini CLI**, and custom Python harnesses:

<p align="left">
  <img alt="Composable Agentic Control-Plane Pipeline" src="assets/pipeline.svg" width="100%">
</p>

| Package | Control Plane & Key Production Primitives | Latency & Tests |
|---|---|---:|
| [**<code>eutectic</code>**](https://github.com/lusignan/eutectic) | **Eutectic Alloy Routing & Clean-Room Audit:** 8-stage code-span/negation-safe role-separated alloy router, Layer-3 POLA, bidirectional `Builder != Auditor` (`[cross-audit]`), AST `--audit-packet` generator, read-only `--replay` JSONL analyzer, dual-window `429` state machine & parent edit-budget caps | <code>0.476&nbsp;ms</code>&nbsp;p50<br><code>136</code>&nbsp;tests |
| [**<code>execution&#8209;governor</code>**](https://github.com/lusignan/execution-governor) | **Host Compute, Preflight & Clock:** Cross-repo `fcntl`/`msvcrt` CPU/RAM lease broker with Apple Silicon P-core detection & live RSS `SIGTERM -> SIGKILL` watchdog, SHA-256 dirty-tree preflight gate, immutable Dual-ETA slip clock & shell-hang firewall | <code>0.358&nbsp;ms</code>&nbsp;p50<br><code>41</code>&nbsp;tests |
| [**<code>epistemic&#8209;hooks</code>**](https://github.com/lusignan/epistemic-hooks) | **Provenance, Grounding & Prereg:** `PreToolUse` transcript decimal provenance verification, clock/citation sanity gates, `Stop` query-first absence & attribution guards, and a 12-check `check-report` Git commit-ancestry preregistration auditor | <code>0.313&nbsp;ms</code>&nbsp;p50<br><code>72</code>&nbsp;tests |
| [**<code>ast&#8209;merge&#8209;gate</code>**](https://github.com/lusignan/ast-merge-gate) | **AST Test Selection & Trial Merge:** Comment- and docstring-invariant AST symbol differ, 1-hop AST reverse test index (capturing `mock.patch` & `monkeypatch` targets), detached `git worktree` trial-merge runner with `NEW SKIP` detection & atomic `PreToolUse` receipts | <code>&lt;25&nbsp;ms</code>&nbsp;p50<br><code>36</code>&nbsp;tests |
| [**<code>git&#8209;ledger&#8209;rotate</code>**](https://github.com/lusignan/git-ledger-rotate) | **Multi-Branch Ledger Integrity:** Lossless archival rotation for `merge=union` Markdown ledgers enforcing the Retained Anchor Invariant across `<merge-base(HEAD, B)>`, atomic 3-file swap & SHA-256 `ledger_frozen.toml` immutability guards | <code>&lt;15&nbsp;ms</code>&nbsp;p50<br><code>24</code>&nbsp;tests |

---

#### Enterprise & Quantitative Engineering

- **Enterprise Semantic Architecture, Harnesses & Decision Software (`Link Logistics / Blackstone`):** Hands-on technical lead across semantic layers (`dbt`, `Snowflake`), full-stack decision applications (`React`, `TypeScript`, `Streamlit` on `Databricks`), `Entra ID` row-level security, and repository-level coding-agent harnesses with automated ground-truth evals and failed-task replay gates serving `700+` users.
- **Mechanistic Simulation & Forecasting R&D (`APEX`):** Independent Python MLB player-development simulation and forecasting engine built on 15 years of raw, non-imputed MiLB and MLB Statcast and bat-tracking data via a sequential physical skill chain and context-neutral implied-value target, iterated atop `eutectic` behind strict full-season holdouts (`78.36` Top-50 RMSE across nine public benchmarks).
