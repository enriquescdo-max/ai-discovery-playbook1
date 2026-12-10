# Tools — Ryan Xu’s mag-research, and the agent SDK

## Ryan Xu — `mag-research`

Repo: https://github.com/ry-xu/mag-research

- Description (verbatim): “Core MAG reconstruction code, pure-CPU
  speedups, benchmarks, and technical reports from a 61,896-metagenome
  discovery run.”
- Language: Rust, 4 stars, 0 forks (10 Dec 2026). 1 commit,
  “Initial public release”, 8 Dec 2026.
- README note: “Code and technical reports (docs/) in this repository
  were written by AI agents, steered by Ryan Xu.”
- Licence: original code MIT; patches/wrappers derived from GPL-3.0
  tools (`megahit_exact`, `checkm2_cascade99`, `gunc_cascade99`)
  under GPL-3.0; `metabat2_fast` under BSD-3-Clause-LBNL.
  See `THIRD_PARTY_NOTICES.md` in that repo.
- Requirements (from that repo): Rust stable edition 2021, no
  crates.io dependencies; C++20 with zlib, libdeflate, OpenMP;
  Python 3.10+ (tested 3.12) with numpy, scipy, pandas, numba.
- External tools / databases **not redistributed**: skani 0.4.0,
  CheckM2 1.1.0, GUNC 1.1.1, DIAMOND, Pyrodigal.
- “All published catalog scores were computed with 100% unmodified
  official CheckM2 1.1.0 and GUNC 1.1.1.”

### Layout (verified live, 10 Dec 2026)

- `crates/bm-graph` — Multi-k de Bruijn assembler with in-graph
  read-touch mapping (replaces MEGAHIT + minimap2/samtools), Rust
  (+ optional Apple Metal)
- `crates/bm-onephase` — One-phase binning solver core (shared library
  called by `python/opus_onephase`), Rust
- `python/opus_onephase` — One-phase solver driver: graph loading,
  features, solve, readout, bin output, Python
- `crates/bm-uemb` — Pure-CPU per-unitig embeddings, Rust
- `crates/bm-scg-m4` — Single-copy marker HMM scanner used by the solver, Rust
- `crates/bm-qc` — Fast C++20 pre-filter selecting candidate bins for
  official CheckM2
- `crates/bm-sketch` — FracMinHash sketcher, Rust
- `tools/speedups/` — 11 pure-CPU speedups: `megahit_exact, megahit_99,
  hyper_multik, fastcov3, metabat2_fast, sb2_native, skani_turbo,
  checkm2_cascade99, gunc_cascade99, bettercheck, bettergunc`
  (C++20, Rust, Python)
- `bench/score.py` — Frozen truth-based benchmark scorer
  (SHA-256 prefix 00b6c239)
- `data/` — Campaign tables (`era_summary.csv,
  niche_hotspots_verified.csv, counterfactual_model.json`)
- `docs/` — `speedups.md, pipeline.md, ablations.md, benchmarks.md,
  quality_and_validation.md, taxonomy.md, search_methodology.md,
  catalog_access.md`

### Speedups — the “~10×” qualifier

Source: `docs/speedups.md` in `mag-research` (verified live, 10 Dec 2026).
All numbers below are Xu-reported.

| Tool | Category | Speedup (CPU-s) |
|---|---|---|
| `megahit_exact` | bit-exact | 2.7× |
| `megahit_99` | ~99% match | 6.6× geomean |
| `hyper_multik` | free rewrite | 12.3× / ~13.6× held-out |
| `fastcov3` | ~99% match | 16.1× |
| `metabat2_fast` | ~99% match | 14.7× |
| `sb2_native` | ~99% match | 21.9× |
| `skani_turbo` | ~99% match | 25.7× CPU / 114× wall |
| `checkm2_cascade99` | ~99% match | 2.23× |
| `gunc_cascade99` | ~99% match | 1.92× |
| `bettercheck` | free rewrite | ~65× to 1,500× |
| `bettergunc` | free rewrite | ~2,000× |

End-to-end (matched 8 threads, pure-CPU, Apple M5 Ultra 36 cores /
256 GiB, CPU-seconds primary metric):

- **Reads→MAGs: accelerated standard tools 11.7–13.9×** vs stock
  MEGAHIT+SemiBin2/MetaBAT2; bit-exact only 2.5–3.0×.
  Own pipeline 7.0–9.7×, recovering more held-out HQ.
- **Full stack with stock-faithful QC: only ~1.5–2.0×**
  (Amdahl: stock GUNC takes 73–85% of remaining CPU).
  Swapping stock GUNC for `bettergunc` lifts full-stack to 6.8–10.4× —
  **but `bettercheck` / `bettergunc` were NOT used for published
  catalogue scores** (lower sensitivity on divergent bacteria).

**Present it as: “≈10× for assembly+binning, ≈2× full-stack with
official QC.”** Do not present “10×” without that qualifier.

### Pipeline in brief

See `docs/pipeline.md` in this repo for the full summary. In short,
from Xu’s own docs (AI-generated, not human line-edited):

- Streaming de Bruijn graph, k = 21, 31, 49, 73, 95, 119;
  faster 4-k ladder k = 31, 59, 89, 119 with `--fast` produced
  ~80% of the catalogue.
- One-phase solver: each candidate genome assigns integer copy
  numbers to unitigs; minimises flow + composition + ends + SCG.
- Production cloud: CPU-only GCP `c3d` Spot VMs, zero-egress
  `.sra` pulled from AWS Open Data (`sra-pub-run-odp`).
- `bm-qc` pre-filter forwarded 25.6% of bins. `skani` pre-strip
  removed 321,893 already-known bins before gene calling.
- Central dedup: 8-shard parallel `skani` vs GTDB R232 + SPIRE v1.

### Disclosed incidents

- `skani 0.4.0` batching bug dropped pre-built sketches, allowing
  4,692 duplicate MQ species to commit (merged post-hoc).
- Buggy dud-sample pre-gate dropped ~half of runs for 25 min in
  Phase 3 (107 of 249 commits produced zero bins).

Disclose bugs like this in your own run. They are what make the
next run trustworthy.

## Claude Agent SDK

Official docs: https://code.claude.com/docs/en/agent-sdk/overview

> “Build production AI agents with Claude Code as a library…
> The Agent SDK gives you the same tools, agent loop, and context
> management that power Claude Code, programmable in Python and
> TypeScript.”

- Install: `npm install @anthropic-ai/claude-agent-sdk` /
  `pip install claude-agent-sdk`
- Auth: `export ANTHROPIC_API_KEY=…` (SDK does not read `.env`).
- Built-ins: Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch;
  hooks (`PreToolUse, PostToolUse, Stop, SessionStart…`); subagents
  (`.claude/agents/`); MCP servers for external tools/data;
  permissions (`allowed_tools / disallowed_tools`, permission modes);
  sessions (JSONL transcripts); `max_turns` / `max_budget_usd` limits.
- Formerly Claude Code SDK.
- Alternatives used in the cases in this repo: OpenAI Codex / GPT
  models (MIT TNO team for code/figures; FormalGen agents all on
  GPT-6 Astra), Gemini 4 Carbon harness (Hadwiger).
- **Do not assume Xu used Claude — his repos name no model.**

## Scaffolding that made the hard cases work

- Prove2Me-style DAG of sub-tasks (FLT: statement/proof separation,
  natural-language descriptions for reuse) — without it, FLT agents
  “lost track of project state and stopped collaborating effectively”.
  For a non-maths field, the equivalent is a frozen task list + a
  scorer that cannot be gamed (Xu: `bench/score.py`, SHA-256 prefix
  00b6c239; FormalGen: Lean certificates + simulation).
- Give the agent the existing domain tools and permission to rewrite
  them, but **keep the official checker untouched for scoring**.
- Benchmark on a tiny held-out tier first (Xu: 20–25 truth genomes),
  then scale.

## Other repos referenced in this playbook

- Xu `genome-research`: https://github.com/ry-xu/genome-research
  (Python, 16 stars, 1 fork, 24 Nov 2026 — “Research findings by
  AI research agents, steered by Ryan Xu”)
- FormalGen: https://github.com/lamm-mit/FormalGen (Apache 2.0,
  per secondary reporting)
- Lexifina `lean-us-law`: https://github.com/lexifina/lean-us-law
  (Lean 4, CC0, 295 stars, 26 forks, 10 Dec 2026)
- RH dashboard: https://github.com/nasqret/riemann-rev
