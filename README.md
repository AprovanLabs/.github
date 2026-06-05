![Aprovan Labs](https://raw.githubusercontent.com/AprovanLabs/aprovan.com/main/docs/assets/header-labs.svg)
<br />
<a href="https://aprovan.com">
<img height="20" src="https://img.shields.io/badge/aprovan.com-ef4444?style=flat-square" alt="aprovan.com">
</a>
<a href="https://github.com/AprovanLabs/data-science">
<img height="20" src="https://img.shields.io/badge/-AprovanLabs-000000?style=flat-square&logo=GitHub&logoColor=white&link=https://github.com/AprovanLabs/" alt="Aprovan Labs GitHub" />
</a>
<a href="https://www.linkedin.com/company/aprovan">
<img height="20" src="https://img.shields.io/badge/-Aprovan-blue?style=flat-square&logo=Linkedin&logoColor=white&link=https://www.linkedin.com/company/aprovan)" alt="Aprovan LinkedIn">
</a>

GitHub templates and reusable workflows for [AprovanLabs](https://github.com/AprovanLabs)

*Structure following https://www.freecodecamp.org/news/how-to-use-the-dot-github-repository/*

## Reusable Workflows

Reusable workflows live in `.github/workflows/` and are available to all AprovanLabs repos via:

```yaml
uses: AprovanLabs/.github/.github/workflows/<workflow>.yml@main
```

### `lint-and-typecheck.yml`

Runs `pnpm run lint` and `pnpm run typecheck` in a pnpm monorepo.

**Inputs:**

| Input | Default | Description |
|---|---|---|
| `node-version` | `'20'` | Node.js version |
| `pnpm-version` | `''` | pnpm version (empty = read from `packageManager` field) |
| `working-directory` | `'.'` | Directory to run commands in |

**Example:**

```yaml
jobs:
  ci:
    uses: AprovanLabs/.github/.github/workflows/lint-and-typecheck.yml@main
    with:
      node-version: '20'
```

---

### `publish-packages.yml`

Builds and publishes all packages in a pnpm monorepo to npm.

**Inputs:**

| Input | Default | Description |
|---|---|---|
| `node-version` | `'20'` | Node.js version |
| `pnpm-version` | `''` | pnpm version |
| `registry-url` | `'https://registry.npmjs.org'` | npm registry |
| `publish-tag` | `'latest'` | npm dist-tag (e.g. `latest`, `dev`, `next`) |
| `working-directory` | `'.'` | Directory to run commands in |

**Secrets:**

| Secret | Required | Description |
|---|---|---|
| `npm-token` | yes | npm auth token |

**Example:**

```yaml
jobs:
  publish:
    uses: AprovanLabs/.github/.github/workflows/publish-packages.yml@main
    with:
      publish-tag: latest
    secrets:
      npm-token: ${{ secrets.NPM_TOKEN }}
```

---

### `bundle-app.yml`

Installs dependencies, runs a build command, and optionally uploads the output as a GitHub artifact. Supports Vite, Next.js, Astro, and any other bundler.

**Inputs:**

| Input | Default | Description |
|---|---|---|
| `node-version` | `'20'` | Node.js version |
| `pnpm-version` | `''` | pnpm version |
| `build-command` | `'pnpm run build'` | Build command to execute |
| `output-directory` | `'dist'` | Directory containing build output |
| `artifact-name` | `'app-bundle'` | Name for the uploaded artifact |
| `working-directory` | `'.'` | Directory to run commands in |
| `upload-artifact` | `true` | Whether to upload the build output |

**Example:**

```yaml
jobs:
  build:
    uses: AprovanLabs/.github/.github/workflows/bundle-app.yml@main
    with:
      build-command: pnpm --filter my-app build
      output-directory: apps/my-app/dist
      artifact-name: my-app
```
