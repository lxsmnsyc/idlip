# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

idlip is a resumable UI framework built on Model-View-Update. It compiles TSX function components into server-rendered HTML plus small client chunks. The page runs no component code on load: the server writes the model into the page, and the first click loads only the handler it runs and the bindings of the model paths that handler changed. See `README.md` for the user-facing API and `website/docs/` for the guides.

## Commands

pnpm workspace, Node 22 or newer. Run from the root unless noted.

```bash
pnpm install
pnpm build          # packages/* and examples/*. Run it before lint and typecheck: both read built declarations.
pnpm lint           # oxlint --type-aware (lint:fix to fix)
pnpm format:check   # oxfmt (pnpm format to write)
pnpm typecheck
pnpm test           # vitest in packages/* and examples/*
pnpm e2e            # Playwright in e2e/ (needs Node 22.18+ and `pnpm --filter e2e exec playwright install chromium`)
```

CI (`.github/workflows/check.yml`) runs exactly: install, build, lint, format:check, typecheck, test, then e2e on Node 24. It skips changes under `docs/**`.

Single tests, from `packages/idlip`:

```bash
pnpm vitest run test/compiler/view/codegen/nesting.test.ts
pnpm vitest run -t "name of the test"
pnpm generate       # regenerate src/core/helpers-source.ts after editing core/helpers.ts or core/dynamic.ts (build runs it too)
```

Golden updates (a change to a chunk's exports rewrites goldens): `UPDATE_TRY=1 pnpm vitest run test/try`, `UPDATE_NESTED=1 pnpm vitest run test/compiler/view/codegen/nesting`, plus the fixture tests (`test/fixtures`).

Website (`website/`): `pnpm -C website build`, `test`, `check:samples`, `check:reference`. Vercel builds the site, CI does not, so run the website build locally after changes to the compiler, the loader or the website.

Benchmarks: `pnpm -C benchmarks/harness bench [--scenario todos|rows|dashboard] [--no-build]`. The root scripts and oxlint skip `benchmarks/`. See `benchmarks/README.md`.

Releases use changesets (`.changeset/`); only `packages/**` is published.

## Layout

- `packages/idlip`: the one published package. Entry points (`tsdown.config.ts`): `idlip` (`src/index.ts`), `idlip/server`, `idlip/client`, `idlip/compiler`, `idlip/vite`, `idlip/testing`, `idlip/jsx-runtime`. `idlip/helpers` and `idlip/templates` are virtual modules the Vite plugin serves.
- `examples/`: apps built and tested by the root scripts (`todo` is the reference app for the loader budget and the e2e suite).
- `e2e/`: Playwright specs against the examples and the website.
- `website/`: docs site (markdown in `website/docs/`, live samples and REPL).
- `benchmarks/`: apps of idlip and other frameworks plus the measuring harness.
- `docs/`: proposals, debates and the parallel roadmap (`docs/roadmaps/core/`, with its own `CLAUDE.md` rules for node agents). Not build input.

## Architecture

The pipeline crosses four parts of `packages/idlip/src`; read the `CLAUDE.md` in each folder before editing it, since they hold the measured constraints (byte budgets, golden files, chunk naming).

1. **Compiler** (`compiler/`). `compile()` in `compiler/index.ts` runs `view/analyze` (TSX to view IR), `update/` (handlers: `let` is the model, `const` derived values, functions handlers, `return` the view), `view/codegen` (server render, client templates, bindings, lists, event functions) and `joinSites`. The output is a `CompileResult` with one or more components, a manifest and chunks. Shared types live in `core/format.ts`. Read components through `listCompiled(result)`, not `result.manifest` alone.
2. **Vite plugin** (`vite/`). Compiles `.tsx` files matched by `modules` that hold a function component, splits client code into chunks per handler and binding (kinds `handler`, `binding`, `list`, `task`, `source`, `try`, `view`), serves the shared helpers and templates modules, sets the `__IDLIP_HAS_*__` feature flags from the compile result (`vite/features.ts` `DETECTORS`), handles HMR, styles, component packages, skew retention (`build.js`) and the server-only check.
3. **Server** (`server/`). `render`, `renderToResponse`, `renderToStream` write the whole document from the root component (the root renders `<html>`), then add the doctype, the event listener, the loader script and the state script (model serialized with seroval, chunk map, loader URL).
4. **Client loader** (`client/`). On an event, the listener queues it and the loader fetches the handler chunk, the helpers and the binding chunks of the changed paths in one round trip (`client/loader/resume.ts`), runs the handler on the model and patches the DOM (`client/patch/`). The loader has a hard 4096 B gzip budget with every flag off; optional features sit behind `HAS_*` flags in `client/features.ts`.

`core/` holds code shared by compiler, server and client (format, helpers, url safety, trusted HTML). `sources/` holds the subscription sources (`timer`, `socket`, `eventSource`, `media`). `testing/` holds `mount`, which runs a component in a DOM test with the real compiled chunks.

Tests in `packages/idlip/test` mirror `src`. `test/differential` renders subjects on the server and through client clones and compares the DOM; a new node kind needs a differential subject. Tests never wait a fixed time: use `settled()` and `until` from `idlip/testing`.

## Conventions

- One syntax: TSX function components with plain `let`, `const` and `function`. No markup DSL, no compile-time marker APIs.
- Raw HTML reaches the page only through `trusted(...)`; bound URL attributes go through `safeUrl$`.
- Generated helper names end in `$` and are listed in `HELPER_NAMES`; generated locals start with `$`.
- oxlint ignores `docs/`, `benchmarks/`, `.claude/`, `dist/` and the generated `helpers-source.ts`.
