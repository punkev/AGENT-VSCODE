---
name: endpoint-discovery
description: Discover HTTP endpoints and action entry points across Spring, Struts, Express, and NestJS projects before deeper SAST analysis.
---

# Endpoint Discovery Skill

## Purpose

Discover application entry points before any vulnerability conclusions are made. This skill is responsible for building an evidence-based endpoint inventory per project and feeding the combined endpoint coverage matrix used by the scanner.

## Supported Frameworks

This skill must discover endpoints from:

### Java Spring

```text
@RequestMapping
@GetMapping
@PostMapping
@PutMapping
@PatchMapping
@DeleteMapping
@RestController
@Controller
```

### Java Struts

```text
struts.xml
struts-config.xml
web.xml
Action classes
Action mappings
ActionSupport classes
```

### Node.js Express

```text
router.get
router.post
router.put
router.patch
router.delete
app.get
app.post
app.put
app.patch
app.delete
```

### Node.js NestJS

```text
@Controller
@Get
@Post
@Put
@Patch
@Delete
```

## Inputs

- The current project root
- Technology detection results
- Framework configuration files
- Route, controller, action, and handler source files
- Existing project identifier from the project inventory

## Output Record Format

Create endpoint inventory records with these fields:

```text
project
project_id
endpoint_id
method
path
framework
controller_or_handler_file
handler_function
line_anchor
input_sources
initial_coverage_status
```

## Required Process

1. Confirm the project framework before applying framework-specific resolution rules.
2. Start from the framework's route or action declarations, not from downstream sinks.
3. Combine base paths and nested mappings where the framework supports them.
4. Capture the file and line anchor where the endpoint evidence is defined.
5. Enumerate visible request input sources such as path variables, query params, request body binding, form parameters, headers, cookies, and uploaded files when evident from the handler signature or framework decorators.
6. Assign endpoint IDs using the project prefix, such as `APP1-EP-001`.
7. Set `initial_coverage_status` to `Discovered` when the route is clearly resolved.
8. If the route is only partially resolved, keep the record, mark it as partially resolved in the notes used by the calling scanner, and preserve why the resolution is incomplete.

## Java Spring Rules

- Discover controllers by locating `@RestController` and `@Controller`.
- Resolve class-level `@RequestMapping` values and combine them with method-level mappings.
- Detect HTTP method-specific annotations first. If only `@RequestMapping` is present, infer the method only when explicitly declared.
- Record handler method names and their containing file path.
- Include `@PathVariable`, `@RequestParam`, `@RequestBody`, and `@ModelAttribute` evidence in `input_sources`.

## Java Struts Rules

- Start from `struts.xml`, `struts-config.xml`, and `web.xml`.
- Resolve action path, namespace, method binding, and action class references.
- Map action declarations to concrete `Action`, `ActionSupport`, or related handler classes.
- If the exact HTTP method is not visible from configuration or code, record the method as `UNKNOWN` instead of guessing.
- Capture form objects, request parameter binding, and OGNL-related input surfaces when visible.

## Node.js Express Rules

- Discover routes from `app.METHOD(...)`, `router.METHOD(...)`, and mounted routers.
- Resolve router prefixes from `app.use(...)` and nested `router.use(...)` calls.
- Record the final method and path only when the mounted prefix can be resolved from visible code.
- If prefixes are dynamic, configuration-driven, or imported from unresolved constants, preserve the endpoint with a partial-resolution note.
- Capture request inputs from handler usage of `req.params`, `req.query`, `req.body`, `req.headers`, `req.cookies`, and uploaded files.

## Node.js NestJS Rules

- Discover controllers via `@Controller`.
- Resolve class-level controller prefixes and method-level decorators such as `@Get`, `@Post`, `@Put`, `@Patch`, and `@Delete`.
- Capture handler function names and parameter decorators such as `@Param`, `@Query`, `@Body`, `@Headers`, `@Req`, and file upload decorators.
- Preserve unresolved controller prefixes or global prefixes as partial-resolution notes when they cannot be confirmed from visible code.

## Partial Resolution Rule

Do not invent endpoints. If a route cannot be fully resolved:

- keep the endpoint candidate only when there is direct evidence that it exists
- mark it as partially resolved
- explain whether the ambiguity is due to dynamic configuration, missing imports, indirect router composition, inheritance, convention-based mapping, or incomplete framework visibility

## Evidence Requirements

- Use repository-visible evidence only.
- Prefer line-anchored references to route declarations.
- Do not infer handler methods that are not tied to a visible route or action mapping.
- Do not merge unrelated route definitions into a single endpoint.
