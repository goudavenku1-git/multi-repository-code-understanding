# Product Requirements Document: RepoLens

**Feature:** Multi-repository code understanding | **Version:** 1.1 discovery draft | **Owner:** Venkana Gouda (portfolio) | **Date:** 18 Dec 2026

## 1. Executive summary

RepoLens is a proposed read-only developer assistant that lets a developer select permitted GitHub repositories, ask a cross-repository impact question and inspect a dependency map backed by exact file/line citations. The product is designed to support understanding before edits. This is a portfolio concept informed by secondary research, not a shipped product or validated market gap.

## 2. Background and evidence

Project 1 compared six AI coding tools across 20 criteria and coded 112 distinct public G2 reviews. Accuracy/verification (29) and context/architecture (25) led the sample; reliability/latency (13) and scope/control (7) also appeared. These counts reflect the convenience sample, not market prevalence. Existing tools already have multi-repository features, so the hypothesis concerns quality, traceability and controlled scope rather than market absence. See [Project 1](https://github.com/goudavenku1-git/ai-coding-tools-competitor-analysis) and [evidence snapshot](../data/evidence_snapshot.csv).

Response synthesis: five supplied records report accuracy problems, cross-repository difficulty and project-wide context needs; three describe confusing explanations. No direct evidence of scope expansion emerged. See [coding and limitations](../research/response_analysis.md).

## 3. Problem statement and target users

Developers maintaining interdependent services can spend time navigating separate repositories, checking whether AI answers match actual code, and determining impact without crossing access boundaries. Poor context and unsupported outputs may create rework. We hypothesize that a source-grounded read-only workflow helps users identify affected services faster and more accurately.

| ID | Hypothesized pain point | Project 1 signal | Product response |
|---|---|---|---|
| P1 | Fragmented cross-repository context | 25 context/architecture reviews | Repository scope and dependency map |
| P2 | Untrustworthy or inaccurate explanations | 29 accuracy/verification reviews | Citation-first answers and explicit unknowns |
| P3 | Failed, stale or slow analysis | 13 reliability/latency reviews | Index state, readiness and actionable retries |
| P4 | Unwanted scope expansion | 7 scope/control reviews | Read-only permission boundaries and no implicit expansion |

**Target segments (hypothetical):** backend developer investigating a change, new engineer onboarding, tech lead reviewing impact. Three journey maps reside in [user journeys](user_journeys.md). Five author-supplied questionnaire responses (unverified identity/consent) are summarized in [response analysis](../research/response_analysis.md); five further genuine responses are pending. Planned interviews are specified in [research/interview_plan.md](../research/interview_plan.md).

**Job to be done:** When I plan a change across services, help me establish what is affected and why, using evidence from repositories I can access, so I can make a safe engineering decision.

## 4. Goals, non-goals and MVP

Goals: reduce time to an accurate dependency answer; increase citation validity; enforce repository permissions. Commercial feasibility and willingness to pay are untested.

The 15-feature RICE model in [prioritisation](../data/rice_prioritisation.csv) uses hypothetical quarterly reach (out of 1,000 eligible users), impact (0.25/0.5/1/2/3), confidence as a fraction, and person-weeks of effort. Estimates are illustrative and must be recalibrated after interviews and engineering estimation. Top three features:

| Priority | Feature | MVP scope | Stories |
|---|---|---|---|
| 1 | F01: Read-only repository connection and indexing | Authorize, select, index, show status and retry, reject unavailable repos | US01–US04 |
| 2 | F02: Citation-grounded cross-repository answers | Ask in selected scope; return answer, citations and unknowns; inspect evidence | US05–US08 |
| 3 | F03: Dependency and impact map | Show evidence-linked edges, filter and view impact, export/feedback with scoped report | US09–US12 |

**Non-goals:** automated file edits, code generation or PR creation, write access, general-purpose AI chatbot, GitLab integration, private code hosting, production billing. MVP is an integrated read-only experience; no backend or real GitHub authorization is implemented in the prototype.

## 5. Functional requirements

**F01:** Authorization is read-only and limited to explicit repositories. List only allowed metadata; show excluded demo items as inaccessible without exposing contents. Select at least two permitted demo repos for cross-repo mode. Index snapshot metadata (repo, branch, commit, time). Show pending, ready, failure and stale states; retry failed items and prevent answering until selected repos are ready. Revalidate grants before every retrieval, not only at connection.

**F02:** Ask natural-language questions; restrict retrieval to selected, authorized snapshots. Answer with per-claim evidence (repo/path/commit/start-line/end-line). Unverified or missing connections are labeled unknown, not asserted. Citation view shows snippet, source context and revision; no unapproved repository content in answers, snippets or reports. Unsupported queries and empty input return guidance, not invented answers.

**F03:** Map services and directional dependencies that are supported by authorized source evidence. Edges are typed and linked to citations; inferred edges marked uncertain if included. Users can inspect an edge, filter to a service, view impact and create a read-only report with source references. Feedback records usefulness and optional notes without exposing code in analytics by default.

Detailed user stories and Given/When/Then criteria are in [user stories](../data/user_stories.csv) and [acceptance criteria](../data/acceptance_criteria.csv): 12 stories × 3 criteria = 36. Criteria describe proposed production behavior; only a subset is demonstrated with scripted local data.

## 6. User flow and eight-screen prototype

1. Workspace overview → 2. Repository selection → 3. Index readiness → 4. Ask a question → 5. Source-grounded answer → 6. Dependency map → 7. Source evidence → 8. Impact report and feedback.

See [native Figma prototype](https://www.figma.com/design/UGRR5iDLtSZnL3zAUD5MCL?node-id=2-6), [prototype flow](../prototype/FIGMA_HANDOFF.md) and [clickable HTML](../index.html). The sample uses fictitious checkout, orders and shared-contract services. No actual GitHub access or AI inference occurs.

## 7. Non-functional requirements and constraints (proposed)

- **Security:** least-privilege authorization, repository-level enforcement at retrieval and rendering, recheck access on every request, treat repository text as data not instructions; revoke credentials and cached access on disconnect. No writes or command execution.
- **Privacy:** avoid raw source code in product telemetry; minimize retained snippets; encryption in transit/at rest; disclose retention and deletion behavior before connecting. Do not include unauthorized code or filenames in export.
- **Reliability:** clear state for indexing, retry and stale snapshots; never silently use stale evidence. If request fails or scope changes, offer recovery and show uncertainty. Proposed service target: p95 simple supported question response ≤10 seconds after fresh indexing (engineering validation needed).
- **Accessibility:** keyboard navigation, visible focus, text labels for states/edges and non-color indicators. Responsive desktop and mobile fallback.
- **Dependencies:** GitHub read-only app authorization, index/search storage with access controls, dependency extraction, evidence renderer, audit logging and consented analytics. Architecture details need engineering and security review.

## 8. Success metrics (proposed targets, no baseline)

| Metric | Definition | Target and measurement |
|---|---|---|
| M1 Dependency identification accuracy | Correct required dependencies identified / all required dependencies in task answer key; separately record false positives | ≥90% on controlled tasks; compare with baseline using the same task difficulty |
| M2 Time to correct answer | Median elapsed seconds from question start to independently verified correct answer; separately count incomplete tasks | ≥25% lower than current-workflow median; timing per completed task, report completion denominator |
| M3 Valid citation rate | Citations matching accessible repo, revision, line range and the claim / citations evaluated | ≥95% on manually audited sample; evaluate unsupported claims separately |
| M4 Unauthorized exposure incidents | Count confirmed unauthorized repo metadata/content disclosures in adversarial access tests | 0 in pre-release test suite; any incident blocks release; zero observed incidents does not prove zero risk |

Record baseline/test data only after genuine sessions. See [metric definitions](../data/success_metrics.csv). Task completion for usability testing is a separate diagnostic, not a claimed result.

## 9. Roadmap and milestones (illustrative)

| Milestone | Scope | Exit criteria |
|---|---|---|
| Discovery, week 1 | Recruit 10 developers, validate four hypotheses, revisit RICE | Interview consent, documented evidence and updated problem scope |
| Prototype, weeks 2–3 | Eight screens, test with eight participants, revise between two rounds | Capture results and observed friction; iterate based on actual evidence |
| MVP build, weeks 4–8 | F01–F03, permissions, source citations, map, metrics instrumentation | 36 acceptance criteria assessed; security gates passed |
| Pilot, weeks 9–10 | Small opt-in engineering teams | Evaluate M1–M4; decide iterate, hold or launch |

Dates are planning assumptions, not delivery commitments. See [roadmap](roadmap.md).

## 10. Risks, open questions and launch decision

| Risk | Mitigation / open question |
|---|---|
| False dependency edges | Evaluate against answer key; label ambiguous edges; require evidence |
| Access-control leakage | Enforce ACL at query, retrieval, citation and export; independent testing |
| Stale snapshots | Show commit and freshness, invalidate after grant or source change |
| AI cost and latency | Set bounded scope and request budgets; benchmark after build |
| User adoption | Validate that cross-repo tasks recur and users value evidence, not just code generation |

**Release gate:** no authorization leak, required acceptance criteria pass, and controlled pilot demonstrates useful improvement against baseline. Until then this is a proposed feature. No ten-interview study or production functionality is claimed. The user-reported usability diagnostic (70% to 85%) is separate from product success metrics; test conditions and versions need confirmation. See [results](../research/usability_results.md).
