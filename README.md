# Pirate Hub

A private home for dark pirate books and manga. The homepage lists books
as products; each product opens its own landing page. One book aboard so
far: *The Crimson Tide*. Not linked or promoted anywhere — direct link
only.

Live site: https://jojoblock.github.io/pirate-hub/

Palette — from coolors.co:
https://coolors.co/palette/264653-2a9d8f-e9c46a-f4a261-e76f51
Deep sea teal #264653, teal #2A9D8F, saffron #E9C46A, sandy orange
#F4A261, burnt sienna #E76F51.

## Pages

- `index.html` — homepage: hero, Books grid with one product card
  (The Crimson Tide → `the-crimson-tide.html`). No manga content and
  no download here.
- `the-crimson-tide.html` — the book's landing page: cover, intro,
  Chapters 1–4 reader, cast, Book Two note, PDF download.
- `styles.css` — shared stylesheet, mobile-first, palette above.
- `script.js` — full-size page viewer, footer year, back-to-top.
- `assets/pages/page-01.png` … `page-18.png` — the manga pages.
  Page 1 is the cover, pages 2–17 are Chapters 1–4, page 18 is the cast.
- `assets/crimson-tide-chapters-1-4.pdf` — the complete manga as one PDF.

## The book — The Crimson Tide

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
