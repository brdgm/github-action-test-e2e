github-action-test-e2e
======

Composite GitHub Action to run E2E tests (Playwright) for a brdgm.me application.

After `npm ci --ignore-scripts`, the action installs Chromium headless shell and its system
dependencies using the Playwright version from the project's lockfile. Tests
must use headless Chromium, not other browsers or branded Chrome.

Usage example:

```yaml
name: Test E2E

on:
  push:
    branches:
      - develop
  pull_request:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: brdgm/github-action-test-e2e@v1
```

## Releasing

GitHub automatically generates release notes for new releases.

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags). Push the release tag as a user or with a token other than `GITHUB_TOKEN` so it triggers the workflows.
