# Working on this repository

This is Dave's personal website, served by GitHub Pages at https://davided-ai.github.io
(GitHub account `davided-ai`). Its main job is to publish Dave's papers as PDFs.
Dave may not be a developer: explain steps plainly and do the git work for him.

## How the site works
- Plain static HTML. Pages runs Jekyll, which copies the files as they are;
  `_config.yml` keeps `CLAUDE.md` and the READMEs off the website.
  List any new notes file there too. They are still public on GitHub.
- `index.html` — homepage; the "Documents" list is a hand-written `<ul class="docs">`.
- `style.css` — styles (light and dark mode).
- `pdfs/` — the PDF files. A file there is served at `https://davided-ai.github.io/pdfs/<name>.pdf`.
- Pages publishes from `main`, root folder. A push goes live in about a minute.

## Publishing a paper
1. Get the PDF: Dave uploads it on GitHub (open `pdfs/`, then Add file → Upload files)
   or attaches it in the chat. Read it before publishing.
2. Give it a short, lowercase, hyphenated file name, e.g. `pdfs/2026-paper-title.pdf`.
3. Add an `<li>` to the Documents list in `index.html`: link, title, and a `.meta`
   line (year · venue or short description). Newest first. Remove the
   "No documents yet." item once there is a real entry.
4. Commit and push straight to `main`. Dave asked for no pull requests on this repo.
5. Check the live site (davided-ai.github.io is allowed in the cloud environment
   named "davided-ai.github.io") and send Dave the link.

## Rules
- Everything in this repository is public on GitHub, including this file
  (it is only kept off the website). Never commit
  private details (emails, phone numbers, unpublished drafts Dave hasn't approved).
- Each file must be under 100 MB; keep the whole site well under 1 GB.
- Before publishing a paper, check that Dave has the right to post it
  (some publishers allow only the preprint or accepted version).
- Ask Dave before changing the site's name, intro text or layout.

## Still to do
- Dave hasn't chosen the page heading (now "davided-ai") or the intro text yet.
