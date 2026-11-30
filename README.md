# Pirate Hub

A private home for dark pirate manga. One page, one manga: *The Crimson
Tide* — Captain Seraphina Vale stole a map with her mother's name on it,
and the river on it is shaped like a key. Read Chapters 1–4 free. For
readers 18+. Not linked or promoted anywhere — direct link only.

Live site: https://jojoblock.github.io/pirate-hub/

## What's here

- `index.html` — one page: cover, one-line intro, and a single section
  "The Crimson Tide" holding all manga pages plus the PDF download.
- `styles.css` — clean, mobile-first, light theme (white, near-black
  text, one crimson accent), Inter font. Base styles are for phones.
- `script.js` — full-size page viewer, footer year, back-to-top.
- `assets/pages/page-01.png` … `page-18.png` — the manga pages.
  Page 1 is the cover, pages 2–17 are Chapters 1–4, page 18 is the cast.
- `assets/crimson-tide-chapters-1-4.pdf` — the complete manga as one PDF.

## The manga — The Crimson Tide

| Chapter | Title | Pages |
| ------- | ----- | ----- |
| 1 | The Map in Her Mother's Hand | 2–5 |
| 2 | The Captain Who Knew Her Name | 6–9 |
| 3 | What the Governor Buried | 10–13 |
| 4 | The Second Ledger | 14–17, To Be Continued |

Book Two — *The Confessor's Lock* — is coming soon: five locks, two
ledgers, one name still unspoken.

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

## Deploy

GitHub Pages, from the `main` branch root. No build step, no Jekyll
(`.nojekyll` is present).

## Content note

A work of fiction. All characters are adults. For readers 18 and over.
