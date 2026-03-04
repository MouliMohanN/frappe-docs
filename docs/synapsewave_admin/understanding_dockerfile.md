# synapsewave_admin Dockerfile Notes

## Goal of this image
This Dockerfile builds an image that contains:

- A pre-configured Frappe Bench environment (from a base image)
- The `synapsewave_admin` app copied into the bench `apps/` folder
- The Python app installed into the bench virtualenv
- The admin portal frontend dependencies installed and frontend assets built
- A container entrypoint script that controls runtime startup

The Dockerfile is executed top-to-bottom during `docker build`. Each instruction typically creates a cached layer, so ordering matters.

---

## Dockerfile (line-by-line)

### Base image
```dockerfile
FROM frappe/bench:v5.27.0
```
- Uses `frappe/bench` as the starting point.
- This base image already includes a Linux OS + Bench tooling and also ships a non-root Linux user called `frappe`.

---

### Install system dependencies
```dockerfile
USER root
RUN apt-get update && apt-get install -y \
    mariadb-client \
    curl \
    netcat-traditional \
    && rm -rf /var/lib/apt/lists/*
```
- `USER root` switches to the privileged user so OS packages can be installed.
- Installs:
  - `mariadb-client`: lets the container connect to MariaDB.
  - `curl`: used for HTTP requests and also in the healthcheck.
  - `netcat-traditional`: useful for network readiness checks (often used in entrypoints).
- Removes apt cache (`/var/lib/apt/lists/*`) to keep the image smaller.

```dockerfile
USER frappe
WORKDIR /home/frappe
```
- Switches back to the non-root `frappe` user for safer builds and runtime.
- `WORKDIR` sets the default directory for subsequent instructions.

#### How `USER frappe` exists
- `root` is usually the default user in many Linux images, but `frappe` is not a magical Linux user.
- `USER frappe` works because the base image `frappe/bench:v5.27.0` already creates a Linux user named `frappe` (and its home directory).
- In general, `USER <name>` can only switch to a user that already exists inside the image (in `/etc/passwd`) or was created earlier in the Dockerfile.

---

### Initialize bench
```dockerfile
RUN bench init --skip-redis-config-generation --frappe-branch v15.91.3 frappe-bench
```
- Creates a bench folder named `frappe-bench`.
- Pins Frappe framework to `v15.91.3`.
- `--skip-redis-config-generation` avoids generating local redis config files during init (useful in container setups where Redis is external and configured at runtime).

#### What `--skip-redis-config-generation` implies
- `bench init` can generate configuration for services a bench commonly uses (cache/queue/socketio backed by Redis).
- In containerized deployments, Redis is often a separate service (another container / managed Redis), not something running inside this image.
- Skipping redis config generation keeps the image focused on the app/bench and leaves redis connection details to runtime configuration.

```dockerfile
WORKDIR /home/frappe/frappe-bench
```
- Moves into the bench root.

---

## Commands after line 22 (detailed)

### Copy app code into bench
```dockerfile
COPY --chown=frappe:frappe . apps/synapsewave_admin/
```
**Pieces:**
- `COPY`: copies files from the build context into the image.
- `--chown=frappe:frappe`: ensures files are owned by user/group `frappe` inside the image (prevents permission issues after switching away from root).
- `.` (source): the entire build context directory (whatever directory is used as the Docker build context).
- `apps/synapsewave_admin/` (destination): relative to `WORKDIR` (`/home/frappe/frappe-bench`), so final path is:
  - `/home/frappe/frappe-bench/apps/synapsewave_admin/`

**Important:** `.` is the build context root, not necessarily the directory containing the Dockerfile.

#### Build context gotcha (common beginner issue)
- The `.` in `COPY ... . ...` refers to the directory you pass to `docker build` as the build context.
- If the build context is too large, this step becomes slow and also invalidates Docker cache more often.
- The usual fix is a good `.dockerignore` so things like `node_modules/`, caches, logs, and local artifacts are not copied.

---

### Install Python app into bench virtualenv
```dockerfile
RUN --mount=type=cache,target=/home/frappe/.cache/pip \
    /home/frappe/frappe-bench/env/bin/python3 -m pip install -e ./apps/synapsewave_admin
```
- `RUN`: executes at build-time and creates an image layer.
- `--mount=type=cache,target=/home/frappe/.cache/pip`:
  - BuildKit cache mount for pip downloads/wheels to speed up rebuilds.
- Uses bench venv python: `/home/frappe/frappe-bench/env/bin/python3`.
- `pip install -e ...`:
  - installs the app in editable mode (points to source directory).

#### Note on `--mount=type=cache` (BuildKit)
- `--mount=type=cache` is a Docker BuildKit feature.
- It provides a persistent cache directory across builds, so pip/npm can reuse downloads.
- If BuildKit is disabled, Docker may error on the `--mount` syntax.

---

### Build frontend assets
```dockerfile
WORKDIR /home/frappe/frappe-bench/apps/synapsewave_admin/frontend
RUN --mount=type=cache,target=/home/frappe/.npm,uid=1000,gid=1000 \
    npm ci --prefer-offline --no-audit && \
    npm run build
```
- Sets `WORKDIR` to the frontend directory.
- `--mount=type=cache,target=/home/frappe/.npm,...`:
  - caches npm downloads for faster rebuilds.
  - `uid=1000,gid=1000` ensures the cache is writable by the `frappe` user.
- `npm ci`:
  - reproducible install using `package-lock.json`.
  - `--prefer-offline` uses cache when possible.
  - `--no-audit` skips vulnerability audit.
- `npm run build`:
  - compiles production frontend assets and bakes them into the image.

```dockerfile
WORKDIR /home/frappe/frappe-bench
```
- Returns to bench root.

---

### Runtime behavior is controlled by entrypoint
```dockerfile
COPY --chown=frappe:frappe docker-entrypoint.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/docker-entrypoint.sh
```
- Copies the entrypoint script into the image and makes it executable.
- This script is what actually runs when the container starts.

**Note on apps.txt:** the Dockerfile explicitly does not modify `apps.txt` because `sites/` is expected to be a persistent mount (example: EFS). The entrypoint manages `apps.txt` at runtime in the mounted volume.

---

### Port and healthcheck
```dockerfile
EXPOSE 8000
```
- Documents that the service listens on port `8000` inside the container.
- `EXPOSE` does not publish the port to your machine by itself; publishing is done at runtime with `-p` / compose / k8s service.

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=3 \
    CMD curl -f -H "Host: ${SITE_NAME}" http://localhost:8000/api/method/ping || exit 1
```
- Runs `curl` inside the container periodically to validate the service is responding.
- Uses `Host: ${SITE_NAME}` header because Frappe can route sites based on the host header.
- Marks container unhealthy if the endpoint fails repeatedly.

#### Healthcheck details
- `--start-period=120s` gives the container 2 minutes to boot before failures count.
- `curl -f` fails on HTTP 4xx/5xx, which is useful for catching broken routing or server errors.
- This healthcheck expects `SITE_NAME` to be set at runtime; otherwise the `Host` header may be wrong/empty and routing can fail.

---

### Entrypoint
```dockerfile
ENTRYPOINT ["/usr/local/bin/docker-entrypoint.sh"]
```
- Sets the command that will run when the container starts.
- Since there is no `CMD` here, the entrypoint script must decide what processes to start.

---

## Quick verification / debugging tips
These are optional commands to validate assumptions while learning.

### Check that the `frappe` user exists in the image
- Inspect `/etc/passwd` for the user and its uid/gid.
- Example checks (inside a running container):
  - `id frappe`
  - `grep frappe /etc/passwd`

### Confirm what actually got copied by `COPY . ...`
- List the copied directory inside the container/image:
  - `ls -la /home/frappe/frappe-bench/apps/synapsewave_admin`

### Confirm Python install went into the bench venv
- Check pip metadata using the bench python:
  - `/home/frappe/frappe-bench/env/bin/python3 -m pip show synapsewave_admin`

### Confirm frontend build output exists
- Inspect expected build output folder (depends on the frontend tooling):
  - `ls -la /home/frappe/frappe-bench/apps/synapsewave_admin/frontend`

### Understand runtime config dependencies
- The Dockerfile suggests `sites/` is mounted (example: EFS) and `apps.txt` is managed by the entrypoint.
- To fully understand runtime behavior, read `docker-entrypoint.sh` and identify:
  - required env vars (like `SITE_NAME`)
  - required services (DB/Redis)
  - what command it ultimately starts (bench/gunicorn/etc.)

