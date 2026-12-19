# Spec — Getting Started (spec-start)

Zero to a running GATE mock test, then zero to contributing.

## 1. Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Node.js | 18+ (CI uses 20) | both client and server |
| npm | bundled | |
| JWT_SECRET | optional locally | the server falls back to a dev constant; set it for anything persistent ([security.md](security.md) §4) |
| PostgreSQL | not required | storage is JSON files despite the README's earlier claim ([decisions.md](decisions.md) ADR-EXAM-2) |

## 2. Run

```bash
git clone https://github.com/Arvind826688/Exam.git
cd Exam

# backend
cd server
npm install
npm run dev            # Express API (default port per src/index.ts)

# frontend (new terminal, repo root)
npm install
npm run dev            # Vite dev server with API proxy
```

## 3. First mock exam (5 minutes)

1. Open the Vite URL → **Register** (email + password ≥6) → you're logged in
   (JWT stored by `authStore`).
2. **Home** lists exams grouped by exam (GATE DA 2024 S1, GATE DA 2025, and
   the bundled sample).
3. Pick a paper → **ExamConfirm** shows duration/marks → start.
4. **ExamPlayer**: question pane + input area (radio/checkbox/NAT field) +
   navigation palette (colors: answered/marked/unvisited) + countdown timer.
   Use "Mark for Review" and per-question time tracking as in the real GATE.
5. **Submit** → confirm modal → **Results**: score, percentage, accuracy,
   topic-wise table (strength badges), charts, and question-by-question
   review showing your answer vs. the correct one.
6. **History** lists your attempts and plots score trends.

## 4. Build & CI parity

```bash
# what CI runs (both gates):
npm ci && npm run build          # client: tsc && vite build
cd server && npm ci && npm run build
```

No test suite yet — the evaluation engine is pure and is the first target
([roadmap.md](roadmap.md) §1).

## 5. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| 401 on every API call | missing/expired JWT | log in again; check the Authorization header is `Bearer <token>` |
| `JWT_SECRET` warning | running with the dev fallback | set the env var (required plan: fail-fast in production — [security.md](security.md) §4) |
| Exam list empty | no `GATE*.json` at repo root and no sample | the bundled datasets live in the repo root; run from a full checkout |
| Attempts vanish | `server/data/*.json` deleted (or a different `server/` cwd) | storage lives relative to `server/src` → `server/data` ([spec-data.md](spec-data.md) §4) |
| Vite proxy errors | API not running | start the server first; check ports in `vite.config.ts` |
| 404 fetching another user's attempt | by design (ownership check) | — |

## 6. Contributor quick-path

1. Read [plan.md](plan.md) §2 (scope: GATE-style practice, no proctoring) and
   [decisions.md](decisions.md) (ADR-EXAM-2 storage seam).
2. `npm run build` (both sides) green before/after.
3. Follow [commits.md](commits.md); evaluation-engine changes need tests once
   roadmap §1 lands — until then, trace your change against
   [spec-engine.md](spec-engine.md) §2.
4. Security-relevant proposals (answer-key handling, JWT) are pre-designed in
   [security.md](security.md) §4–5 and [roadmap.md](roadmap.md) §2.
