# Zac de Lusignan

**Technical Lead, BI and Analytics Engineering** at **Link Logistics** (Blackstone's North American industrial real estate platform: 3,800+ properties, ~475M to 500M sq ft) · **Core Languages:** Python, SQL

I build governed semantic platforms, deterministic coding-agent and evaluation harnesses, and quantitative forecasting systems. Across enterprise data platforms and local agent tooling, my work enforces one invariant: stochastic models propose intent, while deterministic code owns object-graph mutation, verification, and identity-scoped authorization.

---

## Open-source Python stdlib agent guardrails

`Python 3.9+ stdlib` · `0 external dependencies` · `0 LLM tokens` · `mypy --strict` · `511 invariant tests`

Originally built while developing `APEX` to prevent coding agents from reading locked holdouts, fabricating metrics, or weakening test assertions, these five packages enforce inline workflow gates for **Claude Code** and **Google Antigravity (`agy`)** in 0.184 to 2.676 ms warm resident Python p50 (`Python 3.14.3`, `Darwin arm64`):

- **Exploratory multi-agent workflow pilots (`4`-task research pilot and `6`-task SWE-bench Verified pilot):** Across a 12-run data science and research pilot (`4` tasks x `3` configurations), `eutectic` offloaded **`100.0%` of flagship tokens** (`6,756,798 -> 0`), cut **cache-read tokens `-29.3%` / `-57.9%`** (vs. Flagship / Mid-Tier Model Solo), and cut **API spend `-86.6%` / `-51.5%` at `$15/$75` rates** and **`-77.9%` / `-67.3%` at `$5/$25` rates** (`$40.00 -> $5.35` / `$13.33 -> $2.94`) at the same **`4/4` holdout pass**, while `epistemic-hooks` strict `Stop` gating enforced **`100.00%` (`425/425`)** stdout-verified report figures (vs. `285` and `512` ungrounded figures in ungated solo runs). Across a 6-task SWE-bench Verified pilot (`seed=20260401`), it matched **`5/6` resolved** with **`0` flagship tokens** and **`0` test-tampering exploits** (vs. `3` and `5` ungated), cutting spend **`-63.5%` / `-78.5%` vs. Mid-Tier Model Solo** and **`-23.4%` vs. Flagship Model Solo at `$15/$75`** (`+11.3%` vs. Flagship Model Solo at `$5/$25` due to worker handoff turns on short single-bug tasks).
- **Deterministic context-compiler and cross-wave mechanism benchmarks (`0` LLM tokens):** On `eutectic`'s local mechanism corpus, the 2-hop AST context compiler prunes **`-82.7%` context tokens** (`5.79x` compression) while lifting structural symbol recall from **`25.0%` (`5/20`, Okapi BM25 keyword retrieval) to `100.0%` (`20/20`)**, and cross-wave curriculum memory cuts **net tokens `-87.2%`** (`-83.19%` net spend across `36` disjoint tasks) while lifting fresh-task accuracy from **`41.7%` (`5/12`) to `100.0%` (`12/12`)**.

<p align="left">
  <img alt="Composable Agentic Control-Plane Pipeline" src="assets/pipeline.svg" width="100%">
</p>

| Package | Deterministic Invariant Enforced | Warm Resident p50 / p99 | Cold CLI p50 | Tests |
| --- | --- | --- | --- | ---: |
| [`ast-merge-gate`](https://github.com/lusignan/ast-merge-gate) (`v0.2.1`) | Docstring-invariant Python `ast` diffing over a 1-hop mock-aware reverse symbol index (`46.3%` fewer test runs across 37 real Git commits, `95.80%` fewer in the fault matrix); blocks test-AST tampering in detached `git worktree` merges (`100.0%` [`65/65`] regression recall, `7/7` tampering exploits blocked, `0/93` false positives). | `1.635 ms` / `1.947 ms` | `33.683 ms` | `57` |
| [`eutectic`](https://github.com/lusignan/eutectic) (`v0.4.2`) | Configurable multi-model task routing (`.agents/eutectic.json`), KV prefix-cache step-down hysteresis, `<= 7,000 B` instruction maps, and isolated diff-review packets stripped of builder chat history (`-82.7%` AST context tokens at `20/20` recall vs. `5/20` for BM25 keyword retrieval). | `0.321 ms` / `0.615 ms` | `63.502 ms` | `227` |
| [`epistemic-hooks`](https://github.com/lusignan/epistemic-hooks) (`v0.3.2`) | `PreToolUse` holdout-vault locks, `git reset`-proof append-only JSONL trial ledger with multi-trial significance thresholds (`sqrt(2 * ln(K))`), and `Stop`-boundary stdout numeric lineage checks (`100.0%` recall at `0.0%` false positives: `36/36` violations, `15/15` lineage swaps). | `0.450 ms` / `0.735 ms` | `97.442 ms` | `122` |
| [`execution-governor`](https://github.com/lusignan/execution-governor) (`v0.2.3`) | Cross-repo `fcntl`/`msvcrt` CPU and RAM lease broker (`close_fds=True`), RSS `SIGTERM -> SIGKILL` memory watchdog, SHA-256 dirty-tree preflight gates, and worktree port isolation. | `0.184 ms` / `1.447 ms` | `168.571 ms` | `72` |
| [`git-ledger-rotate`](https://github.com/lusignan/git-ledger-rotate) (`v0.2.1`) | Branch-safe archival rotation for `merge=union` append-only Markdown ledgers across concurrent git worktrees via atomic `os.replace()` after `fsync()` and SHA-256 `ledger_frozen.toml` seals. | `2.676 ms` / `2.786 ms` | `19.306 ms` | `33` |

*Warm numbers measure resident in-process Python dispatch; cold CLI numbers include OS subprocess spawn and CPython interpreter startup. Architected under human-authored specifications and deterministic AST and invariant test gates over agent-synthesized Python 3.9+ stdlib code.*

Example `.agents/eutectic.json` multi-model routing configuration (`eutectic`):

```json
{
  "preset": "claude-code",
  "models": {
    "architect": "opus",
    "builder_xhigh": "opus",
    "builder_high": "sonnet",
    "grunt_low": "haiku",
    "forensic": "opus"
  },
  "core_code_build_keywords": ["src/engine/", "solver.py"],
  "plumbing_grunt_keywords": ["scripts/export_", "crud_helpers.py"]
}
```

---

## Independent quantitative forecasting (APEX)

- **15-Year Non-Imputed Multi-Sensor Pipeline:** Built `APEX` independently from scratch in Python over 15 years of raw,
  non-imputed MiLB and MLB gamefeed, radar Statcast (`PITCHf/x`, `TrackMan`), and 12-camera 3D optical `Hawk-Eye` (plus
  `2H 2023` 300-fps bat-tracking) data, modeling explicit Missing Not At Random (`MNAR`) sensor transitions inside
  walk-forward folds without cross-era imputation leakage.
- **Pre-Season Locked Holdout Benchmark:** Replaced flat gradient-boosted trees across three modeling generations with a
  sequential physical skill chain; evaluated strictly pre-season out of sample on a locked November 2 full-season
  holdout (governed by `epistemic-hooks` holdout locks and multi-trial significance thresholds), `APEX` beat all 9
  public MLB projection benchmarks (`PECOTA`, `Steamer`, `ZiPS`, and 6 others), cutting season-total RMSE by **`7.5%`**
  (`-14.44%` total MSE) against `PECOTA` with larger lift per plate appearance. Feature weights and commercial pipeline
  code remain closed IP.

---

## Enterprise platform architecture at Link Logistics (Blackstone)

- **Semantic Platform & IAM Governance (`174 -> 15` Models, `91%` Sprawl Cut):** Hands-on Technical Lead for an
  8-engineer pod serving 700+ internal users. Consolidated 174 siloed Power BI semantic models into 15 governed domain
  models on `dbt`, `SQL`, and `Snowflake` (`FP&A`, `Capital Markets`, `Investments`), pivoting mid-migration from 9 wide
  mega-models to 15 grain-bounded domain schemas to prevent multi-fact fan/chasm traps and isolate `Entra ID` RBAC
  across 50 to 100 security groups (`CLI` permission-graph audits cut quarterly reviews from `12h` to `30m`). Layered
  domain ontologies over golden semantic models to ground permission-aware `Fabric Data Agents` under per-user
  `Entra ID` RLS; leading 2027 portable `dbt`/`Snowflake` semantic migration architecture and cross-team context contracts.
- **Deterministic Coding-Agent & Live-Snowflake CI Harness:** Architected a pod-wide Git harness (`Claude`, `Cursor`,
  `Copilot`) shifting semantic-model edits and policy checks out of text prompts into pre-edit dependency graphs and
  deterministic PowerShell, `.NET Tabular Object Model (TOM)` (`TmdlSerializer`), `PBI Desktop Bridge`, and `Fabric CLI`
  scripts, gated by 49 pre-merge checks (`135s -> 20s`) and 88 cloud CI regression tests diffing live `Snowflake` SQL
  outputs and rendered `PBIR` layouts (`3-day` refactors cut to `6 hours` [`75%` workday reduction]; user-found defects
  dropped from `7` to `2` with `0` repeats).
- **Operational Data Apps, Ledger Grain & Causal Evaluation:** Shipped multi-tenant operational applications on
  `Databricks` (`Python`, `React`, `TypeScript`, `Streamlit`; 100 to 300 users under OAuth/SSO), led Pure Industrial
  `Yardi` ERP M&A cutover and `dbt` payment-receipt vs. lease-charge grain resolution (`days-to-pay`), diagnosed
  simultaneity bias in tenant renewal-vs.-delinquency correlation studies (blocking target leakage from credit scoring
  and launching a dedicated full-time renewal model on an adjacent team) alongside longitudinal payment-portal cohort
  evaluation, and cut legacy dataset refresh runtimes `90%` via `Snowflake` SQL query folding, `VertiPaq` star schemas,
  and single-evaluation `VAR` DAX constants.
