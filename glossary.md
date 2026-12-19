# Glossary

Terms as used in this project's documentation.

## Exam domain

**GATE** — Graduate Aptitude Test in Engineering (India); the exam this tool
simulates.

**MCQ-single** — one correct option; scored by index equality.

**MCQ-multi** — one or more correct options; scored by **exact set equality**
(partial matches are wrong).

**NAT (Numeric Answer Type)** — numeric answer validated against **accepted
ranges** (inclusive min/max; `min === max` is exact).

**Marks scheme** — per-question `{marks_correct, marks_incorrect,
marks_unattempted}`; GATE MCQs typically use negative incorrect marks.

**Section** — a grouping of questions within a paper.

**Strength** — topic classification: strong (accuracy ≥80%), weak (<50%),
moderate (else); requires ≥2 attempted questions.

**Attempt** — one user's run of one paper: lifecycle `started → completed |
abandoned`, with autosaved answers/times and a final score.

**Paper / exam** — a `paper` is one question set (`paper_id`); an `exam` is
the grouping (`exam_id`, e.g. GATE_DA) containing papers.

## Client architecture

**Zustand** — React state library; `authStore` (token/session) and
`examStore` (paper, attempt states, evaluation orchestration).

**ExamPlayer** — the component family rendering the live exam (Question
Display, MCQ/NAT inputs, NavigationPanel, Timer, SubmitModal).

**Navigation palette** — the question-state grid (answered/marked/unanswered/
not-visited).

**Autosave** — periodic `PATCH /attempts/:id/progress` of answers/times.

**Client-side evaluation** — scoring runs in the browser using keys delivered
with the paper ([spec-engine.md](spec-engine.md) §1; the security trade-off
in [security.md](security.md) §5).

## Backend

**JWT** — signed session token (HS256, 7-day expiry) carrying `userId`.

**JWT_SECRET fallback** — the dev constant used when the env var is unset;
documented vulnerability ([security.md](security.md) §4).

**bcrypt** — password hashing (cost 10) in `routes/auth.ts`.

**`optionalAuth`** — middleware attaching the user when a token is present,
never rejecting.

**File storage** — `fileStorage.ts`: JSON files (`users.json`,
`attempts.json`) in `server/data/`, whole-file read/rewrite CRUD.

**`odId`** — the attempt-owner user id field (preserved spelling quirk).

**Exam scan** — runtime directory scan of `GATE*.json` + the sample paper to
build the catalog.

**Ownership 404** — combined not-found/not-mine response preventing existence
oracles.

**Supertest** — the planned HTTP-test library for route tests
([roadmap.md](roadmap.md) §1).

## Process

**ADR** — architecture decision record ([decisions.md](decisions.md)).

**Keep a Changelog / SemVer** — changelog format and versioning policy
([changelog.md](changelog.md)).

**Build-gate CI** — the current CI verifies tsc/vite builds on both packages
([spec-ci.md](spec-ci.md)).
