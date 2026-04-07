# Test Plan

This document defines how each implementation stage should be validated.

Claude must use this file during task execution.

A task is not complete until its relevant validation checks pass.

---

# Core Testing Principle

Testing must be incremental.

Each task should validate only the parts that were introduced or changed, plus basic repository stability.

Do not move forward if the current layer is broken.

---

# Failure Policy

If a test fails, Claude must:

1. stop progressing to future work
2. inspect the failure carefully
3. identify the failing component
4. explain the likely root cause
5. propose the smallest reasonable fix
6. implement the fix
7. re-run the failed test
8. re-run any dependent sanity checks

If the fix still fails:
- repeat once or twice with focused debugging
- do not spiral into broad refactors
- do not continue to future roadmap tasks
- report clearly what is still broken

---

# Standard Failure Response Pattern

When a test fails, Claude should follow this sequence:

## Step 1 - Stop
Do not continue to unrelated implementation.

## Step 2 - Diagnose
Inspect:
- command output
- logs
- stack traces
- generated artifacts
- config assumptions
- run manifest if it exists

## Step 3 - Explain
State:
- what failed
- where it failed
- what likely caused it

## Step 4 - Fix
Implement a focused fix only.

## Step 5 - Re-test
Run the same test again.

## Step 6 - Confirm Stability
Run any nearby sanity checks to make sure the fix did not break surrounding behavior.

---

# Test Levels

Validation should happen at the following levels where appropriate:

1. file existence
2. schema/config validation
3. command execution
4. artifact generation
5. integration sanity
6. documentation update check

---

# Required Config Test Fixtures

When the configuration layer is implemented, the repository should include testable sample fixtures for:

- one valid global config
- one valid media profile config
- one valid target config
- one valid flow config
- one valid run config
- at least one intentionally invalid config sample for each relevant config type

These fixtures help validate both positive and negative paths.

---

# Stage-by-Stage Test Plan

## Stage 1 - Project Scaffold

### What to test
- required directories exist
- expected placeholder files exist
- README exists
- CLAUDE docs exist
- `CLAUDE/TASK_1.md` exists

### Example checks
- verify folder tree
- verify required files exist

### If failed
- stop
- create missing files/folders
- re-run existence checks

---

## Stage 2 - Docker Environment

### What to test
- Dockerfile exists
- docker-compose.yml exists
- image builds successfully
- main service starts successfully

### Example checks
- `docker compose build`
- `docker compose run demo-runner`

### If failed
- inspect Docker build logs
- inspect missing packages / path issues
- fix Dockerfile or compose config
- rebuild and rerun

---

## Stage 3 - Configuration Layer

### What to test
- config files exist
- schema validation works
- valid config loads successfully
- invalid config fails clearly
- config precedence works correctly
- flow definition loads successfully
- referenced media profile resolves successfully

### Example checks
- run config loader on sample files
- run validation against intentionally bad samples if available
- confirm merged resolved config shape
- confirm flow parsing can begin from validated input

### If failed
- inspect schema mismatch
- inspect path assumptions
- inspect config precedence logic
- fix schemas or loaders
- rerun validation

---

## Stage 4 - Flow Engine Foundation

### What to test
- flow engine module exists
- action model loads
- simple demo flow can be parsed
- action dispatch works for supported actions
- unsupported action types fail clearly

### Example checks
- run a dry-run flow
- log parsed actions
- test one small flow fixture with:
  - `navigate`
  - `fill`
  - `click`
  - `wait_for`
  - `checkpoint`

### If failed
- inspect action schema
- inspect dispatcher logic
- fix parsing or dispatch
- rerun dry-run

---

## Stage 5 - Playwright Automation MVP

### What to test
- browser launches
- target page opens
- configured selector resolves
- fill action works
- click action works
- wait for answer completes on sample target

### Example checks
- run one basic automation flow

### If failed
- inspect selectors
- inspect target config
- inspect wait strategy
- fix automation logic and rerun

---

## Stage 6 - Screenshot System

### What to test
- screenshot checkpoints trigger
- image files are created
- naming is deterministic
- screenshots are saved in correct run folder

### Example checks
- run flow with screenshots enabled
- verify files in `outputs/<run>/screenshots`

### If failed
- inspect checkpoint config
- inspect output path creation
- fix screenshot manager
- rerun

---

## Stage 7 - Event Logging

### What to test
- event log file is created
- events are valid JSON or JSONL
- required events are present
- relative timestamps are populated

### Example checks
- inspect `outputs/<run>/logs/events.jsonl`

### If failed
- inspect logger wiring
- inspect event emission points
- fix event logger
- rerun

---

## Stage 8 - Raw Video Recording

### What to test
- raw browser video is created
- video path is correct
- video is saved in run folder
- automation still completes successfully

### Example checks
- verify `outputs/<run>/raw_video` contains file
- optionally probe file with ffmpeg or similar

### If failed
- inspect Playwright video context setup
- inspect output paths
- fix recording setup
- rerun

---

## Stage 9 - Narration Generation

### What to test
- narration input is loaded
- audio file is generated
- audio file is saved in correct folder
- audio file is non-empty

### Example checks
- verify `outputs/<run>/audio` contains narration file

### If failed
- inspect tool invocation
- inspect missing runtime dependency
- update `CLAUDE/REQUIREMENTS.md` if dependency was added
- rerun

---

## Stage 10 - Edit Plan Builder

### What to test
- edit plan file is generated
- edit plan references valid events
- waiting segment shortening logic works
- no invalid negative timings are produced

### Example checks
- inspect `outputs/<run>/edit_plan/edit_plan.json`

### If failed
- inspect event names
- inspect timeline math
- fix segment generation
- rerun

---

## Stage 11 - MP4 Rendering

### What to test
- final MP4 is generated
- MP4 file is non-empty
- MP4 respects the edit plan
- MP4 is stored in `outputs/<run>/final`

### Example checks
- verify final MP4 exists
- optionally inspect duration

### If failed
- inspect ffmpeg command
- inspect input file paths
- inspect edit plan interpretation
- fix rendering pipeline
- rerun

---

## Stage 12 - GIF Rendering

### What to test
- final GIF is generated
- GIF is non-empty
- GIF excludes boring waiting segments
- GIF duration is short enough for social use
- GIF is stored in `outputs/<run>/final`

### Example checks
- verify final GIF exists
- inspect approximate duration and file size
- verify it was generated from edited output or edit-plan-driven segment

### If failed
- inspect source segment selection
- inspect ffmpeg GIF command
- inspect palette generation or scaling logic
- fix GIF pipeline
- rerun

---

## Stage 13 - Validation and Error Hardening

### What to test
- invalid config fails clearly
- missing files produce useful errors
- run summary is generated
- run manifest is generated and updated correctly
- failure path preserves partial artifacts

### Example checks
- simulate bad config
- simulate missing selector
- verify error messages and logs
- inspect `run_manifest.json` for failure metadata

### If failed
- inspect error handling flow
- improve validation or exception handling
- rerun targeted failure tests

---

## Stage 14 - End-to-End Integration

### What to test
- full pipeline runs successfully
- outputs include:
  - screenshots
  - raw video
  - audio
  - edit plan
  - MP4
  - GIF
  - run summary
  - run manifest

### Example checks
- run full pipeline from config
- verify all expected artifacts exist

### If failed
- isolate failing stage
- do not patch randomly
- fix stage-specific issue
- rerun full pipeline after targeted retest

---

## Stage 15 - Generic Flow Hardening

### What to test
- second target config can be supported with minimal changes
- action model remains generic
- no hardcoded app assumptions leaked into core logic

### Example checks
- run against alternate sample target or alternate config

### If failed
- inspect target abstraction leaks
- refactor only the minimum needed
- rerun target-specific checks

---

# Minimum Validation Checklist For Every Task

Every task should end with at least these checks:

- relevant files created or updated
- repository still runnable
- relevant command executed successfully
- relevant artifact exists if task should produce one
- docs updated if assumptions changed
- `CLAUDE/REQUIREMENTS.md` updated if dependencies changed

---

# Reporting Requirement

At the end of task execution, Claude should report:

- tests run
- whether they passed
- if any failed
- what was fixed
- whether retest passed