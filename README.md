# fikua-platform-ci-workflows

Shared GitHub Actions workflows for the repositories of the `fikua` organization. Every repository calls them instead of keeping its own copy, so the repository baseline (ADR 0011) changes in one place. Decision: ADR 0018; both live in `fikua-docs` (private).

| Workflow | What it does | Secrets | Caller grants |
| --- | --- | --- | --- |
| `go-ci.yml` | gofmt, `go vet`, `go build`, tests (optional throwaway PostgreSQL, extra checks) | — | `contents: read` |
| `java-ci.yml` | Gradle build and tests; optional Sonar through the `org.sonarqube` Gradle plugin | `SONAR_TOKEN` (with `sonar`) | `contents: read`, `pull-requests: read` |
| `node-ci.yml` | `npm ci`, build, tests, extra checks; optional Sonar scan | `SONAR_TOKEN` (with `sonar`) | `contents: read`, `pull-requests: read` |
| `sonar.yml` | Go tests with coverage + SonarQube Cloud scan | `SONAR_TOKEN` | `contents: read`, `pull-requests: read` |
| `image-release.yml` | multi-arch image to `ghcr.io/fikua/<image>` (+ Docker Hub `fikua/<image>` while ADR 0015 lasts) | `DOCKER_USERNAME`, `DOCKER_TOKEN` (with `dockerhub`) | `contents: read`, `packages: write` |
| `release-check.yml` | decides whether a scheduled patch release is needed: changes on `main` since the last `vX.Y.Z`, or fixable HIGH/CRITICAL OS findings in its image (Trivy). Output `version` (empty for none) | — | `contents: read`, `packages: read` |
| `github-release.yml` | creates the tag `vX.Y.Z` and its GitHub release with generated notes | — | `contents: write` |
| `codeql.yml` | CodeQL, `security-and-quality` queries (public repositories only) | — | `contents: read`, `security-events: write` |
| `gitleaks.yml` | secret scan of the whole git history | — | `contents: read` |
| `worker-deploy.yml` | finds the frontends (every folder with a `wrangler.toml`), builds each one by convention and publishes it to Cloudflare Workers with `wrangler deploy`; on a pull request, `wrangler deploy --dry-run` | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` (not on pull requests) | `contents: read` |

Inputs and their defaults are documented at the top of each workflow.

## Rules for callers

- **Pin by commit SHA**, with the release in a comment: `uses: fikua/fikua-platform-ci-workflows/.github/workflows/go-ci.yml@<sha>  # v1.1.0`. Dependabot (`github-actions` ecosystem) opens the pull request when a new release appears, so a change reaches every repository as one reviewed PR per repository, never silently.
- **Pass secrets explicitly**, never `secrets: inherit`: each workflow gets only the secrets it uses.
- The release job `needs` the test job.

## Examples

Replace `<sha>` with the commit of the latest release (`git ls-remote https://github.com/fikua/fikua-platform-ci-workflows refs/tags/v1.1.0^{}`).

A Go service with a database, an image and the analysis — `.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
    branches: [main]
    paths-ignore: ['**.md']
  pull_request:
  release:
    types: [published]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  test:
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/go-ci.yml@<sha>  # v1.1.0
    with:
      postgres: true

  gitleaks:
    if: github.event_name == 'push' || github.event_name == 'pull_request'
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/gitleaks.yml@<sha>  # v1.1.0

  sonar:
    if: github.event_name == 'push' || github.event_name == 'pull_request'
    permissions:
      contents: read
      pull-requests: read
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/sonar.yml@<sha>  # v1.1.0
    with:
      postgres: true
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

  release:
    needs: test
    if: github.event_name != 'pull_request'
    permissions:
      contents: read
      packages: write
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/image-release.yml@<sha>  # v1.1.0
    with:
      image: my-service
    secrets:
      DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
      DOCKER_TOKEN: ${{ secrets.DOCKER_TOKEN }}
```

A Java service: the `test` job becomes

```yaml
  test:
    permissions:
      contents: read
      pull-requests: read
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/java-ci.yml@<sha>  # v1.1.0
    with:
      sonar: ${{ github.event_name == 'push' || github.event_name == 'pull_request' }}
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

and its Dockerfile compiles in a stage pinned to the build platform (`FROM --platform=$BUILDPLATFORM gradle:… AS build`): the JAR is the same for every architecture, so Gradle never runs under QEMU.

A frontend: `node-ci.yml` with `test-command` writing the coverage report Sonar reads (e.g. `npx vitest run --coverage`) and `extra-checks: npx tsc --noEmit`.

CodeQL in its own `.github/workflows/codeql.yml`, for the weekly schedule:

```yaml
name: CodeQL
on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: '23 4 * * 1'

permissions:
  contents: read

jobs:
  codeql:
    permissions:
      contents: read
      security-events: write
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/codeql.yml@<sha>  # v1.1.0
    with:
      languages: '["go", "actions"]'   # or java-kotlin, javascript-typescript
```

And Dependabot, so the pins move with the releases — `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

### Tests against PostgreSQL

With `postgres: true` the Go jobs start `postgres:17-alpine` and export `TEST_DATABASE_URL` (user, password and database `test`). Tests that need a database read that variable and skip without it.

### Scheduled release

A kept or frozen application releases a patch version on its own each week, when it needs one (fikua-docs `strategy.md`, TO-BE). Renovate in `fikua-platform-iac` then merges the new version, which deploys it, and the deploy checks its health. `.github/workflows/release.yml` in the application:

```yaml
name: Scheduled release
on:
  schedule:
    - cron: '0 6 * * 1'   # Monday 06:00 UTC
  workflow_dispatch:

permissions:
  contents: read

jobs:
  check:
    permissions:
      contents: read
      packages: read
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/release-check.yml@<sha>  # v1.4.0
    with:
      image: <image>

  test:
    needs: check
    if: needs.check.outputs.version != ''
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/go-ci.yml@<sha>  # v1.4.0

  image:
    needs: [check, test]
    permissions:
      contents: read
      packages: write
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/image-release.yml@<sha>  # v1.4.0
    with:
      image: <image>
      version: ${{ needs.check.outputs.version }}
      dockerhub: false

  release:
    needs: [check, image]
    permissions:
      contents: write
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/github-release.yml@<sha>  # v1.4.0
    with:
      version: ${{ needs.check.outputs.version }}
```

The image build gets the version as the `VERSION` build argument, on a scheduled release and on a pushed `vX.Y.Z` tag. An application whose version lives in a file (Gradle, `package.json`) reads it from that argument instead.

The frontends on Cloudflare Workers (every frontend on Cloudflare, every backend on the VPS: ADR 0019). A frontend is a folder with a `wrangler.toml`: the repository root for a repository with one website, `web/<name>` in a monorepo. Its `wrangler.toml` declares the Worker, its custom domain (`custom_domain = true`), `workers_dev = false` and the assets folder; the first deploy creates the Worker and attaches the domain. A folder that is not a frontend has no `wrangler.toml`.

The job is the same in every repository, with no inputs:

```yaml
  frontends:
    uses: fikua/fikua-platform-ci-workflows/.github/workflows/worker-deploy.yml@<sha>  # v2.0.0
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

- **push**: deploys the frontends with a changed file since the previous push (all of them when that cannot be computed). **workflow_dispatch**: deploys all of them. **pull_request**: `wrangler deploy --dry-run` of the changed ones. Other events: nothing.
- **Build**, in the frontend's folder: `npm ci` when it has a `package-lock.json`, then `npm run build` when its `package.json` has a `build` script.
- To deploy only after the tests pass, add `needs: <test job>`.
- The repository is public: on GitHub Free, organisation secrets do not reach private repositories.

## Versions

- Every release is a tag `v1.Y.Z`. A change that breaks a caller (an input renamed or removed, a new required secret, a different default) is a new major: `v2.0.0`.
- Third-party actions and images inside the workflows are pinned to a commit SHA or digest; Dependabot updates them here.

Releasing:

```sh
git tag -a v1.Y.Z -m "v1.Y.Z: <what changed>"
git push origin v1.Y.Z
```

## Development

```sh
pre-commit install   # gitleaks before every commit
actionlint           # the same check CI runs
```

A change can be tried from a consumer before releasing it by pointing its `uses:` line at a branch in a pull request there.

## License

MIT, see [LICENSE](LICENSE). Contact: <hola@fikua.com>.
