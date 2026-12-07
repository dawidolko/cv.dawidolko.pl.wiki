# Architecture

## Folder structure

```text
cv.dawidolko.pl/
├── index.html              # Polish CV
├── en/index.html           # English CV
├── assets/
│   ├── cv.css              # screen and print styles for both languages
│   ├── embed.js            # embed mode for iframes
│   └── ...                 # photo, favicon, Open Graph image
├── Dawid_Olko_CV_PL.pdf    # printed from index.html
├── Dawid_Olko_CV_EN.pdf    # printed from en/index.html
├── api/
│   ├── cv.json             # written by tools/api.mjs
│   └── preview/            # <lang>-<714|1012|2024>.webp
├── tools/api.mjs           # builds api/ from the PDFs
├── a11y/                   # accessibility panel (css + js)
├── support/                # floating support button (css + js)
├── sw.js, pwa.js, site.webmanifest   # PWA
├── sitemap.xml, robots.txt, llms.txt
└── CNAME                   # custom domain
```

## Main parts

- **Pages**: plain HTML with a `Person` JSON-LD block. Scripts are loaded with `defer` and none of them is needed to read or print the CV.
- **Print stylesheet**: `@page { size: A4; margin: 11mm 12mm; }` and a print block that switches to a light palette.
- **`tools/api.mjs`**: renders the first page of each PDF with `pdftoppm`, converts it to WebP with `cwebp`, and writes `api/cv.json` with the PDF, page and preview URLs, the preview size, the SHA-256 of each PDF and the export date. `--check` only compares the hashes.
- **`assets/embed.js`**: runs only inside a frame. It adds an `embed` class, sets links to open in a new tab and posts `{type: "cv:height", height}` to the parent whenever the height changes.
- **`sw.js`**: network-first for pages and data with the cache as an offline fallback; cross-origin requests are not cached.

## Data flow

```mermaid
flowchart LR
  A[index.html / en/index.html] -->|browser: Save as PDF| B[Dawid_Olko_CV_PL.pdf / _EN.pdf]
  B -->|node tools/api.mjs| C[api/cv.json + api/preview/*.webp]
  C -->|git push to main| D[GitHub Pages: cv.dawidolko.pl]
  D -->|fetch cv.json / iframe + embed.js| E[Other sites, e.g. olkodawid.dawidolko.pl/resume]
```
