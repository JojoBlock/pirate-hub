# Pirate Hub

Pirate Hub is home to dark pirate books and manga. First aboard: *The
Crimson Tide* — Captain Seraphina Vale stole a map with her mother's name
on it, and the river on it is shaped like a key. Read Chapters 1–4 free.
For readers 18+. More pirate books are coming to the Hub.

Live site: https://jojoblock.github.io/pirate-hub/

## What's here

- `index.html` — landing page: story, chapters, manga reader, cast,
  Book Two teaser, more-books note, free PDF download.
- `styles.css` — dark pirate theme (near-black, crimson, old gold).
- `script.js` — full-size page viewer, footer year, back-to-top.
- `assets/pages/page-01.png` … `page-18.png` — the manga pages.
  Page 1 is the cover, pages 2–17 are Chapters 1–4, page 18 is the cast.
- `assets/crimson-tide-chapters-1-4.pdf` — the complete manga as one PDF.

## Chapters — The Crimson Tide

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
