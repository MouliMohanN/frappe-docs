# Synapsewave Admin (synapsewave_admin)

This document explains how to add the local `synapsewave_admin` app into this bench (`/Users/moulimohann/frappe/my-bench`) so you can:

- Install the app on a site
- Build/link assets
- Enable editor features like “Cmd+Click / Go to Definition” and cross-references

It also documents the exact commands used in this session and what each one does.

---

## Overview

In this bench, apps live under:

- `my-bench/apps/<app_name>`

Sites live under:

- `my-bench/sites/<site_name>`

Bench tracks installed apps at the bench level using:

- `my-bench/sites/apps.txt`
- `my-bench/sites/apps.json`

In this session, we installed `synapsewave_admin` from an existing local folder:

- Local source repo: `/Users/moulimohann/projects/synapsewave/admin/synapsewave_admin`

Instead of cloning it, we used a **soft-link** so development stays in the original folder while the bench treats it like a normal app.

---

## Prerequisites

- A working Frappe bench already initialized at:
  - `/Users/moulimohann/frappe/my-bench`
- A site created
- A local app repository folder:
  - `/Users/moulimohann/projects/synapsewave/admin/synapsewave_admin`
- Bench’s python virtual environment exists:
  - `/Users/moulimohann/frappe/my-bench/env/bin/python`

Why site names can differ from app names:

- A Frappe **app** (example: `synapsewave_admin`) is a code package.
- A Frappe **site** (example: `synapsewave.localhost`) is a database/config instance.
- `bench --site <site> install-app <app>` installs the app’s DocTypes/fixtures/hooks into that site’s database.
- The site name does not have to match the app name.

In this session we also created an isolated site for Synapsewave Admin based on the app repo’s `.env.local`:

- Site created: `synapsewave.localhost`
- Reason: isolate Synapsewave Admin testing in a dedicated site.

---

## Step-by-step tutorial (recommended approach)

### 1) Confirm the bench and existing apps

From the bench root:

```bash
bench --version
```

Command breakdown:

- `bench`
  - Bench CLI.
- `--version`
  - Prints the bench CLI version and exits.

Then check which apps are currently registered in the bench:

```bash
cat sites/apps.txt
cat sites/apps.json
```

Command breakdown:

- `cat`
  - Prints a file’s contents to the terminal.
- `sites/apps.txt`
  - Plain-text list of bench apps (one per line).
- `sites/apps.json`
  - JSON metadata about bench apps.

Expected outcome:

- You should see `frappe` plus the apps already added to this bench.
- These files are the “source of truth” for what the bench considers installed at the bench level.

---

### 2) Confirm your local `synapsewave_admin` folder is a valid app repository

```bash
ls -la /Users/moulimohann/projects/synapsewave/admin/synapsewave_admin
```

Command breakdown:

- `ls`
  - Lists directory contents.
- `-l`
  - Long listing: shows permissions, owner, group, size, modified time.
- `-a`
  - Show hidden files (names starting with `.`).
- `/Users/moulimohann/projects/synapsewave/admin/synapsewave_admin`
  - The directory being listed.

Expected outcome:

- A python project structure exists (commonly `pyproject.toml` or `setup.py` / `requirements.txt`)
- The python package folder exists:
  - `synapsewave_admin/`

---

### 3) Add the app to the bench via soft-link (best for local development)

Run this from the bench root:

```bash
bench get-app --soft-link synapsewave_admin /Users/moulimohann/projects/synapsewave/admin/synapsewave_admin
```

Command breakdown:

- `bench`
  - Bench CLI.
- `get-app`
  - Adds an app to the bench (clone from git or link from filesystem) and sets it up under `apps/`.
- `--soft-link`
  - Creates a symlink under `my-bench/apps/` pointing to your local repo, instead of cloning.
- `synapsewave_admin`
  - The app name as bench should register it.
- `/Users/moulimohann/projects/synapsewave/admin/synapsewave_admin`
  - The source folder (local repo).

What this does:

- Creates a symlink at:
  - `my-bench/apps/synapsewave_admin` -> `/Users/moulimohann/projects/synapsewave/admin/synapsewave_admin`
- Installs the app in editable mode into the bench python environment (so python imports resolve)
- Builds / links assets for the app (via `bench build --app synapsewave_admin`)
- Updates bench app registry:
  - `sites/apps.txt` and `sites/apps.json`

Why soft-link?

- You keep working in your original repo folder.
- Bench “sees” it under `apps/` and treats it like any other bench app.
- IDEs index it properly when the bench root is opened.

---

### 4) Verify the app is now present in the bench

Check that `apps/synapsewave_admin` exists and is a symlink:

```bash
ls -la apps
ls -la apps/synapsewave_admin
```

Command breakdown:

- `ls -la apps`
  - Lists bench apps; `-l` shows symlink targets; `-a` shows hidden entries.
- `ls -la apps/synapsewave_admin`
  - Shows whether `synapsewave_admin` is a symlink and what it points to.

Also verify it’s recorded in bench registry:

```bash
grep -n "synapsewave_admin" sites/apps.txt sites/apps.json
```

Command breakdown:

- `grep`
  - Searches text in files.
- `-n`
  - Prefixes matches with the line number.
- `"synapsewave_admin"`
  - The search string.
- `sites/apps.txt sites/apps.json`
  - Files to search.

Expected outcome:

- `apps/synapsewave_admin` should point to your local repo path.
- `sites/apps.txt` and `sites/apps.json` should mention `synapsewave_admin`.

---

### 5) Install the app on a site

Pick the site where you want it installed.

Note:

- In bench commands, `--site` expects the **site name** (example: `synapsewave.localhost`), not a full URL like `http://synapsewave.localhost/`.
- The corresponding URL is typically `http://<site_name>:8000/` in this bench.

List current apps installed on the site:

```bash
bench --site synapsewave.localhost list-apps
```

Command breakdown:

- `bench`
  - Bench CLI.
- `--site synapsewave.localhost`
  - Targets the site you want to inspect.
- `list-apps`
  - Lists apps installed on that site.

Install the app:

```bash
bench --site synapsewave.localhost install-app synapsewave_admin
```

Breakdown:

- `bench`
  - Bench CLI.
- `--site synapsewave.localhost`
  - Targets the site you want to install into.
- `install-app`
  - Installs an app into the site (applies DocTypes, fixtures, patches, etc.).
- `synapsewave_admin`
  - The app to install.

---

```bash
bench --site synapsewave.localhost doctor
bench --site synapsewave.localhost list-apps
bench --site synapsewave.localhost show-config
```

Breakdown:

- `doctor`
  - Prints site diagnostics (scheduler/workers/job queues related status).
- `list-apps`
  - Lists apps installed on the site.
- `show-config`
  - Prints effective site configuration.

---

```bash
bench --site synapsewave.localhost set-config ALB_URL http://localhost:8000
bench --site synapsewave.localhost set-config MANAGER_NG_BASE_URL http://manager-ng-dev-alb-587681523.ap-south-1.elb.amazonaws.com
bench --site synapsewave.localhost set-config UMS_API_URL https://d30ulzy8k9msz5.cloudfront.net
bench --site synapsewave.localhost set-config UMS_API_SECRET <redacted>
```

Breakdown:

- `set-config`
  - Writes a key/value into the site’s `site_config.json`.
- `ALB_URL`
  - Base URL pointing to this Frappe site.
- `MANAGER_NG_BASE_URL`
  - Base URL for the external ManagerNG API (required by `ManagerNgAPIClient`).
- `UMS_API_URL`
  - Base URL for the UMS API (if your setup uses it).
- `UMS_API_SECRET`
  - Shared secret used for UMS API auth (keep private).

---

```bash
bench --site synapsewave.localhost migrate
bench --site synapsewave.localhost clear-cache
bench build --app synapsewave_admin
```

Breakdown:

- `migrate`
  - Applies patches and schema changes for installed apps.
- `clear-cache`
  - Clears cached metadata so changes reflect immediately.
- `bench build --app synapsewave_admin`
  - Rebuilds assets for this app.

---

```bash
cd apps/synapsewave_admin/frontend
npm install
npm run build
```

Breakdown:

- `cd apps/synapsewave_admin/frontend`
  - Moves into the SPA frontend folder.
- `npm install`
  - Installs frontend dependencies.
- `npm run build`
  - Builds the SPA for production so it can be served as static assets.

Note:

- This SPA build is independent of `bench build --app synapsewave_admin` (which builds Frappe app assets under `synapsewave_admin/public`).

---

```bash
bench restart
```

Breakdown:

- `restart`
  - Restarts bench processes (useful after changing site config, assets, or installs).

---

```bash
bench new-site synapsewave.localhost --admin-password admin --mariadb-root-password <password>
```

Breakdown:

- `new-site`
  - Creates a new Frappe site.
- `--admin-password`
  - Sets the initial Administrator password.
- `--mariadb-root-password`
  - Provides MariaDB root password non-interactively.

Note:

- In this session, multiple `bench new-site ... --mariadb-root-password ...` attempts failed due to incorrect credentials, and the site was later created successfully using the interactive prompts.

---

```bash
bench --site synapsewave.localhost execute import frappe; print(frappe.db.get_single_value('System Settings','enable_scheduler'))
```

Note:

- These `bench execute ...` attempts failed because `bench execute` expects a dotted path or eval-compatible expression in this bench setup; use `bench console` for multi-statement python investigation.

---

```bash
bench start
```

Breakdown:

- `bench`
  - Bench CLI.
- `start`
  - Starts the development processes for the bench (web server, workers, scheduler, file watcher).

Notes:

- The web server usually binds to the bench’s configured port (in this bench: `8000`).
- Keep this running in a separate terminal while testing sites.

---

```bash
bench --site helpdesk.test doctor
```

Breakdown:

- `doctor`
  - Checks scheduler/workers status and prints diagnostics for the site.

---

```bash
bench --site helpdesk.test set-config developer_mode 1
```

Breakdown:

- `set-config`
  - Writes a key/value into the site’s `site_config.json`.
- `developer_mode 1`
  - Enables developer mode.

---

```bash
bench --site helpdesk.test show-config
```

Breakdown:

- `show-config`
  - Prints effective configuration for the site (merged config).

---

```bash
lsof -nP -iTCP:8000 -sTCP:LISTEN
```

Breakdown:

- `lsof`
  - Lists open files (also used to list processes bound to network ports).
- `-nP`
  - Don’t resolve hostnames (`-n`) and don’t resolve port names (`-P`). Faster, clearer output.
- `-iTCP:8000`
  - Filter to TCP sockets on port `8000`.
- `-sTCP:LISTEN`
  - Show only sockets in LISTEN state (servers).

---

```bash
curl -I --max-time 3 http://synapsewave.localhost:8000
```

Breakdown:

- `curl`
  - Command-line HTTP client.
- `-I`
  - Fetch only response headers (no body).
- `--max-time 3`
  - Timeout after 3 seconds.
- `http://synapsewave.localhost:8000`
  - The URL being tested.

---

```bash
grep -n "synapsewave.localhost" /etc/hosts
```

Breakdown:

- `grep -n`
  - Search for text and print matching line numbers.
- `/etc/hosts`
  - Local hostname mappings file.

Note:

- Many systems resolve `*.localhost` automatically; you may not need an `/etc/hosts` entry.

---

```bash
ls -la apps/synapsewave_admin/synapsewave_admin/www
```

Breakdown:

- Lists website routes provided by the app (each file/folder under `www/` maps to a web route).

Expected outcome:

- DocTypes and fixtures (if any) get imported.
- The app gets added to that site’s installed apps.

Note:

- If you want to validate Synapsewave Admin’s website routes (example: `/admin`), it is simplest to use a dedicated site like `synapsewave.localhost`.

---

### 6) Create a dedicated site for Synapsewave Admin (recommended for testing)

The Synapsewave Admin repo includes a `.env.local` that suggests a site name:

- `SITE_NAME=synapsewave.localhost`

Create the site:

```bash
bench new-site synapsewave.localhost
```

Command breakdown:

- `bench`
  - Bench CLI.
- `new-site`
  - Creates a new Frappe site (new database + site folder + initial setup).
- `synapsewave.localhost`
  - The site name (also used as the hostname when serving requests).

Important notes:

- During site creation, bench prompts for MariaDB superuser credentials.
  - Typically user: `root`
  - Password depends on your local MariaDB.
- Bench also prompts to set the Administrator password.

After the site exists, install the app on the new site:

```bash
bench --site synapsewave.localhost install-app synapsewave_admin
```

Command breakdown:

- `--site synapsewave.localhost`
  - Targets the site named `synapsewave.localhost`.
- `install-app synapsewave_admin`
  - Installs Synapsewave Admin into that site.

---

## URLs to test Synapsewave Admin

Frappe’s dev web server in this bench runs on port `8000` (see `webserver_port` in `common_site_config.json`).

Use these URLs:

- `http://synapsewave.localhost:8000/`
  - Website/login.
- `http://synapsewave.localhost:8000/app`
  - Desk.
- `http://synapsewave.localhost:8000/synapsewave_admin`
  - Website page defined by `www/synapsewave_admin.html`.
- `http://synapsewave.localhost:8000/admin`
  - Synapsewave Admin SPA entry route (the app defines `website_route_rules` to redirect `/admin/<path>` to `/admin`).

Note:

- If you open `http://synapsewave.localhost` without `:8000`, the browser uses port `80`, which will show `ERR_CONNECTION_REFUSED` unless you run a reverse proxy on port 80.

---

## Native vs Docker: required configuration

The Synapsewave Admin repo includes a Docker-based setup (for example `make start`) that loads environment variables and starts companion services.
When running natively via bench, these values are not automatically applied to your site.

If the UI loads but dashboards show `No Data...`, ensure the required settings from `.env.local` are set in the site config.

Example (site-specific config):

```bash
bench --site synapsewave.localhost set-config ALB_URL "http://synapsewave.localhost:8000"
bench --site synapsewave.localhost set-config MANAGER_NG_BASE_URL "http://synapsewave.localhost:8080"
bench --site synapsewave.localhost set-config UMS_API_URL "http://localhost:8081"
bench --site synapsewave.localhost set-config UMS_API_SECRET "<secret>"
```

Notes:

- Only set URLs for services you actually run natively.
- After changing config, restart bench processes and hard refresh the page.

---

## Troubleshooting: dashboard shows `No Data...`

Common causes:

- Missing site config values (see the section above).
- No seeded data yet in a fresh site (the dashboard may read from DocTypes that are empty).
- Scheduler/workers not enabled or not running (if the dashboard relies on background jobs).

---

## Commands used in this session (with explanations)

Below are the exact commands executed during this session, along with what they are useful for.

### Bench and app inventory

```bash
bench --version && bench list-apps
```

Breakdown:

- `&&`
  - Shell operator: run the command on the right only if the command on the left succeeds.

- `bench --version`
  - Confirms the bench CLI version.
- `bench list-apps`
  - Lists apps registered at the bench level.

Note:

- In some bench setups, `bench list-apps` may print nothing if the command expects a different context or if output is suppressed.
- `sites/apps.txt` and `sites/apps.json` are more reliable for confirming bench app registration.

---

```bash
ls -la apps && ls -la sites
```

Breakdown:

- `ls -la apps`
  - Lists bench apps.
- `&&`
  - Run next only if previous succeeded.
- `ls -la sites`
  - Lists sites directory (shows what sites exist).

- Confirms which apps directories exist under `apps/`.
- Confirms which sites exist under `sites/`.

---

```bash
cat sites/apps.txt && cat sites/apps.json
```

Breakdown:

- `cat sites/apps.txt`
  - Prints the bench app list.
- `&&`
  - Run next only if previous succeeded.
- `cat sites/apps.json`
  - Prints the bench apps metadata.

- `sites/apps.txt`
  - Simple list of apps present in bench.
- `sites/apps.json`
  - Bench-managed metadata about each app (versions, git resolution, etc.).

---

```bash
bench get-app --help | sed -n '1,160p'
```

Breakdown:

- `bench get-app --help`
  - Prints help/usage for the `get-app` command.
- `|`
  - Pipe: sends output of left command into the right command.
- `sed`
  - Stream editor used to filter lines.
- `-n`
  - Quiet mode; only prints what you explicitly request.
- `'1,160p'`
  - Sed program: print lines 1 through 160.

- Shows `bench get-app` options.
- Important flag used later: `--soft-link`.

---

```bash
ls -la /Users/moulimohann/projects/synapsewave/admin/synapsewave_admin
```

- Confirms the local app repository exists and appears valid.

---

### Installing the app into the bench

```bash
bench get-app --soft-link synapsewave_admin /Users/moulimohann/projects/synapsewave/admin/synapsewave_admin
```

Breakdown:

- `bench`
  - Bench CLI.
- `get-app`
  - Adds an app to the bench (clone from git or link from filesystem) and sets it up under `apps/`.
- `--soft-link`
  - Creates a symlink under `my-bench/apps/` pointing to your local repo, instead of cloning.
- `synapsewave_admin`
  - The app name as bench should register it.
- `/Users/moulimohann/projects/synapsewave/admin/synapsewave_admin`
  - The source folder (local repo).

- Adds the app to the bench.
- Uses symlink instead of cloning.
- Installs python deps in editable mode into bench venv.
- Runs an asset build for the app.

You may see warnings like:

- “Cannot connect to redis_cache to update assets_json”

This typically means redis isn’t running at that moment. It’s often not fatal for linking assets; but if you rely on runtime asset JSON updates, make sure redis is up.

---

### Verifying the link and registry updates

```bash
ls -la apps | sed -n '1,120p' && ls -la apps/synapsewave_admin || true && grep -n "synapsewave_admin" -n sites/apps.txt sites/apps.json || true
```

Breakdown (left to right):

- `ls -la apps`
  - List `apps/` with long listing (`-l`) and hidden entries (`-a`).
- `| sed -n '1,120p'`
  - Pipe into `sed` to print only lines 1..120.
- `&& ls -la apps/synapsewave_admin`
  - If the previous step succeeded, list the `synapsewave_admin` entry to confirm it exists and is a symlink.
- `|| true`
  - If listing `apps/synapsewave_admin` fails (missing path), ignore the failure so the rest of the chained commands can continue.
- `&& grep -n "synapsewave_admin" -n sites/apps.txt sites/apps.json`
  - If the previous part didn’t fail, search for `synapsewave_admin` inside bench registry files.
  - Note: the second `-n` is redundant; `grep -n "synapsewave_admin" sites/apps.txt sites/apps.json` is sufficient.
- `|| true`
  - If `grep` finds no matches, it exits non-zero; `|| true` prevents that from failing the overall one-liner.

Shell operators used:

- `|` (pipe)
  - Sends stdout of the left command to stdin of the right command.
- `&&` (AND)
  - Executes the next command only if the previous command returned exit code 0.
- `||` (OR)
  - Executes the next command only if the previous command returned a non-zero exit code.
- `true`
  - A command that always exits successfully.

- Shows `apps/synapsewave_admin` symlink.
- Confirms `synapsewave_admin` appears in `sites/apps.txt` and `sites/apps.json`.

---

### Site-level installation

```bash
bench --site helpdesk.test list-apps
```

Breakdown:

- `bench`
  - Bench CLI.
- `--site helpdesk.test`
  - Targets the site named `helpdesk.test` (its database/config).
- `list-apps`
  - Lists apps installed on that site.

- Confirms which apps are installed on the `helpdesk.test` site.

---

```bash
bench --site helpdesk.test install-app synapsewave_admin
```

Breakdown:

- `bench`
  - Bench CLI.
- `--site helpdesk.test`
  - Targets the site named `helpdesk.test`.
- `install-app`
  - Installs an app into the site (applies DocTypes, fixtures, patches, etc.).
- `synapsewave_admin`
  - The app to install.

- Installs the app on that site.
- Imports DocTypes / fixtures.

---

```bash
bench new-site synapsewave.localhost
```

Breakdown:

- `bench`
  - Bench CLI.
- `new-site`
  - Creates a new site (database + config).
- `synapsewave.localhost`
  - The site name.

---

```bash
bench --site synapsewave.localhost install-app synapsewave_admin
```

Breakdown:

- `bench`
  - Bench CLI.
- `--site synapsewave.localhost`
  - Targets the Synapsewave Admin site.
- `install-app`
  - Installs the app into that site.
- `synapsewave_admin`
  - The app to install.

---

## IDE / “Cmd+Click” (Go to Definition) checklist

To get reliable code navigation and references:

### 1) Open the correct folder in your IDE

Open the **bench root** folder:

- `/Users/moulimohann/frappe/my-bench`

Why:

- The IDE will index all apps under `apps/` (including the symlinked `synapsewave_admin`).

---

### 2) Use the bench python interpreter

Configure your IDE Python interpreter to:

- `/Users/moulimohann/frappe/my-bench/env/bin/python`

Why:

- This interpreter has the correct installed editable packages and resolves `frappe` + all apps.

---

### 3) Prefer imports for navigation

“Go to Definition” works best when the symbol is importable:

```py
from frappe.email.doctype.email_account.email_account import EmailAccount
```

If your code references DocTypes by string name (example: `"Email Account"`), the IDE can’t jump to definition because it’s runtime metadata.

---

## Troubleshooting

### A) `bench build` warnings about redis

If you see:

- `WARN  Cannot connect to redis_cache to update assets_json`

It usually means redis isn’t running.

- If you need it, start bench services (typical workflow is `bench start` in another terminal).

---

### B) Install warning: “not a valid method … No module named …”

During install, the following warning appeared:

- `synapsewave_admin.synapsewave_admin.doctype.scheduled_job_trigger.tasks.check_and_execute_triggers is not a valid method: No module named 'synapsewave_admin.synapsewave_admin.doctype'`

What it usually means:

- A dotted-path entry (often in hooks or scheduled jobs) points to a python path that doesn’t exist.

How to approach fixing it:

- Search in the app code for:
  - `synapsewave_admin.synapsewave_admin.doctype`
- Replace it with the correct python module path.

This warning does not typically block:

- Bench adding the app
- IDE indexing

…but it can break scheduler execution.

---

## Uninstall / remove (optional)

### Uninstall from a site

```bash
bench --site helpdesk.test uninstall-app synapsewave_admin
```

Breakdown:

- `uninstall-app`
  - Uninstalls the app from the selected site.

### Remove app from bench

If you soft-linked, removing is mostly:

- Remove the line from `sites/apps.txt`
- Remove app entry from `sites/apps.json`
- Remove the symlink `apps/synapsewave_admin`

Prefer using bench commands for removal when possible to keep metadata consistent.
