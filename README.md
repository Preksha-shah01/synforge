# Synforge
**Many minds. One codebase.**

An autonomous multi-agent framework for collaborative software engineering.

Synforge will turn a short description into a small Python project that a person can inspect, test and download. Its research question is whether dividing work across specialist roles improves correctness enough to justify the extra time and model calls.

**Phase 0 · Planning complete, awaiting review.** This repository contains the design and development plan. There is no runnable app, model integration or execution worker yet.

## First demonstration

Ask for a command-line unit converter. Review a plan covering supported units, rounding and invalid inputs. Approve a specific revision. Follow the Developer, Tester and Reviewer through the first attempt and any repairs. Inspect the files and actual results, download the project, then reopen its history.

A useful failure case is a converter that accepts negative distances against the approved specification. The original failing test must remain visible after a fix. An unavailable sandbox must leave the run visibly unverified.

## Start here

Returning after a break? Use the [session checklist](PROJECT_STATUS.md#resuming-work) to see what changed and pick up the next task.

1. Review the [machine inventory and PowerShell checks](docs/development/environment-setup.md). Phase 0 requires no package installation.
2. Follow a request through the [architecture, agent diagram and data model](docs/architecture/system-overview.md).
3. Review the [decisions and alternatives](docs/decisions/0001-local-mvp.md) and [roadmap with acceptance checks](ROADMAP.md).
4. See [current status](PROJECT_STATUS.md) before contributing. Follow [development instructions](AGENTS.md) and record changes in the [changelog](CHANGELOG.md).

## Proposed stack

React and strict TypeScript on Vite will call a local FastAPI service. SQLite will store project history. LangGraph will coordinate four roles using structured Ollama responses. A separate, independently validated execution environment is required for generated Python and Pytest.

The first release targets one local user and small, standard-library Python command-line programs. Paid providers, external publishing, repository imports and full-stack generation are outside the MVP. Check name and trademark conflicts before commercial launch.
