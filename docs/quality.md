# Quality and validation — summary

**Source: Xu’s `mag-research/docs/quality_and_validation.md`, verified
live 10 Dec 2026. All numbers below are Xu-reported. The docs in that
repo carry the header: “Note: AI-generated technical report
(not line-edited by a human).” No peer review, no independent
reproduction found as of 10 Dec 2026.**

## Candidate counts — reconcile the three numbers

| Stage | MQ / Strict QS>50 / HQ |
|---|---|
| Raw campaign, 61,896 metagenomes, ~560–586 Tbp | 6,605,244 candidate bins → 887,150 CheckM2 MQ; 320,621 committed prokaryotic reps |
| Canonical 95% ANI species (pre-GUNC) | 289,360 / 224,144 / 129,426 |
| After 100% official GUNC 1.1.1 filter | 285,147 / 219,923 / 127,796 |
| **Headline 5-way novel (95% ANI / 25% AF, vs GTDB R232, SPIRE v1, China GWH, GlobDB R232, 430,670 post-Sep-2025 public MAGs)** | **235,511 / 177,774 / 100,925** — Bacteria 225,219 MQ / 97,886 HQ; Archaea 10,292 MQ / 3,039 HQ |
| Conservative study-blocked floor (exclude all runs from 1,378 SRA studies where authors published MAGs) | 204,143 / 154,963 / 88,713 — bacterial floor 195,494 MQ |

So: video “235,000+” = total MQ headline; Bluesky chart
“225,219 novel clusters, 97,886 high-quality, conservative floor
195,494” = **bacterial only**
(https://bsky.app/profile/quantumtumbler.bsky.social/post/3n46vytj4fk2c,
8 Dec 2026, chart explicitly “reported figures, not independently
reproduced. Catalog not yet released.”).

GTDB R232 reference: 189,801 species clusters in that chart;
GTDB forum announcement 15 Apr 2026 says R11-RS232 comprises
901,341 genomes organised into 199,923 species clusters — the
189,801 figure is the chart author’s bacterial subset / earlier
count; flag the discrepancy, do not merge.
Source: https://forum.gtdb.ecogenomic.org/t/announcing-gtdb-r11-rs232/826

## Quality tiers

- MQ = CheckM2 ≥50% complete, ≤10% contamination + GUNC pass.
- Strict QS>50 = completeness − 5×contamination >50 + GUNC.
- HQ = ≥90% complete, <5% contamination + GUNC,
  **does NOT require rRNA/tRNA operons** (CheckM2 HQ, not full MIMAG HQ).

Plus: 7,600 giant viruses (2,488 HQ) and 997 microbial eukaryotes
(179 HQ) — internally deduplicated, **not** exhaustively deduplicated
vs specialised catalogues (GVMAG/GOEV, TOPAZ/SMAGs); CheckV is
phage-calibrated so viral completeness/contamination are approximate.

## Taxonomy

- ~80% of novel species sit below 80% ANI to any public reference.
- GTDB-Tk 2.8.0 placements + FastTree2 / IQ-TREE3 bootstraps.
- Candidate new bacterial phylum **B2** strongly supported
  (sister to Cyanobacteriota, 10/10 FastTree, IQ-TREE LG 99.4/100),
  **B4** borderline phylum/class, **B1** demoted to candidate class
  (nested 100/100 in Actinomycetota).
- Central: 1–2 candidate phyla, 5–6 candidate classes,
  39 candidate orders floor / 110 projected, ~552 candidate families projected.
- “All deep higher-rank placements below are computational candidate
  lineages on GTDB R232; formal nomenclature requires community
  curation and type-material / SeqCode review.”
- No human metagenomes targeted; every MAG retains SRA Run
  (`SRR/ERR/DRR`), BioSample, BioProject provenance.

## The general lesson

- Report the waterfall, not the headline: raw → QC → dedup → floor.
- Report per-tier counts, per-reference dedup, and sensitivity
  to threshold choice.
- A candidate is not a species / object / proof until an independent
  body recognises it.
