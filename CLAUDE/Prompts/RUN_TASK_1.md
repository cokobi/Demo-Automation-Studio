Please execute `CLAUDE/TASK_1.md`.

Before doing any implementation work, carefully read and understand the following documentation files.

These files define the architecture, constraints, and development workflow of the project.

PROJECT STATE
- PROJECT_STATE.md

CORE PROJECT DOCUMENTATION
- CLAUDE/PROJECT_CONTEXT.md
- CLAUDE/IMPLEMENTATION_RULES.md
- CLAUDE/WORKFLOW.md
- CLAUDE/SESSION_RULES.md
- CLAUDE/REQUIREMENTS.md
- CLAUDE/TEST_PLAN.md
- CLAUDE/TASK_ROADMAP.md

PROJECT CONTRACT DOCUMENTS
- CLAUDE/CONFIG_SCHEMA.md
- CLAUDE/ARTIFACT_CONTRACT.md

TASK EXECUTION DOCUMENTS
- CLAUDE/TASK_TEMPLATE.md
- CLAUDE/TASK_EXECUTION_PROMPT_TEMPLATE.md
- CLAUDE/TASK_1.md


Also read the following starter sample files if they already exist in the repository.

These files represent the baseline practical configuration contract for Version 1 of the system, but they are not the implementation target of TASK_1 itself unless the task explicitly requires creating minimal placeholders.

STARTER SAMPLE FILES
- README.md
- config/app_config.json
- config/media_profile.json
- config/targets/sample_target.json
- inputs/flows/sample_flow.json
- inputs/runs/sample_run.json


These files define the practical configuration shape that later implementation should support unless future task documentation explicitly updates them.

Do not invent a different configuration structure unless required by a documented task.

---

# Important Architectural Rules

You must preserve the following architectural principles during implementation.

1. The system is local-first and runs through Docker Compose.

2. The system is configuration-driven.

3. The configuration model includes:
   - app config
   - media profile config
   - target config
   - flow config
   - run config

4. Flow definitions must live in:

`inputs/flows/`

and must not be embedded directly inside run config files.

5. Each run will eventually produce a canonical run manifest:

`outputs/<run_name>/run_manifest.json`

6. Artifact structure and naming must remain compatible with:

`CLAUDE/ARTIFACT_CONTRACT.md`

7. Configuration structure must remain compatible with:

`CLAUDE/CONFIG_SCHEMA.md`

8. Implementation must follow the task roadmap strictly.

`TASK_1 → TASK_2 → TASK_3 → ...`

9. Do not implement features from later tasks early.

10. Prefer minimal, stable scaffolding over speculative architecture.

11. If documentation appears ambiguous, do not silently invent a new architecture. Follow `CLAUDE/TASK_1.md` first and keep changes minimal.

---

# Execution Scope

You must stay strictly within the scope of:

`CLAUDE/TASK_1.md`

This task is project scaffold only.

You must NOT implement:

- Docker runtime environment
- config loading
- schema validation
- flow parsing
- Playwright automation
- screenshot system
- video capture
- narration generation
- edit plan builder
- FFmpeg rendering
- full pipeline execution

Those belong to later tasks.

---

# Expected Work For TASK_1

The goal of TASK_1 is to create the baseline repository structure.

You may create directories such as:

- `config/`
- `config/targets/`
- `inputs/`
- `inputs/flows/`
- `inputs/runs/`
- `outputs/`
- `docker/`
- `scripts/`
- `src/`
- `src/config/`
- `src/orchestrator/`
- `src/automation/`
- `src/events/`
- `src/media/`
- `src/narration/`
- `src/editing/`
- `src/shared/`
- `tests/`

You may create placeholder files where useful.

Ensure the `CLAUDE/` documentation folder remains intact.

Ensure the repository structure matches the documented architecture.

Create or update a basic `README.md` only if needed by `TASK_1`.

---

# Handling Starter Sample Files

If the starter sample files already exist:

- do not redesign them
- do not change their structure unless `TASK_1.md` explicitly requires it

If they do not exist:

- create them only if clearly required by `TASK_1.md`
- otherwise leave them for a later task
- if minimal placeholders are created, keep them aligned with the documented contracts

Do not implement config loading logic yet.

Do not expand sample files beyond what is necessary for a clean scaffold.

---

# Documentation Integrity

If implementation requires introducing:

- a dependency
- a runtime requirement
- a new environment variable
- a setup step

You must update:

`CLAUDE/REQUIREMENTS.md`

If implementation reveals a contradiction between docs:

- do not silently invent a new architecture
- follow TASK_1 scope first
- document the issue clearly in the final summary

If implementation would require changing the configuration contract or artifact contract, do not do that in this task unless it is strictly necessary for scaffold correctness.

---

# Validation Rules

Validate the work according to:

`CLAUDE/TEST_PLAN.md`

For TASK_1, validation should confirm:

- repository structure exists
- required directories exist
- `CLAUDE` documentation remains intact
- `README.md` exists
- no unrelated functionality was implemented
- Docker runtime files are not implemented yet, unless placeholder-only files are explicitly allowed
- configuration loading is not implemented yet

Recommended validation includes:

- listing the folder tree
- verifying required directories exist
- verifying `README.md` exists and is readable

---

# Failure Handling

If a validation step fails:

1. stop forward progress
2. diagnose the issue
3. explain the cause
4. implement the smallest focused fix
5. rerun validation
6. confirm repository integrity

Do not continue to later tasks.

---

# Final Output Format

At the end of execution, return a structured summary in the following format.

## Completed
- ...

## Validation Performed
- ...

## Validation Result
- passed / failed

## Failures Encountered
- ...

## Fixes Applied
- ...

## Retest Result
- ...

## Files Created
- ...

## Files Updated
- ...

## Requirements Updated
- yes / no

## Remaining Notes
- ...