# FAQ

**The README badge says "JavaScript: none", but the pages load scripts. Which is right?**
Both pages load `embed.js`, the accessibility panel, `pwa.js` and the support button. None of them is needed: the CV reads and prints the same with JavaScript off. The badge means the content does not depend on scripts.

**My PDF has two pages or a dark background.**
Print to A4 with margins 11 mm / 12 mm and backgrounds enabled, as the README says. The print stylesheet forces the light palette regardless of the system theme.

**CI fails with "api/cv.json is older than ...".**
The PDFs changed but the API did not. Run `node tools/api.mjs` and commit `api/` with the PDFs.

**`node tools/api.mjs` fails with "spawn pdftoppm ENOENT" or a missing `cwebp`.**
The script calls poppler's `pdftoppm` and `cwebp`. Install them (`brew install poppler webp` on macOS). The `--check` mode needs neither: it only hashes the PDFs.

**Which Node version is needed?**
The script header says Node 20+; the CI workflow uses Node 22.

**Can another site use the API?**
Yes. Everything under `api/` and the PDFs are static files at stable addresses; a new CV replaces the files under the same names. The README states they are served with `Access-Control-Allow-Origin: *`.

**Why does the page look different inside an iframe?**
`assets/embed.js` hides the language switch and reader panel, opens links in a new tab and reports the page height to the host with `postMessage`. Outside a frame it does nothing.

**I changed the site but visitors still see the old version.**
`sw.js` serves pages network-first, so online visitors get the new version. To drop every old cache, bump `VERSION` in `sw.js`.
