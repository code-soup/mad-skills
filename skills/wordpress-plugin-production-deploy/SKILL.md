---
name: wordpress-plugin-production-deploy
description: |
  Configure GitHub Actions to build a WordPress plugin on develop and force-push a clean production branch
  (master/main) using code-soup/wp-plugin-production-deploy. Use when setting up dual-branch release workflows,
  .deployignore, npm build + Composer --no-dev, or trimming dev-only files from distributable plugin repos.
metadata:
  author: code-soup
  version: "1.0"
  repository: https://github.com/code-soup/mad-skills
  action-repository: https://github.com/code-soup/wp-plugin-production-deploy
---

# WordPress plugin production deploy (GitHub Action)

Composite action **[code-soup/wp-plugin-production-deploy](https://github.com/code-soup/wp-plugin-production-deploy)** (pin e.g. `@v1.0.0`):

1. `npm ci` and run your build command
2. `composer install --no-dev --optimize-autoloader` (optional)
3. Copy allowlisted paths into a temp tree
4. Apply `.deployignore` exclusions (if present)
5. Init a fresh git repo and **force-push** to the production branch

## When to use

| Situation | Do this |
|-----------|---------|
| `develop` has `src/`, webpack, tests; production branch must be runtime-only | Use this action on push to `develop` or `workflow_dispatch` |
| Need to exclude paths after the allowlist copy | Add `.deployignore` at repo root (gitignore-style) |
| Production branch is `main` not `master` | Set `target-branch: main` |
| No PHP deps | `composer-install: false` |

## Branch strategy

- **Development branch** — source, tooling, dev dependencies, CI config
- **Production branch** — built `dist/`, `includes/`, production `vendor/`, bootstrap PHP, readme/changelog only

The action **overwrites** the production branch history each run (force push from a new orphan commit).

## Minimal workflow

```yaml
name: Deploy Production

on:
  workflow_dispatch:
  push:
    branches:
      - develop

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          ref: develop
          fetch-depth: 0

      - name: WordPress Plugin Production Deploy
        uses: code-soup/wp-plugin-production-deploy@v1.0.0
```

Checkout must use the **development** ref (`develop`) with full history if your workflow needs it; the action builds from the current workspace after checkout.

## Inputs

| Input | Default | Notes |
|-------|---------|--------|
| `node-version` | `22` | For `setup-node` |
| `php-version` | `8.1` | For Composer |
| `build-command` | `npm run build:prod` | Override if your script is `npm run build` |
| `composer-install` | `true` | Set `false` when plugin has no Composer runtime deps |
| `target-branch` | `master` | e.g. `main` for newer repos |
| `production-files` | see below | Space-separated paths copied before `.deployignore` |
| `use-deployignore` | `true` | Set `false` to skip `.deployignore` |

Default `production-files`:

```text
includes vendor dist languages templates
index.php run.php uninstall.php
LICENSE.txt README.md CHANGELOG.md
```

Customize when your plugin uses different runtime roots (e.g. `assets` instead of `dist`):

```yaml
with:
  build-command: npm run build
  target-branch: main
  production-files: includes vendor dist assets index.php README.md
```

## `.deployignore`

Created at **repository root** on the develop branch. Applied **after** copying `production-files` into the temp release tree.

```gitignore
# Development
src/
node_modules/
.github/
docs/

# Tooling manifests (already excluded if omitted from production-files)
package.json
composer.json
webpack.config.js

# Vendor noise
vendor/bin
vendor/*/tests
```

Patterns: one per line, `#` comments, blank lines ignored; simple globs supported by the action shell step.

## Repository requirements

- `package.json` with a production build script matching `build-command`
- `composer.json` if `composer-install` is true
- Development branch containing sources; production branch may not exist yet (created on first deploy)

## Advanced example

```yaml
- uses: code-soup/wp-plugin-production-deploy@v1.0.0
  with:
    node-version: "20"
    php-version: "8.2"
    build-command: npm run build
    target-branch: main
```

## Offline reference

Full composite step implementation: [references/action.yml](references/action.yml). Upstream docs: [wp-plugin-production-deploy README](https://github.com/code-soup/wp-plugin-production-deploy/blob/master/README.md).

## Related Mad Skills

- `wordpress-vendor-scoping-plugins` — scope Composer deps before they land in production `vendor/`
- `php-coding` — hub for PHP/WordPress development skills