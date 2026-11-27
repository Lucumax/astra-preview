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
