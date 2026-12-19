# Research Log

Sources consulted and findings applied during the documentation restoration
(2026-12-19). Format: what was researched → what was learned → where it
landed.

## R1 — Repo-state facts (verified, not assumed)

**Sources:**
- The repository API: tree (50 files), metadata (`license: null`, default
  `main`), run history, and the fetched sources.

**Findings applied:**
- **README/implementation drift:** the README claims PostgreSQL; the storage
  is JSON files (`fileStorage.ts`). Docs state the truth and treat the pg swap
  as a designed roadmap item via the storage seam ([spec-data.md](spec-data.md)
  §4, [decisions.md](decisions.md) ADR-EXAM-2).
- CI is **build-only** (client + server tsc/vite) — the docs distinguish
  "Implemented (traced)" from "Implemented (CI-verified)" throughout
  ([plan.md](plan.md) §3).
- No LICENSE (`license: null`) — roadmap §3; README/ToS state the
  default-copyright consequence instead of claiming MIT.

## R2 — Fallback JWT secrets (vulnerability class)

**Sources:**
- [Prbl – `process.env.SECRET || 'default'`: Why It Is a Security Hole](https://getprbl.com/blog/fallback-secrets-environment-variables)
- [GitHub advisory GHSA-jphh-m39h-6gwx – hardcoded fallback JWT secret allows authentication bypass](https://github.com/decolua/9router/security/advisories/GHSA-jphh-m39h-6gwx)
- [JWT.io – JSON Web Tokens](https://www.jwt.io/)

**Findings applied:**
- Fallback secrets let anyone who reads public source forge valid tokens —
  exactly this repo's shape (`'gate-testprep-secret'`). Documented as the top
  security gap ([security.md](security.md) §4) with the designed fix:
  production fail-fast + rotation list ([roadmap.md](roadmap.md) §2).

## R3 — Exam-platform integrity (answers-to-client)

**Sources:**
- [PSI – Test Security Guide](https://www.psiexams.com/test-security-guide/) (answer access/advance sharing as the core exam-integrity risk)

**Findings applied:**
- Delivering answer keys with the paper would be disqualifying for a real
  exam platform; for a practice tool it's a UX feature. The docs frame it as
  the architecture's central trade-off with a designed upgrade path
  (server-side scoring + keyless paper mode — [security.md](security.md) §5,
  [roadmap.md](roadmap.md) §2/§5).

## R4 — OSS/GDPR framing

**Sources:**
- [TermsFeed – Will GDPR affect open-source projects?](https://www.termsfeed.com/blog/gdpr-open-source/)
- [GDPR.eu – privacy notice guidelines](https://gdpr.eu/privacy-notice/)

**Findings applied:**
- Self-hosted accounts model: the operator is the controller; the policy
  documents exactly what's stored (email, bcrypt hash, attempts), where, and
  how to erase ([privacy-policy.md](privacy-policy.md) §3, §7).

## R5 — Storage-correctness review (in-source)

**Sources:**
- `fileStorage.ts` / `routes/attempts.ts` code review.

**Findings applied:**
- Whole-file read-modify-write + `Math.max(ids)+1` IDs ⇒ concurrent-request
  races (last-write-wins, potential duplicate IDs) — documented honestly with
  the atomic-write/queue pre-Postgres fix ([security.md](security.md) §6,
  [roadmap.md](roadmap.md) §3).
- The `odId` (owner id) field name preserved as a data quirk so a future
  migration doesn't silently rename it ([spec-data.md](spec-data.md) §4).
- Exam discovery scans repo-root `*.json` for "GATE" — bounded by the filter;
  documented with its trade-off ([spec-backend.md](spec-backend.md) §5).

## Accuracy checks performed during restoration

- Verified the scoring rules against `evaluateQuestion` before documenting
  (MCQ-multi exact-set semantics, NAT inclusive ranges, type-mismatch ⇒
  incorrect).
- Verified the strength thresholds (80/50, min-2 attempted) from
  `calculateTopicStats`.
- Verified the auth messages (identical invalid-credentials string) and the
  404 ownership pattern from the route sources.
- Caught and fixed a self-inflicted file collision: the fetched upstream
  `SECURITY.md` overwrote the new `security.md` (case-insensitive filesystem);
  the upstream policy was preserved as `SECURITY-existing.md` and the
  restored doc cross-references it.

## Open questions raised (tracked, not decided)

1. LICENSE selection — roadmap §3.
2. PostgreSQL vs. hardened file storage as the v1.2 storage step — ADR-EXAM-2
   records both paths.
3. Server-side scoring adoption — changes the practice UX; ADR-EXAM-1
   documents the trade-off for the owner's call.

## R7 addendum — CI was red before the docs push (verified)

**Evidence (fetched during restoration):**
- Commit `69dfa21` ("ci: add client and server build workflow") — the commit
  that *added* the CI workflow — has a **CI failure** run
  (50292164618) with exactly:
  `src/utils/evaluation.ts(254,5)` and `(286,5)`: **TS6133 'question' is
  declared but its value is never used**.
- The "success" runs on the same commit are all Dependabot
  dependency-graph updates (`dynamic/dependabot/dependabot-updates` path),
  not the CI workflow.
- All CI runs after the docs batch fail with the identical pre-existing
  errors; the docs touched no `src/` or `server/` files.

**Conclusion:** the build gate has been red since it was introduced — a
pre-existing code defect (two unused function parameters), unrelated to the
documentation restoration. Recorded here rather than silently claiming
"CI green". The fix (removing/underscoring the unused params) is a one-line
code change, which this docs pass does not make — flagged to the maintainer
alongside the roadmap items ([roadmap.md](roadmap.md) §1 note).
