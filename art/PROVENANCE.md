# r4 art (look round A, 2026-11-28): provenance
Status for every file in this section: AI-made (Codex image tool), first-pass agent review only (the orchestrator's contact-sheet check and the look-round builder's 96 px and edge check), NOT yet approved by Walter or a native Chinese or Vietnamese reader. Rights are UNKNOWN until counsel reads the tool terms (`design/illustrations/ART_DIRECTION.md` section 9). Not a logo or trademark.
- Source: `design/illustrations/set-r4/raw/*.png` (14 animals at 1254 x 1254, `hero-goat.png` 1448 x 1086, `race-band.png` 2172 x 724), generated 2026-11-28 with the prompts in `design/illustrations/set-r4/logs/prompts.log`. The prompts attached two style references, `set-r4/ref-a-home.png` and `set-r4/ref-a-animals.png`, which are themselves AI-made visual-ceiling images (`design/ceiling/`, option A). No third-party, stock or `Borrowed repos/` material.
- Cut-outs: `design/illustrations/set-r4/transparent/*.png`, made with `design/illustrations/work/to_alpha.py` (paper colour to transparency). Edges checked on a cream and on a dark plate.
- Built by `web/scripts/build-art-r4.mjs` (Lanczos resize, lossy WebP; the sheets at quality 70 with alpha quality 85, because the r4 hatching makes lossless alpha about twice as heavy):
  - `animals-r4.webp`: ONE 4 x 3 sprite sheet (2400 x 1800, cells 600 x 600, transparent), branch order Rat, Ox, Tiger, Rabbit, Dragon, Snake, Horse, Goat, Monkey, Rooster, Dog, Pig. Same grid and the same single-file rule as r3: every visitor fetches the same file, so the request never depends on which animal someone is. Used by the result, the race strip, the zodiac and 2027 pages (CSS crop) and the share card (canvas).
  - `animals-r4-vi.webp`: 2 x 1 sprite (1200 x 600): cell 0 = cat (Meo reading of the Rabbit year), cell 1 = water buffalo (Trau reading of the Ox year). Loaded only when the locale names an animal that way, keyed by the name the card shows.
  - `hero-goat.webp` (948 x 1086, the raw picture with its empty left third cropped) and `hero-goat-640.webp`: the home hero, the same file for every visitor (it illustrates the made-up example result, not the visitor's animal). Decorative (`alt=""`).
  - `race-band.webp` (2172 x 336, cropped to the band of art) and `race-band-1086.webp`: the Great Race panorama on the home page, lazy-loaded, decorative.
- `og/<animal>.png`: rebuilt from `set-r4/transparent/` by `web/scripts/build-og.mjs` (same recipe as before: 1200 x 630, art centred on #FBF3E4, no text).
- Dark theme: the site draws the line art pale on the night ground with a CSS filter (invert plus half hue turn, which keeps the gold spot gold); no second file. The share card keeps its small paper plate in dark mode.
- Replaced: `animals-r3.webp` and `animals-r3-vi.webp` were removed from `public/` on 2026-11-28 once nothing referenced them (their source stays in `design/illustrations/set-r3/`). The r3 notes below are kept as history.

# animals-r3.webp: provenance (2026-11-25)
- What: one 4 x 3 sprite sheet (2400 x 1800, each cell 600 x 600, transparent) of the twelve zodiac animals, in branch order: Rat, Ox, Tiger, Rabbit, Dragon, Snake, Horse, Goat, Monkey, Rooster, Dog, Pig (left to right, top to bottom).
- Source: `design/illustrations/set-r3/transparent/{rat,ox,tiger,rabbit,dragon,snake,horse,goat,monkey,rooster,dog,pig}.png` (round 3, "Paper and Ink" style, `design/illustrations/ART_DIRECTION.md`). Each file was resized from 1254 to 600 px (Lanczos) and packed; lossy WebP quality 85, alpha quality 100.
- Why one sheet: the share card loads the same single file for every visitor, so the request never depends on which animal someone is. One file per animal would put the animal in the request path.
- Made with AI (Codex image tool); prompts and review log in `design/illustrations/PROMPTS.md` and `REVIEW_LOG.md`. First-pass agent review only: NOT yet approved by Walter or a native Chinese or Vietnamese reader. Rights are UNKNOWN until counsel reads the tool terms (`ART_DIRECTION.md` section 9). Not a logo or trademark.
- Dark theme: the line art is dark ink on transparency, so on the dark card it sits on a small paper-coloured plate.
- The Vietnamese variants (Cat, Water Buffalo) are not in this sheet.

# animals-r3-vi.webp: provenance (2026-11-27)
- What: a 2 x 1 sprite (1200 x 600, cells 600 x 600, transparent): cell 0 = cat (Vietnamese Mèo reading of the Rabbit year), cell 1 = water buffalo (Trâu reading of the Ox year).
- Source: `design/illustrations/set-r3/transparent/{cat,water-buffalo}.png` (same set and status as above: AI-made, first-pass agent review only, rights UNKNOWN, not reviewed by a native Vietnamese reader). Built by `web/scripts/build-vi-sprite.mjs` (same recipe as the main sheet). No new art was made.
- Use: `src/lib/share.ts` loads it only when the current locale names an animal Mèo or Trâu, and picks the cell by the name the card shows. Nothing is drawn for those names if the sheet fails to load (glyph layout instead).

# og/<animal>.png: provenance (2026-11-27)
- What: fourteen 1200 x 630 link-preview pictures (twelve animals, plus cat and water buffalo for the Vietnamese readings of Rabbit and Ox): the r3 art from `design/illustrations/set-r3/transparent/` centred on the paper colour (#FBF3E4), no text. Built by `web/scripts/build-og.mjs`; no new art was made.
- Use: `og:image` and `twitter:image` of the public `/zodiac/<animal>/` pages (the page a share link opens), and the picture on that page. The file name names the animal on purpose: that page is the shared thing, not anyone's birth data.
- Status: same as the sheets above: AI-made, first-pass agent review only, rights UNKNOWN, not reviewed by a native reader.

- 2026-11-28 ~13:00 ET: `race-band.webp` rebuilt from race band v2 (the Rat leads, as in the story; v1 had the Pig in front). Same status: AI-made, first-pass review only, not yet reviewed by Walter or a native reader, rights UNKNOWN.

- 2026-11-28 (freeze batch, Walter's decision in `ops/DECISIONS.md`): the site no longer shows a per-item AI label on these files ("Illustration made with AI" under the result, the home example and the zodiac pages, and the share-card note are removed). AI use is described once on the Method page (`/method#ai`). The status of every file is unchanged: AI-made (Codex image tool), first-pass review only, not yet reviewed by Walter or a native reader, rights UNKNOWN. No file was rebuilt; dark mode only changes the CSS filter on `hero-goat*.webp` and `race-band*.webp`.
