---
name: docker-ai-ecosystem
description: Use when running local LLMs or diffusion models with Docker Model Runner, isolating AI coding agents in Docker Sandboxes, building YAML multi-agent workflows with Docker Agent (cagent), using Docker MCP Catalog/Gateway, Gordon (docker ai), or Docker Offload.
---

# Docker AI Ecosystem

## Overview

Docker's AI platform (`https://docs.docker.com/c/ai/`) provides specialized tools for running models as OCI artifacts, isolating autonomous coding agents in microVMs, orchestrating multi-agent YAML workflows, hosting verified containerized MCP servers, and offloading heavy builds/runtimes to cloud sandboxes.

## When to Use

- Choosing which Docker AI tool fits a local LLM, agent isolation, or MCP hosting requirement
- Running or packaging GGUF/Safetensors models via `docker model` (Docker Model Runner)
- Sandboxing autonomous coding agents with `sbx` (Docker Sandboxes) and enforcing governance policies
- Configuring multi-agent workflows with `docker agent` (formerly `cagent`)
- Managing containerized MCP servers through Docker MCP Catalog & Toolkit

## Tool Selector

| Need | Docker Tool | Key CLI / Interface |
|---|---|---|
| Run local LLMs / diffusion models with OpenAI & Ollama APIs | **Docker Model Runner (DMR)** | `docker model pull/run/configure` |
| Run AI coding agents in isolated microVMs (local or cloud) | **Docker Sandboxes** | `sbx` CLI, REST API & TypeScript SDK |
| Enforce non-bypassable network/host-mount/MCP policies on agents | **AI Governance** | `sbx policy`, Kit rules, Org governance |
| Run always-on cloud agents with schedules & injected secrets | **Docker Agentic Platform** | Web Console + Cloud Sandboxes (experimental) |
| Define multi-agent YAML workflows & share as OCI artifacts | **Docker Agent** (formerly `cagent`) | `docker agent run`, `docker agent share push/pull` |
| Run verified containerized MCP servers via one gateway | **Docker MCP Catalog & Toolkit** | MCP Catalogs, Profiles, Clients, MCP Gateway |
| Built-in Docker AI assistant for Dockerfiles & log debugging | **Gordon** | `docker ai`, Desktop sidebar, Hub, Docs |
| Offload local `docker` / `docker compose` builds & GPU runs to cloud | **Docker Offload** | Standard `docker` CLI over encrypted tunnel |

## Key Technical Details & Security Boundaries

### Docker Model Runner (DMR)
- Packages GGUF and Safetensors models as **OCI Artifacts** (pull/push via Docker Hub, any OCI registry, or Hugging Face).
- **Three inference engines**:
  - `llama.cpp` (default): GGUF models, all platforms.
  - `vLLM`: Safetensors, high throughput, NVIDIA GPUs on Linux x86_64 / WSL2.
  - `Diffusers`: Stable Diffusion Safetensors, NVIDIA GPUs on Linux x86_64 / ARM64.
- Supports `docker model configure --context-size`, Docker Compose model bindings, and Testcontainers (Java/Go).
- **Security boundary**: DMR's OpenAI/Ollama-compatible HTTP API is **unauthenticated on reachable networks** — never bind or expose it to untrusted interfaces without an auth proxy.

### Docker Sandboxes & Governance
- Runs coding agents in dedicated **microVMs** (stronger isolation than standard containers) with workspace mounting, optional GPU passthrough, SSH editor integration, MCP gateway, and reusable **Kits**.
- **Three-layer external governance** (non-bypassable by the agent inside the microVM):
  1. Local policy (`sbx policy`)
  2. Kit-defined rules
  3. Organization governance (controls allowed network destinations, mountable host paths, approved MCP servers, and audit logs).

### Docker Agent (`docker agent`, formerly `cagent`)
- Included in Docker Desktop 4.63+ (previously `cagent` in 4.49–4.62).
- Declarative YAML defines a root agent delegating to `sub_agents`, each with its own model, isolated context, built-in `filesystem`/`shell`/`todo`/`memory` tools, and MCP toolsets.
- Shareable as OCI artifacts (`docker agent share push/pull`) and integrates with ACP editors and Docker MCP Gateway.

### Gordon (`docker ai`) & Docker Offload
- **Gordon** (Desktop 4.74+): analyzes local environments, writes/reviews Dockerfiles, and debugs container logs — always requires explicit user approval before executing proposed actions.
- **Docker Offload** (Desktop 4.97+): transparently routes `docker` / `docker compose` builds and containers to persistent cloud sandboxes with encrypted tunnels, port forwarding, and file sync (useful on VDI or machines without nested virtualization/GPU).

## Common Mistakes

- **Looking for `https://docs.docker.com/ai/`**: returns 404; the canonical hub URL is `https://docs.docker.com/c/ai/`.
- **Exposing Docker Model Runner API on `0.0.0.0` without auth**: DMR serves OpenAI/Ollama endpoints unauthenticated.
- **Using legacy `cagent` commands on Desktop 4.63+**: renamed to `docker agent`.
- **Running untrusted autonomous agents in plain `docker run` with mounted Docker socket**: use **Docker Sandboxes (`sbx`)** microVMs with explicit `sbx policy` rules instead.
