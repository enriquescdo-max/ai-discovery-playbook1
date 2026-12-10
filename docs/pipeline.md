# Pipeline — summary

**Source: Xu’s `mag-research/docs/pipeline.md`, verified live 10 Dec 2026.
All numbers below are Xu-reported. The docs in that repo carry the header:
“Note: AI-generated technical report (not line-edited by a human).”**

## Why two-stage pipelines lose genomes

Standard assembly (MEGAHIT/metaSPAdes) drops fragments <1.0–2.5 kb
before binning; this hurts low-depth (4–8×), repeat-rich, and
co-occurring strain (96–99.5% ANI) genomes. Xu keeps all branch-free
unitigs ≥200 bp on the multi-k graph through binning.

## Assembler — `bm-graph`

- Streaming de Bruijn graph, k = 21, 31, 49, 73, 95, 119
  (capped at read length −11).
- Faster 4-k ladder k = 31, 59, 89, 119 with `--fast` produced
  ~80% of the catalogue.
- Error correction solid k-mer pass k=19.
- Zero-BAM depth counting via in-graph minimizer seed-and-extend
  mapper (k=19).
- Pure-CPU mode `--cpu` (macOS default uses Apple Metal; all cloud
  workers used `--cpu`).

## One-phase solver — `opus_onephase` + `bm-onephase` + `bm-uemb`

Each candidate genome assigns integer copy numbers to unitigs;
minimises F = flow + composition + ends + SCG.

- Flow: overdispersed negative-binomial/log-depth,
  `sys_depth = 0.18` (largest single driver of recovery, per ablations).
- Composition: 136 canonical tetranucleotide frequencies + 64-d CPU
  unitig embeddings.
- Ends: Kirchhoff-style penalty for unclosed graph dead ends.
- SCG: 60 bacterial + 26 archaeal HMMs.

## Production cloud

- CPU-only GCP `c3d` Spot VMs — medium (0.65–9.5 Gbp, 28 GB RAM/slot),
  deep (9.5–18 Gbp, 92–95 GB), extra-deep (18–250 Gbp, 185 GB).
- Zero-egress: `.sra` pulled from AWS Open Data (`sra-pub-run-odp`,
  $0 egress), streamed via `fasterq-dump --stdout` /
  `fastq-dump --stdout` with 0 B scratch.
- `bm-qc` pre-filter forwarded 25.6% of bins (99.17% MQ, 99.58%
  novel-MQ, 100% HQ recall on 3,038-bin wild calibration).
- `skani` pre-strip removed 321,893 already-known bins before gene calling.
- Four-kingdom confirmation: Bacteria/Archaea via Pyrodigal across
  genetic codes 11, 4, 25, 15 → CheckM2 1.1.0 → GUNC 1.1.1;
  giant viruses via ≥3/5 NCLDV hallmarks, ≥5 GVOGs, Tiara + Barrnap,
  CheckV 1.5; microbial eukaryotes via Tiara, `compleasm`
  (`eukaryota_odb12`), two-stage host-DNA veto.
- Central dedup: 8-shard parallel `skani` vs GTDB R232 + SPIRE v1.

## The general lesson

Do not build a new assembler / OCR engine / SMS gateway from scratch.
Buy the infrastructure, build the domain logic: the field schema,
the state machine, the checker, the approval queue, and the
disposition / provenance loop. Keep the official checker untouched
for scoring.
