# Spec — Data (spec-data)

The exam paper schema, attempt records, and the storage layer.

## 1. Exam paper schema (from the bundled datasets)

```ts
interface ExamPaper {
    paper_id: string;          // e.g. "gate_da_2024_s1"
    exam_id: string;           // e.g. "GATE_DA" — grouping key
    label: string;             // display name
    year: number;
    type: string;              // paper type
    duration_minutes: number;  // drives the timer + server-side expectedEnd
    total_marks: number;
    sections: Array<{
        // section metadata …
        questions: Question[];
    }>;
}

interface Question {
    question_id: string;
    text: string;                    // (may embed images/markup per dataset)
    topics: string[];                // one question can span topics
    marks_scheme: {
        marks_correct: number;       // usually 1 or 2
        marks_incorrect: number;     // usually 0 or negative (MCQ)
        marks_unattempted: number;   // usually 0
    };
    correct_answer: CorrectAnswer;
}

type CorrectAnswer =
    | { type: 'mcq_single'; correct_option_index: number }
    | { type: 'mcq_multi'; correct_option_indices: number[] }
    | { type: 'nat'; accepted_ranges: Array<{ min: number; max: number }> };
```

- **NAT accepted ranges** mirror the real GATE convention where a numeric
  answer accepts an interval (and `min === max` is an exact answer).
- Datasets in the repo: `GATE_DA_2024_S1_EXAM.json` (71 KB),
  `GATE_DA_2025_Complete.json` (72 KB), `src/data/sample_exam.json` (20 KB).

## 2. Attempt records (`server/src/storage/fileStorage.ts`)

```ts
interface StoredAttempt {
    id: number;                 // max+1 assignment
    odId: number;               // owner user id (spelled "odId" in storage)
    paperId: string;
    status: 'started' | 'completed' | 'abandoned';
    startedAt: string;          // ISO
    endedAt?: string;
    expectedEnd: string;        // startedAt + duration_minutes (server-computed)
    answersJson: Record<string, unknown>;   // question_id -> UserAnswer
    timesJson: Record<string, number>;      // question_id -> seconds
    finalScore?: number;
    summaryJson?: Record<string, unknown>;
}
```

- `expectedEnd` is **server-computed at start** from the paper's duration —
  the client timer's authority anchor ([spec-engine.md](spec-engine.md) §4).
- `answersJson`/`timesJson` hold the autosaved progress; `finalScore` +
  `summaryJson` arrive on submit.

## 3. Users

```ts
interface StoredUser {
    id: number;            // max+1
    email: string;         // lookup key (login)
    passwordHash: string;  // bcrypt, cost 10
    createdAt: string;
}
```

## 4. Storage layer (JSON files)

| Aspect | Value |
|---|---|
| Location | `server/data/` (resolved from `fileStorage.ts` via `import.meta.url`) |
| Files | `users.json`, `attempts.json` (initialized to `[]`) |
| Reads | whole-file `readFileSync` + `JSON.parse` per call |
| Writes | whole-file rewrite (`JSON.stringify` pretty) per mutation |
| Concurrency | **none** — read-modify-write races are possible under concurrent requests; documented ([security.md](security.md) §5) with the atomic-write/queue fix on the roadmap |
| IDs | `Math.max(ids) + 1` — safe single-process, not safe concurrently |
| Swap path | the CRUD function surface is the seam for `pgStorage.ts` ([roadmap.md](roadmap.md) §4, [decisions.md](decisions.md) ADR-EXAM-2) |

Naming quirk preserved: the owner field is `odId` (not `userId`) — recorded
so nothing "fixes" it invisibly in a data-migration later.

## 5. Data flow

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant API as Express
    participant S as data/*.json
    U->>API: POST /api/attempts {paperId}
    API->>S: createAttempt(userId, paperId, duration)
    API-->>U: {attemptId, expectedEnd}
    loop every answer/interval
        U->>API: PATCH /api/attempts/:id/progress {answers, times}
        API->>S: updateAttempt
    end
    U->>API: POST /api/attempts/:id/submit {score, summary}
    API->>S: updateAttempt(status=completed, finalScore)
    U->>API: GET /api/attempts (history)
```

Ownership is enforced on every read/update (`odId === req.user.id`, else 404).

## 6. Datasets as data (not code)

The two GATE JSON papers are **content**, committed at the root and scanned
at runtime. They are excluded from "code changes" by the org's docs policy —
documented in [commits.md](commits.md) §5 alongside the stray-root pattern
(other repos have the same class of artifact).

## 7. Encoding & integrity

All storage/papers are UTF-8 JSON; writes are pretty-printed (diff-friendly);
no schema validation exists at the storage boundary — malformed manual edits
surface as 500s on read (documented gap, [spec-errors.md](spec-errors.md) §5).
