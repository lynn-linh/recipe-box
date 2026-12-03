# Lynn's Recipe Box

42 recipes I've formed, developed and tested since 2020, with search, sweet/savory and ingredient filters, and the original recipe docs as page images.

Built as a companion to my INFO 206B final project (UC Berkeley). The recipe data (`data.json`) was parsed from my Google Docs with the regex and dictionary code in the project notebook.

## Files
- `index.html` — the whole page (HTML, CSS and JavaScript)
- `data.json` — parsed recipes
- `photo/` — food photos from the docs, used as card covers
- `img/` — each recipe doc rendered as page images
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Preview locally
Opening `index.html` by double-clicking won't load the recipes (browsers block `fetch` from `file://`). Instead, in this folder run:

    python3 -m http.server

then open http://localhost:8000.
