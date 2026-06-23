# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the Angular framework source repository (version 20.x). It is a monorepo containing the Angular framework packages, the documentation site (angular.dev), Angular DevTools browser extension, and supporting tooling. The primary package manager is **yarn** (v1); npm is explicitly not supported.

## Commands

### Setup

```sh
yarn install
```

### Building

```sh
yarn build                          # Build all packages to dist/packages-dist/
yarn bazel build packages/core      # Build a specific package
yarn bazel build packages/...       # Build all packages
```

### Testing

```sh
# Test a specific package in Node
yarn test packages/core/test:test

# Test a specific package in Karma (browser)
yarn test packages/core/test:test_web

# Test all packages
yarn test packages/...

# Test only the core tests (all targets under the package)
yarn test //packages/core/...

# Run tests with debug mode (attaches Node inspector)
yarn bazel test packages/core/test:test --config=debug

# Debug a Karma test
yarn bazel run packages/core/test:test_web_debug
# Then open http://localhost:9876/debug.html in your browser

# Run CI-equivalent tests (excludes integration, adev, devtools, ssr-benchmarks)
yarn test:ci
```

### Linting & Formatting

```sh
yarn lint                                      # Run tslint + check formatting

# Format files
yarn ng-dev format changed [shaOrRef]          # Format files changed since sha (default: main)
yarn ng-dev format all                         # Format all files
yarn ng-dev format files <files...>            # Format specific files
```

### Public API Checks

When you modify a public API in any supported package, you must update the golden file:

```sh
yarn bazel run //packages/<modified_package>:<modified_package>_api.accept
# Example: yarn bazel run //packages/core:core_api.accept

# Check current golden status without updating
yarn public-api:check

# Update all public API goldens
yarn public-api:update
```

### Circular Dependency Checks

```sh
yarn ts-circular-deps:check
```

### Docs Site

```sh
yarn docs              # Build and serve angular.dev locally (NOT for CI)
yarn docs:build        # Build docs without serving
```

### DevTools

```sh
yarn devtools:devserver                # Run Angular DevTools in watch mode
yarn devtools:build:chrome             # Production build for Chrome
yarn devtools:build:firefox            # Production build for Firefox
yarn devtools:test                     # Run DevTools tests
```

### Testing Local Changes in a Project

```sh
yarn ng-dev misc build-and-link <path-to-local-project>
```

When using a locally linked project, disable Angular CLI cache with `ng cache disable`.

### Benchmarks

```sh
yarn benchmarks run
yarn benchmarks run-compare main
yarn benchmarks run-compare <sha> [bazel-target]
```

## Architecture

### Monorepo Structure

- **`packages/`** — Angular framework npm packages (`@angular/core`, `@angular/common`, etc.)
- **`adev/`** — The angular.dev documentation site (itself an Angular app)
- **`devtools/`** — Angular DevTools browser extension
- **`modules/`** — Benchmarks and playground apps (not published to npm)
- **`tools/`** — Build tooling, symbol extractors, type helpers
- **`goldens/`** — Public API golden files and size-tracking snapshots
- **`scripts/`** — CI/release scripts and benchmark runners
- **`.ng-dev/`** — ng-dev tool configuration (release, format, commit-message, PR)

### Build System

The repository uses **Bazel** (via `bazelisk`) as the primary build and test system. Almost all build, test, and lint targets are Bazel targets. Bazel is invoked via `yarn bazel` or `yarn test` — never install `bazel`/`bazelisk` globally. Build outputs are placed in `dist/` (symlinks are prefixed with `dist/` as configured in `.bazelrc`).

TypeScript scripts in `scripts/` and `.ng-dev/` use `tsx` to run directly without prior compilation.

### Package Layout

Each package under `packages/` follows this pattern:
- `index.ts` — package entry point
- `public_api.ts` — defines what is exported to the public API
- `src/` — implementation source
- `test/` — tests
- `testing/` — testing utilities exposed to consumers
- `BUILD.bazel` — Bazel build targets

The `@angular/compiler` package is explicitly **private API** — it can change without notice. Only the command-line usage of `@angular/compiler-cli` (not its API) is in the public API.

### Internal/Private Symbol Convention

- Symbols prefixed with `ɵ` (barred-o, `ǵ`) or `ɵɵ` are private internal API — they may be changed at any time.
- Symbols prefixed with `_` are also private.
- Class constructors of injectable services/directives are not public API.

### `packages/core` Key Subsystems

- `src/render3/` — Ivy/render3 runtime (component rendering, view creation)
- `src/di/` — Dependency injection system
- `src/change_detection/` — Change detection
- `src/signals/` — Signals reactivity implementation
- `src/hydration/` — SSR hydration
- `src/defer/` — Deferred loading (`@defer`)
- `src/application/` — Application bootstrapping
- `primitives/` — Low-level primitives (signals, di, event-dispatch, dom-navigation)

### Public API Governance

All public APIs are tracked in `goldens/public-api/<package>/<package>.d.ts`. When changing any exported symbol, type, or interface in a supported package, the golden file must be updated with `yarn bazel run //packages/<pkg>:<pkg>_api.accept` or the CI `public-api` check will fail.

Supported public packages (subject to SemVer): `animations`, `common`, `core`, `elements`, `forms`, `platform-browser`, `platform-browser-dynamic`, `platform-server`, `router`, `service-worker`, `upgrade`.

### Branching Model

- `main` always represents the next pre-release version (published as `next` on npm).
- Patch/minor/major releases live on `X.Y.x` branches.
- Every PR must carry exactly one `target: patch | minor | major | rc | lts` label — the ng-dev tooling uses these to cherry-pick to appropriate branches.

## Commit Message Format

All commits must follow the Angular commit convention (used for automated changelog generation):

```
<type>(<scope>): <short summary>
```

- **type**: `build` | `ci` | `docs` | `feat` | `fix` | `perf` | `refactor` | `test`
- **scope**: package name or one of `dev-infra`, `devtools`, `docs-infra`, `migrations`, `packaging`, `changelog`
- **summary**: imperative, present tense, not capitalized, no period
- **body**: required for all types except `docs`; minimum 20 characters; explain the *why*
- **footer**: for breaking changes (`BREAKING CHANGE: ...`) or deprecations (`DEPRECATED: ...`), and issue references (`Fixes #...`)

## Coding Standards

- Code follows the [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html), line length capped at **100 characters**.
- Formatting is enforced by `prettier` via `yarn ng-dev format`.
- All public API methods must have JsDoc with `@param` and `@returns`.
- Boolean JsDoc descriptions use "Whether..." not "True if...".
- Do **not** suffix observables with `$`.
- Do **not** prefix interfaces with `I`.
- Use `UPPER_SNAKE_CASE` for constants and injection tokens.
- Import `of` from `rxjs` as `observableOf`: `import {of as observableOf} from 'rxjs'`.
- Prefer `for`/`for of` over `Array.prototype.forEach`.
- Use `readonly` members wherever possible; avoid getters/setters except for `@Input` properties.
- Avoid `any`; prefer generics or `unknown`.

## Testing Conventions

- Tests use **Jasmine** and run via Bazel targets (`yarn test <target>`).
- To focus on a single test during debugging, use `fit(...)` instead of `it(...)`.
- Karma targets have a corresponding `_debug` target for browser debugging (e.g., `test_web_debug`).
- Test class names should be descriptive (`FormGroupWithCheckboxAndRadios`, not `Comp`).
- Test names should read as sentences: `it('should not reuse routes upon location change', ...)`.
