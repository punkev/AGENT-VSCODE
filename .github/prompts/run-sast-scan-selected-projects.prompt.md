---
name: run-sast-scan-selected-projects
description: Run an endpoint-first SAST scan for only the selected direct child application folders in the current workspace.
agent: sast-scanner
argument-hint: List the direct child folders to scan.
---

# Run a Selected-Projects SAST Scan

Run the `sast-scanner` agent for this workspace, but only for the direct child application folders explicitly named or attached in this chat.

## Scope Rules

- Treat the current workspace root as the scan boundary.
- Restrict the scan to only the named or attached direct child application folders.
- Do not scan any other sibling project folders.
- Do not scan `.github/`, `state/`, `reports/`, or root-level documentation files as application code.

## Scope Validation

- Identify the exact direct child folders named or attached in chat.
- If any named folder is not a direct child folder of the current workspace root, stop and explain the mismatch instead of guessing.

## Execution Requirements

1. Set scope mode to `selected_direct_child_projects`.
2. Check for an existing checkpoint.
3. Resume only if the saved scope matches the exact selected folder set.
4. If the scope does not match, start a fresh scoped scan.
5. Identify the applications in the selected folders only.
6. Discover endpoints in the selected folders only.
7. Trace each endpoint end to end to the database or other sink when applicable.
8. Map authentication and authorization controls.
9. Identify OWASP Top 10 style vulnerabilities plus adjacent application-security issues.
10. Triage findings as `Confirmed`, `Needs Manual Validation`, or `False Positive`.
11. Deduplicate findings across the selected folders only.
12. For confirmed web-reachable findings, include clickable file links, primary and duplicate locations, Burp Suite-compatible validation request templates, payload examples when relevant, and remediation guidance.
13. Render requests and payloads in fenced code blocks.
14. If the same scan scope was already completed earlier, create a fresh timestamp-suffixed report instead of overwriting the previous report by default.
15. Generate a scope-specific report under `reports/`.
16. Save state under `state/`.

## Summary Required At The End

Summarize:

```text
Scope mode
Applications identified
Selected projects scanned
Endpoints discovered
Findings discovered
Confirmed
Needs manual validation
False positives
High-risk endpoints
Report path
Checkpoint status
```
