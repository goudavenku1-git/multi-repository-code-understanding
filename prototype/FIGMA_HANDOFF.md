# Eight-screen design handoff

**Native Figma V1:** [Open editable design](https://www.figma.com/design/UGRR5iDLtSZnL3zAUD5MCL?node-id=2-6). The eight top-level frames have native editable layers and reusable button components, with forward/back navigation and previous-screen shortcuts. Forty-three click navigation connections were verified by readback. Select screen 01 and choose Present to preview. Sharing permissions must be checked by the owner. This is a fixed scripted flow, not a live repository connection or usability study.

The eight PNGs are original static design references for the proposed RepoLens interface; they are not browser screenshots or an editable native Figma file. The separate `../index.html` is the refined HTML V2 demo; `v1.html` archives the original HTML. Native Figma remains V1.

| Screen | Reference layout | Native click-through interaction |
|---|---|---|
| 1 | [Workspace overview](screens/01-workspace-overview.png) | Select repositories → 2 |
| 2 | [Select repositories](screens/02-select-repositories.png) | Prepare repositories → 3; back → 1 |
| 3 | [Index readiness](screens/03-index-readiness.png) | Continue to question → 4; change scope → 2 |
| 4 | [Ask a question](screens/04-ask-a-question.png) | Analyze question → 5; back → 3 |
| 5 | [Grounded answer](screens/05-grounded-answer.png) | Explore map → 6; back → 4 |
| 6 | [Dependency map](screens/06-dependency-map.png) | Inspect source evidence → 7; back → 5 |
| 7 | [Source evidence](screens/07-source-evidence.png) | Create impact report → 8; back → 6 |
| 8 | [Impact report](screens/08-impact-report.png) | Start again → 1; back → 7 |

## Optional manual reconstruction from the static references
1. Create a design file and eight 1440 × 960 frames. Name each by the screen title.
2. Place the corresponding PNG inside each frame, fitting to frame boundaries. Lock the image layer.
3. Add transparent hotspot rectangles over the primary and back buttons. In Prototype mode connect the hotspot to its destination frame using On click → Navigate to.
4. Set screen 1 as the starting point. Present and walk the flow. This yields a basic image-based native prototype, not an editable component system.
5. For editable design layers, recreate cards, text and controls as native elements with auto layout; replace PNG backgrounds before describing the file as editable.
6. Share the file or prototype link with reviewer permissions and place it in the repository README only after it exists.

Design system reference: dark navy sidebar, light neutral page, white cards, teal primary actions, amber evidence limitations, compact sans-serif typography. Explicit state labels distinguish ready, unavailable and selected repositories.
