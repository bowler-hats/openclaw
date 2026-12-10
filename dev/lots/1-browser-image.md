# Lot 1 — browser image, CI, `deploy` branch

Type: minor, first version of the repository. Review: targeted, Sonnet (`passation` scale), plus `actionlint` and `zizmor` on the workflows. One pull request, opened as a draft from the start.

## Purpose

Build OpenClaw's "sandbox browser" image (option A, `dev/studies/browser.md`) on GitHub-hosted runners, publish it on GHCR with signature and provenance, and set up the chain that will write the `deploy` branch (`dev/studies/dockhand-delivery.md`). The compose file and `.env.example` come in lot 2: this lot sets up and tests the chain on test files; the first real write of `deploy` follows the first version that carries a compose file.

## Prerequisites

- OC-21: at least squash merge only and a read-only workflow token before this lot's pull request; `deploy` protected before the branch is first written.
- Pinned OpenClaw tag: `v2026.12.4` on 2026-12-08; check the latest stable again at the start of the lot (`git ls-remote --tags https://github.com/openclaw/openclaw`).

## Scope

Update of 2026-12-10 (lot 8, OC-30 closed): the organization's shared workflows replace the copies of runner-ci's tools and checks named below. Versions come from changie and `tools/pret.sh` (no `VERSION` file, no `tools/check-version.sh`); the image is built, scanned, published and attested by `image-build.yml`, `image.yml` and `image-scan.yml`, the `deploy` branch written by `deliver.yml`, in the order of `release/README.md` of bowler-hats/.github. Rewrite the bullets below at the start of the lot; the `release` workflow, which asks for write permissions, makes that pull request sensitive.

- `images/browser/`: `Dockerfile.browser` and its entrypoint taken as they are from upstream at the pinned tag (`scripts/docker/sandbox/`), copyright notice and MIT License kept (upstream license file next to them, or at the head of the files); any change from upstream written and justified in the file.
- CI (`.github/workflows/`): build on `ubuntu-latest`, vulnerability scan of the image, publication on `ghcr.io/bowler-hats/<name to settle>` on merge only, keyless signature and provenance attestation (and SBOM if cheap), permissions dropped at the top (`permissions: {}`) and granted per job, actions pinned by digest, `persist-credentials: false`. Model: runner-ci's `.github/workflows/ci.yml` (commit f003403). Every job of the pull request CI goes into the `needs` of the `check` job of `.github/workflows/check.yml` (lot 7), the repository's own tests as a `tests` job.
- Tools copied from runner-ci (commit f003403) with their tests: `tools/render-version.mjs`, `tools/dotenv.mjs`, `tools/deploy-branch.sh`, and for the scan `tools/trivy.sh` and `tools/trivy-ignore.rego`; adapted to the image name and to `KEEP_COMMENTED`.
- Handover checks from runner-ci: `tests/handover.test.mjs` and `tools/check-version.sh`, adapted to this repository: the notes' header line becomes « Up to date with étiquette **vX.Y.Z** » once `VERSION` exists (the form `CONTEXTE_MOTIF` of `passation.conf` reads), and the test's minimum number of closed lines (10 in runner-ci) fits this archive (3 lines at lot 0).
- `VERSION`, `CHANGELOG.md` (two-sentence entry, at most 550 characters), `renovate.json` (runner-ci's model; the upstream image of the Dockerfile followed by Renovate), `package.json` and its lock file (test dependencies, as in runner-ci), `.gitignore` (`node_modules/` and build outputs), `CLAUDE.md` (the test commands added to its "Verify" line), `SECURITY.md` and `README.md` updated (attribution, published image).

## To settle within the lot

- Name of the published image and form of its tag (repository version, OpenClaw tag, or both).
- Vulnerability scan: Trivy as in runner-ci, with the same handling of findings.

## Acceptance criteria

Checked by the reviewer in a fresh context, each with its proof:

1. The image builds from the upstream files at the pinned tag; `diff` against upstream empty or limited to the written changes.
2. The CI of a pull request builds and scans the image without publishing anything; publication only happens on merge into `main`.
3. The published image pulls without credentials; its signature and provenance verify (`gh attestation verify` or `cosign verify`), command and output in the pull request.
4. The `deploy` chain produces, from a test compose file, a compose file where the built image is pinned by version and digest, and a `.env` derived from `.env.example` (`# NAME=` lines active, image overrides commented, secrets empty); tests green.
5. Each job only has the permissions it needs; `actionlint` and `zizmor --offline` report nothing.
6. No installation value in the files, the messages and the pull request body (OC-33).
7. README and copied files carry the attribution to OpenClaw (MIT).

## Known pitfalls

- A public repository only calls workflows stored in a public repository.
- GHCR packages published by a public repository's CI were born public in runner-ci (seen on 2026-12-04): check it here, then close the GHCR part of OC-21.
- Pull request body: blocks `Relecture:`, `Constats:`, `Registre:` and `Savoir:`, keywords in French as `CLAUDE.md` lists them (squash merge: the commit on `main` only keeps the title).
