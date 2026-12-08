# AIArt-catalogs

Insights, examples, catalogs and notes for making art with AI: image and video generation, prompting, and visual language.

**Live site:** <https://opentechil.github.io/AIArt-catalogs/>. Every page below is published there through GitHub Pages, so you can open it in the browser without downloading anything.

**Community:** join the AI ART community at <https://linktr.ee/AIArt.il>.

Each catalog sits in its own folder under [`pages/`](pages/). Folder names start with the date (`YY-MM-DD`).

## Catalogs

### Art Styles Catalog (2026-10-15)

**קטלוג סגנונות אמנות (121 Art Styles, v1, Hebrew)**

121 painting and design styles in six families, from Ancient Egypt to pixel art. Every portrait comes from **one original photo**: the same selfie, turned into each style with image-to-image. Each style has how to recognise it, a little history, a "did you know" and the full prompt that made its image, with a copy button and a "compare with the original photo" view.

The web catalog includes all 121 styles. The same material was also made into a printed book for children aged 9–13, in five volumes. Only volume 1 is included here, as a PDF, so readers can see the teaching edition and the children's activities, which are also adapted for the Haredi community.

| Version | Live page | Source | Notes |
|---|---|---|---|
| Web catalog | [Open](https://opentechil.github.io/AIArt-catalogs/pages/26-10-15%20Art%20Styles%20Catalog/catalog.he.v1.html) | [catalog.he.v1.html](<pages/26-10-15 Art Styles Catalog/catalog.he.v1.html>) | All 121 styles with prompts (~0.7 MB + images) |
| Printed book, volume 1 (PDF) | [Open](https://opentechil.github.io/AIArt-catalogs/pages/26-10-15%20Art%20Styles%20Catalog/catalog.he.vol1.pdf) | [catalog.he.vol1.pdf](<pages/26-10-15 Art Styles Catalog/catalog.he.vol1.pdf>) | Classical family, styles 1–22, 68 A4 pages (~6 MB), signed |

Example images: [`images/web-signed/`](<pages/26-10-15 Art Styles Catalog/images/web-signed/>) · Prompts: [`prompts/`](<pages/26-10-15 Art Styles Catalog/prompts/>)

### Lighting Styles Catalog (2026-12-03)

**קטלוג ואנטולוגיה של סגנונות תאורה (46 Lighting Styles, v2.1, Hebrew)**

The lighting styles every AI video creator should know: 34 core styles plus 12 more found in research. Each one is shown on the same source image so they are easy to compare. Examples include high-key, Rembrandt, chiaroscuro, golden hour, neon, volumetric and teal-and-orange.

| Version | Live page | Source | Notes |
|---|---|---|---|
| Full | [Open](https://opentechil.github.io/AIArt-catalogs/pages/26-12-03%20Lighting%20Styles%20Catalog/catalog.he.v2.html) | [catalog.he.v2.html](<pages/26-12-03 Lighting Styles Catalog/catalog.he.v2.html>) | Complete edition (~10 MB) |
| Lite | [Open](https://opentechil.github.io/AIArt-catalogs/pages/26-12-03%20Lighting%20Styles%20Catalog/catalog.he.lite.v2.html) | [catalog.he.lite.v2.html](<pages/26-12-03 Lighting Styles Catalog/catalog.he.lite.v2.html>) | Lighter edition (~230 KB), loads faster |

Example images: [`images/web-signed/`](<pages/26-12-03 Lighting Styles Catalog/images/web-signed/>)

### 12 Tribes Cube (2026-12-04)

**קוביית 12 השבטים - בית הכנסת העתיק (Hebrew, interactive 3D)**

A hollow metal 3D cube that floats in the air, with the name of one of the 12 tribes on each of its 12 edges. It has a rotate button and can be turned a full 360 degrees. The background is an ancient synagogue with arches and an ark covered by a curtain marked with a Star of David. Built with Three.js; the page loads its libraries and fonts from a CDN, so it needs an internet connection.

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
