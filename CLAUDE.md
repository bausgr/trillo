# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Trillo is a static, single-page hotel-booking UI (a course project: one `index.html`, Sass, no JavaScript, no backend). It is plain HTML + Sass, so the global defaults for TypeScript, Vue/Nuxt, Prisma and Vitest do not apply here. It is a git repository (remote: public GitHub repo `bausgr/trillo`, deployed to Vercel from `main`). Only `css/style.css` is tracked in `css/`; the build intermediates are gitignored.

## Commands

```powershell
npm start            # live-server + sass watch (compiles sass/main.scss -> css/style.css)
npm run watch:sass   # sass watch only
npm run build:css    # production pipeline: compile -> autoprefix -> compress
```

There is no test suite and no linter configured.

## CSS pipeline

`index.html` loads only `css/style.css`. That file is written by two different paths:

- **Dev:** `watch:sass` compiles `sass/main.scss` straight into `css/style.css` (readable, source-mapped).
- **Build:** `build:css` runs `compile:sass` -> `css/style.comp.css`, `prefix:css` (postcss + autoprefixer) -> `css/style.prefix.css`, then `compress:css` (`sass --style=compressed`) -> compressed `css/style.css`, overwriting the dev output. Run `build:css` (or `watch:sass`) after any Sass change, or `css/style.css` goes stale.

`css/style.comp.css`, `style.prefix.css`, `style.concat.css` and the `.map` files are intermediate build artifacts. Never edit anything in `css/`; edit `sass/` and recompile.

## Sass structure

`sass/main.scss` only imports `base`, `layout`, `components` (legacy `@import`, in that order):

- `_base.scss`: CSS custom properties (colors, shadows, `--line`) on `:root`, the Sass breakpoint variables (`$bp-largest` 75em, `$bp-large` 68.75em, `$bp-medium` 56.25em, `$bp-small` 37.5em, `$bp-smallest` 31.25em), reset, and `html`/`body` (the `html` font-size is 62.5%, so `1rem = 10px`; it drops to 50% at `$bp-large`, which rescales all rem values).
- `_layout.scss`: page structure (`.container`, `.header`, `.content`, `.sidebar`, `.hotel-view`, `.detail`, `.description`, `.user-reviews`).
- `_components.scss`: BEM-style blocks (`.search`, `.user-nav`, `.side-nav`, `.gallery`, `.overview`, `.btn`, `.btn-inline`, `.list`, `.recommend`, `.review`, `.cta`, ...).

Colors live in CSS variables and breakpoints in Sass variables. `--color-primary` and the grey text colors are tuned to pass WCAG AA, so check contrast before changing them. Small text uses `max(<rem>, $min-text)` because `html` drops to 50% on small screens. Reuse them instead of hard-coding values. Breakpoints are used as `@media only screen and (max-width: $bp-*)`, desktop first.

## Markup

Icons come from `img/sprite.svg` via `<svg><use href="img/sprite.svg#icon-...">`. `img/SVG/` holds the source icons, and `img/text.txt` is placeholder copy.
