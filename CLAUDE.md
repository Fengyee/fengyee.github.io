# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A personal academic website for Haoan Feng (PhD student at UMD), built with [Hugo](https://gohugo.io/) and the [Hugo Blox](https://hugoblox.com/) (formerly Wowchemy) framework.

**Deployment:** the live site at <https://fengyee.github.io/> is built and published by GitHub Actions (`.github/workflows/publish.yaml`) on every push to `main`, using Hugo **0.140.0**. `netlify.toml` and `hugoblox.yaml` still declare `0.126.3`, but Netlify is not the live deploy path — treat `publish.yaml` as the authority.

**Local Hugo:** use the vendored `./bin/hugo` (0.140.0, matching CI). Newer Hugo releases break this site's Hugo Blox modules, so do not upgrade or fall back to a system-installed `hugo`. `./bin/hugo` is a macOS binary; on Linux (e.g. cloud sessions) use the same release, `hugo_extended_0.140.0_linux-amd64.tar.gz`, outside the repo.

## Commands

```bash
# Local dev server with live reload
hugo server --disableFastRender

# Production-style build (mirrors Netlify, minus pagefind)
hugo --gc --minify -b http://localhost:1313

# Full release build (matches netlify.toml exactly)
hugo --gc --minify -b $URL && npx pagefind --source 'public'

# Update Hugo Blox module dependencies
hugo mod get -u
```

No test suite exists. Verification is a clean `hugo` build with no warnings, followed by spot-checking pages in the dev server.

## Architecture

### Content model

All site content lives in `content/` as Markdown with YAML front matter:

- `content/_index.md` — Homepage config for the custom `academic-home` block (`layouts/partials/blox/academic-home.html`): `seo.title`, `tagline`, `status`, `hero` (`feature` plays that paper's `home_video`; `caption`), `highlights`, `selected` papers (first = wide feature card, next 4 = 2x2 grid, rest = compact rows), `outside_projects`, `life` (image/alt/text card next to them), `cv` (also drives the stable `/cv/` redirect, `layouts/cv/single.html`), and `news` (homepage shows the first `news_count`; `content/news.md` is the full archive).
- `venue_label` (optional) in a publication's front matter is the short venue shown on its own page and in the publication list; without it they use `home_label`, then `publication_short`, then `publication`.
- Per-paper homepage card fields: `home_label`, `home_summary`, `home_image`, `home_video`, `home_poster` in a publication's front matter, with the files in its bundle. Without `home_image` the card falls back to `featured.*`; without `home_summary` it uses the first sentence of `summary`. Talk rows use each event's `event_short` and featured image.
- `content/authors/Haoan Feng/_index.md` — The primary author profile: bio, social links, education, work, awards, skills. This is the main biographical data store.
- `content/publication/<slug>/index.md` — One directory per paper; front matter drives the publication card (title, authors, date, abstract, tags, links, `featured`).
- `content/event/<slug>/index.md` — Conference talks and presentations.
- `content/project/<slug>/index.md` — Project showcases.
- `content/experience.md`, `content/services.md`, `content/projects.md` — Standalone pages for CV-style sections.
- Teaching and service history is the standalone page `content/services.md` (the old template `content/teaching/` demo is in `archive/`).

### Configuration

All Hugo config is in `config/_default/`:
- `hugo.yaml` — Site title, base URL, taxonomies, build settings.
- `params.yaml` — Appearance (light mode, sky color), SEO, navbar, footer, math rendering.
- `menus.yaml` — Top navigation links and their weights.
- `languages.yaml` — Language settings.
- `module.yaml` — Hugo module imports (blox-plugin-netlify, blox-tailwind).

`hugoblox.yaml` at the repo root pins the Hugo version for Hugo Blox.

### Overrides

- `layouts/partials/` — Custom partial templates that override Hugo Blox defaults (hooks and views subdirectories).
- Inner pages share the homepage's design tokens (`.site-page` in `assets/css/custom.css`): `layouts/publication/single.html` and `list.html` (venue pill, link pills, figure, summary, abstract, BibTeX from the bundle's `cite.bib`, talks that link to the paper; list grouped by year with topic chips), `layouts/event/single.html` and `list.html`, and the `experience-page` block (`layouts/partials/blox/experience-page.html`) used by `content/experience.md`. Shared pieces are in `layouts/partials/site-page/`. A talk and a paper are linked when the talk's body links to `publication/<slug>/`.
- `layouts/shortcodes/callout.html` overrides the theme so links inside callouts survive (the theme's `markdownify` / landing-page `RenderString` drop link render-hook output). The homepage and the experience page render Markdown with links via the author page's `RenderString` for the same reason.
- Stock-theme trims: `layouts/partials/site_footer.html` (no Hugo Blox promo line), `data/page_sharer.yaml` (LinkedIn / X / Email share buttons only), `cascade` in `config/_default/hugo.yaml` (no reading time or Backlinks sidebar; `layouts/partials/components/backlinks.html` makes `backlinks: false` work).
- `assets/css/` — Custom CSS overrides (Tailwind-compatible).
- `assets/media/` — Profile images, icons, and other pipeline-processed media.
- `static/` — Files served as-is (e.g., PDFs like CV, poster files referenced directly in front matter with `url_poster`).

### Generated / do not edit

- `public/` — Local build output. Gitignored and **not** tracked; GitHub Actions rebuilds it on deploy. The copy on disk may be stale (e.g. baked with a `localhost:1313` baseURL) — never read it to check what the live site says; fetch <https://fengyee.github.io/> instead.
- `resources/` — Hugo asset cache.
- `hugo_stats.json` — Used for CSS purging; regenerated on build.

### Archive

`archive/` (repo root) holds content taken off the site but kept: superseded CVs, placeholder publications/projects, removed awards. Hugo does not build it. See `archive/README.md` for what came from where; to restore an item, move it back.

## Content conventions

- Front matter: YAML, 2-space indentation, ISO dates (`2024-09-15`).
- File/directory naming: kebab-case.
- Publication PDFs (posters, slides) go in the same directory as `index.md` and are referenced relatively in front matter (`url_poster: 'file.pdf'`).
- Custom SVG icons for skills/hobbies go in `assets/media/icons/`.
- The `publications.bib` at repo root is a bibliography file (not directly consumed by Hugo builds, kept for reference).
