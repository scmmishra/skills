# API and deployment availability

The newest SDK, installed compiler, Swift language mode, minimum iOS version and runtime device OS are distinct. Determine all relevant dimensions before generating code. Project settings can differ by target and configuration. Use local SDK declarations, compiler diagnostics and official Apple documentation to verify specific signatures and introduced/deprecated versions. Do not guess APIs from naming patterns, assume beta APIs are final, or silently raise deployment targets.

## Common modern iOS baselines (not an exhaustive availability table)

| Baseline | Common APIs/patterns to consider |
|---|---|
| iOS 15 | `.task`, `.refreshable`, `.searchable`, `@FocusState`, modern alert/confirmation dialog, native async URLSession |
| iOS 16 | `NavigationStack`, `NavigationSplitView`, `Grid`, `Layout`, `ViewThatFits`, Swift Charts |
| iOS 17 | Observation (`@Observable`, `@Bindable`), SwiftData, `ContentUnavailableView`, `sensoryFeedback`, phase/keyframe animation, scroll target APIs, staged Core Data migration |
| iOS 18 | Newer scroll position/geometry observation, tab APIs, selected toolbar APIs; verify each specific overload |
| iOS 26+ | Native Liquid Glass appearance, custom glass effects, additional animation/WebKit/background APIs; check specific API availability and actual need |
| Newer SDKs | Inspect installed SDK and official docs before adopting new layout, foldable, document, toolbar, builder or observation features; do not assume names, behavior or support |

Compiler features such as `@Observable`, isolated conformances, `@concurrent`, upcoming concurrency modes and macro changes may have their own toolchain and deployment constraints. `#if compiler(...)`, `#if canImport(...)` and platform conditionals govern compilation; `if #available(iOS ..., *)` governs runtime OS availability. One does not substitute for another. For SwiftPM check tools version, actual language mode and target-level settings.

## Modernization rules

- Prefer `NavigationStack` over legacy `NavigationView` where compatible, modern toolbar APIs over legacy navigation bar items, `foregroundStyle` where supported, `textInputAutocapitalization` over legacy autocapitalization, and the action/message alert APIs over deprecated presentation methods.
- Prefer the modern `onChange` overloads on their supported OS versions. Check old-value/new-value behavior and whether the initial callback should run; don't introduce duplicate side effects.
- Use Observation on iOS 17+ when appropriate; maintain compatible `ObservableObject` code if the deployment target or existing architecture requires it. `@Bindable` is for bindings, not a drop-in replacement for every observed object.
- Use `#Preview` only when the actual toolchain/deployment supports the chosen macro; `PreviewProvider` is a valid compatibility option. Gate newer preview traits separately.
- When supporting older iOS, use meaningful native fallback paths, not empty no-op controls or features that silently disappear. Isolate availability-dependent implementation where needed; test both branches.
- For feature work, fix hard-deprecated APIs in the directly affected code when practical and compatible. Flag documentation-only/soft deprecations without opportunistic churn. For modernization tasks, migrate incrementally and verify behavior. Never introduce deprecated APIs for new code if a supported alternative exists.
