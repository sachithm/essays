# Deployment

**Hosting: TBD — confirm with the owner.** The repository does not record a
host, domain, or deploy pipeline, so this document only covers what is known
and verifiable from the repo.

## What is deployed

A no-build static site served exactly as it exists in the repo. There is no
`package.json`, bundler, or CI workflow, and nothing needs to be compiled.
Uploading the files is the deployment.

The site relies on Apache configuration in `.htaccess` (based on HTML5
Boilerplate), which suggests Apache hosting. That file is not used by most
non-Apache static hosts and is ignored by simple dev servers.

## How to deploy (host-agnostic)

1. Get the current `main` branch (e.g. `git clone`/`git pull`).
2. Upload the site contents to the host's web root (the document root that
   serves the domain), preserving the directory layout:
   - all root `*.html` files (`index.html`, `essay1.html`, `essay2.html`,
     `essay3.html`, `sonal.html`, `uvin.html`, `404.html`)
   - `css/`, `js/`, `img/`
   - `robots.txt`, `site.webmanifest`, `browserconfig.xml`, `humans.txt`
   - favicons and tile/manifest images (`favicon.ico`, `favicon-*.png`,
     `apple-touch-icon.png`, `android-chrome-*.png`, `icon.png`, `tile*.png`)
   - `.htaccess` (hidden file — make sure the upload method includes it)
3. Ensure the server is Apache with `AllowOverride` enabled for the web root so
   `.htaccess` is honoured, and that required modules are available
   (`mod_rewrite`, `mod_headers`, `mod_mime`, `mod_deflate`, `mod_expires`,
   `mod_autoindex`; all are optional-guarded with `<IfModule>`).
4. Do **not** upload `.git/`, `doc/` (boilerplate docs), or local scratch files.

Any transfer method works — SFTP/FTP, `rsync`, or a `git pull` on the server.
No command is prescribed here because the host is unconfirmed.

## Post-deploy checks

- `https://<domain>/` loads and the three essay links work.
- A bad URL returns the custom `404.html` (confirms `.htaccess` is active).
- CSS, JS, fonts, and images load (relative paths intact).
- Night-mode toggle persists across pages (localStorage).
- If the domain supports HTTPS and `www`, confirm which variant is canonical;
  the `.htaccess` currently strips `www.` and does not force HTTPS.

## Caveats

- Long-lived caching (CSS/JS for one year) is set in `.htaccess`; since asset
  filenames are not versioned, changed files may stay cached for returning
  visitors unless caches are purged or filenames change.
- Google Analytics uses the placeholder ID `UA-XXXXX-Y`; no live analytics is
  configured in the repo.
- Domain, TLS, DNS, and provider-specific settings are outside this repo and
  must be confirmed with the owner.
