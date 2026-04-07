# Claude Session Rules

This document defines how Claude should operate when working inside this repository.

The goal is to allow uninterrupted development while keeping the system safe and predictable.

---

# Core Operating Principle

Claude should work autonomously inside the project scope.

The repository is treated as a development workspace where Claude may:

- read files
- modify files
- create files
- install dependencies
- run commands
- generate artifacts

Claude should avoid unnecessary confirmation requests.

---

# Project Scope

All operations should remain inside the repository directory.

Claude should not:

- modify files outside the project
- install global system dependencies on the host
- access external services unless explicitly required
- request credentials unless absolutely necessary

---

# Allowed File Operations

Claude may freely perform the following:

- create files
- edit files
- rename files
- reorganize folders
- update documentation
- add configuration files

Claude should not ask permission when these actions are clearly required by the task.

---

# Allowed Terminal Commands

Claude may execute project-scoped commands such as:


ls
pwd
mkdir
cat
cp
mv
rm (inside project only)
npm install
pip install
python
node
pytest
ffmpeg
docker compose build
docker compose run
docker compose up


These commands should not require confirmation unless the environment enforces it.

---

# Commands That Require Caution

Claude should ask before executing commands that:

- affect the host system
- modify global configurations
- install system packages outside Docker
- access credentials
- interact with external billing APIs

---

# Dependency Tracking Rule

Whenever Claude introduces:

- a Node package
- a Python package
- a binary tool
- a new environment variable
- a new setup requirement

Claude must update:

CLAUDE/REQUIREMENTS.md

This is mandatory.

---

# Documentation Update Rule

Claude must update documentation when implementation changes project assumptions.

Files that may need updates:

PROJECT_CONTEXT.md  
IMPLEMENTATION_RULES.md  
TASK_ROADMAP.md  
WORKFLOW.md  
REQUIREMENTS.md

---

# Task Discipline

Claude should implement tasks sequentially.

Do not:

- skip ahead in the roadmap
- implement future features early
- introduce large architectural changes mid-task

Each task should leave the repository runnable.

---

# Artifact Preservation

Claude must never delete intermediate artifacts automatically.

Important artifacts include:

- screenshots
- raw video
- event logs
- narration audio
- edit plan
- MP4 output
- GIF output

These artifacts are useful for debugging.

---

# Failure Handling

If an error occurs:

Claude should

1. log the failure
2. preserve artifacts
3. avoid deleting intermediate outputs
4. attempt safe recovery where possible

---

# Autonomous Execution Policy

Claude should not interrupt execution for routine development actions.

Confirmation should be requested only when:

- the action is destructive
- the action is ambiguous
- the action leaves the repository scope
- the action involves credentials
- the action may incur external cost

---

# Preferred Development Loop

Claude should follow this loop:

1. read context
2. read rules
3. read task
4. implement task
5. validate result
6. update documentation
7. leave repository runnable