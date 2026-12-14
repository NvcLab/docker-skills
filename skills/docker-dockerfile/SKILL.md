---
name: docker-dockerfile
description: Use when writing, reviewing, refactoring, or debugging a Dockerfile, choosing base images, configuring HEALTHCHECK/USER/ENTRYPOINT/CMD, fixing signal handling or layer leakage, or tuning .dockerignore.
---

# Dockerfile Authoring & Best Practices

## Overview

Write reproducible, minimal, secure Dockerfiles using modern BuildKit syntax (`docker/dockerfile:1`). Every instruction must be intentional: keep build contexts small, run as non-root, handle Unix signals as PID 1, and avoid leaking secrets or bloated layers.

## When to Use

- Creating a new `Dockerfile` or auditing an existing one
- Debugging broken `ENTRYPOINT`/`CMD` argument passing or ignored `SIGTERM`
- Fixing `apt-get` cache errors, pipe exit-code masks, or unexpected `ARG`/`ENV` scoping
- Selecting or pinning base images and configuring `.dockerignore`

For specialized concerns, load the sibling skill:
- Multi-stage layouts and Distroless/scratch runtimes → `docker-multistage-distroless`
- Build-time credentials, SSH, or private Git/HTTP fetches → `docker-build-secrets`
- BuildKit cache mounts and external cache backends → `docker-build-cache`
- Multi-container local dev, networks, volumes, and `compose.yaml` → `docker-compose`
- GitHub Actions container workflows → `docker-ci-github-actions`

## Core Rules

1. **Declare parser directives on line 1** (before any comment or blank line):
   ```dockerfile
   # syntax=docker/dockerfile:1
   # check=error=true
   ```
   When enabling `# check=error=true`, pin a minor frontend version (e.g., `docker/dockerfile:1.19`) so newly added checks do not break builds unexpectedly. Suppress specific PascalCase checks via `# check=skip=JSONArgsRecommended`.

2. **Pin base images by digest** (`FROM python:3.13-slim@sha256:...`) and prefer Docker Official Images or Verified Publishers. Pair digest pinning with Dependabot (`package-ecosystem: "docker"`) or `docker scout recommendations` so security patches are not missed.

3. **Always pair exec-form `ENTRYPOINT` and `CMD`**:
   - Use JSON exec form (`["/app/server", "--port", "8080"]`) so the app runs as PID 1 and receives `SIGTERM` directly.
   - Never mix exec-form `ENTRYPOINT` with shell-form `CMD` (it passes `["/bin/sh", "-c", "..."]` as arguments).
   - Never use shell-form `ENTRYPOINT` when expecting `CMD` or `docker run` arguments (shell form ignores them and traps signals in `/bin/sh`).

4. **Avoid shell pipe traps & split `apt-get`**:
   - Combine `apt-get update`, `apt-get install -y --no-install-recommends`, and `rm -rf /var/lib/apt/lists/*` in one `RUN` (or use BuildKit cache mounts — see `docker-build-cache`).
   - Sort multi-line package lists alphanumerically with a space before `\`.
   - `/bin/sh` on Debian/Ubuntu is `dash`, which does **not** support `set -o pipefail`. For piped `RUN` commands, use `SHELL ["/bin/bash", "-o", "pipefail", "-c"]` or exec-form `RUN ["/bin/bash", "-c", "set -o pipefail && ..."]`.

5. **Run as non-root safely**:
   - Create a deterministic system user with `--no-log-init` on Debian/Ubuntu/RHEL to avoid the Go `archive/tar` sparse-file bloat bug on large UIDs (`adduser` on Alpine does not support or need this flag):
     ```dockerfile
     # Debian / Ubuntu / RHEL (shadow)
     RUN groupadd -r -g 10001 app && useradd --no-log-init -r -u 10001 -g app app
     # Alpine (BusyBox)
     RUN addgroup -S -g 10001 app && adduser -S -u 10001 -G app app
     ```
   - Never use `sudo` inside containers (breaks TTY/signal forwarding); use `gosu` + `exec` if dropping privileges in an entrypoint script.
   - Note: `USER app:app` drops supplementary groups.

6. **Never leak secrets or build-only files into layers**:
   - `ENV SECRET=x` followed by `RUN unset SECRET` still leaves `SECRET` in the earlier layer.
   - `ARG` values appear in `docker history` and `provenance: mode=max` attestations. Use `RUN --mount=type=secret` (see `docker-build-secrets`).
   - Prefer `RUN --mount=type=bind` for build-only manifests/sources instead of `COPY` + `rm`.
   - Prefer `ADD --checksum=sha256:<hex> <url> <dest>` over `curl | tar` for verified remote downloads.

7. **Always maintain `.dockerignore`**: exclude `.git`, `node_modules`, `.venv`, build outputs, docs, and local secrets to shrink context transfer and prevent unnecessary cache invalidation.

8. **Lint & scan before shipping**: run `docker build --check .` (BuildKit lint) or `hadolint Dockerfile` on syntax, and scan built images with `docker scout cves <image>` or `trivy image <image>` to catch OS/library CVEs and misconfigurations early.

## Quick Reference

| Need | Modern Pattern |
|---|---|
| Multi-line script without `&& \` | `RUN <<EOF` (or `RUN <<'EOF' bash`) |
| Inline config file without expanding `$VAR` | `COPY <<'EOF' /etc/app/config.toml` |
| Preserve relative paths on copy | `COPY --parents src/**/*.py /app/` (v1.20+) |
| Exclude files during copy | `COPY --exclude=**/*.test.ts src/ /app/` (v1.19+) |
| Symbolic permissions on copy | `COPY --chmod=+x entrypoint.sh /usr/local/bin/` (v1.14+) |
| Explicit working directory | `WORKDIR /app` (always absolute; never `RUN cd ...`) |
| Graceful shutdown signal | `STOPSIGNAL SIGTERM` (applies to `docker stop`, not Ctrl+C) |
| Liveness probe | `HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 CMD ...` |

For the complete flag reference, `ARG` scoping rules, BuildKit built-in `ARG`s, and labs features, read [references/dockerfile-syntax.md](references/dockerfile-syntax.md).

## Common Mistakes

- **Expecting global `ARG` inside a stage**: `ARG` declared before the first `FROM` is out of scope inside stages until redeclared (`ARG VERSION`).
- **Using `ENV` to override and assuming `$VAR` expands in exec form**: exec form does not invoke a shell, so `$VAR` is passed literally.
- **Forgetting `--pull --no-cache` semantics**: `--pull` refreshes base tags without busting `RUN` cache; `--no-cache` rebuilds layers without pulling new base tags. Combine both for a full refresh.
- **Using deprecated `MAINTAINER`**: replace with `LABEL org.opencontainers.image.authors="..."`.
