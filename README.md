# Wendesk Multi-Tenant Framework

Reference patterns and small TypeScript building blocks for tenant-aware SaaS applications.

> **Status:** Educational starter framework, not a certified or production-ready security boundary. Perform an independent security review before using these patterns with real tenant data.

## The problem

Multi-tenant systems must consistently scope data access, background jobs, cache keys, audit events and authorization decisions to the active tenant. A missing tenant predicate in one query can become a cross-tenant data exposure.

This repository demonstrates explicit tenant context propagation and tenant-scoped resource identifiers. It is intentionally framework- and database-agnostic.

## Included starter patterns

- Validated tenant identifiers.
- Explicit tenant context objects.
- Tenant-scoped cache key construction.
- Tenant-aware repository interfaces.
- Authorization boundary examples and test cases to extend.

## Quick example

```ts
import { createTenantContext, tenantCacheKey } from "./src/index.js";

const context = createTenantContext({
  tenantId: "acme",
  actorId: "user-42",
  requestId: "req-123"
});

const key = tenantCacheKey(context, "customer", "cust-9");
// tenant:acme:customer:cust-9
```

## Non-negotiable security rules

1. Resolve tenant identity from a trusted, authenticated server-side context—not an arbitrary client-supplied header alone.
2. Enforce tenant scope in every database read, write, update and delete.
3. Include tenant identity in cache keys, job payloads, object-storage paths and audit events.
4. Re-check authorization at the resource boundary; possession of an ID is not authorization.
5. Test cross-tenant access attempts, including bulk operations and background workers.
6. Treat tenant context as immutable for the lifetime of a request or job.

## Important limitations

The sample code does not implement authentication, database row-level security, encryption, authorization policy evaluation or distributed context propagation. Those controls must be implemented and reviewed in the host application.

## Development

Requires Node.js 20+ and TypeScript 5.4+. Source examples are dependency-light and intended to be integrated into your own tested application.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Security-sensitive changes should include threat-model notes and negative tests.

## License

Apache-2.0. See [LICENSE](LICENSE).

Maintained by the Wendesk team: https://github.com/wendesk
