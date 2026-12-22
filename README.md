# Crossplane `.project`

`.project` (dot-project) is a CNCF initiative to centralize and automate metadata management for all CNCF projects.
This repository holds the canonical metadata for [Crossplane](https://crossplane.io/) and is maintained by the CNCF automation tooling.

## What's in this repo

| File | Purpose |
|------|---------|
| `project.yaml` | Canonical project metadata (name, maturity, repositories, governance links, …) |
| `maintainers.yaml` | Maintainer and reviewer roster used for drift detection and mailing-list sync |
| `CODEOWNERS` | Ensures PRs to this repo require maintainer approval |
| `.github/workflows/validate.yaml` | CI — validates `project.yaml` and `maintainers.yaml` on every PR |
| `.github/workflows/update-landscape.yml` | Automatically proposes landscape updates when `project.yaml` changes |

## Keeping metadata up to date

Open a pull request against this repository to update any metadata field.
The validate workflow will check schema correctness and block merge if validation fails.

> **Note:** This repository was bootstrapped automatically from public sources (CNCF landscape, CLOMonitor, GitHub governance files).
> Some fields are best-effort guesses marked with `# TODO: AUTO-DETECTED — please verify` in the YAML files and should be confirmed by the project maintainers.

## Requesting CNCF benefits

Everyone listed in [`maintainers.yaml`](maintainers.yaml) can request [GitHub Copilot Enterprise](https://contribute.cncf.io/blog/2025/12/16/github-copilot-enterprise-for-maintainers/) and [Claude Ultra](https://contribute.cncf.io/blog/2026/11/11/free-claude-ultra-for-cncf-maintainers/) from the CNCF.
The CNCF Service Desk has a limited number of seats, so a small group files tickets for all Crossplane maintainers.

**If you want Claude Ultra, read the [CNCF's Claude Ultra FAQ](https://contribute.cncf.io/resources/services/claude-ultra-faq/) first.**
If you already have a Claude plan, what you do before and after redeeming your code decides whether you get the full six months and whether you are billed afterwards.

To make a request:

1. Check that your GitHub handle is in `maintainers.yaml`. If it isn't, open a pull request to add it, with a link to the `OWNERS.md` that lists you as a maintainer.
2. [Open an issue](https://github.com/crossplane/.project/issues/new/choose) for the benefit you want. If there is anything you would rather not share publicly, send @jbw976 a direct message on [Crossplane Slack](https://slack.crossplane.io).

We file open requests with the CNCF roughly once a week and update your issue when there is news.

### Handling requests

If you're on the `servicedesk` team in `maintainers.yaml`, here's how we handle these requests:

1. Make sure every request has an issue. If someone reaches out to you directly, just ask them to open one so we don't lose track of it.
2. Check that they're listed in `maintainers.yaml`, because the CNCF will check that too.
3. Roughly once a week, file the new requests with the CNCF Service Desk. All of the Copilot requests can go in a single ticket, following the CNCF's [Copilot instructions](https://contribute.cncf.io/blog/2025/12/16/github-copilot-enterprise-for-maintainers/#how-to-apply). Claude Ultra needs a separate ticket for each person, with their GitHub handle and current Claude plan, following the CNCF's [Claude Ultra instructions](https://contribute.cncf.io/blog/2026/11/11/free-claude-ultra-for-cncf-maintainers/#how-to-request-a-code).
4. Leave a comment on each issue to let them know their request has been sent to the CNCF.
5. If the CNCF sends the Claude codes back to us, DM everything they sent to the requestor.
6. Once they've confirmed they have access, we can close the issue.

## Resources

- [`.project` documentation](https://github.com/cncf/automation/tree/main/utilities/dot-project)
- [Schema reference](https://github.com/cncf/automation/blob/main/utilities/dot-project/SCHEMA.md)
- [CNCF Automation repository](https://github.com/cncf/automation)
