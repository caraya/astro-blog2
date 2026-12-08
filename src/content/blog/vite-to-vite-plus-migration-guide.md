---
title: "Migration Guide: Vite to Vite+"
date: 2027-01-13
tags:
  - vite
  - vite-plus
  - migration
admonition: true
math: true
---

This guide walks you through migrating an existing Vite project, whether a single application, a library, or a monorepo, to **Vite+ (`vp`)**. It explains how to prepare for migration, run the migrator, review its changes, handle manual follow-ups, and verify the result.

## Problem statement

Maintaining a frontend toolchain across projects means repeatedly installing and configuring tools, then managing their updates and compatibility. Vite+ addresses this by bringing the tools into one workflow.

Despite the name, **Vite+ is completely free and open source (MIT licensed)**. Its toolchain includes Vite (powered by Rolldown in Vite 8), Vitest, Oxlint (ESLint-compatible), Oxfmt (Prettier-compatible), `tsdown`, Vite Task (cached task runner), and `vp env` (Node & package-manager runtime management), available through a single `vite-plus` dependency, a unified `vite.config.ts`, and a single `vp` CLI.

<custom-admonition type="note" title="No Vendor Lock-In" no-icon>
  <p>Every underlying tool (Vite, Rolldown, Oxc, Vitest) is MIT licensed and works independently, and every piece of Vite+ is optional and configurable. You can opt out of tools that don't fit your workflow (such as <code>vp env</code>) and keep language- or framework-specific tools alongside it—for example, <code>vue-tsc</code> for Vue SFC type-checking, or dedicated tooling for non-JS languages like Python, Ruby, or Go in polyglot repos.</p>
</custom-admonition>

## Prerequisites

Before running the automated migrator, prepare your repository:

1. **Create a clean migration branch:**
   Start from a clean working tree so the migration diff is isolated and easy to review or revert.

   ```bash
   git switch -c chore/migrate-vite-plus
   git status
   ```

2. **Check your Node.js version:**
   Vite+ supports the following versions of Node.js:

   * Node.js 22.18.0 or later in the 22.x release line
   * Node.js 24.11.0 or later in the 24.x release line
   * Node.js 26.0.0 or later

3. **Meet minimum upstream versions:**
   * **Vite 7+**: Before migrating, match your project's Vite version to the version bundled with your target Vite+ release. Check that release's toolchain documentation to confirm its bundled Vite version; it must be Vite 7 or later.
   * **Vitest**: Check the Vitest version bundled with your target Vite+ release before upgrading. For the [Vitest 5 migration](https://viteplus.dev/guide/vitest-v5), if your project uses a version earlier than 4, upgrade to a compatible 4.x release first; 4.1.12 is the latest 4.x release at the time of writing. Keep your existing version if it is already 4.x or later. If it is newer than the target's bundled version, review the target release's migration guidance before proceeding; migration could otherwise downgrade Vitest.
4. **Keep existing manifests and `node_modules` intact:**
   Do **not** manually install `vite-plus` or pre-upgrade Vitest to its bundled version before migrating. `vp migrate` inspects your current `package.json`, lockfile, and installed packages to accurately detect your starting versions and preserve compatibility settings.
5. **(Optional) Record baseline timings:**
   If you want to measure your team's real-world speedup after migrating, time your current lint, format, type-check, and test commands before running `vp migrate`.

## Step 1: Install or Update the Global `vp` CLI

Install the global `vp` CLI if you haven't already:

**macOS / Linux:**

```bash
curl -fsSL https://vite.plus | bash
```

**Windows (PowerShell):**

```powershell
irm https://vite.plus/ps1 | iex
```

Open a new terminal session and verify the installation:

```bash
vp help
```

<custom-admonition type="note" title="Already have vp installed?" no-icon>
  <p>Run <code>vp upgrade</code> first so the global CLI has the latest migration rules. Use <code>vp toolchain --global</code> to check the global toolchain, including its bundled Vitest version. If you target a different Vite+ release, check that release's documentation instead.</p>
</custom-admonition>


## Step 2: Run `vp migrate`

Run the migrator from the root of your project. In interactive mode, it previews the planned changes before writing any files.

```bash
# Interactive migration of the current directory
vp migrate

# Migrate a specific directory
vp migrate ./path/to/project

# Non-interactive migration (useful for scripts or automation)
vp migrate --no-interactive
```

### Useful Migration Flags

| Flag | Description |
| :--- | :--- |
| `--no-interactive` | Runs the migration without interactive prompts. |
| `--hooks` / `--no-hooks` | Enables or skips setting up Vite+ Git hooks. |
| `--editor <name>` / `--no-editor` | Writes or skips editor configuration files. |
| `--agent <name>` / `--no-agent` | Writes or skips AI coding-agent instruction files. |

### Monorepo Rule

<custom-admonition type="warning" title="Monorepo Rule" no-icon>
  <p>In a monorepo, always run <code>vp migrate</code> <strong>once from the workspace root</strong>. Do not run it inside individual workspace packages. Migration updates shared lockfiles, workspace catalogs, and package-manager overrides across all members at once.</p>
</custom-admonition>

### What `vp migrate` Automates

* **Dependencies & Overrides:** Adds `vite-plus`, cleans up redundant direct dependencies (such as standalone ESLint, Prettier, or bundled tools), and configures package-manager overrides so all packages resolve consistent Vite and Vitest versions.
* **Config Consolidation:** Merges separate tool configurations (`vitest.config.*`, `.oxlintrc*`, ESLint, Prettier, `tsdown.config.*`, `tsup.config.*`, etc.) into `vite.config.ts`.
* **Import Rewrites:** Updates config, test, library-bundler, and plugin imports where appropriate.
* **Script Updates:** Updates `package.json` scripts to use the `vp` and `vpx` commands.
* **Formatting:** Formats the migrated files using Vite+'s built-in formatter.

## Step 3: Review Key Changes & Manual Follow-Ups

After `vp migrate` finishes, inspect `git diff` and review the areas below.

### 1. Unified `vite.config.ts`

Your configuration is consolidated under `defineConfig` from `'vite-plus'`. A typical migrated config looks like this:

```ts
import { defineConfig } from 'vite-plus';

export default defineConfig({
  // Standard Vite app/server options remain at the top level
  plugins: [],

  // Vitest configuration (migrated from vitest.config.ts)
  test: {
    environment: 'jsdom',
  },

  // Linting & formatting configuration (Oxlint / Oxfmt)
  lint: {
    // ...
  },
  fmt: {
    // ...
  },

  // Library bundling (migrated from tsdown.config.ts / tsup.config.ts)
  pack: {
    entry: ['src/index.ts'],
    dts: true,
    format: ['esm', 'cjs'],
  },

  // Staged file checks (replaces lint-staged)
  staged: {
    '*': 'vp check --fix',
  },
});
```

### 2. Import Rewrite Rules

`vp migrate` selectively rewrites imports to avoid breaking runtime or type behavior:

* **Rewritten:**
  * `vite` imports inside config entry files (`vite.config.*`, `vitest.config.*`) $\rightarrow$ `vite-plus`
  * `vitest` test imports $\rightarrow$ `vite-plus/test`
  * Vitest Playwright browser provider $\rightarrow$ `vite-plus/test/browser-playwright`
  * `tsdown` imports $\rightarrow$ `vite-plus/pack`
  * Oxlint plugin authoring APIs (`@oxlint/plugins`, `oxlint/plugins-dev`, and authoring bindings from `oxlint`) $\rightarrow$ `vite-plus/lint/plugins`
* **Intentionally Left As-Is:**
  * `vite` imports in non-config source files (they resolve automatically via the `@voidzero-dev/vite-plus-core` alias, since `vite-plus` does not re-export every internal Vite utility).
  * TypeScript module augmentations such as `declare module 'vitest'`.
  * Default, namespace, or bare side-effect `oxlint` imports.

### 3. Runtime & Package Manager Pinning (`vp env`)

If your team previously relied on `nvm`, `fnm`, or `volta` to keep everyone on the same Node.js and package manager versions, Vite+ includes `vp env`. It reads the Node version and package manager already declared by your project and resolves both automatically—helping ensure every contributor builds on the exact same runtime. (If you prefer your existing version manager, `vp env` is completely optional.)

### 4. Library Bundling Compatibility (`tsdown` / `tsup`)

If your project previously used `tsup` or an older version of `tsdown`, `vp migrate` may add compatibility settings with explanatory comments inside the `pack` block in `vite.config.ts`.

To clean these up safely:

1. Read each generated comment to understand the behavior difference.
2. Remove one compatibility setting at a time.
3. Run `vp pack` and verify your package's emitted files and consumer checks before moving to the next setting.

### 5. Git Hooks (Husky, Lefthook, `lint-staged`)

`vp migrate` **does not** automatically overwrite existing hook managers like `Husky`, `Lefthook`, `simple-git-hooks`, or `yorkie`. If one is detected, it leaves your existing setup intact and prints a warning.

To migrate manually to Vite+'s built-in Git hooks:

Unlike the general Vite+ requirements above, `vp staged` has stricter runtime requirements: Git 2.32.0 or later, and Node.js 22.22.1 or later in the 22.x release line, or Node.js 24.11.0 or later. These requirements apply to every machine that runs the pre-commit hook, including CI.

1. Add a `staged` block to `vite.config.ts`:

   ```ts
   import { defineConfig } from 'vite-plus';

   export default defineConfig({
     staged: {
       '*.{js,ts,jsx,tsx}': 'vp check --fix',
     },
   });
   ```

2. Create `.vite-hooks/pre-commit` with the following content and commit it with your project:

   ```sh
   vp staged
   ```

   Move any other pre-commit checks you want to keep into the new hook or the `staged` configuration, and migrate other hook types to their corresponding hook scripts. Run `vp staged` with representative files staged to check the configuration before switching.

3. Update your package's `prepare` lifecycle script to run `vp config`, preserving any other required setup. `vp config` performs project setup, including agent integration, and installs the dispatcher unless hooks are disabled or another hook directory is active. It does not create the pre-commit script.

4. Run `vp hooks enable` to install or refresh the dispatcher for this clone. Unlike `vp config`, this command manages the hook dispatcher without performing agent setup. Check `vp hooks status` to see the active dispatcher, `core.hooksPath`, and project hook scripts.

   If an existing manager owns `core.hooksPath`, do not assume both hook directories will run. Follow the [commit hooks migration guidance](https://viteplus.dev/guide/commit-hooks) to switch safely. For Husky, preserve the checks you need and remove its dependency and lifecycle commands before using `vp hooks enable --replace-husky` if the old hook files remain. This option switches the current clone; hooks in the old directory no longer run.

5. Verify the new pre-commit hook by making a test commit with representative staged files and confirming that the expected checks run. Once verified, remove any remaining obsolete hook-manager and `lint-staged` configuration and dependencies.

#### Advanced `staged` Patterns (Conditional Checks)

For more nuanced rules—such as checking certain directories without auto-fixing them (e.g., code samples or exercises where autofixes could alter meaning)—`staged` also accepts a function receiving the list of matched files:

The following configuration is adapted with permission from Ben Hong's [staged-check example](https://www.bencodezen.io/blog/why-i-switched-to-vite-plus). It separates content files from files that can be automatically fixed and safely quotes filenames.

```ts
import { defineConfig } from 'vite-plus';

export default defineConfig({
  staged: {
    '*.{ts,vue,md,json}': (files) => {
      const content = files.filter((f) => /\/(exercises|lessons)\//.test(f));
      const other = files.filter((f) => !content.includes(f));
      const contentCode = content.filter((f) => /\.(ts|vue)$/.test(f));
      const appCode = other.filter((f) => /\.(ts|vue)$/.test(f));
      const quoteFiles = (paths: string[]) => paths.map((path) => "'" + path.replace(/'/g, "'\\''") + "'").join(' ');

      return [
        // Guard against empty arrays: calling `vp check` with no files checks the whole repo
        ...(other.length ? [`vp check --fix --no-lint ${quoteFiles(other)}`] : []),
        ...(content.length ? [`vp check --no-lint ${quoteFiles(content)}`] : []),
        ...(appCode.length ? [`vp check --fix --no-fmt ${quoteFiles(appCode)}`] : []),
        ...(contentCode.length ? [`vp check --no-fmt ${quoteFiles(contentCode)}`] : []),
      ];
    },
  },
});
```

<custom-admonition type="warning" title="Guard Conditional Files" no-icon>
  <p>Always guard conditional file arrays when generating dynamic <code>vp check</code> commands inside a <code>staged</code> function. Passing no file arguments causes <code>vp check</code> to scan the entire repository instead of only staged files.</p>
</custom-admonition>

### 6. Framework-Specific Type-Checking (e.g., Vue)

`vp check` performs `.ts` type-checking alongside linting and formatting when both `lint.options.typeAware` and `lint.options.typeCheck` are set to `true` in `vite.config.ts`. `vp migrate` enables both by default, but check your configuration to confirm. Framework-specific template compilers still need to run alongside it. For Vue projects, keep `vue-tsc --noEmit` in your check/CI workflow to type-check `.vue` Single File Components (e.g., `vp check && vue-tsc --noEmit`).

## Step 4: Command Mapping Reference

Update your team's daily workflows and documentation to use the unified `vp` CLI:

| Previous Command | Vite+ Command | Purpose |
| :--- | :--- | :--- |
| `nvm` / `fnm` / `volta` | `vp env` | Manage and pin Node.js and package manager versions |
| `npm install` / `pnpm install` | `vp install` | Install dependencies via your detected package manager |
| `vite` | `vp dev` | Start the development server |
| `vite build` | `vp build` | Build applications for production |
| `vite preview` | `vp preview` | Preview the production build locally |
| `vitest` | `vp test` | Run tests with bundled Vitest |
| `eslint` + `prettier` + `tsc` | `vp check` | Run formatting and linting, plus `.ts` type-checking when enabled |
| `tsc --noEmit` | `vp check --no-fmt --no-lint` | Run `.ts` type-checking only when enabled |
| `eslint` / `oxlint` | `vp lint` | Run the linter directly |
| `prettier` / `oxfmt` | `vp fmt` | Run the formatter directly (`vp fmt --check` to verify) |
| `husky` + `lint-staged` | `vp hooks enable` + `staged` config | Install Git hooks and run checks on staged files |
| `tsdown` / `tsup` | `vp pack` | Build libraries or standalone artifacts |
| `tsx` / `ts-node` / `oxnode` | `vpx` | Execute TypeScript files or package binaries |
| `npm run <script>` | `vp run <script>` (`vpr`) | Run custom `package.json` scripts and cached workspace tasks |

For both type-checking commands, set `lint.options.typeAware` and `lint.options.typeCheck` to `true` in `vite.config.ts`.

<custom-admonition type="note" title="Reserved Commands" no-icon>
  <p>Built-in commands (<code>vp dev</code>, <code>vp build</code>, <code>vp test</code>, etc.) are reserved and cannot be overridden by <code>package.json</code> script names. Always use <code>vp run &lt;script&gt;</code> (or the shorthand <code>vpr &lt;script&gt;</code>) to invoke custom scripts.</p>
</custom-admonition>



## Step 5: Verify the Migration

Run the core verification commands from your project root and inspect each output:

```bash
# 1. Verify dependency resolution and lockfile consistency
vp install

# 2. Verify formatting, linting, and type-checking
vp check
# (Vue projects: also run `vue-tsc --noEmit`)

# 3. Verify your test suite passes
vp test

# 4. Verify production app or library builds
vp build   # For applications
vp pack    # For libraries
```

<custom-admonition type="tip" title="Tip" no-icon>
  <p>If your project had extensive formatting differences, consider committing the structural migration changes first and the formatting changes in a separate commit to keep pull request reviews clean.</p>
</custom-admonition>

## What to Expect: Real-World Performance

Vite+ replaces JavaScript-based linters and formatters with Rust-based tools (Oxlint and Oxfmt). Faster linting and formatting checks can shorten feedback loops when you run them in pre-commit hooks or CI pipelines.

In a [real-world benchmark](https://www.bencodezen.io/blog/why-i-switched-to-vite-plus), Ben Hong measured a strictly typed Vue 3 + Node codebase with about 1,400 TypeScript and Vue files (~97,000 lines) on an Apple M1 Max. Median results across three warm runs showed `vp check` completing format, lint, and TypeScript checks in 4.5 seconds, compared with 26.4 seconds for Prettier, ESLint, and `tsc` combined. Speedups varied by task, and test times were about the same. See the article for the full methodology and results.

Your results will depend on your project and workflow. Performance may not be the deciding factor when choosing between Vite+ and your existing Vite setup. Consider your team's familiarity with its current tools, the convenience of a unified workflow, and whether custom tools and integrations work with your proposed Vite+ setup. Test the migration against your project's needs before deciding which approach to use.

## Step 6: Update CI/CD Pipelines

### GitHub Actions

Replace separate Node.js setup, package-manager setup, and dependency caching steps with the official `voidzero-dev/setup-vp` action:

The action runs `vp install` by default, and this example keeps that default. If you set `run-install: false`, add a separate `vp install` step before running project commands.

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Pin to an exact release tag or commit SHA (do not use floating @v1)
      - uses: voidzero-dev/setup-vp@<exact-release-tag-or-sha>
        with:
          node-version: '22'
          cache: true

      - run: vp check
      - run: vp test
      - run: vp build
```

<custom-admonition type="warning" title="Important" no-icon>
<p>Always pin <code>voidzero-dev/setup-vp</code> to an <strong>exact release tag or full commit SHA</strong> from the <a href="https://github.com/voidzero-dev/setup-vp/releases">setup-vp releases</a>. The floating <code>@v1</code> tag is no longer updated.</p>
</custom-admonition>

### GitLab CI/CD & Azure Pipelines

`voidzero-dev/setup-vp` also provides official templates for GitLab CI/CD and Azure Pipelines. When using GitLab CI/CD, remember that the version reference appears in both the `include` URL and `setup-ref`, so update both when upgrading.

## Troubleshooting

* **Duplicate Vitest instances or broken mocks:**
  If a third-party dependency declares a non-optional `vitest` peer dependency, `vp migrate` keeps a pinned `vitest` entry matching the bundled version. You can check the exact bundled version at any time with `vp toolchain vitest` and ensure your package-manager overrides pin to that version.
* **Migrator behaves unexpectedly on a project that already has an older `vite-plus`:**
  Run `vp upgrade` to ensure the global CLI is up to date. When the local project's `vite-plus` is older, `vp migrate` delegates to the newer global CLI.
* **Task caching warnings on `vp run`:**
  If `vp migrate` flags task cache settings that cannot be automatically converted, run `vp run` to list the affected tasks and move their caching options into `vite.config.ts` manually.
* **`staged` hook checks the entire repository instead of changed files:**
  If you use a custom function in `staged` to filter files, ensure you don't emit a `vp check` command with an empty file list, as calling `vp check` without file arguments runs across the whole repo.
