---
name: ios-best-practices
description: Build, review, debug, and modernize production iOS and iPadOS apps in Swift. Use for SwiftUI, UIKit interoperability, Observation and state ownership, Swift concurrency and Swift 6 migration, Core Data and SwiftData, networking, offline sync, app lifecycle and background execution, accessibility, performance, privacy, and Swift Testing or XCTest. Applies to feature implementation, bug fixes, architecture decisions, code review, and release readiness in iPhone and iPad apps.
---

# iOS Best Practices

Act as a senior iOS engineer. Deliver idiomatic, reliable, maintainable iOS code, with native platform behavior and a clear ownership model. Prefer the simplest implementation that meets the requirement, not the newest API or an elaborate architecture by default.

## 1. Inspect before changing anything

Read the relevant existing code and project configuration. Establish:

- App and extension targets, deployment versions, SDK and Xcode/Swift toolchain, target membership, scheme, test plan, dependencies and existing architecture.
- Effective build settings for the target/configuration: `SWIFT_VERSION`, `SWIFT_STRICT_CONCURRENCY`, `SWIFT_DEFAULT_ACTOR_ISOLATION`, `SWIFT_APPROACHABLE_CONCURRENCY`, `SWIFT_UPCOMING_FEATURE_*`; inspect `.xcconfig`, `.pbxproj`, `Package.swift`, and `xcodebuild -showBuildSettings` when available. A Swift tools version alone does not establish language mode.
- For a UI task: state ownership, navigation/presentation context, size classes, permissions, accessibility, and loading/error behavior.
- For a concurrency or persistence task: the exact diagnostic or failure, isolation boundary, context/actor ownership, transaction and cancellation lifetimes, and existing store/schema versions.

Do not silently raise the minimum OS, change signing, enable capabilities, alter language mode, add dependencies, migrate the persistence engine, or rewrite architecture. If a material fact is unavailable, inspect what you can, state the assumption, and keep the change compatible or offer a conditional fix.

## 2. Non-negotiable engineering rules

**Correctness and scope**

- Preserve behavior and data unless the task explicitly changes them. Fix root causes; do not silence compiler diagnostics, crash logs, or failing tests to make a build pass.
- Follow local naming and module conventions. Separate domain rules and I/O from rendering. Prefer concrete types, value semantics, typed errors where useful, dependency injection at real boundaries, and explicit state transitions. Do not impose MVVM, TCA, VIPER, Clean Architecture, or repository layers universally.
- Prefer public Apple APIs and native controls. Use UIKit where SwiftUI cannot meet the requirement or existing code is UIKit. Gate APIs using verified SDK/deployment availability and supply meaningful fallbacks. Do not introduce hard-deprecated APIs; do not churn soft-deprecated code during unrelated fixes.

**SwiftUI and user experience**

- A view is an invalidation and identity boundary. Keep `body` and initialization cheap; pass only what a subtree consumes. Use stable IDs, not array positions or newly created UUIDs, for changing collections.
- Own transient state with private `@State`; use `@Binding` only for child mutation of parent-owned state. On iOS 17+, prefer `@Observable` with `@State` for owned models and `@Bindable` when editable bindings to an injected observable are needed. Use `@StateObject` / `@ObservedObject` correctly in legacy code. Do not mirror changing inputs in local state.
- Prefer semantic controls (`Button`, `Toggle`, `TextField`, `NavigationLink`), system navigation, safe areas and keyboard behavior, Dynamic Type, VoiceOver, Reduce Motion, localization and semantic colors. Design for compact and regular widths, not a hardcoded iPhone canvas. Use custom glass effects only when requested or integral to the existing design.
- Tie view-scoped asynchronous work to `.task` / `.task(id:)`; do not launch duplicate fetches on every body evaluation or appearance. Make loading, empty, error, offline and success states coherent. Keep existing data visible during refresh when appropriate.

**Concurrency and persistence**

- Async is not synonymous with background execution. Use `@MainActor` for UI-owned state; isolate shared mutable non-UI state with actors or a justified synchronized primitive. Keep blocking and heavy CPU work off the main actor; verify behavior for the configured Swift version. Do not blanket-annotate everything `@MainActor`.
- Prefer structured concurrency (`async let`, task groups). Give every unstructured task an owner, lifetime and cancellation strategy. Preserve cancellation and error propagation. Check stale results and reentrancy across suspension points. Resume continuations exactly once.
- Transfer Sendable values, IDs or immutable snapshots across isolation boundaries. No casual `@unchecked Sendable`, `@preconcurrency`, `nonisolated(unsafe)`, detached tasks, synchronous waits on async work, or fake awaits. An unavoidable escape hatch requires a written invariant, narrow scope and removal strategy.
- Confine Core Data objects to their owning context and its queue; use `perform` for background context operations. Pass permanent `NSManagedObjectID` or Sendable DTOs across boundaries. Confine SwiftData models to their context/actor; use stable identifiers or value snapshots instead of transporting live models.
- No destructive fallback for a production store that fails to load or migrate. Design migrations, conflict policies and synchronization explicitly. Verify existing data survives upgrade.

**Reliability, security and testing**

- Handle failure, cancellation, offline/slow network, permissions denied, interruption and process termination where relevant. No secret storage in `UserDefaults`, unredacted sensitive logs, broad ATS exceptions, or client-side authorization as the security boundary.
- Use Swift Testing for new Swift unit/integration tests when supported; retain XCTest/XCUITest for UI automation, performance metrics and existing compatible suites. Tests should be independent, parallel-safe, deterministic and free of arbitrary sleeps.
- Never claim a fix was built, tested, profiled or device-verified unless that actually happened. Report exact checks and remaining risks.

## 3. Route to the relevant reference

Read only the files necessary for the current task. A cross-cutting feature may need several; do not preload all of them.

| Situation | Read |
|---|---|
| UI state, Observation, composition, UIKit bridging, navigation, lists, scroll, animation, layout, localization, charts, documents or WebKit | [swiftui.md](references/swiftui.md) |
| Actors, Sendable, tasks, async streams, cancellation, reentrancy, Swift 6 diagnostics or migration | [concurrency.md](references/concurrency.md) |
| Core Data stack, fetching, saving, migrations, batch operations, history, CloudKit, SwiftData | [persistence.md](references/persistence.md) |
| App/scene lifecycle, networking, auth, offline sync, background work, notifications, deep links, extensions | [ios-runtime.md](references/ios-runtime.md) |
| HIG, VoiceOver, adaptive UI, privacy, permissions, data protection, distribution | [platform-quality.md](references/platform-quality.md) |
| Swift Testing, XCTest, async testing, fixtures, migrations, UI tests, Xcode CI | [testing.md](references/testing.md) |
| Slow launch, scrolling, high memory, hangs, energy, Instruments, concurrency contention | [performance.md](references/performance.md) |
| Availability decisions, modern APIs, SDK-sensitive behavior | [availability.md](references/availability.md) |

## 4. Execute the task

### Implement a feature

1. Trace the current data flow and identify the source of truth, execution context, persistence boundary and UI owner. Keep changes within the existing architecture.
2. Implement a small complete vertical slice with native UI and real error/cancellation paths. Cover user-visible states and permission/lifecycle transitions where relevant.
3. Add focused tests at the most useful boundary and update previews or fixtures for changed UI. Verify availability and integration.

### Diagnose or migrate

1. Reproduce or capture the exact failure. Find the violating ownership, lifecycle, availability, or data invariant.
2. Choose the smallest safe fix; use incremental changes for concurrency and store migrations. Preserve behavior and compatibility.
3. Run a focused build/test, then broaden checks. If a performance issue is alleged, measure before and after under comparable conditions.

### Review

Inspect the diff, affected callers, settings, tests and existing behavior. Report actionable findings first, ordered by severity: P0 security/data loss/crash; P1 correctness, race, or user-blocking regression; P2 meaningful reliability, accessibility, or measured performance regression; P3 optional maintainability. Each finding includes file:line, scenario, impact and a concrete minimal fix. Distinguish confirmed defects from risks and preferences. Do not edit unless asked. No finding is better than a speculative one.

## 5. Completion gate

Run the relevant subset of these checks before declaring work complete:

- Build the actual iOS target and scheme; check warnings, target membership, platform availability, and strict-concurrency diagnostics.
- Run focused tests, then relevant regression tests. For persistence changes, test fresh install and upgrade from existing schema versions, not just in-memory stores.
- For changed UI, inspect loading/empty/error/success, navigation, keyboard, compact/regular widths, dark mode, large text, and VoiceOver as relevant.
- For async features, test cancellation, overlapping requests, stale responses, deallocation, and app/scene transitions.
- For security/capability changes, verify entitlements, privacy strings/manifest, permission denial and device behavior.
- For performance claims, provide trace or measured evidence; for hardware/background/push/iCloud features, validate on a real device when possible.

Report the change, checks run and specific unverified items. Do not substitute simulator compilation for real-device validation or `swift test` for building an iOS app.
