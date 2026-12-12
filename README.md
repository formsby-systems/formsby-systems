# Dylan Becchetti

**Lehigh mechanical engineering student (January 2027) building tools for operations teams.**
I spent three internships at Cardinal Glass, where I rebuilt a production tracker the floor team used every shift. I also build workflow and quality-control tools with AI coding assistance. Based in Bethlehem, PA. U.S. citizen seeking fully remote work starting January 2027.

[Portfolio](https://formsby-systems.github.io/engineering-portfolio/) · [Résumé (PDF)](https://formsby-systems.github.io/engineering-portfolio/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/dylan-becchetti-637535278) · dylanbecc123@gmail.com

## Start here (five minutes)

1. **Run the release gate.** The test gate blocks a release if a test fails outside the tracked baseline. The repo includes one recorded cycle with two blocks and an approval. [agent-platform-release-gate](https://github.com/formsby-systems/agent-platform-release-gate)
2. **See how I tested a design choice.** Skillmend turns project findings into procedures a later session can use. In a matched trial a compact project map did as well with less effort, so I made it the default. [skillmend](https://github.com/formsby-systems/skillmend)

## Projects

| Project | What it does | Where it stands | Public |
|---|---|---|---|
| **Agent Platform** (private) | Coordinates AI development work with defined roles, spend caps and release checks | Each gated GitHub push requires an isolated test run with no new failures against a tracked baseline and approval of the exact commit by a separate AI reviewer. As of Dec 9, 16 gated pushes passed both checks. The public release gate includes a recorded block-to-approval example. | [release gate](https://github.com/formsby-systems/agent-platform-release-gate) · [case study](https://formsby-systems.github.io/engineering-portfolio/agent-platform.html) |
| **Midas** (private) | Evaluates futures strategies using historical simulations | A robustness study screened 1,103 configurations | [case study](https://formsby-systems.github.io/engineering-portfolio/midas.html) |
| **Operalith** | Keeps a customer request linked to its project, tasks and supplies | Guided demo with fictional records | [retry example, 7 tests](https://github.com/formsby-systems/operalith-retry-example) · [case study](https://formsby-systems.github.io/engineering-portfolio/operalith.html) |
| **Formsby** | Checks a saved search for new matches and price drops | Public first check and a seven-test example of the watch rules | [watch rules](https://github.com/formsby-systems/formsby-watch-rules) · [case study](https://formsby-systems.github.io/engineering-portfolio/formsby.html) |
| **Cardinal Glass** | Production tracker and weekly defect scorecard from three summer internships | Linked the scorecard to a production log of 10,000+ entries and used it in daily meetings during the internship | [case study](https://formsby-systems.github.io/engineering-portfolio/cardinal.html) |
| **Kinetic Wilbur** | Full-scale OpenSCAD models for an 80-inch hanging planetary gear sculpture (Lehigh capstone team) | The team demonstrated the motion in a hand-driven prototype, assembled the first planet unit, and CNC-cut the sun gear and ring segments | [case study](https://formsby-systems.github.io/engineering-portfolio/wilbur.html) |

## How the pieces fit

```mermaid
flowchart LR
  B[Boss agent: sets the goal] --> M[Manager agent: plans the patch]
  M --> W[Worker agents: write small patches]
  W --> G{"Two required checks<br/>Isolated test run: no new failures against tracked baseline<br/>Separate AI reviewer: approves the exact commit"}
  G -->|either fails| X[Back to the workers]
  G -->|both pass| P[Pushed to GitHub]
  S[Spend caps and approval gates I set] -.-> M
  S -.-> W
```

## Open source

| Repo | What it is | Status |
|---|---|---|
| [`agent-platform-release-gate`](https://github.com/formsby-systems/agent-platform-release-gate) | Test gate that blocks only on new failures, with one real block-to-approval cycle. MIT. | 3 tests plus a demo; real ledger from Dec 5 |
| [`operalith-retry-example`](https://github.com/formsby-systems/operalith-retry-example) | Retried saves and stale edits in a workspace app, 7 tests. MIT. | Original method tested with in-memory records |
| [`formsby-watch-rules`](https://github.com/formsby-systems/formsby-watch-rules) | Alert rules and spending limits for saved searches, 7 tests. MIT. | Dependency-free example with sample listings |
| [`hive-workflow`](https://github.com/formsby-systems/hive-workflow) | Read-only workboard that shows assignments, partial work and open uncertainty. Python standard library, 45 tests. MIT. | Synthetic examples only |
| [`skillmend`](https://github.com/formsby-systems/skillmend) | Agent skill for turning a project result into a tested, reversible procedure. MIT. | Documented nine-session trial |
