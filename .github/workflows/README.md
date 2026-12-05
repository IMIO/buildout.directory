# CI/CD Workflows

This repository uses GitHub Actions to build, publish, and deploy the Directory Docker image across two environments: **staging** and **production**.

All workflows run on self-hosted runners labelled `gha-runners-smartweb` and rely on four external tools:

- **Harbor** — Docker image registry
- **Rundeck** — deployment orchestration (production)
- **ArgoCD** — Kubernetes staging deployment (GitOps)
- **Mattermost** — notifications

---

## Overview

```mermaid
flowchart TD
    E[push to main branch] -->|staging.yml| F[Build & push image :short_sha]
    F --> G[Test image :short_sha]
    G --> R[Tag image :staging]
    R --> H[Update k8s staging tag via ArgoCD repo]

    I[push a git tag] -->|prod.yml| J{quick release?\ntag ends with -quick}
    J -- No --> K[Schedule deploy\nnext day at 3:00 AM]
    J -- Yes --> L[Deploy immediately]

    style K fill:#f5a623,color:#000
    style L fill:#7ed321,color:#000

    note1[" ⚠️ Commits from zest.releaser\n'Preparing release' and\n'Back to development:'\nare skipped by staging.yml"]
    style note1 fill:#fffbe6,stroke:#d4b300,color:#333
```

---

## Making a release

### Prerequisites

- You are on the `main` branch with a clean working tree.
- `CHANGES.rst` has an entry for the version you are about to release.

### Version numbering (semver)

Versions follow `MAJOR.MINOR.PATCH`:

| Bump | When to use |
|------|-------------|
| `PATCH` (e.g. `1.5.28` → `1.5.29`) | Bug fixes, small improvements |
| `MINOR` (e.g. `1.5.x` → `1.6.0`) | New features, backwards-compatible changes |
| `MAJOR` (e.g. `1.x.x` → `2.0.0`) | Breaking changes |

### Running the release

```bash
make release
```

`zest.releaser` will interactively propose the next version. Confirm or adjust it. It will then automatically:

1. Set the release date in `CHANGES.rst`
2. Update the version pin in `versions.cfg`
3. Commit with message `"Preparing release X.Y.Z"` ← *skipped by CI*
4. Create git tag `X.Y.Z`
5. Commit with message `"Back to development: X.Y.(Z+1)"` ← *skipped by CI*

The two automatic commits are intentionally excluded from the CI builds (see the `if:` condition in `staging.yml`) to avoid spurious deployments.

### Standard release vs quick release

```mermaid
flowchart LR
    A[make release\ncreates tag X.Y.Z] --> B[prod.yml triggers]
    B --> C{tag ends with -quick?}

    C -- No\ntag: 1.5.29 --> D["Rundeck schedules deploy\nnext day at 3:00 AM 🌙"]
    C -- Yes\ntag: 1.5.29-quick --> E["Rundeck deploys\nimmediately ⚡"]

    style D fill:#f5a623,color:#000
    style E fill:#7ed321,color:#000
```

**Standard release** (`make release` → tag `X.Y.Z`): production is updated overnight, during low-traffic hours.

**Quick release** (`make release` → tag `X.Y.Z-quick`): use this only for **urgent hotfixes** that cannot wait until the next morning. Production is deployed right away.

---

## staging.yml — Publish and deploy staging image

**Trigger:** push to the `main` branch (tags excluded), or manual via `workflow_dispatch`.

**Skip condition:** the job is skipped if the commit message contains `"Preparing release"` or `"Back to development:"` — these are the two automatic commits created by `zest.releaser` during a release cycle.

Builds the image once and pushes it as `:{short_sha}`. `tests.yml` tests that image without building it again; only if the tests pass does `promote` add the `:staging` tags, so a failing image is never tagged nor deployed, and `prod.yml` never promotes it. Then `IMIO/gha/k8s-update-tag` writes the commit's short SHA as `image.tag` in `staging/annuaire/values.yaml` of the ArgoCD repository, which ArgoCD rolls out to the Kubernetes staging.

| Step | Action used |
|------|-------------|
| Build & push image | `IMIO/gha/build-push-notify@v7` |
| Test image | `tests.yml` |
| Image and filesystem scans | `IMIO/gha/trivy-scan-notify@v7` |
| Tag image | `IMIO/gha/tag-notify@v8` |
| Update k8s staging tag | `IMIO/gha/k8s-update-tag@v5` |

**Image tags produced:**
- `:{short_sha}` (build)
- `:staging` and `:staging-{run_number}` (once the tests pass)

---

## tests.yml — Test the image

**Trigger:** pull request, manual via `workflow_dispatch`, or called by `staging.yml` (`workflow_call`), which passes `image_name`/`image_tag` so the pushed image is tested instead of being built again.

It calls the reusable workflow `IMIO/gha-workflows/.github/workflows/plone-image-test.yml`, which builds the image from `tests/docker-compose.test.yml`, boots it with Postgres, memcached and Solr, and runs the generic checks of `IMIO/gha/plone-image-test-notify` plus `tests/test_directory.py`. The Solr container downloads the `directory` core configuration from buildout.smartweb when it starts. Locally: `make test`.

---

## prod.yml — Promote staging to production

**Trigger:** any git tag push, or manual via `workflow_dispatch`.

This workflow does **not** rebuild the image. It promotes the already-validated `:staging` image to production by re-tagging it. The heavy lifting is delegated to a shared reusable workflow:
`IMIO/gha-workflows/.github/workflows/promote-staging-to-production.yml@v1`

**Quick release flag:** if the tag ends with `-quick` (e.g. `1.5.29-quick`), `quick_release` is set to `true` and the deployment happens immediately. Otherwise, Rundeck schedules it for the next day at 3:00 AM.

---

## Secrets and variables reference

### Repository secrets

| Secret | Used by | Purpose |
|--------|---------|---------|
| `HARBOR_URL` | all | Harbor registry base URL |
| `SMARTWEB_HARBOR_USERNAME` | all | Harbor login |
| `SMARTWEB_HARBOR_PASSWORD` | all | Harbor password |
| `SMARTWEB_MATTERMOST_WEBHOOK_URL` | all | Mattermost notification webhook |
| `RUNDECK_URL` | prod.yml | Rundeck instance URL |
| `SMARTWEB_RUNDECK_TOKEN` | prod.yml | Rundeck API token |
| `SMARTWEB_ARGOCD_TOKEN_NAME` | staging.yml | ArgoCD repository token name |
| `SMARTWEB_ARGOCD_ACCESS_TOKEN` | staging.yml | ArgoCD repository access token |
| `SMARTWEB_ARGOCD_REPO_URL` | staging.yml | ArgoCD repository URL |

### Repository variables

| Variable | Used by | Purpose |
|----------|---------|---------|
| `IMAGE_NAME` | prod.yml, staging.yml | Docker image name (`web/smartweb/directory`) |
| `IMAGE_TAG_STAGING` | prod.yml | Source tag to promote from staging |
| `IMAGE_TAG_PRODUCTION` | prod.yml | Target tag for production |
| `RUNDECK_JOB_ID` | prod.yml | Rundeck job ID for production deployment |
