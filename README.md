# GitHub Copilot VS Code SAST Scanner Template

## What This Is

This repository is a reusable GitHub Copilot for VS Code template for SAST-oriented source-code review. It gives Copilot:

- repository-level instructions
- a custom SAST scanner agent
- reusable prompt files
- framework-specific skills
- resumable state files
- a report output directory

The template is designed to work with the current default VS Code Copilot discovery paths under `.github/`, so it does not need a `.vscode` folder for Copilot to find the customizations.

## What Problems It Solves

Use this template when you need Copilot to help review:

- one application repo opened directly in VS Code
- multiple application folders under one workspace root
- only a selected subset of direct child application folders

The scanner is designed to:

- identify the application or applications in scope
- identify all in-scope endpoints
- trace endpoints end to end from controller or entry point through services to database or other sinks when applicable
- detect OWASP Top 10 style issues plus adjacent application-security risks
- triage every finding as `Confirmed`, `Needs Manual Validation`, or `False Positive`
- map duplicate occurrences of the same vulnerability pattern
- include safe validation request templates and payload examples for confirmed web-reachable issues when relevant and authorized
- provide remediation or countermeasure guidance for confirmed findings
- include clickable file links in the report wherever file and line references are shown
- render request and payload evidence in fenced code blocks for readability

## Default Layout

```text
.
├── .github/
│   ├── copilot-instructions.md
│   ├── agents/
│   │   └── sast-scanner.agent.md
│   ├── prompts/
│   │   ├── run-sast-scan.prompt.md
│   │   └── run-sast-scan-selected-projects.prompt.md
│   └── skills/
│       └── ...
├── state/
├── reports/
├── AGENTS.md
└── README.md
```

## Recommended Workspace Models

### Single Application Workspace

Open the application repository itself as the workspace root. The scanner can treat the workspace root as the only project when it sees application markers such as:

- `pom.xml`
- `build.gradle`
- `package.json`

### Multi-Application Workspace

Open a parent folder that contains multiple direct child application folders. The scanner can treat each direct child application folder as a candidate project and either:

- scan all of them
- scan only a selected subset

## How To Use It

1. Copy this template into the root of your scan workspace.
2. Open that workspace root in VS Code.
3. Open Copilot Chat.
4. Switch Copilot Chat to `Agent` mode.
5. Run the prompt file that matches your scan scope.

## Prompt Files

### Full Scan Prompt

Use:

```text
.github/prompts/run-sast-scan.prompt.md
```

Use this when you want Copilot to:

- scan the workspace root as a single application project, or
- scan all in-scope direct child application folders

### Selected-Projects Prompt

Use:

```text
.github/prompts/run-sast-scan-selected-projects.prompt.md
```

Use this when you want Copilot to scan only a named subset of direct child application folders, such as:

- 1 out of 3 folders
- 2 out of 5 folders
- 5 out of 9 folders

Example:

```text
Run the selected-project SAST scan only for:
- customer-api
- admin-portal
```

## Custom Agent

The custom agent lives at:

```text
.github/agents/sast-scanner.agent.md
```

You can select that agent directly in Copilot Chat, but the easiest workflow is usually:

1. stay in `Agent` mode
2. run the matching prompt file
3. provide any scope details in chat

## Skills

Framework and workflow skills live under:

```text
.github/skills/
```

They support:

- endpoint discovery
- Java Spring and Struts analysis
- Node.js Express and NestJS analysis
- data-flow tracing
- vulnerability detection
- finding triage
- checkpoint and resume
- report generation

## State Files

All resumable state is stored under `state/`:

```text
state/scan-checkpoint.json
state/project-inventory.json
state/endpoint-inventory.json
state/data-flow-map.json
state/finding-candidates.json
state/triaged-findings.json
state/scan-log.md
```

## Reports

Reports are written to `reports/`.

Typical outputs:

```text
reports/YYYY-MM-DD_sast_scan.md
reports/YYYY-MM-DD_sast_scan_<scope>.md
reports/YYYY-MM-DD_HHMM_sast_scan.md
reports/YYYY-MM-DD_HHMM_sast_scan_<scope>.md
```

## Report Evidence Format

The scanner should generate evidence in a way that is easy to review and reproduce:

- file references should be clickable markdown links
- primary vulnerable location should be shown first
- duplicate locations should be listed immediately after the primary location
- Burp Suite-compatible HTTP request templates should be included for confirmed web-reachable issues when relevant
- payload examples should be placed in fenced code blocks
- if runtime values are unknown from code, the report should use explicit placeholders rather than guessing

## Excluded Folders

The scanner excludes these folders unless you explicitly override the scope:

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

It also skips non-web-reachable automation and support file types from agentic analysis unless explicitly requested:

```text
*.bat
*.cmd
*.ps1
*.sh
```

## How Resume Works

- Copilot checks `state/scan-checkpoint.json` first.
- It resumes only when the saved scan scope matches the requested scope and the prior scan is incomplete.
- If the saved scan is already completed and you run the prompt again for the same scope, it should start a fresh rerun instead of trying to resume the completed run.
- For reruns, it should prefer a new timestamp-suffixed report path instead of overwriting the previous completed report by default.
- If the scope differs, it should start a fresh scoped scan instead of mixing results.

## Safe Use Rules

- This template is for defensive SAST analysis only.
- Do not use it for unauthorized testing.
- Do not overstate findings when evidence is incomplete.
- If evidence is incomplete, mark the item as `Needs Manual Validation`.
- Safe validation request templates and payload examples are for authorized internal validation only and should stay non-destructive.

## Practical Starting Points

### Single Application Repo

Run the full prompt and tell Copilot to scan the current repository as the only application project.

### Full Multi-Project Workspace Scan

Run the full prompt and let Copilot discover all direct child application folders.

### Selected Subset Scan

Run the selected-project prompt and list the exact direct child folders to include.
