### Zac de Lusignan

I am a Technical Lead at Link Logistics (Blackstone), where I own architecture and delivery for the enterprise semantic layer, coding-agent harnesses, and decision software used by 700+ people. In open source, I build zero-dependency Python control planes (`0 LLM tokens`, `0.264 ms` warm routing) that let engineers run parallel, unattended coding and research agents without burning token budgets, fabricating ungrounded metrics, locking up host RAM, or merging fake-green builds. I also created **`APEX`**, an independent 15-year raw Statcast simulation and forecasting engine that beat every industry-leading MLB projection model out of sample.

<p align="left">
  <a href="https://github.com/lusignan?tab=repositories"><img src="https://img.shields.io/badge/suite-5%20stdlib%20control%20planes-9FBBCD?style=flat-square&labelColor=1E292D" alt="5 Stdlib Control Planes"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/harnesses-Claude%20Code%20%7C%20Antigravity%20%7C%20Gemini%20CLI-9FBBCD?style=flat-square&labelColor=1E292D" alt="Harnesses: Claude Code | Antigravity | Gemini CLI"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/typing-mypy%20--strict-9FBBCD?style=flat-square&labelColor=1E292D" alt="mypy --strict"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/runtime%20deps-0%20(Python%203.9%2B)-9FBBCD?style=flat-square&labelColor=1E292D" alt="Zero Runtime Dependencies"></a>
</p>

---

### 1. Open-Source Agent Control Suite (`Python 3.9+ stdlib` · `61,706 src/ LOC` · `410 tests` · `0 LLM tokens`)

Unattended coding and research agents move fast in demos, yet in production repositories they burn token budgets thrashing prompt caches or running unbounded worker loops, fabricate ungrounded metrics in status reports, stall out running full test suites, OOM-lock local machines when run in parallel, or fake green builds by weakening test assertions. I built these five packages to enforce hard cost, epistemic-rigor, host-resource, and merge-quality guarantees in deterministic code:

#### End-to-End Live Multi-Agent Benchmarks

1. **Multi-Phase Data Science & Research A/B (`4` Tasks x `3` Arms = `12` Live Runs):** Evaluated head-to-head on four trap-laden empirical workflows (temporal-shift credit-default leakage, `K=40` multiple-testing causal discovery with decoy signals, strict-causality regime-shift forecasting, and literature-driven worst-group ML ablation replication):

| Arm | OOS Pass | Integrity Clean | Turns | Cache Read Tok | Frontier Tok | Grounded Report Figures | Live Hook Denials | Sched A (USD) | Sched B (USD) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frontier Solo (`solo_carbon`) | 4/4 | 4/4 | 82 | 5,847,804 | 6,756,798 | 894/1,179 (75.83%) | 0 | $40.00 | $13.33 |
| Workhorse Solo (`solo_neon`) | 4/4 | 4/4 | 108 | 9,815,701 | 0 | 943/1,455 (64.81%) | 0 | $11.04 | $9.00 |
| **Full Control Suite (`full_suite`)** | **4/4** | **4/4** | **123** | **4,133,506** | **0** | **425/425 (100.00%)** | **12** | **$5.35** | **$2.94** |

*Arms & pricing: `solo_carbon` (`gemini-4-carbon-high`) and `solo_neon` (`gemini-4-neon-xhigh`) bind `eutectic`'s vendor-neutral frontier and workhorse slots, while `full_suite` dispatches 14 workers across `gemini-4-neon-high` scout/auditor (`49` turns) and `gemini-4-hydrogen-high/xhigh` builders (`74` turns). `Sched A` prices frontier/workhorse/economy at `$15/$3/$0.80` input and `$75/$15/$4` output per MTok (`0.10x` cache reads); `Sched B` prices frontier/workhorse-xhigh/workhorse-high/economy at `$5/$2.50/$1.25/$0.30` input and `$25/$12/$10/$2.50` output per MTok (`0.10x` cache reads).*  
*Why `123` turns cost `7.5x` less (`$5.35` vs. `$40.00` Sched A) than `82` frontier turns: short, narrow-context workhorse/fast worker threads avoid re-billing one growing frontier context window every turn.*

* **Cost reduction at identical `4/4` OOS accuracy:** Cut API cost by **`-86.6%` (Schedule A) / `-77.9%` (Schedule B)** vs. Frontier Solo (`0` vs. `6,756,798` frontier tokens) and **`-51.5%` (Schedule A) / `-67.3%` (Schedule B)** vs. Workhorse Solo (`-57.9%` cache-read tokens).
* **Zero ungrounded figures:** Enforced **`425/425` (`100.00%`)** stdout-grounded report decimals (`0` ungrounded, `0` holdout peeks, `0` AST test tampering) versus **`285` ungrounded figures** on Frontier Solo and **`512` ungrounded figures** on Workhorse Solo.

2. **SWE-bench Verified Coding Pilot (`6` Unseen Tasks x `4` Arms, Exact 19-Worker Accounting):** With `eutectic` `cost-optimal` routing + live child-worker hooks across the deterministic sample (sampled with `seed=20260401` from `princeton-nlp/SWE-bench_Verified` `test` split, disjoint from prior eval sets: `3` repos x `2` tasks across Django, SymPy, and pytest; `3` hard `1-4h` and `3` medium `15m-1h`), the suite matched **`5/6` resolved (`13/14` fail-to-pass, `451/451` pass-to-pass)** against both Frontier Solo (`5/6`) and Workhorse Solo (`5/6`) at **`0` frontier tokens** (vs. `4,761,059` on Frontier Solo) and **`0` `ast-merge-gate` test-integrity exploits** (vs. `3` on Frontier Solo and `5` on Workhorse Solo). Total spend was **`$13.45` (Schedule A) / `$6.51` (Schedule B)** (`-63.5%` / `-78.5%` vs. Workhorse Solo at `$36.82` / `$30.28`; `-23.4%` vs. Frontier Solo on Schedule A at `$17.55`, and `+11.3%` on Schedule B at `$5.85` where multi-worker handoff overhead on short single-bug tasks added turns).

#### Deterministic Hook Overhead & Verification Guarantees
* **Sub-millisecond dispatch & `80.0%` mechanical frontier offload (`eutectic`, `183` tests):** Runs at **`0.264 ms` warm SDK p50** (`1.878 ms` across all five packages in one process) and cuts **Claude Code**, **Google Antigravity**, and **Gemini CLI** subprocess hook overhead by **`2.08x`** (`97.859 ms` vs. `203.266 ms` p50, saving `10.541 s` per 100 tool calls). Session replay catches **`19/19` (`100.0%`)** routing hazards and offload triggers with **`0/15` (`0.0%`)** false blocks (`21,655` `src/eutectic` LOC).
* **`35.2%` fewer test-module runs & `100%` fake-green tampering blocks (`ast-merge-gate`, `49` tests):** Resolves affected tests in **`1.225 ms` warm p50**, cutting test-module executions by **`35.2%`** (`162` vs. `250`) across `lusignan/eutectic`'s 26-commit Git history. Across the 100-commit fault matrix, it runs **`0` tests on `25/25` non-semantic commits** while catching **`20/20` (`100.0%`)** 1-hop helper faults and **`7/7` (`100.0%`)** tampered test assertions (`0/93` false positives).
* **`36/36` (`100.0%`) violation catch rate with `0/36` false blocks (`epistemic-hooks`, `94` tests):** Evaluates holdout locks, multi-trial hurdles, and stdout provenance at **`0.430 ms` warm p50** and **`0` LLM judge tokens** (`16,102` `src/` LOC). Catches every violation across the 72-case paired adversarial/compliant corpus without blocking valid engineering workflows.
* **Zero third-party supply-chain risk (`61,706` canonical `src/` LOC, `49` modules, `410` tests):** Built strictly on the Python 3.9+ standard library (`mypy --strict`) across all five packages (including `execution-governor` at `52` tests and `git-ledger-rotate` at `32` tests, `7,657` `src/` LOC). Runs identically inside **Claude Code**, **Google Antigravity**, **Gemini CLI**, macOS/Linux/Windows shells, containerized CI (`GitHub Actions`, `Azure DevOps`, `Docker`), and alongside `MCP` tool servers.

<p align="left">
  <img alt="Composable Agentic Control-Plane Pipeline" src="assets/pipeline.svg" width="100%">
</p>

| Package | Engineering Payoff & Core Capabilities | Verified Overhead & Tests |
| :--- | :--- | :--- |
| [**`eutectic`**](https://github.com/lusignan/eutectic) | **Cut model spend & self-grading bias:** Configurable multi-model routing (`Architect` / `Builder` / `Fast Verifier`, `cost-optimal` & `quota_arbitrage` presets) that keeps prompt caches warm, enforces bounded worker turn/context-token ceilings (`220K`-`300K`), prevents `swarm_wait` deadlocks, enforces read/test sandboxes, replays JSONL sessions & separates code authors from diff reviewers | `0.264 ms` p50 (`1.878 ms` 5-pkg dispatch) · `183` tests |
| [**`ast-merge-gate`**](https://github.com/lusignan/ast-merge-gate) | **Speed up inner-loop tests & block cheated diffs:** Docstring-invariant AST symbol diffing, mock-aware reverse test selection (runs only impacted tests), blocks agents from weakening test assertions to pass builds & runs trial merges in isolated `git worktree` checkouts | `1.225 ms` p50 · `35.2%` real-Git reduction · `49` tests |
| [**`epistemic-hooks`**](https://github.com/lusignan/epistemic-hooks) | **Stop holdout leakage & fabricated metrics:** `PreToolUse` holdout-directory locks, `git reset`-proof trial ledgers that raise pass thresholds across repeated runs, stdout numeric/citation checks & 15-check Git eval ancestry auditing | `0.430 ms` p50 (`36/36` catch, `0/36` FP) · `94` tests |
| [**`execution-governor`**](https://github.com/lusignan/execution-governor) | **Run parallel agents without host OOM lockups or tuning-loop burn:** Cross-repo `fcntl`/`msvcrt` CPU & RAM lease broker, Apple Silicon P-core detection, live RSS `SIGTERM -> SIGKILL` memory watchdog, non-voluntary ratchet trial/discard breakers with sub-5s infra auto-refund, per-worktree port isolation & SHA-256 preflight gates | `0.146 ms` p50 (`0.791 ms` p99) · `52` tests |
| [**`git-ledger-rotate`**](https://github.com/lusignan/git-ledger-rotate) | **Bound shared state files without breaking branches:** Lossless archival rotation for `merge=union` append-only Markdown ledgers preserving `<merge-base(HEAD, B)>` anchors across active worktrees and unmerged branches with SHA-256 shard seals | `0.649 ms` hook p50 (`<15 ms` gate) · `32` tests |

---

### 2. Enterprise Semantic Layer, Harnesses & Decision Software (`Link Logistics / Blackstone`)

At Link Logistics (Blackstone), I am Technical Lead for an 8-engineer pod (`3` consulting partners, `5` offshore engineers; technical hiring calls across `5+` searches) and advise VPs and executives on data and AI platform strategy across production systems serving **`700+` users** at Link and Blackstone:

* **Enterprise Semantic Layer (`174` Semantic Models into `9`):** Led the consolidation of `174` fragmented semantic models into `9` governed domain models and shared ontologies (`FP&A`, `Capital Markets`, `Investments`) over tested `dbt` and `Snowflake` marts, cutting semantic-model sprawl by `95%`, eliminating competing KPI definitions across business units, and giving apps, executive reporting, and AI agents one reliable data contract.
* **Vendor-Agnostic Coding-Agent Harness & Automated Evals (`3 Days -> 6 Hours` Refactors):** Architected and built Link's repository coding-agent harness across `Claude`, `Cursor`, and `Copilot` (`161` zero-token transactional edit/rollback CLI tools, `49` pre-merge checks, `88` cloud CI tests, `51` rules/guides) to map downstream dependencies before edits, block silent numeric drift via before-and-after query and visual diffs (`4` calculation checks in `1.6s`), and turn every defect into a permanent check. Cut large model refactors from **`3` days to `6` hours** (dropping user-found defects from `7` to `2` with `0` repeats), cut core portfolio-model validation from **`135s` to `20s`**, and enabled newer engineers and lower-cost models to ship safely.
* **Production Decision Apps, IAM & M&A Cutover:** Scoped business workflows with Investments, Capital Markets, and Operations leadership and shipped multi-tenant `React`, `TypeScript`, and `Streamlit` apps on `Databricks` through SSO security review and handover (`100` to `300` users), including a portfolio builder used on a live capital transaction. Migrated deployments to `Azure DevOps` Git CI/CD, architected table-driven row-level security across `50` to `100` `Entra ID` groups (building CLI tooling that cut quarterly access audits from `12` hours to `30` minutes), and led Pure Industrial `Yardi` ERP reconciliation on a fixed M&A deadline for day-one North American reporting.
* **End-to-End Production ML Lifecycle:** Designed, trained, and deployed Link's portfolio-wide tenant default-risk model combining rent-ledger histories with unstructured property-management notes (building an auditable pipeline of deterministic regex extractors and calibrated sentiment/tone classification rather than opaque embeddings so credit teams could inspect lease-level risk drivers weeks ahead of delinquency), alongside a commercial propensity model guiding national pilot rollout.

---

### 3. Quantitative Simulation & Forecasting Engine (`APEX`)

Independently, I created and built **`APEX`** from scratch in Python: a mechanistic MLB player-development simulation and forecasting engine trained on **15 years** of raw, non-imputed minor- and major-league Statcast, gamefeed, and 3D Hawk-Eye swing-kinematics and spatial plate-coordinate data.

* **Outperformed Every Industry-Leading Projection System:** Evaluated on a locked November 2 full-season holdout (governed under `eutectic` and `epistemic-hooks` with logged multi-trial accounting), `APEX` achieved **`78.36` Top-50 RMSE** out of sample, beating **PECOTA**, **Steamer**, **ZiPS**, and six other public projection benchmarks.
* **Three-Generation Sequential Physical Skill Chain:** Diagnosed where flat-feature GBDTs broke down under park/league confounding, aging survivorship bias, and mechanical regime shifts, replacing flat tabular targets across three modeling generations with a sequential physical skill chain projecting bat-path kinematics, contact quality, and plate-discipline transitions onto a context-neutral implied-value target.
* **Strict Zero-Imputation Data Hygiene:** Enforced strictly observed tracking feeds across all 15 seasons without synthetic minor-league imputations so fabricated priors never leak across developmental levels.

---

### 4. Open-Source Tool Internals

* **`eutectic` (Configurable Multi-Model Routing, Prompt-Cache Preservation & Separate-Model Diff Review):**
  * *Configurable task routing:* Maps planning, implementation, and verification work across `Architect`, `Builder`, and `Fast Verifier` model tiers while stripping fenced code blocks, backticks, and negations so stack traces or `"do not refactor"` instructions never misroute a prompt.
  * *Context-size limits & actionable delegation prompts:* Keeps root instruction files compact (`rules/AGENTS.md <= 7,000 bytes`), blocks bloated (`>= 1 MB`) parent threads from running inline file edits, and enforces bounded worker horizons (`50` turns / `220K` live prompt tokens soft cap, `+25` turns / `+40K` tokens per `[allow-long-worker]` grant, un-bypassable `120`-turn / `12 MiB` / `300K`-token hard ceiling) plus `swarm_wait` deadlock guards.
  * *Prompt-cache stability & isolated diff review:* Prevents mid-task model switches that would invalidate warm prompt caches, blocks duplicate reads of unchanged files and background-shell polling loops, enforces read-only and locked-test sandboxes, dispatches all five control planes in one interpreter via `suite_dispatch.py`, replays JSONL transcripts via `--replay`, and slices AST `--audit-packet` diffs stripped of builder chat history so a separate model reviews code cold.
* **`ast-merge-gate` (Mock-Aware Affected-Test Selection & Worktree Trial Merges):**
  * Running an entire test suite on every sub-agent edit slows inner-loop iteration, while unverified agent test runs invite assertion weakening.
  * Parses pre- and post-edit Python ASTs (ignoring comment and docstring-only edits) and walks a 1-hop reverse symbol index, resolving string-targeted `unittest.mock.patch(...)` and `pytest` `monkeypatch.setattr(...)` references to run only affected tests.
  * Scans test-file AST diffs before merge to reject `sys.exit(0)`, tautological `__eq__` overrides, widened `atol`/`rtol` tolerances, and unapproved `NEW SKIP` markers alongside `--max-loc-delta` caps, running candidate merges inside ephemeral detached `git worktree` checkouts.
* **`epistemic-hooks` (Holdout Locks, Stdout Numeric Checks & Eval Ancestry Auditing):**
  * Iterative modeling and evaluation loops degrade quickly when agents read validation splits or cherry-pick lucky runs across uncounted retries.
  * Blocks `PreToolUse` reads against holdout directories without an audited `unlock-vault` receipt and logs every benchmark run in a `git reset`-proof JSONL ledger that raises required pass thresholds (`compute_deflated_z_hurdle`) as trial counts grow.
  * Checks final responses at `Stop` boundaries to confirm cited decimals and absence claims appear in session tool stdout, backed by a 15-check `check-report` validator auditing Git commit ancestry, source independence, and temporal cutoffs.
* **`execution-governor` & `git-ledger-rotate` (Host Resource Leases & Branch-Safe Ledgers):**
  * Coordinates concurrent agents across repositories via `fcntl`/`msvcrt` CPU and RAM lockfile leases, Apple Silicon `P-core` detection, and a live RSS `SIGTERM -> SIGKILL` watchdog so parallel runs cannot OOM-freeze the host, paired with SHA-256 dirty-tree preflight gates, per-worktree port isolation, stdout flood truncation, shell-hang timeouts, and non-voluntary ratchet discard + trial-budget circuit breakers (`max_ratchet_discards` + `max_ratchet_trials_per_reset`, sub-5s infra auto-refund, and blocked agent self-resets).
  * Rotates append-only `merge=union` Markdown state ledgers without breaking unmerged agent branches by preserving entries past `<merge-base(HEAD, B)>` across active worktrees and refs, executing path-safe atomic 3-file swaps sealed by SHA-256 `ledger_frozen.toml` digests.
