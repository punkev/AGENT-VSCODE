---
name: run-sast-scan
description: Run an endpoint-first SAST scan for the current repo as one app or for all in-scope direct child application folders.
agent: sast-scanner
argument-hint: Optional: say whether this is a single root-project scan or a full multi-project workspace scan.
---

# Run a Full SAST Scan

Run the `sast-scanner` agent for this workspace.

## Scope Rules

- Treat the current workspace root as the scan boundary.
- If the workspace root itself is the application repository, scan it as a single project.
- Otherwise, discover and scan all non-excluded direct child application folders.
- Do not scan `.github/`, `state/`, `reports/`, or root-level documentation files as application code.

## Execution Requirements

1. Determine whether this run is a single root-project scan or a full multi-project workspace scan.
2. Check for an existing checkpoint.
3. Resume only if the saved scope matches the requested scope.
4. Discover in-scope projects.
5. Identify the application or applications in scope.
6. Detect Java Spring, Java Struts, and Node.js frameworks.
7. Discover endpoints first.
8. Trace each endpoint end to end to the database or other sink when applicable.
9. Map authentication and authorization controls.
10. Identify OWASP Top 10 style vulnerabilities plus adjacent application-security issues.
11. Triage findings as `Confirmed`, `Needs Manual Validation`, or `False Positive`.
12. Deduplicate repeated findings within the current scope.
13. For confirmed web-reachable findings, include clickable file links, primary and duplicate locations, Burp Suite-compatible validation request templates, payload examples when relevant, and remediation guidance.
14. Render requests and payloads in fenced code blocks.
15. If the same scan scope was already completed earlier, create a fresh timestamp-suffixed report instead of overwriting the previous report by default.
16. Generate a report under `reports/`.
17. Save state under `state/`.

## Summary Required At The End

Summarize:

```text
Scope mode
Applications identified
Projects scanned
Endpoints discovered
Findings discovered
Confirmed
Needs manual validation
False positives
High-risk endpoints
Report path
Checkpoint status
```
