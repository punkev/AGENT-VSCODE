# Report Generation Skill

## Purpose

Generate one combined SOW-level markdown report that captures scope, methodology, endpoint coverage, traced flows, findings, triage outcomes, and cross-project observations.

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

## SOW Scope

## Projects Scanned

## Technology Stack Detected

## Scan Methodology

## Checkpoint / Resume Status

## Endpoint Coverage Summary

## Endpoint Coverage Matrix

## High-Risk Endpoint List

## Vulnerability Findings

## True Positive / False Positive Triage Summary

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
- total endpoints requiring manual review
- total unauthenticated endpoints
- total endpoints missing authorization checks
- total findings
- true positives
- likely true positives
- needs manual review
- likely false positives
- false positives
- high-risk endpoints
- shared vulnerable patterns
- remediation recommendations
- limitations

## Reporting Rules

- Generate one combined report for the whole SOW.
- Link findings back to project IDs, endpoint IDs, files, and line anchors.
- Preserve triage uncertainty instead of overstating conclusions.
- Include a clear separation between confirmed findings, likely findings, manual-review items, false positives, and informational observations.
- Keep the report readable for both engineers and security reviewers.
