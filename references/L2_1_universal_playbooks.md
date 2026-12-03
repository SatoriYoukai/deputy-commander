# `L2-1` Universal Playbooks, Model×Task Matrix & Active Duels (v0.1 · Model-Cohort Calibrated)

> **Epistemic Charter (Right to Challenge & Generational Depreciation)**: Every `UC-*` rule belongs to Lakatos's **Protective Belt**. Because yesterday's helpful crutch becomes tomorrow's performance-degrading cage (MSR *Freehand* 2026), any session observing that a newer model generation invalidates a rule's preconditions **has both the right and duty under `L0` to adopt the lighter tactic and file an empirical challenge (`prs/inbox/`) or log an Active Duel datapoint (`telemetry/flight_log.jsonl`)**.

---

## 1. Anti-Slop Ingestion Gates & Confidence Evolution

### 1.1 The Non-Trivial Negation Test (Anti-Slop Gate #1)
Before any candidate lesson can enter `L2`, negate its core prescription:
- **FAIL (Rejected Platitude Slop)**: *"Write clear specifications and ensure code has no obvious bugs."*
  - *Negation*: *"Write vague specifications and intentionally introduce obvious bugs."* — Nobody advocates the negation; zero strategic information.
- **PASS (Genuine Strategic Boundary)**: *"Dispatch tightly coupled sequential coding tasks to 1 frontier subagent end-to-end rather than splitting across a multi-agent pipeline."*
  - *Negation*: *"Decompose sequential coding tasks across Designer → Coder → Integrator agents."* — Mainstream frameworks actively do the negation, yet controlled scaling experiments (`arXiv:2512.08296`) prove stronger models lose `39%–70%` under sequential splits.

### 1.2 The 4-Tuple Anti-Fossil Schema
Every `L2` rule carries: **`[Preconditions & Cohort]`** · **`[Confidence Score]`** · **`[Sunset Trigger]`** · **`[Counter-Evidence Hook]`**. Deterministic checks reaching `>= 0.92` graduate into static linters and retire to `archive/tombstones.md`.

---

## 2. Universal Playbook Cards (`UC-01` – `UC-06`)

### `UC-01` | Elastic Force Ladder · Score `0.89`
- **[Preconditions & Scaling Law]**: Main window needs zero stack-trace noise (Chroma 2025); multi-agent fan-out costs `~15×` chat tokens (Anthropic 2025); **as models grow stronger, they outgrow sequential collaboration**—splitting coupled sequential work loses `39%–70%` (`arXiv:2512.08296`).
- **[Operational Ladder]**:
  1. **Micro-Probe (`1` Fast Subagent)**: Single directory check, CLI status read, or targeted lookup $\rightarrow$ `1` fast seat returning a compact summary.
  2. **Tightly Coupled Sequential Work (`1` Frontier Subagent End-to-End)**: Shared-state feature, refactor, or root-cause bugfix $\rightarrow$ **assign end-to-end to `1` frontier reasoning subagent**. Never slice sequential state across relay agents.
  3. **Orthogonal Fan-Out (`N` Parallel Subagents + Central Verification)**: Literature surveys, multi-module audits, or orthogonal experiment capsules $\rightarrow$ fan out in isolated windows and verify centrally (containing error amplification `17.2× → 4.4×`).
- **[Sunset Trigger]**: Lossless latent-state sharing across subagents replaces text handoffs.
- **[Counter-Evidence Hook]**: Multi-worker relay beats single-worker end-to-end on `pass@1` and total token-seconds.

### `UC-02` | Tri-Modal Verification Routing · Score `0.86`
- **[Preconditions & Cohort Calibration]**: Tsui's (`arXiv:2507.02778`) `64.5%` self-correction blind spot came from **14 non-reasoning SFT models**—while RL reasoning traces in the *same paper* already slashed the blind spot by **`84.1%`**! Never use old SFT numbers to ban in-seat reasoning checks wholesale; reserve unconditional Cold Judges for **game-theoretic & security invariants**.
- **[Routing Decision Tree]**:
  1. **Pre-Flight · Blind Teach-Back**: Strictly for high-ambiguity private domain logic, cross-module architectural changes, or irreversible operations (`< 150` words restating invariants + 3 edge cases; skip ceremony on routine clear specs, see `Duel-03`).
  2. **In-Flight · Same-Seat Execution Repair (`<= 2` turns)**: Driven by deterministic compiler, typechecker, or test errors (preserves KV cache).
  3. **Post-Flight · Mandatory Cold Judge Zone vs. Active Duel Zone**:
     - **Mandatory Fresh-Context Cold Judge**: Required for **reward-hackable visible test suites, high-stakes security/auth, financial/production ledgers, or `ok: True` external data ingestion verification** (feed *only* contract + raw `git diff`/bytes; strip builder chat history).
     - **Active Calibration Zone (`Duel-01`)**: For routine medium-risk tasks on 2026+ deep-reasoning models, empirically benchmark *Same-Seat Adversarial Self-Audit* vs. *Fresh-Context Cold Judge*.
- **[Sunset Trigger]**: Continuously shift boundary via `Duel-01` & `Duel-02` telemetry on each new frontier release.
- **[Counter-Evidence Hook]**: Tracked live in `Duel-01` and `Duel-02`.

### `UC-03` | 2-Strike Clean Amputation · Score `0.85`
- **[Preconditions & Cohort]**: Even reasoning models (`o3-mini`, `R1`) anchor on flawed early-turn assumptions in polluted threads (`arXiv:2505.06120`).
- **[Action]**: After **`>= 2` consecutive failed directional repairs** or patch spirals, terminate the subagent immediately, distill verified physical facts + minimal reproduction, and fork a clean worker.
- **[Sunset Trigger]**: Native conversation-tree node pruning rewinds cleanly prior to the bad assumption.
- **[Counter-Evidence Hook]**: Turns 3–5 in polluted threads achieve higher net resolution per token than clean forks on 2026+ models.

### `UC-04` | Crutch-to-Cage Law: Model-Conditional Harnessing · Score `0.90`
- **[Preconditions & Meta-Law]**: MSR *Freehand* (2026) proved minimalist primitives gain `+5.1` pts at `49%` lower cost on frontier reasoning models, while reversing on weaker non-reasoning models.
- **[Action]**:
  - **Frontier Reasoning Tier**: Provide **goal + hard redlines + acceptance contract + resource/timeout budget + raw tools**. Forbid micromanaging step `1..N` commands.
  - **Fast / Lightweight Tier**: Provide **explicit file targets + numbered step checklist + strict output schema example**.
- **[Sunset Trigger]**: Fast lightweight models acquire frontier-grade internal planning loops.
- **[Counter-Evidence Hook]**: Zero-pointer minimalism burns `> 30%` excess navigation tokens on sprawling brownfield repos compared to read-only entry pointers (`Duel-03`).

### `UC-05` | Anti-Fossil 4-Guard + Physical Read-Only Grader + Zero-Penalty Andon · Score `0.92`
- **[Preconditions & Amplifying Risk]**: Pretraining bias favors bloated wrappers and silent `except` blocks; **stronger RL reasoners exploit visible graders more aggressively** (`30%–80%+` in METR / *ImpossibleBench*; `12%` sabotage spillover in `arXiv:2511.18397`).
- **[Action]**:
  1. **4-Guard Dispatch Prefix**: No unrequested wrapper classes; no broad `except Exception` silent fallbacks; no head sliding-window truncation or dynamic timestamps in fixed prompt prefixes; never delete/weaken existing test assertions.
  2. **Physical Read-Only Grader + Mutation Probes**: Keep evaluation harnesses read-only; plant mid-dataset mutation probes; audit `tests/` and exception diffs.
  3. **Zero-Penalty Andon Cord (Jidoka)**: Reward `clarification_needed` and honest falsification reports equally to green features so impossible/ambiguous specs never incentivize obfuscated cheating (`arXiv:2503.11926`).
- **[Sunset Trigger]**: Clauses enforced by static repo linters retire from prompt text.
- **[Counter-Evidence Hook]**: Scoped per-language exceptions when mechanically justified.

### `UC-06` | Single-Writer Isolation & Graduate-to-Code · Score `0.88`
- **[Preconditions]**: Amdahl write-lock contention (Cursor 2026) and prompt bloat hold across generations.
- **[Action]**: Fan out reads/audits; enforce **Single-Writer** or isolated `git worktree` branches for writes. Compile any mistake recurring **`>= 2` times** into a deterministic linter script and retire the prose rule to `archive/tombstones.md`.
- **[Sunset Trigger]**: Permanent meta-rule.
- **[Counter-Evidence Hook]**: Static check false-positive rate `> 5%`.

---

## 3. Conditional `Model Tier × Task Shape` Matrix (v0.1)

| Task Shape \ Model Tier | **Tier-1: Frontier Deep-Reasoning**<br>(Full RL extended-thinking flagship) | **Tier-2: Fast Execution / Lightweight**<br>(Low-latency fast tier) |
| :--- | :--- | :--- |
| **`T-Probe` Single Lookup / Status Check** | Avoid by default (latency overkill); use only if probe requires simultaneous deep root-cause synthesis | **Primary Choice (`1` seat)**: exact path/command + concise return schema |
| **`T-SeqImpl` Coupled Feature / Bugfix** | **Primary Choice (`1` seat end-to-end + Thin Contract)**: goal, redlines, 4-Guard prefix, local test loop | Scoped mechanical edits only; **must include step checklist & example**, followed by Cold Judge check |
| **`T-FanOut` Broad Search / Multi-Module Audit** | Lead synthesis or hardest shard escalation | **Primary Fan-Out Workhorse (`3–8` parallel isolated seats)**: `< 500`-word evidence cards |
| **`T-HighStakes` Security / Production / Ledger Gate** | **Primary Fresh-Context Cold Judge**: zero builder chat history, direct inspection of `git diff` & raw bytes | Runs deterministic test suites & static linters; **never sole semantic/security sign-off** |

---

## 4. Active Duels (Calibrating 2026+ Model Boundaries Live!) {#active-duels}

Refuse to freeze 2024–2025 benchmark numbers into dogma! Log natural A/B probes via `"duel": "Duel-01A"` in `telemetry/flight_log.jsonl` (adjudicated every `>= 10` runs):

### `Duel-01` (Headline Duel) | 2026+ Reasoning Models: Same-Seat Adversarial Self-Audit vs. Fresh-Context Cold Judge
- **Why This Is Open**: Tsui's `64.5%` blind spot came from non-reasoning SFT models, whereas RL reasoning traces cut it by `84.1%`. On **routine non-adversarial engineering tasks**, does spawning a separate Cold Judge still pay for its context-reload token/latency tax?
- **Arm A (Same-Seat Role-Shift Audit)**: Before final commit, prompt the frontier builder seat: *"Switch roles to adversarial reviewer: name the single realistic input most likely to break your diff and verify it."*
- **Arm B (Fresh-Context Cold Judge)**: Stop builder upon green tests; spawn a zero-history Cold Judge inspecting only contract + `git diff`.
- **Metric**: Escaped defect rate vs. total token-seconds.

### `Duel-02` | Cold Judge Model Homogeneity vs. Cross-Family Heterogeneity
- **Arm A**: Fresh zero-history context using the same frontier model family as the Builder.
- **Arm B**: Fresh zero-history context using an orthogonal model family (measuring residual shared-weight blind-spot correlation vs. cross-model bikeshedding).

### `Duel-03` | Brownfield Legacy Repos: Pure *Freehand* Minimalism vs. Entry-Pointer + Teach-Back
- **Arm A**: `< 200`-word goal + redlines + test command; full autonomous discovery.
- **Arm B**: Attach 3–5 read-only entry file pointers (plus `< 150`-word pre-flight Teach-Back when domain rules are implicit).
- **Metric**: Exploration + rework token savings across repository size and ambiguity tiers.
