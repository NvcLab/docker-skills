# Dockerfile Syntax & BuildKit Reference

Source: [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) and [Building best practices](https://docs.docker.com/build/building/best-practices/).

## Parser Directives

Must appear at the very top of the Dockerfile before any comment, blank line, or instruction. Keys are case-insensitive; values are case-sensitive.

| Directive | Purpose |
|---|---|
| `# syntax=docker/dockerfile:1` | Pulls latest stable v1 BuildKit Dockerfile frontend (`1-labs` for experimental features). |
| `# escape=\` or `` # escape=` `` | Line-continuation and escape character (backtick is useful for Windows PowerShell). |
| `# check=skip=CheckA,CheckB;error=true` | Controls BuildKit lint checks (Dockerfile v1.8+). Check names are PascalCase (e.g., `JSONArgsRecommended`, `StageNameCasing`). Pin minor `# syntax=` when using `error=true`. |

## Environment Replacement & `ARG` Rules

- Variable substitution is performed by BuildKit in: `ADD`, `COPY`, `ENV`, `EXPOSE`, `FROM`, `LABEL`, `STOPSIGNAL`, `USER`, `VOLUME`, `WORKDIR`, and `ONBUILD` (for those instructions).
- In `RUN`, `CMD`, and `ENTRYPOINT`, expansion happens in the shell — **exec form (`[...]`) does not expand `$VAR`**.
- Supported modifiers: `${var:-word}`, `${var-word}`, `${var:+word}`, `${var+word}`.
- Same-instruction evaluation: `ENV a=1 b=$a` evaluates `$a` to the **previous** value of `a`.
- `ENV` always overrides an `ARG` with the same name.
- Cache miss for an `ARG` occurs at **first usage**, not declaration; every subsequent `RUN` implicitly depends on in-scope `ARG`s.

### Automatic BuildKit `ARG`s

- **Proxy ARGs** (excluded from `docker history` and cache unless explicitly declared with `ARG`): `HTTP_PROXY`, `HTTPS_PROXY`, `FTP_PROXY`, `NO_PROXY`, `ALL_PROXY` (and lowercase variants).
- **Platform ARGs** (global scope — redeclare inside a stage to use): `TARGETPLATFORM`, `TARGETOS`, `TARGETARCH`, `TARGETVARIANT`, `BUILDPLATFORM`, `BUILDOS`, `BUILDARCH`, `BUILDVARIANT`.
- **Stage ARG**: `TARGETSTAGE` (name of the requested `--target` stage, or last stage / `default`).
- **Built-in behavior ARGs**:
  - `SOURCE_DATE_EPOCH`: deterministic file timestamps (v1.5+). Avoid dynamic git commit timestamps if you want `WORKDIR` cache hits.
  - `BUILDKIT_CONTEXT_KEEP_GIT_DIR=1`: keep `.git` when building from a Git URL context.
  - `BUILDKIT_INLINE_CACHE=1`: embed inline cache metadata.
  - `BUILDKIT_CACHE_MOUNT_NS`: isolate cache mounts by namespace.
  - `BUILDKIT_SYNTAX=dockerfile.v0`: ignore `# syntax=` directive.

## Modern `RUN`, `COPY`, and `ADD` Flags

| Instruction & Flag | Min Version | Behavior & Gotchas |
|---|---|---|
| `RUN --mount=type=bind` | v1.2 | Read-only by default (`rw` discards writes after `RUN`). Default source is build context; set `from=<stage\|image>`. |
| `RUN --mount=type=cache` | v1.2 | Persistent builder-local cache. `sharing=shared\|private\|locked`. Not exported by `--cache-to`. |
| `RUN --mount=type=secret` | v1.2 (`env=` v1.10) | Mounts secret file (`/run/secrets/<id>`) or env var (`env=VAR`). `required=true`, `mode=0400`, `uid`/`gid`. |
| `RUN --mount=type=ssh` | v1.2 | Forwards SSH agent socket (`--ssh default`). |
| `RUN --mount=type=tmpfs` | v1.2 | In-memory tmpfs (`target`, `size`). |
| `RUN --network=none\|host` | v1.3 | `none` isolates build step to loopback; `host` requires `network.host` entitlement. |
| `RUN --security=sandbox\|insecure` | v1.20 | `insecure` ≈ privileged; requires `security.insecure` entitlement. |
| `RUN --device=<name>[,required]` | v1.27 | CDI device access (e.g., `nvidia.com/gpu=all`), requires BuildKit >= 0.20.0 + `device` entitlement. |
| `COPY --link` | v1.4 | Independent layer that survives parent/base rebases. Cannot follow dest symlinks; `--chown` must use numeric IDs. |
| `COPY --chmod=<perms>` | v1.2 (symbolic v1.14) | Octal (`0755`) or symbolic (`+x`, `u=rwX,go=rX`). Linux only. |
| `COPY --chown=<uid>[:<gid>]` | — | Numeric `--chown=1000:` sets both UID and GID without `/etc/passwd` lookup. |
| `COPY --exclude=<pattern>` | v1.19 | Repeatable Go `filepath.Match` exclusion filter. |
| `COPY --parents` | v1.20 | Preserves relative parent paths; supports `/./` pivot and `**` globs. |
| `ADD --checksum=sha256:<hex>` | v1.6 | Verifies HTTP artifact SHA-256 or Git commit SHA/prefix. |
| `ADD --unpack=true\|false` | v1.7 | Local tars unpack by default; remote HTTP tars only unpack with `--unpack=true`. |
| `ADD --keep-git-dir=true` | v1.1 | Retains `.git` when adding a Git URL. |

## `HEALTHCHECK` & `VOLUME` Notes

- `HEALTHCHECK` exit codes: `0` healthy, `1` unhealthy, `2` reserved. `--start-interval` requires Docker Engine >= 25.0. Timed-out probes receive `SIGKILL`. Only the last `HEALTHCHECK` takes effect; `HEALTHCHECK NONE` disables inherited probes.
- `VOLUME`: BuildKit preserves modifications made to a volume path after `VOLUME` is declared (unlike the legacy builder).

## Labs-Only (`# syntax=docker/dockerfile:1-labs`)

- `FROM --reset=<cmd|entrypoint|env|expose|healthcheck|label|onbuild|shell|stopsignal|user|volume|workdir|all>`
- `ENV --unset <key...>`, `LABEL --unset <key...>`, `VOLUME --unset <path...>`
