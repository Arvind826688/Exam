# Spec — UX (spec-ux)

The exam-taking and analytics experience.

## 1. Product shape

A serious practice environment: the official GATE interface patterns (palette,
timer, question kinds, submit gate) plus post-exam analytics. No gamification,
no social features — the discipline *is* the UX.

## 2. Screen inventory

| Screen | Route | Contents |
|---|---|---|
| Home | `/` | exam catalog grouped by exam (papers with year/type/duration/marks/questions) |
| ExamConfirm | `/exam/:paperId` | paper summary + "Begin" gate (duration/marks/sections) |
| ExamPlayer | `/exam/:paperId/run` | question pane, input area, navigation palette, timer, submit modal |
| Results | `/results/:attemptId` | score/percentage/accuracy cards, topic table, charts, question review |
| History | `/history` | attempt list + score trend chart |
| Login/Register | `/login`, `/register` | email + password forms |

## 3. Exam player interaction rules

- **Question kinds** render distinct inputs: radio (MCQ-single), checkboxes
  (MCQ-multi), numeric field (NAT).
- **Navigation palette** shows every question with state colors (answered /
  marked / unanswered / not-visited) — the GATE convention; click to jump.
- **Mark for review** distinguishes "answered but flagged" from "flagged
  without answering" — the palette encodes both.
- **Timer** counts down from `expectedEnd`; the palette/timer are always
  visible.
- **Per-question time tracking**: time spent per question is recorded and
  later shown in review — practice feedback on pacing.
- **Submit gate**: a modal summarizes counts (answered/marked/unanswered)
  before final submission — no accidental submits.
- **Autosave**: progress PATCHes keep the server authoritative; a refresh
  restores the in-flight attempt.

## 4. Results & analytics experience

| Element | Behavior |
|---|---|
| Score cards | totalScore / maxScore, percentage, accuracy, attempted vs. unattempted counts |
| Topic table | per-topic totals, accuracy, marks, average time, **strength badge** (strong ≥80% / weak <50% / moderate, min 2 questions), sorted most-questions-first |
| Charts | Chart.js visuals for score distribution / topic performance |
| Question review | your answer vs. correct answer (Option letters, NAT ranges rendered as "2.4 to 2.6"), time spent, topics — the learning moment |
| History trend | score-over-attempts chart across the user's history |

## 5. Auth UX

- Register/Login are separate pages; errors surface as inline messages with
  the API's wording ("Invalid email or password" — identical for unknown
  email and wrong password, no enumeration).
- Session persists via the stored JWT (7-day expiry); protected routes
  redirect anonymous users to login.
- Logout clears the stored token.

## 6. Feedback principles

1. **State is always visible** — palette colors + timer mean the candidate
   never wonders where they stand.
2. **Numbers before words** — analytics lead with the figures; strength
   badges add interpretation, not decoration.
3. **The review is the payoff** — every wrong answer shows both answers and
   the time spent, so post-exam study is data-driven.
4. **Destructive actions are gated** — submission requires the modal.

## 7. UX anti-goals (scope)

No keyboard shortcut cheat-sheet overlays, no question flagging beyond
mark-for-review, no dark/light toggle, no localization (English, matching
GATE), no proctoring/anti-cheat UX. Scope in [plan.md](plan.md) §2.
