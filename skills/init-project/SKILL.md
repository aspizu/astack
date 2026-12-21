---
name: init-project
description: Initialize or configure an existing project.
---

## Repository

Initialize Git if the project is not already a repository.

Add system files such as `.DS_Store` to `.gitignore`.

Do not add `.gitkeep` files.

For new repositories, create the initial commit after setup.

## Git hooks

Use Lefthook.

Configure a separate step for each linter and type checker.

Run type checks on `pre-push`.

## GitHub Actions

Define all CI jobs in `.github/workflows/ci.yml`.

Use separate jobs rather than a matrix.

Upload build artifacts in the build job and download them in the deployment job.

## Security and telemetry

Enable package manager safeguards such as a minimum release age.

Disable telemetry.

## TypeScript

Configure `tsconfig.json` and `package.json`.

Use pnpm. Require `>=12.0.0` with `warn` enforcement instead of pinning a version.

Use [factory](https://github.com/aspizu/factory) for formatting and linting. Pin it to
the latest commit SHA.

### React App

Use Vite, shadcn/ui, Tailwind CSS, and `tw-animate-css`.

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
