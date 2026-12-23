# ORIGEN-INTELTECH — Proactive Satisfaction Spec (SHORT: placeholder repo)

- Repo: `loycle360-spec/ORIGEN-INTELTECH` · Date: 2026-12-23 · Status: DRAFT — placeholder; scores are placeholders, unvalidated.
- Product: "Digital Genesis - Living Book on App Development & Tech Entrepreneurship" (`README.md`, 2 lines — the entire repo). No chapters, site code, assets, or build files exist here.
- User: UNKNOWN - needs input (presumably readers/learners — unproven). Stack: UNKNOWN - needs input (Markdown-only today; publishing format undecided). Data model: none (static text). State: idea placeholder.

## 1. Purpose

Target user/core job: UNKNOWN - needs input. Draft hypothesis to validate: aspiring app developer/entrepreneur who wants a living, continuously updated book. Promise: do not publish until format + audience are decided.
Decisions needed: (1) Audience + promised outcome (learn to ship an app? entrepreneurship guidance?). (2) Format — GitHub Pages site, ebook/PDF, in-repo Markdown book, or newsletter? (3) "Living" mechanics — update cadence, versioning, reader feedback loop? (4) Relationship to ORIGENTEK product repos — companion content or standalone?

## 2. Outcome table (hypotheses — replace with reader research)

Satisfaction alternative assumed: blogs/videos/courses. Every score: ESTIMATE - validate with readers.

| ID | Desired outcome | Imp. | Sat. today | Opportunity | In v1? |
|---|---|---|---|---|---|
| O1 | Minimise the time to go from idea to a first shipped app (guided path) | UNKNOWN | UNKNOWN | — | Decide first |
| O2 | Increase the likelihood readers finish (structure, momentum, exercises) | UNKNOWN | UNKNOWN | — | Decide first |
| O3 | Minimise the time to find the right chapter/topic (navigation/search) | UNKNOWN | UNKNOWN | — | Decide first |

No numbers assigned: audience/format undecided, so Importance cannot be grounded. Validate with 5+ target readers before scoring.

## 3. Scope

In v1: decide format + audience; publish ONE complete starter chapter/path (not the whole book) and test it with readers. Out of scope: full book production, payments/subscriptions, community features, print edition — until the starter path proves satisfaction (section 10).

## 4. Acceptance criteria (template)

- Draft O1: Given a new reader, when they follow the starter path, then they reach a defined milestone (e.g. runnable hello-app) by following only the book. Error case: Given a broken tool/version instruction, when hit, then errata/feedback path is obvious and fixes are versioned.
- Draft O2: Given a reader mid-path, when they pause and return days later, then "where was I" recovery is one click/eyeful. Error case: Given outdated chapter, then last-updated/version banner shows.
Finalise after format decision; add error/recovery case per outcome.

## 5. Data model

Static content only today: `README.md`. Future minimum: chapter metadata (title, order, updated date, version). Reader data default: collect nothing (no analytics) until a feedback mechanism is explicitly designed with consent. Never collect: reader emails without opt-in.

## 6. Non-functional requirements (defaults)

Secrets: none (static). Validation: link/code-sample checks in CI once site exists. Auth/RLS: N/A unless accounts/payments scope in (then mandatory). HTTPS: GitHub Pages/custom domain HTTPS-only. Performance budget: chapter pages <2s LCP on mobile broadband (set at build). Mobile/accessibility: readable on phones; WCAG 2.2 AA intent (headings, alt text, contrast) — a book must be screen-reader friendly. Errors: 404/feedback paths. AI cost cap: required if AI summarisation/generation features scope in. Observability: privacy-respecting aggregate read stats only with consent design; default none.

## 7. Build rules for AI agents

Do not generate a whole book unprompted. First deliverables: decision record + chapter outline + ONE draft starter chapter for owner review. Then: small increments, fact-check code samples by running them, list changes/assumptions/unverified, no format/platform lock-in without spec update.

## 8. Verification gates

Starter-chapter gates: code samples executed; links checked; readability/accessibility pass. Pre-launch: HTTPS verified, mobile pass, feedback path tested. Rollback: git history = versioning (living book advantage — keep commits small).

## 9. Definition of Done

- [ ] Audience/format/cadence decisions recorded; outcomes scored with readers.
- [ ] Starter path passes section-4 criteria with 5+ readers.
- [ ] README becomes a real landing page (contents, how to read, how to give feedback).
- [ ] Licence/copyright stance stated for book content.
- [ ] Satisfaction measurement (section 10) run; dated score history started.

## 10. Satisfaction measurement

Reader test: 5+ target readers work through the starter path unaided; rate outcomes 1–10 + verbatim; record completion + time + stuck points. Weighted index Σ(Imp×Sat)/ΣImp over v1 outcomes with READER scores. PMF-adapted: "How would you feel if this book disappeared?" ≥40% "very disappointed" before investing in full-book production. Pre-set go/no-go (e.g. index ≥7 + completion ≥80% to continue). Remove ESTIMATE flags only with reader data.

## 11. Current gaps (audit, read-only)

Verified: repo = single `README.md` (148 bytes). No site, chapters, tests, CI, `.gitignore`, or licence.
Gaps: audience/format/update mechanics UNKNOWN; no feedback mechanism; no licence stance for future book content; nothing to validate technically yet. Nothing fixed by this spec.
