# essays — project log

Living context for Code Factory chats. Newest first. Durable technical facts live in
[`AGENTS.md`](../AGENTS.md); deploy/factory facts in `~/code/sachithm-runbook/repos.md`.
Contract: `~/code/sachithm-runbook/project-log.md`.

## Current state

- **What it is:** hand-written static essays/personal pages site — HTML/CSS/JS, no build.
- **Deploy:** `essays.sachithm.com` via Caddy `file_server` on the Hetzner VPS; root
  `/srv/essays` is mounted read-only from `sachithm-deploy/essays`. `.htaccess` is inert in
  production.
- **Tests:** none; screenshot-only UI verification.
- **Known gaps:** Google Analytics still has the placeholder `UA-XXXXX-Y`; asset filenames are
  unhashed (bump/rename after changes); every page repeats the head/nav/footer boilerplate.

## Run log

### 2026-12-13 — baseline context
- **Changed:** created this project log with the current state; no code change.
- **Decisions:** Code Factory records every completed run here, as its own commit in the
  run's PR.
- **Follow-ups:** none.
