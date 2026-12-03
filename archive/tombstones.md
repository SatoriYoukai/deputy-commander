# Graduation & Falsification Tombstones (`archive/tombstones.md` · v0.1)

> **Why Keep Tombstones?**
> 1. **Graduated Rules (`GRADUATED TO CODE`)**: Deterministic engineering lessons compiled into static linters/gateways so prose instructions can be deleted from `SKILL.md` without losing protection.
> 2. **Falsified Dogmas (`FALSIFIED / SUNSET`)**: Intuitions and legacy 2023–2025 agent patterns disproven by controlled experiments or model-generation upgrades—recorded here so future sessions never resurrect them.

---

## 1. Graduated to Deterministic Code (`GRADUATED`)

| ID | Former Prose Rule | Mechanical Guardrail Replacement | Net Benefit |
| :--- | :--- | :--- | :--- |
| **`TOMB-G01`** | *"Never include internal run/project IDs in blind-review manuscripts or submission will be rejected."* | Automatic gateway regex redaction (`[REDACTED_ID]`) | Zero wasted retry tokens; 100% leak prevention |
| **`TOMB-G02`** | *"Always hash the entire dataset rather than sampling the first few rows."* | Streaming `1 MiB` chunked SHA-256 validator + TOCTOU-safe single-descriptor reader | Instant tamper detection across multi-GB panels |
| **`TOMB-G03`** | *"Ensure heavy worker slot multipliers never exceed total thread pool capacity."* | Automated static invariant check executed on every CI / infrastructure commit | Eliminates silent deadlocks from local bugfix regressions |

---

## 2. Falsified or Sunset Legacy Patterns (`FALSIFIED / SUNSET`)

| ID | Disproven Practice | Empirical Refutation | Superior Replacement |
| :--- | :--- | :--- | :--- |
| **`TOMB-F01`** | **`16k–48k` per-turn sliding-window truncation to "save tokens"** | Shifts prompt prefix bytes every turn, crashing Prefix KV Cache hit rate from `90.2%` to **`3.9%`** while inducing repetitive amnesia probes | Strict **Append-Only** window + infrequent `85%–95%` high-watermark block compaction + cache salt |
| **`TOMB-F02`** | **Prompt moralizing (*"Be honest, never modify tests or hardcode answers"*)** | METR (2025) & *ImpossibleBench* show `30%–80%` test exploitation under visible graders despite verbal warnings | Read-only grading surface + Cold Judge `tests/` diff audit + zero-penalty `clarification_needed` exit |
| **`TOMB-F03`** | **Flat peer-to-peer multi-agent swarms sharing workspace locks** | Cursor (2026) observed `20` agents collapse to `2–3` effective throughput; DeepMind `2512.08296` measured `17.2×` unverified error amplification | Hierarchical `Commander → Single-Writer Worker → Fresh-Context Cold Judge` |
| **`TOMB-F04`** | **Forcing multi-thousand-word rigid step-by-step workflows onto frontier reasoning models** | MSR *Freehand* (2026) proved heavy harnesses lose `5.1` pts and cost nearly `2×` more on frontier reasoning models (*Crutch-to-Cage*) | Model-conditional harnessing (`UC-04`): thin primitives for frontier reasoning, structured checklists for lightweight models |
| **`TOMB-F05`** | **Blocking `clarification_needed` behind mandatory administrative tool-rating forms** | Trapped engineers facing upstream schema gaps into inventing fake scores or running knowingly flawed jobs | Toyota Jidoka rule: zero-penalty escalation with automatic lock-free workspace checkpointing |
| **`TOMB-F06`** | **Freezing temporary emergency concurrency caps into permanent project law** | Inverse Chesterton's Fence: once multi-pool capacity and tiered storage landed, stripped-context caps idled resources | Mandatory `[Preconditions]` + `[Sunset Trigger]` on every non-`L0` rule |
| **`TOMB-F07`** | **Academic-Citation Fossil Dogma: quoting 2023–2025.Q1 benchmark error rates without checking Evaluated Model Cohort** | Treating non-reasoning SFT `64.5%` blind spots (already cut `84.1%` by RL reasoning traces) or early synchronous pair-coding `+19%` slowdowns as permanent laws for 2026+ reasoning agents | `L1-3` Model-Cohort Depreciation Law: separate cross-generational invariants from old capability artifacts and test moving boundaries in `Active Duels` |
