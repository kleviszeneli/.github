# .github

Shared defaults and standards for my repositories.

- `.github/`: default PR and issue templates, used by any repo without its own, plus the
  reusable `pr-title` workflow.
- `standards/`: the files every repo gets. `ruleset-main.json` can also be imported by hand in
  **Settings → Rules → Rulesets → New ruleset → Import a ruleset**.
- `apply-standards.sh` (kept outside this repo): applies `standards/repo-settings.json` and
  `standards/ruleset-main.json` to one repo.

## Add a repo

1. On a branch, copy `standards/pr-title-caller.yml` to `.github/workflows/pr-title.yml` and
   `standards/dependabot.yml` to `.github/dependabot.yml` (a Nuxt app copies
   `standards/dependabot-nuxt.yml` instead). Open a PR titled `chore: add repo standards`.
   Version updates: npm weekly (Monday), with minor and patch in one PR and each major alone;
   Actions monthly, all in one PR. npm majors from one monorepo (`@vueuse/*`, Tailwind) come as one
   PR. Security updates are immediate. Dependabot skips `overrides` in `pnpm-workspace.yaml`, so
   check those by hand.
2. Once the `pr-title / lint` check has run on that PR, run
   `./apply-standards.sh <repo>` (needs `gh` and `jq`), or import `standards/ruleset-main.json`
   by hand.
3. Squash-merge the PR.
4. In **Settings → Advanced Security**, turn on Dependabot alerts and security updates.

## Change a rule

Edit `standards/`, then re-run the script for each repo. Changes made in a repo's Settings page
are overwritten on the next run. The script doesn't copy files: after changing a Dependabot file
or the pr-title caller, copy it into each repo again in a PR.

When someone else joins a repo, set `required_approving_review_count` to `1`.

## Keep Actions minutes low

Run checks on `pull_request` only. Set `concurrency` with `cancel-in-progress` and
`timeout-minutes`. Use `paths-ignore` for docs-only changes, cache dependencies, and use Linux
runners.
