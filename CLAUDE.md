# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A collection of insights, examples, catalogs and notes on AI art (image/video generation, prompting, visual language). Content is static, self-contained HTML pages, mostly in Hebrew (RTL). There is no build system, package manager, linter or test suite. To check a change, open the HTML file in a browser.

Remote: `github.com/OpenTechIL/AIArt-catalogs`. `README.md` is the index of all catalogs. When you add or rename a page, update its links there. Paths contain spaces, so write links in the form `[text](<path with spaces>)`.

## Layout

- Each catalog lives in `pages/YY-MM-DD <Catalog Name>/` and holds its HTML pages and an `images/` folder.
- Page files are named `catalog.<lang>[.lite].v<N>.html`, for example `catalog.he.v2.html`.
- Each folder has a `screenshot.jpg` (1280×800 viewport) that the README shows. Retake it when the page's look changes. For WebGL pages (the cube), use Playwright with a fixed wait. Plain `chrome --headless --screenshot` never finishes on a page with a running animation loop.
- GitHub Pages publishes `main` at `https://opentechil.github.io/AIArt-catalogs/`. The README links each page both to its live URL (spaces written as `%20`) and to its source file.

## Full vs. lite pages (Lighting Styles Catalog)

The two pages have the same markup (same line count). Only the way images load differs:

- **Full** (`catalog.he.v2.html`, ~10 MB): all images are embedded as base64 JPEGs in one `<script type="application/json" id="imgs">` block on a single very long line, keyed by name (`"01-high-key"`, `"original"`, …). Images in the page are `<img data-k="KEY">`, and an inline script turns the JSON into blob URLs and sets `src`. It works as a single file with no external assets. Do not read or grep that line whole: use `cut -c` or a byte-limited read.
- **Lite** (`catalog.he.lite.v2.html`): `<img loading="lazy" src="images/web-signed/<key>.signed.jpg" data-full="images/signed/<key>.signed.png">`. `data-full` is the high-res image shown in the lightbox. The `images/signed/` and `source/` folders it points to are **not in the repo**, so the lite lightbox falls back to nothing or a 404 when opened from the repo.

An edit to text or structure has to be made in **both** files. Image keys follow `NN-kebab-name` and match the style's numbering and the article anchor (`#high-key`).

## Page structure and behavior

- Each style is an `<article class="style" data-q="...">` with an example `figure.shot`, an inline SVG lighting diagram (`svg.dia`), and prompt snippets on `button.copy` / `button.add` (`data-t` holds the prompt text).
- A single inline script at the end of the page handles everything: the theme toggle (persisted in `localStorage` key `lighting-theme`), the lightbox (`#lb`), copy-to-clipboard, the prompt composer (`#composer`, which joins the added snippets) and search (`#q`, which filters articles by `data-q`). To make a new style searchable, put its search terms in `data-q`.
- The "all examples at a glance" section (`#contact`) is a contact sheet that links to every article. Keep it in sync when you add or remove styles. Version notes in the text also cite the style counts ("34 + 12 new in v2", "46").

## Images and copyright

Example images are "signed" (watermarked, with author/copyright in EXIF). Each page ends with an HTML copyright comment. Keep that notice, and use signed images for anything published.
