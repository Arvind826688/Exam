# Spec — i18n (spec-i18n)

Internationalization and localization posture.

## 1. Current state (and why)

- **UI language:** English only — matching the exam itself (GATE is an
  English-language examination; its papers, instructions, and this app's
  analytics vocabulary are English).
- **No i18n framework** — no react-i18next/format.js; strings live in the
  TSX components. Deliberate: the audience and domain are English
  ([decisions.md](decisions.md) ADR-EXAM-6).
- **No localization of question content** — the bundled GATE papers are the
  canonical content.

## 2. What is already locale-safe

| Aspect | State |
|---|---|
| Dates | ISO strings on the wire (`toISOString`); rendered by the client's date handling |
| Durations | seconds/minutes as numbers; formatting is presentational |
| Numbers | scores/percentages rendered with JS defaults; no locale-dependent parsing of stored data |
| NAT values | numeric; range comparisons are numeric (no string-locale issues) |
| Storage | UTF-8 JSON throughout |
| Sorting | `Array.sort` on numbers/strings — deterministic codepoint ordering |

## 3. Boundaries (documented, accepted)

- **Currency/marks formatting** — marks are plain numbers (can be negative
  with GATE schemes); no locale grouping.
- **No timezone strategy** — attempt timestamps are ISO UTC; display uses the
  browser's local rendering. Acceptable for a personal practice tool; a
  server-side deadline enforcement item ([roadmap.md](roadmap.md) §5) will
  keep authority in UTC.
- **English-only error strings** — asserted where tests land.

## 4. Rules for contributors

1. Keep UI strings as whole literals in components (no concatenated
   sentences) — future extraction stays mechanical.
2. Dates: store ISO, format at render.
3. Numbers: store numbers, format at render.
4. New question types must not encode language-dependent logic in scoring
   (the NAT range model is numeric by design).

## 5. Revisit triggers

Open an ADR before localizing if: additional exam bodies (regional-language
papers) are added; a deployment serves non-English users; or a mobile client
arrives. Estimated shape: react-i18next with namespaces per page, ICU
messages for counts — a MINOR release ([spec-delivery.md](spec-delivery.md) §6).
