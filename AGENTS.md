# Project Guide for AI Agents

## What this is

A small static essays site: hand-written HTML pages with a little CSS/JS.
There is **no build step** and no package manager — files are served as-is. The
stack is plain HTML/CSS/JS plus an Apache `.htaccess` (HTML5 Boilerplate based
server config). There is no `package.json`; do not invent a build.

## Local preview

Serve the repo root over HTTP (opening `index.html` via `file://` mostly works,
but localStorage and relative URLs behave better over HTTP):

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

Any static file server works. Python's server ignores `.htaccess`, so 404
handling, rewrites, compression and caching headers only apply under Apache.

## Structure

- `index.html` — landing page linking the three essays.
- `essay1.html`, `essay2.html`, `essay3.html` — essay pages; bibliographies use
  in-page `#` anchors.
- `sonal.html` (birthday note + `img/sonal*.jpg` gallery) and `uvin.html` (photo
  page, `img/1.jfif`–`7.jpg`) — standalone pages, not linked from the index.
- `404.html` — custom error page, wired up via `ErrorDocument 404 /404.html`.
- `css/` — `normalize.css`, `main.css` (styles, dark mode, `@font-face` for
  `caslon.ttf`), plus `caslon.ttf`.
- `js/` — `main.js` (random link colours, dark-mode toggle), `plugins.js`
  (console shim), `js/vendor/` (jQuery 3.4.1, Modernizr 3.8.0).
- `img/` — content images (~2.5 MB; keep additions small). `doc/` holds HTML5
  Boilerplate docs, not site content.
- Root extras: `robots.txt`, `site.webmanifest`, favicons/tile images,
  `browserconfig.xml`, `humans.txt`, `LICENSE.txt`, dotfiles (`.editorconfig`,
  `.gitattributes`, `.gitignore`).

## Conventions & gotchas

- Keep asset links **relative** (`css/main.css`, `js/main.js`, `img/...`), since
  pages live at the repo root and may be served from a subdirectory. Inside
  `css/main.css`, the font URL is relative to the CSS file (`caslon.ttf`).
- Every page repeats the same head/nav/footer boilerplate; copy an existing
  page when adding one and update `<title>`.
- Dark mode is a `.dark` / `.dark-but` class toggle in `js/main.js`, persisted
  in `localStorage` under the key `dark`. It depends on jQuery being loaded.
- jQuery loads from a CDN with a local `js/vendor/` fallback; Google Fonts
  (Cabin, Lora) load from `fonts.googleapis.com`, so previews need network
  access for the intended typography.
- Google Analytics is still wired to the placeholder ID `UA-XXXXX-Y`; do not
  assume analytics is live.
- **Production is Caddy** (`essays.sachithm.com`, `file_server`) — so the `.htaccess`
  (Apache) rules are **inert in production**; they only apply under an Apache server
  (e.g. local preview). See `DEPLOY.md`.
- `.htaccess` (HTML5 Boilerplate) documents those Apache rules: custom 404, hidden-file
  blocking, `Options -Indexes`, `www.` stripping, MIME/charset fixes, CORS for
  fonts/images, deflate + one-year caching. Asset filenames are unhashed, so bump/rename
  assets after changing them.
- Formatting follows `.editorconfig`: UTF-8, 2-space indent, LF, final newline.
- `.gitignore` ignores `/untracked`; don't commit local scratch files. No
  secrets, environment files, or generated artifacts belong in this repo.
