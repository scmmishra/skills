# iOS performance, memory and diagnostics

Measure before optimizing. Capture the symptom, build/configuration, device, OS, user flow, dataset, network conditions and baseline. Prefer a representative physical iPhone/iPad and an optimized profiling build for credible UI/energy results. Simulator measurements are useful for debugging but not authoritative for device performance.

## Symptom router

| Symptom | Investigate |
|---|---|
| Slow launch | App launch / Time Profiler; main-actor initialization, blocking I/O, unnecessary services |
| UI hang | Hangs instrument, main-thread stack, waiting versus CPU-bound work |
| Scroll hitch | Animation Hitches, SwiftUI updates where available, image decode, row identity, layout |
| Repeated view updates | SwiftUI instrument, dependency/invalidation causes, environment and observation reads |
| Growing memory | Allocations, Leaks, Memory Graph, image caches, retained tasks, managed-object contexts |
| Slow async requests | Swift Concurrency instrument, task lifetimes, contention, unnecessary hops, network timing |
| Slow persistence | Core Data/SQL diagnostics, Time Profiler, fetch volume, N+1 faults, save frequency |
| Battery/thermal issue | Energy/Power profiling on device, polling, GPS, radio/network wakes, CPU work |

## Optimization rules

- Keep main-actor synchronous work short; move CPU-intensive transformations, decoding and blocking I/O to an appropriate execution boundary, not merely an `async` signature. Avoid semaphores, synchronous network access and blocking waits.
- Reduce unnecessary state writes, dependency breadth and derived work in `body`. Extract subviews at actual invalidation boundaries; use Equatable optimization only if measured and equality includes all relevant behavior. Don't assume every recomputation is a bug.
- Keep stable row IDs and lazy construction for large data. Avoid repeated filtering/sorting/formatting during rendering. Observe only a narrow projection of high-frequency scroll/geometry values. Prefer downsampled images, bounded caches and coalesced downloads.
- Avoid unlimited task fan-out; limit concurrent operations based on workload. Profile actor queues and suspension overhead before splitting actors. Separate truly independent work, but don't add parallelism to cheap sequential operations.
- Reduce store fetch volume and N+1 faults, batch large changes, release/reset contexts safely after committed imports. Preserve correctness, save durability and required observation/merge behavior.
- Use system scheduling and push when appropriate instead of constant polling; coalesce work and respect Low Power Mode/thermal state where applicable. Cancel work that no longer benefits the user.

## Instruments workflow

1. Discover connected targets with `xcrun xctrace list devices` and available templates with `xcrun xctrace list templates`. Choose actual device/app and instrument. A SwiftUI-specific track may not be populated on simulator; choose Time Profiler when needed. Confirm consent before collecting traces that may contain sensitive logs or URLs.
2. Record a bounded reproducible interaction, using Instruments UI or verified `xctrace record --help` syntax for the installed Xcode. Use signposts around app-controlled regions where useful; never put private content into signpost names/metadata.
3. Open the trace in Instruments. Scope analysis to the affected interval, inspect main-thread call trees, waiting vs running time, frame/hang events, allocations or invalidation graphs. Correlate hot symbols and timestamps with actual source. If the installed `xctrace` supports additional triage/export commands, inspect its help rather than assuming a particular CLI version.
4. Prioritize findings by observed cost and user impact. For a hot SwiftUI view, identify what invalidates it before simply optimizing `body`. A blocked main thread calls for different remediation than CPU-bound work.
5. Make a small targeted change and repeat the same flow under comparable conditions. Record actual numbers and tradeoffs. If no trace or measurement is available, label recommendations as hypotheses and describe how to test them.

Optional diagnostics: Main Thread Checker, Thread Sanitizer (supported destinations), Memory Graph, Core Data concurrency debug/SQL debug, SwiftUI `Self._printChanges()` for temporary debug inspection only, and signposts. Remove debug-only instrumentation and avoid private or underscored APIs in shipping code. A clean diagnostic run does not establish universal correctness.
