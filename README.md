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
  * *Context-size limits & actionable delegation prompts:* Keeps root instruction files compact (`rules/AGENTS.md <= 6,500 bytes`) and blocks bloated (`>= 1 MB`) parent threads from running inline file edits, returning a structured JSON `permissionDecisionReason` that directs the parent model to write a clean spec and delegate edits to a fresh Builder window.
  * *Prompt-cache stability & isolated diff review:* Prevents mid-task model switches that would invalidate warm prompt caches, blocks duplicate reads of unchanged files and background-shell polling loops, enforces read-only and locked-test sandboxes, replays JSONL transcripts via `--replay`, and slices AST `--audit-packet` diffs stripped of builder chat history so a separate model reviews code cold.
* **`ast-merge-gate` (Mock-Aware Affected-Test Selection & Worktree Trial Merges):**
  * Running an entire test suite on every sub-agent edit slows inner-loop iteration, while unverified agent test runs invite assertion weakening.
  * Parses pre- and post-edit Python ASTs (ignoring comment and docstring-only edits) and walks a 1-hop reverse symbol index, resolving string-targeted `unittest.mock.patch(...)` and `pytest` `monkeypatch.setattr(...)` references to run only affected tests.
  * Scans test-file AST diffs before merge to reject `sys.exit(0)`, tautological `__eq__` overrides, widened `atol`/`rtol` tolerances, and unapproved `NEW SKIP` markers alongside `--max-loc-delta` caps, running candidate merges inside ephemeral detached `git worktree` checkouts.
* **`epistemic-hooks` (Holdout Locks, Stdout Numeric Checks & Eval Ancestry Auditing):**
  * Iterative modeling and evaluation loops degrade quickly when agents read validation splits or cherry-pick lucky runs across uncounted retries.
  * Blocks `PreToolUse` reads against holdout directories without an audited `unlock-vault` receipt and logs every benchmark run in a `git reset`-proof JSONL ledger that raises required pass thresholds (`compute_deflated_z_hurdle`) as trial counts grow.
  * Checks final responses at `Stop` boundaries to confirm cited decimals and absence claims appear in session tool stdout, backed by a 15-check `check-report` validator auditing Git commit ancestry, source independence, and temporal cutoffs.
* **`execution-governor` & `git-ledger-rotate` (Host Resource Leases & Branch-Safe Ledgers):**
  * Coordinates concurrent agents across repositories via `fcntl`/`msvcrt` CPU and RAM lockfile leases, Apple Silicon `P-core` detection, and a live RSS `SIGTERM -> SIGKILL` watchdog so parallel runs cannot OOM-freeze the host, paired with SHA-256 dirty-tree preflight gates, per-worktree port isolation, stdout flood truncation, shell-hang timeouts, and consecutive-discard stall breakers.
  * Rotates append-only `merge=union` Markdown state ledgers without breaking unmerged agent branches by preserving entries past `<merge-base(HEAD, B)>` across active worktrees and refs, executing path-safe atomic 3-file swaps sealed by SHA-256 `ledger_frozen.toml` digests.
