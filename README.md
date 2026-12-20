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
- Every Monday at 01:17 UTC (08:17 WIB).
- Manually through **Actions → Weekly Repository Health Check → Run workflow**.

It checks required repository files, workflow triggers, contribution-integrity safeguards, and publishes a readable report in the Actions run summary. It uses read-only repository permissions and does not create commits, issues, pull requests, or artificial contribution activity.

## GitHub profile contributions

GitHub decides which activities appear on a profile. Qualifying commits generally need to be on the repository's default branch (or `gh-pages`) and associated with an email address linked to the account. Other contribution types have their own eligibility rules.

Read GitHub's official guide: [Viewing contributions on your profile](https://docs.github.com/en/account-and-profile/concepts/contributions-on-your-profile).

## Achievement integrity

Achievements are awarded by GitHub when their criteria are met. This project does not promise that a workflow run will unlock an achievement. Collaborations should involve real contributors, and stars or reviews should never be solicited deceptively.

## Repository

- Owner: [@itsmecuya](https://github.com/itsmecuya)
- Default branch: `main`
- Workflow: [Weekly Repository Health Check](.github/workflows/daily-maintenance.yml)

## License

No license has been added yet. Until a license is published, all rights are reserved by the copyright holder.
