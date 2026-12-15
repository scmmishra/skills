# Persistence: Core Data, SwiftData and local storage

## Select the storage boundary

Preserve the project's existing engine. `UserDefaults` is for small non-sensitive preferences; Keychain for secrets; files for documents/blobs with explicit protection/backup policy; Core Data or SwiftData for appropriate model persistence; SQLite or an existing database library for custom query/transaction needs. Do not propose a rewrite solely because SwiftData is newer. Clarify durability, offline behavior, multi-process access, migrations, encryption, sync and conflict semantics.

## Core Data stack and confinement

- Inspect `.xcdatamodeld` versions, entity definitions, inverses/delete rules, indexes, uniqueness constraints, code generation settings, store type/location, container configuration and loading errors. Verify which target bundles the model.
- Own a long-lived container at the composition root; inject into features/tests. Configure store descriptions, history/remote-change options and migration before loading. Do not fetch until loading completes; surface a recoverable error instead of silently replacing the database.
- Main-queue `viewContext` serves UI; background contexts serve imports, heavy fetches, processing and writes. Execute context work via its own `perform`/`performAndWait` (avoid blocking the main actor). An enclosing Swift actor alone does not remove Core Data's queue confinement.
- Never transport an `NSManagedObject` from one context or actor to another. Use a permanent object ID or immutable Sendable DTO. Save/obtain permanent IDs before transferring, and ensure the receiver can see the store row; `existingObject(with:)` can fail when deleted or not committed. Do not add unsafe Sendable conformance to managed objects.
- Set context names and transaction authors; configure `automaticallyMergesChangesFromParent` where appropriate and deliberate merge policies. Store-trump vs object-trump is a product decision, not a universal default. Keep user drafts separate where incoming changes must not overwrite unsaved edits.
- In child-parent configurations, saving a child only pushes changes to the parent; the parent must save to reach the persistent store. Prefer simple sibling contexts unless nesting serves a specific editing/transaction need.

## Reads, writes and model design

Use predicates and sort descriptors at the store, fetch limits for actual bounds, fetch batch sizes for large result sets, IDs or dictionary/projection results where appropriate. For counts, use count requests; for aggregates, use supported store expressions. Prefetch relationships only when predictable access would otherwise generate N+1 fetches. Preserve faulting when beneficial; do not assume batch size limits total results. Use stable sorting with a tie-breaker for paging. Use `@FetchRequest`/`NSFetchedResultsController` for live view queries or an explicit snapshot model when isolation/architecture warrants it.

Save after meaningful operations; check changes, avoid one save per imported row, and propagate validation/constraint/store errors. For large imports, chunk transaction sizes, release objects or reset the background context after committing when no pending references are needed. Use context rollback for discarded edits only when that will not discard unrelated changes. Do not ignore errors with `try?` in a critical write path.

Define inverse relationships and deliberate delete rules. Match uniqueness constraints and merge behavior to domain identity (where compatible with chosen sync backend). Validate models and transformations; use secure coding for transformables, not arbitrary insecure archives. Derived attributes update on save; do not assume in-memory edits recompute them immediately. Lifecycle hooks should not cause recursive save loops or irreversible external side effects before commit.

## Bulk operations and history

`NSBatchInsertRequest`, `NSBatchUpdateRequest`, and `NSBatchDeleteRequest` bypass the normal managed object lifecycle. They can skip validation, object-level callbacks and in-memory change tracking. Check relationships, delete-rule restrictions, store support and uniqueness behavior; do not use batch operations when per-object domain effects are required. Execute large batches off the UI context.

Merge returned inserted/updated/deleted IDs into live contexts when suitable, or use a persistent-history pipeline. Automatic merging of ordinary saves is not a complete solution for all store-level operations, extension writes or CloudKit imports.

For persistent history:

1. Configure `NSPersistentHistoryTrackingKey` and remote-change notifications before loading the store, where supported.
2. Observe remote-change notifications; serialize/coalesce processing and fetch history since a persisted per-consumer, per-store token.
3. Apply relevant transaction object-ID changes to the correct context on its queue. Set transaction authors and avoid unnecessary self-merges; do not accidentally filter necessary changes.
4. Advance the token only after successful processing; handle token expiration/store replacement by reconciliation or refetch.
5. Prune history only after all consumers no longer need it, including extensions and mirroring requirements. Avoid indiscriminate time-based deletion that can break lagging consumers.

## Schema migration

Never delete a production SQLite store to recover from a migration error. Identify deployed model versions and inspect version hashes and renaming identifiers. Prefer lightweight migration for compatible changes; verify inferred mapping. For complex transformations, use explicit mappings or staged migration where supported (iOS 17+), with restartable, idempotent stages. Use deferred migration only when supported and plan safe completion. Avoid incompatible changes to live CloudKit schemas.

Test from a real fixture of every supported upgrade path, using a temporary SQLite store rather than only an in-memory store. Verify row counts, identity, relationships, transformations, uniqueness, data availability during upgrade, low-disk/interruption behavior and reopening the migrated store. If copying fixtures, account for SQLite WAL/SHM or use a properly closed/exported store. Keep original data safe and document recovery strategy.

## CloudKit and offline sync

Use `NSPersistentCloudKitContainer` when appropriate to the existing model and product. Check entitlements, container identifier, environment, push/background capabilities and CloudKit-compatible model constraints (for example, avoid uniqueness constraints and required relationships where unsupported). Initialize schema in development only and promote compatible additive schema changes to production. Production record schema changes are constrained; do not assume destructive changes are reversible.

Local writes can succeed before cloud sync completes. Treat sync as asynchronous and eventually consistent. Monitor import/export events, account status, network errors and pending state; design for multiple devices, edits while offline, conflict policy, account change and deletion. Avoid assuming a successful save means all devices have updated. Do not log private record payloads.

## SwiftData (iOS 17+)

Use `@Model`, `ModelContainer`, `ModelContext`, `@Query` and versioned schemas/migration plans where appropriate. Main SwiftUI environment context is main-actor-bound. Isolate background model work in a suitable `@ModelActor` or context owner; do not assume actor creation automatically moves all work away from the main actor. Pass `PersistentIdentifier` or Sendable snapshots, not live model instances, and resolve inside the owning context. Verify identifier persistence/visibility before transferring newly inserted data.

Make autosave versus explicit `save()` intentional, especially when reporting operation success or handling user edits. Keep uniqueness, relationships, delete rules, CloudKit constraints, query cost and migration compatibility explicit. Gate newer SwiftData features individually. For tests use isolated in-memory `ModelConfiguration` for fast model tests and actual temporary on-disk stores for migration, durability and storage behavior.

## Debugging and tests

Use Core Data concurrency debugging (`-com.apple.CoreData.ConcurrencyDebug 1`), SQL logging (`-com.apple.CoreData.SQLDebug 1`) and Instruments in diagnostic builds; never leave verbose data logging enabled in production. Reuse the managed object model instance where needed to avoid ambiguous entity class mappings in parallel tests. Separate each test's contexts/store/temporary directory. Test conflicts, failed saves, batch merge propagation, persistent-history tokens, migration, and realistic sync scenarios. See `testing.md` and `performance.md`.
