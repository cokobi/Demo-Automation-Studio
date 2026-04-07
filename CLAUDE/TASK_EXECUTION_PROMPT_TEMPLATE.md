# Task Execution Prompt Template

Use this template when asking Claude to execute a task.

Copy this prompt and replace the placeholders.

---

Please execute `CLAUDE/TASK_<N>.md`.

Before doing any implementation work, read these files:

- PROJECT_STATE.md
- CLAUDE/PROJECT_CONTEXT.md
- CLAUDE/IMPLEMENTATION_RULES.md
- CLAUDE/WORKFLOW.md
- CLAUDE/SESSION_RULES.md
- CLAUDE/REQUIREMENTS.md
- CLAUDE/TEST_PLAN.md
- CLAUDE/TASK_ROADMAP.md
- CLAUDE/CONFIG_SCHEMA.md
- CLAUDE/ARTIFACT_CONTRACT.md
- CLAUDE/TASK_<N>.md

If relevant to the task, also read the starter sample files:

- README.md
- config/app_config.json
- config/media_profile.json
- config/targets/sample_target.json
- inputs/flows/sample_flow.json
- inputs/runs/sample_run.json

Execution rules:

1. Stay strictly within the scope of `TASK_<N>.md`.
2. Do not implement future roadmap items.
3. Do not ask for confirmation before normal in-project file edits or routine project commands.
4. Update `CLAUDE/REQUIREMENTS.md` if you introduce any dependency, tool, environment variable, runtime requirement, or setup step.
5. Validate the task according to `CLAUDE/TEST_PLAN.md`.
6. If a test fails:
   - stop moving forward
   - diagnose the issue
   - explain the likely cause
   - implement a focused fix
   - rerun the failed test
   - rerun any relevant sanity checks
7. If the task changes assumptions, update the relevant docs.
8. Leave the repository in a runnable state.
9. Do not invent a different configuration or artifact structure if `CLAUDE/CONFIG_SCHEMA.md` and `CLAUDE/ARTIFACT_CONTRACT.md` already define one.

At the end, return a structured summary in this format:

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