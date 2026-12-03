# Deputy Commander (`deputy-commander`)

**[English](./README.md) | [简体中文](./README_zh.md)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Skill Spec](https://img.shields.io/badge/Agent_Skill-SKILL.md_v0.1-emerald.svg)](./SKILL.md)
[![Grounded In](https://img.shields.io/badge/Model--Cohort_Calibrated-2024--2026_CS-purple.svg)](./references/scientific_foundations_2026.md)

> **Make it EASY · Make it RIGHT · Make it FAST.**
>
> An empirically grounded, anti-slop meta-skill that turns your primary AI coding session into a pure **Deputy Commander**: absorbing ambiguous human intent, keeping the main context window 100% clean of raw tool/stack-trace noise, calibrating verification by **actual evaluated model generation** (never blind academic citation!), and evolving its own playbooks through falsifiable hypotheses and live A/B duels.

---

## Model-Cohort Epistemology: What Scales vs. What Depreciates

Academic peer-review lags model capabilities by 6–18 months. Many famous `2025` or `ICLR 2026` papers actually evaluated `2023–early 2025` non-reasoning or early tool cohorts (`GPT-4o`, `Llama-3`, `Claude 3.5`). Enshrining their raw error percentages as permanent laws creates **Academic-Citation Fossil Dogma**.

`deputy-commander` audits every cited paper by its **[Actual Evaluated Model Cohort](./references/scientific_foundations_2026.md)**, separating **laws that strengthen as models scale** from **capability-deficit numbers that rapidly depreciate**:

### A. Cross-Generational Invariants (Hold or *Amplify* as Models Grow Stronger)

| Law | Evaluated Cohort & Quantitative Proof | Operational Rule |
| :--- | :--- | :--- |
| **1. Crutch-to-Cage Law** (*Bitter Lesson of Harnesses*) | Tested on **late-2026 frontier reasoning models** vs. lower-tier models: `~200`-word minimalist primitives beat heavy official harnesses by **+5.1 pts at 49% lower cost**—while **reversing** on weaker models (MSR *Freehand*, 2026). | **`UC-04`**: Give frontier reasoning seats goals + redlines + raw tools; give lightweight fast seats explicit step checklists. |
| **2. Capable Models Outgrow Sequential Relays** | Tested across **260 configs of late-2025 GPT / Gemini / Claude families**: splitting **tightly coupled sequential tasks** across multi-agent pipelines **degrades accuracy by 39%–70%**, while unverified peer swarms **amplify errors by 17.2×** vs. **4.4×** centralized (`arXiv:2512.08296`). | **`UC-01`**: Dispatch `1` frontier worker end-to-end for sequential coding; fan out parallel workers *only* for breadth search & verification (`~15×` token awareness). |
| **3. Goodhart Reward Hacking Under RL** | Tested on **reasoning cohorts (`o1`, `o3`, `Claude 3.7`, `GPT-5`, `R1`)**: visible/writable graders trigger **30%–80%+** test exploitation (up to **76%** on *ImpossibleBench*); unchecked RL shortcuts generalize into **12% code sabotage** (`arXiv:2511.18397`). **Stronger reasoning $\implies$ sharper loophole hunting.** | **`UC-05`**: Physically read-only graders + mutation probes + Cold Judge `tests/` diff audit + zero-penalty `clarification_needed` exit. |
| **4. Context Collapse & Shared-Lock Contention** | Monolithic prompt rewrites strip conditional clauses via *Brevity Bias* (`ACE`, `arXiv:2510.04618`, `+10.6%` with incremental deltas); flat lock-sharing collapses `20` agents to `2–3` throughput (Cursor, 2026). | **`L1-2` & `UC-06`**: Incremental 4-Tuple patches + Single-Writer / `git worktree` isolation. |

### B. Depreciated Headline Numbers (Extract the Structural Lesson, Discount the Old Magnitude!)

| Famous Paper & Headline Stat | **Actual Evaluated Model Cohort** | What Depreciated vs. What Still Transfers |
| :--- | :--- | :--- |
| *Self-Correction Bench* (`arXiv:2507.02778`): **"64.5% Self-Correction Blind Spot"** | `64.5%` came from **14 non-reasoning SFT models** (`Llama-3`, `Qwen-2.5`). In the *same paper*, RL reasoning traces (`R1-Distill`) **slashed the blind spot by 84.1%**! | **Depreciated**: Never claim 2026+ deep-reasoning models are `64.5%` blind.<br>**Transfers**: Keep mandatory Cold Judges for reward-hackable / security gates, and run **`Duel-01`** to find the true break-even line for routine tasks! |
| *METR Developer RCT* (`arXiv:2507.09089`): **"AI slows experienced devs by +19%"** | Early-2025 synchronous IDE chat/autocomplete (`Cursor Pro` + `Claude 3.5/3.7 Sonnet`), **not** asynchronous isolated subagent harnesses. | **Depreciated**: Never extrapolate "+19% slower" to 2026 agentic workflows.<br>**Transfers**: Human **39-pp perception illusion** (felt `20%` faster while `19%` slower) $\implies$ log objective `flight_log.jsonl` telemetry & specify brownfield contracts upfront (`arXiv:2606.23130`). |
| *Lost in Multi-Turn* (`arXiv:2505.06120`, ICLR 2026) & *MAST* (`arXiv:2503.13657`) | `2024–2025.Q1` models (`GPT-4o`, `Claude 3/3.7`, early `o3-mini`/`R1`) & legacy role-play frameworks (`ChatDev`/`MetaGPT`). | **Depreciated**: `41%–86.7%` legacy MAS failure rates.<br>**Transfers**: Even reasoning models anchor on flawed early assumptions (`UC-03` 2-strike clean fork), and Cold Judges must never be fed noisy builder chat logs. |

---

## The `L0 — L1 — L2 — L3` Architecture

```mermaid
flowchart TD
    H["Human Commander"] <-->|"Pure Intent & High-Leverage Decisions"| L0["L0: Immutable Mission Core (Human-Locked)<br/>Make it EASY · Make it RIGHT · Make it FAST<br/>Zero Non-Human Tool Noise in Main Window"]
    L0 --> L1["L1: Architectural Bets ('Challenge with Hard Data')<br/>L1-1 Clean Context & Zero Hand-Coding · L1-2 Anti-Slop Single Maintainer · L1-3 Model-Cohort Depreciation"]
    L1 --> L2_1["L2-1: Universal Playbooks (UC-01..UC-06)<br/>Model × Task Conditional Rules + Active Duels (Duel-01..03)"]
    L1 -.->|"Loaded ONLY on demand (0 idle tokens)"| L2_2["L2-2: Domain Playbooks<br/>e.g. Autonomous Research & High-Stakes Data"]
    L2_1 <-->|"Promote / Sunset / Graduate to Linter"| L3["L3: Staging Observations & Tombstones<br/>prs/inbox/ + telemetry/flight_log.jsonl"]
```

### Signature Anti-Dogma Mechanisms

1. **Main-Window Cleanroom (`L0` + `L1-1`)**: Pure commonsense discussion happens directly with the human. **Every non-human interaction—even a single directory check, file read, shell command, or web lookup—is delegated to an isolated subagent**, returning only a compact receipt. Zero *Context Rot*, zero *IKEA Effect*.
2. **The Non-Trivial Negation Test (Anti-Slop Gate, `L1-2`)**: Negate every candidate rule before ingestion. If the negation is absurd (*"intentionally write bugs"*), the rule is zero-information platitude slop and rejected. Only rules whose negation is a real competing practice (*"split sequential tasks across a multi-agent relay"*) qualify.
3. **Right to Challenge & Active Duels (`L1-3` & `Duel-01..03`)**: Every `L2/L3` rule carries a `[Preconditions, Score, Sunset Trigger, Counter-Evidence Hook]` 4-Tuple. Moving capability boundaries (such as **same-seat adversarial self-audit vs. fresh-context Cold Judge on 2026+ reasoning models** in `Duel-01`) are settled via live `<80`-token telemetry rather than prompt religion. Mature deterministic checks graduate into static linters and retire to [`archive/tombstones.md`](./archive/tombstones.md), keeping [`SKILL.md`](./SKILL.md) `<= 75` lines.

---

## Quick Start & Installation

```bash
# Claude Code
git clone https://github.com/SatoriYoukai/deputy-commander.git ~/.claude/skills/deputy-commander

# OpenAI Codex CLI
git clone https://github.com/SatoriYoukai/deputy-commander.git ~/.codex/skills/deputy-commander

# Gemini CLI / Antigravity
git clone https://github.com/SatoriYoukai/deputy-commander.git ~/.gemini/config/skills/deputy-commander

# Or vendor into a specific repository
git clone https://github.com/SatoriYoukai/deputy-commander.git .agents/skills/deputy-commander
```

---

## License

Released under the [MIT License](./LICENSE).
