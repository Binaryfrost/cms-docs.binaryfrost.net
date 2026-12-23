---
title: Hooks Reference
---

For instructions on how to register custom hooks, see [Hook Plugins](/admin/plugins/hook-plugins/).

- Before-hooks receive mutable DTOs and can throw an error to cancel the action, except `beforeWebsiteHookCalled` (use `cancel()` instead).
- After-hooks receive read-only proxy objects created with `ReadOnlyObject`. Errors thrown by after-hooks are logged and do not stop the action.
- Hook payload DTOs are exported from `@binaryfrost/snowcms-client/dto/*`.
- Hook execution order is non-deterministic.

## Server and website HTTP hooks

### serverStart

**Payload**: `{ port: number }`

### beforeWebsiteHookCalled

**Payload**: `{ website: WebsiteDTO, collection: CollectionDTO, reason: { reason: WebsiteHookCallReasons, target: { type: WebsiteHookCallTargets, id: string } }, cancel(): void }`

Called before SnowCMS sends a POST request to a website's configured `hook` URL, and before the SSRF check. Call `cancel()` to prevent the request. Throwing from this hook is ignored.

## Media hooks

### beforeMediaCreateHook

**Payload**: `{ media: MediaCreateDTO }`

### afterMediaCreateHook

**Payload**: `{ media: MediaCreateDTO }`

### afterMediaConfirmHook

**Payload**: `{ media: MediaWithUrlsDTO }`

### beforeMediaDeleteHook

**Payload**: `{ media: MediaDTO }`

### afterMediaDeleteHook

**Payload**: `{ media: MediaDTO }`

## Website hooks

For each lifecycle event, before hooks can modify the DTO or throw to reject the action; after hooks are notifications with a read-only DTO.

| Before hook | After hook | Payload |
|---|---|---|
| `beforeWebsiteCreateHook` | `afterWebsiteCreateHook` | `{ website: WebsiteDTO }` |
| `beforeWebsiteModifyHook` | `afterWebsiteModifyHook` | `{ website: WebsiteDTO }` |
| `beforeWebsiteDeleteHook` | `afterWebsiteDeleteHook` | `{ website: WebsiteDTO }` |

## Collection hooks

| Before hook | After hook | Payload |
|---|---|---|
| `beforeCollectionCreateHook` | `afterCollectionCreateHook` | `{ collection: CollectionDTO }` |
| `beforeCollectionModifyHook` | `afterCollectionModifyHook` | `{ collection: CollectionDTO }` |
| `beforeCollectionDeleteHook` | `afterCollectionDeleteHook` | `{ collection: CollectionDTO }` |

## Collection Input hooks

| Before hook | After hook | Payload |
|---|---|---|
| `beforeCollectionInputCreateHook` | `afterCollectionInputCreateHook` | `{ collectionInput: CollectionInputDTO }` |
| `beforeCollectionInputModifyHook` | `afterCollectionInputModifyHook` | `{ collectionInput: CollectionInputDTO }` |
| `beforeCollectionInputDeleteHook` | `afterCollectionInputDeleteHook` | `{ collectionInput: CollectionInputDTO }` |

## Collection Entry hooks

| Before hook | After hook | Payload |
|---|---|---|
| `beforeCollectionEntryCreateHook` | `afterCollectionEntryCreateHook` | `{ collectionEntry: CollectionEntryWithDataDTO }` |
| `beforeCollectionEntryModifyHook` | `afterCollectionEntryModifyHook` | `{ collectionEntry: CollectionEntryWithDataDTO }` |
| `beforeCollectionEntryDeleteHook` | `afterCollectionEntryDeleteHook` | `{ collectionEntry: CollectionEntryWithDataDTO }` |

## Collection Entry Draft hooks

| Before hook | After hook | Payload |
|---|---|---|
| `beforeCollectionEntryDraftCreateHook` | `afterCollectionEntryDraftCreateHook` | `{ collectionEntryDraft: CollectionEntryDraftDTO }` |
| `beforeCollectionEntryDraftModifyHook` | `afterCollectionEntryDraftModifyHook` | `{ collectionEntryDraft: CollectionEntryDraftDTO }` |
| `beforeCollectionEntryDraftDeleteHook` | `afterCollectionEntryDraftDeleteHook` | `{ collectionEntryDraft: CollectionEntryDraftDTO }` |

## Website hook reasons and targets

The `beforeWebsiteHookCalled` payload uses the `WebsiteHookCallReasons` and `WebsiteHookCallTargets` enums exported from `@binaryfrost/snowcms/server`:

- **Reasons**: `COLLECTION_ENTRY_CREATED`, `COLLECTION_ENTRY_MODIFIED`, `COLLECTION_ENTRY_DELETED`, `COLLECTION_INPUT_MODIFIED`, `COLLECTION_INPUT_DELETED`, `COLLECTION_DELETED`
- **Targets**: `COLLECTION`, `COLLECTION_ENTRY`, `COLLECTION_INPUT`
