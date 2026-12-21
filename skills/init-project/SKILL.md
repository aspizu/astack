---
name: init-project
description: Initialize or configure an existing project.
---

Make sure the following items exist in the project:

## Git repository

gitignore files such as `.DS_Store` Create an initial commit after setting up the
project. Do not add `.gitkeep` files

## A commit hook manager

Lefthook with separate steps for each linter/typechecker. Typechecking at pre-push.

## Formatter, Linter

For typescript, use https://github.com/aspizu/factory, pin to latest commit hash.

## Project

For typescript, tsconfig, package.json with pnpm (don't pin pnpm version, use >=12.0.0
with warn)

## Vite React projects

Map `@/*` to `./src/*` in TypeScript's `compilerOptions.paths`. On Vite versions that
support it, enable `resolve.tsconfigPaths` so Vite reads the same mapping. Otherwise
configure a matching Vite alias. Use the alias in the entry point and verify it with
type checking and a production build.

Keep `src/main.tsx` as the entry point. Put the root `app.tsx` (lowercase) in `src/`,
shared UI in `src/components/`, feature-specific code in `src/features/`, and shared
utilities in `src/lib/`.

## Github Actions

one ci.yml with separate jobs. do not use matrix. deploy using upload and download
artifact

## Security

enable security options for the package manager like minimum release age.

## Disable telemetry and framework annoyances

Disable astro toolbar
