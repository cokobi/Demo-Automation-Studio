# CLAUDE/TASK_ROADMAP.md

# Task Roadmap

This document defines the recommended implementation order for Demo Automation Studio.

Claude should execute tasks sequentially.

Each task should leave the project in a working state before moving to the next one.

The roadmap is intentionally incremental.

---

## General Roadmap Rules

1. Do not try to build the whole system in one task.

2. Each task should have a clear deliverable.

3. Each task should preserve repository usability.

4. Prefer small vertical progress over broad unfinished scaffolding.

5. Do not introduce future backlog items early.

---

## Task 1 - Project Scaffold

### Goal
Create the baseline repository structure.

### Deliverables
- repository folders
- placeholder files where useful
- basic README
- CLAUDE folder preserved as source of project instructions

### Minimum directories
- CLAUDE
- config
- config/targets
- inputs
- inputs/flows
- inputs/runs
- outputs
- docker
- scripts
- src
- tests

### Out of scope
- real automation logic
- media generation
- editing logic
- Docker environment
- config loading implementation

---

## Task 2 - Docker Environment

### Goal
Create the base runnable environment.

### Deliverables
- Dockerfile
- docker-compose.yml
- a container that starts successfully
- mounted output volume to host

### Required dependencies
- Node
- Playwright
- Python
- FFmpeg

### Out of scope
- full application logic
- narration
- editing pipeline

---

## Task 3 - Configuration Layer

### Goal
Implement config loading and validation.

### Deliverables
- schema definitions
- config loader
- validation logic
- sample config files
- config merge logic
- media profile resolution

### Required config types
- app config
- media profile config
- target config
- flow config
- run config

### Out of scope
- advanced config UI
- persistence layer

---

## Task 4 - Flow Engine Foundation

### Goal
Introduce the flow execution layer.

### Deliverables
- flow parser
- supported action model
- action dispatcher foundation
- dry-run support if practical
- unsupported action error handling

### Minimum supported actions
- navigate
- fill
- click
- wait_for
- checkpoint

### Out of scope
- full browser automation polish
- advanced action plugin system

---

## Task 5 - Playwright Automation MVP

### Goal
Create a basic automation runner.

### Capabilities
- open page
- fill input
- click submit
- wait for answer

### Deliverables
- first runnable Playwright flow
- config-driven selectors
- basic run command

### Out of scope
- screenshots
- video recording
- narration
- editing

---

## Task 6 - Screenshot System

### Goal
Add screenshot capture.

### Deliverables
- configurable screenshot checkpoints
- screenshot output folder creation
- deterministic file naming

### Out of scope
- editing based on screenshots
- UI browsing of screenshots

---

## Task 7 - Event Logging

### Goal
Add event timeline logging.

### Deliverables
- JSONL event log
- relative timestamps
- key automation lifecycle events

### Required example events
- page_loaded
- question_filled
- submit_clicked
- answer_visible
- answer_completed

### Out of scope
- full editing pipeline

---

## Task 8 - Raw Video Recording

### Goal
Enable raw browser video capture.

### Deliverables
- saved raw video artifact per run
- path handling for video output
- integration with run folder structure

### Out of scope
- final edited MP4

---

## Task 9 - Narration Generation

### Goal
Generate narration audio from configured text.

### Deliverables
- narration generation command/module
- saved audio file in output folder
- config-driven narration input

### Out of scope
- subtitles
- multiple voice providers unless truly needed

---

## Task 10 - Edit Plan Builder

### Goal
Generate an editing plan from timeline events.

### Deliverables
- edit-plan file
- support for shortening or accelerating waiting segments
- deterministic mapping from events to edit segments

### Out of scope
- manual timeline editor UI

---

## Task 11 - FFmpeg MP4 Video Pipeline

### Goal
Generate final MP4 from raw media and edit plan.

### Deliverables
- FFmpeg execution logic
- merge video and narration
- apply edit plan
- final MP4 output

### Out of scope
- rich cinematic editing
- transitions library
- advanced effects

---

## Task 12 - GIF Rendering

### Goal
Generate short edited GIF from timeline.

### Deliverables
- GIF render logic
- media profile-driven GIF settings
- final GIF output

### Out of scope
- animated branding overlays
- social publishing integrations

---

## Task 13 - Validation and Error Hardening

### Goal
Improve developer usability and failure clarity.

### Deliverables
- better config validation errors
- stage-aware error messages
- cleaner run summaries
- robust run manifest updates
- more predictable output handling

### Out of scope
- production observability stack

---

## Task 14 - End-to-End Integration

### Goal
Verify the full pipeline works from config to final output.

### Deliverables
- one successful end-to-end sample run
- confirmation that artifacts exist:
  - screenshots
  - raw video
  - audio
  - edit plan
  - final MP4
  - final GIF
  - run manifest
  - run summary

### Out of scope
- broad target compatibility
- full polish

---

## Task 15 - Generic Flow Hardening

### Goal
Make the system easier to reuse for additional target UIs.

### Deliverables
- cleaner action model
- better target abstraction
- reusable flow patterns where needed

### Out of scope
- visual flow editor

---

# Final Workflow

context → rules → task → implementation → validation → commit

---

## Backlog - Not For Early Implementation

The following items are backlog only:

- visual configuration UI
- selector discovery tool
- timeline editor UI
- demo templates
- batch demo runs
- subtitle generation
- artifact browser UI

These should not be pulled into early tasks unless explicitly requested.

---

## Recommended Working Style With Claude

For implementation, create one task file at a time.

Recommended next file:
- `TASK_1.md`

That file should define:
- exact objective
- allowed scope
- deliverables
- success criteria
- constraints

This helps keep execution fast and stable.