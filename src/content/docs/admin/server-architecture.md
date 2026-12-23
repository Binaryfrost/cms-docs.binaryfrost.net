---
title: Server Architecture
---

SnowCMS uses an MVC structure for server-side code and plugin integrations.

## Request flow

1. **Router** — `src/server/modules/router.ts` registers built-in API routes; route plugins register their own routes on a `Router` mounted under `/c`.
2. **`route()`** — wires a controller method into a `Route` with authentication, authorization, and CSRF middleware.
3. **Controller** — validates/parses request DTOs and passes them to services.
4. **Service** — contains business logic, hooks, and transaction coordination.
5. **Repository / Model** — repositories scope and query database tables and map rows to models.
6. **DTO** — validated data-transfer objects shared by controllers, services, hooks, plugins, and the client library.

## Dependency container

The server builds services and repositories once during startup with provider-backed config. Access them in plugins with `getContainer()`:

```ts
import { getContainer, route, Controller } from '@binaryfrost/snowcms/server';
import { CollectionService } from '@binaryfrost/snowcms/server/services';

const { services } = getContainer();
const collection = await services.collection.getCollection(id);
```

Classes can also be imported directly from the dedicated server subpaths:

- `@binaryfrost/snowcms/server/services`
- `@binaryfrost/snowcms/server/models`
- `@binaryfrost/snowcms/server/providers`
- `@binaryfrost/snowcms/server/repositories`

## DTOs and hooks

Server services and hooks use DTO classes from `@binaryfrost/snowcms-client/dto/*`. Before-hooks receive mutable DTOs; after-hooks receive a read-only proxy created by `ReadOnlyObject`. Throwing from a before-hook rejects the action, except `beforeWebsiteHookCalled`, which ignores thrown errors and requires calling `cancel()` to stop the webhook request. After-hook errors are logged and do not roll back the operation.

## Transactions and ownership

Repositories scope reads/writes by their owning collection/website where possible. Services coordinate multi-record deletes in database transactions and run after-hooks only after the transaction succeeds. External side effects such as S3 cleanup run after the database commit and log cleanup failures without leaving dangling database rows.
