# Agents' browser — choice and trial

Maintainer's decision of 2026-12-08: separate container, OpenClaw's official "sandbox browser" image built by this repository (option A). Trial in a virtual machine on 2026-12-08 (Docker 29.10.1, gateway `ghcr.io/openclaw/openclaw:2026.12.4`). Sources: repository `https://github.com/openclaw/openclaw` at commit 0751e74, doc `tools/browser-linux-troubleshooting.md`, `src/agents/sandbox/browser.ts`.

## Chosen image (option A)

- Upstream Dockerfile `scripts/docker/sandbox/Dockerfile.browser`, taken at a pinned tag; **not published** on ghcr, to be built. The doc only presents it as a local build from the source repository ("The npm package does not include the browser Dockerfile or entrypoint"); no official reason for not publishing it found on 2026-12-08.
- Contents: Debian trixie, Chromium (Debian package, not Chrome), Xvfb, x11vnc/noVNC; CDP relay that requires a token (`OPENCLAW_BROWSER_CDP_AUTH_TOKEN`; 401 without it, checked) and filters the source (`OPENCLAW_BROWSER_CDP_SOURCE_RANGE`); non-root user `sandbox`; Chromium windowed in Xvfb (sites see the user agent of a regular Chrome) or headless; noVNC (port 6080, password) to watch the browser and solve an anti-bot challenge by hand.
- Extra required variables: `OPENCLAW_BROWSER_CDP_PORT` (the relay crashes without it); `OPENCLAW_BROWSER_NO_SANDBOX=1` (the script starts Chromium with `--no-zygote`, incompatible with its internal sandbox; OpenClaw sets `NO_SANDBOX=1` itself when it starts this container).
- Chromium updates = rebuild the image (Debian package). Chrome instead of Chromium would mostly add proprietary video formats and DRM, at the cost of a gap with the official Dockerfile.
- Firefox excluded by OpenClaw: driven through CDP, Chromium-family browsers only (`browser.executablePath`).
- Upstream license MIT ("Copyright (c) 2026 OpenClaw Foundation", upstream `LICENSE`, read on 2026-12-08): the Dockerfile and its entrypoint keep their notice.

## Trial of 2026-12-08

- Setup: hardened gateway (see `dev/studies/openclaw-docker.md`) and separate browser container, same hardening, on a dedicated bridge network; OpenClaw profile `browser.profiles.<name>.cdpUrl`.
- Results: gateway `healthy`; `browser open` then `browser snapshot` on a test page → page tree rendered; navigation to another private address (RFC 1918) **refused** by OpenClaw's SSRF policy. Windowed + noVNC under full hardening: OK.
- Trial image built without `fonts-noto-cjk` and `git` (a difference from the official one, no effect on the trial).
- Measured memory: browser 55 to 315 MiB depending on the image (limits: OC-37); gateway ≈ 1.1 GiB idle (OC-38).

## Pitfalls found

- The SSRF policy also blocks a private `cdpUrl` address: add the browser container's address to `browser.ssrfPolicy.allowedHostnames`.
- Chromium refuses a `Host` header that is neither an IP nor `localhost` ("Host header is specified and is not an IP address or localhost"): `cdpUrl` by the container's **fixed IP** on the stack network (`ipv4_address`), not by service name.
- Key `color` refused in a browser profile (invalid configuration).

## Isolation

- Chromium without its internal sandbox: isolation relies on the container (hardening and network).
- The container must reach the Internet but **not** the local network (a booby-trapped page can make the browser call local addresses): a `DOCKER-USER` rule denies private ranges to the browser's subnet, except the gateway.

## Ruled out

- `chromedp/headless-shell`: root, CDP without authentication, no window or display.
- browserless: SSPL license, not free software.
- `-browser` inside the gateway: refused by the maintainer.
- Third-party images: `tolkonepiu/claw-images` (the most structured, archived on 2026-11-21), `coollabsio/openclaw-browser` (no source given, updated ≈ 10 months ago, `latest` only); `linuxserver/chromium` is a Chromium desktop over KasmVNC for a human (no CDP driving planned; their base often needs `seccomp=unconfined`); the "LinuxServer.io style" OpenClaw image is unofficial and is about the gateway.
