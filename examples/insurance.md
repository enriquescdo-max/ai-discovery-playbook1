# Example — Insurance (TEMPLATE ONLY)

> **TEMPLATE ONLY — this is a gap, not a recommendation.**
>
> **No specific public source for insurance / finance was verified
> in the research run behind this repo (10 Dec 2026).**
> Do not invent a dataset URL. Do not present the suggestions below
> as verified sources.
>
> Fill this file in only after you have verified, for your own
> jurisdiction: the licence of the data, whether the data are public,
> coverage (what is included and what is missing), and whether
> the data may be used for the purpose you intend.

## The pattern transfers — the source list does not

The pattern from the other examples transfers:

1. A public archive that is under-searched.
2. One hard prompt, with a reachable fallback and hard limits.
3. An agent that writes / rebuilds its own tools.
4. Verification in a different way from the discovery.
5. Publish code + reports + provenance; claim “candidate”, not “confirmed”.

What does **not** transfer automatically is the source list.
Insurance is regulated by jurisdiction, and filings, policy wording,
and rate data differ by state / country, by line, and by year.

## Suggestions only (not verified sources)

- Regulator filings in your jurisdiction.
- Court records.
- Open-data portals in your jurisdiction.

Verify licence, coverage, and whether the data are public **before**
building on them. If a source is not public, do not use it for a
public discovery run.

## What a checker could look like

Adapt Template D (`../prompts/prompt-reconstruction.md`, Lexifina-style):

- Take official text (regulation / policy wording / filing) in its
  official form.
- Turn every section, subdivision, and cross-reference into a typed
  value.
- Check that every reference names a provision that exists and is
  in force, and that every rule’s words can all hold together.
- Flag conflicts, circular definitions, dangling references, and
  conflicting figures, each with its exact official words and the
  source that introduced it.
- Have a second reader confirm every flag.

A Lean proof, a database check, or an AI flag does not make a legal
or coverage interpretation authoritative. A regulator, a court,
or a licensed professional does — in the relevant jurisdiction.

## What NOT to do here

- Do not point a research agent at consumers’ personal data.
- Do not use human / clinical data without approval.
- Do not claim a coverage opinion, a premium, a saving, or a
  binding decision from an AI output alone.
- Do not invent a dataset URL, a filing number, or a result
  to fill this template.

## To complete this example

Replace this file with:

1. The exact public source(s) you verified, with URLs and dates.
2. The licence and coverage of each source.
3. The checker you used, with its thresholds.
4. A pilot run on a small, named sample, with a verification note
   following `../verification/checks.md`.
5. The date you filled it in, and who checked it.
