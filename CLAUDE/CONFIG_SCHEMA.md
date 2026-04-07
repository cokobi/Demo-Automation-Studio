# CLAUDE/CONFIG_SCHEMA.md

# Configuration Contract

This document defines the configuration model for Demo Automation Studio.

The system is configuration-driven and relies on structured JSON files.

This file defines the expected configuration shapes for version 1.

---

# Configuration Types

Version 1 uses five configuration types:

1. Global App Config
2. Media Profile Config
3. Target Config
4. Flow Config
5. Run Config

Recommended locations:


config/app_config.json
config/media_profile.json
config/targets/<target>.json
inputs/flows/<flow>.json
inputs/runs/<run>.json


---

# Resolution Order

Configuration should be resolved in this order:

1. Load global config
2. Load target config
3. Load run config
4. Load flow config
5. Resolve media profile

Override precedence:


global defaults
→ target overrides
→ run overrides


Flow config does not override config values.

---

# Common Rules

All configuration files must:

- be valid JSON
- include `config_version`
- fail clearly on missing required fields
- reject invalid references
- remain simple and explicit

Recommended version value:


"config_version": "v1"


---

# Global App Config

Path:


config/app_config.json


Example structure:

```json
{
  "config_version": "v1",
  "defaults": {
    "browser": "chromium",
    "headless": true,
    "timeout_ms": 30000,
    "viewport": {
      "width": 1440,
      "height": 900
    }
  },
  "features": {
    "screenshots": true,
    "raw_video": true,
    "narration": true,
    "editing": true,
    "gif": true
  },
  "paths": {
    "output_root": "outputs"
  }
}
Media Profile Config

Path:

config/media_profile.json

Example:

{
  "config_version": "v1",
  "profiles": {
    "default": {
      "video": {
        "resolution": "1920x1080",
        "codec": "libx264",
        "fps": 30,
        "crf": 23,
        "preset": "medium"
      },
      "gif": {
        "resolution": "1280:-1",
        "fps": 12,
        "max_duration_sec": 10,
        "palette_mode": "generate"
      }
    }
  }
}
Target Config

Path:

config/targets/<target_name>.json

Example:

{
  "config_version": "v1",
  "target_name": "sample_target",
  "base_url": "http://localhost:3000",
  "selectors": {
    "question_input": "[data-testid='question-input']",
    "submit_button": "[data-testid='submit-button']",
    "answer_container": "[data-testid='answer-container']"
  }
}
Flow Config

Path:

inputs/flows/<flow_name>.json

Example:

{
  "config_version": "v1",
  "flow_name": "qa_demo_flow",
  "steps": [
    {
      "action": "navigate",
      "url": "{{ target.base_url }}"
    },
    {
      "action": "fill",
      "selector_key": "question_input",
      "value": "{{ run.input_text }}"
    },
    {
      "action": "click",
      "selector_key": "submit_button"
    },
    {
      "action": "wait_for",
      "condition": "selector_visible",
      "selector_key": "answer_container"
    },
    {
      "action": "checkpoint",
      "name": "answer_visible"
    }
  ]
}
Run Config

Path:

inputs/runs/<run_name>.json

Example:

{
  "config_version": "v1",
  "run_name": "demo_run_001",
  "target_name": "sample_target",
  "flow_name": "qa_demo_flow",
  "input_text": "What does the system do?",
  "narration_text": "This demo shows how the system answers a user question.",
  "media_profile": "default",
  "final_video_name": "demo.mp4"
}
Validation Rules

Configuration validation must fail clearly if:

a required field is missing
JSON is invalid
referenced target does not exist
referenced flow does not exist
referenced media profile does not exist
unsupported flow action is used
a selector key referenced in flow does not exist in the target config
Final Rule

The configuration system must remain simple, explicit, and easy to validate.

Avoid introducing complex templating or dynamic configuration systems in version 1.


---

# המלצה לפני TASK_2

אחרי החלפת שני הקבצים האלו הייתי עושה עוד דבר אחד קטן:

להוסיף:


config/
config/targets/
inputs/flows/
inputs/runs/