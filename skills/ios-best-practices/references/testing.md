# Testing iOS apps

## Select the test tool

Prefer Swift Testing (`import Testing`, `@Test`, `#expect`) for new Swift unit and integration tests on a supported Xcode toolchain. XCTest remains useful for existing suites, Objective-C, `XCUIApplication` UI automation and `XCTMetric` performance measurement. Both can coexist; no wholesale migration requirement. Keep testing imports and test-only fixtures out of production targets.

## Swift Testing rules

- Name tests by behavior and group related scenarios in small suites, preferably value types. Use `@Suite` for shared traits/display names; provide an appropriate zero-argument initializer for suites with instance tests.
- `#expect` is the ordinary assertion; `try #require` stops a test when a prerequisite fails and unwraps optionals. Use throw-aware assertions for errors; call a throwing success path directly. `Issue.record` is useful for explicit failure. Keep diagnostics meaningful and avoid leaking secrets.
- Parameterize cases that differ only in inputs with `@Test(arguments:)`; give inputs meaningful labels or descriptions. Multiple argument collections produce a Cartesian product; use paired tuples or `zip` for correlated cases. Keep parameter counts purposeful.
- Use tags for cross-cutting categories and test-plan filters, `.bug` to connect known issues, `.timeLimit` for supported bounds, conditions for legitimate environment requirements, and `withKnownIssue` for tracked temporary failures. Do not hide failing tests or permanently quarantine them. Put OS availability annotations on test functions rather than suite types where required by Swift Testing.

```swift
import Testing

@Suite struct RetryPolicyTests {
    @Test(arguments: [408, 429, 500, 503])
    func retryableStatus(_ status: Int) {
        #expect(RetryPolicy.isRetryable(status))
    }

    @Test(arguments: [400, 401, 403, 404])
    func nonRetryableStatus(_ status: Int) {
        #expect(!RetryPolicy.isRetryable(status))
    }
}
```

This is illustrative; retry rules must depend on request idempotency and actual product policy. Do not blindly retry every server error or replay non-idempotent writes.

## Determinism and isolation

Tests may run concurrently and in arbitrary order. Give each test isolated dependencies, state, files, database and account/session fixtures. Inject clocks, date/UUID/random providers when behavior depends on them. Use controllable fakes at boundaries, not global singleton mutation, live APIs, or an elaborate mocking layer that duplicates the implementation. Make setup inexpensive; share only immutable fixtures when safe.

Use `.serialized` for a narrowly identified non-isolatable suite or migration step; it does not serialize unrelated suites. Prefer eliminating shared mutable state instead. `@MainActor` only when the code under test is main-actor-bound; it does not guarantee tests are logically serialized across suspension.

## Async behavior

Await async APIs directly. Bridge one-shot callbacks with checked continuations when needed. Use Swift Testing `confirmation` for event counts within the closure's lifetime; it does not wait indefinitely after the closure returns. Ensure the event-producing operation is awaited inside the scope. Use exact counts or intentional ranges. Synchronize counters and captured mutable state.

Never rely on arbitrary `Task.sleep`, immediate assertions after spawning a task, or repeated `Task.yield()` as proof that work started. Use an explicit handshake, controlled async sequence/continuation, injected clock or controlled executor where necessary. In legacy XCTest async tests, use `await fulfillment(of:timeout:)` rather than synchronous expectation waiting. Timeouts bound failures, not normal scheduling.

Cover success, typed failure, cancellation before/during work, stale responses after replacement, overlapping operations, retry policy, actor reentrancy, cleanup and deallocation when relevant. Verify meaningful intermediate states with explicit synchronization, not timing guesses. An optional concurrency-testing dependency requires project approval; don't impose it solely for a single test.

## Test pyramid and device coverage

| Layer | Typical coverage |
|---|---|
| Unit | Parsers, validation, formatting, domain transitions, error mapping, pure reducers/models |
| Integration | URLSession request/response contracts, store reads/writes, migrations, sync reconciliation, auth refresh coordination |
| UI (XCUITest) | Launch, navigation, key user workflows, keyboard, deep links, permissions/denial where supported |
| Device/manual | Push delivery, iCloud, background scheduling, camera/biometrics, real memory/thermal/energy conditions |

For networking, inject a transport or use a per-session `URLProtocol` stub where appropriate; simulate non-2xx, invalid JSON, timeout, cancellation, offline and out-of-order replies. For Core Data/SwiftData, use separate in-memory stores for most tests and real temporary SQLite/on-disk stores for migrations, history, faulting or durability. See `persistence.md`.

For UI tests, use stable accessibility identifiers (not localized labels as selectors); keep labels user-facing and IDs internal. Seed state with explicit launch arguments/environment in test builds, not a production auth bypass. Wait for element existence or meaningful state, not fixed sleeps. Keep high-value journeys short. Test localization, Dynamic Type, compact/regular layout and dark mode with relevant fixtures. Use XCTest accessibility audits when the SDK supports them; also exercise VoiceOver manually.

## Xcode workflow

Discover actual project/workspace, schemes, plans and destinations before running. Prefer project scripts or CI commands. Example placeholders:

```bash
xcodebuild -list -project App.xcodeproj
xcodebuild -showdestinations -project App.xcodeproj -scheme App
xcodebuild -project App.xcodeproj -scheme App \
  -destination 'platform=iOS Simulator,id=<SIMULATOR_UDID>' \
  -resultBundlePath /tmp/AppTests-unique.xcresult test
```

Use `-workspace` instead of `-project` when needed, and a unique result path. Use `-only-testing:` for focused checks and a real test plan for broader runs. SwiftPM-only libraries may additionally use `swift test`; this does not replace iOS app builds. Keep separate fast/integration/UI plans when valuable; rerun the failed parameter case, inspect result bundle and logs, and distinguish test failure from signing/toolchain/simulator failure.

Migrate XCTest incrementally: convert behavior and assertions, preserve setup/teardown and actor requirements, then introduce traits/parameterization. Keep existing UI/performance tests intact. Report what ran, destination and failures; never claim a green test suite when unavailable.
