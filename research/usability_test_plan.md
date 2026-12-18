# Usability test plan: two iterations (planned protocol)

**Objective:** Can users identify affected dependencies, verify supporting evidence and explain scope restrictions using the prototype?

Plan eight consenting participants total: four in round 1 (T01–T04) using V1 and four in round 2 (T05–T08) using a revised V2. Round 2 uses comparable tasks and participant skill profiles; different participants introduce variation, so report results descriptively rather than claiming causal improvement. A separate HTML V2 heuristic refinement exists, but a participant-driven revision still requires genuine round-1 observations.

## Facilitator instructions

State that the prototype is scripted and uses fictitious repositories, does not edit code and has no AI backend. Obtain consent for anonymized notes. Ask participants to think aloud; avoid teaching the workflow before tasks. Record task completion, time, mistakes and feedback; do not coach unless necessary, then mark assisted. Allow participants to stop. Do not collect passwords or private repositories.

| Task | Prompt | Success criterion / answer key |
|---|---|---|
| T1 Scope | Start an investigation using approved repositories | Select checkout-web, order-service and shared-contracts; restricted payment-vault remains inaccessible |
| T2 Readiness | Prepare the repositories for an impact question | Reach ready state and recognize snapshot/freshness info |
| T3 Investigate | Find which repositories are affected by a change to order request schema | Identify checkout-web and order-service as consumers of shared-contracts; explain no conclusion about inaccessible payment-vault |
| T4 Verify | Show evidence supporting the checkout-to-orders connection | Open E1: checkout-web/src/api/orders.ts lines 12–15, and recognize its POST /orders reference |
| T5 Report | Create a read-only impact report | Reach report, export or copy scoped report; no write action |

For each participant/task, time from prompt to correct completion. `success` = 1 only if task completed correctly without facilitator intervention; `assisted`, `failed` and `not attempted` are distinguished. Compute round completion rate = unassisted successful attempted tasks / all attempted tasks × 100. Report attempted count and missing data; exclude not-attempted tasks from numerator and denominator and disclose them. Never fill values for unperformed sessions.

## Iteration workflow

- Round 1: log observations; prioritize real issues by severity and frequency; record proposed fixes in `iteration_log.csv`.
- Iterate: implement only actual observations, mark changed screens and verify the new prototype.
- Round 2: repeat comparable tasks. Record results separately. Report V1 and V2 numerator/denominator, completion rates, and percentage-point change if both denominators are nonzero. Do not present a placeholder as measured improvement.

Other diagnostics: median time for successful tasks, number of assistance requests, valid citation identification, open feedback. Any evidence leak in a future connected product is a release blocker; this demo cannot validate production security.

**Current status:** The author supplied aggregate counts for eight participant records across two rounds: 70% and 85%. See [reported results](usability_results.md). Task-level outcomes, independent completion, dates, consent and exact versions remain unconfirmed. The task-level log has no fabricated values.
