# Delivery to Dockhand — two branches

Maintainer's decision of 2026-12-08: the scheme of `bowler-hats/runner-ci` (`https://github.com/bowler-hats/runner-ci`, commit f003403), two branches `main` and `deploy`. Shared model: skill `docker-compose-security`, section « Pile suivie par Dockhand depuis Git ».

## Scheme

- `main`: sources, tests, versions in preparation; `.env.example` in the skill's form (to fill in: active empty line; recommended value: `# NAME=value`, same value as `${NAME:-value}` in the compose file).
- `deploy`: written by the CI only, after a successful publication of the browser image; holds the compose file with the browser image pinned by version **and** digest, and a `.env` derived from `.env.example`: every `# NAME=` line becomes active, except the image overrides, named one by one in the script (`KEEP_COMMENTED` of `tools/dotenv.mjs` in runner-ci), which stay commented; secrets empty.
- Dockhand follows `deploy`; its Populate button reads that `.env`; it only stores the values that differ from it, those missing from it and the secrets (to be marked secret by hand), so an unchanged value follows the versions.
- The gateway image (published by OpenClaw) is pinned by version and digest by Renovate (`docker:pinDigests`) in `main`.
- Reasons: the digest of an image built by the repository only exists after the build; Dockhand never sees a missing image; an update = a pull request; same scheme for every repository.
- Ruled out: a single branch with Dockhand reading `.env.example` with active values ("additional environment file", passed to `docker compose --env-file`, read in Dockhand's code, not tried) — two merges per update and an exception to the other repositories.
- Tools: copies of `tools/render-version.mjs`, `tools/dotenv.mjs`, `tools/deploy-branch.sh` from runner-ci (commit f003403) with their tests, until a shared reusable workflow of the organization exists (OC-30). Superseded on 2026-12-10: those shared workflows exist (bowler-hats/.github v0.2.1) and lot 1 uses them (OC-30, closed). A public repository only calls workflows stored in a public repository (docs.github.com, read on 2026-12-08).

## `.env` as Dockhand sees it

Dockhand 1.0.60 code (`https://github.com/Finsys/dockhand`, commit 3c39c8a), read on 2026-12-08 and checked again by a subagent:

- for a Git stack, only name=value pairs reach the interface, in file order; comments and blank lines disappear; the text mode rewrites `NAME=value` without the secrets;
- hence: variables grouped by a **common prefix** (for example `ACCESS_*`, `GATEWAY_*`, `BROWSER_*`, `OTEL_*`) and by their order; prefixes distinct from the `OPENCLAW_*` variables read inside the container; comments in `.env.example` (group title, default, one-line advice) for readers of the repository; no dummy variable as a separator (names: OC-36);
- a secret not marked as such by hand is stored in clear and shown in the text mode (OC-34).

## Build and hosting

- Browser image built on GitHub-hosted runners (Actions minutes free for a public repository: docs.github.com, read on 2026-12-08), published on public GHCR, keyless signature and provenance. The organization's self-hosted runner (runner-ci) serves private repositories only and is not used here.
- On GitHub Free or Team, artifact attestations are only available for public repositories (docs.github.com, "GitHub security features", read on 2026-12-08).
- Renovate and Socket are installed on the organization.
- The real `.env` never goes into git: it lives in Dockhand, the secrets in the maintainer's password manager.
