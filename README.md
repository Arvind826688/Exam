# GATE TestPrep Engine

A full-stack GATE (Graduate Aptitude Test in Engineering) exam simulation and analytics web application built with React, TypeScript, Vite, Express, and PostgreSQL.

**Status:** Available (local full-stack client + Express/PostgreSQL server)

## Key Capabilities

- **Exam Player** (`src/components/ExamPlayer/`): Supports `MCQSingleInput`, `MCQMultiInput`, `NATInput`, `NavigationPanel`, `Timer`, and `SubmitModal`.
- **Analytics & Review** (`src/components/Results/`, `src/components/History/`): Topic-wise performance table, Chart.js visualizations, question-by-question review, and historical score trends.
- **State & Persistence** (`src/store/`, `server/src/`): Zustand state management (`authStore`, `examStore`), JWT authentication (`auth.ts`), and attempt/exam APIs (`attempts.ts`, `exams.ts`, `fileStorage.ts`).
- **Included Exam Datasets**: `src/data/sample_exam.json`, `GATE_DA_2024_S1_EXAM.json`, `GATE_DA_2025_Complete.json`.

## Architecture

```mermaid
flowchart LR
    UI["React + TypeScript + Vite (src/pages, ExamPlayer, Results)"] -->|REST + JWT| API["Express Server (server/src/routes: auth, exams, attempts)"]
    API --> Auth["JWT Middleware (middleware/auth.ts)"]
    API --> Storage["PostgreSQL (pg) & fileStorage.ts"]
```

## Quick Start

### Prerequisites
- Node.js 18+, npm, PostgreSQL

### 1. Backend (`server/`)
```bash
cd server
npm install
npm run dev
```

### 2. Frontend (root)
```bash
npm install
npm run dev
```

## Tech Stack
- **Frontend**: React 18, TypeScript 5.3, Vite 5, Zustand, React Router 6, Chart.js (`react-chartjs-2`).
- **Backend**: Node.js, Express 4, TypeScript, PostgreSQL (`pg`), `jsonwebtoken`, `bcryptjs`.

## License
No license file is currently present in this repository.