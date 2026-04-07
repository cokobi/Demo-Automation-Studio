# Claude Development Workflow

This document defines the recommended workflow when developing Demo Automation Studio with Claude.

The goal is to keep development structured, predictable, and incremental.

Claude should treat this repository as a staged engineering project rather than an open-ended coding exercise.

---

# Guiding Principle

Development must proceed in small, verifiable steps.

Each step should leave the repository in a runnable state.

Avoid large multi-feature commits.

Prefer incremental progress with clear checkpoints.

---

# Project Instruction Files

The `CLAUDE/` directory contains project guidance.

These files have different purposes.

## PROJECT_CONTEXT.md

Provides stable high-level context for the project.

This document explains:

- the product goal
- architecture direction
- system constraints
- technology stack
- scope of version 1

Claude must read this file before implementing tasks.

---

## IMPLEMENTATION_RULES.md

Defines engineering rules.

These rules exist to:

- prevent overengineering
- enforce architecture boundaries
- ensure consistent code structure
- maintain project scope

Claude must follow these rules during implementation.

---

## TASK_ROADMAP.md

Defines the high-level order of implementation tasks.

This document provides a sequence but not detailed instructions.

Each step should be implemented as a separate task file.

---

## TASK_X.md

Task files define concrete implementation work.

Each task should:

- have a clear goal
- define deliverables
- define out-of-scope items
- define success criteria

Claude should implement tasks one at a time.

---

# Development Strategy

Development should follow this pattern:

1. Read project context
2. Read implementation rules
3. Select next task
4. Implement only that task
5. Verify repository remains runnable
6. Commit changes
7. Move to next task

---

# Task Execution Rules

When executing a task:

1. Do not implement future tasks early.
2. Do not refactor unrelated modules.
3. Do not introduce new frameworks unless necessary.
4. Do not change architecture defined in PROJECT_CONTEXT.md.

Focus only on the current task.

---

# Commit Strategy

Commits should represent meaningful progress.

Recommended pattern:


task-1: project scaffold
task-2: docker environment
task-3: config loader
task-4: automation MVP


Avoid commits like:


misc changes
fix stuff
updates


---

# Code Organization Expectations

Source code should be modular.

Recommended top-level structure:


src/

automation/
config/
events/
media/
narration/
editing/
orchestrator/
shared/


Each module should contain focused responsibilities.

Avoid placing all logic in one file.

---

# Output Artifacts

Each run should produce a structured output directory.

Example:


outputs/

demo_run_001/

screenshots/
raw_video/
audio/
logs/
edit_plan/
final/


All intermediate artifacts should remain accessible.

Do not delete raw artifacts automatically.

---

# Debugging Philosophy

The system should favor observability over minimal output.

Important debugging artifacts include:

- raw video
- screenshots
- event logs
- edit plan
- narration audio

These should help diagnose failures without rerunning the entire pipeline.

---

# Configuration Philosophy

All demo behavior should be configuration-driven.

Avoid hardcoding:

- selectors
- URLs
- prompts
- output names
- wait conditions

Configuration files should define these values.

---

# When Architecture Questions Appear

If implementation decisions conflict with:

PROJECT_CONTEXT.md  
or  
IMPLEMENTATION_RULES.md

Claude should prioritize:

1. correctness
2. simplicity
3. modularity

---

# When Something Is Unclear

If a task leaves ambiguity, Claude should prefer:

- simple implementation
- explicit configuration
- minimal assumptions

Avoid speculative architecture extensions.

---

# Adding New Tasks

New tasks should follow this pattern:


TASK_4.md
TASK_5.md
TASK_6.md


Each file should contain:

Goal  
Deliverables  
Out of scope  
Success criteria  
Constraints

---

# When To Refactor

Refactoring should occur only when:

- it simplifies future tasks
- it removes duplicated logic
- it fixes architectural violations

Do not refactor large parts of the codebase during unrelated tasks.

---

# Final Workflow Summary

The recommended workflow is:


context → rules → task → implementation → validation → commit


This keeps development structured and predictable.