# iOS runtime, networking and lifecycle

## App and scene ownership

Use the SwiftUI `App`/`Scene` lifecycle for new SwiftUI apps; integrate UIKit delegates via `@UIApplicationDelegateAdaptor` only when required by an API. In existing UIKit apps respect the app/scene delegate structure. Keep per-window navigation and ephemeral state at the scene level; share account/database services only when their scope is genuinely app-wide. A process can host multiple iPad windows and scenes.

Observe `scenePhase` at the appropriate boundary. Start/stop visible work deliberately as scenes enter/leave foreground; save durable changes at meaningful transactions instead of relying on a final termination callback. Background, suspended, terminated and force-quit are different conditions. Do not assume a process, timer, socket or Swift task runs indefinitely after the app is backgrounded. Make restore/reconciliation idempotent. Avoid heavy synchronous launch initialization; load services/data only when needed while maintaining explicit readiness state.

## Networking and authentication

- Use `URLSession` and native async APIs by default. Reuse suitable session instances; configure timeouts, cache behavior, connectivity and cellular/expensive/constrained access policy according to the user experience. Check HTTP status explicitly; a successful transport does not imply a successful API response.
- Use typed Codable request/response models and robust error mapping; distinguish cancellation, timeout, no connectivity, HTTP auth/rate/server failures, decoding and domain errors. Do not expose raw server errors or response bodies to users or logs.
- Use HTTPS/ATS defaults, standard trust validation, correct URL construction and escaping. Never disable certificate checks. Pinning requires an explicit threat model and rotation/recovery plan; don't add it by default.
- Bound retries; use exponential backoff with jitter and honor server retry instructions. Retry only operations safe to replay (or use server-supported idempotency keys). Treat cancellation as terminal for the current intent. Do not retry authentication failures indefinitely.
- Coordinate refresh-token rotation/single-flight refresh at an isolated auth boundary. Invalidate pending results on logout/account switch; do not let an older token refresh restore a signed-out session. Store credentials in Keychain, not defaults, plists or bundled configuration.
- For OAuth/native sign-in use `ASWebAuthenticationSession` and applicable platform authorization mechanisms; use PKCE, state/nonce and validate redirect identity. Client apps cannot protect embedded backend secrets. Authorization must be enforced by the server.
- `NWPathMonitor` can inform UI or policy; do not reject requests solely because a cached reachability state says offline. Let the request report actual network conditions. Make retry explicit and support intermittent connections.

## Offline-first and synchronization

Choose source of truth per feature: remote-only, cache with refresh, or durable offline state. Define optimistic vs confirmed writes and when users see pending/error/conflict status. For durable offline edits, persist a mutation/outbox record and data change in the same transaction when possible. Use stable IDs, idempotency keys, revision/version checks and bounded retries. Reconcile server responses against current local versions; account for deletes, pagination, duplicates, clock skew, app restarts and switching accounts. Define conflict semantics at the domain level rather than blindly applying last writer wins.

Treat local cache eviction separately from removal of authoritative local data. Partition cached data by account and privacy boundary; purge correctly on logout when required. Keep last successful content available during refresh or connectivity failures if that is safe for the domain.

## Background work decision table

| Need | iOS mechanism |
|---|---|
| Finish a short in-flight critical operation when leaving foreground | UIKit background execution assertion, with expiration and balanced end |
| Opportunistic content refresh | `BGAppRefreshTask` / compatible SwiftUI background task handling |
| Deferrable processing | `BGProcessingTask` with appropriate requirements |
| Transfer large files across suspension | Background URLSession with a stable unique identifier and delegate reattachment |
| Supported user-initiated long-running processing | Verify newer `BGContinuedProcessingTask` API availability and eligibility |
| User notification | APNs or scheduled local notification; not a general-purpose keepalive mechanism |

Background scheduling is system-controlled, not an exact timer or execution guarantee. Register permitted identifiers at the appropriate launch boundary, configure entitlements/background modes, reschedule as needed, handle expiration by canceling and preserving recoverable progress, and call completion exactly once. Background URLSession transfers require lifecycle-aware completion handling; move downloaded temporary files before their lifetime ends. Do not use silent pushes, audio/location modes or repeated background assertions simply to keep arbitrary work alive. Test on physical devices, including system termination and relaunch; force-quit behavior may differ.

## Notifications and links

Ask for notification permission at a meaningful point and handle denial without repeated prompting. Refresh APNs tokens when supplied and associate them with the correct account/environment; do not treat tokens as permanent. Distinguish notification receipt from tap routing; foreground display policy is explicit. Silent notifications are opportunistic and not guaranteed. Notification extensions have constrained resources and time; use completion handlers on every path.

Prefer Universal Links when a verified web association is appropriate. Validate all incoming routes and IDs, enforce authorization, reject unsupported external destinations, and route only when the correct scene/account and app state are ready. Never perform sensitive destructive actions simply because a link opened. Handle cold launch, warm launch, duplicate events, unauthenticated users and missing objects.

## App extensions and system integrations

Widgets, share extensions, notification extensions and app intents have separate targets, processes, capability and resource limits. Share only approved data through App Groups or appropriate Keychain access groups; coordinate concurrent file/store writes and avoid relying on an in-memory singleton across processes. Verify extension-safe API availability, entitlements and target membership. Widget timelines and reloads are system-managed. Keep notification and widget payloads appropriate for lock-screen/privacy exposure.

Use platform-native photo/file pickers, share sheets, haptics, StoreKit and authentication flows where relevant. Inspect the actual feature's framework contract before implementing; permissions and capability requirements differ. For sensitive or monetized operations validate ownership and entitlements using the appropriate trusted boundary, not just client UI state.
