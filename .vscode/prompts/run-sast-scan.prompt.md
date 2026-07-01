# Run the SOW SAST Scanner Agent

Run the `SOW SAST Scanner Agent` for this workspace.

## Required Instructions

- Treat the workspace root as the SOW root.
- Scan all direct child source-code folders under the workspace root.
- Exclude agent, config, output, dependency, generated, and cache folders such as:
  - `.git`
  - `.github`
  - `.vscode`
  - `skills`
  - `state`
  - `reports`
  - `node_modules`
  - `target`
  - `build`
  - `dist`
  - `coverage`
  - `vendor`
  - `tmp`
  - `logs`
  - `bin`
  - `obj`
  - `.gradle`
  - `.mvn`
  - `__pycache__`

## Execution Requirements

1. Check for an existing checkpoint.
2. Resume if a valid checkpoint exists.
3. Discover all source-code projects under the SOW root.
4. Detect Java Spring, Java Struts, and Node.js frameworks per project.
5. Discover all endpoints.
6. Build one combined endpoint coverage matrix.
7. Trace endpoint data flows.
8. Identify authentication and authorization controls.
9. Identify vulnerabilities.
10. Triage true positives and false positives.
11. Deduplicate findings.
12. Generate `reports/YYYY-MM-DD_sast_scan.md`.
13. Save resumable state under `state/`.

## Summary Required At The End

Summarize:

```text
Projects scanned
Endpoints discovered
Findings discovered
True positives
Likely true positives
Needs manual review
False positives
High-risk endpoints
Report path
Checkpoint status
```
