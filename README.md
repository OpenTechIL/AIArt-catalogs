# AIArt-catalogs

Insights, examples, catalogs and notes for making art with AI: image and video generation, prompting, and visual language.

**Live site:** <https://opentechil.github.io/AIArt-catalogs/>. Every page below is published there through GitHub Pages, so you can open it in the browser without downloading anything.

Each catalog sits in its own folder under [`pages/`](pages/). Folder names start with the date (`YY-MM-DD`).

## Catalogs

### Lighting Styles Catalog (2026-12-03)

**קטלוג ואנטולוגיה של סגנונות תאורה (46 Lighting Styles, v2.1, Hebrew)**

The lighting styles every AI video creator should know: 34 core styles plus 12 more found in research. Each one is shown on the same source image so they are easy to compare. Examples include high-key, Rembrandt, chiaroscuro, golden hour, neon, volumetric and teal-and-orange.

[![Lighting Styles Catalog screenshot](<pages/26-12-03 Lighting Styles Catalog/screenshot.jpg>)](https://opentechil.github.io/AIArt-catalogs/pages/26-12-03%20Lighting%20Styles%20Catalog/catalog.he.lite.v2.html)

| Version | Live page | Source | Notes |
|---|---|---|---|
| Full | [Open](https://opentechil.github.io/AIArt-catalogs/pages/26-12-03%20Lighting%20Styles%20Catalog/catalog.he.v2.html) | [catalog.he.v2.html](<pages/26-12-03 Lighting Styles Catalog/catalog.he.v2.html>) | Complete edition (~10 MB) |
| Lite | [Open](https://opentechil.github.io/AIArt-catalogs/pages/26-12-03%20Lighting%20Styles%20Catalog/catalog.he.lite.v2.html) | [catalog.he.lite.v2.html](<pages/26-12-03 Lighting Styles Catalog/catalog.he.lite.v2.html>) | Lighter edition (~230 KB), loads faster |

Example images: [`images/web-signed/`](<pages/26-12-03 Lighting Styles Catalog/images/web-signed/>)

### 12 Tribes Cube (2026-12-04)

**קוביית 12 השבטים - בית הכנסת העתיק (Hebrew, interactive 3D)**

A hollow metal 3D cube that floats in the air, with the name of one of the 12 tribes on each of its 12 edges. It has a rotate button and can be turned a full 360 degrees. The background is an ancient synagogue with arches and an ark covered by a curtain marked with a Star of David. Built with Three.js; the page loads its libraries and fonts from a CDN, so it needs an internet connection.

[![12 Tribes Cube screenshot](<pages/26-12-04 Cube/screenshot.jpg>)](https://opentechil.github.io/AIArt-catalogs/pages/26-12-04%20Cube/12.html)

| Version | Live page | Source |
|---|---|---|
| Interactive | [Open](https://opentechil.github.io/AIArt-catalogs/pages/26-12-04%20Cube/12.html) | [12.html](<pages/26-12-04 Cube/12.html>) |

The prompt, the change log and credits are in the example's own [README](<pages/26-12-04 Cube/README.md>).

## Viewing the pages

GitHub shows `.html` files as source code. To see a page as intended, do one of these:

- Use the **Live page** links above. GitHub Pages publishes the `main` branch at <https://opentechil.github.io/AIArt-catalogs/>, and each page is at `https://opentechil.github.io/AIArt-catalogs/pages/<folder>/<file>.html`. Write spaces in folder names as `%20`.
- Clone the repo and open the `.html` file in a browser. Keep the `images/` folder next to it.

## Adding a catalog

1. Create a folder: `pages/YY-MM-DD <Catalog Name>/`.
2. Put the HTML page(s) and an `images/` folder inside it.
3. Add a `screenshot.jpg` (1280×800 view of the page) to the folder.
4. Add a section to this README with the screenshot, a live-page link and a source link.
