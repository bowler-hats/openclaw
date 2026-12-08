# openclaw

Docker Compose stack to self-host [OpenClaw](https://github.com/openclaw/openclaw) on one host managed by [Dockhand](https://github.com/Finsys/dockhand): the gateway, its CLI, and the agents' browser in a separate, hardened container.

**Status: not usable yet.** The repository is set up; the browser image, the CI and the stack come next.

- **Gateway**: official image `ghcr.io/openclaw/openclaw`, pinned by version and digest, hardened (read-only root filesystem, all capabilities dropped, no new privileges, memory and process limits).
- **Agents' browser**: OpenClaw's sandbox browser image (Chromium under Xvfb, CDP relay that requires a token, optional noVNC), which OpenClaw does not publish; built here from the upstream files at a pinned OpenClaw tag on GitHub-hosted runners, and published on GHCR with signature and provenance.
- **Delivery**: the CI writes the `deploy` branch (compose with images pinned by version and digest, `.env` with the recommended values and no secret), which Dockhand follows as a Git stack. Every value of an installation (domain, addresses, keys) is a stack variable.

Published as is, with no maintenance commitment to third parties.

## License

[MIT](LICENSE). The browser image files, once added, come from [OpenClaw](https://github.com/openclaw/openclaw) under the MIT License (Copyright (c) 2026 OpenClaw Foundation); their notice is kept with them.
