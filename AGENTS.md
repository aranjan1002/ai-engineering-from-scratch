# Workspace Context — AI Engineering from Scratch

This workspace is used to work through the **AI Engineering from Scratch** tutorial (`rohitg00/ai-engineering-from-scratch`):
- Current lesson: [Phase 00 / Setup & Tooling — Dev Environment](https://aiengineeringfromscratch.com/learn/setup-and-tooling/dev-environment?playground=1)

## How to Help (User Preferences)
- **User does installs & hands-on steps themselves** so they understand how everything works and the intricate details. Do **not** run installs or modify their setup unless explicitly asked.
- **Agent handles menial tasks** (creating folders/files, saving scripts, running verification snippets, writing `.out` files, inspecting errors) and explains the *why* and subtle gotchas.
- **Keep guidance targeted:** The user has the tutorial open—don't dump full step-by-step tutorial walkthroughs unless asked.
- **Naming convention:** Use lowercase, hyphenated folder names (e.g., `00-setup-and-tooling`) rather than spaces or `&`.

## Memory & Progress Tracking
- Detailed environment state, gotchas discussed, completed work, and the exact resume point are saved in [`LEARNING.md`](./LEARNING.md).
- Read `LEARNING.md` when the user asks to resume or asks what was done before.
- Update `LEARNING.md` when a step is completed, a new file is added, or a new issue/decision comes up.

## Environment Snapshot (WSL2 / Ubuntu 22.04.1 LTS)
- **System Python:** `3.10.12` (`/usr/bin/python3`) — **do not overwrite/re-symlink**.
- **Cloned repo & venv:** `/workspace/ai-engineering-from-scratch` with `.venv` (`(ai-engineering-from-scratch)`) using Python `3.12.16` via `uv` `0.14.0`.
- **Node:** `v22.24.0` (active in user's WSL shell), `pnpm` `12.30.1`. (Older `nvm` `v26.15.1` may still exist in `/root/.nvm`.)
- **Rust:** `rustc` `1.101.0`, `cargo` `1.101.0`.
- **Julia:** `1.13.5`.
- **Build/CLI tools present:** `git` `2.34.1`, `curl`, `wget`, `jq`, `docker`, `gcc` `11.4.0`, `g++`, `make`.
- **GPU:** No local NVIDIA GPU (`LAPTOP-CG5C2KOB`); use CPU-only PyTorch locally and free/cloud GPUs (Colab/Kaggle/RunPod/Modal) when needed.
- **Note:** Agent sandbox shell has no outbound network by default.
