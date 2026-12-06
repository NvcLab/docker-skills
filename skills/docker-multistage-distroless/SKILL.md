---
name: docker-multistage-distroless
description: Use when splitting a Dockerfile into multi-stage builds, shrinking or hardening runtime images, choosing between scratch and Google Distroless images, debugging shell-less containers, or cross-compiling multi-platform binaries.
---

# Multi-Stage Builds & Distroless Hardening

## Overview

Separate build toolchains from production runtimes with named multi-stage builds, and ship only the application and its minimal runtime dependencies using `scratch` or Google Distroless (`-debian13`) images.

## When to Use

- Converting a single-stage Dockerfile into builder + runtime stages
- Reducing image size and CVE surface with `scratch` or `gcr.io/distroless/*`
- Building `dev`, `test`, `debug`, and `production` targets from one Dockerfile
- Debugging a Distroless container that has no shell or package manager
- Cross-compiling multi-architecture binaries natively without QEMU slowdown

For general Dockerfile syntax and `USER`/`HEALTHCHECK` rules, see `docker-dockerfile`. For build cache optimization across stages, see `docker-build-cache`.

## Multi-Stage Patterns

1. **Always name stages** (`FROM golang:1.24 AS build` + `COPY --from=build`) instead of numeric indices (`--from=0`), which break when stages are reordered.
2. **Use `--target` for lifecycle stages**: expose `test`, `dev`, `debug`, and `prod` stages in one Dockerfile and build with `docker build --target test .`. BuildKit computes a DAG and **skips unused sibling stages** automatically.
3. **Copy directly from external images** without declaring a stage when you only need one artifact:
   ```dockerfile
   COPY --from=nginx:1.27-alpine /etc/nginx/nginx.conf /etc/nginx/nginx.conf
   ```
4. **Use `TARGETSTAGE`** (`ARG TARGETSTAGE` inside a shared base stage) if a common stage needs to branch behavior based on the requested `--target`.
5. **Cross-compile natively with `$BUILDPLATFORM`**:
   ```dockerfile
   FROM --platform=$BUILDPLATFORM golang:1.24 AS build
   ARG TARGETOS TARGETARCH
   RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /out/app .
   ```

## Choosing the Minimal Runtime Base

| Workload | Recommended Base | Notes |
|---|---|---|
| Pure static binary (Go `CGO_ENABLED=0`, Rust musl) without certs/tzdata | `FROM scratch` | Empty image; you must copy `/etc/ssl/certs/ca-certificates.crt` and `/etc/passwd` manually if needed. |
| Static binary needing CA certs, tzdata, `/tmp` | `gcr.io/distroless/static-debian13:nonroot` | ~2 MiB; safest default for Go/static Rust. |
| Binary needing `glibc` + `libssl` | `gcr.io/distroless/base-debian13:nonroot` | Use `base-nossl-debian13` if OpenSSL is unnecessary. |
| Rust (glibc), C/C++, D (`libgcc1`) | `gcr.io/distroless/cc-debian13:nonroot` | Includes `base` + `libgcc1`. |
| Java / Node.js / Python | `java21-debian13`, `nodejs22-debian13`, `python3-debian13` (with `:nonroot`) | Pin `-debian13` explicitly (older `-debian12` tags are deprecated). |

## Distroless Non-Negotiable Rules

1. **Pin `-debian13` (trixie) tags explicitly**: omitting the distro suffix currently resolves to `-debian13` but can shift on future Debian releases. All `-debian12` tags are deprecated and no longer updated.
2. **Always use `:nonroot` in production** (or `:debug-nonroot` for debugging).
3. **Use JSON vector (exec) form for `ENTRYPOINT` and `CMD`**: Distroless images contain **no shell**. Shell-form `ENTRYPOINT /app` fails at startup.
   - `static`, `base`, `cc` have an empty entrypoint `[]` → set `ENTRYPOINT ["/app"]`.
   - `java*` has entrypoint `java -jar`, `nodejs*` has `node`, `python3` has `python` → pass only the target file in `CMD`.
4. **Debug with `:debug` / `:debug-nonroot`**, never by installing `bash`/`curl` into prod:
   ```sh
   docker run --entrypoint=sh -ti my-app:debug
   ```
   (`:debug` adds BusyBox `sh`; note `ldd` is still not included because it is a shell script.)
5. **Match Python ABI and refresh `ld.so.cache`**: build wheels/venvs on `python:3.13-slim-trixie` for `python3-debian13` (Python 3.13, located at `/usr/bin/python`). If copying extra shared libraries, run `ldconfig` in the builder or refresh `ld.so.cache`.
6. **Verify Distroless provenance with Cosign**:
   ```sh
   cosign verify gcr.io/distroless/static-debian13:nonroot \
     --certificate-oidc-issuer https://accounts.google.com \
     --certificate-identity keyless@distroless.iam.gserviceaccount.com
   ```

For the full `-debian13` image matrix and language-specific multi-stage recipes (Go, Rust, Python, Node.js, Java), read [references/distroless-images.md](references/distroless-images.md).

## Common Mistakes

- **Using `FROM scratch` for HTTPS clients without CA certificates**: TLS handshakes fail with `x509: certificate signed by unknown authority`. Use `gcr.io/distroless/static-debian13:nonroot` instead.
- **Using `-debian12` tags**: deprecated and unpatched; migrate to `-debian13`.
- **Expecting OpenSSL legacy provider in `base-debian13`**: it is omitted; add `openssl-legacy-provider` only if legacy ciphers are required.
- **Using shell-form `CMD` or `ENTRYPOINT` on Distroless**: crashes with `exec: "/bin/sh": stat /bin/sh: no such file or directory`.
