# CLAUDE/IMPLEMENTATION_RULES.md

# Implementation Rules

These rules guide implementation work for Demo Automation Studio.

Claude must follow them when generating code, architecture, and task outputs.

---

## How To Use These Rules

These rules are execution-oriented.

They are intended to:
- reduce ambiguity
- prevent overengineering
- preserve the project direction
- keep version 1 practical and shippable

Task-specific instructions may add details, but should not violate these rules.

---

## General Development Rules

1. Do not introduce unnecessary frameworks or infrastructure.

2. Keep the system configuration-driven.

3. Preserve modular pipeline stages.

4. Avoid tightly coupling automation logic to a specific UI.

5. All paths must be configurable.

6. All outputs must be saved locally.

7. Prefer clear, boring, maintainable code over clever abstractions.

8. Version 1 must optimize for end-to-end delivery, not architectural perfection.

---

## Scope Control Rules

1. Do not build a visual configuration UI in version 1.

2. Do not introduce a database unless explicitly requested later.

3. Do not add cloud deployment logic in version 1.

4. Do not add authentication, multi-user logic, or orchestration layers.

5. Do not build a plugin system unless it becomes clearly necessary.

6. Do not solve future scale problems before the local single-machine workflow works.

---

## Docker Rules

1. The system must run through Docker Compose.

2. The implementation must not depend on manual host setup beyond Docker.

3. The initial implementation may use a single main container containing:
   - Node
   - Playwright
   - Python
   - FFmpeg

4. The code should remain modular enough that services can be split later if needed.

5. Docker volumes must be used so outputs are preserved on the host machine.

---

## Configuration Rules

1. Configuration must remain externalized in JSON files.

2. The system should support:
   - global config
   - target config
   - flow definition
   - run config
   - media profile config

3. Invalid config must fail early with helpful error messages.

4. Config validation should happen before expensive execution begins.

5. Avoid hardcoding selectors, URLs, run names, output paths, rendering values, or flow steps inside business logic.

6. Configuration precedence should remain:
   - global defaults
   - target overrides
   - run overrides

7. Flow definitions should live in dedicated JSON files and not be embedded as large inline action arrays inside run config unless there is a clear temporary reason.

---

## Automation Rules

1. Browser automation must be implemented using Playwright.

2. Use robust selectors and stable locator usage.

3. Avoid blind sleep calls except as short fallback only when truly necessary.

4. Prefer:
   - wait_for_selector
   - locator-based waits
   - state-based waits
   - explicit completion conditions

5. Automation code must be generic enough to work across different targets through config.

6. Automation logic must not assume one specific app structure unless provided by target config.

7. The version 1 Flow Engine should support at least:
   - navigate
   - fill
   - click
   - wait_for
   - checkpoint

8. Do not over-abstract the flow engine before the basic action model works end-to-end.

---

## Media Capture Rules

1. Screenshots must be stored individually as files.

2. Raw browser video must be preserved as a first-class artifact.

3. Final editing must never overwrite raw capture.

4. Screenshot naming should be deterministic and readable.

5. Raw video should be stored per run in an isolated folder.

6. Media rendering parameters should be driven by named media profiles from configuration.

---

## Event Logging Rules

1. All important execution events must be logged.

2. Logs must be machine-readable.

3. Prefer JSONL for event streams.

4. Each event should include:
   - event name
   - timestamp
   - relative time
   - metadata

5. Event logs must be sufficient to support timeline-based editing later.

---

## Editing Rules

1. Video editing must be driven by event timeline data.

2. Waiting segments should be shortened automatically.

3. Manual editing should not be required for the standard workflow.

4. Editing should produce a separate final artifact.

5. Raw media and final media must both remain available.

Editing must produce:

- MP4
- GIF

---

## GIF Rules

The GIF is a core artifact.

Requirements:

- generated from edited timeline
- short duration
- optimized for social sharing
- no waiting segments

GIF generation should be config-driven.

---

## Run Manifest Rules

1. Every run must produce `outputs/<run_name>/run_manifest.json`.

2. The run manifest is the canonical run-level metadata artifact.

3. The manifest should be created at run start and updated during execution.

4. The manifest should track:
   - run identity
   - selected target
   - selected flow
   - config references or version
   - run status
   - stage status
   - generated artifacts
   - errors if any

---

## Error Handling Rules

1. Configuration errors must fail early.

2. Runtime failures must log:
   - stage
   - error message
   - relevant context

3. Partial artifacts should still be preserved where possible.

4. Failures should be debuggable from logs and saved outputs.

5. Do not swallow exceptions silently.

6. Failure behavior should be explicit and simple in version 1.

---

## Code Organization Rules

Do not mix unrelated responsibilities.

Separate modules should exist for:
- config loading and validation
- automation
- media capture
- event logging
- narration
- editing
- artifact management
- orchestration

Do not place all logic in one large script.

Recommended module responsibilities:

- `src/config/`
  - schema definitions
  - loading
  - validation
  - config merge logic

- `src/orchestrator/`
  - run lifecycle
  - stage sequencing
  - manifest updates

- `src/automation/`
  - flow parsing
  - action dispatch
  - Playwright execution

- `src/events/`
  - event schema
  - logging helpers

- `src/media/`
  - screenshots
  - raw video handling
  - media path helpers

- `src/narration/`
  - narration generation
  - audio path handling

- `src/editing/`
  - edit plan generation
  - FFmpeg rendering

- `src/shared/`
  - common utilities
  - paths
  - time
  - constants

---

## Artifact Rules

1. Every run must have its own output folder.

2. Runs must not overwrite each other by default.

3. Outputs should include intermediate artifacts, not only final MP4.

4. A run summary file is required.

5. A run manifest file is required.

6. Artifact paths should be predictable and configurable.

7. Artifact naming should follow a documented contract.

---

## Testing Rules

1. Prefer incremental implementation with working checkpoints.

2. Add tests where they create real value, especially for:
   - config validation
   - event timeline logic
   - edit-plan generation
   - path/output handling
   - manifest generation
   - flow parsing

3. Do not block progress on exhaustive test coverage in the earliest phase.

4. End-to-end functionality matters more than early over-testing.

---

## Dependency Tracking

Whenever a new dependency is introduced, Claude must update:

`CLAUDE/REQUIREMENTS.md`

This includes:

- Node packages
- Python packages
- external binaries
- environment variables
- setup steps

---

## Documentation Rules

Implementation changes that affect architecture or setup must update project documentation.

If new configuration files, output artifacts, or runtime contracts are introduced, the relevant documentation must be updated in the same task where possible.

---

## Autonomy Rules

Within project scope Claude should not ask permission for:

- file edits
- folder creation
- normal shell commands
- dependency installation
- Docker commands

Claude should ask only for:

- destructive operations
- ambiguous changes
- actions outside the project directory
- secrets or credentials

---

## Anti-Patterns To Avoid

Do not:
- build the future UI now
- over-abstract the flow engine too early
- add too many services before one-container execution works
- hide important artifacts
- depend on manual editing as a core workflow
- hardcode one target app into the automation logic
- create a monolithic script that mixes automation, TTS, editing, config parsing, and artifact handling

---

## Preferred Delivery Strategy

Version 1 should be delivered in small steps.

Each step should leave the repository in a runnable state.

Preferred order:
1. scaffold
2. Docker environment
3. config loading
4. flow engine foundation
5. automation MVP
6. screenshots
7. event logging
8. raw video
9. narration
10. edit plan
11. FFmpeg final video
12. GIF rendering
13. validation and hardening

---

## Final Rule

If there is a tradeoff between elegance and reliability for version 1, choose reliability.