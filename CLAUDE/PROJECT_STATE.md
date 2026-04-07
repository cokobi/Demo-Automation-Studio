# Demo Mate - Project State

This document summarizes the current project state and the architectural decisions that should guide implementation.

It exists so a new development session can quickly understand:

- what the project is
- what architecture was chosen
- what documentation exists
- what the development workflow is
- what the next steps should be
- what additional architecture clarifications were added before implementation

This file is a high-level snapshot of the project.

Detailed instructions and rules are defined in the `CLAUDE/` directory.

---

# Project Overview

Demo Mate is a generic automation system for generating product demo videos automatically.

The system runs a scripted browser interaction against a web application and produces:

- screenshots
- raw browser video
- narration audio
- an edit timeline
- a final MP4 demo video
- a short edited GIF preview suitable for social media

The system is designed to work with any web UI, not just one product.

The goal is to allow automatic generation of demo videos that show:

1. entering a question or input
2. submitting the request
3. receiving the response

The system automatically removes waiting segments and produces a clean demo flow.

---

# Core Goals

The system should allow a user to:

1. define a demo flow using configuration files
2. run a single command
3. generate a complete demo video automatically

The final outputs should include:

- full demo MP4
- short GIF preview
- screenshots
- raw capture video
- narration audio
- timeline events
- edit plan
- run summary and run manifest

All outputs must be stored locally.

---

# Key Design Principles

The system follows several key principles.

## Generic by Default

The system must not depend on a specific UI.

All selectors, flow steps, waits, and output behavior are defined through configuration.

---

## Config Driven

Behavior must come from configuration files.

Examples:

- selectors
- URLs
- prompts
- wait conditions
- screenshot checkpoints
- narration text
- media profiles
- rendering parameters

---

## Local First

Everything runs locally using Docker.

No external services are required for version 1 unless explicitly added later and documented in `CLAUDE/REQUIREMENTS.md`.

---

## Artifact Transparency

The system must expose all intermediate artifacts.

Artifacts include:

- screenshots
- raw browser video
- event logs
- narration audio
- edit plan
- MP4
- GIF
- run manifest
- run summary

These artifacts help debugging and allow reuse.

---

# System Pipeline

The system pipeline looks like this:

Config + Run Definition  
→ Run Preparation  
→ Flow Engine  
→ Playwright Automation  
→ Media Capture  
→ Event Logging  
→ Narration Generation  
→ Edit Plan Builder  
→ Media Rendering (FFmpeg)  
→ Derived Assets (MP4 + GIF)  
→ Run Finalization

---

# Configuration Model

The system uses five main configuration types:

1. Global configuration
2. Media profile configuration
3. Target configuration
4. Flow definition
5. Run configuration

These are stored as JSON files.

Recommended locations:

- `config/app_config.json`
- `config/media_profile.json`
- `config/targets/<target_name>.json`
- `inputs/flows/<flow_name>.json`
- `inputs/runs/<run_name>.json`

Configuration precedence should follow:

global defaults  
→ target overrides  
→ run overrides

The flow definition is separate from the run definition.

This keeps automation steps reusable across runs.

---

# Flow Definition Layer

Demo flows should be defined in dedicated JSON files under:

`inputs/flows/`

A flow file defines the ordered automation steps executed by the Flow Engine.

The run configuration selects which flow to execute and supplies runtime values such as:

- run name
- target name
- input text
- narration text
- output naming
- edit settings
- selected media profile

Version 1 should support at least these action types:

- navigate
- fill
- click
- wait_for
- checkpoint

This separation keeps the engine generic and avoids bloating run config files with long step lists.

---

# Flow Engine

The Flow Engine coordinates automation actions.

It separates:

- action definitions
- action execution
- wait strategies
- checkpoints

This allows the same engine to run flows for different applications.

The Flow Engine should consume the resolved configuration and a parsed flow definition.

---

# Run Manifest

Each run must generate:

`outputs/<run_name>/run_manifest.json`

This manifest is the canonical run-level metadata artifact.

It should track:

- run_id
- run_name
- timestamp
- target
- flow
- config_version
- selected media profile
- run_status
- stage status
- generated artifacts
- errors if any

The run manifest should be created early in execution and updated throughout the run.

This helps with debugging, failure recovery, and reproducibility.

---

# Output Artifacts

Each run generates a structured output directory.

Example:

`outputs/<run_name>/`

With subfolders:

- `screenshots/`
- `raw_video/`
- `audio/`
- `logs/`
- `edit_plan/`
- `final/`

Final artifacts include:

- `demo.mp4`
- `preview.gif`
- `run_summary.json`
- `run_manifest.json`

---

# GIF Preview

The GIF preview is a core artifact.

The GIF should:

- show the question → answer flow
- exclude waiting time
- be short and shareable
- be suitable for platforms like LinkedIn

The GIF must be generated automatically from the edit timeline.

---

# Media Profiles

Media rendering parameters should be configuration-driven using:

`config/media_profile.json`

This file should define one or more named media profiles.

A profile may include:

- video resolution
- video codec
- video fps
- CRF / preset if applicable
- GIF resolution
- GIF fps
- GIF duration limits
- palette generation behavior

The run config should choose a media profile by name.

This keeps rendering behavior explicit and reusable.

---

# Technology Stack

The current architecture assumes:

- Playwright + TypeScript - browser automation
- Python - narration + utilities
- FFmpeg - video processing
- Docker Compose - environment orchestration

---

# Repository Structure

Expected structure:

demo-mate/

CLAUDE/  
config/  
inputs/  
outputs/  
docker/  
scripts/  
src/  
tests/

docker-compose.yml  
README.md

---

# Documentation System

Project instructions are stored in the `CLAUDE/` directory.

These documents define how the project should be implemented.

Key files include:

- `PROJECT_CONTEXT.md`
- `IMPLEMENTATION_RULES.md`
- `WORKFLOW.md`
- `SESSION_RULES.md`
- `REQUIREMENTS.md`
- `TEST_PLAN.md`
- `TASK_ROADMAP.md`
- `TASK_TEMPLATE.md`
- `TASK_EXECUTION_PROMPT_TEMPLATE.md`

Additional recommended architecture files:

- `CONFIG_SCHEMA.md`
- `ARTIFACT_CONTRACT.md`

Together these documents define:

- architecture
- development workflow
- testing policy
- dependency tracking
- task structure
- failure handling
- configuration contracts
- artifact contracts

---

# Dependency Tracking

All dependencies must be recorded in:

`CLAUDE/REQUIREMENTS.md`

This includes:

- Node packages
- Python packages
- binaries
- environment variables
- external services
- runtime assumptions

---

# Development Method

Development follows a task-based workflow.

Implementation proceeds using numbered tasks:

- `TASK_1.md`
- `TASK_2.md`
- `TASK_3.md`
- ...

Each task must:

- define scope clearly
- include validation requirements
- follow the test plan
- update requirements if dependencies change

---

# Test Strategy

Testing follows the rules in:

`CLAUDE/TEST_PLAN.md`

Testing is incremental and stage-based.

If a test fails the system must:

1. stop
2. diagnose the failure
3. propose a fix
4. implement the fix
5. re-run the failed test
6. confirm stability

Development should not proceed while a layer is broken.

---

# Autonomous Development Policy

Claude should work autonomously within the repository.

Normal development actions should not require confirmation.

Examples:

- editing files
- creating files
- installing dependencies
- running Docker commands
- executing scripts

Only destructive or external actions should require confirmation.

---

# Module Responsibility Overview

The codebase should remain modular.

Recommended responsibilities:

- `src/config/`
  - schema definitions
  - config loading
  - validation
  - config merge logic

- `src/orchestrator/`
  - run lifecycle
  - stage sequencing
  - manifest updates
  - high-level pipeline coordination

- `src/automation/`
  - flow parsing
  - action dispatch
  - Playwright integration

- `src/events/`
  - event schema
  - JSONL logging
  - timeline event emission

- `src/media/`
  - screenshot management
  - raw video handling
  - output media helpers

- `src/narration/`
  - narration generation
  - audio output handling

- `src/editing/`
  - edit plan generation
  - FFmpeg render coordination

- `src/shared/`
  - path helpers
  - common types
  - time utilities
  - shared constants

---

# Current Project Status

The project is currently in the design and scaffolding phase.

Architecture decisions and documentation are now sufficiently detailed to begin implementation once the first task file exists.

The repository is expected to contain:

- architecture documentation
- development workflow documentation
- task roadmap
- test strategy
- config and artifact contract definitions
- the first executable task file

Implementation has not started yet.

---

# Immediate Next Step

The next step is to begin implementation with:

`CLAUDE/TASK_1.md`

Task 1 should create:

- repository scaffold
- base directories
- README
- initial placeholder structure
- minimal runnable project shape

Docker environment and configuration logic belong to later tasks according to the roadmap.

---

# Recommended Development Flow

The recommended process is:

1. load project documentation
2. select next task
3. execute the task
4. validate using `TEST_PLAN.md`
5. fix failures if necessary
6. update `REQUIREMENTS.md` if dependencies changed
7. move to next task

---

# Long Term Extensions (Future)

Possible future improvements include:

- visual flow builder UI
- selector discovery tool
- authentication support
- batch demo generation
- cloud execution
- video template system
- subtitle generation
- artifact browser UI

These features are not part of version 1.

---

# Readiness Assessment

The architecture is ready for implementation provided that:

- `CLAUDE/TASK_1.md` exists
- config contracts are respected
- artifact contracts are respected
- implementation stays aligned with task boundaries

The project should not skip directly into automation before the foundation tasks are completed.