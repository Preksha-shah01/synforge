# 0001 · Local Python MVP

Proposed on 2026-12-29. Review before implementation.

| Decision | Alternative considered | Reason and trigger to revisit |
| --- | --- | --- |
| One FastAPI process with a local task loop and SQLite | Microservices, PostgreSQL and Redis | Easier to trace a run on a laptop. A restart interrupts work. Persist checkpoints and reconsider a durable queue or PostgreSQL when concurrent writers or multiple users appear. |
| REST commands and server-sent events | WebSockets | Progress flows mostly to the browser. REST handles approval and cancellation. Revisit for interactive terminals. |
| Four sequential LangGraph roles sharing one Ollama model | Concurrent model processes or an LLM supervisor | Fits a tighter memory budget and makes routing testable. Extra calls may cost time. Measure against a single role before expanding. |
| Existing x64 Python with pip and native ARM64 Node with npm | Replace Python globally or introduce more managers | Minimize setup changes. Test emulation overhead and binary compatibility. Trial a separate ARM64 environment only if needed. |
| Isolate execution behind a disabled broker | Run subprocesses locally or rely solely on Docker | Protect the host even if generated tests misbehave. This delays the functional MVP if no suitable isolation runtime is available. |
| Store versioned artifacts locally | Vector database and repository integration immediately | Exact revisions support replay and patch ownership. Measure retrieval misses before adding semantic search. |

A future move to a remote runner or model changes the privacy boundary and requires explicit approval. No external service is assumed.
