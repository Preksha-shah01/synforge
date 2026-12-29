# System overview

**Proposed for review.** A single local user owns projects. Each request to build a project starts a distinct run. Four roles may share one model. A deterministic controller owns the next step, permissions and stopping conditions.

## Components and data flow

```mermaid
flowchart LR
    UI[React workspace] -->|REST commands| API[Loopback FastAPI]
    API -->|SSE events| UI
    API --> S[Project and run services]
    S --> DB[(SQLite)]
    S --> G[LangGraph controller]
    G -->|validated state and events| DB
    G -->|role and scoped context| P[Provider adapter]
    P --> O[Local Ollama]
    G -->|versioned patches| A[Private artifact store]
    G -->|approved snapshot| B[Execution broker]
    B -->|isolated job| W[Disposable worker]
    W -->|bounded results| B
    B -->|test report| G
```

1. The browser posts a project and prompt to /api/v1/projects, then starts a run at /api/v1/projects/{id}/runs. Return the run ID immediately. A local task processes one run at a time outside the HTTP request. On restart reconcile interrupted tasks against durable state.
2. Each role receives only its task, relevant artifacts, remaining budget and contract. Validate [structured model output](https://docs.ollama.com/capabilities/structured-outputs) again with Pydantic. Reject extra tool requests, invalid paths and malformed payloads. A valid JSON response can still be incorrect.
3. Store transitions and ordered events together. The UI reads GET /api/v1/runs/{id} and subscribes to its /events stream. Reconnect from the last event sequence, deduplicate and refresh the snapshot if history is incomplete. Never expose private reasoning or raw secrets.
4. Review the exact plan revision. POST /approve records the decision and digest. Edits invalidate prior approval. POST /pause, /resume and /cancel operate on the run. Reject stale transitions with HTTP 409. Use a stable error code, safe message and request ID.
5. Export only reviewed, allowlisted files from one snapshot. Keep platform logs, hidden evaluation cases, credentials and intermediate revisions out of the archive. Include a report identifying unverified or failing work.

## Agent interaction

```mermaid
flowchart TD
    U[Prompt] --> P[Planner]
    P --> H{User approves revision?}
    H -->|Revise| P
    H -->|Reject| C[Cancelled]
    H -->|Approve| D[Developer]
    D --> T[Tester]
    T --> S{Verified isolation available?}
    S -->|No| X[Partial and unverified]
    S -->|Yes| E[Run tests on snapshot]
    E --> R[Reviewer]
    R --> Q{Independent checks and review pass?}
    Q -->|Yes| F[Report and export]
    Q -->|No| L{Repair budget left?}
    L -->|Yes| D
    L -->|No| Z[Failed with findings]
```

| Role | Input | Output and authority |
| --- | --- | --- |
| Planner | Prompt and clarification answers | Requirements, ambiguities, acceptance criteria, dependencies and module plan. Cannot approve. |
| Developer | Approved plan, owned files and relevant findings | Proposed source patch against a base digest, usage notes and targeted repairs. Cannot edit tests. |
| Tester | Approved criteria and public interface | Proposed public tests linked to criteria. Flag vacuous assertions. Freeze tests before repair and retain all versions. |
| Reviewer | Plan, diff, test evidence | Findings with severity, location, reason and correction. No write access. |

The platform also runs independent, sealed cases maintained by a human or benchmark curator. Never expose those files to model tools. For novel tasks without trusted cases, request human verification and label missing evidence. A reviewer cannot override failed, missing or skipped checks. Require all mandatory tests, coverage of each criterion, no open critical/high findings and an exportable snapshot for completion.

For example, a converter may multiply miles by the wrong factor. The Tester checks zero and known values. A sealed case checks a fractional distance. The Developer receives a bounded failure summary, proposes a patch and reruns the same suite. Each report remains linked to its code digest. Three repairs permit at most four evaluations of the original task under the default budget.

## State and failure semantics

- Run states are pending, planning, awaiting approval, running, testing, reviewing, debugging, paused, completed, partially completed, failed and cancelled. Pause at a safe boundary. Cancel outstanding work, terminate isolated jobs, reject late results and preserve the timeline.
- Use the run ID as the [LangGraph checkpoint thread](https://docs.langchain.com/oss/python/langgraph/interrupts). An interrupt saves the place where approval is needed. Code before an interrupt may replay. Key effects by run, step, attempt and input digest. Reuse recorded results, reconcile ambiguous ones and never silently repeat an external action.
- Start with guided approval of the plan and material file changes. Before dispatch check model availability, elapsed time, token and attempt limits. Allow one bounded schema retry as a proposal, separate from repair attempts. Stop on persistent provider errors, budget exhaustion or invalid responses. Preserve useful partial outputs with reasons.
- Phase 3 ends at proposed files, tests and static review. No green test status until Phase 4 produces genuine evidence. Later autonomy levels may reduce ordinary prompts within approved limits. External and destructive actions always need explicit permission.

## Relational model

```mermaid
erDiagram
    PROJECT ||--o{ RUN : has
    RUN ||--o{ EVENT : records
    RUN ||--o{ APPROVAL : requests
    RUN ||--o{ STEP : attempts
    RUN ||--o{ CHECKPOINT : saves
    STEP ||--o{ ARTIFACT : proposes
    STEP ||--o{ USAGE : consumes
    ARTIFACT ||--o{ TEST_REPORT : evaluates
    ARTIFACT ||--o{ FINDING : receives
```

Logical design, introduced only as needed. Use UUID primary keys, non-null parent foreign keys as drawn, UTC creation timestamps and explicit update times for mutable records. CHECKPOINT denotes the graph persistence layer. Keep graph state small by referencing immutable artifacts.

- PROJECT stores name and prompt revisions. RUN captures input revision, configuration, status, budgets and end reason. Index project ID with creation time and status with update time.
- EVENT has a unique (run ID, sequence). APPROVAL binds a decision to a revision digest and timestamp. STEP has unique (run ID, node, attempt, input digest). Enforce nonnegative counters and valid statuses.
- ARTIFACT stores a manifest, content digest, owner and base revision. Atomically validate ownership and base before accepting changes. TEST_REPORT and FINDING refer to the exact snapshot. USAGE records model digest, latency, token counts and cost provenance. Unknown values stay null.
- Alembic migrations are reviewed and tested on a copy before upgrades. Retain project history locally until explicit deletion. Purge disposable job files immediately and cap diagnostic output. Deletion must cover blobs, checkpoints and derived indexes. Keep research exports separate and opt-in.

## Execution gate

Generated source, tests, uploads and instructions are hostile inputs. Default execution to disabled. Prefer a disposable, separately isolated Linux VM boundary with a restricted non-root container inside it. A container alone is insufficient. The API never accepts arbitrary shell commands. Only the trusted broker may select a pinned image and fixed command.

Require deny-by-default network, no host shares or sockets, no credentials, read-only inputs and root filesystem, a quota-limited scratch area, dropped capabilities, process filtering and CPU, memory, process, wall-time and output limits. Refuse absolute paths, traversal, links, device names and case collisions. No runtime package installs. Keep sealed assertions outside the guest and compare bounded outputs externally where possible.

Before enabling, use controlled fixtures to verify isolation from host canaries, other projects, secrets and network, limit enforcement, cancellation, cleanup after crashes and rejection of forged reports. Recheck after runtime changes. If checks fail, disable the runner, explain the reason and retain reviewable artifacts. See [Docker security considerations](https://docs.docker.com/engine/security/).

## Proposed layout

Create directories with their first real implementation.

```text
frontend/src/       pages, features, shared components, API client, styles
frontend/tests/     UI and browser scenarios
backend/app/        main, core, api, schemas, services, models, database
                    providers, agents, orchestration, execution, evaluation
backend/migrations/ reviewed schema revisions
backend/tests/      trusted platform tests
workers/execution/  isolated job entry point and protocol
infrastructure/     reviewed runtime profiles and image definitions
research/           benchmarks, experiments and analysis
docs/               architecture, decisions, development, later API and research
scripts/            reproducible developer commands as needed
.github/workflows/  automated checks when targets exist
```
