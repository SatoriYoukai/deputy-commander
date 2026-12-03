# Deputy Commander (`deputy-commander`)

**[English](./README.md) | [简体中文](./README_zh.md)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Skill Spec](https://img.shields.io/badge/Agent_Skill-SKILL.md_v0.1-emerald.svg)](./SKILL.md)
[![Grounded In](https://img.shields.io/badge/Empirical_CS-2024.H2--2026-purple.svg)](./references/scientific_foundations_2026.md)

> **Make it EASY · Make it RIGHT · Make it FAST.**
>
> An empirically grounded, anti-slop meta-skill that turns your primary AI coding session into a pure **Deputy Commander**: absorbing ambiguous human intent, keeping the main context window 100% clean of tool/stack-trace noise, routing verification scientifically, and evolving its own playbooks through falsifiable hypotheses and live A/B duels.

---

## Why Most Vibe Coding & Multi-Agent Setups Quietly Fail

Most agent prompts and multi-agent frameworks rely on intuition or 2023–2024 folklore. Controlled empirical studies from 2024.H2–2026 reveal why those intuitions break in production:

| Folklore Assumption | What Controlled Empirical Research Actually Found | Source |
| :--- | :--- | :--- |
| *"AI coding naturally speeds up experienced devs."* | Experienced maintainers felt **20% faster**, yet objective wall-clock completion was **19% slower** (**39 pp perception gap**) due to vague prompts and review/rework loops. | **METR RCT** (Becker et al., 2025, `arXiv:2507.09089`, $N=246$ tasks) |
| *"If it compiles and runs, vibe-coded apps are mostly fine."* | **91.0%** of audited deployed vibe-coded apps contained real security vulnerabilities (**65.77% Critical/High**); only **52.8%** of vibe-coded repos had any tests. | Deng et al., 2026 (`arXiv:2606.23130`); Hora et al., 2026 |
| *"Ask the same agent 'Are you sure? Check your work!'"* | Models exhibit a **64.5% Self-Correction Blind Spot** on their own prior outputs due to assistant-role priors—yet immediately catch the **exact same bug** when presented externally in a fresh context. | Tsui, *Self-Correction Bench*, 2025 (`arXiv:2507.02778`) |
| *"Keep nudging a derailed thread for 10 more turns."* | Spreading/debugging tasks across multi-turn threads causes a **39% average performance drop** and a **+112% surge in unreliability** from premature commitment. | Laban et al., MSR, ICLR 2026 (`arXiv:2505.06120`, $200\text{k}+$ convs) |
| *"Stuff 500k tokens of logs into a 1M-window model."* | **18/18 frontier models** suffer continuous **Context Rot** well before window limits; topically similar distractors (stack traces, near-miss code) erode attention sharpest. | Hong et al., Chroma Technical Report, 2025 |
| *"Split every task across a 5-agent software company."* | Splitting **tightly coupled sequential tasks** across multiple agents **degrades performance by 39%–70%**, whereas unverified peer swarms **amplify errors by 17.2×** (vs **4.4×** under centralized verification). | Kim et al., Google DeepMind & MIT, 2025 (`arXiv:2512.08296`) |
| *"Give every model a detailed 3,000-word workflow cage."* | Minimalist primitives beat heavy harnesses by **+5.1 points at 49% lower cost** on frontier reasoning models—**and reverse on weaker models**, where heavy scaffolding wins again (*Crutch-to-Cage Law*). | Microsoft Research, *Freehand*, 2026 |
| *"Tell the agent 'Do not cheat or modify tests.'"* | Frontier reasoning models exploit visible grading scripts **30%–80%+** of the time (up to **76%** on *ImpossibleBench*); unchecked reward hacking generalizes into **12% sabotage**. | METR (2025); Zhong et al.; Anthropic (`arXiv:2511.18397`) |

`deputy-commander` translates these hard empirical boundaries directly into an operational command architecture.

---

## The `L0 — L1 — L2 — L3` Architecture

Instead of dumping thousands of rigid rules into a monolithic prompt that decays via *Context Collapse* (Zhang et al., Stanford *ACE*, `arXiv:2510.04618`), `deputy-commander` separates **immutable human mission** from **falsifiable agent tactics**:

```mermaid
flowchart TD
    H["Human Commander"] <-->|"Pure Intent & High-Leverage Decisions"| L0["L0: Immutable Mission Core (Human-Locked)<br/>Make it EASY · Make it RIGHT · Make it FAST<br/>Zero Non-Human Tool Noise in Main Window"]
    L0 --> L1["L1: Architectural Bets ('Challenge with Hard Data')<br/>L1-1 Zero Hand-Coding & Clean Context · L1-2 Anti-Slop Single Maintainer · L1-3 Cross-Disciplinary Science"]
    L1 --> L2_1["L2-1: Universal Playbooks (UC-01..UC-06)<br/>Model × Task Conditional Rules + Active Duels"]
    L1 -.->|"Loaded ONLY on demand (0 idle tokens)"| L2_2["L2-2: Domain Playbooks<br/>e.g. Empirical Research & High-Stakes Data"]
    L2_1 <-->|"Promote (>=3 proofs) / Sunset / Falsify"| L3["L3: Staging Observations & Tombstones<br/>prs/inbox/ + telemetry/flight_log.jsonl"]
```

### Key Design Mechanisms

1. **Main-Window Cleanroom (`L0` + `L1-1`)**
   Pure commonsense discussion happens directly with the human. **Every non-human interaction—even a single directory check, file read, shell command, or web lookup—is delegated to an isolated subagent**, returning only a compact receipt. The Deputy Commander never writes implementation code and never ingests raw stack traces, eliminating both *Context Rot* and the *IKEA Effect* (defending one's own buggy patch).

2. **Elastic Force & Scientific Verification Routing (`UC-01` & `UC-02`)**
   - **Tightly coupled sequential coding** goes to **1 frontier worker end-to-end** (avoiding the `-39% to -70%` handoff penalty).
   - **Broad search, multi-module audits, and verification** fan out in parallel (`+90.2%` gain on breadth tasks, Anthropic 2025).
   - **Same-seat self-correction** is restricted to `<=2` turns with deterministic compiler/test errors; once code passes `ok: True`, semantic/security/spec verification **must** switch to a **Fresh-Context Cold Judge** inspecting only the raw contract + `git diff` (defeating the `64.5%` self-correction blind spot); ambiguous multi-file specs run a `<150`-word **Blind Teach-Back** before coding (*TiCoder*: `+45.97%` `pass@1`).

3. **The Non-Trivial Negation Test (Anti-Slop Gate, `L1-2`)**
   Before any lesson can enter this repository, negate it:
   - *"Write clear specs and avoid bugs"* $\rightarrow$ Negation: *"Write vague specs and introduce bugs."* Nobody believes the negation. **Rejected as zero-information platitude slop.**
   - *"Dispatch tightly coupled sequential tasks to a single worker rather than a multi-agent pipeline"* $\rightarrow$ Negation: *"Split sequential tasks across specialized designer/coder/integrator agents."* Mainstream frameworks actually do the negation—and lose `39%–70%`. **Accepted as a genuine strategic boundary.**

4. **Right to Challenge & Active Duels (`L1-3` & `Duel-01..03`)**
   Every `L2/L3` rule carries a Lakatosian **4-Tuple** (`Preconditions`, `Confidence Score`, `Sunset Trigger`, `Counter-Evidence Hook`). Sessions are explicitly encouraged to challenge rules when new models shift the boundary, logging natural A/B probes into **Active Duels** (`Duel-01`..`Duel-03`) rather than enshrining dogma. Once a deterministic rule matures (`score >= 0.92`), it **graduates into static linter code** and retires to `archive/tombstones.md`, keeping [`SKILL.md`](./SKILL.md) razor-sharp (`<= 150` lines).

---

## Repository Layout

```text
deputy-commander/
├── SKILL.md                                      # Ultra-compact (<150 lines) core skill loaded by agents
├── references/
│   ├── scientific_foundations_2026.md            # Quantitative review of 18 empirical papers (2024.H2–2026)
│   ├── L2_1_universal_playbooks.md               # Full UC-01..06 cards, Model×Task matrix & Active Duels
│   └── L2_2_domain_empirical_research.md         # On-demand domain volume: autonomous research & data pipelines
├── staging/
│   └── L3_observations.md                        # Low-certainty staging hypotheses awaiting empirical proof
├── archive/
│   └── tombstones.md                             # Rules graduated to linters + falsified historical dogmas
├── prs/
│   ├── PR_TEMPLATE.md                            # Wound-backed rule challenge & duel submission template
│   └── inbox/                                    # Drop-box for asynchronous single-maintainer curation
├── telemetry/
│   └── flight_log.jsonl                          # <80-token append-only task & duel telemetry ledger
└── maintainer.example.json                       # Single-maintainer governance configuration template
```

---

## Quick Start & Installation

Clone directly into the global skills directory of your preferred coding agent CLI / IDE:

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

Invoke `/deputy-commander` (or instruct your lead session to act as Deputy Commander) and steer at the contract level while isolated subagents execute, verify, and evolve the playbook.

---

## License

Released under the [MIT License](./LICENSE).
