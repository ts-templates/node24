[![test](https://github.com/ts-templates/node24/actions/workflows/test.yml/badge.svg)](https://github.com/ts-templates/node24/actions/workflows/test.yml)

# @ts-templates/node24

Template for TypeScript project using Node.js v24

## ✨ Features

- Test by [Node.js's test runner](https://nodejs.org/docs/latest-v24.x/api/test.html)
  - Run on Pull request by GitHub Actions
- Manage Node.js version by [nvm](https://github.com/nvm-sh/nvm)
- Manage dependency updates by [Renovate](https://renovatebot.com/)

## Local development

Local development and CI use the Corepack bundled with Node.js to run the npm version pinned in `package.json`. CI runs `corepack enable npm` before invoking npm.

```sh
nvm install
nvm use
corepack npm ci
corepack npm test
```

Review new dependency install scripts with `corepack npm install-scripts ls`. Deny unnecessary scripts in `allowScripts` and approve only reviewed, exact package versions.
