# Prompt templates — RECONSTRUCTION, not verbatim

> **RECONSTRUCTION — read this first.**
>
> Only Koblischke’s prompt in `prompt-verbatim.md` is verbatim.
> Everything below is a **faithful reconstruction adapted from its
> structure** — headline goal + limits + public data + measurable
> fallback + method pointer — labelled as such.
> **Do not quote these as if Koblischke or Xu wrote them.**
>
> In particular: **Ryan Xu’s exact prompt, model name, and agent
> instructions are not public.** No prompt files, agent instructions,
> or model name appear in `ry-xu/mag-research` or the docs read on
> 10 Dec 2026. The only statement in that repo is that its code and
> technical reports were “written by AI agents, steered by Ryan Xu”.
> Template B below is inferred from the pipeline structure in Xu’s
> docs, not from his words.

## Template A — adapted from Koblischke (astronomy pattern, any field)

RECONSTRUCTION — adapted from Koblischke’s prompt
(Anthropic, 8 Dec 2026):

> “Please find [HEADLINE OBJECT, e.g. Planet 9 / a new X]. Work only in
> your directory. Don't use more than [STORAGE LIMIT, e.g. 100 GB] of
> storage at a time. Feel free to use the compute resources but be aware
> there are other people on this server. Try to find [HEADLINE] in public
> datasets. At the very least, on your journey, you could find a new
> candidate [FALLBACK OBJECT] with [MEASURABLE THRESHOLD, e.g. H_V < 4.5 mag]
> that can be entered into the table in [PUBLIC REFERENCE LIST URL].”

Why each clause matters: headline goal (ambitious, may fail); own
directory (safety / reproducibility); storage + shared-compute note
(cost / neighbourliness); public datasets only (legality /
reproducibility); fallback with a numeric threshold (so the run can
succeed without solving the headline problem — this is what actually
produced TESS TNO-2); reference list (a checkable target, not a recipe).

## Template B — biology / archive-mining

RECONSTRUCTION — structure inferred from `ry-xu/mag-research` docs,
not Xu’s words:

> “Search [PUBLIC ARCHIVE, e.g. SRA/ENA] for [TARGET, e.g. metagenomes
> from non-human environmental samples]. First build / speed up the
> standard pipeline ([TOOL A, TOOL B]) and benchmark it on a held-out
> truth set with a frozen scorer. Then run it on [N] samples, deduplicate
> against [REFERENCE CATALOGUES], keep only candidates passing
> [OFFICIAL QC TOOL + THRESHOLDS], and write a technical report with
> counts, costs, and every failure. Do not claim a new [SPECIES / OBJECT]
> until it passes [OFFICIAL QC] and is absent from all [N] reference
> collections. Publish code, reports, and provenance (accessions) in
> the repo.”

Notes from Xu’s docs (Xu-reported, AI-generated, not human line-edited):
standard assembly drops fragments <1.0–2.5 kb before binning; Xu kept
all branch-free unitigs ≥200 bp on the multi-k graph through binning.
Official scoring used 100% unmodified official CheckM2 1.1.0 and
GUNC 1.1.1 — accelerated rewrites were **not** used for catalogue scores.
See `tools/README.md` and `docs/quality.md`.

## Template C — Lean formalisation

RECONSTRUCTION — adapted from FLT / FormalGen / Lexifina:

> “Formalise [PAPER / STATUTE / MECHANISM] in Lean 4 with [Mathlib /
> a hand-written kernel]. Encode every [SECTION / LAW / ASSUMPTION] as
> a typed value, with every [CROSS-REFERENCE / DOMAIN CONDITION] as a
> theorem the kernel must check. No `sorry`, no `native_decide`, no added
> axioms beyond Lean’s three standard axioms. Pin Lean + Mathlib versions.
> A claim counts only if `lake build` passes and a second, independent
> reading / kernel replay agrees. Write the human-readable account
> separately — the Lean proof is the check, not the explanation.”

Lean proves consistency with the stated assumptions, not physical /
legal truth — whether the encoding faithfully matches nature or the
statute text is a separate, human/AI judgement.

Background, verified:
- Fermat: Anthropic, 4 Sep 2026, 11 days, ~13 million lines Lean,
  29,500 theorems, checked by Lean, reviewed by Kevin Buzzard.
  Claude **formalised** Wiles’s proof; it did not discover the mathematics.
- Riemann Hypothesis: Alpöge, 20 Nov 2026, ~17.4 million lines,
  certified by Lean FRO + Mathlib Initiative 21 Nov 2026. No
  human-readable proof, no peer review, no Clay ruling as of Dec 2026.
- Hadwiger covering, 3D: Google, arXiv:2611.32334, 24 Nov 2026,
  Gemini 4 Carbon harness, Lean 4 formalisation, no `sorry`.
  Not peer-reviewed.
- FormalGen (physics): Marom & Buehler (MIT), arXiv:2611.41809,
  30 Nov 2026, 32 mechanisms → 59,653 Lean-certified chains.
  Simulation only, no physical test.

## Template D — law / insurance / regulation

RECONSTRUCTION — adapted from Lexifina:

> “Take [OFFICIAL TEXT, e.g. the Code / policy wording / regulation]
> in its official XML / text form. Turn every section, subdivision and
> cross-reference into a typed value. Check that every reference names
> a provision that exists and is in force, and that every rule’s words
> can all hold together. Flag conflicts, circular definitions, dangling
> references, and conflicting figures, each with its exact official
> words and the law that introduced it. Have a second reader confirm
> every flag. Then lint a new [BILL / POLICY / FILING] the same way
> before it is adopted.”

Background, verified:
- Lexifina blog, 5 Dec 2026, https://lexifina.com/blog/logical-errors-in-us-law
- “We wrote all US federal law in force in Lean” — 302,443 sections,
  2.6 million subdivisions. Blog snapshot: 4,626 logic errors flagged,
  **2,365 hold on a second reading**.
- Caveat: most “logic errors” are text-reading findings, not Lean proofs;
  repo totals differ because the repo is live-updating (65,233 total
  faults in the repo on 10 Dec 2026). Use the blog’s 5 Dec snapshot for
  the 2,365 figure and the repo for current totals, and say which you
  are using.
- A Lean proof does not make a legal interpretation authoritative —
  a court / legislature does.

## How to use these templates

1. Fill in the bracketed fields with your field’s archive, threshold,
   and reference list.
2. Keep the fallback. The fallback is what turns a failed headline
   search into a real candidate.
3. Keep the limits. Add them to `system-prompt.md` as well.
4. Do not present a filled-in template as a verbatim prompt from
   Koblischke or Xu. Label it as your adaptation, with a date.
