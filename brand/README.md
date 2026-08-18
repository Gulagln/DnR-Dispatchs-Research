# Brand assets

Source of truth: `DnR-Dispatch-Research-Brand.pdf` (v1.0), supplied directly by
the brand owner. Everything else in this folder is derived from it.

- `dnr-dispatch-research-brand.png` — full brand sheet, rasterized at
  2480×3508 (the sheet's own labeled size).
- `compass-crop.png` — the compass/D+R mark alone, cropped square. Source
  for `public/favicon.png`, `public/favicon-32.png`, and
  `public/apple-touch-icon.png`.
- `lockup-crop.png` — the full vertical lockup (mark + "DnR" wordmark +
  "Dispatch Research" subtitle + tagline). Source for `public/og-image.png`
  (recomposed as a horizontal card — see below).

This folder isn't served by the site (only `public/` is); it's kept as
source material so future crops/exports don't need to go back to the PDF.

## What's derived, and how

`public/og-image.png` isn't a straight crop — the brand sheet is a tall
portrait poster, and a 1200×630 social card needs a landscape composition.
It's built by placing the compass mark and a tightly-cropped text block
(wordmark + subtitle + tagline) side by side on the brand's own navy
(`#080D1C`), which matches the site's `--ink` token exactly.

## Pending

More brand components said to be coming (per the "komponen lainnya
menyusul" note) — icon variants, color/type specimens, etc. When those
arrive, drop the source file(s) here and re-derive whatever `public/`
assets they replace, following the same pattern as above.
