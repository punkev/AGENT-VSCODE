# Spring Analysis Patterns

## Endpoint Annotations

Inspect:

- `@RestController`
- `@Controller`
- `@RequestMapping`
- `@GetMapping`
- `@PostMapping`
- `@PutMapping`
- `@PatchMapping`
- `@DeleteMapping`

True-positive indicator:

- a reachable handler exposes a sensitive action without visible authN or authZ controls

False-positive indicator:

- the route exists but is shielded by visible global security rules plus method-level or ownership enforcement

## Request Input Annotations

Inspect:

- `@PathVariable`
- `@RequestParam`
- `@RequestBody`
- `@ModelAttribute`
- raw `HttpServletRequest` access
- multipart upload handling

True-positive indicator:

- user-controlled input flows from these sources into a sink without validation or context-appropriate defenses

False-positive indicator:

- inputs are constrained by strong validation and the downstream sink uses safe APIs, such as parameterized queries or encoded output

## Validation Annotations And Checks

Inspect:

- `@Valid`
- `@Validated`
- Bean Validation annotations like `@NotNull`, `@Size`, `@Pattern`
- custom validators
- controller or service guard clauses

Validation can reduce risk but does not automatically eliminate injection or authorization issues. Record what it actually enforces.

## Service Injection

Common patterns:

```java
private final UserService userService;

@Autowired
private UserService userService;
```

Use the injected service as the next hop in the trace. Confirm whether security-sensitive decisions happen in the controller or deeper in the service layer.

## Repository Calls

Inspect:

- Spring Data repositories
- custom repository implementations
- `JdbcTemplate`
- `NamedParameterJdbcTemplate`
- `EntityManager`
- Hibernate session APIs
- native SQL queries

True-positive indicator:

- string concatenation or unsafe query construction using user-controlled input

False-positive indicator:

- parameterized repository calls where user input is bound safely and no unsafe dynamic clause building is present

## Spring Security Configuration

Inspect:

- `SecurityFilterChain`
- `WebSecurityConfigurerAdapter`
- `HttpSecurity` rules
- request matcher policies
- CORS settings
- CSRF settings
- session management
- JWT or OAuth resource server config

True-positive indicator:

- sensitive routes are excluded from authN or authZ due to permissive request matchers

False-positive indicator:

- the route is covered by specific authenticated and role-restricted matchers consistent with the endpoint purpose

## Method-Level Security

Inspect:

- `@PreAuthorize`
- `@PostAuthorize`
- `@Secured`
- `@RolesAllowed`

Do not stop at annotation presence alone. Confirm that the protected method is the one actually reached from the endpoint and that the expression enforces the needed rule.

## Object Ownership Checks

Look for:

- user ID comparison against resource owner
- tenant ID comparison
- claim-to-record matching
- repository lookup scoped by principal identity

True-positive indicator:

- role-based access exists, but no object-level ownership check protects user-specific resources

False-positive indicator:

- repository or service code scopes every query or update to the authenticated principal or tenant

## Database Sinks

Inspect:

- concatenated SQL
- JPQL/HQL built from strings
- native queries
- dynamic sort or filter fragments
- MyBatis `${...}` substitution

## External HTTP Sinks

Inspect:

- `RestTemplate`
- `WebClient`
- Apache HTTP clients
- OkHttp

Risk patterns:

- SSRF from user-controlled URLs
- token forwarding to attacker-controlled hosts

## File Sinks

Inspect:

- `Files.*`
- `Paths.get(...)`
- `new File(...)`
- upload destinations
- archive extraction

Risk patterns:

- path traversal
- arbitrary overwrite
- unsafe temp file handling

## Command Execution Sinks

Inspect:

- `Runtime.getRuntime().exec(...)`
- `ProcessBuilder`

Risk patterns:

- user-controlled command strings
- shell invocation with concatenated arguments

## Template Sinks

Inspect:

- Thymeleaf model rendering
- JSP expression usage
- dynamically selected view names

Risk patterns:

- server-side template injection
- unencoded output leading to XSS

## Redirect Sinks

Inspect:

- `redirect:` return values
- `sendRedirect(...)`

Risk patterns:

- user-controlled redirect targets without allow-listing or origin validation

## Deserialization Sinks

Inspect:

- Java serialization
- Jackson polymorphic typing
- XML decoders
- object mappers with dangerous type handling

Risk patterns:

- attacker-influenced serialized content or type metadata

## Practical Triage Notes

Escalate when:

- input is user-controlled
- the endpoint is reachable
- the sink is dangerous
- required security controls are absent or ineffective

De-escalate when:

- the path is unreachable
- user input never reaches the sink
- framework protection fully covers the case
- safe-by-construction APIs are used correctly
