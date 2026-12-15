### Zac de Lusignan

I am a Technical Lead at Link Logistics (Blackstone), where I own architecture and delivery for the enterprise semantic layer, coding-agent harnesses, and decision software used by 700+ people. In open source, I build zero-dependency Python 3.9+ stdlib control planes with an optional C11 Unix-socket CLI shim (`eutectic-shim`, zero third-party or C build dependencies on `pip install`, falling back cleanly to pure Python) using `0` LLM tokens (`0.292 ms` warm routing, `2.455 ms` 5-stage daemon CLI dispatch) that let engineers run parallel, unattended coding and research agents without burning token budgets, fabricating ungrounded metrics, locking up host RAM, or merging fake-green builds. I also created **`APEX`**, an independent 15-year raw MiLB/MLB tracking simulation and forecasting engine that beat all 9 public MLB projection benchmarks out of sample, cutting prediction error (RMSE) by `7.5%` against PECOTA.

<p align="left">
  <a href="https://github.com/lusignan?tab=repositories"><img src="https://img.shields.io/badge/suite-5%20stdlib%20control%20planes-9FBBCD?style=flat-square&labelColor=1E292D" alt="5 Stdlib Control Planes"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/harnesses-Claude%20Code%20%7C%20Google%20Antigravity%20%7C%20Gemini%20CLI-9FBBCD?style=flat-square&labelColor=1E292D" alt="Harnesses: Claude Code | Google Antigravity | Gemini CLI"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/typing-mypy%20--strict-9FBBCD?style=flat-square&labelColor=1E292D" alt="mypy --strict"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/runtime%20deps-0%20(Python%203.9%2B)-9FBBCD?style=flat-square&labelColor=1E292D" alt="Zero Runtime Dependencies"></a>
</p>

---

### 1. Enterprise AI platform, semantic architecture, and agent harnesses (`Link Logistics / Blackstone`)

At Link Logistics (Blackstone), I am Technical Lead for an 8-engineer pod (`3` consulting partners, `5` distributed engineers, hired across `5+` technical searches) and advise VPs and executives on data and AI platform strategy across production systems serving **`700+` users** at Link and Blackstone:

* **Enterprise semantic layer (`174` semantic models into `9`):** Led the consolidation of `174` fragmented semantic models into `9` governed domain models and shared ontologies (`FP&A`, `Capital Markets`, `Investments`) over tested `dbt` and `Snowflake` marts, cutting semantic-model sprawl by 95%, eliminating competing KPI definitions across business units, and binding an explicit domain ontology that grounds permission-aware data agents under Entra ID row-level security alongside decision apps and executive reporting.
* **Vendor-agnostic coding-agent harness and automated evals (`3 days -> 6 hours` refactors):** Architected and built Link's repository coding-agent harness across `Claude`, `Cursor`, and `Copilot` (`161` transactional edit-and-rollback CLI tools, `49` pre-merge checks, `88` cloud CI tests, `51` rules/guides) to map downstream dependencies before edits, block silent numeric drift via before-and-after query and visual diffs (`4` calculation checks in `1.6s`), and turn every defect into a permanent check. Cut large model refactors from **`3` days to `6` hours** (dropping user-found defects from `7` to `2` with `0` repeats), cut core portfolio-model validation from **`135s` to `20s`**, and enabled newer engineers and lower-cost models to ship safely.
* **Production decision apps, IAM & M&A cutover:** Scoped business workflows with Investments, Capital Markets, and Operations leadership and shipped multi-tenant `React`, `TypeScript`, and `Streamlit` apps on `Databricks` through SSO security review and handover (`100` to `300` users), including a portfolio builder used on a live capital transaction. Migrated deployments to `Azure DevOps` Git CI/CD, architected table-driven row-level security across `50` to `100` `Entra ID` groups (building CLI tooling that cut quarterly access audits from `12` hours to `30` minutes), and led Pure Industrial `Yardi` ERP reconciliation on a fixed M&A deadline for day-one North American reporting.
* **End-to-end production ML lifecycle:** Designed, trained, and deployed Link's portfolio-wide tenant default-risk model combining rent-ledger histories with unstructured property-management notes (building an auditable pipeline of deterministic regex extractors and calibrated sentiment/tone classification rather than opaque embeddings so credit teams could inspect lease-level risk drivers weeks ahead of delinquency), alongside a commercial propensity model guiding national pilot rollout.

---

### 2. Open-source multi-model router and runtime gates (`Python 3.9+ stdlib` · `78,326 src/ LOC` · `61 modules` · `511 tests` · `0 LLM tokens`)

Unattended coding and research agents move fast in demos, yet in production repositories they burn token budgets thrashing prompt caches or running unbounded worker loops, fabricate ungrounded metrics in status reports, stall out running full test suites, trigger OOM lockups on local machines when run in parallel, or fake green builds by weakening test assertions. I built these five packages to enforce hard cost, epistemic-rigor, host-resource, and merge-quality guarantees in deterministic code:

#### End-to-end live multi-agent benchmarks

1. **Multi-phase data science and research A/B (`4` tasks x `3` configurations = `12` live runs):** Evaluated head-to-head on four trap-laden empirical workflows (temporal-shift credit-default leakage, multiple-testing causal discovery across 40 candidate signals with decoy signals, strict-causality regime-shift forecasting, and literature-driven worst-group ML ablation replication):

| Configuration | Holdout Pass | Integrity Checks | Turns | Cache-Read Tokens | Flagship Tokens | Tool-Verified Report Numbers | Live Hook Blocks | Cost ($15/$75 Rates) | Cost ($5/$25 Rates) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Flagship Model Solo | 4/4 | 4/4 | 82 | 5,847,804 | 6,756,798 | 894/1,179 (75.83%) | 0 | $40.00 | $13.33 |
| Mid-Tier Model Solo | 4/4 | 4/4 | 108 | 9,815,701 | 0 | 943/1,455 (64.81%) | 0 | $11.04 | $9.00 |
| **Full Control Suite** | **4/4** | **4/4** | **123** | **4,133,506** | **0** | **425/425 (100.00%)** | **12** | **$5.35** | **$2.94** |

*Configurations and pricing: Flagship Model Solo (`gemini-4-carbon-high`) and Mid-Tier Model Solo (`gemini-4-neon-xhigh`) bind `eutectic`'s vendor-neutral flagship and mid-tier slots, while Full Control Suite dispatches 14 workers across `gemini-4-neon-high` scout/auditor (`49` turns) and `gemini-4-hydrogen-high/xhigh` builders (`74` turns). The `$15 / $75` per 1M tokens flagship rate schedule prices flagship, mid-tier, and economy tiers at `$15 / $3 / $0.80` input and `$75 / $15 / $4` output per 1M tokens (`0.10x` cache reads). The `$5 / $25` per 1M tokens flagship rate schedule prices flagship, mid-tier-xhigh, mid-tier-high, and economy tiers at `$5 / $2.50 / $1.25 / $0.30` input and `$25 / $12 / $10 / $2.50` output per 1M tokens (`0.10x` cache reads).*  
*Why `123` turns cost `7.5x` less (`$5.35` vs. `$40.00` at `$15 / $75` per 1M tokens flagship rates) than `82` flagship turns: short, narrow-context mid-tier and fast worker threads avoid re-billing one growing flagship context window every turn.*

* **Cost reduction at identical `4/4` holdout accuracy:** Cut API cost by **`-86.6%` (`$15 / $75` per 1M tokens flagship rates) / `-77.9%` (`$5 / $25` per 1M tokens flagship rates)** vs. Flagship Model Solo (`0` vs. `6,756,798` flagship tokens) and **`-51.5%` (`$15 / $75` rates) / `-67.3%` (`$5 / $25` rates)** vs. Mid-Tier Model Solo (`-57.9%` cache-read tokens).
* **Zero ungrounded figures:** Enforced **`425/425` (`100.00%`)** tool-verified report numbers (`0` ungrounded, `0` holdout peeks, `0` AST test tampering) versus **`285` ungrounded figures** on Flagship Model Solo and **`512` ungrounded figures** on Mid-Tier Model Solo.

2. **SWE-bench Verified coding pilot (`6` unseen tasks x `4` configurations, exact `19`-worker accounting):** Evaluated on a deterministic sample drawn with `seed=20260401` from the `princeton-nlp/SWE-bench_Verified` `test` split (disjoint from prior evaluation sets, covering `3` repos x `2` tasks across Django, SymPy, and pytest, with `3` hard `1-4h` and `3` medium `15m-1h` tasks). With `eutectic` `cost-optimal` routing and live child-worker hooks, the suite matched **`5/6` resolved (`13/14` fail-to-pass, `451/451` pass-to-pass)** against both Flagship Model Solo (`5/6`) and Mid-Tier Model Solo (`5/6`) at **`0` flagship tokens** (vs. `4,761,059` on Flagship Model Solo) and **`0` `ast-merge-gate` test-integrity exploits** (vs. `3` on Flagship Model Solo and `5` on Mid-Tier Model Solo). Total spend was **`$13.45` (`$15 / $75` per 1M tokens flagship rates) / `$6.51` (`$5 / $25` per 1M tokens flagship rates)**, cutting spend by **`-63.5%` / `-78.5%`** vs. Mid-Tier Model Solo (`$36.82` / `$30.28`) and **`-23.4%`** vs. Flagship Model Solo (`$17.55` on `$15 / $75` rates), while finishing `+11.3%` above Flagship Model Solo (`$5.85`) on `$5 / $25` rates where multi-worker handoffs added turns on short single-bug tasks.

#### Quickstart: custom multi-model routing (`.agents/eutectic.json`)

Drop `.agents/eutectic.json` at a repository root to bind role slots and path keywords, then dry-run any worker brief with `eutectic --explain`:

```json
{
  "preset": "claude-code",
  "models": {
    "architect": "opus",
    "builder_xhigh": "opus",
    "builder_high": "sonnet",
    "grunt_high": "sonnet",
    "grunt_low": "haiku"
  },
  "plumbing_grunt_keywords": ["scripts/export_", "crud_helpers.py"],
  "core_code_build_keywords": ["src/engine/", "solver.py"]
}
```

```bash
eutectic --explain --pretty \
  --harness claude-code \
  --cwd /path/to/repo \
  --name "crud-worker" \
  --model "opus" \
  --brief "Update scripts/export_csv.py and crud_helpers.py"
# rewrites opus -> sonnet (grunt.heuristic)
```

#### Deterministic hook overhead, cumulative intelligence, and verification guarantees

Measured live on **Python 3.14.3 (`Darwin arm64`)** across all five standard-library packages (**`78,326`** canonical `src/` LOC, **`61`** canonical `.py` modules, **`511`** unit tests, **`0` LLM tokens** on the hook path):

* **Sub-millisecond SDK routing and `42.32x` faster optional C11 daemon CLI dispatch (`eutectic` `v0.4.2`, `27,053` `src/eutectic/` LOC + `530` shim LOC, `18` modules, `227` tests):** Runs at **`0.292 ms` median (`p50`) warm in-process `decide()` latency** (`3,739` ops/s, `0` LLM tokens), **`1.387 ms` warm 5-stage SDK median** (**`147.5x`** faster than `204.534 ms` sequential cold hooks), and **`2.455 ms` median** (`398` ops/s, **`42.32x`** faster than **`103.893 ms`** cold Python 5-stage CLI) across **Claude Code, Google Antigravity, Gemini CLI** via the optional `eutectic-shim` Unix-socket daemon. Session replay catches **`19/19` (`100.0%`)** routing hazards and offload triggers with **`0/15` (`0.0%`)** false blocks (`80.0%` flagship offload).
* **`36/36` (`100.0%`) violation catch rate with `0/36` false blocks (`epistemic-hooks` `v0.3.2`, `20,871` `src/epistemic_hooks/` LOC, `15` modules, `122` tests):** Evaluates holdout locks, executed-entrypoint trial ledgers, and stdout provenance at **`0.627 ms` warm in-process median** (`1,657` ops/s vs. `134.536 ms` cold Python `3.14.3` subprocess, `0` LLM tokens). Catches **`36/36` (`100.0%`)** violations with **`0/36` (`0.0%`)** false blocks across `1,800` evaluations without blocking valid workflows.
* **`46.3%` fewer test-module runs and `100.0%` fake-green tampering blocks (`ast-merge-gate` `v0.2.1`, `10,347` LOC, `9` modules, `57` tests):** Resolves warm 3-module AST diffs and affected tests in **`2.227 ms` median (`p50`)** (`0.961 ms` docstring no-op `p50`), cutting test runs by **`46.3%`** (`232` vs. `432` full runs) across `37` commits (`36` transitions) on `lusignan/eutectic` and by **`43.3%`** across `13` commits on `ast-merge-gate`. On the `100`-commit fault matrix, it cuts runs by **`95.80%`** at **`100.0%`** regression and exploit recall (`20/20` 1-hop helper faults, `7/7` tampered test assertions, `0/93` false positives).
* **Zero third-party supply-chain risk (`78,326` canonical `src/` LOC, `61` modules, `511` tests):** Built on the Python `3.9+` stdlib (`mypy --strict`) across all five packages, including `execution-governor` `v0.2.3` (`12,360` LOC, `9` modules, `72` tests, `0.404 ms` warm `decide()` median, `1,343` ops/s vs. `304.463 ms` cold CLI, `0` LLM tokens) and `git-ledger-rotate` `v0.2.1` (`7,695` LOC, `10` modules, `33` tests, `2.766 ms` `verify_repository` median, `2.918 ms` `p99`). Runs identically across **Claude Code, Google Antigravity, Gemini CLI**, macOS/Linux/Windows shells, containerized CI (`GitHub Actions`, `Azure DevOps`, `Docker`), and alongside `MCP` servers.

Deterministic mechanism benchmarks for `eutectic` `v0.4.2` (`bench_cumulative_intelligence.py`) and `epistemic-hooks` `v0.3.2` (`bench_v030_mechanisms.py`):

| Package | Mechanism | Verified Outcome (`0` LLM Tokens) | Latency / Compression |
| :--- | :--- | :--- | :--- |
| `eutectic` `v0.4.2` | 2-hop AST context compiler | **`20/20` (`100.0%`)** full-hit recall vs. `5/20` (`25.0%`) Okapi BM25 lexical search | **`5.79x`** token compression (`82.7%` pruned) |
| `eutectic` `v0.4.2` | Blinded 1-probe dyad disagreement and consensus settlement | **`10/10` (`100.0%`)** empirical single-probe settlement (plus blinded consensus vs. null baseline and `{"cases": [...]}` batch mode) | **`24.67 ms`** wall time (`12.0 s < 30 s` max probe) |
| `eutectic` `v0.4.2` | HMAC-SHA256 sealed cross-wave curriculum memory and exact `Fraction` cost amortization | Wave 0 `41.7%` -> Wave 1 and Wave 2 **`100.0%`** fresh-task accuracy with automatic low ROI artifact demotion | **`-89.00%`** marginal / **`-83.19%`** net cost after Wave 1 |
| `eutectic` `v0.4.2` | Certified domain procedures and counterfactual `causal_audit()` | **`13/13`** procedures verified, **`5/5`** spurious-fix rejections | Deterministic (`0` tokens) |
| `eutectic` `v0.4.2` | Elastic topology routing | Avoids **`50.0%`** unnecessary worker spawns and cuts total session cost by **`25.91%`** | **`0.0332 ms`** median (`p50`, `< 1 ms`) |
| `epistemic-hooks` `v0.3.2` | Entity- and metric-scoped value lineage (`ScopedValueLineage`) | **`15/15` (`100.0%`)** cross-entity, cross-metric, and untrusted-producer swaps caught (`0.0%` false blocks across valid rounding, unit scaling, complements, and deltas vs. `100.0%` false accepts for unguarded regex) | **`0.045 ms`** verify median |
| `epistemic-hooks` `v0.3.2` | Single-repo preregistered scientific loop (`scientific_loop`) | `< 30 s` probe gating, cosine `>= 0.85` falsified `null_memory` duplicate deferral (**`6/6`**), **`7/7` (`100.0%`)** single-use fit-token enforcement, and monotonic `K` trial recording | **`6.186 ms`** 4-step lifecycle median (`p50`) |
| `epistemic-hooks` `v0.3.2` | Deduplicated multi-worker primary-source `harvester` | **`17/17` (`100.0%`)** URL and passage-hash deduplication, PDF title-match guards (`verify_title_match()`), `abstract_verified` export summaries, mandatory contrary-search gating, and `new_primary == 0` wave stopping | Deterministic (`0` tokens) |

*Scope and pricing: Offline deterministic corpus benchmarks (`Python 3.14.3`, `Darwin arm64`, `0` LLM tokens), separate from the live multi-agent API runs above. Curriculum-memory marginal (`-89.00%`) and net (`-83.19%`, including acquisition overhead) cost reductions and elastic-topology session cost savings (`25.91%`) hold identically under both the `$15 / $75` per 1M tokens and `$5 / $25` per 1M tokens schedules.*

<p align="left">
  <img alt="Composable Agentic Control-Plane Pipeline" src="assets/pipeline.svg" width="100%">
</p>

| Package | Engineering Payoff and Core Capabilities | Verified Overhead, Size, and Tests |
| :--- | :--- | :--- |
| [**`eutectic`**](https://github.com/lusignan/eutectic) (`v0.4.2`) | **Cut spend, latency, and self-grading bias:** Multi-model routing (`Architect`, `Builder`, `Fast Verifier`), optional `2.455 ms` C11 daemon CLI, prompt-cache preservation, Turn-1 delta worker horizons, `900s` `429` failover, 2-hop AST context compilation, HMAC-SHA256 curriculum memory, `< 30 s` blinded dyad settlement, and isolated diff review | `0.292 ms` warm router (`1.387 ms` 5-stage SDK, `2.455 ms` C11 CLI) · `27,053` LOC (+`530` shim) · `18` modules · `227` tests |
| [**`ast-merge-gate`**](https://github.com/lusignan/ast-merge-gate) (`v0.2.1`) | **Speed up inner-loop tests and block cheated diffs:** Docstring-invariant AST symbol diffing, import-scoped symbol propagation across `__init__.py`, 1-hop helpers, and `conftest.py`, mock-aware reverse test selection, assertion-tampering blocks, and `SIG_IGN`-shielded `git worktree` trial merges with dead-PID symlink-safe startup reaping | `2.227 ms` warm 3-module p50 (`0.961 ms` docstring no-op) · `46.3%` real-Git test reduction · `10,347` LOC · `9` modules · `57` tests |
| [**`epistemic-hooks`**](https://github.com/lusignan/epistemic-hooks) (`v0.3.2`) | **Stop holdout leakage, swap bugs, and fabricated metrics:** `PreToolUse` holdout locks, `git reset`-proof trial ledgers with executed-entrypoint recording, `ScopedValueLineage` provenance, preregistered `scientific_loop`, deduplicated `harvester` with PDF title-match guards, and 15-check Git eval auditing | `0.627 ms` warm median (`36/36` caught, `0/36` false blocks) · `20,871` LOC · `15` modules · `122` tests |
| [**`execution-governor`**](https://github.com/lusignan/execution-governor) (`v0.2.3`) | **Run parallel agents without OOM lockups or tuning-loop burn:** Cross-repo `fcntl`/`msvcrt` CPU and RAM leases, Apple Silicon P-core detection, RSS watchdog, AST inline sweep and cross-worker unedited probe breakers, ratchet stall clearance, per-worktree port isolation, and SHA-256 preflight gates | `0.404 ms` warm `decide()` p50 (`1,343` ops/s) · `12,360` LOC · `9` modules · `72` tests |
| [**`git-ledger-rotate`**](https://github.com/lusignan/git-ledger-rotate) (`v0.2.1`) | **Bound shared state files without breaking branches:** Lossless archival rotation for `merge=union` append-only Markdown ledgers preserving `<merge-base(HEAD, B)>` anchors across active worktrees and unmerged branches, `HEAD`-verified frozen-shard grandfathering, and fail-closed SHA-256 shard seals | `2.766 ms` `verify_repository` median (`2.918 ms` p99) · `7,695` LOC · `10` modules · `33` tests |
| **5-package suite total** | **Zero third-party runtime dependencies (`Python 3.9+` stdlib, `mypy --strict`, `0` LLM tokens)** | **`78,326` canonical `src/` LOC · `61` modules · `511` tests** |

---

### 3. Quantitative simulation and forecasting engine (`APEX`)

Independently, I created and built **`APEX`** from scratch in Python: a mechanistic MLB player-development simulation and forecasting engine trained on **15 years** of raw, non-imputed minor- and major-league gamefeed, Statcast, and 3D Hawk-Eye swing-kinematics and spatial plate-coordinate data.

* **Outperformed all 9 public industry benchmarks (`-7.5%` RMSE vs. PECOTA):** Evaluated on a locked November 2 full-season holdout (governed under `eutectic` and `epistemic-hooks` with logged multi-trial accounting), `APEX` beat all **9** public MLB projection benchmarks (**Steamer**, **ZiPS**, **PECOTA**, and six others) and cut out-of-sample RMSE by **`7.5%`** against **PECOTA**.
* **Three-generation sequential physical skill chain:** Diagnosed where flat-feature gradient-boosted decision trees broke down under park/league confounding, aging survivorship bias, and mechanical regime shifts, replacing flat tabular targets across three modeling generations with a sequential physical skill chain projecting bat-path kinematics, contact quality, and plate-discipline transitions onto a context-neutral implied-value target.
* **Strict zero-imputation data hygiene:** Enforced strictly observed tracking feeds across all 15 seasons without synthetic minor-league imputations so fabricated priors never leak across developmental levels.
