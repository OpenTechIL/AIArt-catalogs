# AIArt-catalogs

Insights, examples, catalogs and notes for making art with AI: image and video generation, prompting, and visual language.

Each catalog sits in its own folder under [`pages/`](pages/). Folder names start with the date (`YY-MM-DD`).

## Catalogs

### Lighting Styles Catalog (2026-12-03)

**קטלוג ואנטולוגיה של סגנונות תאורה (46 Lighting Styles, v2.1, Hebrew)**

The lighting styles every AI video creator should know: 34 core styles plus 12 more found in research. Each one is shown on the same source image so they are easy to compare. Examples include high-key, Rembrandt, chiaroscuro, golden hour, neon, volumetric and teal-and-orange.

| Version | Link | Notes |
|---|---|---|
| Full | [catalog.he.v2.html](<pages/26-12-03 Lighting Styles Catalog/catalog.he.v2.html>) | Complete edition (~10 MB) |
| Lite | [catalog.he.lite.v2.html](<pages/26-12-03 Lighting Styles Catalog/catalog.he.lite.v2.html>) | Lighter edition (~230 KB), loads faster |

Example images: [`images/web-signed/`](<pages/26-12-03 Lighting Styles Catalog/images/web-signed/>)

### 12 Tribes Cube (2026-12-04)

**קוביית 12 השבטים - בית הכנסת העתיק (Hebrew, interactive 3D)**

A hollow metal 3D cube that floats in the air, with the name of one of the 12 tribes on each of its 12 edges. It has a rotate button and can be turned a full 360 degrees. The background is an ancient synagogue with arches and an ark covered by a curtain marked with a Star of David. Built with Three.js; the page loads its libraries and fonts from a CDN, so it needs an internet connection.

| Version | Link |
|---|---|
| Interactive | [12.html](<pages/26-12-04 Cube/12.html>) |

The prompt, the change log and credits are in the example's own [README](<pages/26-12-04 Cube/README.md>).

## Viewing the pages

GitHub shows `.html` files as source code. To see a page as intended, do one of these:

- Clone the repo and open the `.html` file in a browser. Keep the `images/` folder next to it.
- Turn on GitHub Pages for this repo, then open the page at `https://opentechil.github.io/AIArt-catalogs/pages/...`.

## Adding a catalog

1. Create a folder: `pages/YY-MM-DD <Catalog Name>/`.
2. Put the HTML page(s) and an `images/` folder inside it.
3. Add a section with links to this README.
