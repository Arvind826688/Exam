# Security (security.md)

Threat model for GATE TestPrep Engine — a practice tool with real accounts.
The most consequential architectural property is that **evaluation and answer
keys live on the client**; everything else follows from honest framing of
that choice.

*(This file is the restored `security.md`; the pre-existing `SECURITY.md`
policy remains in the repository — both are linked from the docs index and
should be kept consistent.)*

## 1. Security stance (plain statement)

This is a **practice tool, not an exam-integrity system**. Answer keys ship
with papers; scoring happens in the browser; the server trusts submitted
scores. Its protections are real for account/data isolation (auth, JWT,
ownership checks) — and its limits (§5–6) are documented so nobody mistakes
it for a proctoring-grade platform.

## 2. Implemented controls (traced in source)

| Control | Implementation | Notes |
|---|---|---|
| Password hashing | bcrypt cost 10 (`routes/auth.ts`) | plaintext never stored |
| No user enumeration | login returns identical "Invalid email or password" for unknown email vs. wrong password | registration 409s do reveal account existence on *register* (standard trade-off) |
| Session tokens | JWT HS256, 7-day expiry, Bearer scheme | [spec-backend.md](spec-backend.md) §3 |
| Route protection | `router.use(authMiddleware)` on all attempt routes | 401 without/with-bad token |
| Ownership checks | every attempt read/update verifies `odId === user.id` → 404 | no cross-user data access (IDOR-safe combined response) |
| User lookup post-verify | deleted users fail auth ("User not found") | token can't outlive the account |
| Optional-auth variant | `optionalAuth` never rejects | for public endpoints |

## 3. Threat model (STRIDE-lite)

| Threat | Vector | Status |
|---|---|---|
| Spoofing | forged JWT | **Mitigated iff** `JWT_SECRET` is secret — the fallback constant makes tokens forgeable when unset (§4; roadmap §2 fail-fast) |
| Tampering | client submits arbitrary scores | **Accepted** — client-side evaluation is the declared model (ADR-EXAM-1); server-side scoring is roadmap §5 |
| Repudiation | no audit log | **Accepted** (practice tool) |
| Information disclosure | answer keys in paper payloads; `server/data/` files (password hashes, attempts) on the host | keys: accepted trade-off (§5); host files: protect the deployment filesystem |
| DoS | unbounded JSON bodies; paper-scan reads per request | **Partially mitigated** — body limits + scan caching are roadmap §2 |
| Elevation of privilege | no roles | n/a |

## 4. JWT secret posture (the top gap)

```ts
const JWT_SECRET = process.env.JWT_SECRET || 'gate-testprep-secret';
```

- Fallback secrets are a documented vulnerability class: anyone who reads the
  public source can mint valid tokens for any user id
  ([research-log.md](research-log.md) R2).
- **Local dev**: acceptable (localhost, throwaway data).
- **Fix designed** (roadmap §2): in production mode, unset `JWT_SECRET` ⇒
  refuse to boot; support rotation via a secondary verify secret list.
- Operator guidance until then: always set a strong random secret
  (`openssl rand -hex 32`); treat `data/users.json` as sensitive (bcrypt
  hashes inside).

## 5. Answer-key exposure (the architectural trade-off)

`GET /api/exams/:paperId` returns the full paper **including
`correct_answer`** — the client scores locally.

- Why: instant review, offline-capable practice, no scoring round-trips —
  the practice-tool UX depends on it ([spec-engine.md](spec-engine.md) §1).
- Consequence: a motivated user can read the keys during the exam. For
  *practice* this is a feature; for *integrity* it's disqualifying.
- **Designed upgrade** (roadmap §2/§5): a server-side scoring endpoint + a
  paper mode without keys; keys delivered only after submit. The evaluation
  module is pure and moves server-side without reshaping.

## 6. Storage/filesystem notes

- `server/data/*.json` hold bcrypt hashes and attempt records — file-system
  permissions are the control; don't serve `data/` statically.
- No path parameters reach `fs` reads except paper *content matching* (the
  scan pattern filters to repo JSON files) — no traversal surface in the
  routes ([spec-backend.md](spec-backend.md) §5).
- JSON writes are whole-file; concurrent requests can interleave
  (last-write-wins) — documented, roadmap §3 hardening.

## 7. Supply chain

Lockfiles committed on both packages; Dependabot configured; CI installs via
`npm ci` with `permissions: contents: read` and no secrets.

## 8. Reporting

Personal educational project — no bounty/SLA. Open an issue at
https://github.com/Arvind826688/Exam/issues; for anything you'd rather not
post publicly, say so in the issue and the maintainer will follow up. The
pre-existing `SECURITY.md` policy remains authoritative for its disclosure
process.
