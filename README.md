# ci-workflows

Shared GitHub Actions workflows for shadowtor / Goated-Geese projects.

## `image-deploy.yml`

Builds a Docker image in GitHub Actions, pushes it to GHCR, and asks Coolify to
deploy it, so the hosting server only pulls images and never builds. This is the
default deploy path for every project (see the `project-stack` skill, "Hosting").

- Tags: `sha-<commit>` (immutable) plus a moving tag (branch name by default).
- Coolify runs a **Docker Image** app tracking the moving tag; the deploy call uses a
  **deploy-only** Coolify token stored as a branch-restricted environment secret.
- Already-built commits are retagged with `docker buildx imagetools create`, never rebuilt.
- Every build receives `GIT_SHA` (the commit being built; the rollback sha on a rollback). `GIT_BRANCH` is passed **only
  when `variant` equals the branch name**, i.e. when the image tag is already branch-specific; otherwise it is empty,
  because a commit built on one branch and promoted to another is retagged, not rebuilt, and a baked branch would go
  stale. Declare `ARG GIT_SHA` / `ARG GIT_BRANCH` and matching `ENV` lines in the **final** Dockerfile stage (after the
  heavy layers, so the cache is not busted) to read them at runtime. Coolify cannot supply these for image apps: it
  sets `SOURCE_COMMIT=HEAD` and no `COOLIFY_BRANCH`. Treat an empty, `unknown` or `HEAD` value as absent.
- `runs-on` (default `ubuntu-latest`) sets the runner label for all jobs, so a caller can build on a
  self-hosted runner. Callers should only use a self-hosted label on private repositories.
- `build-only: true` pushes just the `sha-<commit>` tag. Use it to build while the tests run: one job calls the
  workflow with `build-only`, and a second job that `needs` both the build and the tests calls it again without it.
  The second call finds the image, retags it and deploys. A commit whose tests fail still leaves a sha-tagged image
  behind, so only roll back to commits that were deployed.
- `cache-mode` (default `max`): set `min` when saving the build cache takes longer than it saves.
- Prune deletes only `sha-*`-only versions (newest 10 kept).
- Docs-only pushes skip build and deploy: if every file changed since the previous
  push matches `skip-paths` (default `**/*.md`, `docs/**`, `.planning/**`, `.claude/**`),
  nothing runs. Rollbacks, manual runs and new branches always deploy. Set
  `skip-paths: ""` to always deploy, or pass your own list.
- Output `sha`: the commit whose image was pushed, empty when the build was skipped. A skipped build still counts as
  `success`, so a later job that pulls the image must also check `needs.<job>.outputs.sha != ''`.

### Caller example

Pin the caller to the **full 40-character commit sha of a release tag** of this repo, with the
tag in a comment (`@<sha> # v1.1.0`). Do not use `@main` or a bare tag: this workflow runs
with `packages: write` and the caller's secrets (`secrets: inherit` in some callers), so a
moving ref would let any change here run with those secrets with no review in the caller.

**Releasing.** Dependabot (`github-actions`) can only propose a SHA bump when it can see a newer
**version tag**; in a repo with no tags it opens nothing and callers stay silently pinned
([dependabot-core#15577](https://github.com/dependabot/dependabot-core/issues/15577)). So after a PR
merges to `main`, cut a semver release (`gh release create vX.Y.Z --target <sha>`). Callers add a
`github-actions` entry to `.github/dependabot.yml` and then receive the bump as a reviewable PR
that updates both the sha and the `# vX.Y.Z` comment; read this repo's diff before merging it.
Changes here go through a PR and wait for the Codex review comment before merging.

```yaml
name: build-deploy
on:
  push: { branches: [test, main] }
  workflow_dispatch:
    inputs:
      sha: { description: Commit to roll back to, required: true }
permissions:
  contents: read
  packages: write
jobs:
  verify:
    if: github.event_name != 'workflow_dispatch'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 22, cache: npm }
      - run: npm ci && npm run build --if-present
  deploy:
    needs: verify
    if: ${{ !cancelled() && (needs.verify.result == 'success' || needs.verify.result == 'skipped') }}
    uses: shadowtor/ci-workflows/.github/workflows/image-deploy.yml@<40-char-sha-of-the-release> # v1.1.0
    with:
      image: ghcr.io/owner/repo
      environment: ${{ github.ref_name == 'main' && 'production' || 'test' }}
      coolify-app-uuid: ${{ github.ref_name == 'main' && vars.COOLIFY_UUID_MAIN || vars.COOLIFY_UUID_TEST }}
      sha: ${{ inputs.sha }}
    secrets: inherit
```

Per repo: create environments `test` (branch `test`) and `production` (branch `main`)
with secret `COOLIFY_DEPLOY_TOKEN` (Coolify token with **deploy** only), and repo
variables for the Coolify app uuids.
