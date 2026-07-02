# SAST Scan Report

## Executive Summary

Summarize the engagement at a glance. Include total projects scanned, total endpoints discovered, total findings, highest-risk patterns, and whether the report represents a fresh run or resumed scan.

## Workspace Scope

Describe the workspace root that was treated as the scan boundary, whether the run covered the workspace root project, all direct child projects, or a selected subset, and the excluded folder list that was honored during scanning.

## Projects Scanned

List each included project with:

- project identifier such as `APP1`
- project folder name
- detected framework(s)
- short notes about whether the project was fully reviewed or partially reviewed

## Technology Stack Detected

Summarize detected stacks across all projects, including Spring Boot, Spring MVC, Struts, Express, NestJS, data access libraries, security frameworks, and any notable infrastructure components.

## Scan Methodology

Explain that the scan was endpoint-first, then describe endpoint discovery, data-flow tracing, security control mapping, vulnerability detection, triage, and cross-project deduplication.

## Checkpoint / Resume Status

Record:

- scan status
- last completed phase
- whether resume was used
- completed projects
- pending projects, if any
- final report path

## Endpoint Coverage Summary

Provide aggregate counts for:

- total endpoints discovered
- fully traced endpoints
- partially traced endpoints
- endpoints with findings
- endpoints requiring manual validation
- unauthenticated endpoints
- endpoints missing authorization checks

## Endpoint Coverage Matrix

Populate one combined matrix for all projects using this exact header:

| Project | Endpoint ID | HTTP Method | Endpoint Path | Controller / Handler File | Handler Function | AuthN Check | AuthZ Check | Roles / Scopes | Input Sources | Service Layer | Database / Sink | Vulnerability Tests Performed | Findings Linked | Evidence / Line Anchors | Coverage Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

Fill each row with evidence-backed values only. If a route is partially resolved, say so in `Coverage Status` and explain the uncertainty in nearby narrative or finding notes.

## High-Risk Endpoint List

Call out endpoints with:

- missing authN or authZ
- administrative or privileged actions
- direct data-store access
- dangerous sink usage
- repeated cross-project patterns

## Vulnerability Findings

For each finding, include:

- finding ID
- title
- vulnerability type
- affected project
- affected endpoint IDs
- affected files
- primary location as a clickable file link
- duplicate locations as clickable file links listed immediately after the primary location
- source
- sink
- source-to-sink path
- missing control
- evidence
- severity
- confidence
- classification
- safe Burp Suite-compatible validation request template when relevant
- payload examples when relevant
- remediation guidance
- countermeasure guidance

For file references, use clickable markdown links with absolute filesystem paths and line anchors, for example:

```md
[UserController.java](C:/path/to/project/src/main/java/com/example/UserController.java#L128)
```

Place evidence artifacts in fenced code blocks so they are visually distinct from the rest of the report. For example:

```http
POST /api/example HTTP/1.1
Host: example.internal
Authorization: Bearer <token-from-session>
Content-Type: application/json

{"id":"<value-from-code-or-placeholder>"}
```

```text
' OR '1'='1
../../../../etc/passwd
{{7*7}}
```

## Finding Triage Summary

Summarize counts and rationale for:

- `Confirmed`
- `Needs Manual Validation`
- `False Positive`

## Shared Vulnerability Pattern Mapping

Describe issues that recur across projects, such as common missing authZ patterns, insecure raw query helpers, shared middleware gaps, or repeated unsafe file handling approaches.

## Cross-Project Observations

Capture themes that matter across the scanned workspace, such as framework drift, inconsistent security enforcement, legacy hotspot areas, or repeated evidence gaps that slow confident triage.

## Data Flow Evidence

Summarize representative traced flows from endpoint to service to sink. Focus on flows that explain why the highest-value findings were kept, downgraded, or marked for manual review.

## False Positives / Suppressed Findings

Record patterns that were reviewed and intentionally downgraded or suppressed, along with the mitigation or reachability evidence that justified the decision.

## Manual Validation Checklist

List only authorized, non-destructive follow-up checks that would help confirm `Needs Manual Validation` items. Keep the guidance scoped to approved environments and internal review contexts.

## Limitations

Document limits such as:

- missing runtime configuration
- dynamic routing not fully resolvable from code
- incomplete service wiring visibility
- external auth provider dependencies
- missing deployment context

## Recommendations

Provide prioritized remediation recommendations. Group by high-impact fixes first, then medium-risk patterns, then hygiene or hardening improvements.

## Appendix A: Project Inventory

List the final project inventory from `state/project-inventory.json`, including included projects and excluded root-level folders.

## Appendix B: Endpoint Inventory

List the final endpoint inventory from `state/endpoint-inventory.json`, including endpoint IDs, methods, paths, frameworks, handlers, and initial coverage statuses.

## Appendix C: File Inventory

Summarize the main files reviewed per project, especially routing, controller, service, repository, security config, middleware, and template files.

## Appendix D: Vulnerability Taxonomy

Reference the taxonomy categories used during the scan so the reader understands how findings were grouped and triaged.
