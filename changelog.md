# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-12-18 (initial implementation)

### Added
- **Client** (React 18 + TypeScript + Vite + Zustand + React Router 6 +
  Chart.js):
  - Pages: Home (exam catalog grouped by exam), ExamConfirm, ExamPlayer,
    Results, History, Login/Register.
  - ExamPlayer components: `QuestionDisplay`, `MCQSingleInput`,
    `MCQMultiInput`, `NATInput`, `NavigationPanel`, `Timer`, `SubmitModal`.
  - Results/History components: `TopicWiseTable`, `Charts`, `QuestionReview`,
    `TrendChart`.
  - Stores: `authStore` (token/session), `examStore` (paper, per-question
    attempt state incl. time tracking, evaluation orchestration).
  - Evaluation engine (`src/utils/evaluation.ts`): `evaluateQuestion`
    (MCQ-single index match, MCQ-multi exact set equality, NAT accepted
    ranges, marks schemes incl. unattempted marks and type-mismatch
    handling), `evaluateExam` (aggregates + topic stats with
    accuracy/strength classification), answer formatting helpers.
- **Server** (`server/`, Express + TypeScript, ESM):
  - `POST /api/auth/register|login` — bcrypt (cost 10) hashing, JWT (7d),
    identical-invalid-credentials contract.
  - `GET /api/exams`, `GET /api/exams/:paperId` — catalog scan of root
    `GATE*.json` papers + bundled sample exam; grouped by exam.
  - Attempts (auth-required): `POST /` (start, duration from the paper),
    `GET /` (mine), `GET /:id` (mine, 404 cross-user), `PATCH /:id/progress`
    (autosave answers/times), `POST /:id/submit` (score persistence).
  - Storage: JSON file store (`data/users.json`, `data/attempts.json`) with
    a CRUD function surface (`fileStorage.ts`).
- **Data**: two real GATE papers (`GATE_DA_2024_S1_EXAM.json`,
  `GATE_DA_2025_Complete.json`) + `src/data/sample_exam.json`.
- **CI**: client and server build gates (tsc + vite) on Node 20 —
  build-verified.
- Community files: CONTRIBUTING, SECURITY, bug-report template, PR template,
  dependabot config.

### Known gaps (documented, not yet addressed)
- No test suite; CI is build-only.
- No LICENSE file (API `license: null`).
- README claims PostgreSQL while storage is JSON files (docs corrected;
  the swap is designed via the storage seam — [roadmap.md](roadmap.md) §4).
- JWT secret falls back to a constant; answer keys ship with papers
  ([security.md](security.md) §4–5; roadmap §2).

[1.0.0]: https://github.com/Arvind826688/Exam/releases/tag/v1.0.0
