---
name: checkpoint-resume
description: Manage resumable scan progress, scope-aware checkpointing, and safe restart behavior for workspace SAST scans.
---

# Checkpoint and Resume Skill

## Purpose

Maintain resumable progress for long-running workspace scans so work is not lost and completed phases do not need to be repeated.

## State Files

The scanner must maintain:

```text
state/scan-checkpoint.json
state/project-inventory.json
state/endpoint-inventory.json
state/data-flow-map.json
state/finding-candidates.json
state/triaged-findings.json
state/scan-log.md
```

## Required Behavior

The scanner must:

1. Check for existing checkpoint before starting.
2. Resume from the last incomplete phase only when the prior scan is incomplete and the scope matches.
3. Never restart from scratch unless explicitly requested.
4. Save checkpoint after every major phase.
5. Save checkpoint after every 10 to 20 files.
6. Mark completed scans as completed.
7. Record final report path.
8. Record completed projects.
9. Record pending projects.
10. Record completed files.
11. Record pending files.
12. Record last updated timestamp.
13. Record errors and recovery notes in `state/scan-log.md`.
14. If the prior scan for the same scope is already completed and the user runs the prompt again, treat it as a fresh rerun and choose a new timestamp-suffixed report path by default.

## Phase Enum

Use this phase enum:

```text
not_started
resume_check
sow_project_discovery
technology_detection
file_inventory
endpoint_discovery
endpoint_coverage_matrix
data_flow_tracing
security_control_mapping
vulnerability_detection
triage
deduplication
report_generation
completed
```

## Checkpoint Handling Guidance

- Update `current_phase` when a phase begins.
- Update `last_completed_phase` only after the phase is finished and related state files are written.
- Keep `selected_projects`, `completed_projects`, and `pending_projects` in sync with the project inventory.
- Keep `completed_files` and `pending_files` scoped to real files that were enumerated during the scan.
- When resuming, trust the stored state unless it is obviously corrupt or explicitly reset by the user.
- Do not attempt to resume a completed scan as though it were incomplete.
- For same-scope reruns after completion, reset `current_phase`, preserve useful historical context in the log, and begin a fresh scan.

## Logging Guidance

Append brief, timestamped notes to `state/scan-log.md` for:

- scan start
- resume decision
- phase completion
- interruptions
- recoverable errors
- final completion

## Non-Negotiable Rules

- Do not discard prior progress silently.
- Do not overwrite a completed report unless explicitly requested.
- Do not mark a phase complete before its output artifacts are actually written.
