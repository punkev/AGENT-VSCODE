---
name: java-spring-struts-analysis
description: Analyze Java Spring Boot, Spring MVC, Struts 1, and Struts 2 applications with endpoint-first source-to-sink tracing.
---

# Java Spring and Struts Analysis Skill

## Purpose

Analyze Java web applications with an endpoint-first, source-to-sink methodology that supports Spring Boot, Spring MVC, Struts 1, and Struts 2. The goal is to trace how request data moves through security controls and business logic into repositories, databases, templates, files, commands, outbound calls, or other sensitive sinks.

## Coverage

This skill covers:

```text
Spring Boot
Spring MVC
Struts 1
Struts 2
controllers
actions
filters
interceptors
security configuration
services
repositories
DAO classes
JPA
Hibernate
JdbcTemplate
EntityManager
MyBatis
JSPs
Thymeleaf templates
configuration files
```

## Trace Model

Trace the following path wherever possible:

```text
request input
-> controller/action
-> validation
-> authentication
-> authorization
-> service
-> repository/DAO
-> database/sensitive sink
-> response
```

## Core Procedure

1. Start from a discovered endpoint or Struts action.
2. Identify request inputs:
   - `@PathVariable`
   - `@RequestParam`
   - `@RequestBody`
   - `@ModelAttribute`
   - servlet request access
   - form beans
   - OGNL-bound values
3. Locate validation:
   - Bean Validation annotations
   - custom validators
   - Struts validators
   - manual checks in controller, action, or service code
4. Locate authentication controls:
   - Spring Security configuration
   - filters
   - interceptors
   - session checks
   - SSO integration code
5. Locate authorization controls:
   - `@PreAuthorize`
   - `@PostAuthorize`
   - `@Secured`
   - `@RolesAllowed`
   - ownership or tenancy checks in service methods
   - Struts interceptors or custom ACL logic
6. Trace service-to-repository flow.
7. Identify database queries, external requests, template rendering, redirects, file access, XML parsing, deserialization, or command execution.
8. Record evidence and uncertainty explicitly.

## Key Artifacts To Inspect

- Controller classes
- Action classes
- `SecurityFilterChain` and related config
- `WebSecurityConfigurerAdapter` in legacy Spring code
- `OncePerRequestFilter`
- `HandlerInterceptor`
- service classes
- repositories and DAOs
- `JdbcTemplate` usage
- `EntityManager` usage
- JPA repository interfaces plus custom implementations
- Hibernate or JPQL query builders
- MyBatis mapper XML and annotations
- `application.properties`
- `application.yml`
- `web.xml`
- `struts.xml`
- `struts-config.xml`
- JSPs and Thymeleaf templates

## Vulnerability Checks

Check for Java-specific evidence related to:

```text
SQL injection
JPQL/HQL injection
MyBatis injection
IDOR/BOLA
missing authorization
mass assignment
XXE
SSRF
path traversal
command injection
SSTI/template injection
insecure deserialization
hardcoded secrets
weak crypto
JWT/session issues
CORS/security config issues
sensitive logging
```

## Analysis Guidance

- Favor endpoint reachability over isolated sink matches.
- Distinguish framework defaults from project-specific overrides.
- Treat annotation presence as evidence only when it is actually applied to the reachable path.
- Look for object ownership checks beyond coarse role checks, especially in read, update, delete, and export flows.
- For Struts, be careful with indirect action dispatch, wildcard mappings, and OGNL behavior.
- When dynamic behavior prevents a confident trace, capture the partial flow and mark it for manual review.

## Output Expectations

For each traced flow or finding candidate, preserve:

- project and endpoint identifier
- controller or action evidence
- input source
- validation evidence
- authN evidence
- authZ evidence
- service and DAO path
- sink evidence
- response behavior
- uncertainty notes
