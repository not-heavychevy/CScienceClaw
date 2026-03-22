# Repository Guidelines

## Project Structure & Module Organization

`src/` contains the core TypeScript runtime, CLI, and gateway logic; most unit tests live beside source as `*.test.ts`. `ui/` is the Vite-based web UI. `apps/android/` contains the Android client under `app/src/main` with unit tests in `app/src/test`. `extensions/` and `packages/` hold workspace packages, `mcp-servers/` contains Python services, and `skills/` stores domain skill packs. Use `docs/`, `assets/`, `test/`, and `test-fixtures/` for documentation, shared test helpers, and fixtures. Check for nested `AGENTS.md` files before editing a subtree.

## Build, Test, and Development Commands

- `pnpm dev` or `pnpm start`: run the local Node runtime.
- `pnpm ui:dev`: start the UI dev server; `pnpm ui:build` builds it.
- `pnpm build`: build the main TypeScript artifacts and generated metadata.
- `pnpm check`: local gate for formatting, linting, and type-aware checks.
- `pnpm test`, `pnpm test:gateway`, `pnpm test:e2e`, `pnpm test:coverage`: fast lane, gateway integration, end-to-end, and coverage.
- `pnpm --dir ui test`: run UI Vitest suites.
- `pnpm android:test`, `pnpm android:lint`, `pnpm android:format`: Android unit tests and ktlint passes.

## Coding Style & Naming Conventions

Use Node `>=22.12.0` with `pnpm@10`. TypeScript uses ESM imports, 2-space indentation, and semicolons. Prefer descriptive file names with existing suffix patterns such as `*.test.ts`, `*.node.test.ts`, and `*.browser.test.ts`. Run `pnpm format` (`oxfmt`) and `pnpm lint` (`oxlint --type-aware`) before committing. Kotlin formatting is enforced by ktlint. Python files in `mcp-servers/` and `skills/` follow Ruff with a 100-character line limit.

## Testing Guidelines

Keep tests close to the code they cover when possible. Vitest is the default framework for Node and UI code; Android uses `*Test.kt`, and Python tests follow `test_*.py`. For a broad pre-PR check, run `pnpm check`, `pnpm build`, `pnpm test`, and `pnpm check:docs`. Unit coverage targets are 70% for lines, branches, functions, and statements.

## Commit & Pull Request Guidelines

Recent commits use short, imperative subjects, with prefixes when helpful: `fix:`, `style:`, `clean up:`. Keep PRs tightly scoped. Include a brief summary, linked issue(s), user-visible behavior changes, security impact, exact verification steps, and evidence such as logs, test output, or screenshots for UI/Android work. State what you did not verify, and never commit secrets; use `.env.example` as the starting point for local configuration.
