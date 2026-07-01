# Triage Rules

## True Positive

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

## Likely True Positive

Use when:

```text
strong source-to-sink path exists
mitigation is absent or unclear
some runtime context is missing
```

Additional guidance:

- There is substantial code evidence of risk, but one assumption still depends on runtime config, deployment, or a partially inferred framework behavior.

## Potential / Needs Manual Review

Use when:

```text
risk exists but exploitability depends on runtime behavior, configuration, framework behavior, deployment, or business logic context
```

Additional guidance:

- This is the correct home for incomplete yet meaningful evidence.
- Do not upgrade these findings just to avoid uncertainty.

## Likely False Positive

Use when:

```text
dangerous API exists but data appears trusted, validated, sanitized, parameterized, encoded, or unreachable
```

Additional guidance:

- There is a plausible reason the pattern is safe, but the evidence is not strong enough to dismiss it completely.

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

## Informational

Use when:

```text
the issue is useful security context but does not represent a directly exploitable vulnerability
```

Additional guidance:

- Examples include project-level hardening notes, defense-in-depth opportunities, or environment-sensitive observations with low direct exploitability.

## Cross-Cutting Triage Rules

- Reachability matters. Unreachable code should not be treated as a positive finding.
- Trust boundary matters. Server-derived values are not automatically user-controlled.
- Mitigation scope matters. A sanitizer, validator, or guard only counts if it actually covers the traced path.
- Ownership matters. A role check may be insufficient without object-level authorization.
- Runtime dependence matters. If deployment or config could change the answer, use manual review rather than overcommitting.
