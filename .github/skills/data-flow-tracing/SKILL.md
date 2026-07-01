---
name: data-flow-tracing
description: Trace request-driven data flows from application entry points to sensitive sinks and record incomplete paths conservatively.
---

# Data Flow Tracing Skill

## Purpose

Trace security-relevant flows from request entry points to sensitive sinks without losing the context of validation, authentication, authorization, or output handling. This skill exists to convert endpoint discovery into evidence-backed source-to-sink reasoning.

## Trace Model

Trace:

```text
request input
-> controller/route/action
-> validation
-> authentication
-> authorization
-> service layer
-> repository/DAO/model
-> database/external/file/command/template/deserialization/redirect sink
-> response
```

## Core Requirements

- Identify source-to-sink paths.
- Identify incomplete flows.
- Mark incomplete flows as:

```text
Needs Manual Validation
```

- Preserve whether the data is:

```text
user-controlled
derived from user-controlled input
trusted server-side value
validated
sanitized
encoded
parameterized
authorization-checked
unknown
```

## Procedure

1. Start from a discovered endpoint or action.
2. Identify every visible request input used by the route, controller, action, middleware, guard, or service.
3. Follow parameter passing, object construction, DTO mapping, entity updates, helper calls, repository calls, and sink invocations.
4. Record where validation or normalization occurs and what it actually constrains.
5. Record where authentication is established.
6. Record where authorization, role, scope, claim, tenancy, or ownership checks happen.
7. Record where the flow terminates:
   - database
   - NoSQL store
   - outbound HTTP
   - file operation
   - command execution
   - template rendering
   - redirect
   - deserialization
   - XML parsing
   - logging
8. Record response behavior, especially where sensitive data is returned or rendered.
9. If a step is dynamic, inferred, or missing from visible code, stop the confident trace there and preserve the uncertainty.

## Incomplete Flow Handling

Mark a flow as `Needs Manual Validation` when:

- route registration is only partially resolved
- service wiring is indirect and not fully visible
- runtime configuration likely changes behavior
- framework conventions hide a key step that is not confirmed in code
- a sink is visible but the exact input path cannot be fully confirmed
- an authZ decision appears external to the repository evidence

## Recommended Flow Record Elements

The calling scanner should preserve at minimum:

- project
- project_id
- endpoint_id
- source_type
- source_location
- route_or_action_location
- validation_evidence
- authentication_evidence
- authorization_evidence
- service_path
- repository_or_model_path
- sink_type
- sink_location
- response_evidence
- data_trust_state
- completeness_status
- manual_review_reason

## Non-Negotiable Rules

- Do not invent source-to-sink continuity.
- Do not claim a sink is reachable from an endpoint without a visible path or a clearly justified partial path.
- Do not treat generic helper usage as a finding without showing how endpoint data reaches it.
- Use `Needs Manual Validation` instead of overstating uncertain exploitability.
