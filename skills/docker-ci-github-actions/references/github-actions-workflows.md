# GitHub Actions Docker Workflow Templates

Source: [Build with GitHub Actions](https://docs.docker.com/build/ci/github-actions/).

## 1. Docker GitHub Builder (Recommended Default)

Zero-boilerplate reusable workflow with native multi-platform distribution, GHA caching, metadata, and OIDC signing:

```yaml
name: Build and Publish

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:

jobs:
  docker:
    uses: docker/github-builder/.github/workflows/build.yml@v1
    permissions:
      contents: read
      packages: write
      id-token: write # enables OIDC signing (sign: auto)
    with:
      meta-images: ghcr.io/${{ github.repository }}
      platforms: linux/amd64,linux/arm64
      distribute: true
      cache: true
      cache-mode: max
      cache-scope: app
      push: ${{ github.event_name != 'pull_request' }}
```

## 2. Individual Actions (Custom Steps, GHCR, GHA Cache, Attestations)

```yaml
name: Container CI

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:

permissions:
  contents: read
  packages: write
  # Add `id-token: write` only if signing images with Cosign/OIDC

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout (only needed if earlier steps modify files)
        uses: actions/checkout@v6

      - name: Set up QEMU (omit if cross-compiling with $BUILDPLATFORM)
        uses: docker/setup-qemu-action@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Log in to GHCR
        if: github.event_name != 'pull_request'
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=sha

      - name: Build and push
        uses: docker/build-push-action@v7
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          annotations: ${{ steps.meta.outputs.annotations }}
          cache-from: type=gha
          cache-to: type=gha,mode=max,ignore-error=true
          provenance: ${{ github.event_name != 'pull_request' && 'mode=max' || 'false' }}
          sbom: ${{ github.event_name != 'pull_request' }}
```

## 3. Passing Secrets Safely in `build-push-action@v7`

```yaml
      - name: Build with build-time secrets
        uses: docker/build-push-action@v7
        with:
          context: .
          push: false
          secret-envs: |
            NPM_TOKEN=RUNNER_NPM_TOKEN
          secret-files: |
            aws_creds=./.aws-creds
```
