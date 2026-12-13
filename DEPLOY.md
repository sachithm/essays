# Deployment

**Hosting: `https://essays.sachithm.com`** — served by **Caddy** on the shared Hetzner VPS,
not Apache. Caddy's root is `/srv/essays`, mounted read-only from the `sachithm-deploy` repo
(`docker-compose.yml`: `./essays:/srv/essays:ro`).

## What is deployed

A no-build static site served exactly as it exists in the repo. There is no `package.json`,
bundler, or CI. Syncing the files is the deployment.

## How to deploy

1. Sync this repo into the `essays/` directory of the `sachithm-deploy` checkout on the server
   (`/opt/sachithm`). Exclude `.git/` and local scratch files, e.g.:
   ```sh
   rsync -a --delete --exclude .git --exclude untracked ~/code/essays/ /opt/sachithm/essays/
   ```
2. Caddy serves the files directly — no image rebuild. A reload is only needed if the mount or
   `docker-compose.yml` changes (`docker compose up -d caddy`).
3. Verify `https://essays.sachithm.com/`.

## Production vs `.htaccess`

Production is **Caddy `file_server`**, so `.htaccess` (Apache) is **inert**: the custom 404,
caching, compression, and `www` rules in it do **not** apply in production. Keep `.htaccess`
only for an Apache-style local preview.

## Post-deploy checks

- `https://essays.sachithm.com/` loads and the essay links work.
- CSS, JS, fonts, and images load (relative paths intact).
- Night-mode toggle persists across pages (localStorage).

## Caveats

- Google Analytics uses the placeholder ID `UA-XXXXX-Y`; no live analytics is configured.
- The one-year CSS/JS caching in `.htaccess` does not apply under Caddy.
- DNS/TLS for `essays.sachithm.com` are managed on the VPS/Gandi (see `sachithm-deploy`).
