# Verification checklist — use before claiming anything

From report §5.4. Do not claim a discovery until every applicable
box is checked, or the unchecked box is recorded as a gap with a date.

- [ ] **Repeat detection in independent data** not used to find it.
  - Koblischke: Subaru image not used for the orbit.
  - Xu: 5-reference subtraction + held-out tier.
- [ ] **Planted / synthetic controls pass.**
  - Fake objects planted in real images (Koblischke).
  - Known genomes (Xu held-out truth set).
  - Planted faults (FormalGen: 30 faults, unit checks caught 5,
    law-preservation checks caught 28).
- [ ] **Official checker passes with no cheating flags.**
  - Lean: no `sorry` / `native_decide` / added axioms beyond Lean’s
    three standard axioms.
  - Biology: 100% official CheckM2/GUNC, not accelerated rewrites.
- [ ] **Deduplication vs all relevant reference catalogues**,
  at stated thresholds (ANI/AF, magnitude, etc.), with sensitivity
  to threshold choice (±5% in Xu).
- [ ] **Human expert review — and record who, what they checked,
  what they did not check.**
  - FLT: Kevin Buzzard reviewed / compiled it himself.
  - RH: *no* human-readable review yet.
  - FormalGen: *no* independent human expert review described.
  - Lexifina: second reading.
  - Xu: podcast claim of three scientists approving ~half —
    **unverified**; do not present it as verified.
- [ ] **Provenance for every candidate**
  (accession / image date / statute citation).
- [ ] **Anti-scooping / attribution check.**
  - Xu: 1,378-study exclusion floor; cite originating BioProjects.
- [ ] **Cost / compute log, and a statement of what the cost excludes**
  (time, model tokens, firm compute).
  - Xu’s <$10,000 is cloud Spot spend only.
- [ ] **Catalogue / code / report actually published and downloadable**
  — not “within the next week”.
- [ ] **Claim wording: “candidate”** until an independent body
  (Minor Planet Center, peer review, Clay, GTDB/SeqCode) recognises it.

## Who checked what — this repo (10 Dec 2026)

| Case | Independent check | Status |
|---|---|---|
| Xu bacteria | Bluesky chart author: figures “reported, not independently reproduced. Catalog not yet released.” | Not independently reproduced |
| Xu bacteria | Peer review | None found |
| Koblischke TESS TNO-2 | MIT team (Han et al., arXiv:2611.18452) independently found the same object | Independent match — strongest validation |
| Koblischke TESS TNO-2 | Subaru image (3 Dec 2019) not used for the orbit; object sat exactly where predicted | Passed |
| Koblischke TESS TNO-2 | Minor Planet Center recognition | None as of Dec 2026 |
| Fermat (Lean) | Lean kernel check; Kevin Buzzard compiled it himself | Kernel passed; human review by Buzzard |
| Riemann Hypothesis | Lean FRO + Mathlib Initiative certification, 21 Nov 2026; two independent kernels accepted the complete proof | Formal certification only; no human-readable proof, no peer review, no Clay ruling |
| FormalGen (physics) | Lean certificates + CalculiX simulation (2.447× vs 2.46× predicted) | Simulation only; no physical sample made; no independent human expert review described |
| Lexifina (law) | Second reading; 2,365 of 4,626 flagged logic errors hold on second reading (blog snapshot, 5 Dec 2026) | Second-reading check; most flags are text-reading findings, not Lean proofs |

## Candidate wording rule

- Say **“candidate”** in the title, the first paragraph, and every
  claim, until an independent body recognises it.
- Report the denominator at every step.
- If a report is AI-generated and not line-edited by a human, head it:
  “AI-generated technical report (not line-edited by a human).”
- Never present a vendor / podcast / secondary summary as a primary
  verification. Name the source and the date every time.
