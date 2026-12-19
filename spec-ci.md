# Spec — CI (spec-ci)

Continuous integration today (build-only) and the plan.

## 1. Pipeline (`.github/workflows/ci.yml`)

```yaml
triggers:  push → main, pull_request → main
jobs:
  build (ubuntu-latest, node 20, npm cache)
    - Build client:  npm ci && npm run build     # tsc && vite build
    - Build server:  (server/) npm ci && npm run build   # tsc
```

Green runs in history; the gate is **type-safety + bundling** on both sides.

## 2. Gates and why each exists

| Gate | Catches |
|---|---|
| client `tsc` | type errors across pages/stores/components |
| `vite build` | bundling/import-resolution breaks |
| server `tsc` | API type errors, ESM/NodeNext issues |

## 3. What's missing (the honest list)

| Gap | Plan |
|---|---|
| No tests | roadmap §1 — evaluation engine first (pure), then supertest route tests with an injectable data dir |
| No lint gate | add flake8-equivalent (eslint) with the test work |
| Build-only green ≠ behavior green | the docs distinguish CI-verified (builds) from traced-in-source (behavior) throughout ([plan.md](plan.md) §3) |

## 4. Design decisions

- **Build-only as the first gate** — for a two-package TS monorepo-ish layout,
  `tsc` on both sides catches the majority of cross-cutting regressions
  cheaply; tests follow once the storage seam is injectable
  ([roadmap.md](roadmap.md) §1's supertest prerequisite).
- **Single job** — client and server builds are fast; a matrix would double
  runner time for little signal at this size.
- **`npm ci` with cache** — lockfiles committed on both sides.

## 5. Hygiene rules

1. Main stays green (build-gate only today — cheap to keep).
2. Docs-only pushes keep the build green (no code touched).
3. Dependabot bumps (config present) run the build gate.

## 6. Extending CI (roadmap-ordered)

| Candidate | Value | Cost |
|---|---|---|
| vitest for the evaluation engine | the pure-function suite (roadmap §1) | small |
| supertest route suite | auth/ownership/storage regressions | needs injectable DATA_DIR (ADR-EXAM-2 step 1) |
| eslint + prettier gate | org parity | config only |
| Node 18/22 matrix | forward/back-compat signal | runner time |
