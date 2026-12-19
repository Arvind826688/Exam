# Spec — Delivery (spec-delivery)

Packaging, release process, and distribution for the two-package repo.

## 1. Packaging shape

| Aspect | Value |
|---|---|
| Layout | two npm packages: root (client) + `server/` (API) |
| Client build | `tsc && vite build` → dist (static SPA) |
| Server build | `tsc` (ESM, NodeNext) → compiled JS |
| Distribution | source repository (clone & run) — declared form |
| Node | 20 (CI) |

Not published to any registry; the two-package layout maps cleanly onto
future container images (client static + node API) — documented pattern, not
shipped ([decisions.md](decisions.md) ADR-EXAM-5).

## 2. Scripts

| Package | Script | Meaning |
|---|---|---|
| root | `dev` | vite dev server (API proxy per `vite.config.ts`) |
| root | `build` | `tsc && vite build` (typecheck + bundle) |
| root | `preview` | serve the built SPA |
| server | `dev` | TS in watch/dev mode |
| server | `build` | `tsc` |

## 3. Environment & secrets

| Secret | Where | Discipline |
|---|---|---|
| `JWT_SECRET` | env on the server | dev fallback constant exists; production requires a real secret (roadmap §2 makes it fail-fast) — rotation guidance in [security.md](security.md) §4 |
| `DATABASE_URL` | future (pg swap) | reserved |

No other secrets; `.env`-style files are gitignored.

## 4. Deployment patterns

| Pattern | Fit | Notes |
|---|---|---|
| Local dev (primary) | two terminals | vite dev + ts dev |
| Single-box static + API | build both; serve `dist/` behind nginx; node runs the API | the JSON data dir must persist; set JWT_SECRET |
| Container | natural (2 images or one with static + node) | not shipped (scope) |
| Multi-instance API | **not supported** with file storage (races) — PostgreSQL swap first ([roadmap.md](roadmap.md) §4) |

## 5. Release process (checklist)

1. CI green (both builds — and tests once roadmap §1 lands).
2. [changelog.md](changelog.md) updated with date + compare link.
3. Version bumped in **both** `package.json`s.
4. Tag `vX.Y.Z` + GitHub release with changelog notes (proposed to start —
   no tags yet; ADR-EXAM-5).

## 6. Compatibility

- Node 20 (CI), 18+ expected.
- Client targets modern browsers (Vite defaults).
- The paper JSON schema is the data interface — additive fields are safe;
  changing `marks_scheme`/`correct_answer` shapes is breaking
  ([spec-data.md](spec-data.md) §1).

## 7. Artifacts inventory

| Artifact | Location |
|---|---|
| Client | `src/`, `index.html`, `vite.config.ts` |
| Server | `server/src/` (index, routes ×3, middleware, storage) |
| Datasets | `GATE_DA_2024_S1_EXAM.json`, `GATE_DA_2025_Complete.json`, `src/data/sample_exam.json` |
| Community | LICENSE (**missing** — roadmap §3), CONTRIBUTING, SECURITY, templates, dependabot |
| CI | `.github/workflows/ci.yml` |
| Docs | this 22-file system |

## 8. Rollback

No published artifacts ⇒ rollback = checkout an earlier commit. Data rollback
= restore `server/data/*.json` (documented in [spec-data.md](spec-data.md) §4).
