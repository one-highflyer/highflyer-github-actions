# HighFlyer GitHub Actions

This repository provides reusable workflows for public and private one-highflyer apps.
Call a reviewed commit by its full SHA. The version tag identifies that commit
for maintainers. Update the SHA in each caller after reviewing a new version.

## Frappe CI

Use a workflow named `CI` in `.github/workflows/ci.yml`. Run it on pushes to
main and on pull requests. Keep app-specific checks in the same workflow.

```yaml
permissions:
  contents: read

jobs:
  tests:
    uses: one-highflyer/highflyer-github-actions/.github/workflows/frappe-ci.yml@<commit-sha>
    with:
      app: example_app
      frappe-version: version-15
      erpnext-version: version-15
      nz-customisations: true
    secrets:
      ci-private-key: ${{ secrets.HF_CI_APP_PRIVATE_KEY }}
```

Public callers omit `nz-customisations` and `secrets`. This also lets
pull requests from forks run the public server tests. Private callers
run tests only on pushes and same-repository pull requests. Use a
Python package name for `app`. The workflow installs ERPNext and the caller,
builds the caller's assets and runs its server tests in a new bench.
Set `check-integration: true` if the app implements
`tests.check_nexwave_integration.verify`.

For apps that need NZ Customisations, grant the caller access to the
organisation variable `HF_CI_APP_CLIENT_ID` and secret `HF_CI_APP_PRIVATE_KEY`.
The CI Reader needs Contents read access only on the dependency. Omit
`nz-customisations` and the secret mapping for apps without this dependency.

## Semantic release

Use the following trigger and job in a private caller's `.github/workflows/release.yml`.

```yaml
name: Release
on:
  workflow_run:
    workflows: [CI]
    types: [completed]
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  actions: read

jobs:
  release:
    uses: one-highflyer/highflyer-github-actions/.github/workflows/semantic-release.yml@<commit-sha>
    with:
      baseline: v15.*
    secrets:
      release-private-key: ${{ secrets.HF_RELEASE_APP_PRIVATE_KEY }}
```

For a public caller, omit the entire `secrets` block. Configure the caller's
`release` environment for the `main` branch only. Set its variable
`HF_PUBLIC_RELEASE_APP_CLIENT_ID` and secret `HF_PUBLIC_RELEASE_APP_PRIVATE_KEY`
for the App installed on selected public repositories. Never supply a
private repository's credentials to a public caller. All callers use the
`release` environment, so check its deployment rules before updating the pin.

The release job requires a successful main push run from the caller's
`ci.yml`. It checks the tested commit against main and verifies a reachable
baseline tag. A manual run on main checks the latest push CI result for
the current commit. Use a baseline pattern that matches the app's release line.

Keep the release config and locked npm dependencies in the app. The
`.github/release-tools` package must provide an npm `release` script. It must
verify the expected repository, a clean main branch and the local and remote
commit against `RELEASE_TESTED_SHA` immediately before it publishes.
Use `chore(release):` for release commits to prevent repeated releases.

Grant private callers access to the organisation variable `HF_RELEASE_APP_CLIENT_ID`
and secret `HF_RELEASE_APP_PRIVATE_KEY`. The release bot needs Contents write
access on the caller and permission to push release commits to main.

## Access

Restrict organisation secrets to selected trusted repositories. Review changes
to workflows and release tools carefully. Workflows in a selected repository
can use the key directly. Token scopes in these workflows limit each issued
token. They do not restrict other uses of the underlying App key. The shared
workflow repository itself needs no App keys.
