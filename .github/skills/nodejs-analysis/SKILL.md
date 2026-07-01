---
name: nodejs-analysis
description: Analyze Express and NestJS applications with endpoint-first source-to-sink tracing and security control mapping.
---

# Node.js Analysis Skill

## Purpose

Analyze Node.js web applications using endpoint-first reasoning for Express and NestJS projects. Trace request data through middleware, guards, services, models, and sinks so findings stay grounded in actual reachable flows.

## Coverage

This skill covers:

```text
Express
NestJS
routes
controllers
middleware
guards
services
models
Sequelize
Prisma
Mongoose
Knex
raw SQL
JWT/session middleware
child_process
fs operations
axios/fetch/request
template rendering
redirects
configuration files
package.json
```

## Trace Model

Trace:

```text
req.params
req.query
req.body
req.headers
req.cookies
uploaded files
JWT claims
session values
-> route/controller
-> middleware/guard
-> service
-> model/database/sink
-> response
```

## Core Procedure

1. Start from a discovered route or controller method.
2. Identify all visible request input sources used by the handler or middleware chain.
3. Resolve middleware or guard enforcement in route order.
4. Trace into services, helpers, and model layers.
5. Identify ORM use and raw sink usage.
6. Capture output behaviors such as template rendering, redirects, JSON serialization, file writes, or outbound requests.
7. Record uncertainty rather than guessing when dynamic module loading or framework registration hides a step.

## Key Artifacts To Inspect

- `package.json`
- `app.js`
- `server.js`
- route modules
- controller modules
- middleware
- NestJS guards and interceptors
- service classes
- model definitions
- ORM configuration
- auth middleware
- session handling
- environment and config loading

## Vulnerability Checks

Check for Node-specific evidence related to:

```text
SQL injection
NoSQL injection
IDOR/BOLA
missing authorization
mass assignment
SSRF
path traversal
command injection
SSTI/template injection
open redirect
insecure deserialization
prototype pollution
hardcoded secrets
weak crypto
JWT/session issues
CORS issues
sensitive logging
```

## Analysis Guidance

- For Express, preserve middleware order because authentication and authorization are often route-chain dependent.
- For NestJS, inspect guards, decorators, pipes, and interceptors applied at method, controller, and global scope.
- Distinguish ORM-safe parameter binding from raw query execution or dangerous operator injection.
- Verify ownership and tenancy checks explicitly for resource access endpoints.
- When route prefixes or module wiring are dynamic and unresolved, keep a partial flow and mark it for manual review.

## Output Expectations

For each traced flow or finding candidate, preserve:

- project and endpoint identifier
- route or controller evidence
- request sources
- middleware or guard path
- authN and authZ evidence
- service and model path
- sink evidence
- response behavior
- uncertainty notes
