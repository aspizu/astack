---
name: init-project
description: Initialize or configure an existing project.
---

## Before setup

Ask only unresolved questions in one message. Wait for answers before setup.

Is this an end-user app, a library, or both?

Should this be a pnpm monorepo or a single package?

Is the frontend a React app?

Should CI deploy the app or publish the library? If so, where?

## Repository

Do not add `.gitkeep` files.

For new repositories, create the initial commit after setup.

## pnpm monorepos

Include `packages/*` in `pnpm-workspace.yaml`.

Place end-user apps in `packages/app/` and libraries in `packages/<package-name>/`.

## Git hooks

Use Lefthook with a separate step for each linter and type checker.

Run type checks on `pre-push`.

## GitHub Actions

Define all CI jobs in `.github/workflows/ci.yml`.

Use separate jobs rather than a matrix.

For deployments, upload build artifacts in the build job and download them in the
deployment job.

## Security and telemetry

Enable package manager safeguards such as a minimum release age.

Disable telemetry.

## TypeScript

Use pnpm. Require `>=12.0.0` with `warn` enforcement instead of pinning a version.

Use [factory](https://github.com/aspizu/factory) for formatting and linting. Pin it to
the latest commit SHA.

### React App

Use Vite, shadcn/ui, Tailwind CSS, and `tw-animate-css`.

Use `@uidotdev/usehooks` for common React hooks.

Apply the shadcn/ui preset with `pnpm dlx shadcn@latest apply --preset b1D0dxqK`.

| Path              | Purpose                             |
| ----------------- | ----------------------------------- |
| `src/main.tsx`    | Entry point                         |
| `src/app.tsx`     | Root component (lowercase filename) |
| `src/components/` | Shared UI                           |
| `src/features/`   | Feature-specific code               |
| `src/lib/`        | Shared utilities                    |

Map `@/*` to `./src/*` in `compilerOptions.paths`.

Enable `resolve.tsconfigPaths` if the installed Vite version supports it. Otherwise,
configure a matching Vite alias.

Use the alias in `src/main.tsx`.

## Framework defaults

Disable intrusive development features such as Astro’s development toolbar.
