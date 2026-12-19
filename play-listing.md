# Play Listing — Hands-on Scenarios

Guided, self-verifying scenarios for GATE TestPrep Engine. Each play: goal,
steps, expected outcome. (No automated tests exist yet — Plays 2, 5, and 6
are exactly what roadmap §1 turns into pytest/vitest cases.)

## Play 1 — Register, confirm, and take the sample exam

- **Goal:** the core loop.
- **Steps:** start server + client → register → Home → pick the sample exam →
  confirm → answer a few questions (use Mark for Review on one) → Submit →
  confirm in the modal.
- **Expected:** Results page shows score, percentage, accuracy, topic table
  with strength badges; History lists the attempt; the trend chart plots it.
- **Covers:** FR-1, FR-5, FR-8–FR-12 ([plan.md](plan.md) §3).

## Play 2 — Scoring semantics by hand (MCQ-multi exact set)

- **Goal:** prove partial MCQ-multi matches score as wrong.
- **Steps:** find an MCQ-multi question whose correct set is {A, C} → submit
  selecting {A} → check review; repeat with {A, C}.
- **Expected:** {A} ⇒ incorrect with `marks_incorrect`; {A, C} ⇒ correct with
  `marks_correct`. Set equality, not subset credit.
- **Automated by (planned):** roadmap §1's `evaluateQuestion` suite.

## Play 3 — NAT accepted ranges

- **Goal:** verify range-based numeric scoring.
- **Steps:** find a NAT question with a range answer (e.g. 2.4–2.6) → submit
  the min value → submit slightly out of range on a second attempt.
- **Expected:** inclusive endpoints are correct; out-of-range is incorrect;
  review renders "2.4 to 2.6".
- **Mechanics:** [spec-engine.md](spec-engine.md) §2 (NAT row).

## Play 4 — Topic strength badges

- **Goal:** see the classification thresholds.
- **Steps:** take an exam doing well on topic X (≥80% of ≥2 questions) and
  poorly on topic Y (<50%).
- **Expected:** X badge "strong", Y badge "weak"; a topic with a single
  attempted question stays "moderate" (min-2 rule).
- **Mechanics:** [spec-engine.md](spec-engine.md) §4.

## Play 5 — Ownership wall (IDOR)

- **Goal:** users cannot see each other's attempts.
- **Steps:** user A completes an attempt → register user B → B requests
  `/api/attempts/<A's id>` (e.g. via curl with B's token).
- **Expected:** `404 {"error": "Attempt not found"}` — identical for
  nonexistent ids.
- **Mechanics:** [spec-errors.md](spec-errors.md) §2 (combined 404).

## Play 6 — Autosave survives refresh

- **Goal:** the server-authoritative progress model.
- **Steps:** start an exam, answer 3 questions, note the palette → refresh
  the page mid-exam.
- **Expected:** the player restores the in-flight attempt (answers, marks,
  timer anchored to `expectedEnd`).
- **Mechanics:** progress PATCH + store rehydration ([spec-engine.md](spec-engine.md) §5).

## Play 7 — Answer keys are in the paper payload

- **Goal:** see the architectural trade-off honestly.
- **Steps:** `curl -H "Authorization: Bearer <token>" \
  http://localhost:3000/api/exams/<paperId> | jq '.sections[0].questions[0]'`
- **Expected:** the JSON includes `correct_answer` — visible before/while
  taking the exam. This is ADR-EXAM-1's trade-off; the server-side scoring
  roadmap item changes it deliberately.
- **Related:** [security.md](security.md) §5.

## Play 8 — Auth error contract

- **Goal:** no user enumeration, clean 401s.
- **Steps:** login with an unknown email; then with a known email + wrong
  password; then hit `/api/attempts` with no token.
- **Expected:** identical "Invalid email or password" for the first two;
  `401 {"error":"No token provided"}` for the last.
- **Mechanics:** [spec-errors.md](spec-errors.md) §2.

## Play 9 — Registration conflict

- **Goal:** uniqueness enforcement.
- **Steps:** register the same email twice.
- **Expected:** first → 201 with token; second → `409 Email already
  registered`.
- **Mechanics:** [spec-backend.md](spec-backend.md) §2.

## Play 10 — Contributor onboarding path

- **Goal:** clone → green → first change.
- **Steps:**
  1. Plays 1–2. 2. Both builds green (`npm run build` ×2).
  3. Read [plan.md](plan.md) §2 (client-eval + file-storage are declared) +
     [decisions.md](decisions.md) (ADR-EXAM-1/2 before touching scoring or
     storage).
  4. Take a [roadmap.md](roadmap.md) item — §1's evaluation tests are the
     best start; follow [commits.md](commits.md).
- **Exit:** CI green on your branch ([spec-ci.md](spec-ci.md)).
