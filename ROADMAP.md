# Development roadmap

Planning estimates for one developer, including tests, documentation and learning. These are hours of effort, not measured results or calendar commitments. Re-estimate after each milestone.

| Phase | Hours | Deliverable and exit check |
| --- | ---: | --- |
| 0 · Planning | Done | Environment inventoried, local Git initialized and proposal ready for review. |
| 1 · Foundation | 18–28 | React shell, theme tokens, FastAPI, configuration, safe logs, SQLite migration and tooling. UI reads real /api/v1/health and shows an actionable offline state when the API stops. Build, lint, types and tests pass. |
| 2 · Models | 14–24 | Configure a local model, list installed tags, validate structured responses and persist usage. Demonstrate offline, invalid output and timeout handling. |
| 3 · Four roles | 30–48 | Persist a run, approve a revision, generate code and tests and review diffs. Demonstrate cancellation, rejection and resume. Unexecuted artifacts remain unverified. |
| 4 · Isolation | 35–65 | Pass [execution checks](docs/architecture/system-overview.md), collect bounded real Pytest results and demonstrate repair success and exhaustion. Block release if isolation cannot be proven adequate. |
| 5 · Workspace | 28–45 | Project creation, event timeline, file explorer, editor, logs, findings, results, export and reopen. Pass the complete checklist below. |
| 6 · Advanced agents | 35–60 | Add architect, frontend, backend, database, debugging and documentation roles as needed. Exercise dependency ordering, parallel write conflicts and recovery. |
| 7 · Memory | 18–35 | Measure context relevance and token use against direct lookup. Adopt semantic retrieval only if it improves the measured outcome. |
| 8 · Full stack | 45–85 | Generate and integrate React, FastAPI and database projects. Verify isolated previews and multi-file tests. |
| 9 · Product | 45–90 | Authentication, versions, diff viewer, preferences, analytics, model comparison and authorized GitHub workflows. Test access boundaries and rollback. |
| 10 · Research | 35–70 | Run repeated controlled comparisons. Reproduce graphs and reports from versioned JSON and CSV exports. |
| 11 · Release | 40–80 | Pass security, accessibility, performance, CI and deployment reviews. Prepare documentation, screenshots and a demo. Review naming and licensing before any public launch. |

**MVP estimate** 125–210 hours for Phases 1–5, about 13–21 weeks at 10 hours per week. Phases 6–11 add roughly 218–420 hours. Hardware incompatibility, isolation research and academic writing could extend this. Investigate worker feasibility early without enabling execution.

**Cost target** ₹0 in incremental subscription or API fees for the local MVP on existing hardware. Electricity, bandwidth, disk, developer time and possible isolation hosting are excluded. Check runtime licensing and seek approval before any paid or external dependency.

## Functional MVP release checklist

- [ ] Open locally, configure a working model, create a project and submit a natural language requirement.
- [ ] Inspect structured criteria and tasks. Reject or revise a plan. Confirm generation waits for approval of the current version.
- [ ] Generate small standard-library Python CLI files and meaningful tests. Review source, differences, activity and findings.
- [ ] Run in verified isolation and show actual test output. Preserve independent tests and failed reports across repairs. Stop after three unsuccessful repairs by default.
- [ ] Download the reviewed version, restart Synforge, reopen the project and inspect previous runs and their exact results.
- [ ] Exercise disconnected models, malformed replies, interruption, cancellation and exhausted budgets. Confirm accurate terminal states and no unauthorized host access.

## Research track

Start capturing provenance in Phase 2. Pilot a calculator, expense tracker, converter, task manager and CSV utility across difficulty levels. Version prompts, tasks, hidden tests, model digests, settings, seeds where supported, runtime images and evaluation scripts. Freeze cases before trials.

Compare a single generalist, two roles, four roles and eventually the expanded team. Pair runs by task and model, randomize order and keep aggregate time, token and repair budgets comparable. Vary retry limits and local versus explicitly approved cloud providers in separate experiments. Record deviations and all failures.

Primary metric is the fraction of tasks passing every independent check within budget. Report first-pass and final success, per-case pass rate, completion, latency, tokens, interactions, repairs, coverage, static findings and human interventions. Separate measured billing from estimates. Repeat trials, publish sample sizes and uncertainty with paired differences, and avoid generalizing from the pilot. No experimental results exist yet.
