# GitHub Copilot VS Code SAST Scanner Template

## Purpose

This repository is a reusable GitHub Copilot for VS Code template for defensive SAST analysis. It is meant to be copied into the root of a code review workspace and then used to scan:

- one application repository opened as the workspace root
- multiple application folders under one workspace root
- a selected subset of direct child application folders

The Copilot customization assets are intentionally stored in the default VS Code discovery locations under `.github/`:

- `.github/copilot-instructions.md`
- `.github/agents/`
- `.github/prompts/`
- `.github/skills/`

## Workspace Model

Treat the current workspace root as the scan boundary.

Use one of these scope modes:

1. `workspace_root_project`
   Use this when the workspace root itself is the application repository.
2. `all_direct_child_projects`
   Use this when the workspace contains multiple application folders and the user wants a full scan.
3. `selected_direct_child_projects`
   Use this when the user names or attaches only a subset of direct child application folders.

## Discovery Rules

- If the workspace root contains recognized application markers such as `pom.xml`, `build.gradle`, or `package.json`, and the user wants a single-project scan, treat the workspace root as the only application project.
- Otherwise, treat each non-excluded direct child folder under the workspace root as a candidate application project.
- If the user explicitly names or attaches only some direct child folders, restrict the scan to that subset only.
- Root-level instruction and documentation files are never scan targets. This includes `AGENTS.md`, `README.md`, and everything under `.github/`.

## Excluded Folders

Exclude these folders from candidate project discovery and recursive analysis unless the user explicitly says otherwise:

```text
.git/
.github/
.vscode/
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
test/
tests/
tst/
spec/
specs/
__tests__/
__mocks__/
mocks/
fixtures/
script/
scripts/
batch/
batches/
docs/
doc/
examples/
samples/
demo/
demos/
tools/
tooling/
```

Also skip non-web-reachable automation and support file types from agentic analysis unless the user explicitly requests them:

```text
*.bat
*.cmd
*.ps1
*.sh
```

## Analysis Rules

- Perform defensive SAST analysis only.
- Identify the application or applications in scope before scanning.
- Start with endpoint discovery before vulnerability claims.
- Identify all HTTP endpoints or action entry points in scope.
- Trace each endpoint end to end from controller or entry point through services to repository, database, or other sink when applicable.
- Cover OWASP Top 10 style risks plus adjacent application-security issues such as authZ failures, business logic flaws, hardcoded secrets, insecure admin exposure, and dependency risks.
- Map authentication and authorization controls.
- Prefer evidence over speculation.
- Triage every finding as exactly one of:
  - `Confirmed`
  - `Needs Manual Validation`
  - `False Positive`
- For confirmed findings, capture where the issue was found, where it is duplicated, safe validation request templates and payload examples if relevant, and remediation or countermeasure guidance.
- If evidence is incomplete, classify the item as `Needs Manual Validation`.
- Do not modify application source code unless the user explicitly asks.
- Do not invent endpoints, files, line numbers, sources, sinks, exploitability, or business impact.

## Output Rules

- Save resumable scan state under `state/`.
- Save reports under `reports/`.
- Generate one combined report per scan scope.
- For selected-project scans, prefer a scope-specific report name so a partial scan does not overwrite a full workspace report.

## State Rules

- Always check `state/scan-checkpoint.json` before starting.
- Resume only when the stored scope matches the requested scope.
- If the stored scope does not match, start a fresh scoped scan instead of reusing stale state blindly.
