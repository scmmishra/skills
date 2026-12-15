# SwiftUI, UIKit and iOS interface implementation

Use with `concurrency.md` for asynchronous state, `platform-quality.md` for accessibility/privacy, and `performance.md` for measured UI issues. Check `availability.md` before using newer APIs.

## State ownership

| Situation | Pattern |
|---|---|
| View-owned local value | `@State private var` |
| Read-only input | Plain `let` / value input, not copied into state |
| Child edits parent value | `@Binding` |
| View owns observable reference (iOS 17+) | `@State private var model = ...` |
| Injected observable, read-only access | Plain model reference; observation tracks reads in `body` |
| Injected observable, needs `$` bindings | `@Bindable` |
| Shared observable across hierarchy | `.environment(model)` and `@Environment(Model.self)` when appropriate |
| Legacy observable | Owned `@StateObject`; borrowed `@ObservedObject`; shared `@EnvironmentObject` |
| User preference / scene restoration | `@AppStorage` / `@SceneStorage`, not credentials or durable domain database |
| Focus | Private `@FocusState` with unambiguous field identity |

Observation is dependency tracking, not thread safety. UI-mutated observable models usually belong on `@MainActor`. Do not move I/O or computational work there merely because it updates a model. Keep ownership and construction at the app/scene/feature composition boundary. Avoid expensive model initialization in a view's initializer; even state initialization expressions can be evaluated repeatedly as view values are recreated. An intentional one-time seed is different from storing a changing parent input.

Prefer native key-path bindings. Avoid mirrored derived state and reciprocal `onChange` handlers; compute cheap derived values, cache expensive ones at the right layer, and use explicit intent methods for multi-field transitions. Avoid nested legacy `ObservableObject` dependencies that do not propagate changes; observe the correct object or migrate deliberately.

Keep custom environment defaults stable; do not generate a fresh service, `Date` or UUID from a default getter. Prefer typed service dependencies over arbitrary closure-valued custom environment keys; Apple-provided environment actions are appropriate. Read only necessary keys, and avoid injecting high-frequency data at the root.

## View composition and identity

- Extract meaningful independent view structs, not only computed `some View` properties or `@ViewBuilder` helpers. Use helpers for small static composition; separate view types when isolating invalidations is valuable.
- Store concrete content values built with a `@ViewBuilder` initializer when possible; avoid unnecessary `AnyView`, opaque type erasure, closures capturing broad state, or dynamically rebuilding large trees. Use type erasure when a real heterogeneous boundary requires it.
- `ForEach` IDs must be unique, stable across edits and cheap to hash. Use database/server IDs or stored UUIDs, not `.indices`, `.offset`, mutable names, or full large values. Filter data before `ForEach`; keep one meaningful row per element in `List`.
- Preserve structural identity: use inert modifier values when a visual property changes, rather than conditional wrappers that recreate a view and reset state. Do not add `.id(...)` to force refresh without understanding the lifecycle effect.
- Use `overlay`/`background` when decoration should not determine layout size; `ZStack` when children jointly determine it. Prefer reusable `ButtonStyle`, `ViewModifier` or semantic component when there is real repeated behavior.
- Avoid expensive work in `body`, row construction, scroll geometry callbacks and layout passes. Do not mutate state while evaluating the view.

## Adaptive layout, safe areas and interaction

- Start with system `List`, `Form`, `NavigationStack`, `TabView`, `ScrollView`, stacks and grids. Prefer flexible proposals and intrinsic sizes to fixed frames. Use `ViewThatFits`, `Grid`, `Layout`, size classes or geometry scoped to the specific container when supported and justified.
- Respect safe areas by default. Use `safeAreaInset` for persistent bottom bars; use `safeAreaPadding` for intentional extra margins, not as a replacement for measured system insets. Ignore safe areas only on intended full-bleed backgrounds, not interactive content.
- Use environment `displayScale`, color scheme, locale and size class rather than `UIScreen.main` or global device checks. Support split-screen, orientation changes, keyboard, larger text and resizable iPad windows. Size-class changes are not equivalent to a particular device model.
- Use native buttons for actions; `.onTapGesture` is not a replacement for button semantics. Ensure visible focus and accessibility, sufficient tap area, disabled feedback, and appropriate destructive roles. For keyboard forms use content type, keyboard type, submit label and focus progression appropriate to the field.
- For adaptive/foldable APIs, verify actual SDK availability and region geometry from official docs. Do not hardcode hinge positions, notch dimensions or product-specific assumptions.

## Navigation and presentation

- Prefer typed route values and `NavigationStack` with `navigationDestination(for:)` on supported OS versions. Keep route IDs lightweight and resolve current data at destination. Own path state per scene/flow; avoid a process-global navigation singleton unless the app truly requires it.
- Use `NavigationSplitView` for appropriate regular-width master/detail experiences with a usable collapsed state. Preserve selection across width changes deliberately. Maintain meaningful navigation titles even when the title is visually hidden. Use native toolbars, placements and search rather than overlays that duplicate system controls.
- Prefer `.sheet(item:)` for entity-specific sheets and a typed enum for mutually exclusive presentations. Use `dismiss` in the presented environment, not parent-supplied dismiss callbacks. Keep edit drafts and save/rollback behavior explicit; handle interactive dismissal of unsaved changes.
- Use modern `alert` and `confirmationDialog` action/message APIs; choose item-bound variants only if verified for target SDK. Use `fullScreenCover` only for experiences that require it; don't over-modalize navigation.
- Validate deep link paths and identifiers, handle missing items and signed-out states, and avoid presenting twice when a scene is restored. See `ios-runtime.md`.

## Lists, search, scrolling and loading

- Prefer `List` for native selection, swipe actions, editing and accessibility; choose `LazyVStack` inside a `ScrollView` for custom presentation when it is genuinely needed. Do not nest same-axis scroll containers without a clear interaction plan.
- Use `.refreshable` to await a real refresh. Use `.searchable` with cancellable, deduplicated query work. Use an accessible native empty state (`ContentUnavailableView` when available) and a retry action for failure.
- Use `ScrollViewReader` or verified scroll-position APIs for programmatic scrolling; scope scroll-geometry observation to a small Equatable projection (e.g. near-bottom boolean), not every pixel stored in root state. Implement paging with stable cursor/IDs, deduplicate and prevent concurrent duplicate requests.
- Keep the last successful content during non-destructive refresh when reasonable. A canceled or older response must not overwrite a newer query, item, account, or route. Avoid a Boolean soup (`isLoading`, `hasError`, `isEmpty`); use an enum or explicit state machine if states are mutually exclusive.

## Animation and visual polish

- Use `withAnimation` around intentional mutations and `.animation(_:value:)` on the smallest affected subtree. Prefer transforms for high-frequency visual animation when the design does not require layout changes. Transitions need insertion/removal inside an animation transaction and stable surrounding identity.
- Use phase/keyframe animations or custom `Animatable` only for genuinely sequenced or custom interpolation; use completion APIs rather than guessed delays when supported. Avoid animating every scroll-induced or background data update. Respect `accessibilityReduceMotion`; preserve meaning with non-motion alternatives.
- Use system materials, semantic colors, spacing, typography and SF Symbols. Let the platform apply its native appearance. If explicitly designing custom Liquid Glass (iOS 26+), constrain it to appropriate controls/navigation, group related effects, use interactivity only for controls, preserve contrast, and provide a compatible non-glass fallback.

## Images, charts, localization and richer content

- Handle loading/failure/success phases for remote images; fixed intended display dimensions reduce layout jumps. Downsample large image sources via Image I/O before displaying thumbnails, using local `displayScale`; avoid full-resolution decoding on the main actor. Bound memory/disk caches and deduplicate in-flight downloads.
- Swift Charts (iOS 16+) uses stable data identities, honest axes, localized labels, appropriate mark types, selection by plottable value, and useful accessibility summaries. Avoid color-only encoding and provide a textual or tabular fallback where needed.
- Prefer string catalogs and localized interpolation/plurals, not concatenated fragments. `Text(verbatim:)` for explicitly nonlocalized content, `String(localized:)` or `LocalizedStringResource` where appropriate outside views. Use `FormatStyle` for dates, numbers and currencies; separate machine-readable formatting. Test long strings and right-to-left layout.
- For file imports/exports, use system document pickers, content types (`UTType`) and balance security-scoped access when it is granted. Use `FileDocument`/`ReferenceFileDocument` or a verified newer document API according to deployment target; coordinate external writes and preserve undo/autosave semantics.
- For web content, prefer `SFSafariViewController` for general browsing, `ASWebAuthenticationSession` for sign-in, and `WKWebView` or verified SwiftUI WebKit APIs for embedded content. Validate navigation policy and JS bridge inputs; never inject arbitrary unescaped data into scripts. Do not bypass TLS errors.
- Use native text input and system formatting; gate richer attributed-text editing APIs and preserve selection/undo as edits change ranges.

## UIKit interoperability

Use `UIViewRepresentable` / `UIViewControllerRepresentable` only when needed. Create once in `make...`, update idempotently in `update...`, use a coordinator for delegates, avoid feedback loops between binding updates and delegate callbacks, and clean up observations/tasks in dismantle. SwiftUI owns represented layout; don't manually override managed frame/bounds. For existing UIKit flows, use `UIHostingController`, proper child-controller containment, safe-area and appearance forwarding. UI work stays on the main actor.

## Previews and review checklist

Use `#Preview` when available (legacy `PreviewProvider` is valid). Supply isolated deterministic fixtures and required environment/model containers. No live network, accounts or production stores. Include small and large text, dark mode, empty/loading/error and navigation container previews as appropriate. Previews are not a substitute for tests.

Check ownership, stable identity, invalidation scope, native controls, adaptive layout, keyboard/focus, state transitions, cancellation, availability and accessibility. For performance changes, measure with Instruments, not guesswork.
