# Demo Mate

Demo Mate is a local, configuration-driven system for automatically generating product demo videos from web applications.

The system is designed to:

- open a configured web application
- execute a scripted browser flow
- capture screenshots
- record raw browser video
- generate narration audio
- build an edit plan from execution events
- render a final MP4 demo
- generate a short GIF preview

## Version 1 Principles

Version 1 is intentionally simple:

- local-first
- Docker-based
- configuration-driven
- modular
- artifact-preserving

The system must remain generic and must not be tightly coupled to one specific product UI.

## Main Configuration Files

Core configuration lives in:

- `config/app_config.json`
- `config/media_profile.json`
- `config/targets/<target_name>.json`
- `inputs/flows/<flow_name>.json`
- `inputs/runs/<run_name>.json`

## Core Documentation

Architecture and workflow documentation lives under:

- `CLAUDE/PROJECT_CONTEXT.md`
- `CLAUDE/IMPLEMENTATION_RULES.md`
- `CLAUDE/WORKFLOW.md`
- `CLAUDE/SESSION_RULES.md`
- `CLAUDE/REQUIREMENTS.md`
- `CLAUDE/TEST_PLAN.md`
- `CLAUDE/TASK_ROADMAP.md`
- `CLAUDE/CONFIG_SCHEMA.md`
- `CLAUDE/ARTIFACT_CONTRACT.md`

## Sample Starter Files

Starter sample files are included to make implementation less ambiguous:

- `config/app_config.json`
- `config/media_profile.json`
- `config/targets/sample_target.json`
- `inputs/flows/sample_flow.json`
- `inputs/runs/sample_run.json`

These sample files should be treated as the baseline practical contract for version 1 unless task-specific documentation updates them.

## Planned Output Structure

Each run should produce:

- `outputs/<run_name>/screenshots/`
- `outputs/<run_name>/raw_video/`
- `outputs/<run_name>/audio/`
- `outputs/<run_name>/logs/`
- `outputs/<run_name>/edit_plan/`
- `outputs/<run_name>/final/`
- `outputs/<run_name>/run_manifest.json`
- `outputs/<run_name>/run_summary.json`

## Status

The project is currently in the foundation phase.

Implementation should begin with:

- `CLAUDE/TASK_1.md`