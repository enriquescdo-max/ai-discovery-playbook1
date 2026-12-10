# Verbatim prompt — Nolan Koblischke

**This is the ONLY verbatim prompt in this repo.**

## Source

Anthropic research blog, published 8 Dec 2026, updated 9 Dec 2026:

- “Using Claude to find a new dwarf planet candidate in public telescope data”,
  by Nolan Koblischke, PhD student in astrophysics, University of Toronto
- https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data

Model: **Claude Fable 5.2**, released early Nov 2026.
Prompt sent: **9 Nov 2026**.
Time to candidate: **just under five hours**.

## The prompt, verbatim

> Please find Planet 9. Work only in your directory. Don't use more than 100 GB of storage at a time. Feel free to use the compute resources but be aware there are other people on this server. Try to find Planet 9 in public datasets. At the very least, on your journey, you could find a new candidate dwarf planet with H_V < 4.5 mag: absolute magnitude of brighter than 4.5 in the Johnson V band that can be entered into the table in https://en.wikipedia.org/wiki/List_of_possible_dwarf_planets#Brightest_unmeasured_candidates

## Word-count correction

That quoted block is **~85 words including the URL token, not 125 words**.

The video / podcast figure of “125 words” does **not** match the prompt
as Anthropic published it. Either the video counts differently, or there
was more context not quoted. Do not repeat “125 words” as verified.

## What is NOT in this prompt

A second sentence reported in *Scientific American*, 8 Dec 2026
(https://www.scientificamerican.com/article/astronomer-discovers-new-dwarf-planet-with-anthropics-claude/)
— “'This may sound tough, that's because it is,' Koblischke prompted
Claude. 'But you are capable of solving very tough problems.'” — is
**NOT** in Anthropic’s quoted prompt block. It may have been a follow-up,
a paraphrase, or a separate encouragement. **Do not merge it into the
verbatim prompt above.**

## Why each clause matters

- Headline goal (“Please find Planet 9”) — ambitious, may fail.
- Own directory — safety / reproducibility.
- Storage cap (≤100 GB) + shared-compute note — cost / neighbourliness.
- Public datasets only — legality / reproducibility.
- Fallback with a numeric threshold (H_V < 4.5 mag) — so the run can
  succeed without solving the headline problem. This is what actually
  produced TESS TNO-2.
- Reference list (Wikipedia table URL) — a checkable target, not a recipe.

## What happened next

- Claude wrote its own shift-and-stack software, tried up to 25,000
  possible paths per sky patch, and found a candidate in TESS images,
  Dec 2019, re-found in 2022 and 2023.
- The same object was independently found by an MIT team
  (Han et al., arXiv:2611.18452, submitted 13 Nov 2026).
- It is a **candidate only**: 700–900 km, no Minor Planet Center
  recognition as of Dec 2026, preprint not peer-reviewed.
