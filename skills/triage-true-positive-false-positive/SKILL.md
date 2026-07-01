# True Positive / False Positive Triage Skill

## Purpose

Triage candidate findings consistently and conservatively so final reports distinguish strong findings from uncertain patterns, mitigated code, and contextual observations.

## Allowed Classifications

Classify each finding candidate as exactly one of:

```text
True Positive
Likely True Positive
Potential / Needs Manual Review
Likely False Positive
False Positive
Informational
```

## Required Triage Record

Each triage record must include:

```text
finding_id
title
severity
confidence
classification
affected_project
affected_endpoint_ids
affected_files
source_to_sink_path
evidence
why_true_positive
why_false_positive_or_uncertain
false_positive_checks_performed
recommended_fix
manual_validation_steps
```

## Required Checks

The agent must explicitly check:

```text
reachability from endpoint
user-controlled input
source-to-sink continuity
existing validation
existing sanitization
output encoding
query parameterization
authentication controls
authorization controls
ownership checks
role checks
scope checks
framework-level protections
environment/config requirements
test/mock/generated code status
dead code likelihood
```

## Procedure

1. Start from the candidate finding record and linked endpoint coverage entry.
2. Reconfirm the endpoint is in scope and reachable.
3. Reconfirm whether the input is user-controlled or server-trusted.
4. Reconfirm whether the source-to-sink path is complete or partial.
5. Check whether visible mitigations apply to the exact path:
   - validation
   - sanitization
   - encoding
   - parameterization
   - authN
   - authZ
   - ownership
   - scopes
   - framework defaults
6. Check whether deployment or runtime context is still required.
7. Select the most conservative supported classification that matches the evidence.
8. Provide remediation and manual validation notes without overstating certainty.

## Triage Principles

- Strong evidence and clear impact justify stronger classifications.
- Missing runtime context should lower certainty, not increase it.
- Framework protections count only when they clearly apply to the traced path.
- Test, mock, demo, or generated-only patterns should not be treated as exploitable production findings.
- Informational issues can still matter for security posture and should be clearly labeled as such.
