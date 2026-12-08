# OpenClaw in Docker — facts gathered

Gathered on 2026-12-08 from OpenClaw's documentation, its repository (`https://github.com/openclaw/openclaw`, commit 0751e74 of 2026-12-08, tag `v2026.12.4`), the `ghcr.io` registry and Context7, and by a trial in a virtual machine (Docker 29.10.1). Version names and tags: check again before configuring.

## Images

- Official images: `ghcr.io/openclaw/openclaw` or `openclaw/openclaw`. Version tags (e.g. `2026.9.3`), `latest`, `extended-stable`; variants `-slim` and `-browser` (Chromium included). Pin a version, never `latest`.
- Latest stable on 2026-12-08: `2026.12.4` (git tag of 2026-12-06, image built on 2026-12-06). `-slim` has the same digest as the standard image (`sha256:390647b0…`) in 2026.12.4. `-browser`: 1.16 GB compressed against 0.67 GB. `extended-stable` points to `2026.10.35` (previous-month line). Betas: `2026.12.6-beta.x`. Immutable tags: plain version or dated version `-rYYYYMMDD` (weekly rebuild for Debian fixes).
- The image runs as `node`, UID/GID 1000 (Dockerfile, official Kubernetes manifest): host folders owned by `1000:1000`, mode 700.

## Official compose file

- Two services: `openclaw-gateway` (`node dist/index.js gateway`, healthcheck, ports 18789 gateway, 18790 bridge, 3978 MS Teams; drops NET_RAW and NET_ADMIN, `no-new-privileges`, adds `host.docker.internal`) and `openclaw-cli` (shares the gateway's network, interactive TTY, one-off commands with `docker compose run --rm openclaw-cli <command>`).
- `openclaw-cli` needs `network_mode` **and** `pid: "service:openclaw-gateway"` (otherwise configuration writes are refused); no `init` on it.
- Fate of each element in this stack: `env_file` and `build: .` removed; OpenTelemetry variables kept; `host.docker.internal` kept, off by default; claude.ai cookie variables (`CLAUDE_AI_SESSION_KEY`, `CLAUDE_WEB_SESSION_KEY`, `CLAUDE_WEB_COOKIE`) left out: a site session cookie (access to the whole account), only used to display the subscription quota.

## Hardening

- `read_only` + `cap_drop: [ALL]` officially supported (the repository's Kubernetes manifest runs with `readOnlyRootFilesystem`, `drop: ALL`, non-root) and confirmed by the 2026-12-08 trial: gateway `healthy`.
- Write paths to cover: `/tmp` (tmpfs; Node compile cache, activation marker); `XDG_CACHE_HOME` (private SQLite snapshots), put on the state volume: `/home/node/.openclaw/.cache`; sibling folder `/home/node/.openclaw.update-captures` (state copies before a Doctor repair, they hold credentials; without it Doctor warns and goes on). State locks live under the state folder.
- Trial setup: `read_only`, tmpfs `/tmp`, `cap_drop: ALL`, `no-new-privileges`, `pids_limit 512`, `mem 2g`, state / secrets / `.openclaw.update-captures` volumes, `--init`.
- Resources: official manifest requests 512 Mi, limit 2 Gi, 1 CPU; measured ≈ 1.1 GiB idle on 2026-12-08 (limit review: OC-38).
- Startup message: "Agent exec isolation unavailable: requires Delegate=yes … (systemd 254+)", not blocking.

## Persistent folders

- `/home/node/.openclaw` (state and configuration), `/home/node/.openclaw/workspace` (workspace, Markdown memory), `/home/node/.config/openclaw` (auth profile secrets, mounted from a folder separate from the state). Mount whole folders, not files. The sibling `/home/node/.openclaw.update-captures` (see Hardening) holds credentials too. Backup list: OC-40.
- Tokens saved by `openclaw models auth`: each agent's auth store (`~/.openclaw/agents/<agentId>/agent/openclaw-agent.sqlite`, under the state folder).

## Setup

- `onboard --mode local --no-install-daemon`, then `config set`: `gateway.mode=local`, `gateway.bind=lan`, `gateway.controlUi.allowedOrigins`. Health: `curl -fsS http://127.0.0.1:18789/healthz`. The `OPENCLAW_GATEWAY_TOKEN` token protects the gateway.
- `gateway.bind=lan` is still needed in the container even with a port published on the host's `127.0.0.1`.
- Control UI over plain HTTP on the local network: works (device identity signed in pure JS), but the shared token travels in clear; a browser on the local network is approved once (`devices approve`), a connection through `localhost` is approved by itself after the token.
- Behind a reverse proxy that terminates TLS: `gateway.trustedProxies` = the proxy's address, `gateway.controlUi.allowedOrigins` = the public origin, both as variables substituted in the configuration. The gateway sends a `tick` every 15 s (`tickIntervalMs: 15000`, doc `gateway/protocol/handshake.md`): set the proxy's read and send timeouts above it, and let WebSocket through.
- Official mobile app (iOS, Android) over `wss://`: full access (the restricted mode only applies to plain `ws://`). iOS notifications of the App Store build go through a relay hosted by OpenClaw (`ios-push-relay.openclaw.ai`). OpenClaw.app (macOS) requires macOS 26.2.

## Telemetry to OpenClaw

- Doc `gateway/telemetry.md`: daily update check on by default (version, OS, Node, architecture), recorded with an approximate location derived from the IP by Cloudflare (country, region, city, time zone), even with `DO_NOT_TRACK`. Full opt-out: `OPENCLAW_NO_AUTO_UPDATE=1` (or `update.checkOnStart: false`). Feature statistics off by default (`DO_NOT_TRACK=1`). ClawHub: `CLAWHUB_DISABLE_TELEMETRY=1`.
- The OpenTelemetry export only goes to the configured collector, without prompt or reply text by default (`diagnostics.otel.captureContent` unset).

## Memory and providers

- Memory: the key is `memory.search.provider` (per-agent override: `agents.entries.*.memory.search`), no longer `agents.defaults.memorySearch.provider`. Providers: openai (default), mistral, ollama, `local` (GGUF), openai-compatible, etc. OpenAI embeddings are only sent if an OpenAI key is configured. Set it **before** first use.
- Mistral: variable `MISTRAL_API_KEY`.
