# Demo Mate

Demo Mate is a local, configuration-driven system for automatically generating product demo videos from web applications.

## What It Does

Given configuration files and a run definition, the system:

1. Opens a configured web application in a browser
2. Executes scripted browser actions (navigate, fill, click, wait)
3. Captures screenshots at configured checkpoints
4. Records raw browser video
5. Generates narration audio
6. Builds an edit plan from execution timeline events
7. Renders a final edited MP4 demo video
8. Generates a short GIF preview suitable for social sharing

## Design Principles

- **Local-first** — runs entirely via Docker Compose, no cloud required
- **Config-driven** — all demo flows defined through JSON configuration files
- **Generic** — works with any web UI target, not coupled to one product
- **Modular** — each pipeline stage is a separate responsibility
- **Artifact-preserving** — all intermediate artifacts are kept for debugging

## Status

The project is currently in the foundation phase (Task 1 - Scaffold).

Implementation proceeds via the task roadmap defined in `CLAUDE/TASK_ROADMAP.md`.

## Repository Structure

```
Demo_mate/
├── CLAUDE/              # Project documentation and task files
├── config/              # Global and target configuration
│   ├── app_config.json
│   ├── media_profile.json
│   └── targets/
├── inputs/              # Flow and run definitions
│   ├── flows/
│   └── runs/
├── outputs/             # Generated run artifacts (created at runtime)
├── docker/              # Docker environment files (added in Task 2)
├── scripts/             # Utility scripts
├── src/                 # Source code modules
│   ├── config/          # Config loading and validation
│   ├── orchestrator/    # Run lifecycle coordination
│   ├── automation/      # Flow engine and Playwright integration
│   ├── events/          # Event logging
│   ├── media/           # Screenshot and video handling
│   ├── narration/       # Narration generation
│   ├── editing/         # Edit plan and FFmpeg rendering
│   └── shared/          # Shared utilities and types
└── tests/               # Test suite
```

## Configuration Files

Core configuration:

- `config/app_config.json` — global runtime defaults
- `config/media_profile.json` — named media rendering profiles
- `config/targets/<target_name>.json` — target-specific selectors and wait rules

Flow and run definitions:

- `inputs/flows/<flow_name>.json` — reusable ordered automation flows
- `inputs/runs/<run_name>.json` — specific run definitions

## Running the System

The system runs via Docker Compose (available after Task 2):

```bash
docker compose build
docker compose run demo-runner
```

## Output Artifacts

Each run produces an isolated output directory:

```
outputs/<run_name>/
├── screenshots/         # Captured checkpoint screenshots
├── raw_video/           # Raw browser recording
├── audio/               # Generated narration audio
├── logs/                # Event timeline (events.jsonl)
├── edit_plan/           # Generated edit plan
├── final/               # Final MP4 and GIF
├── run_manifest.json    # Canonical run metadata
└── run_summary.json     # Human-readable run summary
```

## Documentation

Architecture and development documentation is in `CLAUDE/`:

- `CLAUDE/PROJECT_CONTEXT.md` — project overview and architecture
- `CLAUDE/IMPLEMENTATION_RULES.md` — engineering rules and constraints
- `CLAUDE/WORKFLOW.md` — development workflow
- `CLAUDE/TASK_ROADMAP.md` — implementation task sequence
- `CLAUDE/CONFIG_SCHEMA.md` — configuration schema contracts
- `CLAUDE/ARTIFACT_CONTRACT.md` — artifact naming and structure contracts
- `CLAUDE/REQUIREMENTS.md` — dependency and environment tracking
- `CLAUDE/TEST_PLAN.md` — stage-by-stage test plan
