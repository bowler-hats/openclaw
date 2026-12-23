# Backlog — openclaw

Up to date with lot 8 (2026-12-10): no release yet.

The only list of what is left to do, check, decide or watch (skill `passation`). A line never disappears: its status becomes `fait vX.Y.Z`, `fait DD/MM : …`, `abandonné : reason` or `fusionné → ID`, and the change that closes it moves it to the top of `dev/AVANCEMENT-clos.md` once its lot is no longer open; an id exists once across both files. Column headers, statuses and keywords stay in French: the handover tools read them. Priorities: P0 security or loss, P1 skews a decision, P2 reliability, P3 comfort, P4 when convenient, V watch. No installation value here (public repository): such values live in the stack variables and outside the repository.

## Carte des fichiers

| File | Role |
|---|---|
| `dev/AVANCEMENT.md` | source: the only to-do list, lots table |
| `dev/AVANCEMENT-clos.md` | archive: closed backlog lines, newest first |
| `dev/CONTEXTE.md` | source: purpose, knowledge index, decisions, pitfalls, state |
| `dev/studies/` | detail: facts gathered and trials, indexed by the « Savoir » section of the context |
| `dev/lots/` | detail: lot specifications |
| `README.md`, `SECURITY.md`, `CLAUDE.md`, `LICENSE` | source: presentation, reporting, session instructions, license |
| `passation.conf`, `.gitignore`, `renovate.json`, `.npmrc`, `.claude/settings.json` | source: tooling (Renovate extends the organization's preset; npm and agent settings of the starter kit) |
| `CHANGELOG.md`, `.changie.yaml`, `.changes/`, `tools/changie.sh`, `tools/pret.sh`, `tools/pret.conf` | source: versions computed by changie, written in the pull request by `tools/pret.sh` (starter kit) |
| `.github/workflows/check.yml` | source: the `check` of pull requests (organization's common check) |

## Lots

| Lot | Items | Type and review | Fichiers | Prérequis | Statut |
|---|---|---|---|---|---|
| 0 | OC-1 à OC-3 | repository setup; targeted review (Sonnet) | every file of the first commit | — | fait 08/12 : repository set up, first commit on `main` ; arrivé : `CLAUDE.md` |
| 1 | browser image, CI, `deploy` branch, runner-ci tools | minor, first version; targeted review (Sonnet) | `images/`, `.github/`, `tools/`, `tests/`, `renovate.json`, `package.json`, `package-lock.json`, `VERSION`, `CHANGELOG.md`, `README.md`, `SECURITY.md`, `CLAUDE.md`, `.gitignore` | OC-21 | préparé : `dev/lots/1-browser-image.md` |
| 2 | compose file and `.env.example`; OC-13, OC-14, OC-36, OC-37, OC-43 | minor; targeted review (Sonnet) | `docker-compose.yml`, `.env.example` | lot 1, OC-4 | proposé |
| 3 | host: folders `1000:1000` mode 700, systemd unit of the `DOCKER-USER` rule, ufw (generic files in the repository, values in variables); OC-10, OC-11, OC-15, OC-40 | minor; targeted review (Sonnet) | `host/` | lot 2 | proposé |
| 4 | Signal channel; OC-18, OC-39 | minor; targeted review (Sonnet) | `docker-compose.yml`, `.env.example` | lot 2 | proposé |
| 5 | OpenTelemetry, collection and display; OC-28, OC-38 | minor; targeted review (Sonnet) | `docker-compose.yml`, `.env.example` | lot 2, OC-4 | proposé |
| 6 | first agents and providers; OC-5, OC-16, OC-17, OC-22 à OC-27, OC-29, OC-35 | minor; targeted review (Sonnet) | OpenClaw configuration without secrets | lot 2 | proposé |
| 7 | OC-44 | organization rules: merge instruction, `check` workflow; targeted review (Opus) | `CLAUDE.md`, `.github/workflows/check.yml`, `dev/` | — | fait 10/12 : merge instruction aligned on the organization's rule, `check` calls the common check ; arrivé : `CLAUDE.md`, `.github/workflows/check.yml` |
| 8 | OC-46, OC-30 | organization rules in the repository (starter kit files, versions by changie, check pinned with its version tag); targeted review (Sonnet) | `.npmrc`, `.claude/`, `.changie.yaml`, `.changes/`, `CHANGELOG.md`, `tools/`, `.github/workflows/check.yml`, `.gitignore`, `CLAUDE.md`, `dev/` | lot 7 | fait 10/12 : starter kit files and changie in place, release workflow left to lot 1 ; arrivé : `tools/pret.sh`, `.changie.yaml` |

## Lines

### Decisions

| ID | P | What | Who | Lot | Statut |
|---|---|---|---|---|---|
| OC-4 | P1 | OpenTelemetry collector and display: inside the stack, or reuse of an existing Prometheus and Grafana (OTLP intake: OC-12) | maintainer | — | ouvert: prerequisite of lots 2 and 5 |
| OC-5 | P2 | Split of the agents between the subscription profile and the API profile; agents allowed to overflow from one to the other | maintainer | 6 | ouvert: when the agents are created |
| OC-6 | P3 | Claude subscription plan to review against the API credit actually used (values outside the repository) | maintainer | — | ouvert: after the first cost readings (lot 5) |
| OC-7 | P2 | Main provider in the long run: Mistral or OVHcloud (OC-23, OC-24) | maintainer | — | ouvert |
| OC-8 | P1 | E-mail and ERP handed or not to an EU provider (maintainer's criterion: no e-mail data sent to a SaaS AI) | maintainer | — | ouvert: outside step 1 |
| OC-9 | P3 | Small models on the host's CPU alone, as a trial | maintainer | — | ouvert: maybe |
| OC-20 | P2 | Agents' access to the workstation's files, folders restricted per agent (`dev/studies/workstation-files.md`) | Claude | — | ouvert: to design after step 1 |

### Checks

| ID | P | What | Who | Lot | Statut |
|---|---|---|---|---|---|
| OC-10 | P0 | Host firewall: `DOCKER-USER` rule (gateway source limited to the reverse proxy; browser without local network access), ufw; current state to check (values outside the repository) | Claude, maintainer | 3 | ouvert: in place before the gateway port is published on the host's address (OC-43) |
| OC-11 | P2 | Docker's firewall backend on the host: `iptables` or `nftables` | maintainer | 3 | ouvert |
| OC-12 | P2 | Does the existing Prometheus accept OTLP (Prometheus 3) | maintainer | — | ouvert: to know before OC-4 |
| OC-13 | P2 | Browser on the host: the distribution's AppArmor against Chromium without its internal sandbox | Claude | 2 | ouvert |
| OC-14 | P2 | Gateway `pids_limit` (512 proposed) at first start | Claude | 2 | ouvert |
| OC-15 | P2 | Source address seen by the reverse proxy for internal clients: confirm it is the network's default gateway (value outside the repository) | maintainer | 3 | ouvert |
| OC-16 | P1 | Per-agent SecretRef mechanism for the API key (`models status --probe`) | Claude | 6 | ouvert |
| OC-17 | P2 | Key name of the shared memory: `memorySearch.extraPaths` or under `memory.search` | Claude | 6 | ouvert |
| OC-18 | P1 | No Signal account active on the dedicated number before registering it with `signal-cli` | maintainer | 4 | ouvert |
| OC-21 | P0 | GitHub settings: squash merge only; `main` protected (pull request and `check` required by the organization's rulesets, no bypass) and `deploy` (written by the CI only); workflow token read-only, permissions per job; Dependabot and malware alerts; code scanning (default setup, once there is code); secret scanning and push protection; private vulnerability reporting; GHCR package public after the first publication (born public in runner-ci, to check) | maintainer | — | ouvert: prerequisite of lot 1 (settings are the maintainer's gestures, never a session's) |

### Stack design

| ID | P | What | Who | Lot | Statut |
|---|---|---|---|---|---|
| OC-36 | P2 | Stack variable names and group prefixes (`ACCESS_*`, `GATEWAY_*`, `BROWSER_*`, `OTEL_*` or other), including the `host.docker.internal` switch and the Claude API key (`OC_CLAUDE_API_KEY` planned) | Claude | 2 | ouvert |
| OC-37 | P2 | Browser container limits (`mem_limit`, `pids_limit`; 55 to 315 MiB measured) | Claude | 2 | ouvert |
| OC-38 | P3 | Gateway `mem_limit` (default 4g) to review against the peaks measured by OpenTelemetry | Claude | 5 | ouvert |
| OC-39 | P2 | Form of `signal-cli`: native, or container `bbernhard/signal-cli-rest-api` in `MODE=json-rpc` | Claude | 4 | ouvert |
| OC-40 | P1 | Persistent folders identified for backup (end-of-step criterion) | Claude | 3 | ouvert |
| OC-43 | P2 | Gateway port published both on the host's address and on `127.0.0.1`: with `127.0.0.1` as the default of the first, the two bindings collide; pick the form (for example an empty default that turns the host binding off) | Claude | 2 | ouvert |

### Follow-ups

| ID | P | What | Who | Lot | Statut |
|---|---|---|---|---|---|
| OC-19 | P4 | Ask OpenClaw to publish the "sandbox browser" image (issue on the upstream repository) | maintainer | — | ouvert: if wanted |
| OC-41 | P3 | Skill sources (outside this repository): (the language rule part is done: it lives in the organization's shared kit, OC-47) section « Pile suivie par Dockhand depuis Git » of `docker-compose-security` to report into its sources (OC-3) | maintainer, Claude | — | ouvert: in the skills source repository |
| OC-45 | P3 | Renovate in this repository, extending the organization's preset; it should also advance the pinned commits of the shared workflows in `.github/workflows/check.yml` | Claude | — | en cours : the Dependency Dashboard of 2026-12-10 listed only the runner image, so a bare commit pin is not read; pinned with its version tag in a comment in lot 8: to read in the dashboard after that merge |

### Claude's recommendations, not validated

| ID | P | What | Who | Lot | Statut |
|---|---|---|---|---|---|
| OC-22 | P3 | Default model DeepSeek V4.1 Flash; GLM-5.3 for agent tasks on the terminal (Terminal-Bench 4.0: 42 % against 27 %); Kimi ruled out (priced like Claude Sonnet) | maintainer | 6 | ouvert: to submit in lot 6, figures from October to December 2026 to check again |
| OC-23 | P3 | Mistral: EU endpoint `api.eu.mistral.ai` (+10 %, the only one that guarantees the processing location; the only tool type it supports there is function calling); zero retention to request from support (otherwise 30 days); API reserved to businesses since 2026-08-05, prepaid pay-as-you-go | maintainer | 6 | ouvert: to submit in lot 6 |
| OC-24 | P3 | OVHcloud: zero retention by default, DeepSeek Flash at the same price as Mistral, no GLM | maintainer | 6 | ouvert: to submit with OC-7 |
| OC-25 | P3 | No ClawHub skill (malicious skills reported) | maintainer | 6 | ouvert: to submit in lot 6 |
| OC-26 | P3 | Memory embeddings: `memory.search.provider` set to Mistral, Ollama, `local` (GGUF on the host's CPU, nothing leaves) or an OpenAI-compatible endpoint, before first use | maintainer | 6 | ouvert: to submit in lot 6 |
| OC-27 | P3 | Shared memory ("who the maintainer is, projects, infrastructure"): Markdown folder versioned in a private git repository, read by OpenClaw (key: OC-17) and by Claude Desktop/Code through a file MCP server | maintainer | 6 | ouvert: to submit in lot 6 |
| OC-28 | P3 | OpenTelemetry export: `openclaw.cost.usd` and `openclaw.tokens` per provider and per model, to measure the API spend that would justify a GPU | maintainer | 5 | ouvert: to submit in lot 5 |

### Watch

| ID | P | What | Who | Lot | Statut |
|---|---|---|---|---|---|
| OC-29 | V | Claude billing: the help article excludes "third-party application usage billed through linked billing" without defining the term or naming OpenClaw (`dev/studies/claude-and-signal.md`) | maintainer | 6 | ouvert: signal = API credit balance after a first call with the key |
| OC-31 | V | Prompt injection unsolved: the browser visits hostile pages (first vector); future agents on e-mail and ERP read-only, with no outbound access | Claude | — | ouvert: signal = any agent given a write tool or outbound access |
| OC-32 | V | The UI must never answer from the Internet (403 at the reverse proxy): the gateway controls the agents and, later, the workstation's files | maintainer | — | ouvert: signal = any change of the proxy, of the published port or of the `DOCKER-USER` rule (check the 403 again) |
| OC-33 | V | Public repository: every diff, commit message and pull request body read against the list of private values, kept outside the repository | Claude | — | ouvert: at every pull request |
| OC-34 | V | Dockhand 1.0.60: a secret not marked by hand is stored in clear and shown in the text mode | maintainer | — | ouvert: signal = any secret variable added to the stack |
| OC-35 | V | Mistral has changed its terms every one to two months since summer 2026: keep OpenClaw on the OpenAI-compatible API, to switch provider with an address and a key | Claude | 6 | ouvert: signal = new Mistral terms, or a provider switch |
