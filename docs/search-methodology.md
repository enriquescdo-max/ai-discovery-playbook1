# Search methodology — summary

**Source: Xu’s `mag-research/docs/search_methodology.md`, verified
live 10 Dec 2026. All numbers below are Xu-reported. The docs in that
repo carry the header: “Note: AI-generated technical report
(not line-edited by a human).”**

## Xu’s search (biology)

From 254,634 candidate non-human environmental SRA runs, four
zero-assembly filters:

1. Logan assemblability — skipped 52,815 shallow/degraded runs.
2. SRA STAT host filter — skipped 4,536 runs with ≥50% animal+land-plant
   or ≥15% human reads.
3. Within-study near-clones (`skani` ≥95% ANI) — skipped 5,670.
4. Zero-egress transport only.

From Phase 2 (run 34,526), hourly explore/exploit queue reranker
(Poisson GBDT novelty prior, Empirical-Bayes Gamma–Poisson
study/geography posteriors, self-rediscovery discount — 68% of
rediscoveries from same BioProject, 12% within 1 km).

Late probes (~$93): wild-animal guts (71–142 strict species/$),
16 Gbp cap lifted to 48 Gbp for extreme habitats, microbes inside
`library_source = GENOMIC` uploads, Sandpiper SingleM index across
913k SRA runs (AUC 0.960–0.975, 80% top-100 precision vs 6–10%
for metadata/ML rankers).

## Cost

“Across a 4.5-day cloud campaign, our Spot VM fleet processed
61,896 public metagenomes (~560–586 Tbp input; ~500 Tbp read after
depth caps) for ~$9,650 total cloud spend (under $10,000 all-in,
including the fleet, offline GUNC backfill, and cloud benchmarks),
averaging ~$0.14/metagenome.”

Ledger frozen at 60,104 runs ($8,602.26); late waves to 61,896 / ~$9,650.

**Conflicting / unverified:** podcast summaries say compute was
provided by EquiLibre (the trading firm). The repo says Spot cloud
(GCP `c3d`). Model/API token costs are not itemised in the docs read.
The “<$10,000” figure is therefore **cloud Spot spend only**, not
total project cost including Xu’s time or model calls. Flag this.

## Disclosed incidents

- `skani 0.4.0` batching bug dropped pre-built sketches, allowing
  4,692 duplicate MQ species to commit (merged post-hoc).
- Buggy dud-sample pre-gate dropped ~half of runs for 25 min in
  Phase 3 (107 of 249 commits produced zero bins).

## Data sources by field — verified examples only

| Field | Public / archival source (verified in this run) | Notes |
|---|---|---|
| Astronomy | MAST — Mikulski Archive for Space Telescopes (TESS, Hubble, JWST, Kepler); Gaia DR3 (~1.8bn sources); ZTF via IRSA; Pan-STARRS via MAST; SDSS; WISE/NEOWISE | Anthropic blog: “astronomers make petabytes of data publicly accessible through archives like MAST”. |
| Biology / metagenomics | INSDC: NCBI SRA / ENA / DDBJ — free, unrestricted, mirrored daily; accessions SRR/ERR/DRR, BioSample, BioProject. GTDB https://gtdb.ecogenomic.org ; GlobDB R232; SPIRE; Sandpiper SingleM index (913k SRA runs); Logan k-mer unitigs | Xu used SRA via AWS Open Data, GTDB R232, SPIRE, GlobDB, China GWH. Human data excluded — do not use human clinical data without ethics approval. |
| Maths | Mathlib; arXiv; Lean community repos | FLT/RH/Hadwiger all via Lean + Mathlib, pinned versions. |
| Physics / materials | Published papers (Web of Science in FormalGen — licensed, not free); arXiv:2611.41809; code github.com/lamm-mit/FormalGen | FormalGen’s corpus was licensed; check your institution’s access before copying this. |
| Law | US Code / CFR official XML (Office of Law Revision Counsel, eCFR); Congress.gov / govinfo.gov; Constitution, House Doc 110-50 | Lexifina repo lists exact editions: https://github.com/lexifina/lean-us-law |
| General archives | NASA HEASARC list: https://heasarc.gsfc.nasa.gov/docs/heasarc/other_archives.html ; NASA ADS; arXiv | — |
| Insurance / finance / other regulated fields | **No specific public source verified in this run.** Suggestion only (not a verified source): regulator filings, court records, open-data portals in your jurisdiction — verify licence, coverage, and whether the data are public before building on them. Do not invent a dataset URL. | The pattern transfers (public filings + a checker + a fallback threshold), but the source list must be built per jurisdiction. |

## How to design your own search

1. Start from the archive, not from new collection.
2. Filter cheaply before expensive steps (zero-assembly filters,
   pre-filters, depth caps).
3. Rank by yield per dollar, re-rank hourly / daily.
4. Keep a frozen scorer and a held-out truth set.
5. Log cost, yield, and failures — and publish them.
