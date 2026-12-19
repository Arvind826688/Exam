# Terms of Service

**Effective date:** 2026-12-19 · **Project:** GATE TestPrep Engine (Exam) ·
**Maintainer:** Arvind826688 (UnnatSystems)

These terms govern use of the Exam **source code, documentation, and
repository services** (issues, PRs, CI). By cloning, running, or contributing,
you agree to them. **The repository currently carries no LICENSE file** —
until one is added (roadmap §3), default copyright terms apply: all rights
reserved by the author, with the author's implicit permission for personal/
educational use of the code as published.

## 1. What this software is (and is not)

A **GATE exam practice simulator**: client-side scoring with answer keys
delivered to the browser, JSON-file persistence, no proctoring. It is not: a
secure examination platform, an official GATE product, or a certification
source. Scores from this tool say nothing official about the real exam.

## 2. Content and dataset rules

- The bundled GATE papers are **practice datasets**; GATE and its question
  content belong to IIT/IIM bodies and NTA/IITG authorities as applicable.
  The repository distributes them for practice; do not republish them
  commercially or claim authorship.
- Do not attach real personal data (or more real papers with unclear rights)
  to issues/PRs.

## 3. Acceptable use (repository services)

- Be civil; no harassment, hate, or abuse ([GitHub Community Guidelines](https://docs.github.com/en/site-policy/github-terms/github-community-guidelines) as baseline).
- No spam, advertising, or off-topic flooding; no malicious payloads; no CI
  abuse.
- If you *operate* an instance for others: you set the instance's rules,
  protect `server/data/`, and are responsible for your users' data
  ([privacy-policy.md](privacy-policy.md) §1).

The maintainer may remove content or restrict repository features for
violations.

## 4. Contributions

- Welcome within the documented scope ([plan.md](plan.md) §2) — check
  [roadmap.md](roadmap.md) and [decisions.md](decisions.md) first.
- Contribution licensing awaits the LICENSE decision (§1) — by opening a PR
  you agree your contribution will be licensed under whatever license the
  maintainer selects.
- Conventions: [commits.md](commits.md); evaluation/route changes need tests
  once roadmap §1 lands; architectural proposals go through an ADR entry.

## 5. Warranty and liability

Provided **"AS IS", WITHOUT WARRANTY OF ANY KIND** (and without a license
grant beyond the implicit personal-use permission noted in §1 until the
LICENSE lands); the authors are **not liable** for any claim or damages —
including score accuracy, data loss in the JSON storage (documented race
behavior, [security.md](security.md) §6), and any over-reliance on practice
scores as a predictor of the real GATE.

## 6. Availability

Best-effort, zero-SLA personal project. Tags/releases are proposed via
[decisions.md](decisions.md) ADR-EXAM-5.

## 7. Third-party services

- **GitHub** hosts the project under [GitHub's Terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service).
- The client bundle loads **no third-party assets**; the software makes no
  outbound calls ([privacy-policy.md](privacy-policy.md) §4).

## 8. Changes to these terms

Changes land as commits to this file with a new effective date and a
[changelog.md](changelog.md) note. Continued use of repository services after
a change constitutes acceptance.

## 9. Contact

Open an issue at https://github.com/Arvind826688/Exam/issues.
