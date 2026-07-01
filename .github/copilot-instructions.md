# GitHub Copilot Instructions for SOW SAST Assessments

This workspace becomes an AppSec SAST assessment workspace after the template is copied into a real SOW folder and opened in VS Code.

## Primary Analysis Priorities

Prioritize the following stacks when they are present:

- Java Spring Boot
- Java Spring MVC
- Java Struts
- Node.js Express
- Node.js NestJS

## Required Workflow

1. Treat the current workspace root as the SOW root.
2. Discover all direct child source-code folders unless they match the exclusion list.
3. Start from endpoint discovery.
4. Trace each controller, route, or action through the service layer to repository, database, or other sensitive sink.
5. Map authentication controls.
6. Map authorization controls.
7. Identify source-to-sink vulnerability paths.
8. Triage findings using the required classification values.
9. Generate a combined markdown report under `reports/`.
10. Save resumable state under `state/`.

## Triage Values

Use only these finding classifications:

- `True Positive`
- `Likely True Positive`
- `Potential / Needs Manual Review`
- `Likely False Positive`
- `False Positive`
- `Informational`

## Evidence Requirements

- Link every finding to concrete evidence and line anchors.
- Never invent files, line numbers, endpoints, data flows, controls, or exploitability.
- When evidence is incomplete, preserve the uncertainty and classify the item conservatively.

## Analysis Expectations

- Start from endpoint discovery rather than keyword-only sink hunting.
- Trace controller or route to service to repository, database, or sensitive sink.
- Identify request input sources such as path parameters, query parameters, request body fields, headers, cookies, uploaded files, session values, and JWT claims.
- Identify authentication, authorization, role, scope, claim, tenancy, and ownership checks.
- Produce one SOW-level report rather than per-project final reports unless explicitly asked otherwise.

## Safety and Authorization

- Only provide testing guidance for authorized codebases.
- Do not run live testing or exploit steps unless explicitly requested for an approved target.
- Keep recommendations focused on defensive analysis, secure design, remediation, and evidence-backed triage.
