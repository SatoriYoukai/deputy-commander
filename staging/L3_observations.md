# `L3` Staging Observations Pool (v0.1)

> **Purpose**: Holds promising single-wave observations and hypotheses awaiting cross-project validation (`Confidence Score: 0.30 – 0.60`).
> - **Promotion (`L3 → L2`)**: Requires `>= 3` independent task confirmations (or a completed `Active Duel`) + passing the **Non-Trivial Negation Test** + full 4-Tuple specification.
> - **Expiration (`L3 → Tombstone`)**: Falsified by controlled counter-evidence, or automatically pruned after `90` days without corroboration to prevent memory bloat.

---

## Active Staging Hypotheses

### `OBS-01` | Cost-Benefit of Micro Self-Falsification Triggers Before Tool Commit · Score `0.52`
- **Signal**: Tsui (`arXiv:2507.02778`) showed minimal role-decoupling tokens sharply reduce self-correction blind spots (`89.3%` reduction on non-reasoning baselines), whereas 2026 extended-thinking models already perform internal search.
- **What to Measure**: Does asking a frontier builder subagent to state *"1 realistic production input most likely to break this patch"* right before final commit reduce Cold Judge rejection rates enough to justify the extra output tokens?

### `OBS-02` | Adversarial Reviewer Over-Smoothing (*Skeptic Conservatism Bias*) · Score `0.55`
- **Signal**: Strong adversarial critics reliably catch look-ahead bias and security flaws, but occasionally pressure high-upside unconventional designs into conservative boilerplate.
- **What to Measure**: Compare rejection rubrics that strictly separate **hard objective defects (veto)** from **taste/prior disagreements (record dissent, allow experiment)**.

### `OBS-03` | External `CURRENT_INTENT.md` Checkpointing in `>40`-Turn Human Ideation · Score `0.48`
- **Signal**: Even when the Deputy Commander delegates 100% of tool calls to keep the main window clean, pure human requirement shifts across `>40` conversational turns can leave superseded early constraints in attention.
- **What to Measure**: Test having a lightweight subagent refresh a `< 60`-line external intent snapshot every `15–20` human turns on long product-design sessions.
