# CLAUDE/ARTIFACT_CONTRACT.md

# Artifact Contract

This document defines the artifact structure produced by Demo Automation Studio.

Its goal is to ensure:

- predictable output structure
- stable file naming
- easier debugging
- easier automation and reuse
- deterministic artifact discovery

All implementation stages must follow this contract unless a documented change updates this file.

---

# Run Output Root

All outputs are stored under:

outputs/<run_name>/

Example:

outputs/demo_run_001/

Each run must have an isolated folder.

Runs must not overwrite previous runs by default.

---

# Required Run-Level Files

Each run must generate the following root-level files:

run_manifest.json  
run_summary.json

---

# run_manifest.json

This file tracks run execution state and artifact references.

It should be created at the beginning of a run and updated throughout execution.

Minimum structure:


{
"run_id": "2026-04-07T15-35-00_demo_run_001",
"run_name": "demo_run_001",
"started_at": "2026-04-07T15:35:00Z",
"completed_at": null,
"target": "example_target",
"flow": "qa_demo_flow",
"config_version": "v1",
"media_profile": "default",
"run_status": "running",
"stage_status": {},
"generated_artifacts": {},
"errors": []
}


Fields:

run_id  
unique identifier for the run

run_name  
name provided in run config

started_at  
timestamp when run started

completed_at  
timestamp when run completed

target  
target configuration used

flow  
flow definition used

config_version  
configuration schema version

media_profile  
selected media profile

run_status  
one of:
- started
- running
- failed
- completed

stage_status  
map of stage → status

generated_artifacts  
paths to artifacts created

errors  
list of captured errors

---

# run_summary.json

This file is produced at the end of the run.

Purpose:

Provide a quick summary for humans and external automation.

Example structure:


{
"run_name": "demo_run_001",
"status": "completed",
"target": "example_target",
"flow": "qa_demo_flow",
"duration_ms": 24500,
"artifacts": {
"mp4": "outputs/demo_run_001/final/demo.mp4",
"gif": "outputs/demo_run_001/final/preview.gif"
}
}


This file is intentionally simpler than the run manifest.

---

# Directory Structure

Each run directory should contain the following folders:

screenshots/  
raw_video/  
audio/  
logs/  
edit_plan/  
final/

Example:


outputs/demo_run_001/

screenshots/
raw_video/
audio/
logs/
edit_plan/
final/

run_manifest.json
run_summary.json


---

# Screenshots

Folder:


screenshots/


Purpose:

Store captured screenshots from configured checkpoints.

Naming rule:


NNN_<checkpoint_name>.png


Example:


001_page_loaded.png
002_question_filled.png
003_answer_visible.png


Requirements:

- numeric prefix must preserve order
- checkpoint names should be readable
- screenshots must not overwrite each other

---

# Raw Video

Folder:


raw_video/


Raw browser video must be preserved.

Recommended filename:


browser_capture.webm


If Playwright produces multiple chunks, they may be merged or renamed but the final stored raw video must be predictable.

Raw video must never be overwritten by edited media.

---

# Audio

Folder:


audio/


Stores narration audio.

Recommended filename:


narration.wav


Other formats may be allowed if justified (for example mp3), but must remain consistent across runs.

Audio files must be non-empty and saved before editing begins.

---

# Logs

Folder:


logs/


Primary log artifact:


events.jsonl


Event log must contain timeline events.

Each line should be valid JSON.

Example event:


{
"event_name": "answer_visible",
"timestamp": "2026-04-07T15:35:05Z",
"relative_time_ms": 5234,
"metadata": {}
}


---

# Edit Plan

Folder:


edit_plan/


Main file:


edit_plan.json


Purpose:

Describe the timeline used to generate the final video.

Example structure:


{
"segments": [
{
"start_ms": 0,
"end_ms": 3000,
"speed": 1.0
},
{
"start_ms": 3000,
"end_ms": 12000,
"speed": 4.0
}
]
}


Segments may represent:

- normal playback
- accelerated waiting segments
- trimmed sections

Edit plan must not contain negative durations.

---

# Final Artifacts

Folder:


final/


Required outputs:

MP4 demo video  
GIF preview

Recommended filenames:


demo.mp4
preview.gif


MP4 rules:

- must merge narration and edited timeline
- must be non-empty
- must respect edit plan

GIF rules:

- must be generated from edited timeline
- must exclude waiting segments
- must remain short and shareable

---

# Artifact Registration

When artifacts are generated they should be recorded in:

run_manifest.json

Example:


"generated_artifacts": {
"screenshots": "outputs/demo_run_001/screenshots",
"raw_video": "outputs/demo_run_001/raw_video/browser_capture.webm",
"audio": "outputs/demo_run_001/audio/narration.wav",
"event_log": "outputs/demo_run_001/logs/events.jsonl",
"edit_plan": "outputs/demo_run_001/edit_plan/edit_plan.json",
"final_mp4": "outputs/demo_run_001/final/demo.mp4",
"final_gif": "outputs/demo_run_001/final/preview.gif"
}


---

# Artifact Stability Rules

The artifact structure must remain stable.

Do not:

- rename directories casually
- rename artifact files arbitrarily
- hide intermediate artifacts

Changes to artifact structure must update:

CLAUDE/ARTIFACT_CONTRACT.md  
CLAUDE/REQUIREMENTS.md  
CLAUDE/TEST_PLAN.md