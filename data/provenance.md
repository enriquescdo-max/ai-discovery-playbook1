# Data — provenance

## Do NOT commit any catalogue here

**Do not commit Xu’s ~220 GB catalogue, or any large catalogue,
to this repo.**

From `ry-xu/mag-research`, `docs/catalog_access.md` (verified live,
10 Dec 2026):

> “Because the full genome catalog (~236k MQ / ~178k–185k strict /
> ~101k–104k HQ 5-reference-novel prokaryotic species, plus 7,600
> giant viruses and 997 microbial eukaryotes) is ~220 GB compressed,
> genome FASTAs are not stored in this Git repository.”

Release plan in that repo: “being packaged for Hugging Face Datasets
and will be linked here within the next week” — genome FASTA shards
by kingdom/quality, Parquet metadata, SRA/INSDC provenance.

**Status on 10 Dec 2026: “Packaging ~220 GB … link will be posted
here once uploaded.” No link, no download on 10 Dec 2026.**

Do not claim the catalogue is released until the download link works.

## Link to sources only

For every candidate in your own run, record provenance as a link /
identifier, not as a copy of the data:

- Biology: SRA Run (`SRR/ERR/DRR`), BioSample, BioProject.
  Every MAG in Xu’s run retains those identifiers.
- Astronomy: image date, survey, field, archive (MAST / ZTF / Pan-STARRS).
  Koblischke: TESS Dec 2019, 2022, 2023; ZTF; Pan-STARRS 2010–2014;
  Subaru 3 Dec 2019.
- Law: statute / section, edition, date in force.
  Lexifina: US Code release point 119-149, current through Public Law
  119-149, 23 Nov 2026; eCFR current to 3 Dec 2026.
- Maths / physics: arXiv ID, Lean + Mathlib versions (pinned),
  commit hash.

## Cost / yield ledger

Keep a frozen ledger in your own run, modelled on Xu’s
`data/era_summary.csv`:

- Samples searched, samples skipped (and why).
- Candidates found, candidates passing QC, candidates surviving dedup.
- Cost per sample, total cost, and what the cost excludes
  (time, model/API tokens, firm compute).
- Incidents / bugs, with dates.

## Attribution

Cite originating archives / BioProjects / papers, not just your repo.
Xu’s anti-scooping floor excluded all runs from 1,378 SRA studies
where authors had published MAGs. Cite the originating BioProjects
for any candidate you report.
