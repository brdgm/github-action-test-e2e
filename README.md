github-action-test-e2e
======

Composite GitHub Action to run E2E tests (Playwright) for a brdgm.me application.

After `npm ci`, the action installs Chromium headless shell and its system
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
