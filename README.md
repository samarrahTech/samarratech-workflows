# samarratech-workflows

Reusable GitHub Actions workflows shared by all Samarratech repos (TrackExpnz, GreenCI, samarratech.com). This repo is public because public repos cannot call reusable workflows from private ones; it contains CI logic only — secrets always live in the caller repos.

## Workflows

| Workflow | Purpose |
|---|---|
| `node-ci.yml` | Typecheck / lint / test / build. Node version read from the caller's `package.json` `engines.node` — pin engines per repo, never here. |
| `e2e-playwright.yml` | Install browsers, start the app, wait, run the Playwright suite. Optional `TEST_USER_EMAIL` / `TEST_USER_PASSWORD` secrets for authed suites. |
| `deploy-cf-pages.yml` | Checks + build + `wrangler pages deploy`. With `branch: pr-<n>` it deploys a preview instead of production; the `deployment-url` output is the URL to test. |
| `greenci.yml` | Runs [greenci-action](https://github.com/samarrahTech/greenci-action) on a pull request against a live URL or a locally started app. `channel` picks the action ref (`v1` or `main`). Needs `secrets.GREENCI_API_KEY`; skips with a notice when it is absent. `min-tests-generated` (default 0) fails the job when fewer tests were generated (or when the run was skipped for a missing key), for canary PRs whose change is known to be testable. The key check is a separate `gate` job: without a key the run job is skipped and a missing-key failure shows on `gate`, so a repo that makes GreenCI a required check must require both. Outputs `tests-generated`, `tests-passed`, `tests-failed`. |
| `heldfix-check.yml` | Heldfix SEO check for a pull request: scans `baseline-url` (production) and `preview-url` (the PR preview, scanned with `--preview-of`), diffs them, and keeps one PR comment up to date. Read-only and advisory: findings never fail the job. Call it from a `pull_request` workflow; fork PRs are skipped. The scan runs in a job with no repository permissions and a separate job posts the comment. Needs `secrets.HELDFIX_REPO_TOKEN` (read-only token for the private heldfix repo); skips with a notice when it is absent. Outputs `new-findings`, `resolved-findings`, `pages-added`. Runs on `ubuntu-latest` and uses `sudo` to allow Chromium's sandbox (`kernel.apparmor_restrict_unprivileged_userns=0`). |
| `heldfix-live.yml` | Post-deploy Heldfix scan of a live site: scans `site-url`, diffs it with the previous scan of that site (kept in the caller's Actions cache), and posts to Slack (`SLACK_WEBHOOK_URL`) when a new Tier 0 or Tier 1 finding appears. With no baseline (first run, or the cache entry expired after 7 days) it records one and reports the current Tier 0/1 count instead; a partial scan never replaces the baseline. Call it from the deploy workflow on the default branch, after the deploy job. Needs `secrets.HELDFIX_REPO_TOKEN`; skips with a notice without it. Output `new-t01-count`. Same runner needs as `heldfix-check.yml`. |
| `cleanup-cf-pages-preview.yml` | Deletes every Cloudflare Pages preview deployment of one `pr-<number>` branch (what `deploy-cf-pages.yml` creates for PR previews), through the Cloudflare API with paging. Only preview deployments of that exact branch are touched; the Pages project must belong to the calling repo alone. Call it on `pull_request: closed`; see `templates/caller-examples/dogfood-cleanup.yml`. Needs `secrets.CLOUDFLARE_API_TOKEN` and `vars.CLOUDFLARE_ACCOUNT_ID`. |
| `heldfix-self-fix.yml` | Weekly Heldfix self-fix on one of our own sites: scans `site-url`, runs `heldfix fix` for each open Tier 0 rule that has a codemod, and opens one PR per rule (at most `max-prs`, default 3) labelled `seo-autofix` and `dogfood`. A rule with an open or declined (closed, unmerged) dogfood PR is skipped. The scan and codemods run in a `plan` job with read-only access; a separate `open` job with no secrets checks each patch (nothing under `.github/`, at most 5 files and 200 lines) and opens the PR. Needs `secrets.HELDFIX_REPO_TOKEN`, calling-job permissions `contents: write`, `pull-requests: write`, `issues: write`, and the repo setting "Allow GitHub Actions to create and approve pull requests"; skips with a notice when either is missing. PRs opened with `GITHUB_TOKEN` start no CI: close and reopen one to run checks. See `templates/caller-examples/heldfix-self-fix.yml`. |
| `deploy-cf-worker.yml` | Checks + `wrangler deploy`; optional Slack-webhook secret sync. |

All deploy workflows expect `secrets.CLOUDFLARE_API_TOKEN` (use `secrets: inherit`) and `vars.CLOUDFLARE_ACCOUNT_ID` in the caller repo.

## Calling

See `templates/caller-examples/` (`dogfood-pr.yml` chains a PR preview deploy into GreenCI and Heldfix). Minimal CI caller:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
jobs:
  ci:
    uses: samarrahTech/samarratech-workflows/.github/workflows/node-ci.yml@v1
```

Also copy `templates/dependabot.yml` into each repo — Dependabot has no central config.

## Private packages from GitHub Packages

`node-ci.yml`, `deploy-cf-pages.yml`, `deploy-cf-worker.yml`, `e2e-playwright.yml` and `greenci.yml` take an optional `github-packages-scope` input (for example `@your-account`). When it is set, `npm ci` resolves that scope from `https://npm.pkg.github.com` with the job's `GITHUB_TOKEN`. When it is empty, nothing changes. Three things must be true:

1. The calling job grants `packages: read` (a reusable workflow cannot hold more than its caller grants).
2. The package lists the calling repository under **Package settings → Manage Actions access**.
3. The token is passed only to the install steps (`npm ci`, and wrangler-action's own `npm i wrangler`), never to build, test or model-written code.

```yaml
jobs:
  site:
    permissions:
      contents: read
      packages: read
    uses: samarrahTech/samarratech-workflows/.github/workflows/node-ci.yml@v1
    with:
      github-packages-scope: '@your-account'
```

## Versioning

Callers pin `@v1`. Non-breaking changes: commit to `main`, test on the lowest-stakes caller (greenci-worker) via `@main`, then move the `v1` tag. Breaking changes: new `v2` tag, migrate callers deliberately.

```sh
git tag -f v1 && git push origin v1 --force
```
