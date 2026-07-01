# Struts Analysis Patterns

## Configuration Files

Start with:

- `struts.xml`
- `struts-config.xml`
- `web.xml`

These files often define namespace, action path, form binding, validation, interceptors, and result routing. Build the endpoint map from configuration first, then confirm the corresponding action code.

## `Action`

Inspect classic Struts action classes for:

- `execute(...)`
- dispatch methods
- request parameter extraction
- session usage
- service invocations
- DAO access

True-positive indicator:

- action code directly uses request values in a sink or performs privileged operations without authZ checks

False-positive indicator:

- action delegates into service code that enforces both input safety and ownership checks

## `ActionForm`

Inspect for:

- bound input fields
- validation hooks
- reset behavior
- mass-assignment style binding risk

Risk pattern:

- sensitive fields become bindable from request data without explicit allow-listing

## `ActionSupport`

In Struts 2, inspect action methods inherited from or built on `ActionSupport`. Confirm:

- which method is invoked
- what parameters are bound
- whether validation or interceptors run first

## Interceptors

Inspect interceptor stacks for:

- authentication enforcement
- authorization enforcement
- parameter filtering
- upload handling
- logging
- exception mapping

True-positive indicator:

- interceptor configuration omits auth controls for an admin namespace or action pattern

False-positive indicator:

- the action is demonstrably covered by a restrictive interceptor stack and the action code does not bypass it

## Validators

Inspect XML validators, annotation-based validation, and manual guards. Validation helps with input quality but is not a substitute for authZ, parameterization, encoding, or output safety.

## OGNL

Review OGNL use carefully:

- parameter binding
- expression evaluation
- dynamic method invocation
- tag attribute evaluation

Risk patterns:

- unsafe expression evaluation
- untrusted input influencing OGNL paths or expressions

## JSPs

Inspect JSPs for:

- unescaped output
- hidden field trust assumptions
- admin-only actions exposed via UI without server-side enforcement
- direct display of stack traces or sensitive data

## Redirects And Forwards

Inspect:

- dynamic redirect targets
- forwards selected from user input
- path manipulation into internal resources

Risk patterns:

- open redirect
- path traversal into protected views

## Parameter Binding

Trace how request parameters bind into:

- action fields
- form beans
- nested objects
- collection properties

Risk patterns:

- mass assignment
- indirect object selection without ownership validation

## Service Calls

Map action methods to service calls and confirm whether real authZ is enforced in the service layer. In legacy Struts applications, the controller tier may be thin and the service layer may contain the decisive security logic.

## DAO / Database Calls

Inspect:

- raw JDBC
- hand-built SQL
- ORM wrappers
- mapper layers

True-positive indicator:

- user input influences SQL, HQL, or dynamic clause text without safe binding

False-positive indicator:

- parameterized DAO code receives validated values and the dangerous pattern is only superficial

## Practical Triage Notes

Escalate when:

- the mapped action is reachable
- input is user-controlled
- the sink is dangerous or the access control is missing
- evidence spans config, action, and sink

Downgrade when:

- action code is unreachable
- the route is disabled by config
- strong interceptor and service-layer controls are visible
- the pattern occurs only in test, mock, or generated content
