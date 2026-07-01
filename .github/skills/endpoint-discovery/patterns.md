# Endpoint Discovery Patterns and Examples

## Spring Boot

### Class-Level And Method-Level Mapping

Resolve the full path by combining class-level and method-level annotations.

```java
@RestController
@RequestMapping("/api/users")
class UserController {
    @GetMapping("/{id}")
    public UserDto getUser(@PathVariable String id) { ... }
}
```

Resolved endpoint:

```text
GET /api/users/{id}
```

### Method-Level `@RequestMapping`

```java
@Controller
@RequestMapping("/admin")
class AdminController {
    @RequestMapping(value = "/jobs", method = RequestMethod.POST)
    public String createJob(...) { ... }
}
```

Resolved endpoint:

```text
POST /admin/jobs
```

### Ambiguous Mapping

If the annotation value is built from unresolved constants:

```java
@RequestMapping(ApiPrefixes.ADMIN)
```

Preserve the endpoint only if the constant is resolvable from visible code. Otherwise mark it as partially resolved with the unresolved symbol noted.

## Spring MVC

### Nested Controller Prefixes

Spring MVC projects often mix `@Controller` with view rendering and JSON endpoints. The resolution logic is the same as Spring Boot: combine visible class-level and method-level mappings.

### Multiple Mappings

If a method has multiple path values:

```java
@GetMapping({"/v1/users", "/users"})
```

Create one endpoint record per resolved route variant unless the scanner's downstream format explicitly supports multi-path entries.

## Struts 1

### `struts-config.xml`

```xml
<action path="/login"
        type="com.example.LoginAction"
        name="loginForm"
        scope="request"
        validate="true"
        input="/login.jsp"/>
```

Resolved action evidence:

```text
Path: /login
Action class: com.example.LoginAction
Form bean: loginForm
```

If no HTTP method restriction is visible, use `UNKNOWN`.

### Action Method Resolution

Map configuration entries to the `execute(...)` method or explicit dispatch methods when the framework configuration shows method selection behavior.

## Struts 2

### `struts.xml`

```xml
<package name="default" namespace="/admin" extends="struts-default">
    <action name="users" class="com.example.AdminUsersAction" method="list">
        <result>/WEB-INF/jsp/admin/users.jsp</result>
    </action>
</package>
```

Resolved action:

```text
Path: /admin/users
Handler: com.example.AdminUsersAction.list
```

### Dynamic Method Invocation Risk

If Struts configuration permits dynamic method invocation or wildcard actions, keep the endpoint record only for paths that are directly evidenced in configuration. Note the wildcard behavior separately as manual-review context.

## Express

### Direct App Routes

```javascript
app.get('/health', healthController.check);
```

Resolved endpoint:

```text
GET /health
```

### Router Prefixes

```javascript
const router = express.Router();
router.post('/:id/reset', adminController.resetUser);
app.use('/api/admin/users', router);
```

Resolved endpoint:

```text
POST /api/admin/users/:id/reset
```

### Nested Routers

```javascript
const usersRouter = express.Router();
const profileRouter = express.Router({ mergeParams: true });

profileRouter.get('/', getProfile);
usersRouter.use('/:userId/profile', profileRouter);
app.use('/api/users', usersRouter);
```

Resolved endpoint:

```text
GET /api/users/:userId/profile/
```

Normalize trailing slashes consistently in downstream reporting, but do not lose the visible structure.

### Ambiguous Dynamic Prefix

```javascript
app.use(API_BASE, router);
```

If `API_BASE` is not resolvable from visible code, record the router as partially resolved rather than inventing the final path.

## NestJS

### Controller Prefix Plus Method Decorator

```typescript
@Controller('users')
export class UsersController {
  @Get(':id')
  getUser(@Param('id') id: string) { ... }
}
```

Resolved endpoint:

```text
GET /users/:id
```

### Route Prefixes Through Modules

If a global prefix or versioning strategy is configured elsewhere, include it only when directly visible and confidently attributable. Otherwise keep the controller-local path and note the unresolved global prefix.

## Generic Route Discovery Rules

### Base Path Resolution

- Combine parent and child prefixes in the order the framework applies them.
- Preserve path parameters such as `{id}` and `:id`.
- Do not normalize away meaningful route segments.

### Nested Router Resolution

- Resolve mounted router chains from the outermost mount to the innermost handler.
- If an intermediate router import or mount target is missing, stop at the last confirmed prefix and mark the endpoint partially resolved.

### Route Prefixes

- Prefer repository-visible values from literals, local constants, imported constants, configuration files, or decorator values.
- Do not infer hidden prefixes from naming conventions alone.

### Ambiguous Dynamic Paths

Examples:

```text
prefix from environment variable
wildcard action mapping
computed string concatenation
reflective dispatch
```

Handle these by preserving the direct evidence, documenting the unresolved component, and routing the endpoint into manual follow-up rather than guesswork.
