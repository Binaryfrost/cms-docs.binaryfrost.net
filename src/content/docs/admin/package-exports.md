---
title: Package Exports
---

The NPM modules expose the APIs used to extend and integrate with SnowCMS.

## @binaryfrost/snowcms

This module exports code shared between the client and the server. Not all exports can be used on both sides.

### defineConfig

Helper function to provide types to the main config file.

### defineInputPluginConfig

Helper function to provide types to the Input plugin config file.

### defineInputPlugin

Helper function to provide types to Input plugins.

### Plugin (type)

The plugin type.

### serverInputFetch

As Inputs are shared between the server and client, attempting to access the database
directly breaks the build. To get around that, use this function to send an HTTP request to the server
from itself with the user's auth context.

Pass the Input request context as the first argument, followed by the API path:

```ts
const resp = await serverInputFetch(req, `/api/websites/${req.params.websiteId}/media`);
```

Can only be used on server-side functions on Inputs.

### Input (type)

The Input type.

### ExpressError

A simple error class that allows you to set the HTTP status code (defaults to 400).

### useInputValidator

A hook that registers your validator function, runs it as needed, and returns any errors
either as a string or object, depending on your validation function's return type.

The error returned will be null if there are no errors.

### useSettingsHandler

A hook that handles settings changes and merges the
initial and current settings.

Returns the merged settings and a change function.

## @binaryfrost/snowcms/server

This module exports the core server-side MVC and plugin API.

:::danger
Do not attempt to use this module client-side or in Inputs. Doing so may leak sensitive config to the client.
:::

### Plugin helpers

- `defineHookPluginConfig`
- `defineHookPlugin`
- `defineRoutePluginConfig`
- `defineRoutePlugin`

### Server and config helpers

- `getConfig` — returns the loaded config.
- `db` — returns the Knex database instance.
- `redis` — returns the Redis client.
- `asyncRouteFix` — wraps Express handlers for backward compatibility. Controller methods passed to `route()` are handled automatically and do not need this.

### MVC classes

- `Controller` — base class for request controllers.
- `Service` — base class for business logic and hookable operations.
- `Repository` — base class for database repositories.
- `Model` — base class for database models.
- `Middleware` — base class for middleware.
- `getContainer` — returns the initialized dependency container, including `services`.
- `Container`, `Services` — types for the container and its services.
- `route` — creates a route wired with authentication, authorization, and CSRF middleware.
- `RouteOpts`, `RouteAuthorizeOpts` — option types for `route()`.
- `Route`, `HttpMethod` — route object and HTTP method type.
- `Router` — the router passed to route plugins.

### Website hooks

- `WebsiteHookCallReasons`
- `WebsiteHookCallTargets`

## @binaryfrost/snowcms/server/services

Exports the server service classes:

- `AssetService`
- `CollectionService`
- `CollectionEntryService`
- `CollectionEntryDraftService`
- `CollectionInputService`
- `CacheService`
- `DatabaseTransactionService`
- `EncryptionService`
- `RedisCacheService`
- `SecurityService`
- `TimeService`
- `CookieService`
- `CsrfCookieService`
- `SessionCookieService`
- `SsoCookieService`
- `EmailService`
- `LoginService`
- `PasswordResetService`
- `MediaService`, `IMediaService`
- `DisabledMediaService`
- `S3Service`, `IS3Service`
- `DisabledS3Service`
- `SessionService`
- `SsoService`
- `UserService`
- `UserCacheService`
- `ApiKeyService`
- `WebsiteService`

## @binaryfrost/snowcms/server/models

Exports the server model classes:

- `CollectionEntryDraftModel`
- `CollectionEntryModel`
- `CollectionInputModel`
- `CollectionModel`
- `MediaModel`
- `ApiKeyModel`
- `UserModel`
- `WebsiteModel`

## @binaryfrost/snowcms/server/providers

Exports the config provider classes:

- `AppConfigProvider`
- `ConfigProvider`
- `DatabaseConfigProvider`
- `MediaConfigProvider`
- `SecurityConfigProvider`
- `SmtpConfigProvider`
- `SsoConfigProvider`

## @binaryfrost/snowcms/server/repositories

Exports the server repository classes:

- `CollectionEntryDraftRepository`
- `CollectionEntryRepository`
- `CollectionInputRepository`
- `MediaRepository`
- `ApiKeyRepository`
- `UserRepository`
- `WebsiteRepository`

## @binaryfrost/snowcms-client

The Node.js client library for the SnowCMS API.

### SnowCMSClient (default export)

Creates an API client from the CMS URL, website ID, and API key:

```ts
import SnowCMSClient from '@binaryfrost/snowcms-client';

const client = new SnowCMSClient(cmsUrl, websiteId, apiKey);
```

Methods:

- `getCollectionEntry(collection, entry)` — gets an entry with rendered data.
- `getCollectionEntries(collection, opts?)` — returns a `PaginatedQueryClient` for entry metadata.
- `getCollectionEntriesData(entries)` — fetches rendered entries for the given entry list.

### PaginatedQueryClient

Client helper returned by `getCollectionEntries` for fetching pages.

### PaginatedQueryOpts

Pagination options accepted by client methods.

### DTOs

All DTO classes are exported from `@binaryfrost/snowcms-client` and can also be imported directly from subpaths:

```ts
import CollectionEntryWithRenderedDataDTO from '@binaryfrost/snowcms-client/dto/collection/entry/CollectionEntryWithRenderedDataDTO';
import ReadOnlyObject from '@binaryfrost/snowcms-client/dto/ReadOnlyObject';
```

Each DTO exposes `fromJSON`, `toJSON`, `clone`, and typed getters (and setters where mutation is allowed). `ReadOnlyObject` creates the read-only proxy passed to after-hooks.
