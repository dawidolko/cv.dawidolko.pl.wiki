# cv.dawidolko.pl

![cv.dawidolko.pl: a picture of the project above a band with its logo, its name and cv.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/cv.dawidolko.pl/images/banner.jpg)

The personal CV site of Dawid Olko, in Polish and English. The HTML page is the source and the two PDFs in the repository are printed from it, so the page and the PDF cannot drift apart.

There is no build step: two HTML pages (`index.html` for Polish, `en/index.html` for English) share one stylesheet, `assets/cv.css`, and GitHub Pages serves the repository as it is. A small static API under `api/` lets other sites read the CV (PDF links, preview images, checksums) instead of keeping their own copy.

Live site: [cv.dawidolko.pl](https://cv.dawidolko.pl/) (Polish) and [cv.dawidolko.pl/en](https://cv.dawidolko.pl/en/) (English).

## Features

- One layout for both languages: a change to `assets/cv.css` lands on both pages at once.
- A print stylesheet for A4 (`@page` margins 11 mm / 12 mm) that forces the light palette, so the browser's *Save as PDF* gives the single sheet that is checked in.
- A static, read-only API: `api/cv.json` plus first-page previews in three widths (714, 1012, 2024 px).
- Embed mode (`assets/embed.js`): inside another site's iframe the page hides its own chrome, opens links in a new tab and posts its height to the host.
- Installable as a PWA (`site.webmanifest`, `sw.js`, `pwa.js`) with a network-first service worker.
- An accessibility panel (`a11y/`) for text size, contrast, font and motion.
- Separate canonical URLs, an `hreflang` pair and a `Person` JSON-LD block per language.

![CV on a desktop screen](https://raw.githubusercontent.com/dawidolko/cv.dawidolko.pl/main/docs/readme/desktop.webp)

## Tech stack

- HTML5 and CSS3 (screen and print in one file)
- Small vanilla JavaScript files, all optional for reading and printing
- Node.js script [`tools/api.mjs`](https://github.com/dawidolko/cv.dawidolko.pl/blob/main/tools/api.mjs) with poppler (`pdftoppm`) and `cwebp` to build the API
- GitHub Pages for hosting, GitHub Actions for the API check

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

Licence: [MIT](https://github.com/dawidolko/cv.dawidolko.pl/blob/main/LICENSE).
