# Spec — Engine (spec-engine)

The evaluation engine: scoring rules, topic analytics, and where execution
happens.

## 1. Execution topology (the defining choice)

**Evaluation runs on the client** (`src/utils/evaluation.ts`): the paper —
including answer keys — is delivered to the browser, the player collects
answers, and scoring happens locally on submit. The server then stores the
reported score.

- (+) Instant review, zero server round-trips for scoring, works offline-
  first for a practice tool.
- (−) Answer keys are client-visible during the exam ([security.md](security.md)
  §5 — the practice-tool trade-off, with the server-side-scoring roadmap).
- The server is authoritative for *attempt state* (start/progress/submit)
  but trusts the client's final score. Documented as-is
  ([decisions.md](decisions.md) ADR-EXAM-1).

## 2. Question scoring (`evaluateQuestion`)

| Step | Rule |
|---|---|
| Unattempted (`type: 'none'`) | `marks_unattempted` (usually 0), `isCorrect: false` |
| Type mismatch (answered MCQ for a NAT, etc.) | treated as wrong → `marks_incorrect` |
| `mcq_single` | `selectedIndex === correct_option_index` |
| `mcq_multi` | **exact set equality** (same size + every index present) — partial matches score as wrong |
| `nat` | `null` ⇒ wrong; else value must fall in **any** `accepted_ranges[i]` (inclusive min/max) |
| Outcome | correct ⇒ `marks_correct`; else `marks_incorrect` |

Negative marking is just data: GATE MCQs carry `marks_incorrect: -0.25`-style
schemes and the arithmetic honors them.

## 3. Exam aggregation (`evaluateExam`)

Per question: evaluate → collect `QuestionEvaluationResult` (isCorrect, marks,
userAnswer, correctAnswer, time, topics). Aggregate: totalScore, maxScore
(Σ marks_correct), percentage, attempted/correct/incorrect/unattempted
counts, accuracy (correct/attempted), total & average time. Then topic stats.

## 4. Topic analytics (`calculateTopicStats`)

- One `TopicStats` entry per topic; a question with N topics increments **all
  N** (a question can be strong evidence for several topics).
- Per topic: total/maxMarks/time sums; attempted vs. unattempted; marks and
  correct/incorrect counts only for attempted.
- Derived: `accuracy = correct/attempted × 100`; `avgTimePerQuestion =
  totalTime/totalQuestions`.
- **Strength classification** (min 2 attempted questions required): ≥80% ⇒
  `strong`, <50% ⇒ `weak`, else `moderate`.
- Sorted by total questions descending (most-practiced topics first).

## 5. Timer authority

The server computes `expectedEnd = now + duration_minutes` at attempt start
([spec-data.md](spec-data.md) §2); the client timer counts down against it
and the submit modal gates on it. Server-side enforcement of the deadline on
submit is a roadmap item (§5) — today a late submit is accepted.

## 6. Answer formatting (review UX)

| Answer kind | Display |
|---|---|
| MCQ-single | `Option C` (index → letter via `String.fromCharCode(65+idx)`) |
| MCQ-multi | `A, C, D` (letters sorted) |
| NAT | the number; correct answer renders ranges as `2.4 to 2.6 or 3` |
| Unattempted | `Not Attempted` |

## 7. Extension seams

- New question types: add a `CorrectAnswer` variant + a case in
  `evaluateQuestion` + an input component — the switch is the single scoring
  seam ([spec-data.md](spec-data.md) §1).
- Server-side scoring: `evaluateExam` is pure — it moves to a shared module
  without reshaping ([roadmap.md](roadmap.md) §5).

## 8. Complexity

| Path | Cost |
|---|---|
| `evaluateExam` | O(questions × topics) |
| `calculateTopicStats` | O(questions × topics) |
| Progress autosave | O(changed entries) JSON rewrite (storage-level) |
