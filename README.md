### Zac de Lusignan

I am a Technical Lead at Link Logistics (Blackstone), where I own architecture and delivery for the enterprise semantic layer, coding-agent harnesses, and decision software used by 700+ people. In open source, I build zero-dependency Python control planes (`0 LLM tokens`, `0.48 ms` warm routing) that let engineers run parallel, unattended coding agents without burning token budgets, locking up host RAM, or merging fake-green builds. I also created **`APEX`**, an independent 15-year raw Statcast simulation and forecasting engine that beat every industry-leading MLB projection model out of sample.

<p align="left">
  <a href="https://github.com/lusignan?tab=repositories"><img src="https://img.shields.io/badge/suite-5%20stdlib%20control%20planes-9FBBCD?style=flat-square&labelColor=1E292D" alt="5 Stdlib Control Planes"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/harnesses-Claude%20Code%20%7C%20Antigravity%20%7C%20Gemini%20CLI-9FBBCD?style=flat-square&labelColor=1E292D" alt="Harnesses: Claude Code | Antigravity | Gemini CLI"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/typing-mypy%20--strict-9FBBCD?style=flat-square&labelColor=1E292D" alt="mypy --strict"></a>
  <a href="https://github.com/lusignan/eutectic"><img src="https://img.shields.io/badge/runtime%20deps-0%20(Python%203.9%2B)-9FBBCD?style=flat-square&labelColor=1E292D" alt="Zero Runtime Dependencies"></a>
</p>

---

### 1. Open-Source Agent Control Suite (`Python 3.9+ stdlib` · `38K+ src/ LOC` · `317 tests` · `0 LLM tokens`)

Unattended coding agents move fast in demos, yet in production repositories they burn token budgets thrashing prompt caches, stall out running full test suites, OOM-lock local machines when run in parallel, or fake green builds by weakening test assertions. I built these five packages to enforce hard cost, host-resource, and merge-quality guarantees in deterministic code:

#### Benchmarks & Runtime Guarantees
* **691x Faster Single-Interpreter Dispatch (`0 LLM tokens`):** Spawning a standalone Python subprocess (`python3 hook.py`) on every `PreToolUse` and `PostToolUse` call adds **`328.933 ms` p50** (`350.785 ms` p99 across 20 cold runs) in startup overhead, adding over a minute of dead latency across a 200-step session. Routing all five packages through one persistent dispatcher (`suite_dispatch.py`) cuts warm overhead to **`0.476 ms` p50** (`1.406 ms` p99 across 2,000 runs) with zero network calls and zero token burn.
* **Zero-Dependency Standard-Library Runtime (`mypy --strict`):** Hooks run inside privileged developer shells and CI runners. Using strictly the Python 3.9+ standard library (`ast`, `fcntl`/`msvcrt`, `hashlib`, `sqlite3`, `subprocess`, `typing`) avoids third-party supply-chain exposure and runs identically across **Claude Code**, **Google Antigravity**, **Gemini CLI**, macOS/Linux/Windows hosts, containerized CI/CD (`Azure DevOps`, `GitHub Actions`, `Docker`), and alongside `MCP` tool servers.

<p align="left">
  <img alt="Composable Agentic Control-Plane Pipeline" src="assets/pipeline.svg" width="100%">
</p>

| Package | Engineering Payoff & Core Capabilities | Verified Overhead & Tests |
| :--- | :--- | :--- |
| [**`eutectic`**](https://github.com/lusignan/eutectic) | **Cut model spend & self-grading bias:** Configurable multi-model routing (`Architect` / `Builder` / `Fast Verifier`) that keeps prompt caches warm, caps context size, enforces read/test sandboxes, replays JSONL sessions & separates the model writing code from the model reviewing the diff | `0.476 ms` p50 (`1.406 ms` p99) · `140` tests |
| [**`ast-merge-gate`**](https://github.com/lusignan/ast-merge-gate) | **Speed up inner-loop tests & block cheated diffs:** Docstring-invariant AST symbol diffing, mock-aware reverse test selection (runs only impacted tests), blocks agents from weakening test assertions to pass builds & runs trial merges in isolated `git worktree` checkouts | `<25 ms` gate (`4.05 ms` warm p50) · `36` tests |
| [**`epistemic-hooks`**](https://github.com/lusignan/epistemic-hooks) | **Stop holdout leakage & fabricated metrics:** `PreToolUse` holdout-directory locks, `git reset`-proof trial ledgers that raise pass thresholds across repeated runs, stdout numeric/citation checks & 15-check Git eval ancestry auditing | `0.228 ms` p50 (`0.313 ms` p99) · `74` tests |
| [**`execution-governor`**](https://github.com/lusignan/execution-governor) | **Run parallel agents without host OOM lockups:** Cross-repo `fcntl`/`msvcrt` CPU & RAM lease broker, Apple Silicon P-core detection, live RSS `SIGTERM -> SIGKILL` memory watchdog, per-worktree port isolation & SHA-256 dirty-tree preflight gates | `0.240 ms` p50 (`0.907 ms` p99) · `42` tests |
| [**`git-ledger-rotate`**](https://github.com/lusignan/git-ledger-rotate) | **Bound shared state files without breaking branches:** Lossless archival rotation for `merge=union` append-only Markdown ledgers preserving `<merge-base(HEAD, B)>` anchors across active worktrees and unmerged branches with SHA-256 shard seals | `<15 ms` gate (`3.04 ms` hook p50) · `25` tests |

---


---
#### Subsystem Mechanics

* **`eutectic` (Asymmetric Multi-Model Role Routing, Prefix-Cache Preservation & Clean-Room Audits):**
  * *Code-span & negation-safe routing:* Strips fenced code blocks, inline backticks, and negated clauses before assigning `Architect`, `Builder`, or `Fast Verifier` roles so error traces or `"do not refactor"` constraints do not misroute a worker.
  * *Progressive context disclosure & actionable tool-error recovery:* Enforces compact instruction maps (`rules/AGENTS.md <= 6,500 bytes`) and blocks heavy (`>= 1 MB`) Architect threads from inline file edits, returning a structured JSON `permissionDecisionReason` instructing the model to write a spec and delegate edits to a clean Builder thread.
  * *Prompt prefix-cache preservation & capability sandboxing:* Vetoes premature model step-downs that would invalidate warm KV/prefix caches, enforces dynamic rate-limit and cost-envelope floors alongside duplicate-read and anti-polling guards, locks read-only and immutable test-suite sandboxes, replays structured JSONL session transcripts via `--replay` for counterfactual policy auditing, and slices `Builder != Auditor` AST `--audit-packet` diffs stripped of builder prompt history.
* **`ast-merge-gate` (AST Symbol-Graph Indexing, Mock-Aware Test Selection & Hermetic Trial Merges):**
  * Parses pre- and post-edit Python ASTs (ignoring pure comment/docstring changes) and walks a 1-hop reverse symbol index (resolving string-targeted `unittest.mock.patch(...)` and `pytest` `monkeypatch.setattr(...)` references) to run only affected targets.
  * Scans test-file AST diffs prior to merge to block `sys.exit(0)`, tautological `__eq__` overrides, relaxed `atol`/`rtol` tolerances, and `NEW SKIP` introductions alongside `--max-loc-delta` caps.
  * Executes trial merges and scoped test runs inside ephemeral detached `git worktree` checkouts, issuing atomic merge receipts only on clean pass.
* **`epistemic-hooks` (Holdout-Leak Prevention, Provenance Verification & Preregistered Auditing):**
  * Blocks `PreToolUse` reads against holdout paths without an explicit `unlock-vault` receipt and tracks cumulative runs in a `git reset`-proof JSONL ledger that raises anti-noise evaluation hurdles (`compute_deflated_z_hurdle`) as trial counts climb.
  * Verifies at `Stop` boundaries that reported decimals, citations, and absence claims trace to actual session tool stdout, backed by a 15-check `check-report` validator auditing Git commit ancestry, source independence, and temporal cutoffs.
* **`execution-governor` & `git-ledger-rotate` (Host Admission Control & Branch-Safe Ledgers):**
  * Coordinates parallel agents across repos via `fcntl`/`msvcrt` CPU/RAM lockfile leases, Apple Silicon `P-core` topology detection, and a live RSS `SIGTERM -> SIGKILL` watchdog, paired with SHA-256 dirty-tree preflight checks, per-worktree port/container isolation, stdout flood guards, shell-hang timeouts, and consecutive-discard ratchet breakers.
  * Rotates append-only `merge=union` Markdown ledgers without breaking unmerged agent worktrees by preserving entries past `<merge-base(HEAD, B)>` across all active refs, using traversal-safe atomic 3-file swaps sealed by SHA-256 `ledger_frozen.toml` digests.

---

### 2. Enterprise Systems (`Link Logistics / Blackstone`)

Technical lead directing an 8-engineer pod (`3` consultants, `5` offshore engineers; hiring decision-maker across `5+` searches) across permission-aware enterprise context infrastructure, agentic developer tooling, and decision software serving **`700+` users** across Link Logistics and Blackstone:

* **100+ Component Repository Harness & Replay Gate:** Built a Git-backed execution harness for Claude Code and Cursor (`100+` deterministic CLI scripts, hooks, domain skills, and schema rules) moving semantic-model and analytics releases into versioned code across hundreds of deployments. Pre-review hooks reconcile builds against live `Snowflake` queries, baseline backups, and rendered visual diffs, gated by a failed-task replay check requiring every bug-derived rule to reproduce and pass its original failure before merge.
* **Permission-Aware Enterprise Context Layer & Multi-Tenant IAM:** Consolidated `60+` siloed datasets into `12` governed domain ontologies and semantic models (`FP&A`, `Capital Markets`, `Investments`) over tested `dbt` and `Snowflake` marts. Moved deployments to `Azure DevOps` Git CI/CD, built table-driven row-level security with identity pass-through across `50` to `100` `Entra ID` groups, and automated entitlement reviews via CLI tooling (`12h` down to `30m`).
* **Capital-Markets Decision Software & M&A Execution:** Shipped governed multi-tenant `React`, `TypeScript`, and `Streamlit` apps on `Databricks` with enterprise SSO (`100` to `300` users), including a portfolio-structuring tool for refinancings, acquisitions, and dispositions used on a live real-estate transaction. Led `Yardi` ERP schema reconciliation for the Pure Industrial acquisition to hit day-one North American reporting under a fixed M&A deadline.
* **Production NLP Default-Risk & Propensity Models:** Owned dataset curation, hybrid NLP feature pipelines (deterministic regex extractors paired with sentiment and tone classification over unstructured account notes), validation, deployment, and monitoring for Link's portfolio-wide tenant default-risk score alongside commercial propensity and segmentation models.

---

### 3. Adversarial Temporal-Holdout Testbed (`APEX`)

**`APEX`** is an independent Python MLB player-development simulation and projection engine built from scratch on **15 years** of raw, non-imputed minor- and major-league Statcast, gamefeed, and 3D Hawk-Eye swing-kinematics and plate-coordinate data, built both as a mechanistic forecasting system and as a high-noise proving ground for `eutectic` and `epistemic-hooks`:

* **Real-Only Observational Rules:** Enforces zero synthetic minor-league imputation across all 15 seasons so fabricated feature priors do not distort cross-level skill translations.
* **Three-Generation Skill Chain:** Diagnosed park/league confounding and survivorship bias in flat-feature GBDTs across three architectures, moving to a sequential physical skill chain (bat-path kinematics, contact quality, plate-discipline transitions) projected onto a context-neutral implied-value target.
* **Preregistered Full-Season Benchmark:** Iterated under `eutectic` and `epistemic-hooks` behind a locked November 2 full-season holdout with monotonic trial-ledger accounting, reaching **`78.36` Top-50 RMSE** out-of-sample and beating **PECOTA**, **Steamer**, **ZiPS**, and six other public projection baselines.
