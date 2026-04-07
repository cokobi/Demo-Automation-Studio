# Requirements and Environment Tracking

This file tracks all runtime, build-time, and development requirements of the project.

Its purpose is to prevent hidden dependencies and to keep the system reproducible.

Claude must update this file whenever a new requirement is introduced.

---

# How This File Is Used

This file documents:

- system dependencies
- runtime tools
- Node packages
- Python packages
- environment variables
- Docker dependencies
- external services
- configuration assumptions
- setup steps required to run the system
- core configuration file locations
- run artifact expectations

If a developer clones the repository, this file should help them understand what the system depends on.

---

# Host Machine Requirements

These must exist on the host machine.

### Docker

Purpose  
Run the entire system in containers.

Notes  
Docker Compose is the main entry point for running the project.

Required  
Yes

---

### Git

Purpose  
Source control and version tracking.

Required  
Recommended

---

# Container Runtime Requirements

These tools will exist inside the Docker container.

### Node.js

Purpose  
Playwright automation runtime.

Used by  
Automation engine

Status  
Planned

---

### Playwright

Purpose  
Browser automation.

Used by  
Automation runner

Status  
Planned

---

### Python

Purpose  
Narration generation helpers  
Media utilities  
Potential data processing

Status  
Planned

---

### FFmpeg

Purpose  
Video editing and GIF generation.

Used by  
Media rendering pipeline

Status  
Required

---

# Media Tooling

### FFmpeg

Purpose  
Video editing  
Timeline trimming  
MP4 rendering  
GIF generation

Notes  
Must support palette-based GIF optimization.

---

# Node Dependencies

This section should list Node packages added to the project.

Example format:

Package  
Purpose  
Where Used  
Required/Optional

Currently  
None recorded

---

# Python Dependencies

This section tracks Python packages.

Example:

Package  
Purpose  
Where Used  
Required/Optional

Currently  
None recorded

---

# Environment Variables

If environment variables are introduced they must be listed here.

Example:

`OPENAI_API_KEY`

Purpose  
External API authentication

Required  
Optional

Currently  
None required.

---

# External Services

If the project depends on external services they must be documented here.

Examples:

- OpenAI
- ElevenLabs
- cloud storage
- transcription APIs

Currently  
None required.

---

# Configuration Files

Important configuration files used by the system.

## Core Configuration

- `config/app_config.json`
  - global runtime settings
  - default browser
  - default timeout
  - default output settings
  - default feature flags

- `config/media_profile.json`
  - named media rendering profiles
  - video settings
  - GIF settings

## Target Configuration

- `config/targets/<target_name>.json`
  - target-specific URL
  - selector map
  - wait rules
  - completion rules
  - optional viewport overrides

## Flow Definitions

- `inputs/flows/<flow_name>.json`
  - ordered automation steps executed by the Flow Engine
  - reusable flow definitions

## Run Definitions

- `inputs/runs/<run_name>.json`
  - target selection
  - flow selection
  - input text
  - narration text
  - run-level overrides
  - output naming
  - selected media profile

---

# Configuration Resolution Rules

The system should resolve configuration in this order:

1. `config/app_config.json`
2. `config/targets/<target_name>.json`
3. `inputs/runs/<run_name>.json`

Flow definitions are loaded separately and referenced by the run configuration.

Named media profiles are resolved from `config/media_profile.json`.

If additional config files are added later, they must be documented here.

---

# Artifact Output Requirements

The system generates the following artifacts.

Per run output folder:

- `screenshots/`
- `raw_video/`
- `audio/`
- `logs/`
- `edit_plan/`
- `final/`
- `run_manifest.json`
- `run_summary.json`

Expected files include at minimum:

- screenshots
- raw video
- narration audio
- event log
- edit plan
- final MP4
- final GIF
- run manifest
- run summary

These must be preserved locally.

---

# Artifact Contract Expectations

Recommended default artifact names:

- `logs/events.jsonl`
- `raw_video/browser_capture.webm`
- `audio/narration.wav`
- `edit_plan/edit_plan.json`
- `final/demo.mp4`
- `final/preview.gif`
- `run_manifest.json`
- `run_summary.json`

Screenshot filenames should be deterministic and readable, for example:

- `screenshots/001_page_loaded.png`
- `screenshots/002_answer_visible.png`

If the implementation chooses a different naming convention, it must be documented in `CLAUDE/ARTIFACT_CONTRACT.md`.

---

# Project Entry Point

This section documents how the project should be executed.

The project must have a single clear entry point so developers can run the system without needing to understand the entire repository structure.

The primary entry point for running the system is Docker Compose.

---

## Standard Execution Command

`docker compose run demo-runner`

This command should:

1. load configuration files
2. load the selected flow definition
3. start the automation pipeline
4. execute the demo run
5. generate all required artifacts

Expected artifacts include:

- screenshots
- raw browser video
- narration audio
- edit plan
- final MP4 demo
- final GIF preview
- run manifest
- run_summary.json

---

## Expected Workflow

Typical usage should follow this pattern:

`docker compose build`  
`docker compose run demo-runner`

The system should then produce output artifacts inside:

`outputs/<run_name>/`

---

## Alternative Execution (Future)

In the future the project may support:

- running individual pipeline stages
- batch demo generation
- selective artifact generation

However the default entry point must remain the full pipeline execution.

---

## Rule

The project must always maintain a single clear entry command so new users can run the system easily.

---

# Runtime Behavior Expectations

Version 1 should fail clearly and early for:

- missing config files
- invalid config schema
- missing target selectors
- unsupported action types
- unresolved flow references
- missing media profile references

Partial artifacts should remain preserved when possible.

---

# Dependency Change Log

Whenever a dependency is added, record it here.

Example:

## 2026-04-06

Added:

Playwright  
Reason: browser automation

Added:

FFmpeg  
Reason: media rendering