# AI Discovery Playbook

**Make amazing discoveries in any field with AI agents: tools, prompts, and verification — from the bacteria and dwarf-planet breakthroughs.**

> ## ⚠️ Candidate — not confirmed
>
> Everything in this repo is about **candidate** discoveries, not confirmed ones.
> The headline numbers below are **reported by the original researchers, not
> independently reproduced**. Do not drop the word “candidate”.
>
> - Ryan Xu’s bacteria: **235,511 medium-quality novel prokaryotic species
>   reported** (225,219 bacterial + 10,292 archaeal) — Xu-reported, from
>   AI-generated technical reports that were **not line-edited by a human**.
>   No peer review. No independent reproduction found as of 10 Dec 2026.
>   The full ~220 GB catalogue was **not yet released** as of 10 Dec 2026.
> - Nolan Koblischke’s dwarf planet, TESS TNO-2: a **candidate only**,
>   700–900 km. No Minor Planet Center recognition as of Dec 2026.
>   Preprint not peer-reviewed. It was independently found by an MIT team —
>   that independent match is the strongest validation, not the AI alone.
> - Fermat / Riemann / Hadwiger / FormalGen / Lexifina: Lean-checked
>   formalisations, not settled peer-reviewed mathematics, physics, or law
>   in the usual sense. See `docs/` for the exact caveats.

## What this repo is

A replicable playbook distilled from the AI discoveries in the YouTube video
[“AI’s Latest Breakthrough Discovered New Hidden Species”](https://www.youtube.com/watch?v=k52OTv9iMSk)
— In the Loop AI / Yahoo Finance, 10 Dec 2026, host Ejaaz Ahamadeen —
and from the primary sources behind it, researched 10 Dec 2026.

The pattern that repeats in every verified case:

1. **Pick a large public archive that is under-searched**, not new data collection.
   The discovery was already in the archive.
2. **One hard prompt, with a reachable fallback and hard limits.**
3. **Let the agent write / rebuild its own tools**, and test them on
   synthetic / planted cases.
4. **Run overnight / multi-day with a yield-per-dollar queue.**
5. **Verify independently, in a different way from the discovery** —
   repeat detection in independent data, a hold-out control, a kernel/checker
   (Lean, CheckM2/GUNC), human expert review.
6. **Publish code + reports + provenance; claim “candidate”, not “confirmed”,
   until the independent check lands.**

## What this repo is not

- It is **not** a claim that 235,000 new species were confirmed, that a new
  dwarf planet was recognised, that the Riemann Hypothesis is settled, or
  that US law was “proved”.
- It is **not** Xu’s prompt or model. **Xu’s exact prompt, model name, and
  agent instructions are not public** — see `prompts/prompt-reconstruction.md`.
  Do not invent them.
- It is **not** a biology, astronomy, or law textbook. It is a starter
  structure, with sources, so you can adapt the pattern to your own field.
- It does **not** contain any catalogue data. See `data/provenance.md` —
  do not commit a 220 GB catalogue here.

## Quickstart

1. Read `verification/checks.md` first. If you cannot pass that checklist,
   do not claim a discovery.
2. Pick a field in `examples/` and a public archive in `docs/search-methodology.md`.
3. Copy a template from `prompts/prompt-reconstruction.md` — labelled
   **RECONSTRUCTION**, not verbatim — except Koblischke’s prompt in
   `prompts/prompt-verbatim.md`, which is the only verbatim prompt in this repo.
4. Set the limits in `prompts/system-prompt.md`: own directory only,
   storage cap, no destructive tools, no human/clinical/pathogen data
   without approval.
5. Pilot on 10–100 samples before scaling to thousands. Budget per sample,
   log cost, and publish failures as well as successes.

## The two headline cases

### Bacteria — Ryan Xu

- Who: Ryan Xu, ML Research, EquiLibre Technologies, Prague.
  Source: https://ryanxu.net/ ; https://github.com/ry-xu
- Repo: https://github.com/ry-xu/mag-research — “Core MAG reconstruction
  code, pure-CPU speedups, benchmarks, and technical reports from a
  61,896-metagenome discovery run.” 1 commit, “Initial public release”,
  8 Dec 2026. Rust / Python.
- Run (Xu-reported): 61,896 public metagenomes, ~560–586 Tbp input,
  4.5 days, ~$9,650 Spot-cloud spend, ~$0.14/metagenome.
  That is **cloud Spot spend only** — not Xu’s time or model/API costs.
- Headline (Xu-reported): 235,511 medium-quality novel prokaryotic species
  after 5-reference deduplication; 100,925 high-quality. Bacterial only:
  225,219 novel clusters, 97,886 high-quality, conservative floor 195,494.
- Speedup qualifier: **11.7–13.9× for reads→MAGs; ~1.5–2.0× full-stack
  with stock-faithful official QC.** See `tools/README.md`.
- Catalogue: **not released as of 10 Dec 2026.** ~220 GB compressed,
  Hugging Face link promised “within the next week”, no link on 10 Dec.

### Dwarf planet — Nolan Koblischke

- Who: Nolan Koblischke, PhD student in astrophysics, University of Toronto
  (galaxies specialist; had never searched for a dwarf planet).
- Model: Claude Fable 5.2, released early Nov 2026. Prompt sent 9 Nov 2026.
  Candidate found in **just under 5 hours**.
- Source: Anthropic research blog, 8 Dec 2026, updated 9 Dec 2026:
  https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data
- Also: *Scientific American*, 8 Dec 2026:
  https://www.scientificamerican.com/article/astronomer-discovers-new-dwarf-planet-with-anthropics-claude/
- What Claude did: wrote its own shift-and-stack software, chose the
  crowded northern Milky Way band, tried **up to 25,000 possible paths
  per sky patch**, tested starlight-removal on fake objects planted in
  real images. First hit in TESS images, Dec 2019; re-found in TESS
  2022 and 2023, then Zwicky Transient Facility, then Pan-STARRS 2010–2014.
- Independent check: MIT team, Han et al., arXiv:2611.18452, submitted
  13 Nov 2026, https://arxiv.org/abs/2611.18452 — independently found
  the same object, TESS TNO-2. Koblischke was invited as co-author.
- Human verification: Subaru Telescope image, 3 Dec 2019, Hawaii — the
  object sat exactly where predicted; that image had not been used to
  calculate the orbit. Measurements submitted to the Minor Planet Center.
- Size: **700–900 km**, about one-third Pluto’s diameter, around 20th
  largest dwarf planet / candidate. It did **not** find Planet Nine —
  the headline goal failed; the fallback goal succeeded.

## Repository layout

```
ai-discovery-playbook/
├── README.md
├── prompts/
│   ├── prompt-verbatim.md        # ONLY Koblischke's verbatim prompt
│   ├── prompt-reconstruction.md  # Templates A–D, labelled RECONSTRUCTION
│   └── system-prompt.md          # Agent role, limits, safety rules
├── tools/
│   └── README.md                 # Xu mag-research tools, speedups, SDK
├── verification/
│   └── checks.md                 # §5.4 checklist, who checked what
├── examples/
│   ├── biology.md
│   ├── astronomy.md
│   ├── law.md
│   └── insurance.md              # TEMPLATE ONLY — gap, no dataset URLs
├── data/
│   └── provenance.md             # Link to sources only — no catalogue
├── docs/
│   ├── pipeline.md
│   ├── quality.md
│   └── search-methodology.md
├── LICENSE                       # MIT
└── CITATION.md
```

## Verification status (10 Dec 2026)

- **Verified live, 10 Dec 2026:** Anthropic dwarf-planet blog (8 Dec 2026);
  Anthropic Fermat blog (4 Sep 2026); Lexifina law blog (5 Dec 2026);
  Ryan Xu GitHub profile and `ry-xu/mag-research` repo and its
  `docs/` (quality_and_validation, catalog_access, speedups, taxonomy,
  search_methodology, pipeline) — all AI-generated, not human line-edited.
- **Verified — index / secondary:** arXiv papers, MIT Tech Review,
  Isomorphic Labs Series C, OpenAI Jalapeño, Scientific American.
- **Unverified / inferred:** the video’s labs-segment wording (no full
  transcript located); any specific “OpenAI DNA data spending” figure;
  robotics claims; Xu’s prompt/model; the “125-word prompt” figure
  (see correction in `prompts/prompt-verbatim.md`); podcast claims
  that ~50% of Xu’s species were approved by three scientists.
- **Could not access:** Xu’s original X thread,
  https://x.com/small_LM/status/2130348094030045526 — x.com blocked by
  policy on 10 Dec 2026. Not re-attempted.

## Sources

Full source list with URLs, dates, and verification flags is in
`CITATION.md`. Key primary sources:

- Video: https://www.youtube.com/watch?v=k52OTv9iMSk
- Anthropic — dwarf planet: https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data (8 Dec 2026)
- Anthropic — Fermat: https://www.anthropic.com/research/formalizing-fermats-last-theorem (4 Sep 2026)
- Xu — mag-research: https://github.com/ry-xu/mag-research (8 Dec 2026)
- Lexifina — law: https://lexifina.com/blog/logical-errors-in-us-law (5 Dec 2026)
- Han et al. — TNOs: https://arxiv.org/abs/2611.18452 (13 Nov 2026)
- FormalGen: https://arxiv.org/abs/2611.41809 (30 Nov 2026)
- Claude Agent SDK: https://code.claude.com/docs/en/agent-sdk/overview

## Licence

MIT — see `LICENSE`. Note Xu’s `mag-research` has its own mixed
licensing (original code MIT; some patches/wrappers GPL-3.0 / BSD-3-Clause-LBNL).
This repo does not redistribute Xu’s code.

## Contributing

Add an example only with a public archive, a checker, a provenance
record, and a verification note. Do not add a claimed discovery
without an independent check, and do not remove the word “candidate”.
