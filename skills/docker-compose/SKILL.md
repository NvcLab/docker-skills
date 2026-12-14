---
name: docker-compose
description: Use when writing, reviewing, or debugging compose.yaml / docker-compose.yml, configuring depends_on healthchecks, develop.watch hot-reload, networks, named volumes, profiles, Compose secrets, or troubleshooting multi-container stacks.
---

# Docker Compose & Multi-Container Stacks

## Overview

Define reproducible multi-container applications with the modern Compose Specification (`compose.yaml`, no deprecated `version:` key). Use `healthcheck` + `depends_on: condition: service_healthy` for startup ordering, `develop.watch` for fast local iteration, isolated user-defined networks, named volumes, and `secrets:` instead of plain environment variables.

## When to Use

- Creating or modernizing `compose.yaml` (or migrating legacy `docker-compose.yml` v2/v3)
- Fixing race conditions where an app starts before Postgres/Redis is ready
- Configuring `develop.watch` (`sync`, `rebuild`, `sync+restart`), `profiles`, or `include`
- Separating internal vs exposed networks, tuning named volumes, or passing Compose `secrets:`
- Debugging unhealthy containers, DNS resolution, port conflicts, or bind-mount permission errors

For Dockerfile authoring and image linting/scanning, see `docker-dockerfile`. For BuildKit secrets during image builds, see `docker-build-secrets`.

## Core Rules

1. **Use `compose.yaml` and omit top-level `version:`**: `version:` is obsolete in the Compose Specification and triggers warnings in Compose v2+.
2. **Order startup with `condition: service_healthy` (not plain `depends_on`)**:
   - Plain `depends_on: [db]` only waits for container *start*, not readiness.
   - Define a `healthcheck` on dependencies and use `condition: service_healthy` (or `service_completed_successfully` for one-shot migration jobs).
3. **Prefer `develop.watch` over broad bind mounts for dev hot-reload**:
   - `sync` copies changed source files without overwriting container-built `node_modules`/`.venv`.
   - `rebuild` triggers an image rebuild only when lockfiles (`package-lock.json`, `pyproject.toml`) change.
   - Run with `docker compose watch` or `docker compose up --watch`.
4. **Isolate networks and bind localhost for dev ports**:
   - Services on the same user-defined network resolve each other by service name (Docker embedded DNS).
   - Never expose databases to `0.0.0.0` on a workstation — bind `127.0.0.1:5432:5432`, or omit `ports:` entirely if only sibling containers need access.
   - Use `internal: true` on backend networks that should have no external egress.
5. **Manage persistence and permissions cleanly**:
   - Use **named volumes** for databases and stateful data (portable, faster on macOS/Windows than host bind mounts).
   - Mount read-only config/code with `:ro` (long syntax `read_only: true`).
6. **Use `secrets:` for sensitive runtime credentials**:
   - Prefer top-level `secrets:` (mounted at `/run/secrets/<name>`) over `environment:` or checked-in `.env` files.
   - Keep `.env` out of Git and commit `.env.example` with non-secret placeholders.
7. **Use `profiles:` for optional tooling**: attach `profiles: [debug]` or `profiles: [tools]` to admin UIs, seeders, or observability stacks so `docker compose up` stays lean; activate with `docker compose --profile debug up`.

## Quick Debugging Commands

| Symptom | Command |
|---|---|
| Inspect merged/interpolated config | `docker compose config` |
| Check health & exit codes | `docker compose ps -a` |
| Tail logs for one service | `docker compose logs -f --tail=100 api` |
| Inspect healthcheck output | `docker inspect --format='{{json .State.Health}}' <container>` |
| Run one-off shell / migration without orphans | `docker compose run --rm api <cmd>` |
| Teardown including anonymous/named volumes | `docker compose down -v --remove-orphans` |

For production-ready `compose.yaml` patterns (healthchecked DB + one-shot migration + `develop.watch` + secrets + profiles), read [references/compose-patterns.md](references/compose-patterns.md).

## Common Mistakes

- **Keeping `version: "3.8"`**: obsolete in Compose v2+; remove it.
- **Using `depends_on: [postgres]` without `healthcheck`**: app crashes with `ECONNREFUSED` while Postgres initializes.
- **Mounting `.:/app` over `node_modules` or `.venv`**: host directory hides dependencies installed during `docker build`; use `develop.watch` or an anonymous volume (`/app/node_modules`).
- **Publishing DB ports as `"5432:5432"`**: Docker bypasses UFW/firewalld on Linux and exposes the port on all interfaces; bind `"127.0.0.1:5432:5432"` or omit `ports:`.
- **Using `restart: always` on one-shot migration containers**: causes infinite restart loops; use `restart: "no"` + `condition: service_completed_successfully`.
