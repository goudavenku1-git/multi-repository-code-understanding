# RepoLens — Multi-Repository Code Understanding
Product Manager Intern portfolio case study | Venkana Gouda | December 2026

## Overview
RepoLens is a proposed read-only AI coding assistant for developers investigating changes across interdependent repositories. The concept brings repository scope, dependency maps and source citations into a single investigation workflow. It builds on the secondary research in [Project 1: AI coding tools competitor analysis](https://github.com/goudavenku1-git/ai-coding-tools-competitor-analysis).

**Status:** portfolio discovery draft and scripted interactive prototype (native Figma V1 and HTML V2). This is not a deployed AI product. Five questionnaire responses were supplied by the author (identity and consent unverified); five separate synthetic practice examples are excluded from counts. The author reported aggregate counts for eight participant records over two rounds: 14/20 (70%) and 17/20 (85%), a +15 percentage-point difference. Session and task-level evidence, consent, independent completion and exact test versions are not confirmed. The research instruments and blank logs are provided to conduct those activities honestly. AI assisted in preparing this portfolio; the author should review the evidence, assumptions and scope before presenting it.

## Explore the work
| Deliverable | File | Status |
|---|---|---|
| Product requirements | [PRD](docs/PRD.md) | 1 draft |
| Customer journey mapping | [3 journeys](docs/user_journeys.md) | Hypothesized scenarios |
| Pain points | [Evidence snapshot](data/evidence_snapshot.csv) | 4 secondary hypotheses; [4 preliminary response themes](data/supplied_response_themes.csv) |
| User stories | [Backlog](data/user_stories.csv) | 12 stories |
| Acceptance criteria | [Acceptance criteria](data/acceptance_criteria.csv) | 36 criteria |
| Success metrics | [Metric definitions](data/success_metrics.csv) | 4 proposed targets; no results |
| Prioritization | [RICE matrix](data/rice_prioritisation.csv) | 15 ideas; 3 MVP recommendations |
| Roadmap | [Delivery roadmap](docs/roadmap.md) | Proposed |
| Interactive prototype | [HTML demo](index.html) | 8 screens; scripted, V2 HTML; [V1 archive](prototype/v1.html) |
| Native Figma prototype | [Open editable Figma design](https://www.figma.com/design/UGRR5iDLtSZnL3zAUD5MCL?node-id=2-6) / [handoff](prototype/FIGMA_HANDOFF.md) | 8 native editable frames, scripted navigation |
| Developer interviews | [Plan](research/interview_plan.md) / [log](research/interview_log.csv) | 5 supplied questionnaire responses, unverified; 5 pending |
| Usability testing | [Plan](research/usability_test_plan.md) / [log](research/usability_test_log.csv) | [8 reported participant records; 2 rounds; 70% → 85%](research/usability_results.md) |
| Iteration tracking | [Iteration log](research/iteration_log.csv) | [AI-assisted heuristic review](research/heuristic_evaluation.md); round totals reported; test format and edits tested unconfirmed |
| Interview preparation | [Explanation guide](docs/interview_guide.md) | Study material |

## Preliminary discovery and design iteration
[Response analysis](research/response_analysis.md) identifies four overlapping themes from five supplied responses. [Heuristic evaluation](research/heuristic_evaluation.md) documents five HTML V2 changes; the reported usability totals are documented separately and cannot be attributed to these changes. Synthetic practice data is separate and must not be included in evidence counts.

## Reported usability diagnostic
Round 1: **70% (14/20)**; Round 2: **85% (17/20)**; difference: **+15 percentage points**. See [results and limitations](research/usability_results.md). This is descriptive, not a causal claim, and does not validate the four proposed PRD metrics.

## MVP priorities
RICE = Reach × Impact × Confidence ÷ Effort. All inputs are working assumptions, not observed usage.
1. Read-only connection and indexing — 480
2. Citation-grounded cross-repository answers — 450
3. Dependency and impact map — 336

## Prototype walkthrough
[Open the native Figma design](https://www.figma.com/design/UGRR5iDLtSZnL3zAUD5MCL?node-id=2-6). Select screen 01 and choose Present to walk through the eight frames. The Figma file has editable text, layouts and reusable action components; navigation destinations were checked programmatically. Figma sharing is controlled by the file owner.

Download or clone the repository, then open `index.html` in a browser (no installation required). Select the three approved fictional repositories, prepare their snapshots, ask a supported question, inspect the grounded answer and dependency map, open source evidence and export a scoped report. The prototype does not connect to any repository, run AI inference, or collect feedback. Do not enter private code or credentials.

![Concept preview: grounded answer](prototype/screens/05-grounded-answer.png)

## Evidence limitations
Secondary signals come from Project 1's public-review convenience sample. The original four pain-point hypotheses, segments, RICE values and metric targets remain provisional; preliminary questionnaire themes are documented separately. Preliminary counts use five author-supplied answers only. No completed ten-interview study is represented. The usability totals are self-reported, and the prototype version tested and full scoring protocol are unconfirmed. The Figma design contains a fixed click-through flow, not a functioning AI backend. The PNGs are static design reference layouts, not browser screenshots. Before claiming research or testing on a resume, conduct and document it.

## Files
CSV files open directly in Excel or a spreadsheet application. Blank results are intentional; they are not zeros. The Markdown documents are readable directly on GitHub.
