# Express and NestJS Analysis Patterns

## Route Definitions

Inspect:

- `app.get`, `app.post`, `app.put`, `app.patch`, `app.delete`
- `router.get`, `router.post`, `router.put`, `router.patch`, `router.delete`
- NestJS `@Controller`, `@Get`, `@Post`, `@Put`, `@Patch`, `@Delete`

True-positive indicator:

- a sensitive route reaches a dangerous sink or privileged action without visible authZ

False-positive indicator:

- the route is covered by middleware or guards that enforce the necessary policy and the sink usage is safe

## Nested Routers

Resolve mounted prefixes through:

- `app.use('/prefix', router)`
- `router.use('/child', childRouter)`
- module-level route registration

Risk comes from missing middleware on a mounted router or misapplied auth middleware order.

## Route Prefixes

Inspect:

- literal prefixes
- imported constants
- framework config
- NestJS global prefixes where visible

Do not invent unresolved prefixes from environment variables or startup code that is not available.

## Middleware

Inspect middleware for:

- JWT verification
- session enforcement
- role checks
- ownership checks
- body parsing
- upload handling
- logging

True-positive indicator:

- middleware exists globally but is bypassed on a sensitive route or mounted after the route registration

False-positive indicator:

- middleware order is correct and guards or route-local checks enforce access consistently

## Guards

NestJS guards often carry the real authZ logic. Inspect:

- `@UseGuards`
- custom guard classes
- role decorators read by guards
- claim or scope checks

Confirm that the guard is actually applied to the reachable method or controller.

## Decorators

Inspect parameter and metadata decorators such as:

- `@Param`
- `@Query`
- `@Body`
- `@Headers`
- `@Req`
- `@Res`
- `@UploadedFile`
- `@UploadedFiles`

These decorators help identify user-controlled input sources and upload paths.

## Request Input Sources

Track:

- `req.params`
- `req.query`
- `req.body`
- `req.headers`
- `req.cookies`
- uploaded file metadata and file content
- JWT claims
- session values

## Service Calls

Follow route handlers into:

- service modules
- helper modules
- repository modules
- ORM abstractions

Look for business logic authorization in services, not just middleware or decorators.

## ORM / Database Calls

Inspect:

- Sequelize query builders and raw queries
- Prisma client calls and raw SQL helpers
- Mongoose model queries and operator construction
- Knex query building and raw SQL
- direct driver usage

True-positive indicator:

- user input reaches raw SQL, unsafe filter objects, or operator-controlled NoSQL queries

False-positive indicator:

- safe ORM APIs are used correctly and the dangerous pattern is only superficial

## Raw SQL Sinks

Risk patterns:

- template literals or string concatenation in SQL
- dynamic ORDER BY or WHERE fragments from user input

## NoSQL Sinks

Risk patterns:

- passing user-controlled JSON directly into Mongo query filters
- allowing `$where`, regex, or operator objects from request bodies

## Command Sinks

Inspect:

- `child_process.exec`
- `child_process.execSync`
- `child_process.spawn` with shell usage

Risk patterns:

- command strings built from user input

## File Sinks

Inspect:

- `fs.readFile`
- `fs.writeFile`
- `fs.createReadStream`
- path joins
- upload storage destinations

Risk patterns:

- path traversal
- arbitrary overwrite
- unsafe file exposure

## HTTP Client Sinks

Inspect:

- `axios`
- `fetch`
- `request`
- `http` and `https` clients

Risk patterns:

- SSRF
- trust boundary crossing with attacker-influenced URLs

## Template Sinks

Inspect:

- view engines
- template selection
- data passed into rendering

Risk patterns:

- server-side template injection
- reflected or stored XSS due to missing encoding

## Redirect Sinks

Inspect:

- `res.redirect(...)`
- NestJS redirect decorators or response helpers

Risk patterns:

- open redirect from user-controlled destination values

## Practical Triage Notes

Escalate when:

- the route is reachable
- user input is controllable
- the sink is dangerous
- the missing control is clear

Downgrade when:

- the route is dead or test-only
- middleware or guards fully mitigate the case
- the input is trusted and never user-controlled
- the ORM or framework provides a safe construction that is used correctly
