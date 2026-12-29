# Local development on Windows

## Inspection on 2026-12-29

The workspace at `D:\Projects\Synforge` was empty and outside a Git repository. Local Git was initialized on main. No packages, models, WSL distributions or services were installed. Memory and disk are point-in-time measurements.

| Area | Observed | Consequence |
| --- | --- | --- |
| OS and processor | Windows 11 Home Single Language build 26300, ARM64, Snapdragon X X126100, 8 cores / 8 threads, Adreno X1-45 | Budget for CPU inference. No CUDA assumption or verified GPU/NPU acceleration. |
| Memory | 15.6 GiB visible, 4.22 GiB available | Close memory-heavy apps before inference and measure again. Avoid simultaneous model loads. |
| Free disk | C 34.9 GiB, D 257.6 GiB | Keep project outputs on D. Check C before model or VM downloads. |
| Developer tools | PowerShell 7.7.0, Git 2.51.0.windows.1, VS Code, WinGet, Corepack | npm and pip suffice. pnpm appeared in a bundled runtime only. No standalone uv, Poetry, Conda, Yarn, Bun, Chocolatey, Scoop, gh, Ruff or Pytest CLI detected on PATH. |
| Python | Launcher registered 3.13.7 x64, pip 25.2, SQLite 3.50.4 | Interpreter runs through x64 emulation. Use matching win-amd64 wheels and a fresh venv. Verify imports and tests before locking. |
| Web | Node 24.11.1 native arm64, npm 11.19.0 | Meets [Vite's Node requirement](https://vite.dev/guide/). Verify native packages with a fresh Windows install and build. |
| Ollama | ARM64 CLI and responding local server 0.40.26 | Inventory succeeds. Generation speed and memory use are unmeasured. See [Windows setup](https://docs.ollama.com/windows). |
| Persistence | No PostgreSQL CLI, server binary on PATH, matching service or standard install found | Start with Python's SQLite support. |
| Isolation | WSL 3.0.5.0, kernel 6.18.58.1, no distributions. No Docker CLI, service or usual Desktop installation detected. Podman absent from PATH. | No validated execution environment. |

Windows reported a present hypervisor but the processor firmware virtualization flag was false. Neither establishes that a worker can boot. [Docker's Windows requirements](https://docs.docker.com/desktop/setup/install/windows-install/) list the ARM WSL 2 backend as Early Access, WSL 2.1.5+ and 8 GB RAM. The ARM edition list omits Home. Version and RAM alone do not establish support. Recheck edition, build, virtualization and Linux ARM64 image support before Phase 4. Do not change firmware or editions for Phase 1.

## Repeat the checks in PowerShell

Run from a normal user shell. Some restricted shells hide launcher registrations or block CIM. These commands do not install anything.

```powershell
Set-Location D:\Projects\Synforge
git status --short --branch
git --version
[System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,TotalVisibleMemorySize,FreePhysicalMemory
Get-PSDrive -Name C,D | Select-Object Name,Free
py -0p
python -c "import sys,sysconfig,sqlite3; print(sys.version,sysconfig.get_platform(),sqlite3.sqlite_version)"
python -m pip --version
node -p "process.version + ' ' + process.arch"
npm.cmd --version
wsl --version
wsl --list --verbose
Get-Command docker,psql,ollama -ErrorAction SilentlyContinue
Invoke-RestMethod http://127.0.0.1:11434/api/tags | Select-Object -ExpandProperty models | Select-Object name,size
```

If Python points to a Store alias, check the launcher in a normal terminal. If npm.ps1 is blocked use npm.cmd. If the loopback call fails, report Ollama unavailable and check the local app before retrying. Never switch to a cloud endpoint automatically.

## Local model trial for Phase 2

- Already installed, `qwen3:8b` (ID 500a1f067a9f, 5.2 GB on disk) is the first no-download candidate once memory is available. The other local models, `bge-m3:latest`, `qwen3-embedding:0.6b` and `nomic-embed-text:latest`, produce embeddings and are reserved for later retrieval experiments.
- If constrained, trial [qwen2.5-coder:3b](https://ollama.com/library/qwen2.5-coder:3b) (1.9 GB) for code or [qwen3:4b](https://ollama.com/library/qwen3:4b) (2.5 GB) for mixed tasks. Neither was downloaded. Check licenses before redistribution. File size excludes runtime buffers and context memory.
- Start with one request at a time and 4,096 context tokens. Compare a fixed converter plan and code prompt over three warm trials plus a separate cold start. Record digest, peak memory, time to first token where observable, tokens/s, total latency and valid schema count. Stop on sustained paging or timeouts. Compare correctness later with independent isolated tests.

## Dependency sequence

Nothing needs installing for this review. After approval create a local environment with `python -m venv .venv` and inspect it with `& .\.venv\Scripts\python.exe -m pip --version`. Do not reuse another project's environment.

| When | Proposed additions after compatibility checks |
| --- | --- |
| Phase 1 | FastAPI, Uvicorn, Pydantic, SQLAlchemy, Alembic, Pytest, HTTPX, Ruff and mypy. React, React DOM, TypeScript, Vite with React plugin, Tailwind, ESLint, Vitest, jsdom and React Testing Library. Add relevant types and plugins with the first tests. |
| Phases 2–3 | Reuse HTTPX for local Ollama, then LangGraph and SQLite checkpoint support. |
| Phases 4–5 | Verified isolation runtime and pinned Linux ARM64 Python/Pytest image. Add Playwright, Monaco, React Flow and query/routing libraries as the workspace requires. |
| Later | PostgreSQL driver when concurrent writes justify migration. Redis, Qdrant, tracing services and charts only with a measured need. |

For Phase 1 verify package metadata, native binaries and official setup instructions, resolve exact versions in lockfiles and repeat install in clean environments. Confirm migrations, tests, type checks and production build. Replace this plan with tested launch commands as code lands.
