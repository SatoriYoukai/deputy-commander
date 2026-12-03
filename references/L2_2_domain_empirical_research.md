# `L2-2` Domain Playbook: Autonomous Empirical Research & High-Stakes Data Pipelines (v0.1)

> **On-Demand Loading Policy**: Loaded **only** when orchestrating quantitative finance, machine learning experimentation, causal inference, or large-scale ETL pipelines (`0` token overhead during ordinary software engineering sessions). Distilled from real-world 100+ concurrent hypothesis waves and open to empirical challenge via `prs/inbox/`.

---

## 1. Evidence Fidelity & Anti-Illusion Gates

### `DR-01` | Multi-Dimensional Promotion Gate Against Single-Slice Survivorship · Score `0.93`
- **[Wound Provenance]**: A candidate signal posted `+24.40%` cumulative return on a single rebalancing anchor (Phase 0), but collapsed to `+1.61%` across all 20 rebalancing phases with benchmark-adjusted $\alpha = -0.26\%$ ($p = 0.844$); another apparent outperformer placed `98.48%` of holdings in illiquid micro-caps.
- **[Action]**: Never accept single-anchor backtests or single-seed ML splits. Require an **isolated Promotion Gate** running: (1) all rebalancing phases `0..H-1`, (2) `+1` period execution delay, (3) `2×–3×` transaction/impact cost stress, (4) strict Point-in-Time (PIT) investable universe stripping, (5) HAC factor-spanning regression, and (6) bootstrap Reality Check / SPA multiple-testing correction.
- **[Counter-Evidence Hook]**: For pure event-driven tick execution without periodic rebalancing phases, substitute phase-averaging with dual-sided capacity and latency-jitter stress tests.

### `DR-02` | Blind Identity, Never Blind Bytes: TOCTOU-Safe Binary Inspection & Full-Stream Hashing · Score `0.92`
- **[Wound Provenance]**: (1) Restricting blind reviewers to plain-text Markdown hid fabricated underlying `.parquet` return series (enabling binary inspection immediately caught a claimed `+10.20 bp` edge that was actually `-21.43 bp`); (2) A "fast" dataset checksum hashing only the top-left `10×20` slice stayed identical when row 121 prices were multiplied `5×`.
- **[Action]**:
  1. **Silent Gateway Redaction + Raw Artifact Access**: Redact internal run/project IDs silently at the gateway (`[REDACTED_ID]`) instead of throwing bureaucratic rejection errors, while granting blind reviewers single-handle TOCTOU-safe read access to raw `.parquet`/`.npz` binary artifacts.
  2. **Full-Stream Checksums**: Compute `1 MiB` streaming SHA-256 digests across entire dataset panels; forbid corner-slice checksum shortcuts.

### `DR-03` | Verify Payload Density, Never File Existence (`ok: True` Theatre) · Score `0.90`
- **[Wound Provenance]**: A literature ingestion pipeline reported `68` downloaded papers and `ok: True` unit tests, yet cold-seat mystery-shopper inspection revealed **`44/68` files were `82`-byte HTTP `403` anti-bot pages** marked `fulltext_delivered=True`; naive query expansion caused `71%` cross-lingual retrieval drift.
- **[Action]**: Audit ingested corpora on **extracted character count distributions, page counts, title alignment, and raw byte digests**. Mark blocked fetches `body_read=false` honestly rather than padding counts; rank retrieval by exact-phrase boost + deduplicated BM25 backfill.

---

## 2. High-Concurrency Compute, Storage & Long-Horizon KV Cache Physics

### `DR-04` | Prefix KV Cache Conservation Law (`3.9% -> 90.2%`) · Score `0.94`
- **[Wound Provenance]**: Truncating multi-turn agent history via a `48k` sliding window shifted leading prompt bytes on every turn, crashing inference gateway Prefix KV Cache hit rates to **`3.9%`**, inflating compute bills, and inducing amnesia (`10,654` repetitive 10-line probe scripts). Restoring `350k+` strict **Append-Only** windows + infrequent high-watermark (`85%–95%`) block compaction + deterministic `project + role` cache salt lifted cache hits to **`90.2%`**.
- **[Action]**: Forbid per-turn head sliding windows, dynamic timestamps in system prefixes, or unsorted tool schemas. Offload large tool outputs to disk and return `summary + path + sha256`.

### `DR-05` | Storage Tiering (Metadata on Fast NVMe, Bulk Panels via Read-Only `mmap`) & Keep-Awake Consumers · Score `0.91`
- **[Wound Provenance]**: Four unconstrained research tasks materialized `33.54 GB` of intermediate matrices onto the primary system volume (leaving `0.32 GB` free and crashing SQLite WAL); switching to drain-once external consumers caused `open=66` WIP queue pileups when upstream ideation accelerated, while worker pools that exited idle threads early starved `19` late-arriving jobs behind a single surviving thread.
- **[Action]**:
  1. Keep SQLite WAL state ledgers on fast local NVMe (`< 6–25 MB` footprint per task) and serve multi-GB feature panels from bulk storage via read-only `mmap` and hash-addressed workspace inheritance.
  2. Configure worker pools to **sleep/poll on empty queues within wall-clock budgets** rather than exiting threads early; pace upstream ideation to bottleneck capacity via Theory of Constraints (Drum-Buffer-Rope).
  3. Bind queued + execution time to a single **`time.monotonic() + budget` absolute deadline** so SSE `: ping` frames cannot create immortal zombie streams.

### `DR-06` | Zero-Penalty Andon Checkpoints (`clarification_needed`) · Score `0.89`
- **[Wound Provenance]**: Blocking task exit until every mounted utility tool received a rating trapped engineers who discovered upstream data-schema ambiguities—forcing fake ratings or knowingly flawed backtests, while discarding cleaned intermediate tables on restart.
- **[Action]**: Exempt `clarification_needed` and data-falsification exits from all administrative form gates, automatically snapshot `checkpoint_workspace` outside DB locks, and inherit prior workspace state seamlessly once clarified.

---

## 3. Four-Layer Causal Attribution for Autonomous Research Retrospectives

### `DR-07` | Never Confuse Pipeline Bugs with Paradigm Failure (or Vice Versa) · Score `0.90`

| Causal Layer | Core Falsifiable Question | Correct Remedy When Falsified |
| :--- | :--- | :--- |
| **Layer 1: Paradigm × Base Model Ceiling** | Given clean tools and true data, can current frontier models originate non-trivial mechanisms and detect subtle data traps autonomously? | Upgrade base models or inject human thesis anchors—do not blame wrapper scripts |
| **Layer 2: Core System Principles**<br>(Asset Accumulation / Atomic Split / Context Isolation / Adversarial Critique) | Does context isolation actually prevent shared-weight mode collapse? Does adversarial `Skeptic` review catch fatal flaws without smoothing bold ideas into bland utilities? | **Redesign the research architecture from first principles**—never paper over Layer-2 falsification with minor patches |
| **Layer 3: Institutional Role Boundaries** | Do handoff boundaries between Ideation, Review, Workshop, and Blind Gate generate avoidable `clarification_needed` friction? | Adjust role seams locally (e.g., grant 5-minute read-only Stage-0 schema probes before spec freeze) |
| **Layer 4: Pipeline & Harness Fidelity** | Are KV cache hit rates, full-text delivery rates, file locks, and transient `502` retries lossless? | Fix deterministically in code and lock into static invariant checks |
