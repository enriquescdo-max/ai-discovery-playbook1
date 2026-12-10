# Example — Law in Lean (Lexifina-style)

**Status: formalisation, not settled law. A Lean proof does not make
a legal interpretation authoritative — a court / legislature does.**

## Source case

Lexifina blog, 5 Dec 2026, Alan Yahya:
https://lexifina.com/blog/logical-errors-in-us-law
— “Formally detecting logical errors in US law”

Repo: https://github.com/lexifina/lean-us-law
— Lean 4, CC0, 295 stars, 26 forks (10 Dec 2026).

## What was done

- “We wrote all US federal law in force in Lean” — **302,443 sections,
  2.6 million subdivisions**, Constitution + US Code + Code of Federal
  Regulations (official XML). **1,214,903 cross-references pass**;
  each section’s words became typed rules (duties, permissions,
  definitions, penalties…), **2,175,207 in all**, most quoting exact words.
- Blog snapshot (5 Dec 2026): **4,626 logic errors flagged,
  2,365 hold on a second reading.**
  By class: semantic 2,290 (conflicting figures 992, conflicting
  rules 722, conflicting definitions 63, circular definition 346,
  vacuous condition 167), reference 55, text 13, temporal 6,
  designation 1.
- How each was identified: **Proved in Lean 26,186 faults**;
  mechanical + official notes 7,750; reading confirmed by a second
  reading 33,486.
  **Note the totals do not sum to the blog’s 4,626 — the blog curates
  “logic errors” while the repo counts all faults.**
- Repo README (live, 10 Dec 2026) reports **65,233 total faults**
  (other secondary reading: 65,288, 26,199 proved) — the repo is
  live-updating; use the blog’s 5 Dec snapshot for the 2,365 figure
  and the repo for current totals, and say which you are using.

## Caveat

An independent check (https://4m4.it/posts/the-legislative-compiler/)
warns most “logic errors” are text-reading findings (in its reading,
0 formally proved in Lean among the logic family), and the project is
a feedback mechanism, not a closed axiomatic system.

## Examples

- Medicare defines “Extended flexibilities period” twice with
  conflicting end dates — 31 Dec 2029 (6-year) vs 31 Dec 2027 (4-year).
- One company’s pig antibiotic has two waiting periods before
  slaughter, 5 days and 24 hours.

## Bill linting

- **H.R. 930 (Stop the Wait Act of 2025)** — one run finds 7 errors /
  9 findings; revised bill passes
  (`lake env lean BillLint/HR930Revised.lean` → `[]`), except error 3
  which passes on second reading.

## Repo breakdown (10 Dec 2026)

US Code 757,554 provisions (release point 119-149, current through
Public Law 119-149, 23 Nov 2026), CFR titles 1–50: 2,104,096
(eCFR, current to 3 Dec 2026), statutes outside the Code 199,978,
presidential instruments 39,556, Supreme Court holdings 6,557.

Build: `lake build`, Lean 4.35, core only, no `sorry`, no axioms
beyond Lean’s standard ones, ~30 GB RAM.

## How to adapt it

- Take official text in its official XML / text form (Template D in
  `../prompts/prompt-reconstruction.md`).
- Turn every section, subdivision, and cross-reference into a typed value.
- Flag conflicts, circular definitions, dangling references, and
  conflicting figures, each with its exact official words and the law
  that introduced it.
- Have a second reader confirm every flag.
- Then lint a new bill / policy / filing the same way before it is adopted.

Related: `lean-tax-models` (tax systems of 202 countries),
`lean-brazil-law`, `lean-romania-law`, `global-law`.
Resource list: https://github.com/legalese/legal-formalization-resources
