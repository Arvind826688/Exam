# README — GATE TestPrep Engine

A full-stack GATE (Graduate Aptitude Test in Engineering) exam simulation and
analytics web application built with React, TypeScript, Vite, Express, and a
JSON-file storage layer (PostgreSQL-optional via the storage interface).

[![CI](https://github.com/Arvind826688/Exam/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Arvind826688/Exam/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-18-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.3-blue)
![License](https://img.shields.io/badge/license-TODO-yellow)

**Status:** Available (local full-stack client + Express server; builds
CI-verified). Tests are the top roadmap item — docs distinguish
traced-in-source from CI-proven ([plan.md](plan.md) §3).

## Key Capabilities

- **Exam Player** (`src/components/ExamPlayer/`): `MCQSingleInput`,
  `MCQMultiInput`, `NATInput`, `NavigationPanel`, `Timer`, `SubmitModal` —
  the official GATE interface patterns with per-question time tracking.
- **Evaluation Engine** (`src/utils/evaluation.ts`): marks schemes
  (correct/incorrect/unattempted), exact-set MCQ-multi, NAT accepted ranges,
  topic-wise stats with strength classification (strong ≥80%, weak <50%).
- **Analytics & Review** (`src/components/Results/`, `src/components/History/`):
  topic-wise performance table, Chart.js visualizations,
  question-by-question review, historical score trends.
- **State & Persistence** (`src/store/`, `server/src/`): Zustand stores, JWT
  auth (bcrypt hashing, 7-day tokens), attempt lifecycle APIs with autosave.
- **Included Exam Datasets**: `src/data/sample_exam.json`,
  `GATE_DA_2024_S1_EXAM.json`, `GATE_DA_2025_Complete.json`.

## Architecture

```mermaid
flowchart LR
    UI["React + TS + Vite (pages, ExamPlayer, Results)"] -->|REST + JWT| API["Express Server (auth, exams, attempts)"]
    API --> Auth["JWT Middleware"]
    API --> Store["JSON file storage (data/)"]
    API --> Datasets["GATE_*.json papers"]
    UI --> Eval["evaluateExam (client-side scoring)"]
```

## Quick Start

### Prerequisites
- Node.js 18+, npm

### 1. Backend (`server/`)
```bash
cd server
npm install
npm run dev        # set JWT_SECRET for anything beyond local dev
```

### 2. Frontend (root)
```bash
npm install
npm run dev
```

## Testing

No test suite yet — the evaluation engine and routes are the roadmap's first
targets ([roadmap.md](roadmap.md) §1). CI currently verifies both builds
([spec-ci.md](spec-ci.md)).

## Project Documentation

| Document | Purpose |
|---|---|
| [plan.md](plan.md) | Objectives, scope, requirements, milestones |
| [roadmap.md](roadmap.md) | Future work, in scope |
| [changelog.md](changelog.md) | Version history (Keep a Changelog) |
| [spec-engine.md](spec-engine.md) | Evaluation engine & scoring |
| [spec-backend.md](spec-backend.md) | Routes, auth, storage |
| [spec-data.md](spec-data.md) | Paper schema & attempt records |
| [spec-ux.md](spec-ux.md) | Exam player & analytics UX |
| [spec-delivery.md](spec-delivery.md) | Packaging & release process |
| [spec-ci.md](spec-ci.md) | CI pipeline design |
| [spec-errors.md](spec-errors.md) | Error handling model |
| [spec-i18n.md](spec-i18n.md) | Localization posture |
| [spec-visual.md](spec-visual.md) | Presentation standards |
| [spec-start.md](spec-start.md) | Getting-started guide |
| [security.md](security.md) | Threat model (answer keys, JWT) |
| [privacy-policy.md](privacy-policy.md) | Data handling & privacy |
| [terms-of-service.md](terms-of-service.md) | Usage terms |
| [research-log.md](research-log.md) | Research sources & findings |
| [glossary.md](glossary.md) | Terminology |
| [decisions.md](decisions.md) | Architecture decision records |
| [commits.md](commits.md) | Commit conventions & history |
| [play-listing.md](play-listing.md) | Hands-on scenarios |

## Tech Stack
- **Frontend**: React 18, TypeScript 5.3, Vite 5, Zustand, React Router 6,
  Chart.js (`react-chartjs-2`).
- **Backend**: Node.js, Express 4, TypeScript, JSON file storage
  (`pg`/PostgreSQL is the roadmap's storage upgrade), `jsonwebtoken`,
  `bcryptjs`.

## License

No license file currently present — adding one is roadmap §3. Until then,
all rights reserved by default despite public availability.
