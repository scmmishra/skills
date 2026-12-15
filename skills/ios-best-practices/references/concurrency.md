# Swift concurrency in iOS

## Establish the execution model

Inspect effective Swift language mode, strictness, default actor isolation and upcoming features for each affected target. Swift 6.2's caller-isolation behavior for nonisolated async functions and explicit `@concurrent` are not universal across toolchains. Verify the actual compiler and build settings, including defaults inherited from xcconfigs. An `await` is a potential suspension point, not a background-thread instruction. A task can resume on a different thread; reason about isolation, not thread identity.

| Problem | First move |
|---|---|
| UI state mutation from nonisolated context | Give UI state explicit main-actor ownership; call across boundary with `await` |
| Shared mutable service state | Actor, or a narrowly justified synchronized type |
| Non-Sendable value crossing isolation | Keep it inside the owner, or pass a Sendable snapshot/ID |
| Actor-isolated protocol conformance | Inspect requirement isolation and supported isolated conformances; do not blindly add `nonisolated` |
| Blocking main actor | Move heavy CPU or blocking I/O to a suitable executor/queue; do not block on a semaphore |
| Core Data isolation error | Use context confinement and object IDs, not unsafe conformance |
| `async_without_await` | Remove unnecessary async or document a legitimate requirement; no fake await |

## Task selection and lifetime

- Sequential asynchronous operation: direct `async` function call.
- Fixed independent operations: `async let`, awaiting results before scope exit.
- Dynamic fan-out: throwing/nonthrowing task group. Bound concurrency when processing large inputs, preserve ordering explicitly if required, and avoid unbounded requests. Child tasks are awaited on scope exit; cancellation is cooperative.
- Synchronous UI action bridging to async: `Task` with a clear owner and error handling. Prefer `.task(id:)` for view-driven work; SwiftUI cancels it when the identity changes or the view disappears.
- Long-running observer or service: explicitly own a task handle; start once, cancel at the intended lifetime boundary, avoid retaining the owner indefinitely. `Task.detached` does not inherit actor isolation, task-local values or parent cancellation; use only for deliberate independent work.

Choose task entry isolation by the work it actually needs to do. A main-actor task can directly await a correctly isolated service; move significant synchronous preprocessing off-main using a supported `@concurrent` function or other appropriate executor. In Swift 6.2+, `Task { @concurrent in ... }` may be useful where the supported compiler allows it and the prefix does not require UI state. Do not force extra hops just to await a service or to offload a cheap statement. Snapshot necessary UI inputs before crossing the boundary.

Cancellation is cooperative. Propagate `CancellationError`; do not replace cancellation with a visible failure. Use `try Task.checkCancellation()` at boundaries and in loops; cancel pending requests when inputs change and protect against libraries that return results after cancellation. Use `withTaskCancellationHandler` for underlying cancellable callback work; the handler can race operation startup, so synchronize the bridge. Never swallow cancellation with `try?` inside infinite sleep/retry loops.

## Example: cancellable latest-query search

```swift
struct SearchResult: Identifiable, Sendable {
    let id: String
    let title: String
}

protocol SearchService: Sendable {
    func search(_ query: String) async throws -> [SearchResult]
}

@MainActor
@Observable
final class SearchModel {
    private(set) var results: [SearchResult] = []
    private(set) var error: (any Error)?
    private(set) var isLoading = false
    private var generation = 0
    private let service: any SearchService

    init(service: any SearchService) { self.service = service }

    func search(_ query: String) async {
        generation += 1
        let current = generation
        error = nil
        guard !query.isEmpty else {
            results = []
            isLoading = false
            return
        }
        isLoading = true
        defer { if generation == current { isLoading = false } }
        do {
            let response = try await service.search(query)
            try Task.checkCancellation()
            guard generation == current else { return }
            results = response
        } catch is CancellationError {
            // Superseded or no longer visible.
        } catch {
            guard generation == current, !Task.isCancelled else { return }
            self.error = error
        }
    }
}
```

Use `import Observation` and an iOS 17+ target for this example. A SwiftUI screen can await `model.search(query)` from `.task(id: query)` and optionally perform a cancellable debounce beforehand. The service must implement its own appropriate execution isolation; the protocol does not guarantee off-main execution. For more complex event pipelines use AsyncAlgorithms when already approved.

## Isolation, Sendable and actor reentrancy

Use immutable, explicitly Sendable DTOs for transferable data. Structs with reference members are not automatically safe. Use `@Sendable` for escaping concurrent closures and audit captures. Prefer actor methods that perform an entire synchronous invariant-preserving state transition over separate reads/writes across awaits.

Actors prevent unsynchronized simultaneous access, not all logical races. After any suspension, state may have changed. Revalidate tokens, account identity, revision, cache state and authorization before committing a result. Deduplicate in-flight operations where appropriate; use version checks or idempotency for writes. Avoid holding a lock across suspension. Use `Mutex` only where supported and a synchronous critical section is the better abstraction; audit availability and lock ordering.

`@MainActor` is appropriate for UIKit/SwiftUI state and UI-owned coordination; it is not an escape hatch for business logic. `MainActor.run` is useful for a small synchronous UI update from another isolation domain. `MainActor.assumeIsolated` asserts existing isolation and may trap if wrong; do not use to manufacture safety. Use isolated parameters/conformances and `nonisolated` only where their semantics fit and are supported. Do not add `@unchecked Sendable` to mutable framework objects to silence diagnostics.

## Streams and callback interoperability

Single response: direct async API or checked continuation; multiple events: `AsyncSequence`/`AsyncStream`/`AsyncThrowingStream`. Continuations must be resumed exactly once, including error/cancellation paths. Avoid indefinitely waiting for callbacks that may never arrive; model timeout/termination when meaningful.

Choose buffer limits deliberately (`bufferingNewest` for replaceable state, explicit lossless/backpressure strategy for events). Finish streams when the source ends; use `onTermination` to remove observers and cancel underlying work. A single AsyncStream is not a broadcast bus. AsyncChannel offers point-to-point backpressure, not multicast. Use explicit per-subscriber streams or a proper broadcaster when each subscriber needs every event. For debounce/throttle, merge, zip, combineLatest, chunking or channels use the Swift Async Algorithms package when justified and approved; simple `.task(id:)` with cancellable delay suffices for many iOS search flows.

## Memory and migration

A stored task retaining its owner can keep it alive forever, especially in notification or async-stream loops. Cancel at a lifecycle boundary other than deinit if a cycle prevents deinit. Weak capture followed by a strong binding outside an infinite loop may still retain the owner; acquire it for each event when needed. Short finite tasks may intentionally retain their owner. Verify deallocation via tests or Memory Graph.

For Swift 6 migration, work target by target: inspect settings, update compatible dependencies, enable checking incrementally, fix isolation/Sendable categories and bridge callbacks where needed, then change language mode only with authorization. Build after each category, test behavior, avoid unrelated style refactors. Temporary `@preconcurrency` imports and other escape hatches require explicit rationale and a removal path. Do not use `DispatchQueue.main.async` as a universal actor fix or synchronous semaphores to bridge async to sync.

## Verification

Build the affected iOS scheme under actual settings. Exercise overlapping tasks, cancellation, reentrancy, stale results, completion exactly once, and deallocation. Run Thread Sanitizer/Main Thread Checker where applicable and use Instruments for performance; a clean build or sanitizer run alone is not proof of race freedom.
