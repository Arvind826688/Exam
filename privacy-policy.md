# Privacy Policy

**Effective date:** 2026-12-19 · **Project:** GATE TestPrep Engine (Exam) ·
**Maintainer:** Arvind826688 (UnnatSystems)

## 1. Scope

This policy covers the Exam **software** (source, docs, CI) and its
**repository** on GitHub. The software is self-hosted: whoever runs the
server operates it and is responsible for the data it holds.

## 2. The short version

The app stores **only what it needs for exam practice**: your email, a bcrypt
password hash, and your exam attempts (answers, timing, scores). Everything
resides in `server/data/*.json` **on the machine running the server**. There
is **no telemetry, analytics, third-party scripts, or outbound calls** from
the software — the only network traffic is between your browser and your
server.

## 3. Data the software processes

| Data | Where | Why | Lifetime |
|---|---|---|---|
| Email | `data/users.json` | login identity | until deleted |
| Password | `data/users.json` — **bcrypt hash only** | authentication | until changed/deleted |
| Exam attempts | `data/attempts.json` — answers, per-question timing, scores, status | history + analytics | until deleted |
| JWT | your browser's storage; a signed token containing only `userId` | session | 7 days (expiry) |
| IP/headers | seen by the server in transit; **not stored, not logged** | — | — |

**Not collected:** names, phone numbers, payment data, exam results from any
real authority, tracking identifiers, or analytics events.

**Self-hosted posture:** you are the operator. Deleting `server/data/`
(or specific records) erases the corresponding data — there is no other copy.

## 4. Third-party data flow

**None from the software.** No CDNs in the client bundle (Vite bundles
everything), no external APIs, no analytics, no fonts fetched remotely.
The only network relationships are browser↔your-server.

## 5. Data the project's infrastructure processes (GitHub)

Repository interactions are governed by [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement).
The CI pipeline builds public source (`npm ci` on both packages) — no user
data exists in the repository (the `data/` directory is generated at runtime
and gitignored), and no secrets are used (`permissions: contents: read`).

## 6. Sensitive-data guidance

- Practice attempts reveal study patterns — if you operate an instance for
  others, tell them where data lives and how to leave.
- `data/users.json` contains bcrypt hashes — treat the file as sensitive;
  back it up with the same care as a password database.
- Don't paste real personal data into issue reports.

## 7. Your rights

- **App data:** you are the controller and processor on your own instance —
  inspect (open the JSON), export (copy the files / build an export from the
  API), rectify (edit in-app), erase (delete records or `data/`).
- **Repository data:** for personal data in commits/issues you authored,
  open an issue and the maintainer will assist via GitHub's processes.
- The project performs no processing of personal data on behalf of its users
  ([research-log.md](research-log.md) R4 records the OSS-GDPR analysis).

## 8. Children

General-audience developer tool (GATE is a post-graduate exam); no personal
data is collected from anyone by the project itself.

## 9. Changes

Material changes land as commits to this file with a new effective date and
a [changelog.md](changelog.md) note. Any feature adding storage, accounts
with personal profiles, or third-party services (all currently out of scope
— [plan.md](plan.md] §2) requires a plan revision, an ADR, and a fresh
review of this policy.

## 10. Contact

Open an issue at https://github.com/Arvind826688/Exam/issues.
