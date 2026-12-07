# Deployment

## Hosting

GitHub Pages serves the `main` branch as it is. There is no build. [`CNAME`](https://github.com/dawidolko/cv.dawidolko.pl/blob/main/CNAME) holds `cv.dawidolko.pl`; per the README, the DNS side is a `CNAME` record for `cv` pointing at `dawidolko.github.io`. A `.nojekyll` file turns off Jekyll processing.

## Workflow

[`.github/workflows/api.yml`](https://github.com/dawidolko/cv.dawidolko.pl/blob/main/.github/workflows/api.yml), "CV API check":

| Trigger | What it does |
| --- | --- |
| push to `main`, any pull request | sets up Node 22 and runs `node tools/api.mjs --check` |

The check fails when `api/cv.json` no longer matches the checked-in PDFs. It does not build or publish anything; publishing is done by GitHub Pages itself.

## Release steps

1. Edit `index.html` / `en/index.html` (and `assets/cv.css`).
2. Print both pages to the two PDFs.
3. Run `node tools/api.mjs` and commit the PDFs together with `api/`.
4. Push to `main`.

## Environment variables

None. The site and the API script read no environment variables or secrets.
