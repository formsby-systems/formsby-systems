# Dylan Becchetti

**Mechanical engineer (Lehigh, January 2027) who finds where operations lose time or data, then builds the tool that fixes it.**
Three internships at Cardinal Glass, including a production tracker rebuild, plus software projects I lead and build with AI coding tools. U.S. citizen, Bethlehem PA, looking for fully remote work from January 2027.

[Portfolio](https://formsby-systems.github.io/engineering-portfolio/) · [Résumé (PDF)](https://formsby-systems.github.io/engineering-portfolio/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/dylan-becchetti-637535278) · dylanbecc123@gmail.com

## Start here (five minutes)

1. **See it run:** [`agent-platform-release-gate`](https://github.com/formsby-systems/agent-platform-release-gate): the test gate that blocks a release on any *new* failure against a tracked baseline, plus one real block-to-approval cycle.
2. **Read how I test an idea:** [`skillmend`](https://github.com/formsby-systems/skillmend): an agent-skill that turns a project result into a tested procedure. Its own trial found the simple map matched the fancier graph with less effort, and the README says so.
3. **Read the case studies:** each project below has a write-up with diagrams, numbers and what went wrong.

## Projects

Most of my code is private, so each project has a public case study and, where it is safe, a small runnable slice.

| Project | What it does | Where it stands | Public |
|---|---|---|---|
| **Agent Platform** (private) | Runs AI coding agents like a disciplined team: roles, spend caps, approval gates | Each push requires an isolated test run with no new failures against a tracked baseline and approval of the exact commit by a separate AI reviewer. As of Dec 9, 16 pushes passed both. The AI reviewer recorded about 87 block verdicts and 17 approvals in that snapshot. | [slice](https://github.com/formsby-systems/agent-platform-release-gate) · [case study](https://formsby-systems.github.io/engineering-portfolio/agent-platform.html) |
| **Midas** (private) | Tests futures ideas in historical simulation before any money is risked | Simulations only; one research view tracked 1,103 configurations, no robust clusters | [case study](https://formsby-systems.github.io/engineering-portfolio/midas.html) |
| **Operalith** | A workspace where a customer request, its project, tasks and supplies stay linked | Fictional public demo; solo-pilot intake prepared; no revenue yet | [retry example, 7 tests](https://github.com/formsby-systems/operalith-retry-example) · [case study](https://formsby-systems.github.io/engineering-portfolio/operalith.html) |
| **Formsby** | Describe a home, car or item once; it keeps checking and alerts on new matches and price drops | Free first check public; paid watch built, checkout off | [watch rules, 7 tests](https://github.com/formsby-systems/formsby-watch-rules) · [case study](https://formsby-systems.github.io/engineering-portfolio/formsby.html) |
| **Cardinal Glass** | Production tracker and weekly defect scorecard from three summer internships | Used at end-of-shift debriefs during the internship | [case study](https://formsby-systems.github.io/engineering-portfolio/cardinal.html) |
| **Kinetic Wilbur** | Full-scale OpenSCAD models for an 80-inch hanging planetary gear sculpture (Lehigh capstone team) | CAD done by October; fabrication waited on a new CNC machine and shop access | [case study](https://formsby-systems.github.io/engineering-portfolio/wilbur.html) |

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
| [`operalith-retry-example`](https://github.com/formsby-systems/operalith-retry-example) | Retried saves and stale edits in a small workspace app, 7 tests. MIT. | Excerpt run in a test harness, not a deployed system |
| [`formsby-watch-rules`](https://github.com/formsby-systems/formsby-watch-rules) | Alert rules and spending limits for a watcher, dependency-free, 7 tests. MIT. | Extract; no network code |
| [`hive-workflow`](https://github.com/formsby-systems/hive-workflow) | Read-only workboard that shows assignments, partial work and open uncertainty. Python standard library, 45 tests. MIT. | Synthetic examples only |
| [`skillmend`](https://github.com/formsby-systems/skillmend) | Agent skill: turn a project result into a tested, reversible procedure. MIT. | Experimental alpha; trial results and negative findings included |

## A note on the code

These are extracts from private work, published December 2026, so the commit history here is short. AI tools wrote most of the code in these repositories. I set the goals, rules and tests, reviewed the results, and made the design calls. Each repo says plainly what it shows and what it leaves out.
