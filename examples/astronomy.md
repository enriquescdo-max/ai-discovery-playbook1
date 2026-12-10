# Example — Astronomy (Koblischke-style)

**Status: candidate only. No Minor Planet Center recognition as of
Dec 2026. Preprint not peer-reviewed.**

## Source case

Nolan Koblischke, Anthropic research blog, 8 Dec 2026:
https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data

Also: *Scientific American*, 8 Dec 2026:
https://www.scientificamerican.com/article/astronomer-discovers-new-dwarf-planet-with-anthropics-claude/

## The verbatim prompt

See `../prompts/prompt-verbatim.md`. It is ~85 words, not 125.
Model: Claude Fable 5.2. Prompt sent 9 Nov 2026.
Candidate found in just under 5 hours.

## Archive

- MAST — Mikulski Archive for Space Telescopes (TESS, Hubble, JWST,
  Kepler). Anthropic blog: “astronomers make petabytes of data publicly
  accessible through archives like MAST”.
- Gaia DR3 (~1.8bn sources); ZTF via IRSA; Pan-STARRS via MAST;
  SDSS; WISE/NEOWISE.
- General archives: NASA HEASARC list,
  https://heasarc.gsfc.nasa.gov/docs/heasarc/other_archives.html ;
  NASA ADS; arXiv.

## Method — shift-and-stack, in plain terms

TESS takes >1,000 images of each sky patch over 27 days. A faint
distant object is too dim in any single frame. Shift each image
along a guessed path so the object’s light lands on the same pixels
every time, then add them; stars don’t move, so subtract them first.
Speed/direction unknown, so try many paths — hence 25,000 per patch,
and hence convincing flukes, hence the need for repeat detections
in different years / surveys.

What Claude did:

- Wrote its own shift-and-stack software.
- Most effort on subtracting starlight; tested several approaches
  on fake objects planted in real images (any leftover starlight can
  line up by chance when stacked, mimicking a moving object).
- Chose fields in the **northern part of the Milky Way’s band**,
  one of the least-searched places (crowded stars hide faint movers).
- **Up to 25,000 possible paths per sky patch.**
  Anthropic: Rice & Laughlin (2020) “might have found the object in
  their search of the same images if only they had tried more paths.”
- First hit: TESS field, **December 2019**. Re-found in TESS
  **2022 and 2023**, then **Zwicky Transient Facility (ZTF)**,
  then Pan-STARRS **2010–2014** at predicted positions.
  Moved across the sky by about seven times the width of the Moon
  in four years.

## Independent check

- MIT team, Han et al., arXiv:2611.18452, submitted 13 Nov 2026,
  https://arxiv.org/abs/2611.18452 — “Eleven Trans-Neptunian Objects
  and Eight Candidates Discovered by TESS”. Independently found the
  same object, TESS TNO-2. Koblischke saw the paper 16 Nov 2026 and
  was invited as co-author.
- Human verification: Subaru Telescope image, 3 Dec 2019, Hawaii —
  object sat exactly where predicted; that image had not been used
  to calculate the orbit. Also Isaac Newton Telescope.
- Measurements submitted to the Minor Planet Center, the IAU’s
  clearinghouse. **No recognition / provisional designation as of
  Dec 2026.**

## The object

- **TESS TNO-2, 700–900 km** depending on reflectivity — ~700 km
  at albedo 0.11, MIT ~910 km at albedo 0.08; about one-third Pluto’s
  diameter; ranks around 20th by estimated size among known dwarf
  planets and candidates; at its farthest, nearly twice as far out
  as Pluto (57 au in 2019, per secondary summaries).
- Only five officially recognised dwarf planets: Ceres, Pluto, Eris,
  Haumea, Makemake.
- It did **not** find Planet Nine. The headline goal failed;
  the fallback goal succeeded.

## How to adapt it

- Pick a public archive, a headline goal, and a measurable fallback
  with a numeric threshold (Template A in
  `../prompts/prompt-reconstruction.md`).
- Plant synthetic controls in real data before trusting a detection.
- Require repeat detection in independent data, in a different year
  or survey, before claiming a candidate.
