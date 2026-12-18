# aashna-shah.com

Personal academic website for Aashna P. Shah. Plain static HTML/CSS — no build step, no Jekyll.

- `index.html` — main page (About, Education, Experience, Research, Publications, Talks, Service)
- `assets/css/style.css` — all styles (light + dark mode)
- `assets/img/research/*.svg` — research thumbnails
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Updating

- **New paper**: add a `.ref` block under `#publications` in `index.html` (and a `.pub-item` under `#research` if it should be featured).

The previous Jekyll (academicpages) source is kept in `_archive/jekyll-site/` for reference and is not served.
