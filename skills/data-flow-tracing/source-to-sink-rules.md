# Source-to-Sink Rules for Java and Node.js

## Common Sources

Track these request or identity-derived sources:

```text
path parameters
query parameters
request body
headers
cookies
uploaded files
session values
JWT claims
form parameters
multipart fields
```

## Sink Evaluation Rules

Use the following guidance for both Java and Node.js codebases.

| Sink | Why It Matters | True-Positive Indicators | False-Positive Indicators | Common Mitigations | Evidence Required |
|---|---|---|---|---|---|
| SQL queries | User-controlled data in SQL can change query structure or scope. | concatenated SQL, unsafe raw query APIs, untrusted dynamic clauses | prepared statements, named parameters, safe query builders, trusted fixed clauses | parameterization, allow-listed dynamic clauses, typed query builders | endpoint source, query construction site, binding behavior, reachable call path |
| NoSQL queries | Untrusted objects can alter filters, operators, or aggregation behavior. | user-controlled JSON passed into query object, dangerous operators like `$where` or regex from request | explicit allow-listing of fields and operators, sanitized object construction | schema validation, operator allow-listing, safe query builders | endpoint source, model query construction, operator handling |
| LDAP queries | Untrusted directory filters can expand searches or bypass intended constraints. | string-built LDAP filters from request data | safe encoder or library escaping, fixed filters with bound values | escaping, safe filter construction, allow-listed attributes | endpoint source, filter construction, escaping evidence |
| XPath queries | Untrusted XML query fragments can change XML data selection. | concatenated XPath from request inputs | static XPath with safe variable binding or fixed selection logic | safe APIs, input constraints, fixed expressions | endpoint source, XPath construction site, parser usage |
| command execution | User-controlled command or argument data can trigger OS command injection. | `exec` or shell command strings built from request data, `ProcessBuilder` with unsafe composition | fixed command with strict allow-listed arguments and no shell interpretation | avoid shell, use allow-lists, pass arguments separately, least privilege | endpoint source, command construction, runtime invocation |
| file operations | User input can cause path traversal, arbitrary read/write, or unsafe extraction. | untrusted paths in read/write/delete, upload destination from request, archive extraction without normalization | normalized safe base path, allow-listed filenames, storage abstraction | canonicalization, base-directory enforcement, safe upload handling | endpoint source, path construction, file operation location |
| outbound HTTP calls | User-influenced URLs can enable SSRF or token leakage to attacker-controlled hosts. | request data flows into URL, host, or target selection; privileged headers forwarded | fixed allow-listed hosts, safe URL builder with host restrictions | allow-lists, URL parsing and validation, egress restrictions | endpoint source, client call site, host selection logic |
| template rendering | Untrusted template names or unescaped output can lead to SSTI or XSS. | dynamic template name from request, unsafe rendering context, raw HTML output without encoding | fixed template names, auto-escaping, explicit encoding | output encoding, safe templating, fixed view selection | endpoint source, render call, encoding or template selection evidence |
| redirects | User-controlled redirect targets can create open redirect or access bypass issues. | redirect target taken from request without validation | fixed routes, allow-listed destinations, same-origin enforcement | allow-lists, origin checks, tokenized return paths | endpoint source, redirect construction, validation logic |
| deserialization | Untrusted serialized content can trigger gadget execution or unsafe object state. | attacker-controlled serialized bytes or type metadata reaches deserializer | safe data formats, trusted-only sources, hardened deserializer config | avoid unsafe serialization, restrict types, integrity checks | endpoint source, deserializer call, accepted content format |
| XML parsing | XML parsers can enable XXE, SSRF, or parser abuse when unsafe features are enabled. | untrusted XML input parsed with external entities or unsafe defaults | secure parser configuration, trusted XML only | disable external entities, secure parser settings | endpoint source, parser config, XML load call |
| logging sensitive data | Sensitive request or identity data in logs can create data exposure. | passwords, tokens, PII, secrets, or full objects logged from request paths | redacted or structured logging that omits sensitive fields | redaction, structured logging, field suppression | endpoint source, logging statement, data classification context |
| object binding / entity updates | Broad request binding can overwrite protected fields or trust client-controlled attributes. | mass assignment into entities, DTO-to-entity copy without field allow-listing | DTO allow-listing, explicit field mapping, server-owned field overrides | allow-listed mapping, server-side ownership and status enforcement | endpoint source, binding code, entity update path |
| email / SMS / webhook sending | User-influenced destinations or payloads may cause abuse, data exfiltration, or phishing paths. | untrusted recipient or webhook target, sensitive data sent from user-controlled flow | fixed recipient scope, allow-listed webhook hosts, approval gates | destination validation, allow-lists, data minimization | endpoint source, send call, destination control evidence |
| cache keys | Untrusted key material can cause cache poisoning or cross-user data confusion. | cache keys built from partially controlled inputs without tenancy scoping | scoped keys include user or tenant context and safe normalization | key namespacing, normalization, tenancy scoping | endpoint source, key construction, cache usage site |
| authorization decisions | User-controlled values in authZ checks can create privilege bypass or IDOR. | relying on request-provided role, tenant, owner, or approval flag | server-derived principal context, repository-scoped ownership checks | server-side authZ, ownership validation, claim verification | endpoint source, decision logic, trusted identity source evidence |

## Practical Rules

- The source alone is not a finding. The sink alone is not a finding. The path between them is the key.
- A mitigation only counts when it is visible and applies to the exact path being analyzed.
- When multiple sources influence a sink, capture all material inputs but make the reachability story easy to follow.
