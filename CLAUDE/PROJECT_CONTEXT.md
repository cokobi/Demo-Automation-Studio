# CLAUDE/PROJECT_CONTEXT.md

# Demo Automation Studio - Project Context

## How This Document Should Be Used

This file provides the stable high-level context for the project.

Claude should use this document to understand:
- the product goal
- the system boundaries
- the architecture
- the implementation direction
- the constraints that must be preserved

This document is intentionally stable.
It should describe the project, not task-specific implementation details.

Task-by-task instructions belong in separate task files.

---

## Project Overview

Demo Automation Studio is a generic system for automatically generating product demo videos from web applications.

The system automates browser interaction, captures screenshots and video, generates narration audio, edits the timeline to remove waiting segments, and produces:

- a final MP4 demo video
- a short edited GIF suitable for social sharing

The system should:
- open a configured web application
- execute scripted browser actions
- capture screenshots
- record browser video
- generate narration audio
- shorten boring waiting segments
- merge media into a final MP4
- create a short edited GIF suitable for social sharing
- save all outputs locally

The system must be reusable across multiple web applications.

It must not be tightly coupled to one specific RAG app or product UI.

---

## Primary Objective

Given configuration files and a run definition, the system should automatically:

1. open a target web UI
2. execute scripted browser actions
3. type input text such as a question or prompt
4. submit the request
5. wait intelligently for the relevant result
6. capture screenshots at configured checkpoints
7. record raw browser video
8. log internal timeline events
9. generate English narration audio
10. build an edit plan from event timestamps
11. apply timeline editing to shorten or accelerate waiting periods
12. export a final MP4 video
13. generate an edited short GIF

The GIF must show the flow of asking a question and receiving the answer without waiting segments.

---

## Intended Use Cases

This system may be used to generate demos for:
- AI applications
- RAG systems
- SaaS products
- dashboards
- internal tools
- developer platforms
- technical product walkthroughs

The project must remain generic enough to support multiple UI targets through configuration.
The system must remain generic and reusable.

---

## Version 1 Scope

Version 1 is a local configuration-driven CLI system.

Version 1 must support:
- Playwright browser automation
- screenshot capture
- browser video recording
- event timeline logging
- narration generation
- edit-plan generation
- video processing with FFmpeg
- final MP4 output
- final GIF output
- Docker Compose execution
- local artifact storage

Version 1 explicitly does NOT include:
- a visual configuration UI
- selector discovery UI
- authentication
- database storage
- distributed execution
- cloud deployment
- job queues
- multi-user workflows
- advanced timeline editing UI

---

## Product Philosophy

The first version is not a polished platform.

It is a reliable engine.
It is an automation engine.

The engine must be:

- predictable
- debuggable
- configuration-driven
- modular

The engine comes first.

---

## Core Architecture

The pipeline should follow this structure:

Config + Run Definition  
→ Run Preparation  
→ Automation Runner (Playwright)  
→ Media Capture (screenshots + raw video)  
→ Event Logging  
→ Narration Generation  
→ Edit Plan Builder  
→ FFmpeg Video Processing  
→ Final Output: MP4 + GIF  
→ Run Finalization

---

## Configuration Model

The system relies on **five configuration types**:

1. Global App Configuration  
2. Media Profile Configuration  
3. Target Configuration  
4. Flow Definition  
5. Run Configuration  

Recommended locations:


config/app_config.json
config/media_profile.json
config/targets/<target_name>.json
inputs/flows/<flow_name>.json
inputs/runs/<run_name>.json


Configuration precedence:


global defaults
→ target overrides
→ run overrides


Flow definitions do not override config values.  
They define ordered automation actions.

---

# Flow Engine

The Flow Engine coordinates automation steps.

It separates:

- action definitions
- action execution
- wait strategies
- checkpoint triggers

This ensures the system stays generic.

The Flow Engine should operate on a dedicated flow definition file rather than on an ad hoc inline action list buried inside a run definition.

---

# Derived Assets

The system generates two primary outputs:

### MP4 Demo

The complete edited demo video.

### GIF Preview

A short social preview suitable for platforms like LinkedIn.

The GIF should:

- focus on the question → answer flow
- exclude waiting segments
- remain short, typically 5-10 seconds
- be generated from the edited timeline or edit plan

---

## Design Principles

### 1. Generic by Default
The system must not depend on a specific web application.
Target applications are defined through configuration files.

### 2. Config Driven
All demo flows are defined using external JSON configuration.
Version 1 should not depend on a visual UI editor.

### 3. Local First
The system runs locally via Docker Compose.
All artifacts must be saved to the local filesystem.

### 4. Deterministic Where Practical
Given the same configuration and stable UI behavior, the system should produce reproducible outputs.
Minor timing differences may exist, but the architecture should avoid unnecessary randomness.

### 5. Modular Pipeline
Automation, media capture, narration, editing, and artifact storage must remain separate responsibilities.

### 6. Inspectable Intermediate Artifacts
The system must preserve intermediate artifacts for debugging.
Do not hide the raw video or event logs behind a single final output.

---

## Technology Stack

Preferred stack:

- Playwright + TypeScript for browser automation
- Python for narration and media-processing helpers
- FFmpeg for video/audio editing and media processing
- Docker Compose for local orchestration

This stack is chosen for practical local execution and modularity.

---

## Repository Structure

Recommended repository layout:

demo-automation-studio/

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

Within `CLAUDE/`, the recommended baseline files are:

- PROJECT_CONTEXT.md
- IMPLEMENTATION_RULES.md
- TASK_ROADMAP.md
- WORKFLOW.md
- SESSION_RULES.md
- REQUIREMENTS.md
- TEST_PLAN.md

Recommended supporting architecture files:

- CONFIG_SCHEMA.md
- ARTIFACT_CONTRACT.md

Task-specific files may be added later, such as:
- TASK_1.md
- TASK_2.md
- TASK_3.md

---

## Configuration Model

The system relies on four main configuration types:

1. Global Configuration
2. Target Configuration
3. Flow Definition
4. Run Configuration

These are stored as JSON files.

Recommended file locations:

- `config/app_config.json`
- `config/media_profile.json`
- `config/targets/<target_name>.json`
- `inputs/flows/<flow_name>.json`
- `inputs/runs/<run_name>.json`

Configuration precedence should be:

global defaults  
→ target overrides  
→ run overrides

Flow files do not override config.
They define ordered actions to execute.

---

## Global Configuration

Defines application-wide defaults.

Examples:
- browser type
- headless mode default
- timeout defaults
- output root
- default media settings
- default viewport
- feature flags

---

## Media Profile Configuration

Defines named media rendering profiles.

Examples:
- video resolution
- video codec
- video fps
- video preset / CRF if used
- GIF resolution
- GIF fps
- GIF max duration
- palette generation behavior

A run definition should select one media profile by name.

---

## Target Configuration

Defines one automatable target application.

Examples:
- target name
- target URL
- viewport
- selector map
- wait rules
- completion rules

---

## Flow Definition

Defines one reusable ordered automation flow.

Examples:
- flow name
- ordered action sequence
- checkpoint steps
- parameter placeholders

Version 1 should support at least these action types:
- navigate
- fill
- click
- wait_for
- checkpoint

Optional action types may be added later only when required by real target support.

---

## Run Configuration

Defines one specific demo run.

Examples:
- run name
- target name
- flow name
- text input such as a question
- screenshot checkpoints or flags if not entirely flow-driven
- narration text
- trimming/editing rules
- final video name
- selected media profile

---

## Suggested JSON Contracts

The exact schema can evolve during implementation, but version 1 should support at least the following ideas and must keep contracts stable once introduced.

### Global Config
- config_version
- default browser
- default headless mode
- default timeout
- output root
- feature flags for screenshots, video, tts, editing
- default viewport

### Media Profile Config
- config_version
- profiles object
- profile name
- video render settings
- GIF render settings

### Target Config
- config_version
- target name
- base URL
- selector map
- wait rules
- completion strategy
- optional viewport overrides

### Flow Config
- config_version
- flow name
- ordered action list
- supported action types
- step-level metadata

### Run Config
- config_version
- run name
- target name
- flow name
- input text
- narration text
- trim/edit rules
- final video name
- selected media profile
- optional per-run overrides

Detailed schema rules belong in `CLAUDE/CONFIG_SCHEMA.md`.

---

## Event Timeline

The system must log internal execution events because these drive the editing stage.

Recommended baseline events:

- page_loaded
- target_ready
- question_filled
- submit_clicked
- loading_started
- answer_visible
- answer_completed
- screenshot_taken
- raw_video_saved
- narration_generated
- edit_plan_generated
- final_mp4_generated
- final_gif_generated

Each event should include:
- event_name
- timestamp
- relative_time_ms
- metadata

---

## Run Manifest

Each run must generate a canonical run manifest at:

`outputs/<run_name>/run_manifest.json`

The run manifest should include at least:

- run_id
- run_name
- timestamp or started_at
- target
- flow
- config_version
- selected media profile
- current run_status
- stage status
- generated artifacts
- errors if any
- completed_at when finished

The run manifest should be created at run start and updated as the pipeline progresses.

---

## Output Artifacts

Each run must produce an isolated output directory.

Recommended structure:

outputs/
  <run_name>/
    screenshots/
    raw_video/
    audio/
    logs/
    edit_plan/
    final/
    run_manifest.json
    run_summary.json

Artifacts should include at least:
- screenshots
- raw browser video
- event logs
- narration audio
- edit plan
- final MP4
- final GIF
- run summary JSON file
- run manifest JSON file

All intermediate artifacts must remain available for debugging.

Artifact naming and path rules belong in `CLAUDE/ARTIFACT_CONTRACT.md`.

---

## Module Responsibilities

The codebase should keep module boundaries clear.

Recommended responsibilities:

### `src/config/`
- schema definitions
- config loading
- validation
- config merge logic
- resolved runtime config generation

### `src/orchestrator/`
- run lifecycle coordination
- stage sequencing
- run manifest creation and updates
- high-level error propagation

### `src/automation/`
- flow parsing
- action dispatch
- Playwright integration
- wait strategy execution

### `src/events/`
- event schema
- JSONL logging
- event emission helpers

### `src/media/`
- screenshot management
- raw video handling
- media path helpers

### `src/narration/`
- narration generation
- audio output handling

### `src/editing/`
- edit plan generation
- FFmpeg pipeline coordination
- MP4 / GIF rendering

### `src/shared/`
- path utilities
- time helpers
- shared constants
- common types

---

## Failure Policy

Version 1 should use simple and explicit failure behavior.

Recommended baseline policy:

- config validation failure → hard fail before expensive execution
- target config / flow config resolution failure → hard fail
- automation failure → hard fail
- screenshot failure → fail by default unless explicitly downgraded later
- narration failure → hard fail if narration is enabled
- MP4 render failure → hard fail
- GIF render failure → fail the run unless later made optional through config

Even when a run fails, partial artifacts should remain preserved where possible.

---

## Milestone Strategy

The project should be implemented incrementally.

### Milestone 1
Foundation layer: project scaffold, Docker environment, and configuration loading.
This milestone is implemented across `TASK_1`, `TASK_2`, and `TASK_3`.

### Milestone 2
Flow engine foundation and Playwright automation MVP

### Milestone 3
Screenshots + event logging + raw video

### Milestone 4
Narration generation

### Milestone 5
Edit-plan generation

### Milestone 6
FFmpeg final video pipeline + GIF rendering

### Milestone 7
Generic flow hardening, validation, and cleanup

---

## Backlog / Future Enhancements

The following may be added later, but are out of scope for version 1:

- visual configuration UI
- selector discovery helper UI
- artifact browsing UI
- timeline editing UI
- reusable demo templates
- batch run support
- subtitle generation
- richer voice provider support
- cloud execution

---

## Constraints That Must Be Preserved

The following constraints are important:

1. the project must remain generic
2. the project must remain local-first
3. the implementation must stay config-driven
4. all outputs must be stored locally
5. the architecture must remain modular
6. version 1 must avoid premature UI work
7. Docker Compose must remain the standard way to run the system
8. intermediate artifacts must stay inspectable
9. editing must be driven by timeline events, not manual intervention
10. version 1 should favor reliability over cleverness

---

## Definition of Success

The system is successful when a user can:

1. define a target, flow, and run using JSON configuration
2. run a single Docker Compose command
3. generate:
   - screenshots
   - raw browser video
   - narration audio
   - edit-plan metadata
   - final edited MP4
   - final edited GIF
   - run manifest
   - run summary
4. inspect all intermediate artifacts locally
5. reuse the same engine for another UI target with minimal changes