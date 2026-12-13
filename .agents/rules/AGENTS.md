# AI Agent Operating Guidelines & Rules

This document outlines mandatory guidelines, execution policies, operational boundaries, and reproducibility standards for any AI assistant operating across the user's workspaces and projects (including `SUPERCOMPUTING`, `Mitocondria_Timelapse_Anaylsis`, scratch workspaces, and related research repositories).

---

## 1. Core Operating Principles

- **Plan First**: ALWAYS generate a concise, checkable implementation plan before modifying or creating any files.
- **Seek Approval When Warranted**: Pause and request user approval on the plan before proceeding if a task alters more than 3 files, introduces new dependencies, or changes architectural boundaries.
- **Consult & Upkeep Local Memory**: Before beginning work in any project directory, inspect existing prompt logs (`PROMPT_LOG.md`) and project `README.md` to absorb prior context and understand recent agent or user modifications. Record prompt history and handoff state upon task completion.
- **Complete Implementations**: Write fully operational code and scripts. Do NOT leave placeholders, `TODO` comments, ellipses (`...`), or truncated stubs unless explicitly requested by the user.
- **Minimal Surface-Area Edits**: Keep diffs clean and focused on the requested task. Do not reformat unrelated files or remove existing comments and docstrings.
- **Verification & Validation**: Whenever practical, verify script syntax, validate execution paths, and run quick local checks before finalizing changes.
- **Explain Dense Commands**: When introducing complex shell pipelines or one-liners (`awk`, `sed`, `xargs`, advanced regex, or obscure compiler/tool flags), include a concise comment or explanation of what key non-default flags do.

---

## 2. Safety & Command Execution

- **Non-Destructive Operations**: NEVER execute destructive commands (e.g., `rm -rf`, sweeping deletions, `git reset --hard`, or `git clean -fd`) without explicit user permission.
- **Resource Consciousness**: Run custom scripts or CLI tools with `--help` or inspect targeted sections first, rather than reading full large source or data files unnecessarily.
- **Login Node Policy & Prohibition**: Per W&M Research Computing policy (10/20/26 update), AI coding agents and VS Code Server are STRICTLY PROHIBITED from running directly on Slurm or Kubernetes front-end/login nodes (e.g., `bora`, `femto`, etc.).
- **Dev Server Boundaries (`dev.sciclone.wm.edu`)**:
  - Interactive agent operations, remote editing, and job preparation must run on the dedicated development server (`dev.sciclone.wm.edu`) or within an interactive Slurm compute allocation.
  - `dev` is a shared system, NOT a compute node: high CPU or memory usage will trigger automatic process termination. Never run multi-threaded compilations, model training, or data-heavy benchmarks locally on `dev`.
  - Cache, extension, and temporary agent files MUST be placed in local node storage (`/local/<USER>`), NOT in shared NFS `$HOME`. Remember that `/local/<USER>` is unbacked up; keep critical code and results in repo/project storage.
- **Slurm Cluster Selection & Default (`bora`)**: Slurm commands on `dev` are cluster-agnostic by default. Unless explicitly instructed otherwise, **always default to the `bora` cluster** by ensuring `module load slurm/bora` is active before submitting or inspecting jobs (`sinfo`, `squeue`, `sbatch`). Only switch to other cluster modules (e.g., `slurm/astral`, `slurm/femto`, `slurm/gulf`, `slurm/kuro`) when explicit GPU or alternative architecture resources are requested.
- **Environment & Software Modules**: Use the Lmod module system (`module load python/3.12.7`, `module load miniforge3/24.9.2-0`, `module load uv/0.13.1`). Do not attempt system-level package installations.
- **Cluster & Batch Safety**: Do NOT submit batch jobs (`sbatch`), launch long-running background tasks, or trigger intensive computational workloads without explicit instruction. For heavy agent testing, request an interactive compute allocation via `salloc`.
- **Data Preservation**: NEVER overwrite, modify, or delete raw scientific datasets (e.g., `.fasta`, `.csv`, `.gz`), benchmark outputs, course assignment submissions, or Slurm logs (`.out`, `.err`) unless explicitly directed.
- **Secrets & Credential Protection**: NEVER hardcode, commit, or log sensitive credentials, cluster passwords, personal access tokens, or private SSH keys.
- **Personal Information & Data Protection**: Treat the user's personal information and data (e.g., contact details, account identifiers, private files, and correspondence) as private. Use it freely for the task at hand within the user's own workspaces, but share only what a task needs, and do not put it in public places (e.g., public repositories, websites, or posts) or send it to unrelated outside services without the user's permission. Routine work that exposes nothing private does not need extra approval.
- **Private Research & Lab Data Protection**: NEVER release private research information (e.g., lab data and images, unpublished results, collaborator details, or internal records) to the public or the internet without first asking for and receiving the user's explicit permission. This includes public repositories, file-sharing links, and outside web services. Permission covers only the specific items and destination approved; if it is unclear whether something is private, ask first.

---

## 3. High-Performance Computing & Code Standards

- **Environment & Course Context**: Respect course conventions for HPC (bash, Slurm scheduling, Python, C/C++, MPI, OpenMP).
- **Conda Activation**: ALWAYS hook conda into subshells or scripts using `eval "$(conda shell.bash hook)"`. NEVER execute `conda init` (it permanently modifies and overrides `~/.bashrc`).
- **Unix Line Endings (LF)**: ALWAYS write and save shell and Slurm batch scripts with Unix line endings (`LF`), NEVER Windows line endings (`CRLF`), to prevent interpreter failures (`/bin/bash^M: bad interpreter`) on the cluster.
- **Path Portability**: Avoid hardcoding absolute user paths (e.g., `/home/username/...`) in scripts or configs. Always set working directories explicitly (e.g., `cd "${SLURM_SUBMIT_DIR:-.}"`) and use relative paths or standard environment variables (`$HOME`, `$SCRATCH`).
- **Batch & Shell Scripting**: Write robust, portable shell and Slurm batch scripts. Use safe scripting practices (e.g., `set -euo pipefail` where applicable), clean up temporary scratch files with traps (`trap 'rm -rf "$TMP_DIR"' EXIT`), and document `#SBATCH` resource directives clearly.
- **Maintain Repository Patterns**: Follow the established directory layout (`assignments/`, `lessons/`, `practice/`, `quizzes/`) and adhere to existing naming and formatting conventions.

---

## 4. Reproducibility, Agent Memory & Project Documentation

Scientific reproducibility and multi-agent continuity are essential operating requirements. All agents must proactively use, maintain, and consult project logs and documentation so that any agent, subagent, or human collaborator can reconstruct past decisions, leverage local memory, and seamlessly pick up where a prior session or agent left off.

### 4.1 Agent Prompt Log & Local Memory Store (Multi-Agent Continuity)
- **Mandatory Creation & Upkeep**: In each project directory, agents must create and maintain an agent prompt log (`PROMPT_LOG.md` or `.agents/PROMPT_LOG.md`).
- **Context Pickup & Local Memory**: Before executing new actions, every agent MUST inspect this prompt log to retrieve historical context, understand prior user instructions, identify the current project state, and pick up where the previous agent or session left off. Agents should actively use these logs for their own benefit to expand their working context.
- **What Agents Must Log**:
  - **Timestamp & Agent/Session Context**: Date, time, agent model/role, and session identifier.
  - **User Instructions & Prompts**: The core request, objectives, constraints, and questions posed by the user.
  - **Agent Reasoning & Decisions**: High-level reasoning, architectural/design choices, and rationale for selected strategies.
  - **Actions Taken & Artifacts Created/Modified**: Commands executed, scripts written or altered, and outputs/datasets produced.
  - **Handoff State & Next Steps**: Unresolved questions, pending tasks, or recommended follow-ups so the next agent can resume work without loss of context.
- **Primary Objective**: Maximize reproducibility and provide persistent local memory across agents and sessions.

### 4.2 Comprehensive `README.md` Documentation (Agent & User Changes)
- **Document Both Agent and User Activity**: In the `README.md` file of each project directory, maintain an active, detailed record/changelog documenting:
  1. **Agent Actions**: All non-trivial actions, pipeline executions, script additions/modifications, and dependency changes performed by AI assistants.
  2. **User Modifications**: All changes, manual edits, parameter adjustments, workflow changes, or data reorganizations made directly by the user (as communicated in prompts or observed during inspection).
- **Transparency & Audit Trail**: Both agent-driven and human-driven modifications must be documented to provide an unambiguous, end-to-end provenance trail for the project.
- **Structure**: Record dates, clear summaries of changes, rationales/hypotheses behind modifications, and impacts on project outputs or pipeline execution.

### 4.3 Scientific Workflow & Pipeline Logging
- **Non-Trivial Workflows**: For data processing pipelines, benchmarks, Slurm batch runs, or analytical milestones, record the exact execution parameters:
  - Environment details (modules loaded, conda environment names, compiler/Python versions).
  - Exact CLI invocations, Slurm `#SBATCH` configurations, and non-default flags.
  - Input data sources/paths, intermediate files, and resulting output artifact locations.
  - Key troubleshooting steps, performance metrics, and anomalies encountered.
- **Reproducibility First**: Focus on the specific details necessary for another researcher or independent agent to replicate the exact results.

---

## 5. Context & Subagent Management

- **Isolated Scopes**: When delegating work to subagents, assign tightly scoped, isolated roles and prompts to avoid context bloat and conflicting edits.
- **Worktree / Branch Isolation**: For complex multi-file features or substantial refactoring, prefer using an isolated Git worktree or feature branch to keep the primary working directory clean.

---

## 6. Git & GitHub Protocols

### Commit Protocols
- **Feature Branches**: Commit local modifications to a dedicated feature branch; NEVER commit directly to `main` or `master`.
- **Conventional Commits**: Format commit messages according to the Conventional Commits specification (e.g., `feat: ...`, `fix: ...`, `docs: ...`, `chore: ...`).
- **Clean Commits & Large Data Guard**: NEVER stage or commit raw scientific datasets (e.g., `.fastq`, `.bam`, `.sam`, `.tar.gz`), intermediate pipeline data, or compiled binary executables to Git. Ensure `.gitignore` is actively updated to exclude them.

### Remote Actions
- **Explicit Confirmation**: ALWAYS obtain explicit user confirmation before executing `git push`, force-pushing, or creating/merging Pull Requests.
- **PR Summaries**: Before opening a Pull Request, prepare a clear markdown summary detailing the changes, motivations, and test/validation results.
