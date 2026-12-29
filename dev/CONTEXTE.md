# Context — openclaw

Up to date with lot 8 (2026-12-10): no release yet.

Handover notes for the maintainers. New notes are written in French since 2026-12-24 (the organization's language rule); the earlier ones stay in English.

## Purpose
Docker Compose stack of OpenClaw for a self-hosted host followed by Dockhand: gateway (`openclaw-gateway`), CLI (`openclaw-cli`) and the agents' browser in a separate container; plus the build of OpenClaw's "sandbox browser" image, which upstream does not publish. Step 1: gateway reachable over HTTPS behind the installation's reverse proxy, Claude connected (two profiles, Mistral next), Signal as the channel, separate browser, OpenTelemetry export collected and displayed. No agent on e-mail or on an ERP at this stage; agents' access to a workstation's files comes later (OC-20). End-of-step criteria: local health (`/healthz` answers 200 on the host); UI reachable from the local network and the VPN, refused (403) from the Internet; a model reply to a Signal message; a page opened by the browser container; cost and token counters displayed; persistent folders identified for backup (OC-40).

## Savoir
- Public repository conventions, language rule, installation values, handover, attribution: `CLAUDE.md` (2026-12-10), `README.md` (2026-12-08) ; vérifié 10/12/2026
- OpenClaw in Docker: images and tags, container user, read-only root and capabilities, write paths, persistent folders, setup, reverse proxy, telemetry, memory provider: `dev/studies/openclaw-docker.md` (2026-12-08) ; vérifié 08/12/2026
- Agents' browser: sandbox browser image, CDP relay, SSRF policy, `cdpUrl`, `DOCKER-USER`, images ruled out: `dev/studies/browser.md` (2026-12-08) ; vérifié 08/12/2026
- Claude auth profiles, profile order, API key name, billing, ACP; Signal channel, `signal-cli`, pairing, other channels: `dev/studies/claude-and-signal.md` (2026-12-08) ; vérifié 08/12/2026
- Delivery to Dockhand: `main` and `deploy` branches, runner-ci tools, `.env` as Dockhand reads it, variable prefixes, hosted runners, attestations: `dev/studies/dockhand-delivery.md` (2026-12-10) ; vérifié 10/12/2026
- Workstation files for agents: headless node, file MCP servers per scope: `dev/studies/workstation-files.md` (2026-12-08) ; vérifié 08/12/2026
- Versions and merges with the starter kit's tools (changie fragments, `tools/pret.sh` and its settings, which paths take a version): `tools/pret.conf`, `.changie.yaml` (2026-12-10) ; vérifié 10/12/2026
- Organization's rules as applied here: merge by the session at green except sensitive pull requests, common check called by `check`: `CLAUDE.md`, `.github/workflows/check.yml` (2026-12-10) ; vérifié 10/12/2026

## Decisions
The maintainer's, 2026-12-08, unless stated otherwise.
- One repository, public from the start: the stack and the browser image, built on GitHub-hosted runners and published on public GHCR (confirmed in lot 0; on GitHub Free or Team, provenance attestations only exist for public repositories). MIT License, like OpenClaw (lot 0).
- Language: everything in English (README, `CLAUDE.md`, `dev/` notes, code comments, compose and `.env.example` comments, commit messages, pull requests), except what the handover tools read in French. Replaced on 2026-12-24 by the organization's language rule (`CLAUDE.md`, `Language case: international`): the detail of pull requests and new `dev/` notes are in French.
- OpenClaw runs in Docker on the host. Claude Desktop and Claude Code stay on the workstation for heavy development and long conversations. No GPU on the host for now.
- UI access: HTTPS through the installation's reverse proxy (TLS termination, source filtering: local network and VPN only); gateway port published on the host's address as well as on `127.0.0.1` (form: OC-43); Docker bypassing ufw for published ports, the source is limited to the proxy by a `DOCKER-USER` rule set by a systemd unit started after Docker (lot 3, OC-10). The proxy → host hop stays plain HTTP on the local network, limited by that rule. Every value (domain, addresses) is a variable.
- Claude: two profiles, subscription (`setup-token`) and API key of a linked Console organization; split per agent (OC-5); overflow for some agents only, chosen at their creation (`dev/studies/claude-and-signal.md`). Connection order: Claude, then Mistral, then OVHcloud later; the main provider in the long run is open (OC-7).
- Channel: Signal, on a dedicated number of the maintainer. Telegram and WhatsApp ruled out.
- Agents' browser included from the start (monitoring, research, scraping; a browser driven by Claude is expensive within its plan): separate container, OpenClaw's official "sandbox browser" image built by this repository (option A, Chromium); `-browser` inside the gateway refused.
- Hosting: GitHub, organization `bowler-hats`; every installation value is a variable, examples in `example.com` (RFC 2606) and `192.0.2.x` (RFC 5737); default folder `/docker/openclaw/<service>`.
- Delivery: runner-ci's scheme, two branches `main` and `deploy`, `deploy` written by the CI only (`dev/studies/dockhand-delivery.md`); since 2026-12-10 through the organization's shared workflows (`release/README.md` of bowler-hats/.github) rather than copies of runner-ci's tools.
- Compose: the stack variables (Dockhand) carry the interpolated values; only the `env_file:` directive is ruled out. Rules: skill `docker-compose-security`.
- OpenTelemetry on, with what it takes to use and display the data; where: OC-4.
- `host.docker.internal` kept but off by default: `extra_hosts: ["host.docker.internal:${<variable>:-192.0.2.1}"]` (documentation address, unreachable), `host-gateway` in the variable to turn it on (variable name: OC-36).
- Gateway memory limit: `mem_limit` as a variable, default 4g (≈ 1.1 GiB idle; the browser trial ran at 2g), reviewed against measured peaks (OC-38). Browser container limits: OC-37.
- Agents allowed to work on the workstation's files, with folders restricted per agent on the fly; same requirement for the browser (`dev/studies/workstation-files.md`, OC-20).
- Published image: signature and provenance in any case; no maintenance commitment to third parties.
- Decided by Claude, not disputed: telemetry to OpenClaw off by default in the compose file (`OPENCLAW_NO_AUTO_UPDATE=1`, `DO_NOT_TRACK=1`, `CLAWHUB_DISABLE_TELEMETRY=1`), reversible through the variables.
- Merge (organization's rule, 2026-12-08, applied in lot 7): a session squash-merges a pull request at green after a fresh review; a sensitive one (new capability, weakened check) waits for the maintainer's word. The `check` job calls the organization's common check at a pinned commit of `bowler-hats/.github`; lot 1 adds its own tests to it.
- Handover: tools installed per session from the maintainers' skills and ignored by git (same scheme as runner-ci). First commit straight on `main`; then every change through a pull request, merged by squash; handover blocks `Relecture:`, `Constats:`, `Registre:` and `Savoir:` in the pull request body (keywords in French as `CLAUDE.md` lists them); no `LIVRABLES` in `passation.conf`.

## Pitfalls
- OpenClaw's SSRF policy also blocks a private `cdpUrl`; Chromium refuses a `Host` header that is neither an IP nor `localhost` (`dev/studies/browser.md`).
- An API key named `ANTHROPIC_API_KEY*` is offered to every agent (`dev/studies/claude-and-signal.md`).
- With no profile order set, OpenClaw switches from the subscription to the API key by itself.
- Memory embeddings: OpenAI by default; set before first use (OC-26).
- Public repository: the whole history is public from the first commit; a leak can only be removed by rewriting it.

## State
- Lot 0: repository set up (notes, backlog, lot 1 specification). No code, no image.
- Lot 7: merge instruction aligned on the organization's rule; `check` workflow (organization's common check only, no own tests yet).
- Lot 8: starter kit files (`.npmrc`, agent settings), versions by changie and `tools/pret.sh`, `check` calling the common and version checks of `bowler-hats/.github` (pinned commit: `.github/workflows/check.yml`). No release workflow yet: lot 1 calls the organization's shared workflows (version, image, delivery).
