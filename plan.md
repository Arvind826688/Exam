# Exam — Project Plan

**GATE TestPrep Engine** — a full-stack GATE (Graduate Aptitude Test in
Engineering) exam simulation and analytics web application built with React,
TypeScript, Vite, Express, and PostgreSQL-style storage (JSON file store
today — see [decisions.md](decisions.md) ADR-EXAM-2).

> Status: **Implemented (build-verified)** — CI builds client and server
> (tsc + vite); no test suite yet. The docs distinguish traced-in-source
> from CI-proven throughout ([plan.md](plan.md) §3). See [roadmap.md](roadmap.md)
> and [decisions.md](decisions.md).

---

## 1. Objectives

1. **Reproduce the real GATE experience**: the official interface patterns —
   MCQ-single, MCQ-multi, NAT (numeric answer) questions, a navigation
   palette, a countdown timer, section/question navigation, and a submit
   confirmation gate.
2. **Turn attempts into insight**: per-question review (your answer vs. the
   correct one), topic-wise statistics with strength classification, and
   historical score trends.
3. **Persist attempts server-side** behind JWT authentication so history and
   analytics survive across devices/sessions.

## 2. Scope

### In scope
- **Client** (React 18 + TS + Vite + Zustand + Chart.js): Home (exam
  catalog), ExamConfirm, ExamPlayer (question display, MCQ-single/multi and
  NAT inputs, navigation panel, timer, submit modal), Results (score cards,
  topic table, charts, question review), History (attempt list + trend
  chart), Login/Register.
- **Server** (Express + TS): auth (bcrypt + JWT), exam catalog/paper
  endpoints scanning bundled GATE JSON datasets, attempt lifecycle
  (start/list/get/progress autosave/submit), JSON-file storage
  (`data/users.json`, `data/attempts.json`).
- **Data**: two real GATE papers (DA 2024 S1, DA 2025) + a sample exam.
- **CI**: client and server builds (tsc/vite) on Node 20.

### Out of scope (explicitly)
- **Anti-cheating/proctoring** (webcam, tab-lock) — this is a practice tool.
- **Real PostgreSQL** — storage is JSON files behind a storage interface
  (the swap is designed for, not built — ADR-EXAM-2).
- **Adaptive testing, spaced repetition, question authoring UI.**
- **Multi-exam bodies** (JEE/NEET/other) — GATE-style papers only.
- **Email verification/password reset** (no mail infrastructure).

## 3. Functional requirements (as implemented)

| # | Requirement | Status | Verified by |
|---|---|---|---|
| FR-1 | Register/login with hashed passwords (bcrypt, cost 10) | Implemented (traced) | `server/src/routes/auth.ts`; 401 identical-message contract |
| FR-2 | JWT issuance (7d expiry) + Bearer middleware; optional-auth variant | Implemented (traced) | `server/src/middleware/auth.ts` |
| FR-3 | Exam catalog grouped by exam_id (scans `GATE*.json` + sample) | Implemented (traced) | `routes/exams.ts` |
| FR-4 | Full paper fetch by `paperId` (includes answer keys — see [security.md](security.md) §5) | Implemented (traced) | `routes/exams.ts` GET /:paperId |
| FR-5 | Attempt lifecycle: start (duration from paper), list mine, get mine (404 cross-user), autosave progress, submit with score | Implemented (traced) | `routes/attempts.ts` |
| FR-6 | Client evaluation: MCQ-single (index match), MCQ-multi (exact set equality), NAT (accepted ranges) | Implemented (traced) | `src/utils/evaluation.ts::evaluateQuestion` |
| FR-7 | Marks scheme honored: correct/incorrect/unattempted marks; type-mismatch ⇒ incorrect | Implemented (traced) | same |
| FR-8 | Topic-wise stats with accuracy + strength classification (≥80 strong, <50 weak, else moderate; min 2 questions) | Implemented (traced) | `calculateTopicStats` |
| FR-9 | Exam result aggregation (score/max/percentage/accuracy/time avg) | Implemented (traced) | `evaluateExam` |
| FR-10 | Answer/answer-key display formatting (Option A/B/C…, NAT ranges) | Implemented (traced) | `formatUserAnswer`/`formatCorrectAnswer` |
| FR-11 | Exam player UX: palette, timer, per-question time tracking, submit modal | Implemented (traced) | `src/components/ExamPlayer/*`, `src/store/examStore.ts` |
| FR-12 | Analytics visuals: topic table, Chart.js charts, history trends | Implemented (traced) | `src/components/Results/*`, `History/TrendChart.tsx` |

## 4. Non-functional requirements

| # | Requirement | Approach |
|---|---|---|
| NFR-1 | Type-safe end-to-end | TS strict on both sides; shared `ExamPaper` shapes (duplicated, not shared — [decisions.md](decisions.md) ADR-EXAM-3) |
| NFR-2 | Builds are the CI gate | tsc + vite both sides ([spec-ci.md](spec-ci.md)) |
| NFR-3 | Auth-protected data routes | `router.use(authMiddleware)` on attempts |
| NFR-4 | Autosave survives refresh | progress PATCH + examStore rehydration |

## 5. Architecture at a glance

```mermaid
flowchart LR
    UI["React + TS + Vite (pages, ExamPlayer, Results)"] -->|REST + JWT| API["Express (auth, exams, attempts)"]
    API --> Auth["JWT middleware"]
    API --> Store["JSON file storage (data/users.json, attempts.json)"]
    API --> Datasets["GATE_*.json papers"]
    UI --> Eval["evaluateExam (client-side scoring)"]
```

**Where evaluation runs:** on the **client** (`src/utils/evaluation.ts`),
using answer keys delivered with the paper ([security.md](security.md) §5 —
acceptable for a practice tool, stated plainly). The server stores the final
score it's given on submit.

Details: [spec-engine.md](spec-engine.md) (evaluation), [spec-backend.md](spec-backend.md)
(routes & storage), [spec-data.md](spec-data.md) (paper schema).

## 6. Milestones

| Milestone | Status |
|---|---|
| M1 — Client app: pages, exam player, stores, types | Implemented (traced) |
| M2 — Evaluation engine + analytics components | Implemented (traced) |
| M3 — Server: auth, exams, attempts, file storage | Implemented (traced) |
| M4 — Datasets (GATE DA 2024/2025 + sample), CI build gate | Implemented (CI-verified) |
| M5 — Test suite (evaluation engine + routes) | **Planned** — [roadmap.md](roadmap.md) §1 |
| M6 — Security hardening (JWT secret, answer-key exposure, storage races) | **Planned** — [roadmap.md](roadmap.md) §2 |
| M7 — Real PostgreSQL swap behind the storage interface | **Planned** — [roadmap.md](roadmap.md) §3 |

## 7. Risks & mitigations

| Risk | Mitigation |
|---|---|
| Answer keys shipped to the client (practice-tool trade-off) | documented posture ([security.md](security.md) §5); server-side scoring is the roadmap's structured upgrade |
| JSON file storage corruption/races | documented envelope ([spec-data.md](spec-data.md) §4); PostgreSQL swap designed via the storage seam |
| JWT fallback secret | documented posture + roadmap env-required fix ([security.md](security.md) §4) |
| No tests | roadmap §1: evaluation engine first (pure, deterministic) |
| README/implementation drift (PostgreSQL claim) | docs corrected; drift tracked in [commits.md](commits.md) §4 |
