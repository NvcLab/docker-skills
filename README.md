# Docker Skills (`NvcLab/docker-skills`)

Modular, open-standard AI agent skills grounded in official [Docker](https://docs.docker.com/) and [Google Distroless](https://github.com/GoogleContainerTools/distroless) documentation.

Instead of one bloated prompt, the collection is split into **seven focused skills** with progressive-disclosure `references/` files so AI coding agents load only the exact guidance needed for the task.

## Included Skills

| Skill | Scope | Reference Docs |
|---|---|---|
| [`docker-dockerfile`](skills/docker-dockerfile/SKILL.md) | Modern `Dockerfile` syntax (`# syntax=docker/dockerfile:1`, `# check=`), PID 1 signal handling, `USER`/`HEALTHCHECK`, `apt-get` + `pipefail`, `.dockerignore`, digest pinning | [dockerfile-syntax.md](skills/docker-dockerfile/references/dockerfile-syntax.md) |
| [`docker-multistage-distroless`](skills/docker-multistage-distroless/SKILL.md) | Named multi-stage builds, `--target`, `$BUILDPLATFORM` cross-compilation, `scratch` vs Google Distroless `-debian13` (`:nonroot`, `:debug`), Cosign verification | [distroless-images.md](skills/docker-multistage-distroless/references/distroless-images.md) |
| [`docker-build-secrets`](skills/docker-build-secrets/SKILL.md) | `RUN --mount=type=secret`, `RUN --mount=type=ssh`, `GIT_AUTH_TOKEN`/`GIT_AUTH_HEADER` (GitHub & GitLab), `HTTP_AUTH_TOKEN_*`, preventing `ARG`/`ENV` leaks | — |
| [`docker-build-cache`](skills/docker-build-cache/SKILL.md) | BuildKit invalidation rules, `--mount=type=bind` vs `--mount=type=cache`, `COPY --link`, external backends (`gha`, `registry`, `local`, `inline`, `s3`, `azblob`), `mode=min\|max` | [cache-mounts-by-ecosystem.md](skills/docker-build-cache/references/cache-mounts-by-ecosystem.md) |
| [`docker-compose`](skills/docker-compose/SKILL.md) | Modern `compose.yaml`, `healthcheck` + `depends_on` ordering, `develop.watch`, isolated networks, named volumes, Compose `secrets:`, `profiles:`, stack debugging | [compose-patterns.md](skills/docker-compose/references/compose-patterns.md) |
| [`docker-ci-github-actions`](skills/docker-ci-github-actions/SKILL.md) | Docker GitHub Builder (`@v1`) vs individual actions (`build-push-action@v7`, `metadata-action@v6`), Cache API v2, read-only event traps, multi-platform, `provenance` & `sbom` | [github-actions-workflows.md](skills/docker-ci-github-actions/references/github-actions-workflows.md) |
| [`docker-ai-ecosystem`](skills/docker-ai-ecosystem/SKILL.md) | Docker Model Runner (`docker model`), Docker Sandboxes (`sbx`) & AI Governance, Docker Agent (`docker agent`), MCP Catalog & Gateway, Gordon (`docker ai`), Docker Offload | — |

---

## Installation

### Universal CLI (`skills.sh` — works across Codex, Claude Code, Antigravity, Cursor, Gemini CLI, etc.)

Install all 7 skills:
```bash
npx skills add NvcLab/docker-skills
```

Install globally or pick specific skills:
```bash
npx skills add NvcLab/docker-skills -g
npx skills add NvcLab/docker-skills --skill docker-dockerfile --skill docker-multistage-distroless
```

### Antigravity (`agy`)

This repository ships a native [`plugin.json`](plugin.json):
```bash
agy plugin install https://github.com/NvcLab/docker-skills
```

### Claude Code

This repository ships [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) and [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json):
```text
/plugin marketplace add NvcLab/docker-skills
/plugin install docker-skills@nvclab-docker-skills
```

### OpenAI Codex

This repository ships [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) and follows the standard `skills/<name>/SKILL.md` layout:
- **Built-in `$skill-installer`**: tell Codex:
  ```text
  Use $skill-installer to install all skills from https://github.com/NvcLab/docker-skills
  ```
- **Or via `npx skills`**:
  ```bash
  npx skills add NvcLab/docker-skills -a codex -g
  ```

### Gemini CLI

This repository ships [`gemini-extension.json`](gemini-extension.json):
```bash
gemini extensions install https://github.com/NvcLab/docker-skills
```

---

## Let Your AI Agent Install It Automatically

You can paste this single prompt into **Antigravity, Codex, Claude Code, Gemini CLI, or Cursor**:

> Install the Docker skills from `https://github.com/NvcLab/docker-skills` using your native plugin/skill installer (or copy `skills/*` into your skills directory).

### Agent Self-Install Instructions

If you are an AI agent asked to install this repository:
1. **Prefer your runtime's native installer**:
   - **Antigravity (`agy`)**: run `agy plugin install https://github.com/NvcLab/docker-skills`
   - **Claude Code**: instruct the user to run `/plugin marketplace add NvcLab/docker-skills` then `/plugin install docker-skills@nvclab-docker-skills` (or use `npx skills add NvcLab/docker-skills -a claude-code -g`)
   - **Codex**: run `$skill-installer` against `https://github.com/NvcLab/docker-skills` or `npx skills add NvcLab/docker-skills -a codex -g`
   - **Gemini CLI**: run `gemini extensions install https://github.com/NvcLab/docker-skills`
   - **Any `agentskills.io`-compatible tool**: run `npx skills add NvcLab/docker-skills -g`
2. **Fallback (no CLI installer available)**: clone the repo and copy or symlink each `skills/docker-*` directory into `~/.agents/skills/` (shared across Codex, Gemini CLI, and Copilot CLI) or your runtime's local skills directory (e.g., `.agents/skills/` for project scope).

---

## Sources

All guidance is derived from and kept aligned with:
- [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/)
- [Building Best Practices](https://docs.docker.com/build/building/best-practices/)
- [Multi-Stage Builds](https://docs.docker.com/build/building/multi-stage/)
- [Base Images](https://docs.docker.com/build/building/base-images/)
- [GoogleContainerTools/distroless](https://github.com/GoogleContainerTools/distroless)
- [Build Secrets](https://docs.docker.com/build/building/secrets/)
- [Build Cache](https://docs.docker.com/build/cache/) & [Cache Optimization](https://docs.docker.com/build/cache/optimize/)
- [Compose Specification](https://docs.docker.com/reference/compose-file/) & [Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/)
- [Build with GitHub Actions](https://docs.docker.com/build/ci/github-actions/)
- [Docker AI & Agents](https://docs.docker.com/c/ai/)

## License

[MIT](LICENSE)
