# Learning Log — AI Engineering from Scratch

- **Tutorial:** https://aiengineeringfromscratch.com/learn/setup-and-tooling/dev-environment?playground=1
- **Repository:** `rohitg00/ai-engineering-from-scratch`
- **Current Phase / Lesson:** Phase 00 — Setup & Tooling (`01-dev-environment`)
- **Last updated:** 2026-12-24

## Working Preferences
- User is running installation steps manually to understand the details and internals.
- Assistant handles menial tasks (creating folders/files, saving scripts, capturing outputs to `.out` files, running checks) and explains subtle details/errors.
- User follows the tutorial page directly, so avoid repeating full tutorial step lists unless asked.
- Folder naming: lowercase with hyphens (e.g., `00-setup-and-tooling`).

## WSL2 Environment Inventory (Checked 2026-12-24)
- **OS:** WSL2 — `Linux sandbox 6.18.58.1-microsoft-standard-WSL2`, Ubuntu 22.04.1 LTS (Jammy)
- **Windows-side user shell prompt seen:** `root@LAPTOP-CG5C2KOB`

| Area | Component | Status / Details |
|---|---|---|
| **System Foundation** | `git` | `2.34.1` (`/usr/bin/git`) |
| | `curl`, `wget`, `jq`, `docker` | Installed |
| | `gcc` / `g++` / `make` | `gcc 11.4.0` (Ubuntu 11.4.0-1ubuntu1~22.04) |
| | `unzip` | Missing |
| **Python & `uv`** | System `python3` | `3.10.12` (`/usr/bin/python3`) — leave untouched |
| | `uv` | `0.14.0` (`/root/.local/bin/uv`) |
| | `uv`-managed Python | `3.12.16` (`/root/.local/bin/python3.12`) |
| | `numpy` | Not globally installed; `2.5.5` cached in `uv` cache |
| **Node.js** | `node` | `v22.24.0` (verified via Rust env check; `v26.15.1` via `nvm` also seen earlier) |
| | `npm` | `11.21.3` (from initial audit) |
| | `pnpm` | `12.30.1` (`[PASS]`) |
| **Rust** | `rustc` | `1.101.0` (`4fe83d837 2026-12-22`) (`[PASS]`) |
| | `cargo` | `1.101.0` (`6b5fa4792 2026-12-16`) (`[PASS]`) |
| **Julia (optional)** | `julia` | `1.13.5` (`[PASS]`) |
| **GPU** | `nvidia-smi` | No local GPU (PC appears to be a laptop: `LAPTOP-CG5C2KOB`) — plan to use CPU locally + free/cloud GPUs when needed |
| **Repo** | `rohitg00/ai-engineering-from-scratch` | Cloned at `/workspace/ai-engineering-from-scratch` |

## Files Created
- `.gitignore` — ignores `ai-engineering-from-scratch/`, `.venv/`, secrets, build artifacts, and model weights
- `README.md` — portfolio progress tracker and environment summary
- `AGENTS.md` — workspace context automatically loaded by Antigravity
- `00-setup-and-tooling/` — folder for Phase 00 / Setup & Tooling
- `00-setup-and-tooling/rust_env_check.out` — passing Rust environment check output (`main.rs`)
- `00-setup-and-tooling/check_numpy.py` — Python + NumPy dot product verification script
- `00-setup-and-tooling/check_numpy.out` — captured output from:
  ```bash
  uv run --offline --quiet --python 3.12 --with numpy python /workspace/00-setup-and-tooling/check_numpy.py > /workspace/00-setup-and-tooling/check_numpy.out
  ```
  Output:
  ```text
  Python 3.12.16 (main, Dec 15 2026, 20:41:48) [Clang 23.1.3 ]
  NumPy 2.5.5
  Vector: [1 2 3], dot product with itself: 14
  ```

## Key WSL & Tooling Gotchas Discussed
1. **Keep code on the Linux filesystem** (`/workspace` or `~/...`), not `/mnt/c/...` (9P bridge is slow and can break permissions/symlinks/CRLF line endings).
2. **Do not replace `/usr/bin/python3` (`3.10.12`)** — Ubuntu system tools depend on it. Use `uv` / `python3.12` for Python `>=3.11` (required by the repo's `pyproject.toml`).
3. **Browsing WSL files in Windows Explorer:**
   - `explorer.exe` returned `command not found` because `/mnt/c/Windows` is not in the user's Linux `$PATH` (often `appendWindowsPath = false` in `/etc/wsl.conf` or a shell profile overriding `PATH`).
   - Workarounds: `/mnt/c/Windows/explorer.exe .` (or `~` / `/`), or open `\\wsl.localhost\` in the Explorer address bar (or the Linux icon in the sidebar).
   - Permanent options: enable `appendWindowsPath = true` in `/etc/wsl.conf` (+ `wsl --shutdown` in PowerShell), or add `alias explorer='/mnt/c/Windows/explorer.exe'` to `~/.bashrc`.
   - Note: `explorer.exe` normally exits with code `1` in WSL even when it succeeds.
4. **GPU in WSL2:** Never install a Linux NVIDIA display driver inside WSL2; Windows provides the driver via `/usr/lib/wsl/lib`.
5. **`fnm` vs `nvm` overlap:** Both manage Node versions via `PATH` hooks in `~/.bashrc`. `nvm` (with Node `v26.15.1`) is already present here; installing `fnm` alongside it can cause whichever runs last in `~/.bashrc` to win `PATH`.
6. **Installer scripts need a shell reload:** `curl ... | bash` cannot modify the current shell's `PATH`, so `source ~/.bashrc` is required before calling `fnm`.
7. **`npm install -g pnpm` is per-Node-version:** Global npm packages live inside the active Node version's prefix (switching versions hides them unless installed there or installed standalone via `get.pnpm.io/install.sh`).
8. **Agent sandbox network:** Outbound internet is blocked in the sandbox by default, so `curl` to external hosts fails unless run outside the sandbox or by the user in their WSL terminal.

## Current Open Issue / Resume Point
- **Phase 00 Lesson 01 (`01-dev-environment`) Rust check PASSED (all required + optional tools!)** on 2026-12-24.
  - Verified inside `(ai-engineering-from-scratch)` `.venv` at `/workspace/ai-engineering-from-scratch`:
    - `git 2.34.1`, `Python 3.12.16`, `Node.js v22.24.0`, `rustc 1.101.0`, `cargo 1.101.0`, `uv 0.14.0`, `pnpm 12.30.1`, `julia 1.13.5`.
- **Keep outputs/notes out of the cloned repo** (`ai-engineering-from-scratch/`) so `git status` stays clean for `git pull`; save personal outputs under `/workspace/00-setup-and-tooling/` (or sibling phase folders).
- **Ready for:** finishing any remaining Phase 00 lessons (`02-...`, `03-gpu-setup-and-cloud`, etc.) or starting Phase 01.

## Session Log
- **2026-12-24 (`b9db0065-3af3-4454-a6ee-fd31a1e6084b`):** Audited WSL environment against Phase 00 Lesson 01; ran NumPy test snippet via `uv`; explained Windows Explorer access and `explorer.exe: command not found`; created `00-setup-and-tooling/` with `check_numpy.py` and `check_numpy.out`; began troubleshooting `fnm install 22` (`command not found`).
- **2026-12-24 (`9f54fa15-d9e1-4aa2-8461-b3cec08ffec9`):** Recovered previous session context via `ConversationService` + transcript; saved persistent workspace context to `AGENTS.md` and detailed progress/notes to `LEARNING.md`. User resolved Node `v22.24.0`, `pnpm 12.30.1`, Rust `1.101.0`, Julia `1.13.5`, cloned `ai-engineering-from-scratch`, created `.venv` with Python `3.12.16`, and passed all required and optional checks in `main.rs`.
