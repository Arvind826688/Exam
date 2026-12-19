# Commits — Convention & History

Commit conventions plus the development history grounding
[changelog.md](changelog.md).

## 1. Convention

Conventional Commits style: `type: imperative summary` (lowercase, no
trailing period, ≤72 chars). Types: `feat`, `fix`, `test`, `ci`, `docs`,
`chore`. Dependabot bumps use its own style and are recorded as-is.

## 2. Remote-first workflow note

Changes land via the GitHub Contents API (file-by-file commits); each push
triggers the build gate. The gate is the **final commit of a batch**.

## 3. Verified history

### v1.0.0 — initial implementation (2026-12-18)
Client (pages, ExamPlayer components, stores, evaluation engine, analytics
components), server (auth/exams/attempts routes, JWT middleware, file
storage), two real GATE datasets + sample, CI build gate, community files
(CONTRIBUTING, SECURITY, templates, dependabot). CI green on the build gate.

### Documentation restoration (2026-12-19)
`docs:` batch adding the 22-file documentation system with README
cross-links. Gate: the build-only CI must stay green after the push (no code
touched).

### Content-dataset note
The two GATE paper JSONs are **content datasets**, not code — any updates to
them (more years, fixed answers) are data commits and are excluded from the
org's "no code changes" discipline definition ([commits.md] §5; also the
pattern behind the stray-artifact notes in sibling repos).

## 4. Lessons encoded

1. **READMEs drift from implementations** — PostgreSQL was claimed while
   JSON files shipped; this restoration corrected the record and converted
   the claim into a designed roadmap item ([decisions.md](decisions.md)
   ADR-EXAM-2). Rule: docs verify against source before documenting.
2. **Build-green ≠ behavior-green** — the CI gate proves types/bundles; the
   docs mark behavioral claims as "traced" until tests exist ([plan.md](plan.md) §3).
3. **Security claims need posture statements** — a fallback JWT secret and
   client-side answer keys are real properties of this codebase; hiding them
   would be worse than stating them with designed fixes
   ([security.md](security.md) §4–5).
4. **Case-collisions on filesystems** — `SECURITY.md` (upstream) vs
   `security.md` (restored) collide on Windows; both are kept with distinct
   roles ([decisions.md](decisions.md) ADR-EXAM-7).

## 5. Pending maintainer decisions (recorded, not acted on)

- LICENSE selection — roadmap §3.
- Storage step order (harden file storage vs. go PostgreSQL) — ADR-EXAM-2.
- Server-side scoring adoption — ADR-EXAM-1 trade-off.
- Release tagging — ADR-EXAM-5.
- The two GATE dataset JSONs are content (org docs-policy exclusion), and any
  additions follow the same data-commit pattern.

## 6. Documentation commits

Docs land as `docs:` commits. Docs-only batches must not touch `src/`,
`server/src/`, or package manifests — the build-gate CI is the
no-regression guard on every docs push ([spec-ci.md](spec-ci.md)).
