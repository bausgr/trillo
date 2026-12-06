# Trillo

A static, responsive hotel-booking page built with plain HTML and Sass. It has no JavaScript and no backend.

## Requirements

- Node.js and npm

## Getting started

```powershell
npm install
npm start
```

`npm start` runs a live-reloading dev server (`live-server`) and recompiles Sass on every change.

## Scripts

| Script | What it does |
| --- | --- |
| `npm start` | Dev server plus Sass watch (`sass/main.scss` -> `css/style.css`) |
| `npm run watch:sass` | Sass watch only |
| `npm run build:css` | Production CSS: compile, autoprefix, compress into `css/style.css` |

There is no test suite or linter.

## Project structure

```
index.html      The page
sass/           Sass source (main.scss imports base, layout, components)
css/            Generated CSS. Do not edit; run a Sass script instead
img/            Photos, logo, favicon and the SVG icon sprite (sprite.svg)
```

Edit files in `sass/`, never in `css/`. Run `npm run build:css` before publishing so `css/style.css` is the compressed, prefixed version.

## Design notes

- Colors are CSS custom properties in `sass/_base.scss`. The primary color and grey text colors are tuned to meet WCAG AA contrast.
- Breakpoints are Sass variables in `sass/_base.scss`, used desktop-first.
- `html` uses `font-size: 62.5%` (1rem = 10px) and drops to 50% on screens up to 1100px wide.

## Mock-up limits

This is a static mock-up with a single page. Most links (`href="#"`) and buttons (location, "Show all", "Book now", search) are placeholders and do nothing yet. Only the "Hotel" side-nav link and the skip link point at real in-page targets.
