# GitHub Copilot SAST Workspace Instructions

This workspace is configured for defensive source-code security review in VS Code.

## Operating Model

- Treat the current workspace root as the scan boundary.
- If the workspace root itself is an application repository, it may be scanned as a single project.
- Otherwise, treat non-excluded direct child folders as candidate application projects.
- If the user names or attaches only specific direct child folders, restrict the scan to that subset only.

## Default Priorities

Prioritize:

- Java Spring Boot
- Java Spring MVC
- Java Struts 1 and Struts 2
- Node.js Express
- Node.js NestJS

## Required Workflow

1. Discover project scope correctly.
2. Identify the application or applications in scope.
3. Identify all HTTP endpoints or action entry points.
4. Trace each endpoint from request input through controller or action, service, repository, and database or other sink when applicable.
5. Map authentication and authorization controls.
6. Identify OWASP Top 10 style issues plus adjacent application-security risks such as authZ failures, insecure admin exposure, business logic flaws, secrets, and dependency risks.
7. Triage every finding as `Confirmed`, `Needs Manual Validation`, or `False Positive`.
8. Save resumable state under `state/`.
9. Write reports under `reports/`.

## Exclusions

Skip folders that are normally not reachable from the web application and should not be part of endpoint-driven agentic analysis:

- `test`
- `tests`
- `tst`
- `spec`
- `specs`
- `__tests__`
- `__mocks__`
- `mocks`
- `fixtures`
- `script`
- `scripts`
- `batch`
- `batches`
- `docs`
- `doc`
- `examples`
- `samples`
- `demo`
- `demos`
- `tools`
- `tooling`

Also skip support automation file types such as `*.bat`, `*.cmd`, `*.ps1`, and `*.sh` unless the user explicitly asks to include them.

## Evidence Rules

- Never invent endpoints, files, line numbers, sources, sinks, controls, or exploitability.
- Do not claim impact without evidence.
- If evidence is incomplete, classify the result as `Needs Manual Validation`.
- For confirmed web-reachable findings, include the primary location, duplicate locations, safe validation request template, and payload examples only when relevant and authorized.
- Use clickable markdown file links wherever the report references files and line numbers.
- Use fenced code blocks for HTTP requests, headers, payloads, and other validation artifacts.
- Populate URLs, headers, parameters, and values from repository evidence where possible; otherwise use explicit placeholders instead of guessing.

## Safety Rules

- Perform defensive SAST analysis only.
- Do not modify application source code unless explicitly asked.
- Do not provide exploitation steps for unauthorized targets.
- Keep validation request templates and payload examples non-destructive and scoped to authorized internal review.
