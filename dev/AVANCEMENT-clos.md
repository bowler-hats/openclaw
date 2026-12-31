# Backlog — closed lines

Lines closed in `dev/AVANCEMENT.md`, moved here by the change that closes them, newest first; an id exists once across both files. A topic that comes back gets a new backlog line that cites the old one.

## Lines

| ID | Ligne | P | Qui | Coût | Lot | Statut |
|---|---|---|---|---|---|---|
| OC-41 | Skill sources (outside this repository): section « Pile suivie par Dockhand depuis Git » of `docker-compose-security` to report into its sources (OC-3); the language rule part went to the organization's shared kit (OC-47) | P3 | maintainer, Claude | — | — | fait 31/12 : the section is in the skill sources, read there on 31/12, closed by this change |
| OC-45 | Renovate in this repository, extending the organization's preset; it should also advance the pinned commits of the shared workflows in `.github/workflows/check.yml` | P3 | Claude | — | — | fait 29/12 : PR #9 ; le tableau de bord de Renovate (#5) propose les versions des workflows communs, donc l'épingle est lue ; montée à la main de v0.2.1 à v1.7.0, la proposition attendant son horaire du lundi |
| OC-47 | Règles communes : règle de langue des dépôts publics déclarée dans `CLAUDE.md` (`Language case: international`), `tools/pret.sh` recopié du kit commun, qui la contrôle ; outils de passation posés dans `dev/outils/` (clés `OUTILS` et `LIGNE_MAX` retirées de `passation.conf`) | P3 | Claude | — | — | fait 24/12 : #7 |
| OC-46 | Organization rules in the repository (lot P of the organization's plan): `.npmrc`, agent settings, versions by changie and `tools/pret.sh`, check pinned with its version tag | P2 | Claude | — | 8 | fait 10/12 : starter kit files; release workflow left to lot 1 (this repository publishes an image) |
| OC-30 | Sharing the `deploy` branch tools between repositories (shared reusable workflow of the organization): belongs to the organization's repository harmonization project, message sent on 2026-12-08 | P3 | maintainer | — | 8 | fait 10/12 : the organization's shared workflows exist (bowler-hats/.github v0.2.1: version, image, delivery to the `deploy` branch); lot 1 uses them instead of copies |
| OC-44 | Organization rules: sessions merge at green except sensitive pull requests (maintainer's word); a `check` job that calls the organization's common check, for the rulesets to require | P2 | Claude | — | 7 | fait 10/12 : `CLAUDE.md` (Verify, Merge, settings), `.github/workflows/check.yml` |
| OC-1 | One repository, public from the start; browser image built on GitHub-hosted runners and published on GHCR | P1 | maintainer | — | 0 | fait 08/12 : confirmed by the maintainer before the first commit |
| OC-2 | Repository license | P2 | maintainer | — | 0 | fait 08/12 : MIT, like OpenClaw (`LICENSE`) |
| OC-3 | Section « Pile suivie par Dockhand depuis Git » of the skill `docker-compose-security`, proposed on 2026-12-08, its saving to the account not yet seen | P3 | Claude | — | 0 | fait 08/12 : present in the synced copy of the skill read by the lot 0 session; report into the skill sources: OC-41 |
