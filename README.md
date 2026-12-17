# Personal site — papers

Live at https://contraryscience.com (GitHub Pages, built with Jekyll).

## Site map
- `/` — home: list of papers, newest first (built automatically)
- `/papers/<name>/` — one page per paper: short intro, Download button, citation
- `/pdfs/<name>.pdf` — the PDF files

## Adding a paper (two files)
Pick one name for the paper: year + short title, lowercase, hyphens, e.g. `2027-my-new-paper`.

1. Upload the PDF to `pdfs/` as `pdfs/2027-my-new-paper.pdf` (under 100 MB).
2. Create `_papers/2027-my-new-paper.md` with this content, and fill it in:

```
---
title: My New Paper
authors: Dave E. Dunstan
cite_authors: Dunstan, D. E.
date: 2027-03-01
status: Preprint
pdf: /pdfs/2027-my-new-paper.pdf
pdf_size: 1.2 MB
pages: 12
summary: One sentence shown on the home page and in link previews.
---
Two to four plain sentences introducing the paper.
```

The page appears at `/papers/2027-my-new-paper/` about a minute after the change is saved.

## Updating a paper
Upload the new PDF under the same name, so every link keeps working, and add
`updated: 2027-04-01` to its `_papers/...md` file (update `pdf_size` and `pages` too).

## Files
- `_config.yml` — site title, description, author, address
- `_layouts/default.html`, `_layouts/paper.html` — page designs
- `index.html` — home page; `style.css` — styles

Everything in this repository is public.
