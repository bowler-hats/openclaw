# openclaw

**A Docker Compose stack to self-host [OpenClaw](https://github.com/openclaw/openclaw) on one host managed by [Dockhand](https://github.com/Finsys/dockhand): the gateway, its CLI, and the agents' browser in a separate, hardened container.**

> **Not usable yet.** The repository is set up; the browser image, its CI and the stack come next.

```mermaid
flowchart LR
  subgraph repo["This repository"]
    main["main: the sources"] --> ci["CI on GitHub-hosted runners"]
    ci --> deploy["deploy: compose and .env"]
  end
  ci --> image["Browser image on GHCR"]
  subgraph host["Your host"]
    dockhand["Dockhand"] --> gateway["Gateway and CLI"]
    dockhand --> browser["Agents' browser"]
    gateway --> browser
  end
  deploy --> dockhand
  image --> browser
```

*The target, not what runs today.*

## Why it exists

OpenClaw publishes an image of its gateway, but none of the browser its agents use in a sandbox. This repository builds that image, and delivers both as one hardened stack.

## What it will do

- **Gateway**: the official image `ghcr.io/openclaw/openclaw`, hardened: read-only root filesystem, all capabilities dropped, no new privileges, memory and process limits.
- **Agents' browser**: OpenClaw's sandbox browser (Chromium under Xvfb, a CDP relay that requires a token, optional noVNC), built from the upstream files at a pinned OpenClaw tag, published on GHCR with signature and provenance.
- **Delivery**: the CI writes the `deploy` branch, which Dockhand follows as a Git stack: images pinned by version and digest, recommended values in `.env`, no secret.

## Before you start

- Every value of an installation (domain, addresses, keys) is a stack variable, set in Dockhand.
- Published as is, with no maintenance commitment to third parties.

## Go further

[Contributions](https://github.com/bowler-hats/.github/blob/main/CONTRIBUTING.md) · [Security](SECURITY.md)

## License

[MIT](LICENSE). The browser image files, once added, come from [OpenClaw](https://github.com/openclaw/openclaw) under the MIT License (Copyright (c) 2026 OpenClaw Foundation); their notice is kept with them.
