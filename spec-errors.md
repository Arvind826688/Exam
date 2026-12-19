# Spec — Errors (spec-errors)

Error-handling model across the API, client, and storage.

## 1. Error taxonomy (API)

| Kind | HTTP | Shape |
|---|---|---|
| Validation | 400 | `{"error": "<message>"}` |
| Auth required / invalid | 401 | `{"error": "No token provided" | "Invalid token" | "User not found"}` |
| Bad credentials | 401 | `{"error": "Invalid email or password"}` (identical for unknown email & wrong password — no enumeration) |
| Conflict | 409 | `{"error": "Email already registered"}` |
| Not found / not owned | 404 | `{"error": "Attempt not found" | "Exam not found"}` |
| Unexpected | 500 | `{"error": "<route-specific>"}` + `console.error` with context |

## 2. Route-level contracts

| Route | Guards (in order) |
|---|---|
| register | email+password present → password ≥6 → email unique → create |
| login | fields present → user exists → bcrypt compare |
| attempts POST | JWT → paperId present → (paper scan for duration, default 180) |
| attempts GET/:id | JWT → id parse → exists **and** mine (combined 404) |
| progress/submit | JWT → mine → payload applied |
| exams GET/:paperId | scan all papers → 404 if none match |

Combined not-found/or-not-mine 404s avoid existence oracles — the same IDOR
discipline as the org's other repos ([spec-errors.md] §4 pattern).

## 3. Storage-level failures

| Case | Behavior |
|---|---|
| `data/*.json` missing | `initStorage()` recreates at boot |
| Malformed JSON in a data file | `readFile` throws → 500 on any route touching it (no partial reads) |
| Malformed paper JSON during scan | logged (`Failed to parse {file}`) and **skipped** — one bad dataset can't kill the catalog |
| Concurrent writes | last-write-wins on whole-file rewrites — race documented ([security.md](security.md) §5; roadmap §3 fix) |

## 4. Client-side error experience

| Case | User sees |
|---|---|
| 401 from a protected call | redirect to login (auth store clears token) |
| Invalid credentials | inline form error with the API's message |
| Exam submission | confirm modal gates; failures surface as alerts |
| API unreachable | request-layer error propagated to page-level alerts (`src/api/client.ts`) |

The request client centralizes the Bearer-token attachment and JSON error
unpacking — one seam for error shape ([spec-backend.md](spec-backend.md) §2).

## 5. Known gaps (documented, roadmap)

| Gap | Path |
|---|---|
| No body-size limit on JSON routes | roadmap §2 (`express.json({limit})`) |
| No request logging middleware | candidate |
| Storage JSON corruption surfaces as 500s | atomic writes + queue (roadmap §3) |
| Late submits accepted (no server-side deadline enforcement) | roadmap §5 (server-side evaluation item) |
| Generic 500s could leak paths via `err.message` in some stacks | messages are fixed strings today — keep it that way |

## 6. Message change policy

API error strings are client-facing (the login form renders them verbatim).
Wording changes ride with the client handling + tests in the same commit
([commits.md](commits.md) §4).
