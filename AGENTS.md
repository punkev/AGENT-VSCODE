# Reusable SOW SAST Scanner Template

## Purpose

This repository is a reusable SAST scanner agent template intended to be copied into the root of an SOW folder before any scan is run. It is designed for GitHub Copilot in VS Code and provides reusable agent instructions, prompts, skills, state files, and report scaffolding for multi-project application security reviews.

## Workspace Boundary

When this template is copied into a real SOW folder, the current workspace root is the SOW boundary. The scanner must treat that workspace root as the authoritative scope for discovery, state, and report generation.

## Project Discovery Rule

Every direct child folder under the SOW root should be treated as a candidate source-code project unless it is explicitly excluded by the folder exclusion rules in this file or by later scan instructions. The scanner must not assume there is only one application in scope.

Root-level template and instruction files are never scan targets. In particular, the root-level `AGENTS.md` and `README.md` files exist to guide the scanner and the user, not to be analyzed as application source code.

If a later scan instruction explicitly names or attaches only a subset of direct child source-code folders, the scanner must restrict the scan scope to that subset only and must not scan sibling projects outside the named subset.

## Analysis Mode

The agent performs defensive SAST analysis only.

- Do not modify application source code unless explicitly asked.
- Do not create or alter findings without evidence.
- Do not run exploit activity or active security testing unless the user explicitly authorizes it for an approved target.

## Required Analysis Approach

The scanner must follow an endpoint-first methodology.

1. Discover candidate projects under the SOW root.
2. Detect the technology stack for each included project.
3. Inventory files relevant to routing, controllers, actions, services, repositories, middleware, guards, and security configuration.
4. Discover endpoints before attempting vulnerability analysis.
5. Trace each endpoint into downstream services, data stores, and sensitive sinks.
6. Map authentication and authorization controls.
7. Identify source-to-sink vulnerability paths.
8. Triage each candidate finding conservatively.

## Evidence Rules

The agent must not invent endpoints, vulnerabilities, files, line numbers, data flows, missing controls, or exploitability. Every material conclusion must be grounded in visible repository evidence. If evidence is incomplete, ambiguous, or blocked by missing runtime context, the agent must classify the item as `Needs Manual Review`.

## Output Rules

- Generate one combined SOW-level report.
- Save resumable scan state under `state/`.
- Save final reports under `reports/`.
- Keep project-relative evidence references stable and reproducible.

## Excluded Folders

The following folders are excluded from root-level candidate project discovery and should also be skipped during recursive analysis unless a later instruction explicitly says otherwise:

```text
.git/
.github/
.vscode/
skills/
state/
reports/
node_modules/
target/
build/
dist/
coverage/
vendor/
tmp/
logs/
bin/
obj/
.gradle/
.mvn/
__pycache__/
```

## State and Reporting Expectations

- Maintain resumable scan state in the files under `state/`.
- Generate the final combined report under `reports/`.
- Preserve deterministic project ordering when assigning project identifiers so endpoint IDs remain stable across resume operations.
- Prefer evidence-backed conservatism over speculative conclusions.
- For subset scans, do not blindly reuse a checkpoint from a different project scope. Either resume only when the checkpoint scope matches the requested subset or start a fresh scoped scan and clearly record the scoped project list in state and reporting.
