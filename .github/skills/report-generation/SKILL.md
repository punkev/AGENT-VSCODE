---
name: report-generation
description: Generate a combined markdown SAST report for the current scan scope, including projects, endpoint coverage, findings, and triage results.
---

# Report Generation Skill

## Purpose

Generate one combined markdown report for the current scan scope that captures scope, methodology, endpoint coverage, traced flows, findings, triage outcomes, and cross-project observations.

## Output Path

The final report must be written to:

```text
reports/YYYY-MM-DD_sast_scan.md
```

## Required Report Sections

The report must include:

```md
# SAST Scan Report

## Executive Summary

## Workspace Scope

## Projects Scanned

## Technology Stack Detected

## Scan Methodology

## Checkpoint / Resume Status

## Endpoint Coverage Summary

## Endpoint Coverage Matrix

## High-Risk Endpoint List

## Vulnerability Findings

## Finding Triage Summary

## Shared Vulnerability Pattern Mapping

## Cross-Project Observations

## Data Flow Evidence

## False Positives / Suppressed Findings

## Manual Validation Checklist

## Limitations

## Recommendations

## Appendix A: Project Inventory

## Appendix B: Endpoint Inventory

## Appendix C: File Inventory

## Appendix D: Vulnerability Taxonomy
```

## Required Metrics

The report must include:

- total projects scanned
- total endpoints discovered
- total endpoints fully traced
- total endpoints partially traced
- total endpoints with findings
- total endpoints requiring manual validation
- total unauthenticated endpoints
- total endpoints missing authorization checks
- total findings
- confirmed
- needs manual validation
- false positives
- high-risk endpoints
- shared vulnerable patterns
- remediation recommendations
- limitations

## Reporting Rules

- Generate one combined report for the current scan scope.
- Link findings back to project IDs, endpoint IDs, files, and line anchors.
- Preserve triage uncertainty instead of overstating conclusions.
- Include a clear separation between confirmed findings, needs-manual-validation items, and false positives.
- For confirmed findings, include the primary location, duplicate locations, safe validation request template where relevant, payload examples when relevant, and remediation or countermeasure guidance.
- Keep the report readable for both engineers and security reviewers.
