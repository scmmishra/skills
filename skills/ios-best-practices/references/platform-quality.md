# iOS platform quality: HIG, accessibility, privacy and release

## Native interaction and accessibility

Use Apple's Human Interface Guidelines as the platform baseline, not a mandate for one visual aesthetic. Prefer standard navigation, system controls, SF Symbols, semantic typography/colors, predictable gestures and the user's system preferences. Do not invent custom equivalents for common iOS interactions without a concrete reason.

- Aim for comfortable 44 × 44 pt touch targets; make the actual hit region and visible affordance appropriate. Use semantic `Button`/`Toggle`/`Link` and meaningful role/value/hint when needed. Avoid gesture-only interaction and color-only meaning.
- Support Dynamic Type with semantic text styles, flexible layout and `@ScaledMetric` for custom measurements where scaling is appropriate. Do not cap text size or truncate important content merely to fit a fixed design. Reflow layouts at accessibility sizes.
- Use VoiceOver labels for non-obvious icon controls, values for dynamic controls, headings for logical groups, and meaningful focus order. Decorative images can be hidden from accessibility. Use `.accessibilityElement(children: .combine/.ignore/.contain)` intentionally. Expose custom adjustable actions or representations for custom controls.
- Support Reduce Motion, Increase Contrast, dark/light mode, Differentiate Without Color and relevant input methods. Do not override system settings unnecessarily. Convey errors and success with text/semantics as well as visual cues.
- Keep keyboard focus, text content types, autocorrection/capitalization, return actions and scrolling appropriate to fields. Support paste, selection, external keyboards and pointer on iPad where relevant. Validate accessibility separately from test identifiers.
- Use accessible chart labels, summaries and audio graphs when appropriate; make critical numeric data available without visual chart interpretation.

Validate small and large iPhones, iPad resizable/compact/regular layouts where supported, localization and right-to-left text, accessibility text sizes, VoiceOver traversal, contrast and reduced motion. Use Accessibility Inspector and device testing rather than only preview screenshots.

## Security and privacy

- Collect only data necessary for the feature; keep sensitive processing on-device when practical. Request permissions in context and offer a graceful denied/restricted path. Use relevant purpose strings and entitlements. Prefer limited-scope system pickers or permission APIs when sufficient.
- Store tokens/credentials/keys in Keychain with an accessibility class appropriate for foreground/background needs, device migration and threat model. Do not assume Face ID is encryption; LocalAuthentication can gate access, while Keychain access controls enforce secret use. Never invent custom cryptography or ship secrets that must remain server-only.
- Use iOS Data Protection for sensitive files with a class compatible with required background access. Avoid leaking data in caches, backups, shared containers, notification previews, app switcher snapshots, analytics, logs or crash reports. Exclude regenerable cache files from backup where appropriate; do not exclude user-authored documents by default.
- Keep ATS and TLS verification intact. Validate untrusted deep links, server payloads, file contents, WebView navigation and JavaScript bridge messages. Use trusted server checks for authorization, purchases and account boundaries. Avoid arbitrary code execution through downloaded scripts or dynamic configuration.
- Use `Logger`/OSLog privacy controls and explicit redaction. Never log bearer tokens, passwords, PII, raw request bodies or full sensitive URLs. Treat trace exports and test fixtures as potentially private.
- Review `PrivacyInfo.xcprivacy`, approved required-reason API declarations, third-party SDK manifests, tracking/ATT where applicable and App Store privacy disclosures. Declarations must reflect actual behavior; adding a placeholder reason is not a valid fix. Review privacy implications whenever a new SDK, permission, analytics event or data flow is introduced.

## Packaging and release readiness

Inspect bundle identifiers, app/extension target membership, signing/capabilities, entitlements, Info.plist generation, App Groups, associated domains, push environments, iCloud container and privacy manifests. Do not modify signing team, profiles, provisioning or production services without user authorization. Ensure version/build metadata and deployment settings follow the project release process.

Test upgrade as well as fresh install. Check migration, offline/error states, permission denial, interrupted operations, account switching, localization and accessibility. Validate push/background/CloudKit/biometrics on real devices where possible. Inspect archive warnings and third-party SDK/privacy requirements before release. Use TestFlight or the project's staging distribution for release-candidate validation. Do not claim App Store acceptance based on compilation; consult current App Review requirements for affected features.
