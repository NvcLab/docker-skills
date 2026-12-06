---
name: docker-build-cache
description: Use when Docker builds are slow, layers keep invalidating unexpectedly, adding BuildKit cache or bind mounts for package managers, configuring --cache-from/--cache-to external cache backends, or using COPY --link.
---

# BuildKit Cache Mechanics & Optimization

## Overview

Speed up container builds by understanding BuildKit's layer invalidation model, decoupling dependency installation from source code, using persistent `--mount=type=cache` and ephemeral `--mount=type=bind`, and exporting external layer caches for ephemeral CI runners.

## When to Use

- Diagnosing why a Dockerfile layer rebuilds on every commit
- Adding BuildKit `--mount=type=cache` or `--mount=type=bind` for `apt`, `npm`, `pip`, `go`, `cargo`, `nuget`, `composer`, or `bundler`
- Choosing and configuring external cache backends (`gha`, `registry`, `local`, `inline`, `s3`, `azblob`)
- Deciding between `mode=min` and `mode=max` cache export or using `COPY --link`

For GitHub Actions cache configuration and read-only event traps, see `docker-ci-github-actions`.

## Layer Invalidation Rules

- BuildKit checks instructions top-to-bottom. Once any layer misses cache, **every downstream layer rebuilds**.
- **`COPY`, `ADD`, and `RUN --mount=type=bind`**: checksummed by file contents + metadata. **`mtime` is ignored** (touching a file does not bust cache).
- **`RUN`**: only the command string + parent layer are checked; remote upstream changes are NOT inspected. Refresh explicitly with `--no-cache`, `--no-cache-filter <stage>`, or `docker builder prune`.
- **`WORKDIR` + `SOURCE_DATE_EPOCH`**: `WORKDIR` incorporates `SOURCE_DATE_EPOCH` into its cache key. Passing a dynamic Git commit timestamp busts cache on every commit — use a fixed value (e.g., `SOURCE_DATE_EPOCH=0`) if you want reproducible cached builds.

## Optimization Checklist

1. **Order layers from least to most frequently changed**: OS packages → toolchains → dependency lockfiles → source code.
2. **Decouple manifests from source**: copy only lockfiles (`package.json` + `package-lock.json`) or bind-mount them directly before copying application source:
   ```dockerfile
   RUN --mount=type=cache,target=/go/pkg/mod \
       --mount=type=bind,source=go.mod,target=go.mod \
       --mount=type=bind,source=go.sum,target=go.sum \
       go mod download
   ```
3. **Use `--mount=type=bind` for build-only source**: `RUN --mount=type=bind,target=. go build -o /out/app` avoids creating an unnecessary source layer. Always write outputs *outside* the bind mount target (writes inside `rw` bind mounts are discarded).
4. **Use `--mount=type=cache` for package managers**: persists downloaded packages across builds in builder-local storage without invalidating the layer when cache contents change.
   - `sharing=shared` (default): concurrent writers share the mount.
   - `sharing=locked`: serializes concurrent writers — **mandatory for `apt`**.
   - `sharing=private`: fresh mount per concurrent build.
5. **Use `COPY --link` (v1.4+)**: creates an independent layer that can be rebased onto updated base images without re-running `COPY`. **Gotcha**: with `--link`, `--chown` must use numeric IDs (no `/etc/passwd` lookup) and destination symlinks are not followed.

## External Cache Backends (`--cache-from` / `--cache-to`)

The default `docker` driver only supports external cache backends when the **containerd image store** is enabled; otherwise use the `docker-container` driver (default in `docker/setup-buildx-action`).

| Backend | Best For | Key Options & Notes |
|---|---|---|
| `registry` | Shared CI + local developer pulls | `type=registry,ref=ghcr.io/org/app:buildcache,mode=max,compression=zstd,oci-mediatypes=true,image-manifest=true` (`image-manifest=true` needed for ECR; default in BuildKit >= v0.21) |
| `gha` | GitHub Actions runners | `type=gha,mode=max` (requires Buildx >= v0.21 / BuildKit >= v0.20 for Cache API v2) |
| `local` | Local/CI directory cache | `type=local,dest=/path/cache,mode=max,reset=true` (`reset=true` in Buildx >= v0.35 prevents unbounded growth) |
| `inline` | Zero-config registry cache | Embeds metadata in pushed image; **`mode=min` only** |
| `s3` / `azblob` | Cloud-native CI (experimental) | Object-storage cache export/import |

- **`mode=min` vs `mode=max`**: `min` (default) exports only final-image layers; `max` exports all intermediate multi-stage layers (much higher hit rate for multi-stage builds).
- You may pass multiple `--cache-from` sources (e.g., PR branch + `main`), but never write two concurrent distinct builds to the same `--cache-to` ref without scoping.

For copy-pasteable cache mount snippets across npm, Go, apt, pip, Cargo, NuGet, Composer, and Bundler, read [references/cache-mounts-by-ecosystem.md](references/cache-mounts-by-ecosystem.md).

## Common Mistakes

- **Expecting `--mount=type=cache` to be exported by `--cache-to`**: cache mounts live in builder-local storage and are **NOT** included in `--cache-to`/`--cache-from`. On ephemeral CI runners, persist them separately (e.g., `reproducible-containers/buildkit-cache-dance`).
- **Using `apt` cache mount without removing `docker-clean`**: official Debian/Ubuntu images ship `/etc/apt/apt.conf.d/docker-clean`, which deletes `.deb` files after install and defeats the cache mount. Remove it and set `Binary::apt::APT::Keep-Downloaded-Packages "true";` first.
- **Using `COPY --link --chown=app:app`**: fails or breaks ownership because `--link` starts from an empty rootfs without `/etc/passwd`; use numeric `--chown=10001:10001`.
