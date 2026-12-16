# .github

Shared defaults and standards for my repositories.

- `.github/`: default PR and issue templates, used by any repo without its own, plus the
  reusable `pr-title` workflow.
- `standards/`: the files and settings every repo gets.

This repo is public: never put private repo names, client names or secrets in it.

## What every repo gets

| File | What it does | Who can bypass it |
| --- | --- | --- |
| `rulesets/main-protection.json` | Changes to `main` need a PR, squash only, threads resolved. No deletion or force push. | Nobody |
| `rulesets/main-human-gate.json` | 1 approval, not from the PR's author or its last pusher. New commits cancel it. | Repository admin, PRs only |
| `rulesets/main-checks.json` | CI that must pass. Starts with `pr-title / lint`; add the repo's own checks. | Nobody |
| `workflows/pr-title-caller.yml` | Calls the shared `pr-title` workflow. | |
| `dependabot/default.yml`, `dependabot/nuxt.yml` | Dependabot config. Nuxt apps use `nuxt.yml`. | |
| `repo-settings.json` | Merge settings: squash only, delete merged branches. | |

Rulesets are split by who can bypass them, because a bypass always covers a whole ruleset. Where
they overlap, GitHub applies the strictest rule.

## Add a repo

Do this in order. Requiring a check before it has ever run blocks every merge.

1. In **Settings → Rules → Rulesets → New ruleset → Import a ruleset**, import `main-protection`
   and `main-human-gate`. Check each bypass list against the table before clicking **Create**.
2. On a branch, copy `workflows/pr-title-caller.yml` to `.github/workflows/pr-title.yml` and a
   Dependabot config to `.github/dependabot.yml`. Open a PR titled `chore: add repo standards`.
3. Once `pr-title / lint` has run on that PR, import `main-checks`, and add the repo's own checks
   (such as `build`) to it.
4. In **Settings → Actions → General**, turn on **Require actions to be pinned to a full-length
   commit SHA**.
5. In **Settings → General**, match the merge settings in `repo-settings.json`.
6. In **Settings → Advanced Security**, turn on Dependabot alerts and security updates.
7. Squash-merge the PR.

## Pin everything to a commit SHA

Pin every action and shared workflow to a full commit SHA, with the version or date in a comment.
Never use a branch or tag, such as `@main` or `@v4`. Dependabot proposes updates.

A commit's SHA only exists once it is merged, so changing a shared workflow takes two PRs: merge
the change here, then update the SHA in `standards/workflows/` and in each repo that calls it.

## Change a ruleset

Change the file here first, through a PR. Merging it changes nothing in the other repos: edit the
ruleset of the same name in each repo's settings to match. Importing creates a new ruleset, so
don't import a file again over an existing one.

Don't add **Restrict updates** to `main-human-gate`: it blocks every merge except an admin's bypass,
even on an approved PR.

When someone else joins a repo, remove the admin bypass from `main-human-gate`.

## Apps and agents

Agents open PRs through a GitHub App, never with your login. GitHub treats an agent using your login
as you: it could approve an app's PR or use your admin bypass, and you couldn't approve the PRs it
opens. Once you approve a PR, anyone with write access can merge it, apps included.

Install apps on chosen private repos only, never on a public one. Give them read and write on
Contents and Pull requests, and no access to Actions, Workflows, Administration or Secrets. An app
can still push to any branch except `main`, so check a PR's commits before merging it.

Never use `pull_request_target`, `workflow_run` or `repository_dispatch`, and never expose secrets
to a workflow that runs on a PR.

## Dependabot

Version updates: npm weekly (Monday), with minor and patch in one PR and each major alone; Actions
monthly, all in one PR. npm majors from one monorepo (`@vueuse/*`, Tailwind) come as one PR.
Security updates are immediate. Dependabot skips `overrides` in `pnpm-workspace.yaml`, so check
those by hand.

## Keep Actions minutes low

Run checks on `pull_request` only. Set `concurrency` with `cancel-in-progress` and
`timeout-minutes`. Use `paths-ignore` for docs-only changes, cache dependencies, and use Linux
runners.
