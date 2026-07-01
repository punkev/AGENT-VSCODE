# Triage Rules

## Confirmed

Use when:

```text
user-controlled input reaches a dangerous sink
endpoint is reachable
required security control is missing or ineffective
impact is clear
evidence is strong
```

Additional guidance:

- The evidence chain should connect the endpoint, input, sink, and missing or ineffective mitigation.
- AuthZ and ownership failures should show a clear gap, not just a suspicion.
- Confirmed findings should capture the primary location, duplicate locations, safe validation request template where relevant, payload examples if helpful, and remediation guidance.

## Needs Manual Validation

Use when:

```text
risk exists but exploitability, reachability, or mitigation depends on runtime behavior, configuration, framework behavior, deployment, or business logic context
```

Additional guidance:

- This is the correct home for incomplete yet meaningful evidence.
- Do not upgrade these findings just to avoid uncertainty.

## False Positive

Use when:

```text
no user-controlled input exists
code is not reachable
finding is in test/mock/generated code only
framework protection fully mitigates the issue
the pattern is safe by construction
```

Additional guidance:

- The scanner should be able to explain why the risk does not apply to the traced path.

## Cross-Cutting Triage Rules

- Reachability matters. Unreachable code should not be treated as a positive finding.
- Trust boundary matters. Server-derived values are not automatically user-controlled.
- Mitigation scope matters. A sanitizer, validator, or guard only counts if it actually covers the traced path.
- Ownership matters. A role check may be insufficient without object-level authorization.
- Runtime dependence matters. If deployment or config could change the answer, use `Needs Manual Validation` rather than overcommitting.
