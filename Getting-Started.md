# Getting Started

## Prerequisites

- Any static file server. The README uses Python 3 (`python3 -m http.server`).
- To rebuild the API: Node.js 20 or newer (stated in `tools/api.mjs`; CI uses Node 22), plus poppler and webp (`pdftoppm`, `cwebp`).

## Clone and view

```bash
git clone https://github.com/dawidolko/cv.dawidolko.pl.git
cd cv.dawidolko.pl
python3 -m http.server 8080
```

Open `http://localhost:8080/` (Polish) or `http://localhost:8080/en/` (English). There is nothing to install and nothing to build.

<img src="https://raw.githubusercontent.com/dawidolko/cv.dawidolko.pl/main/docs/readme/mobile.webp" alt="CV on a phone" width="300">

## Regenerate the PDFs

Print both pages from the browser: Print, Save as PDF, A4, margins 11 mm / 12 mm, backgrounds enabled. Save them over `Dawid_Olko_CV_PL.pdf` and `Dawid_Olko_CV_EN.pdf`.

## Refresh the API

After new PDFs are in place:

```bash
brew install poppler webp     # macOS, once
node tools/api.mjs            # writes api/preview/*.webp and api/cv.json
node tools/api.mjs --check    # the same check CI runs; exits 1 if api/cv.json is older than the PDFs
```

There are no tests or linters beyond this check.
