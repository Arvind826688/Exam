# Spec — Visual (spec-visual)

Presentation standards: UI, docs diagrams, naming.

## 1. UI structure

| Aspect | Approach |
|---|---|
| Styling | `src/index.css` (18 KB custom CSS — no CSS framework) |
| Layout | SPA with route-based pages; exam player uses a two-pane layout (question area + navigation palette) |
| Charts | Chart.js via `react-chartjs-2` (topic performance, trends) |
| States | palette colors encode question states; badges encode topic strength |

## 2. Exam player palette (the semantic layer)

| State | Meaning |
|---|---|
| Answered | has a saved answer |
| Marked | flagged for review (may or may not be answered) |
| Unanswered | visited, no answer |
| Not visited | never opened |

Colors are always paired with the palette legend — color never carries
meaning alone ([spec-ux.md](spec-ux.md) §3).

## 3. Documentation diagrams

- `flowchart LR` for the architecture (UI → API → auth/storage/datasets);
  the evaluation seam is annotated client-side to keep the security posture
  visible ([security.md](security.md) §5).
- Tables over prose for route maps, scoring rules, and storage fields.

## 4. Naming conventions

| Kind | Convention | Examples |
|---|---|---|
| Components | PascalCase files | `QuestionDisplay.tsx`, `TopicWiseTable.tsx` |
| Pages | PascalCase with suffix | `ExamPage.tsx`, `ResultsPage.tsx` |
| Stores | camelCase + `Store` | `examStore.ts`, `authStore.ts` |
| API routes | plural nouns | `/api/auth`, `/api/exams`, `/api/attempts` |
| Storage fields | camelCase JSON | `answersJson`, `finalScore` (with the preserved `odId` quirk — [spec-data.md](spec-data.md) §4) |
| Docs files | kebab-case | `spec-engine.md`, `play-listing.md` |

## 5. Numbers & presentation

- Scores/percentages: plain numbers (percentage with % where shown); marks
  can be negative (GATE schemes) and display with a minus sign.
- Durations: `HH:MM:SS` countdown for the timer; averages in seconds in the
  topic table.
- Option letters: `A`, `B`, `C`, … derived from indices — never hardcoded.

## 6. Badges (README header)

| Badge | Source |
|---|---|
| CI workflow | GitHub Actions badge (branch=main) |
| React/TS | static shields |
| License | TODO shield until LICENSE lands ([roadmap.md](roadmap.md) §3) |

## 7. Documentation voice

- Present tense, direct ("The middleware verifies…").
- The client-side-evaluation posture is stated wherever scoring is discussed
  — it's the architecture's most consequential property.
- Statuses exactly: **Implemented (traced)**, **Implemented (CI-verified)**,
  **Planned**, **Proposed**, **Out of scope** ([plan.md](plan.md) §3).
