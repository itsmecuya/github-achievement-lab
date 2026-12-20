# GitHub Achievement Lab

A small public sandbox for learning GitHub workflows, repository maintenance, and contribution practices.

> This repository is for genuine learning and experimentation. It does not automate fake activity, manipulate contribution timestamps, or guarantee GitHub profile achievements.

## Goals

- Practice creating branches and reviewing pull requests.
- Keep lightweight maintenance checks reproducible.
- Document GitHub contribution rules and workflow behavior.
- Experiment safely without affecting production projects.

## Automated repository health check

The workflow in `.github/workflows/daily-maintenance.yml` runs:
- Automatically on pushes to `main`.
- Every day at 01:17 UTC (08:17 WIB).
- Manually through **Actions → Daily Repository Health Check → Run workflow**.

It checks required repository files, workflow triggers, contribution-integrity safeguards, and publishes a readable report in the Actions run summary. It uses read-only repository permissions and does not create commits, issues, pull requests, or artificial contribution activity.

## Daily 19-repository portfolio monitor

The `.github/workflows/portfolio-monitor.yml` workflow checks the 19 repositories listed in `portfolio-repositories.json` every day at 08:17 WIB. It reports repository reachability, visibility, default branch, and latest push timestamp in the Actions summary, and stores a JSON artifact for 90 days.

The monitor is read-only: it does not modify application repositories or manufacture contribution activity. It uses `PORTFOLIO_READ_TOKEN` for cross-repository metadata access, including private repositories. Never put a token in a tracked file.

Run it manually from **Actions → Daily Portfolio Health Monitor → Run workflow**.

## Automation token preflight

The manual workflow `.github/workflows/automation-token-preflight.yml` checks that `PORTFOLIO_AUTOMATION_TOKEN` can read all 19 repositories. It then tests write permission in this control repository by creating and immediately deleting a temporary branch. It does not create a commit, pull request, or application change, and it never prints the token.

Run it from **Actions → Automation Token Preflight → Run workflow** after configuring the repository secret.

## GitHub profile contributions

GitHub decides which activities appear on a profile. Qualifying commits generally need to be on the repository's default branch (or `gh-pages`) and associated with an email address linked to the account. Other contribution types have their own eligibility rules.

Read GitHub's official guide: [Viewing contributions on your profile](https://docs.github.com/en/account-and-profile/concepts/contributions-on-your-profile).

## Achievement integrity

Achievements are awarded by GitHub when their criteria are met. This project does not promise that a workflow run will unlock an achievement. Collaborations should involve real contributors, and stars or reviews should never be solicited deceptively.

## Repository

- Owner: [@itsmecuya](https://github.com/itsmecuya)
- Default branch: `main`
- Workflow: [Daily Repository Health Check](.github/workflows/daily-maintenance.yml)

## License

No license has been added yet. Until a license is published, all rights are reserved by the copyright holder.
