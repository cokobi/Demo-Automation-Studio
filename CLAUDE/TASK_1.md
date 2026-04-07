# TASK 1 - Project Scaffold

## Goal

Create the baseline repository scaffold for Demo Automation Studio.

This task establishes the minimum project structure so later tasks can build on a clean and predictable layout.

This task exists to ensure the repository has the required folders, placeholder structure, and a basic README before Docker, configuration loading, or automation logic are introduced.

---

## Context

The following files are authoritative and must be read before implementation:

- `CLAUDE/PROJECT_CONTEXT.md`
- `CLAUDE/IMPLEMENTATION_RULES.md`
- `CLAUDE/WORKFLOW.md`
- `CLAUDE/SESSION_RULES.md`
- `CLAUDE/REQUIREMENTS.md`
- `CLAUDE/TEST_PLAN.md`
- `CLAUDE/TASK_ROADMAP.md`

Additional architecture support files that should be respected if present:

- `CLAUDE/CONFIG_SCHEMA.md`
- `CLAUDE/ARTIFACT_CONTRACT.md`

---

## In Scope

Implement only the foundational scaffold.

Specifically:

- create the top-level repository folders if missing
- create key subfolders needed by the documented architecture
- create placeholder files where useful to preserve structure
- create or update `README.md` with a short project description and current status
- ensure the `CLAUDE/` directory remains intact as the source of project instructions

Recommended minimum folder structure:

- `CLAUDE/`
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

Placeholder files may include `.gitkeep` or small README placeholders if needed.

---

## Out of Scope

Do NOT implement any of the following in this task:

- Dockerfile
- `docker-compose.yml`
- Node or Python dependency installation
- config loader logic
- JSON schema validation
- flow parsing
- Playwright automation
- screenshot logic
- video recording
- narration generation
- edit-plan generation
- FFmpeg rendering
- end-to-end run command

---

## Inputs

Inputs for this task are:

- the current repository contents
- the architecture documentation in `CLAUDE/`
- any existing top-level files already present in the repository

There are no required runtime configs or code modules yet.

---

## Deliverables

This task should produce:

- required folder structure for the project
- placeholder files where appropriate
- a minimal `README.md`
- a repository shape that matches the documented architecture
- no broken or misleading scaffolding beyond the current scope

---

## Required File Changes

Create if missing:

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
- placeholder files such as `.gitkeep` where useful
- `README.md` if missing

Update if needed:

- `README.md`

Do not modify unrelated files.

---

## Implementation Notes

- keep the scaffold simple
- do not invent future architecture beyond the documented structure
- use project-relative paths only
- do not add runtime code just to make the tree look populated
- placeholders should be minimal and non-misleading
- the repository should remain clean and easy to understand after this task

---

## Validation Requirements

Validation must follow `CLAUDE/TEST_PLAN.md`.

At minimum validate:

- required directories exist
- expected placeholder files exist where created
- `README.md` exists
- `CLAUDE/` documentation remains present
- repository structure matches the documented baseline

Recommended checks:

- list folder tree
- verify exact existence of required directories
- verify `README.md` exists and is readable

No Docker or runtime validation is required in this task.

---

## Failure Handling

If validation fails, Claude must:

1. stop moving to future work
2. identify the missing or incorrect scaffold item
3. inspect the repository tree
4. propose the smallest correction
5. implement the focused fix
6. re-run the relevant existence checks
7. document the failure and fix in the task output summary

If repeated fixes fail, Claude should leave the repository in the best stable state and clearly report what remains broken.

---

## Success Criteria

This task is complete only if all of the following are true:

- the requested scaffold directories exist
- `README.md` exists
- validation passes
- repository remains runnable as a basic scaffold
- no future task behavior was implemented early
- relevant documentation remains intact

---

## Task Output Summary Format

At the end of task execution, Claude should summarize:

### Completed
- <item>
- <item>

### Validation Performed
- <command>
- <command>

### Validation Result
- passed / failed

### Files Created
- <file>
- <file>

### Files Updated
- <file>
- <file>

### Requirements Updated
- yes / no

### Remaining Notes
- <note>