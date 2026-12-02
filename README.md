# Kagaz & Chiaroscuro — portfolio site

A static site built from `../visual_identity_style_guide.md`. No build step:
open `index.html` in a browser, or serve the folder with any static server.

## Pages

| File | What it is |
| --- | --- |
| `index.html` | Home: lotus opening (every visit), lotus hero with Shreya, the five-petal practice section, selected plates, series index, night film strip, about teaser, year ledger, contact |
| `archive.html` | All plates. Filter by series (`archive.html#night`), switch grid ↔ ledger |
| `plate.html?w=<slug>` | One page per plate: matted image, spec, 3:1 detail crops, prev/next, related |
| `about.html` | Practice, principles, capabilities ("print spec"), what you're open to |
| `system.html` | Colophon: sitemap, colour, type, grid, live components, motion, responsive rules |

## Files

- `css/kagaz.css`: every token and component. Tokens come straight from §16 of the style guide.
- `js/works.js`: **the archive data.** Titles, dates, series, notes, tags.
- `js/site.js`: behaviour, plus the `SITE` config at the top (email + social links).
- `css/maximal.css` + `js/maximal.js`: the drawn Indian-maximalist world behind every page, and Shreya.
- `css/home.css` + `js/home.js`: home only. The lotus, the opening bloom, and the practice petals.
- `assets/img/`: web-sized copies (max 1800px) of the originals in this folder. The originals are untouched.

## To do before publishing

1. ~~In `js/site.js`, set `SITE.email`, `instagram`, `pinterest` and `linkedin`.~~ Done — real address and profile links are in.
2. In `js/works.js`, check titles. Ones without text in the image are working titles (Back Seat, Afterimage, Rings…).
3. Six plates have no date in their filename and show as "n.d.". Add a `date: 'YYYY-MM-DD'` if you know it.
4. The About copy is a first draft written from the work. Rewrite it in your own voice.

## Adding a plate

1. Put a web-sized JPG in `assets/img/<slug>.jpg`.
2. Add an entry to `WORKS` in `js/works.js` (keep date order). Archive, ledger, film strip, series counts and plate pages all update from that one file.

## Shreya, the companion

She lives on every page (`js/maximal.js`) and is drawn from `assets/maximal/shreya-sprites-keyed.webp`, a transparent copy of the original sprite sheet (`shreya-sprites.webp`, untouched).

- **Click** her: she turns to you with the shocked face from the sprite sheet, then goes back to what she was doing.
- **Drag** her anywhere (mouse or touch). She stays exactly where you drop her.
- **Keyboard**: Tab to her, Enter to surprise her, arrow keys to move her (Shift for bigger steps).
- **Scroll**: she runs with you, right when you scroll down and left when you scroll up, then stops and looks around.
- **On her own**: she works on her laptop, takes breaks, dances, stretches, waves, walks and runs, hops onto the torans, and goes back to the lotus on the home page.
- She keeps her place between pages for the session. `MXShreya.status()` in the console shows what she is doing.

The sprite sheet has no walk cycle, sitting pose or laptop. Walking reuses the stride frame with a step bounce. Sitting uses the waist-up rows behind small drawn props (a laptop lid on her keyboard, a low table, a bolster cushion, or the lotus petals). The shocked face is the sheet's surprised face set on her standing frame.

## The lotus opening

It plays every time the home page loads. It is skipped with reduced motion or when arriving on a `#link` (e.g. `index.html#practice`). Skip it with the button or Esc, or replay it with **Replay the bloom** in the hero strip.

## Background images

The collage that was attached as a design reference (`assets/maximal/collage.webp`) is no longer rendered anywhere. It had appeared as torn cut-outs and as the elephant frieze (`frieze-tile.png` was cut from it). The band between sections is now a drawn block-print tile. The paisley texture, medallions, marigolds and kite are the background itself and stay. No image files were deleted. `collage.webp`, `frieze-tile.png` and the duplicates in `assets/world` and `assets/shreya` are now unused and can be removed whenever you like.

## Check before publishing

The practice section names real clients and projects (Rentop, SwitchLess, Vizion Tools, Zohome, StarFire, Startup Qatar, Dubai Chambers). They come from your project folders, and only deliverables are listed, with no results or numbers. Make sure you're happy to name each one publicly, and edit the wording in `index.html` (`#practice`).
# Portfolio-Website
