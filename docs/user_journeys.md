# Three hypothetical user journeys

These are scenario-based maps informed by Project 1's secondary research and require validation. Five supplied questionnaire records inform context/accuracy steps; see [response synthesis](../research/response_analysis.md). No respondent was observed performing these journeys. The personas are role archetypes, not named or interviewed participants.

## J1 — Backend developer planning a change

Scenario: changing an order-creation API contract. Goal: know which services may break before writing code.

| Stage | User action | Thought / emotion (hypothesis) | Pain | Opportunity | Screen / measure |
|---|---|---|---|---|---|
| Discover | Open workspace and select services | Where are the relevant repositories? | P1 | Show available scope clearly | 1–2; scope completion |
| Prepare | Check index readiness | Are these snapshots current? | P3 | Explicit state and commit | 3; successful index tasks |
| Investigate | Ask impact question | Which downstream clients use the contract? | P1 | Retrieve across selected repos | 4–5; M1 |
| Verify | Review dependency edge and citation | Can I trust this? | P2 | Map plus file/line evidence | 6–7; M3 |
| Decide | Export impact report | Ready to plan safely | P4 | Read-only report and next actions | 8; M2/M4 |

## J2 — New engineer onboarding

Scenario: understand the checkout-to-orders flow and shared contracts. Goal: independently locate entry points and explain dependencies.

| Stage | User action | Thought / emotion (hypothesis) | Pain | Opportunity | Screen / measure |
|---|---|---|---|---|---|
| Orient | Read workspace scope and access | I don't know these repos yet | P1 | Descriptive repo cards | 1–2; scope comprehension |
| Prepare | Check snapshots | Is everything ready? | P3 | Simple readiness and status definitions | 3; readiness comprehension |
| Ask | Use a suggested question | How do these components connect? | P1 | Guided example and scope | 4–5; M1 |
| Learn | Inspect edges and snippets | Can I find the actual file? | P2 | Citations with revision and lines | 6–7; M3 |
| Summarize | Save read-only report and feedback | I can explain the architecture | P4 | Clear evidence and limits | 8; M2 |

## J3 — Tech lead reviewing impact and boundaries

Scenario: review impact for a proposed API-contract change without accessing a restricted repository. Goal: verify scope, evidence and unknowns.

| Stage | User action | Thought / emotion (hypothesis) | Pain | Opportunity | Screen / measure |
|---|---|---|---|---|---|
| Scope | Select approved repositories | I should not see restricted code | P4 | Disable denied repos; least privilege | 1–2; M4 |
| Inspect | Review freshness and errors | Old source may mislead reviewers | P3 | Snapshot states and retry | 3; M3 |
| Evaluate | Ask a question about impact | Are unsupported dependencies identified? | P2 | Grounded facts vs unknowns | 4–5; M1 |
| Audit | View map and individual source | Is each edge justified? | P2 | Evidence-backed edges | 6–7; M3 |
| Approve | Export scoped report and provide feedback | No data outside permission boundary | P4 | Scoped export; no write actions | 8; M4 |
