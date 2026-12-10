# Example — Biology (Xu-style)

**Status: candidate only. Xu-reported, AI-generated reports not human
line-edited, no peer review, catalogue not released as of 10 Dec 2026.**

## Source case

Ryan Xu, `ry-xu/mag-research`, https://github.com/ry-xu/mag-research
(8 Dec 2026).

## Archive

INSDC: NCBI SRA / ENA / DDBJ — free, unrestricted, mirrored daily;
accessions SRR/ERR/DRR, BioSample, BioProject.
Xu used SRA via AWS Open Data (`sra-pub-run-odp`, $0 egress),
GTDB R232, SPIRE v1, GlobDB R232, China GWH, and 430,670
post-Sep-2025 public MAGs for the 5-reference deduplication.
Sandpiper SingleM index across 913k SRA runs.

**Do not use human metagenomes.** Xu excluded human metagenomes;
do not use human clinical data without ethics approval.

## Pipeline (Xu-reported)

1. Search: from 254,634 candidate non-human environmental SRA runs,
   four zero-assembly filters (Logan assemblability; SRA STAT host
   filter; within-study near-clones; zero-egress transport only).
2. Assemble: streaming de Bruijn graph, k = 21, 31, 49, 73, 95, 119;
   keep all branch-free unitigs ≥200 bp through binning.
3. Bin: one-phase solver (`opus_onephase` + `bm-onephase` + `bm-uemb`).
4. QC: official CheckM2 1.1.0 → GUNC 1.1.1, 100% unmodified.
   `bm-qc` pre-filter forwarded 25.6% of bins.
5. Deduplicate: 8-shard parallel `skani` vs GTDB R232 + SPIRE v1;
   `skani` pre-strip removed 321,893 already-known bins.
6. Report: counts, costs, failures, provenance per MAG
   (SRA Run, BioSample, BioProject).

## Quality tiers

- MQ = CheckM2 ≥50% complete, ≤10% contamination + GUNC pass.
- Strict QS>50 = completeness − 5×contamination >50 + GUNC.
- HQ = ≥90% complete, <5% contamination + GUNC.
  **HQ here does NOT require rRNA/tRNA operons**
  (CheckM2 HQ, not full MIMAG HQ).

## Headline counts (Xu-reported)

- 235,511 medium-quality novel prokaryotic species after
  5-reference deduplication (225,219 bacterial + 10,292 archaeal);
  100,925 high-quality.
- Conservative study-blocked floor: 204,143 MQ
  (bacterial floor 195,494 MQ).
- Plus 7,600 giant viruses (2,488 HQ) and 997 microbial eukaryotes
  (179 HQ) — internally deduplicated, **not** exhaustively
  deduplicated vs specialised catalogues.
- Candidate new bacterial phylum **B2** strongly supported;
  **B4** borderline; **B1** demoted to candidate class.
  “All deep higher-rank placements below are computational candidate
  lineages on GTDB R232; formal nomenclature requires community
  curation and type-material / SeqCode review.”

## Cost

~$9,650 Spot-cloud spend for 61,896 metagenomes in 4.5 days,
~$0.14/metagenome. **Cloud Spot spend only** — not Xu’s time or
model/API costs.

## How to adapt it

- Start with 10–100 samples, a frozen scorer, and a held-out truth set.
- Keep the official checker untouched for scoring.
- Publish code, reports, and provenance — and disclose bugs.
