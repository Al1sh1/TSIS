# AGENTS.md — instructions for AI coding assistants

## Scope
A small static personal website (5 pages) for Alibek Kurbanaliyev in Kazakh, Russian and English. No backend, no login, no forms, no analytics.

## Rules
- Never invent facts about the owner. Only use content already in `assets/js/lang/*.js`. Ask before adding achievements, projects, grades or contact details.
- Never publish phone, address, grades, documents, private photos or ID numbers.
- Every visible string lives in `assets/js/lang/{kk,ru,en}.js` under the same keys. Adding a key means adding it to all three files.
- HTML pages are generated: edit `tools/build_pages.py`, then run it. Do not hand-edit the generated `.html` files.
- Keep the site static and dependency-light. New packages need a stated reason and a license check.
- Respect `prefers-reduced-motion`; the 3D canvas stays decorative (`aria-hidden`).

## Commands
```bash
python3 tools/build_pages.py
npx esbuild src/scene.js --bundle --minify --format=iife --outfile=assets/js/scene.bundle.js
python3 -I tools/test_site.py
```

## Conventions
- Semantic HTML, one `h1` per page, labelled navigation, visible focus styles.
- Plain CSS with variables in `:root`. No inline styles except the card tilt transform set by JS.
- UTF-8 everywhere; `lang` attribute updated on language switch together with title and meta description.

## Acceptance criteria (must stay true)
1. All pages load over HTTPS with no console errors or broken links.
2. KK/RU/EN available on every page; no untranslated text, title or description.
3. No horizontal scroll at 375 px; mobile menu works.
4. Keyboard accessible; skip link is first tab stop.
5. `python3 -I tools/test_site.py` passes all tests.
