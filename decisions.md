# Decisions (Architecture Decision Records)

Significant decisions with lasting consequences, newest last. Format:
context → decision → consequences → status. Verified against the code before
recording.

---

## ADR-EXAM-1: Client-side evaluation with answer keys delivered to the browser

- **Status:** Accepted (initial design; reaffirmed with research 2026-12-19)
- **Context:** Server-side scoring requires round-trips and a scoring module
  on the server; client-side scoring gives instant review and offline
  capability — at the cost of shipping answer keys.
- **Decision:** The paper (with `correct_answer`) is delivered to the client;
  `evaluateExam` runs in the browser; the server stores the submitted score.
- **Consequences:** (+) Instant question review; no scoring infra; the
  practice UX works even if the API is slow. (−) Keys are readable during the
  exam (integrity-disqualifying for a real exam — accepted for a practice
  tool); submitted scores are client-trusted. The designed upgrade (server
  scoring + keyless exam mode) is [roadmap.md](roadmap.md) §2/§5.
- **Related:** [security.md](security.md) §5.

## ADR-EXAM-2: JSON file storage behind a CRUD seam (PostgreSQL deferred)

- **Status:** Accepted (initial; reaffirmed with the drift correction)
- **Context:** The README claimed PostgreSQL; the implementation is JSON
  files (`fileStorage.ts`) with a clean function surface.
- **Decision:** Keep file storage as the zero-setup default; treat
  `fileStorage.ts` as the storage seam; a `pgStorage.ts` with identical
  signatures is the designed swap ([roadmap.md](roadmap.md) §4). Hardening
  (atomic writes + write queue) comes first.
- **Consequences:** (+) No database prerequisite; trivially inspectable data.
  (−) Read-modify-write races under concurrency; `Math.max+1` IDs;
  whole-file rewrites — all documented ([security.md](security.md) §6) with
  the pre-Postgres hardening step ordered first.
- **Related:** [spec-data.md](spec-data.md) §4.

## ADR-EXAM-3: Duplicated types instead of a shared types package

- **Status:** Accepted (initial; noted for future)
- **Context:** Client and server are separate npm packages; `ExamPaper` shapes
  are declared on both sides.
- **Decision:** Duplicate the type declarations rather than introduce a
  shared workspace/package.
- **Consequences:** (+) No monorepo tooling. (−) Drift risk between client
  and server shapes — mitigated by CI type-checking both; a shared types
  package is the fix if the surface grows.

## ADR-EXAM-4: Directory-scan exam discovery

- **Status:** Accepted (initial)
- **Context:** Papers arrive as JSON datasets; alternatives: a registry file,
  a DB table.
- **Decision:** Scan the repo root for `GATE*.json` at request time and merge
  the bundled sample; group by `exam_id`.
- **Consequences:** (+) Adding a paper = dropping a file (no registration
  step). (−) Per-request disk reads (caching candidate); unrelated `*.json`
  containing "GATE" are picked up; invalid files are skipped with a log.
- **Related:** [spec-backend.md](spec-backend.md) §5.

## ADR-EXAM-5: Start tagging releases (PROPOSED)

- **Status:** Proposed (2026-12-19, documentation pass)
- **Context:** No tags/releases; [changelog.md](changelog.md) compare links
  don't resolve.
- **Proposal:** Tag `v1.0.0`, publish a GitHub release, tag future versions
  per the checklist ([spec-delivery.md](spec-delivery.md) §5).
- **Consequences:** (+) Addressable versions. (−) None of substance.
- **Decision needed from:** repo owner. No action taken in this docs pass.

## ADR-EXAM-6: English-only, no i18n framework

- **Status:** Accepted (2026-12-19, documentation pass)
- **Context:** GATE is an English-language exam; the audience matches.
- **Decision:** English-only UI; contributor rules keep future extraction
  cheap ([spec-i18n.md](spec-i18n.md) §4).
- **Consequences:** (+) No framework. (−) Localization later is a MINOR
  release ([spec-delivery.md](spec-delivery.md) §6).

## ADR-EXAM-7: SECURITY.md retained alongside the restored security.md

- **Status:** Accepted (2026-12-19, documentation pass)
- **Context:** The repo already shipped a `SECURITY.md` policy; the
  restoration adds the 22-file `security.md` threat-model document. On a
  case-insensitive filesystem these collide.
- **Decision:** Keep both: `SECURITY.md` (existing policy/disclosure process)
  and `security.md` (this threat model), cross-linked; the restored file
  notes the existing one is authoritative for disclosure process.
- **Consequences:** (+) No content lost; both purposes served. (−) Two
  similarly named files — the README index links each by exact name.
