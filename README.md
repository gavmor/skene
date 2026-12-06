# skene

A web page as a semantic **Scene**, and the perceive → decide → act loop that
drives it toward a goal. Extracted from
[aristodromos](https://github.com/gavmor/aristodromos), the browser extension
that hosts it. Nothing in here knows about extensions, ports or storage, and
nothing in here knows about any particular site or application.

| Import | What | Needs |
|---|---|---|
| `@gavmor/skene/core` | `Scene` and its patches, `buildActionSchema`, `SceneStore`, `TabScene` (frames → one Scene), `AgentLoop`, the `Brain`/`Decision` seam, `describeScene`, `createGatedBrain` | — |
| `@gavmor/skene/dom` | `SceneProjector`, `applyPlan`, `handlePlan`: perceive and act on a live document (content script, jsdom, a Playwright page) | a DOM |
| `@gavmor/skene/brains/system-one` | the `/v1/systemone` classifier brain, its questions and playbooks | `fetch` |
| `@gavmor/skene/brains/ai-sdk` | the AI SDK brain and free-text value filler | `ai` |
| `@gavmor/skene/training` | verified runs → Jeff `TrainingRow`s for a System One adapter | — |
| `@gavmor/skene/tracing` | OpenInference DECISION spans for classifier calls | `@opentelemetry/*`, `@arizeai/openinference-*` |

The optional dependencies are peer dependencies: install only what the subpaths
you import need.

## Use

Each GitHub Release carries a built tarball; depend on it by URL, so nothing
builds on install:

```bash
pnpm add https://github.com/gavmor/skene/releases/download/v0.1.1/gavmor-skene-0.1.1.tgz
```

For local development against a checkout: `pnpm link ../skene` (after `pnpm build`).

## Release

Bump `version` in `package.json`, merge, then publish a GitHub Release tagged
`v<version>` (`gh release create v0.1.1 --generate-notes`). The Release workflow
checks the tag against `package.json`, runs the gates, builds, and attaches
`gavmor-skene-<version>.tgz`.

## Develop

| Command | |
|---|---|
| `pnpm test` | Vitest (jsdom) |
| `pnpm typecheck` | `tsc` over everything, plus `src` as Node resolves it (NodeNext) |
| `pnpm lint` | Oxlint plus the Oxfmt format check (`pnpm lint:fix` to apply safe fixes and format) |
| `pnpm fmt:check` / `pnpm fmt` | Check / apply Oxfmt formatting |
| `pnpm cpd` | jscpd copy-paste detection |
| `pnpm build` | emit `dist/` |
| `pnpm probe` | live probe against a running System One server (not a gate) |

Lefthook runs typecheck, lint, tests and cpd before every commit; CI runs the
same, plus the build and `pnpm check:node`.

Lint and format are Oxlint and Oxfmt only; Biome is gone. Oxlint runs its
`correctness` category with `--deny-warnings`. Formatting is scoped to the
JavaScript, TypeScript and JSON files Biome used to check; HTML fixtures are
excluded, and package and import sorting are not enabled in Oxfmt.

Dropped with Biome, accepted deliberately: its `recommended` lint preset beyond
the correctness rules Oxlint denies, the `organizeImports` assist, and the
`tests/**`/`e2e/**` `noNonNullAssertion` override those rules needed. Oxfmt can
produce different layouts from Biome despite matching settings.
