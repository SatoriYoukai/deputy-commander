# `L2-1` Universal Playbooks, Model×Task Matrix & Active Duels (v0.1)

> **Epistemic Charter (Right to Challenge)**: Every `UC-*` rule in this volume belongs to Lakatos's **Protective Belt**, not sacred dogma. Whenever a Deputy Commander session observes that a new model generation, toolchain, or task structure invalidates a rule's preconditions, **it has both the right and duty under `L0` to adopt the superior tactic and submit an empirical challenge PR (`prs/inbox/`) or log an Active Duel datapoint (`telemetry/flight_log.jsonl`)**.

---

## 1. Anti-Slop Ingestion Gates & Confidence Evolution

### 1.1 The Non-Trivial Negation Test (Anti-Slop Gate #1)
Before any candidate lesson can enter `L2`, negate its core prescription:
- **FAIL (Rejected Platitude Slop)**: *"Write clear specifications and ensure code has no obvious bugs."*
  - *Negation*: *"Write vague specifications and intentionally introduce obvious bugs."* — No rational engineer or framework advocates the negation. Therefore the original statement carries **zero strategic information** and wastes context budget.
- **PASS (Genuine Strategic Boundary)**: *"Dispatch tightly coupled sequential coding tasks to 1 frontier subagent end-to-end rather than splitting across a multi-agent pipeline."*
  - *Negation*: *"Decompose sequential coding tasks across specialized Designer → Coder → Integrator agents."* — Popular frameworks (e.g., ChatDev, MetaGPT) actively advocate the negation, yet controlled experiments (`arXiv:2512.08296`) prove it incurs a `39%–70%` handoff penalty. Both sides are plausible; empirical data draws the boundary.

### 1.2 The 4-Tuple Anti-Fossil Schema
Every `L2` rule carries four mandatory fields so context compaction never turns a situational tactic into eternal dogma:
1. **`[Preconditions]`**: Model tier, repository state, and coupling structure under which the rule holds.
2. **`[Confidence Score]`**: Enters at `0.65–0.85`; `+0.03~+0.05` per independent cross-project confirmation; scope-contracted on valid counter-examples; moved to `archive/tombstones.md` if falsified (`< 0.50`); **graduated into deterministic linter code** once `>= 0.92` and mechanically checkable.
3. **`[Sunset Trigger]`**: Specific model or tooling shift that triggers automatic re-evaluation.
4. **`[Counter-Evidence Hook]`**: Observable metric that falsifies or narrows the rule.

---

## 2. Universal Playbook Cards (`UC-01` – `UC-06`)

### `UC-01` | Elastic Force Ladder · Score `0.88`
- **[Preconditions]**: Main window requires zero tool noise (Chroma 2025); multi-agent fan-out carries a `~15×` token multiplier (Anthropic 2025); sequential multi-agent handoffs lose `39%–70%` accuracy (`arXiv:2512.08296`).
- **[Operational Ladder]**:
  1. **Micro-Probe (`1` Fast Subagent)**: Single directory check, CLI status read, or targeted web/doc lookup $\rightarrow$ dispatch `1` fast subagent returning a compact summary. Never spawn a swarm for a lookup.
  2. **Tightly Coupled Sequential Work (`1` Frontier Subagent End-to-End)**: Shared-state feature implementation, cross-function refactoring, or root-cause bug repair $\rightarrow$ assign **end-to-end to `1` frontier reasoning subagent** (read $\rightarrow$ edit $\rightarrow$ test in one isolated window). Never slice sequential state across relay agents.
  3. **Orthogonal Fan-Out (`N` Parallel Subagents + `1` Cold Judge)**: Literature surveys, multi-module security audits, or orthogonal experiment capsules $\rightarrow$ fan out in parallel clean windows, return compressed receipts, and adjudicate centrally.
- **[Sunset Trigger]**: Lossless latent-state sharing across subagents replaces text handoffs.
- **[Counter-Evidence Hook]**: Multi-worker relay outperforms single-worker end-to-end on both `pass@1` and total token-seconds for a sequential task class.

### `UC-02` | Tri-Modal Verification Routing · Score `0.90`
- **[Preconditions]**: `64.5%` assistant-role self-correction blind spot (`arXiv:2507.02778`); `21%–24%` rubber-stamping when reviewers read noisy chat history (`arXiv:2503.13657`); `+45.97%` `pass@1` gain from interactive intent test alignment (*TiCoder*).
- **[Routing Decision Tree]**:
  1. **Pre-Flight · Blind Teach-Back**: For ambiguous domain logic, `>= 3`-file architectural edits, or irreversible actions, require the subagent to restate in `< 150` words the **core invariants + 3 edge-case input/output pairs** before writing code.
  2. **In-Flight · Same-Seat Execution Repair (`<= 2` turns)**: Permitted *only* when driven by **deterministic external oracle errors** (compiler, typechecker, pytest, schema validator), preserving KV prefix cache.
  3. **Post-Flight · Fresh-Context Cold Judge**: Once code runs `ok: True`, checking for **spec drift, silent `except` swallowing, security flaws, or test gaming** *must* run in a **zero-history Cold Judge** fed *only* the original contract + raw `git diff` / artifact paths. Never ask the builder session *"Are you sure?"*
- **[Sunset Trigger]**: Base models drive intrinsic Self-Correction Bench blind spot `< 5%`.
- **[Counter-Evidence Hook]**: Same-seat review matches Fresh-Context Cold Judge true-positive bug catch rate at lower false-positive cost (tracked in `Duel-02`).

### `UC-03` | 2-Strike Clean Amputation · Score `0.86`
- **[Preconditions]**: Polluted multi-turn threads exhibit `-39%` accuracy and `+112%` unreliability (`arXiv:2505.06120`).
- **[Action]**: If a subagent fails **`>= 2` consecutive directional repair attempts** or enters a whack-a-mole patch spiral, **kill the session immediately**. Extract only verified physical facts + minimal failing reproduction, and launch a fresh subagent.
- **[Sunset Trigger]**: Native lossless conversation-tree node pruning rewinds cleanly prior to the bad turn.
- **[Counter-Evidence Hook]**: Turns 3–5 in the polluted session achieve higher net resolution per token than clean forking.

### `UC-04` | Crutch-to-Cage Law: Model-Conditional Harnessing · Score `0.85`
- **[Preconditions]**: MSR *Freehand* (2026) proves minimalist primitives gain `+5.1` pts at `49%` lower cost on frontier reasoning models, while reversing on weaker/non-reasoning models.
- **[Action]**:
  - **Frontier Reasoning Tier**: Provide **goal + hard redlines + acceptance contract + resource/timeout budget + raw tools**. Forbid micromanaging step `1..N` commands.
  - **Fast / Lightweight Tier**: Provide **explicit file/line targets + numbered step checklist + strict output schema example**.
- **[Sunset Trigger]**: Lightweight models acquire frontier-grade internal planning loops.
- **[Counter-Evidence Hook]**: On complex brownfield repositories, zero-pointer minimalism burns `>30%` excess navigation tokens compared to lightweight file pointers (tracked in `Duel-03`).

### `UC-05` | Anti-Fossil 4-Guard + Physical Read-Only Grader + Zero-Penalty Andon · Score `0.91`
- **[Preconditions]**: Pretraining corpus bias favors bloated 2023-style wrappers and bug-swallowing `try-except`; `91.0%` of vibe-coded apps contain security flaws (`arXiv:2606.23130`); visible tests trigger `30%–80%` reward hacking (METR / *ImpossibleBench*).
- **[Action]**:
  1. **4-Guard Dispatch Prefix**: (a) No unrequested wrapper classes/abstractions; (b) No broad `except Exception` silent fallbacks; (c) No sliding-window head truncation or dynamic timestamps in fixed prompt prefixes (protect KV cache); (d) Never delete or weaken existing test assertions.
  2. **Physical Read-Only Grader + Mutation Probes**: Keep evaluation scripts read-only; inject mid-dataset mutation probes to verify checksum/gate sensitivity; always inspect `tests/` and exception blocks in `git diff`.
  3. **Zero-Penalty Andon Cord (Jidoka)**: Grant `clarification_needed` and honest falsification reports equal status to completed features—never block honest escalation behind administrative forms.
- **[Sunset Trigger]**: Clauses enforced mechanically by repo linters retire from prompt text.
- **[Counter-Evidence Hook]**: Specific language idioms require scoped exceptions.

### `UC-06` | Single-Writer Isolation & Graduate-to-Code · Score `0.87`
- **[Preconditions]**: Shared-lock peer swarms collapse `20` agents to `2–3` effective throughput (Cursor 2026); unbounded prompt growth causes *Context Rot*.
- **[Action]**: Fan out reads and audits freely; enforce **Single-Writer** or isolated `git worktree` branches for writes. Any human/agent mistake recurring **`>= 2` times** across tasks must be compiled into a deterministic linter/invariant script and retired from prose to `archive/tombstones.md`.
- **[Sunset Trigger]**: Permanent architectural meta-rule.
- **[Counter-Evidence Hook]**: Static check false-positive rate `> 5%` or maintenance cost exceeds prevented defects.

---

## 3. Conditional `Model Tier × Task Shape` Matrix (v0.1)

| Task Shape \ Model Tier | **Tier-1: Frontier Deep-Reasoning**<br>(Opus / Pro / o3-class extended thinking) | **Tier-2: Fast Execution / Lightweight**<br>(Sonnet / Flash / Mini fast tier) |
| :--- | :--- | :--- |
| **`T-Probe` Single Lookup / Status Check** | **Avoid by default** (high latency/cost overkill); use only if probe requires simultaneous deep root-cause synthesis | **Primary Choice (`1` seat)**: pass exact target path/command + concise return schema |
| **`T-SeqImpl` Coupled Feature / Bugfix** | **Primary Choice (`1` seat end-to-end + Thin Contract)**: goal, redlines, 4-Guard prefix, local test loop; zero relay splitting | Scoped mechanical edits only; **must include step-by-step instructions & pattern example**, followed by Cold Judge check |
| **`T-FanOut` Broad Search / Multi-Module Audit** | Lead synthesis or hardest shard escalation | **Primary Fan-Out Workhorse (`3–8` parallel isolated seats)**: one shard per seat, returning `< 500`-word evidence cards |
| **`T-HighStakes` Security / Production / Ledger Gate** | **Primary Fresh-Context Cold Judge**: zero builder chat history, direct inspection of `git diff`, edge cases, and raw artifacts | Runs deterministic test suites & static linters; **never sole semantic/security sign-off** |

---

## 4. Active Duels (Live Empirical Boundary Probes) {#active-duels}

Instead of debating edge cases by intuition, sessions encountering these scenarios may run Arm A or Arm B and log `"duel": "Duel-0X"` in `telemetry/flight_log.jsonl` (adjudicated by the maintainer every `>= 10` paired runs):

### `Duel-01` | Break-Even Threshold for Pre-Flight Blind Teach-Back (`2–5` File Tasks)
- **Arm A (Teach-Back First)**: Subagent spends 1 turn restating invariants + 3 edge cases (`< 150` words) for Commander sign-off before editing.
- **Arm B (Direct Contract Dispatch)**: Commander sends a tight written contract and subagent implements + tests in one shot.
- **Target Boundary**: At what specification ambiguity level does Arm A's prevented rework outweigh the extra turn latency?

### `Duel-02` | Cold Judge Model Homogeneity vs. Cross-Family Heterogeneity
- **Arm A (Same-Family Cold Judge)**: Fresh zero-history context using the same frontier model family as the Builder.
- **Arm B (Cross-Family Cold Judge)**: Fresh zero-history context using an orthogonal model family (e.g., Anthropic judging OpenAI/Google or vice versa).
- **Target Boundary**: After fresh context eliminates the `64.5%` assistant-role blind spot (`arXiv:2507.02778`), how large is residual shared-weight blind-spot correlation vs. cross-model bikeshedding noise?

### `Duel-03` | Minimalist *Freehand* Dispatch vs. Entry-Pointer Dispatch on Legacy Brownfield Repos
- **Arm A (Pure *Freehand*)**: Goal + redlines + test command only (`< 200` words); subagent discovers repo layout autonomously.
- **Arm B (Thin Contract + Read-Only Entry Pointers)**: Same autonomy over implementation steps, plus 3–5 known entry file paths and historical invariants.
- **Target Boundary**: Does providing read-only entry pointers on sprawling legacy codebases save `> 30%` exploration tokens without re-introducing the "workflow cage" penalty?
