# ghcr login Action

A GitHub Action that logs the runner into [ghcr.io](https://ghcr.io) using the
workflow's built-in `GITHUB_TOKEN`. Authenticated pulls get a much higher rate
limit than anonymous ones, which fixes intermittent `denied` / rate-limit
failures when a Docker build `FROM`s a public ghcr image (e.g.
`ghcr.io/astral-sh/uv`) on shared-IP runners.

No PAT or secret is required: a valid token is enough to pull a public
cross-org image at the authenticated limit. `packages: read` is only needed if
the job also pulls a **private** ghcr image.

## Usage

Add the step after checkout (when one is needed) and before any step that
builds or pulls a Docker image:

```yaml
permissions:
  contents: read

jobs:
  build:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v6

      - name: Log in to ghcr.io
        uses: oxidian/actions/ghcr-login@main

      - name: Build image
        run: docker buildx build .
```

The action needs no inputs — it reads `github.token` and `github.actor`
automatically.

## How It Works

1. Reads the workflow `GITHUB_TOKEN` and the triggering actor into environment
   variables (env-indirection keeps it injection-safe / zizmor-clean).
2. Pipes the token to `docker login ghcr.io --password-stdin`.

Subsequent `docker buildx build` / `docker compose --build` pulls in the same
job then authenticate as the runner, using the higher rate limit.
