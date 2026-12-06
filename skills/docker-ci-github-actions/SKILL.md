---
name: docker-ci-github-actions
description: Use when building, caching, signing, or publishing Docker images in GitHub Actions, configuring multi-platform CI builds, adding SBOM or provenance attestations, or fixing GHA Buildx cache errors.
---

# Docker Builds in GitHub Actions CI

## Overview

Choose between **Docker GitHub Builder** (the zero-boilerplate reusable workflow for standard builds) and **individual Docker Actions** (when you need custom job steps, `load: true`, or custom daemon configuration), while avoiding GitHub Cache API v2, read-only event, and attestation pitfalls.

## When to Use

- Writing or upgrading `.github/workflows/*.yml` for Docker/OCI builds and GHCR/Docker Hub publishing
- Debugging `failed to reserve cache` errors on `pull_request_target` or `issue_comment`
- Setting up multi-platform (`linux/amd64`, `linux/arm64`) builds without slow QEMU emulation
- Enabling SLSA `provenance`, `sbom: true`, or OIDC image signing

For build-time secrets in CI, see `docker-build-secrets`. For Dockerfile cache mounts and external cache backends, see `docker-build-cache`.

## Choosing the Right Approach

| Criterion | Docker GitHub Builder (`docker/github-builder/.github/workflows/build.yml@v1`) | Individual Actions (`build-push-action@v7` / `bake-action@v7`) |
|---|---|---|
| Setup effort | Minimal reusable workflow | Full control over job steps |
| Multi-platform | Native distributed builds (`distribute: true` default) + manifest merge | Single-runner QEMU (`setup-qemu-action@v4`) or manual matrix |
| Metadata, Login, Cache, Signing | Built-in (`meta-images`, `registry-login: auto`, `cache: true`, `sign: auto`) | Composed via `metadata-action@v6`, `login-action@v4`, `setup-buildx-action@v4` |
| Limitations | Cannot `load: true` into caller daemon or share caller filesystem/SSH agent | Must wire metadata, caching, and signing yourself |

## Core Action Versions & Rules

- **Current major versions**: `docker/metadata-action@v6`, `docker/login-action@v4`, `docker/setup-qemu-action@v4`, `docker/setup-buildx-action@v4`, `docker/build-push-action@v7`, `docker/bake-action@v7`, `docker/setup-docker-action@v5`, `docker/setup-compose-action@v2`, `actions/checkout@v6`, `actions/cache@v5`.
- **Git context by default**: `docker/build-push-action@v7` fetches the triggering Git ref directly — you do **not** need `actions/checkout` unless earlier job steps generate or modify files (in which case add `actions/checkout@v6` and set `context: .`).
- **Multi-platform `load: true`**: requires enabling `"containerd-snapshotter": true` via `docker/setup-docker-action@v5` first; otherwise `load: true` only works for single-platform builds.

## GHA Caching Rules & Gotchas

1. **GitHub Cache API v2 is mandatory** (v1 shut down April 2025): ensure Buildx >= v0.21.0, BuildKit >= v0.20.0, Compose >= v2.33.1, and Docker Engine >= v28.0.0 (if using `docker` driver + containerd).
2. **Read-only cache events**: `issue_comment`, `pull_request_target`, and `pull_request` (`types: [closed]`) only get **read-only** GHA cache access. `cache-to: type=gha` fails with `failed to reserve cache`.
   - Fix: omit `cache-to` on read-only events, trigger post-merge builds on `push` to the target branch, or use `cache-to: type=gha,mode=max,ignore-error=true`.
3. **Persisting `--mount=type=cache`**: `--cache-to` does not export BuildKit cache mounts. Combine `actions/cache@v5` with `reproducible-containers/buildkit-cache-dance` if you need package-manager cache mounts persisted across ephemeral runners.
4. **Local cache alternative**: `actions/cache@v5` + `type=local,dest=${{ runner.temp }}/.buildx-cache,mode=max,reset=true` (Buildx >= v0.35).

## Attestations (`provenance` & `sbom`)

- **Default provenance**: `mode=max` on **public** repos (embeds build `ARG` values — never pass secrets in `ARG`!), `mode=min` on **private** repos. Set `provenance: mode=max` explicitly if desired.
- **SBOM**: off by default; enable with `sbom: true`.
- **Registry push required**: attestations are NOT attached when using `load: true` or the `docker` exporter (the local Docker image store does not support attestations).

For complete production workflow templates (GitHub Builder, custom Buildx + GHCR + GHA cache + attestations, and multi-platform), read [references/github-actions-workflows.md](references/github-actions-workflows.md).

## Common Mistakes

- **Passing secrets via `build-args:` on a public repo**: `provenance: mode=max` publishes `ARG` values inside the OCI attestation. Always use `secrets:`, `secret-envs:`, or `secret-files:`.
- **Using `cache-to: type=gha` on `pull_request_target`**: fails with `failed to reserve cache`.
- **Running `actions/checkout` without `context: .`**: `build-push-action` ignores the checked-out workspace and builds from the remote Git context unless `context: .` is set.
- **Using QEMU for heavy compiled builds**: prefer native cross-compilation (`FROM --platform=$BUILDPLATFORM`) or Docker GitHub Builder's `distribute: true` over QEMU emulation.
