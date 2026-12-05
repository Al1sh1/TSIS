# Alibek Kurbanaliyev — Personal Website

Personal website for Software Engineering, TSIS #01 (KBTU). Static site in Kazakh, Russian and English with a Three.js 3D background.

- Pages: Home, Education, Portfolio, Interests & plans, Contact & privacy
- Languages: KK / RU / EN, switchable on every page (English by default; choice stored in the browser only)
- Stack: semantic HTML, plain CSS, vanilla JavaScript, Three.js (bundled with esbuild)
- Hosting target: InfinityFree (static files, HTTPS subdomain)

## Project structure

```
index.html education.html portfolio.html interests.html contact.html   generated pages
assets/css/style.css          styles
assets/js/i18n.js             language switching, menu, card tilt
assets/js/lang/{kk,ru,en}.js  all visible text (content separate from markup)
assets/js/scene.bundle.js     built 3D scene (from src/scene.js + three)
src/scene.js                  3D scene source
tools/build_pages.py          generates the five HTML pages from one layout
tools/test_site.py            automated checks (Playwright), writes docs/test_results.json
docs/                         test results and screenshots
```

## Commands

```bash
npm install                                  # three + esbuild (dev only)
python3 tools/build_pages.py                 # regenerate HTML pages
npx esbuild src/scene.js --bundle --minify --format=iife --outfile=assets/js/scene.bundle.js
python3 -I tools/test_site.py                # run automated checks
python3 -m http.server 8000                  # preview at http://localhost:8000
```

## Deploy (InfinityFree)

Upload `index.html`, the other four `.html` files and the `assets/` folder to `htdocs/` using File Manager or FTP. Do not upload `node_modules`, `src`, `tools`. Open the HTTPS version of the subdomain.

## Privacy

Only name, study info, interests and a public GitHub link are published. No phone, address, grades, documents or private photos. No cookies, no analytics, no third-party requests.

## License

Own code: MIT (see LICENSE). Three.js: MIT (see THIRD_PARTY.md).
