# Roadmap

Future work for **GATE TestPrep Engine**, strictly within the declared scope:
a GATE exam simulation and analytics app (React/TS client, Express API,
attempt persistence). Items close gaps within that scope; proctoring,
adaptive testing, and question authoring are plan revisions.

Legend: 🔎 researched (see [research-log.md](research-log.md)) · 🧪 test strategy known · 📄 spec exists

## Next (v1.1.0) — verification & security posture

### 1. Test suite starting at the evaluation engine 🧪
`evaluateQuestion`/`evaluateExam` are pure functions — the highest-value,
lowest-cost tests in the repo:
- MCQ-single correct/incorrect/unattempted; MCQ-multi exact-set semantics
  (partial ⇒ wrong); NAT range edges (min/max inclusive), type-mismatch ⇒
  incorrect marks; marks schemes (incl. negative marking).
- `calculateTopicStats`: accuracy, strength thresholds (80/50, min-2),
  multi-topic questions counted per topic.
- Route tests via supertest with a temp DATA_DIR (storage is path-constant
  today — ADR-EXAM-2 makes it injectable first).
- Server auth tests: register/login flows, 401 shape, cross-user 404.

### 2. Security posture fixes 🔎🧪📄
Researched and designed ([research-log.md](research-log.md) R2,
[security.md](security.md)):
- **JWT secret**: fail-fast when `JWT_SECRET` is unset in production mode
  (fallback secrets are a documented vulnerability class — forged tokens);
  keep the dev fallback only with an explicit dev flag.
- **Answer-key exposure**: add a server-side scoring endpoint and a
  `?withKeys=false` paper mode for "exam conditions" practice; keep keys in
  review mode (the practice-tool trade-off stays available, becomes a choice).
- **Express body limits** (`express.json({ limit })`) and generic 500s.

### 3. Storage hardening (pre-Postgres) 🧪
Atomic writes (tmp + rename) and a module-level write queue for
`fileStorage.ts` — eliminates the read-modify-write race on concurrent
requests without changing the format.

## Later (v1.2.0) — infrastructure upgrade

### 4. PostgreSQL swap behind the storage interface 🧪📄
`fileStorage.ts` is already the single data seam. Implement
`pgStorage.ts` with the same function signatures (users/attempts CRUD), env
`DATABASE_URL`, and a schema mirroring `StoredUser`/`StoredAttempt`. README's
PostgreSQL claim becomes true. Keep file storage as the zero-setup default.

### 5. Server-side evaluation 📄
Move `evaluateExam` to the server (shared TS module), store results
authoritatively, deliver keys only after submit. Client keeps the instant
review UX by fetching the computed result.

### 6. Attempt analytics upgrades 📄
Time-per-question charts, topic trend across attempts, percentile-ish
comparisons across stored attempts.

## Explicitly out of scope (do not add without a plan revision)

Proctoring/anti-cheat · adaptive testing · question authoring UI · other exam
bodies · email flows · mobile apps · multi-tenancy.

## Release checklist (every version)

1. CI green (builds + tests) — [spec-ci.md](spec-ci.md)
2. [changelog.md](changelog.md) updated (Keep a Changelog)
3. Version bumped in both `package.json`s
4. [commits.md](commits.md) convention respected; docs cross-links intact
