# BuildKit Cache Mounts by Ecosystem

Source: [Optimize cache usage in builds](https://docs.docker.com/build/cache/optimize/).

> Note: `--mount=type=cache` directories persist only in the local BuildKit builder storage and are **not** exported by `--cache-to`.

## Debian / Ubuntu (`apt-get`)

Official images ship `/etc/apt/apt.conf.d/docker-clean`, which deletes downloaded `.deb` files. Disable it first and use `sharing=locked`:

```dockerfile
RUN rm -f /etc/apt/apt.conf.d/docker-clean \
    && echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates \
      gcc
```

## Node.js (`npm`)

```dockerfile
RUN --mount=type=cache,target=/root/.npm \
    --mount=type=bind,source=package.json,target=package.json \
    --mount=type=bind,source=package-lock.json,target=package-lock.json \
    npm ci
```

## Go (`go mod` + build cache)

```dockerfile
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=bind,source=go.mod,target=go.mod \
    --mount=type=bind,source=go.sum,target=go.sum \
    go mod download

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    --mount=type=bind,target=. \
    go build -o /out/app .
```

## Python (`pip` / `uv`)

```dockerfile
# pip
RUN --mount=type=cache,target=/root/.cache/pip \
    --mount=type=bind,source=requirements.txt,target=requirements.txt \
    pip install -r requirements.txt

# uv
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --frozen --no-install-project
```

## Rust (`cargo`)

Use a single `CARGO_HOME` cache mount so Cargo's internal lock coordinates concurrent builds without overwriting `.cargo/config.toml`, and copy the compiled binary out of the cached `target/` directory:

```dockerfile
ENV CARGO_HOME=/var/cache/cargo
RUN --mount=type=bind,target=. \
    --mount=type=cache,target=/var/cache/cargo \
    --mount=type=cache,target=/app/target \
    cargo build --release --locked \
    && cp /app/target/release/myapp /usr/local/bin/myapp
```

## .NET (`nuget`), PHP (`composer`), Ruby (`bundler`)

```dockerfile
# .NET NuGet
RUN --mount=type=cache,target=/root/.nuget/packages dotnet restore

# PHP Composer
RUN --mount=type=cache,target=/tmp/cache composer install --no-dev --no-interaction

# Ruby Bundler
RUN --mount=type=cache,target=/root/.gem bundle install
```
