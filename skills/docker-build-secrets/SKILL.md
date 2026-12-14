---
name: docker-build-secrets
description: Use when a Docker build needs API tokens, private package registry credentials, SSH keys, or private Git/HTTP repository access, or when auditing a Dockerfile for leaked ARG/ENV secrets.
---

# BuildKit Secrets, SSH & Private Repo Auth

## Overview

Never pass credentials via `ARG`, `ENV`, or `COPY`. Both `ARG` and `ENV` persist in image history/layers, and `ARG` values are embedded directly into `provenance: mode=max` attestations (enabled by default in GitHub Actions on public repos). Use BuildKit secret mounts, SSH mounts, or pre-flight Git/HTTP auth secrets instead.

## When to Use

- Authenticating `npm`, `pip`, `uv`, `cargo`, `go`, `aws`, or private registries during `docker build`
- Cloning private Git repos over SSH or HTTPS inside a Dockerfile or as a remote build context
- Passing secrets from local CLI, `docker-bake.hcl`, or GitHub Actions without baking them into layers
- Remediating leaked `ARG GITHUB_TOKEN` / `ENV NPM_TOKEN` patterns in existing Dockerfiles

For GitHub Actions workflow setup, see `docker-ci-github-actions`.

## Three Secret Mechanisms

### 1. Secret Mounts (`RUN --mount=type=secret`)

Exposes a secret **only for the duration of a single `RUN`**. Nothing is written to image layers or build cache.

```dockerfile
# Mount as a file (default target: /run/secrets/<id>, mode 0400)
RUN --mount=type=secret,id=npmrc,target=/home/node/.npmrc,uid=1000,gid=1000,required=true \
    npm ci

# Mount directly as an environment variable (Dockerfile v1.10+)
RUN --mount=type=secret,id=aws_key,env=AWS_ACCESS_KEY_ID,required=true \
    --mount=type=secret,id=aws_secret,env=AWS_SECRET_ACCESS_KEY,required=true \
    aws s3 cp s3://my-bucket/artifact.tar.gz /tmp/artifact.tar.gz
```

Pass from CLI or Bake:
```sh
# From file
docker buildx build --secret id=npmrc,src=$HOME/.npmrc .
# From environment variable (shorthand when id matches env var name)
API_TOKEN=xxx docker buildx build --secret id=API_TOKEN .
# From differently named env var
docker buildx build --secret id=aws_key,env=AWS_ACCESS_KEY_ID .
```
In `docker-bake.hcl`: `secret = ["id=npmrc,src=${HOME}/.npmrc"]`.

### 2. SSH Mounts (`RUN --mount=type=ssh`)

Forwards the host SSH agent socket (`--ssh default`, using `$SSH_AUTH_SOCK`) so private keys never touch the container.

```dockerfile
# For hardened builds, prefer committing verified SSH host keys (e.g. from https://api.github.com/meta)
# rather than running ssh-keyscan at build time (which is vulnerable to TOFU/MITM).
RUN mkdir -p -m 0700 ~/.ssh && ssh-keyscan github.com >> ~/.ssh/known_hosts
RUN --mount=type=ssh git clone git@github.com:org/private-repo.git /src
```
Also works directly with `ADD git@github.com:org/private-repo.git /src/`. Build with `docker buildx build --ssh default .`.

### 3. Pre-Flight Git & HTTP Auth Secrets

Consumed by BuildKit before `RUN` when fetching remote Git contexts or `ADD`/`COPY` URLs:

| Secret ID | Header Sent | Use Case |
|---|---|---|
| `GIT_AUTH_TOKEN` | `Authorization: Basic base64("x-access-token:<val>")` | GitHub HTTPS repos (`GIT_AUTH_TOKEN=$(gh auth token)`) |
| `GIT_AUTH_HEADER` | Exact `Authorization: <val>` | GitLab CI (`Basic base64("gitlab-ci-token:${CI_JOB_TOKEN}")`) |
| `GIT_AUTH_TOKEN.<host>` / `GIT_AUTH_HEADER.<host>` | Per-host scoped auth | Multi-host builds (`id=GIT_AUTH_TOKEN.github.com`) |
| `HTTP_AUTH_TOKEN_<host>` / `HTTP_AUTH_HEADER_<host>` | `Authorization: Bearer <val>` / exact header | Authenticated `ADD https://...` downloads |

## Passing Secrets in GitHub Actions

- **`docker/build-push-action@v7`**:
  - `secrets:` — inline `id=value` pairs (quote multi-line values; escape quotes as `""`)
  - `secret-envs:` — `id=RUNNER_ENV_VAR`
  - `secret-files:` — `id=./path/to/file` (ideal for `.npmrc`, `.pypirc`, AWS credentials)
  - `ssh: default` — after setting up `$SSH_AUTH_SOCK` (e.g., `MrSquaare/ssh-setup-action`)
- **`docker/github-builder/.github/workflows/build.yml@v1`**: pass YAML mapping under `secrets: build-secrets:` (cannot share caller filesystem or SSH agent).
- **`docker/bake-action@v7`**: pass SSH via `set: "*.ssh=default"`.

## Common Mistakes & Gotchas

- **Running `RUN` as non-root without `uid`/`gid`**: secrets default to `uid=0,gid=0,mode=0400`, causing `Permission denied` for non-root users. Always set `uid` and `gid` (e.g., `uid=1000,gid=1000`).
- **Assuming changing a secret busts the build cache**: BuildKit excludes secret **contents** from the cache checksum (only secret IDs and mount paths affect cache). Use an explicit `CACHEBUST` `ARG` if you need to force a rebuild after rotating a credential.
- **Using `GIT_AUTH_TOKEN` with GitLab `CI_JOB_TOKEN`**: fails because `GIT_AUTH_TOKEN` hardcodes username `x-access-token`. Use `GIT_AUTH_HEADER` instead.
- **Forgetting `required=true`**: without `required=true`, a missing `--secret` silently mounts nothing, leading to confusing downstream auth errors.
- **Windows containers**: no tmpfs; secrets are delivered as single-file RO bind mounts requiring an explicit forward-slash `target=C:/path/secret` and `USER ContainerAdministrator` (`mode`/`uid`/`gid` are ignored).
