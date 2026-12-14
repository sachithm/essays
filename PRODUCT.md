# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Readers of Sachith Mendis's long-form essays (philosophy and linguistics), and the author who publishes them by hand. No audience research or secondary personas are documented.

## Product Purpose

A small static essays site publishing three pieces — "The Semantics of Syntax Acquisition", "Intentionally Deceptive: Understanding the Character of Nietzsche's Genealogy", and "For the Multitude: Democracy in the Spinozist State" — with a landing index, per-essay pages with in-page bibliography anchors, an optional night mode persisted across pages, and a custom 404 page. Success is readable long-form typography and files that deploy as-is.

## Positioning

A personal, no-build essay archive: hand-written HTML pages with a little CSS/JS, served exactly as they exist in the repo. Reading experience is carried by a narrow single column, local Caslon body typography, Cabin/Lora headings, persistent night mode, and bibliography anchors rather than a CMS or framework.

## Operating Context

- Production is Caddy `file_server` at `https://essays.sachithm.com` with root `/srv/essays`, mounted read-only from `sachithm-deploy`; syncing files is the deploy. No build step, package manager, or CI.
- Local preview via any static server (e.g. `python3 -m http.server 8000`); Apache `.htaccess` (HTML5 Boilerplate) applies only to Apache previews and is inert in production.
- jQuery 3.4.1 loads from CDN with local `js/vendor/` fallback; Modernizr 3.8.0 is local; Google Fonts (Cabin, Lora) require network access. Caslon is a local `@font-face` (`css/caslon.ttf`).
- Night mode is toggled by `js/main.js` on `#dark` click via class changes (`.dark` on body, `.dark-but` on buttons, bibliography link classes) and persisted in `localStorage` under key `dark`; it depends on jQuery.
- Google Analytics is wired to placeholder ID `UA-XXXXX-Y`; no live analytics is configured.

## Capabilities and Constraints

- Pages: `index.html` landing page, `essay1.html`–`essay3.html` with headings, byline, body paragraphs, `.break` separators, and bibliographies with `#` anchors; `404.html`; standalone unlinked pages `sonal.html` (birthday note + `img/sonal*.jpg` gallery) and `uvin.html` (photo page, `img/1.jfif`–`7.jpg`).
- Shared boilerplate (head, nav with Home/Toggle Night Mode, footer scripts) is duplicated in every page; pages are added by copying an existing page.
- All asset links must stay relative; assets are unhashed, so changes require renaming/bumping; `.editorconfig` sets UTF-8, 2-space indent, LF, final newline.
- Images total ~2.5 MB in `img/`; keep additions small.
- Root extras: robots.txt, site.webmanifest, favicons, tile images, browserconfig.xml, humans.txt, LICENSE.txt.

## Evidence on Hand

- Three complete essays with bibliographies and in-text citation anchors (`essay1.html`–`essay3.html`), index page copy, byline "By Sachith Mendis".
- Standalone pages and real photographs in `img/` (`1.jfif`–`7.jpg`, `sonal1.jpg`–`sonal5.jpg`).
- Favicon/tile/app icons, `site.webmanifest` (theme/background #fafafa), `humans.txt`, HTML5 Boilerplate docs in `doc/` (not site content).
- `AGENTS.md`, `DEPLOY.md`, `README.md` (one line: "# writing").
- No live analytics, no tests, no CI, no custom logo beyond favicon assets.

## Product Principles

1. **Publish as static files.** No build step or package manager; the repo is the deployable artifact.
2. **Reading comes first.** Narrow centered measure, large title breathing room, justified serif body copy, anchored citations and bibliography.
3. **Repeat the page shell.** Every page shares the same head, nav, and script boilerplate; consistency comes from copying the pattern.
4. **Reader comfort persists.** Night mode carries across pages through localStorage.

## Accessibility & Inclusion

An `.sr-only`/focusable helper and print stylesheet come from HTML5 Boilerplate, and all controls are text-labelled buttons/links. However, `* { outline: none; }` removes focus outlines and pages declare `lang=""`. No accessibility standard or audit is documented.
