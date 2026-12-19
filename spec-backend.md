# Spec — Backend Services & APIs (spec-backend)

The Express API: routes, auth, storage, configuration.

## 1. Process model & mounting

`server/src/index.ts` creates the Express app and mounts:
- `/api/auth` → `routes/auth.ts`
- `/api/exams` → `routes/exams.ts`
- `/api/attempts` → `routes/attempts.ts` (auth required for the whole router)

JSON body parsing via Express defaults; CORS per `index.ts` config; storage
initialized at boot (`initStorage()`).

## 2. Route map

| Method | Path | Auth | Purpose | Errors |
|---|---|---|---|---|
| POST | `/api/auth/register` | — | create user, return JWT | 400 missing/short password · 409 email taken · 500 |
| POST | `/api/auth/login` | — | verify bcrypt, return JWT | 401 invalid credentials (identical message for unknown email vs. bad password) · 500 |
| GET | `/api/exams` | — | catalog: scan root `GATE*.json` + sample; group by exam_id | 500 |
| GET | `/api/exams/:paperId` | — | full paper JSON (includes answer keys) | 404 · 500 |
| POST | `/api/attempts` | JWT | start attempt (duration from paper; default 180) | 400 missing paperId · 500 |
| GET | `/api/attempts` | JWT | my attempts (summary fields) | 500 |
| GET | `/api/attempts/:id` | JWT | my attempt detail | 404 (not found **or** not mine) · 500 |
| PATCH | `/api/attempts/:id/progress` | JWT | autosave `{answers, times}` | 404/400 · 500 |
| POST | `/api/attempts/:id/submit` | JWT | finalize with score/summary | 404/400 · 500 |

Ownership rule: every attempt read/update checks `odId === req.user.id` and
returns **404** (not 403) otherwise — no existence oracle
([spec-errors.md](spec-errors.md) §4).

## 3. Auth implementation (`middleware/auth.ts`)

- `generateToken(userId)` → HS256 JWT, `expiresIn: '7d'`, secret from
  `JWT_SECRET` with a dev fallback constant (posture + fix:
  [security.md](security.md) §4).
- `authMiddleware` — requires `Authorization: Bearer <token>`; verifies;
  loads the user (401 "User not found" if deleted); attaches `req.user`.
- `optionalAuth` — attaches user when a valid token is present; never
  rejects.
- Passwords: `bcrypt.hash(password, 10)` / `bcrypt.compare`.

## 4. Storage API (`storage/fileStorage.ts`)

```ts
initStorage()                       // mkdir + init empty files
getUsers / getUserByEmail / getUserById / createUser
getAttempts / getAttemptsByUser / getAttemptById
createAttempt(userId, paperId, durationMinutes)
updateAttempt(id, updates) -> StoredAttempt | undefined
```

All JSON-file based; details/lifecycle in [spec-data.md](spec-data.md) §4.
This module is the storage seam for the PostgreSQL swap
([roadmap.md](roadmap.md) §4).

## 5. Exam discovery (`routes/exams.ts`)

- Scans the **repo root** for `*.json` whose name contains `GATE`, parses each
  (invalid files logged and skipped), extracts paper metadata (paper_id,
  exam_id, label, year, type, duration, total_marks, computed
  total_questions from sections).
- Adds `src/data/sample_exam.json` if present.
- Groups the catalog by `exam_id` (`GATE_DA` → "GATE DA") with `papers[]`.
- `GET /:paperId` re-scans and returns the first matching paper's full JSON
  (keys included), 404 otherwise.

Trade-offs documented: directory-scanning discovery (simple, dataset-driven)
vs. a registry table ([decisions.md](decisions.md) ADR-EXAM-4); the root-scan
also picks up unrelated `.json` files that contain "GATE" — bounded by the
filter.

## 6. Attempt flow details (`routes/attempts.ts`)

- **Start:** validates `paperId`; scans papers for `duration_minutes`
  (default 180 if the paper isn't found — documented); creates the attempt
  with server-computed `expectedEnd`.
- **Progress:** accepts `{answers, times}` partial records and merges them
  into `answersJson`/`timesJson` (autosave semantics).
- **Submit:** persists `status: 'completed'`, `finalScore`, `summaryJson`,
  `endedAt` (the client's evaluated result — server-trusted, [spec-engine.md](spec-engine.md) §1).

## 7. Configuration

| Knob | Source | Default |
|---|---|---|
| `JWT_SECRET` | env | `'gate-testprep-secret'` (dev fallback — roadmap §2) |
| `PORT` | env / index.ts | per `index.ts` config |
| Data dir | derived from module path | `server/data/` |
| Exam dir | derived from module path | repo root + `src/data/sample_exam.json` |

## 8. Observability

`console.error` on every 500 path with a route-specific prefix ("Register
error:", "Error fetching attempt:", …) — the operational trail; no request
logging middleware yet (candidate, not promised).
