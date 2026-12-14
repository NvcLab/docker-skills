# Google Distroless (`-debian13`) Image Matrix & Multi-Stage Recipes

Source: [GoogleContainerTools/distroless](https://github.com/GoogleContainerTools/distroless) and [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/).

## `-debian13` (Trixie, UsrMerge) Image Families

All families are served from `gcr.io/distroless/<image>:<tag>` with tags `latest`, `nonroot`, `debug`, `debug-nonroot` (and `-<arch>` architecture-specific variants).

| Image | Included Runtime | Default Entrypoint |
|---|---|---|
| `static-debian13` | `ca-certificates`, `/etc/passwd`, `/tmp`, `tzdata` (~2 MiB) | `[]` |
| `base-nossl-debian13` | `static` + `glibc` (no OpenSSL) | `[]` |
| `base-debian13` | `static` + `glibc` + `libssl` + `zlib` + `libzstd` | `[]` |
| `cc-debian13` | `base` + `libgcc1` & deps | `[]` |
| `java-base-debian13` | `base` (for custom `jlink` runtimes) | `[]` |
| `java17-debian13` / `java21-debian13` / `java25-debian13` | `base` + Temurin OpenJDK 17 / 21 / 25 | `["java", "-jar"]` |
| `nodejs22-debian13` / `nodejs24-debian13` / `nodejs26-debian13` | `cc` + Node.js LTS 22 / 24 / 26 | `["node"]` |
| `python3-debian13` | `base` + Python 3.13 + pre-generated `ld.so.cache` | `["/usr/bin/python"]` |

## Language Recipes

### Go (Native Cross-Compile → `static-debian13:nonroot`)

```dockerfile
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM golang:1.24-bookworm AS build
WORKDIR /src
ARG TARGETOS TARGETARCH

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=bind,source=go.mod,target=go.mod \
    --mount=type=bind,source=go.sum,target=go.sum \
    go mod download

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    --mount=type=bind,target=. \
    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -trimpath -ldflags="-s -w" -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian13:nonroot AS runtime
COPY --from=build --link /out/server /server
ENTRYPOINT ["/server"]
```

### Node.js (`nodejs22-debian13:nonroot`)

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-bookworm-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
COPY src/ ./src/

FROM gcr.io/distroless/nodejs22-debian13:nonroot AS runtime
WORKDIR /app
COPY --from=build --link /app/package.json ./package.json
COPY --from=build --link /app/node_modules ./node_modules
COPY --from=build --link /app/src ./src
CMD ["src/index.js"]
```

### Python 3.13 (`python:3.13-slim-trixie` → `python3-debian13:nonroot`)

Match Debian 13 (trixie) and Python 3.13 in the builder so C-extension wheels match `python3-debian13` ABI.

> **Venv symlink gotcha:** `python:3.13-slim-trixie` installs Python at `/usr/local/bin/python3`, whereas `gcr.io/distroless/python3-debian13` uses Debian's `/usr/bin/python3`. Copying a `venv` built in `python:3.13-slim-trixie` leaves `/opt/venv/bin/python` as a broken symlink, so console scripts (`uvicorn`, `gunicorn`) fail unless invoked via `python -m <module>` (or built with Debian's `/usr/bin/python3` on `debian:trixie-slim`). Installing directly into `--target /opt/site-packages` avoids dangling symlinks altogether:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.13-slim-trixie AS build
WORKDIR /app
RUN --mount=type=cache,target=/root/.cache/pip \
    --mount=type=bind,source=requirements.txt,target=requirements.txt \
    pip install --no-compile --target=/opt/site-packages -r requirements.txt
COPY app/ ./app/

FROM gcr.io/distroless/python3-debian13:nonroot AS runtime
WORKDIR /app
ENV PYTHONPATH="/opt/site-packages"
COPY --from=build --link /opt/site-packages /opt/site-packages
COPY --from=build --link /app/app ./app
CMD ["-m", "app"]
```

### Java (`java21-debian13:nonroot`)

```dockerfile
# syntax=docker/dockerfile:1
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B dependency:go-offline
COPY src/ ./src/
RUN --mount=type=cache,target=/root/.m2 mvn -B package -DskipTests

FROM gcr.io/distroless/java21-debian13:nonroot AS runtime
WORKDIR /app
COPY --from=build --link /src/target/app.jar /app/app.jar
CMD ["/app/app.jar"]
```
