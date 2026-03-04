# synapsewave_admin: Understanding `docker-entrypoint.sh`

This document is a deep-dive into:

- `apps/synapsewave_admin/docker-entrypoint.sh`

This script is the **runtime brain** of the container. The Dockerfile bakes software into the image; the entrypoint script runs when the container starts and performs:

- environment validation
- persistent volume checks
- dependency waits (MariaDB, Redis)
- first-time site creation vs existing site update
- security migrations (moving away from root DB credentials)
- starting the actual services (scheduler, worker, web server)

---

## How to read this script (learning strategy)

- The script is organized into **functions** with section headers.
- The bottom `main()` function is the **truth** of what runs and in what order.
- When learning:
  - First, read `main()` and list the called functions.
  - Then open each function and understand:
    - what files it reads/writes
    - what environment variables it requires
    - what external services it calls

---

## What runs (the `main()` pipeline)

At the bottom of the file:

```sh
main
```

That calls the `main()` function, which runs these steps (in order):

1. Validation
   - `validate_environment`
   - `ensure_sites_directory`
2. Setup detection
   - `detect_first_time_setup`
3. Migrations
   - `migrate_remove_root_password`
4. Configuration
   - `configure_apps_txt`
   - `initialize_common_config`
5. Wait for dependencies
   - `wait_for_mariadb`
   - `wait_for_redis`
6. Configure bench
   - `configure_bench`
7. Site setup (new or existing)
   - if `sites/${SITE_NAME}` is missing: `create_new_site`
   - else: `handle_existing_site`
8. Post-setup
   - `clear_caches`
   - `print_setup_summary`
   - `verify_security`
9. Start services
   - `start_services`

This ordering explains why Dockerfile healthcheck relies on `SITE_NAME` and why the `sites/` mount must exist.

---

## Required environment variables (enforced)

In `validate_environment()`, the script enforces these env vars (container exits if any are missing):

- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_ROOT_USER`
- `DB_ROOT_PASSWORD`
- `SITE_NAME`
- `ADMIN_PASSWORD`
- `REDIS_URL`
- `MANAGER_NG_BASE_URL`
- `UMS_API_URL`
- `UMS_API_SECRET`

### The bash syntax used (word-by-word)

Example line:

```sh
: "${DB_HOST:?Environment variable DB_HOST is required}"
```

- `:` is a shell builtin that does nothing.
- `${DB_HOST:?...}` is parameter expansion:
  - if `DB_HOST` is unset/empty, print the message and exit non-zero.
- Quotes ensure it remains one argument.

---

## Persistent storage requirement: `sites/`

In `ensure_sites_directory()`:

```sh
if [ ! -d "/home/frappe/frappe-bench/sites" ]; then
  ...
  exit 1
fi
```

### Char-by-char / operator-by-operator
- `if` / `then` / `fi`: bash conditional block.
- `[` ... `]`: the `test` command.
- `-d PATH`: true if PATH exists and is a directory.
- `!`: logical NOT.

Meaning:
- If the persistent `sites/` mount is not present, the container refuses to proceed.

---

## Setup detection

In `detect_first_time_setup()`:

```sh
if [ ! -f "sites/common_site_config.json" ]; then
  FIRST_TIME_SETUP=true
fi
```

- `-f`: file exists and is a regular file.
- `common_site_config.json` is treated as a marker that the persistent volume has already been initialized.

---

## Configuration functions

### `configure_apps_txt()`

Writes `sites/apps.txt` (in the persistent volume) in the correct format:

```txt
frappe
synapsewave_admin
```

This is why the Dockerfile comment says it does **not** manage `apps.txt` at build time.

### `initialize_common_config()`

Creates `sites/common_site_config.json` if missing, containing:

- `db_host`, `db_port`
- `redis_cache`, `redis_queue`, `redis_socketio` using different DB indices
- an `encryption_key`
- `webserver_port`: `8000`

---

## Dependency waits (deep dive)

### `wait_for_mariadb()` (char-by-char explanation)

Core pattern:

```sh
until mysql --defaults-extra-file=<(cat <<MYSQL_DEFAULTS
[client]
host=${DB_HOST}
port=${DB_PORT}
user=${DB_ROOT_USER}
password=${DB_ROOT_PASSWORD}
MYSQL_DEFAULTS
) -e "SELECT 1" >/dev/null 2>&1; do
  sleep 3
done
```

Breakdown:

- `until <cmd>; do ... done`
  - repeats the loop body until `<cmd>` exits with status `0`.
- `mysql`
  - MariaDB/MySQL client CLI.
- `--defaults-extra-file=...`
  - points mysql client to a config file with connection settings.
- `<( ... )`
  - **process substitution**: bash creates a temporary file descriptor containing stdout of the command inside.
- `cat <<MYSQL_DEFAULTS ... MYSQL_DEFAULTS`
  - **heredoc**: multi-line string is fed to `cat`.
- `${DB_HOST}` / `${DB_PORT}` / `${DB_ROOT_USER}` / `${DB_ROOT_PASSWORD}`
  - env var expansions.
- `-e "SELECT 1"`
  - run a trivial SQL query to verify connectivity.
- `>/dev/null 2>&1`
  - silence stdout and stderr during retries.

Why this exists:
- containers often start before DB is ready; this prevents failing too early.

### `wait_for_redis()` (char-by-char explanation of parsing)

These lines compute host and port from `REDIS_URL`:

```sh
local redis_host=$(echo $REDIS_URL | sed -e 's|redis://||' -e 's|:[0-9]*.*||')
local redis_port=$(echo $REDIS_URL | sed -e 's|.*://[^:]*:||' -e 's|/.*||')
```

#### `redis_host` parsing
- `$(...)`: command substitution.
- `|`: pipe.
- `sed -e 's|redis://||'`:
  - `s|PATTERN|REPLACEMENT|` substitute.
  - delimiter is `|`.
  - removes the prefix `redis://`.
- `sed -e 's|:[0-9]*.*||'`:
  - `:` literal colon
  - `[0-9]*` zero or more digits (port)
  - `.*` anything after that
  - replaces with empty string
  - result: only the hostname remains

#### `redis_port` parsing
- `sed -e 's|.*://[^:]*:||'` removes:
  - `.*://` everything up to and including `://`
  - `[^:]*` the host part (anything until a colon)
  - `:` the colon before the port
  - result becomes `PORT/DBINDEX`
- `sed -e 's|/.*||'` removes:
  - `/` and everything after it
  - result becomes only `PORT`

After parsing, the script uses:

```sh
until nc -z ${redis_host} ${redis_port}; do
  sleep 3
done
```

- `nc -z` checks if a TCP port is open.

---

## Bench configuration

### `configure_bench()`

Sets Redis DB URLs and updates bench global config:

- `bench set-config -g db_host ...`
- `bench set-config -g db_port ...`
- `bench set-config -g redis_cache ...`
- `bench set-config -g redis_queue ...`
- `bench set-config -g redis_socketio ...`

This makes the container resilient to infrastructure changes (DB endpoints changing).

---

## Site management logic

### New site vs existing site

In `main()`:

```sh
if [ ! -d "sites/${SITE_NAME}" ]; then
  create_new_site
else
  handle_existing_site
fi
```

Meaning:
- If the site folder doesn’t exist inside the persistent volume, create it.
- If it exists, treat this as a redeploy/restart.

### Why this is better than checking `FIRST_TIME_SETUP`
- `common_site_config.json` indicates the volume is initialized.
- `sites/${SITE_NAME}` indicates whether this specific site exists.

---

## Deep dive: Bash operators used in this script
This section captures the detailed “what does each symbol mean?” explanations used throughout the chat.

### Redirection
- `>`
  - Redirect stdout to a file (overwrite).
  - Example:
    - `echo "${SITE_NAME}" > sites/currentsite.txt`
- `>>`
  - Redirect stdout to a file (append).
- `2>`
  - Redirect stderr.
- `2>&1`
  - Redirect stderr to the same destination as stdout.
  - Example in retry loops:
    - `>/dev/null 2>&1` silences both stdout and stderr.

### Pipes
- `|`
  - Sends stdout of left command to stdin of right command.
  - Used to feed `REDIS_URL` into `sed`.

### Command substitution
- `$(...)`
  - Runs the command and replaces the expression with its stdout.
  - Used for:
    - URL parsing
    - reading values via Python
    - generating random passwords

### Process substitution
- `<( ... )`
  - Bash feature that provides a file-like path to the output of a command.
  - Used to pass a generated mysql client config into `mysql --defaults-extra-file=...`.

### Heredocs
- `<<EOF` (and `EOF` terminator)
  - Feeds a multi-line string into a command’s stdin.
  - Used to:
    - generate mysql config blocks
    - execute SQL blocks through `mysql`
    - write config files

### Background processes and PIDs
- `&`
  - Runs a command in the background.
- `$!`
  - PID of the most recently backgrounded process.
  - Used to log scheduler/worker PIDs.

### `exec`
- `exec <cmd>` replaces the current shell process with `<cmd>`.
- In containers, this matters because PID 1 receives signals; using `exec` ensures Docker stop/restart signals reach the real server process.

---

## Deep dive: `create_new_site()` (flag-by-flag walkthrough)

This function provisions a brand-new Frappe site if `sites/${SITE_NAME}` does not exist.

### Step 1: Create the site
Core command:

```sh
bench new-site ${SITE_NAME} \
  --db-type mariadb \
  --db-name ${DB_NAME} \
  --db-host ${DB_HOST} \
  --db-port ${DB_PORT} \
  --db-root-username ${DB_ROOT_USER} \
  --db-root-password ${DB_ROOT_PASSWORD} \
  --admin-password ${ADMIN_PASSWORD} \
  --no-mariadb-socket \
  --verbose
```

Flag meanings:

- `${SITE_NAME}`
  - The Frappe “site name” (also used as the directory under `sites/`).
- `--db-type mariadb`
  - Use MariaDB as the database backend.
- `--db-name ${DB_NAME}`
  - The database name to create/use.
- `--db-host ${DB_HOST}` / `--db-port ${DB_PORT}`
  - DB server address and port.
- `--db-root-username ${DB_ROOT_USER}` / `--db-root-password ${DB_ROOT_PASSWORD}`
  - Root credentials used for provisioning (create DB/user, grant permissions).
- `--admin-password ${ADMIN_PASSWORD}`
  - Sets the Administrator password for the new site.
- `--no-mariadb-socket`
  - Forces TCP connection rather than local unix socket.
  - This is typical for containers because DB is usually on another host/container.
- `--verbose`
  - Print more detailed output for debugging.

### Step 2: Make site the “current” site

```sh
echo "${SITE_NAME}" > sites/currentsite.txt
```

- `>` overwrites the file.
- This helps bench know which site is “current” for some commands.

### Step 3: Set app-specific configuration keys

```sh
bench --site ${SITE_NAME} set-config MANAGER_NG_BASE_URL "${MANAGER_NG_BASE_URL}"
bench --site ${SITE_NAME} set-config ums_api_url "${UMS_API_URL}"
bench --site ${SITE_NAME} set-config ums_api_secret "${UMS_API_SECRET}"
```

- These values get stored in the site config so the app can read them at runtime.

### Step 4: Install app + migrate + scheduler + assets

The function then runs, in this order:

- `install_app`
- `run_migrations`
- `enable_scheduler`
- `build_assets "First Time"`

This produces a working site with the app installed and assets built.

---

## Deep dive: `handle_existing_site()` (what changes on redeploy)

This function runs if `sites/${SITE_NAME}` already exists (site persists on the mounted volume).

Key differences from first-time setup:

1. **No `bench new-site`**
   - The site already exists on disk and in DB.

2. **Updates configuration**
   - Writes `sites/currentsite.txt`.
   - Updates `MANAGER_NG_BASE_URL`, `ums_api_url`, `ums_api_secret`.

3. **Updates only connection settings**
   - Runs `update_connection_settings` which sets `db_host` and `db_port`.
   - It explicitly avoids changing `db_name`, `db_user`, `db_password`.

4. **Security + correctness checks**
   - `migrate_to_dedicated_user` ensures the app doesn’t keep using root.
   - `check_app_installation` installs the app if missing.

5. **Migrations + scheduler + assets**
   - Runs migrations and rebuilds assets for the new deployment.

Why this is useful:
- Containers are expected to be restartable; this flow is designed to be largely idempotent.

---

## Security migrations (deep dive)

### `migrate_remove_root_password()`

Purpose:
- If an older version of config stored root credentials in the persistent `common_site_config.json`, remove it.

Key checks:

- `if [ -f ... ]`: file exists
- `grep -q '"root_password"' ...`: key exists in JSON
- uses `python3 -c` to load JSON, delete key, write it back

This is safer than using `sed` for JSON.

### `migrate_to_dedicated_user()`

Purpose:
- If the site is using root DB user (insecure), migrate it to a dedicated DB user.

How it decides:
- Reads `sites/${SITE_NAME}/site_config.json` via python to determine current `db_user`.
- If current user equals `${DB_ROOT_USER}` or `root`, migration triggers.

What migration does:
- `openssl rand -base64 16` generates a random password.
- `mysql ... <<EOF ... EOF` executes SQL to:
  - `CREATE USER ... IDENTIFIED BY ...`
  - `GRANT ... ON \`${DB_NAME}\`.* ...`
  - `FLUSH PRIVILEGES;`
- Updates site config:
  - `bench --site ${SITE_NAME} set-config db_user "${DB_NAME}"`
  - `bench --site ${SITE_NAME} set-config db_password "${new_db_password}"`

Result:
- Root credentials used only for provisioning.
- Runtime credentials become least-privilege.

---

## Ensuring the app is installed

### `check_app_installation()`

- Runs `bench --site ${SITE_NAME} list-apps`.
- If `synapsewave_admin` not present, runs `install_app`.

This makes the script idempotent (safe to rerun on restart).

---

## Service startup (what keeps the container alive)

### `start_services()`

Starts 3 processes:

1. Scheduler:
```sh
bench --site ${SITE_NAME} schedule &
```
- `&` runs in background.
- `$!` captures PID.

2. Worker:
```sh
bench --site ${SITE_NAME} worker --queue default,short,long &
```

3. Web server (foreground):
```sh
exec bench serve --port 8000
```

Why `exec` matters:
- It replaces the shell process, making the web server PID 1.
- Docker stop signals are delivered correctly.

---

## Quick troubleshooting checklist (when container fails to start)

- Missing env var:
  - container exits early from `validate_environment()` with a clear message
- `sites/` not mounted:
  - exits in `ensure_sites_directory()`
- DB not reachable:
  - stuck in `wait_for_mariadb()` loop
- Redis not reachable:
  - stuck in `wait_for_redis()` loop
- Healthcheck failing:
  - verify `SITE_NAME` host header routing + `bench serve` is running on port 8000
