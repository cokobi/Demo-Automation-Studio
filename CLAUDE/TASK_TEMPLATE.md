# Task Template

Use this template for every implementation task in this repository.

Each task file should be concrete, scoped, and executable.

A task should be implementable in one focused development cycle.

Do not create vague task files.

---

# TASK <N> — <Short Task Title>

## Goal

Describe exactly what this task is supposed to achieve.

This section should answer:

- what is being built
- why it is needed now
- how it fits into the roadmap

Keep this section short and clear.

---

## Context

Reference the relevant project context.

Claude should assume the following files are already authoritative:

- CLAUDE/PROJECT_CONTEXT.md
- CLAUDE/IMPLEMENTATION_RULES.md
- CLAUDE/WORKFLOW.md
- CLAUDE/SESSION_RULES.md
- CLAUDE/REQUIREMENTS.md
- CLAUDE/TEST_PLAN.md
- CLAUDE/TASK_ROADMAP.md

If needed, list specific files that are especially relevant for this task.

---

## In Scope

List only the things Claude should implement in this task.

Use direct language.

Example:

- create the Dockerfile
- create docker-compose.yml
- mount config, inputs, and outputs as volumes
- verify the main container starts successfully

---

## Out of Scope

List the things Claude must NOT implement in this task.

This is important to prevent scope creep.

Example:

- no Playwright automation yet
- no narration logic yet
- no GIF rendering yet
- no UI work

---

## Inputs

Describe what inputs exist for this task.

Examples:

- existing repository structure
- JSON config files
- current source modules
- existing Docker setup

If there are no real inputs yet, say so clearly.

---

## Deliverables

List the exact outputs Claude must produce.

Examples:

- new files
- updated files
- specific modules
- scripts
- config examples
- documentation updates

Be explicit.

---

## Required File Changes

List exactly which files Claude is allowed or expected to create or update.

Example:

Create:
- docker/Dockerfile
- docker-compose.yml
- scripts/run_demo.sh

Update:
- README.md
- CLAUDE/REQUIREMENTS.md

This helps reduce ambiguity.

---

## Implementation Notes

Add practical constraints or design preferences.

Examples:

- prefer one main container for now
- keep paths configurable
- do not hardcode host-specific paths
- use project-relative directories

---

## Validation Requirements

Claude must validate the task before considering it complete.

Validation must include:

- code sanity checks
- relevant command execution
- artifact existence checks
- documentation updates
- requirements tracking updates if needed

Reference CLAUDE/TEST_PLAN.md here.

---

## Failure Handling

If validation fails, Claude must:

1. stop moving to future work
2. identify the failing step
3. inspect logs or error messages
4. propose the most likely root cause
5. implement a focused fix
6. re-run the relevant validation
7. document the failure and fix in the task output summary

If repeated fixes fail, Claude should leave the repository in the best stable state and clearly report what remains broken.

---

## Success Criteria

This task is complete only if all of the following are true:

- the requested deliverables exist
- validation passes
- repository remains runnable
- relevant documentation is updated
- CLAUDE/REQUIREMENTS.md is updated if dependencies changed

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