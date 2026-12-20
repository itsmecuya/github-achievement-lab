# GitHub Achievement Lab

A control center for genuine GitHub learning, repository health monitoring, and safe maintenance automation.

> This project does not manufacture commits, manipulate contribution timestamps, or guarantee profile achievements. GitHub determines which activities qualify.

## Dynamic portfolio automation

The workflows discover repositories owned by `itsmecuya` directly through the GitHub API on every scheduled run. The system is no longer limited to the original 19-repository inventory.

- New repositories are discovered automatically without editing the inventory.
- Public and private repositories are included when the configured token can access them.
- Archived repositories are reported but skipped as maintenance targets.
- Explicit exclusions are managed in `portfolio-repositories.json` under `excluded_repositories`.
- Repository metadata and structural audits are retained as Actions artifacts for 90 days.

## Daily schedules

| Workflow | Schedule (WIB) | Purpose |
|---|---:|---|
| Daily Portfolio Health Monitor | 08:17 | Discover owned repositories; report visibility, default branch, archive status, and latest push |
| Daily Repository Health Check | 08:17 | Validate this control repository's own automation safeguards |
| Daily Repository Code Audit | 09:37 | Discover owned repositories; inspect structure, manifests, workflows, lockfiles, and Gradle markers |

Each workflow can also be started manually from **Actions**.

## Access and safety

Required repository secrets:
- `PORTFOLIO_READ_TOKEN`: fine-grained read token for complete public/private repository discovery and audit.
- `PORTFOLIO_AUTOMATION_TOKEN`: reserved for future controlled branch/PR operations and the manual preflight.

Tokens must never be placed in tracked files or printed in logs. Audit workflows use read-only repository permissions, do not execute project scripts, do not install dependencies, and do not modify application repositories. The token preflight checks read access through live discovery and tests write permission only in this control repository by creating and deleting a temporary branch; it does not prove write permission in every target repository.

Future repair automation must use isolated branches, relevant tests, and pull requests. Security-sensitive changes, production configuration, application behavior, signing material, releases, and secrets remain protected for human review.

## Repository inventory and exclusions

`portfolio-repositories.json` keeps the original portfolio as a bootstrap/reference list. Discovery is live and authoritative. To exclude a repository, add its full name (for example `itsmecuya/example`) to `excluded_repositories`.

## GitHub profile contributions

Qualifying commits generally need to be on a repository's default branch (or `gh-pages`) and associated with an email address linked to the account. Other contribution types have their own eligibility rules. Workflow runs alone do not guarantee a contribution square or achievement.

Read GitHub's official guide: [Viewing contributions on your profile](https://docs.github.com/en/account-and-profile/concepts/contributions-on-your-profile).

## Repository

- Owner: [@itsmecuya](https://github.com/itsmecuya)
- Default branch: `main`

## License

No license has been added yet. Until a license is published, all rights are reserved by the copyright holder.
