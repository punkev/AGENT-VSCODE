# Run the SOW SAST Scanner Agent for Selected Projects Only

Run the `SOW SAST Scanner Agent` for this workspace, but only for the direct child source-code folders explicitly named or attached in this chat.

## Required Scope Rules

- Treat the workspace root as the SOW root.
- Restrict the scan scope to only the direct child source-code folders explicitly named or attached in this chat.
- Do not scan any other sibling project folders under the SOW root.
- Ignore root-level `AGENTS.md` and `README.md` as application code.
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

## Scope Input Requirement

Before starting the scan, identify the exact direct child folders the user attached or named in chat and treat that set as the only in-scope project list for this run.

If the named or attached folders are not direct child folders of the current workspace root, stop and explain the mismatch instead of guessing.

## Checkpoint And State Rules

1. Check for an existing checkpoint.
2. Compare the stored checkpoint scope with the selected project subset for this run.
3. Resume only if the checkpoint scope exactly matches the requested subset.
4. If the checkpoint scope does not match, do not reuse it blindly.
5. Start a fresh scoped scan for the selected subset and clearly rewrite state to reflect only the selected projects.
6. Record the selected subset in `state/scan-checkpoint.json` and `state/sow-project-inventory.json`.

## Execution Requirements

1. Discover only the selected source-code projects under the SOW root.
2. Detect Java Spring, Java Struts, and Node.js frameworks per selected project.
3. Discover all endpoints in the selected projects only.
4. Build one combined endpoint coverage matrix for the selected subset only.
5. Trace endpoint data flows.
6. Identify authentication and authorization controls.
7. Identify vulnerabilities.
8. Triage true positives and false positives.
9. Deduplicate findings across the selected projects only.
10. Prefer a scope-specific report name such as `reports/YYYY-MM-DD_sast_scan_<scope-label>.md` so a subset scan does not silently overwrite a full-SOW report.
11. Save resumable state under `state/`.

## Example Scope Instruction

Examples of valid scope inputs:

```text
Run the selected-project scan only for:
- customer-api
- admin-portal
```

```text
Scan only the folders attached in this chat.
```

## Summary Required At The End

Summarize:

```text
Selected projects scanned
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
