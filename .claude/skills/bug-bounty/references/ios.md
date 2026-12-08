# iOS App

Test the in-scope bundle on a researcher-controlled jailbroken device or simulator. Its backend APIs follow `web.md`.

## Setup
- Obtain a decrypted IPA (program-provided build, or decrypt from a jailbroken device). Inspect `Info.plist`, entitlements, embedded frameworks.
- Static: `class-dump` / Hopper / Ghidra on the binary; `strings` for endpoints and secrets.
- Dynamic: proxy traffic (Burp), bypass pinning and jailbreak detection with Frida/objection when needed to observe the API.

## Attack surface
- **URL schemes / Universal Links**: unvalidated handlers triggering sensitive actions or leaking data via `openURL`.
- **Info.plist / entitlements**: `NSAllowsArbitraryLoads` (ATS off), overly broad entitlements, exposed app groups.
- **Storage**: secrets, tokens, PII in `NSUserDefaults`, plist, SQLite/Core Data, caches, logs, pasteboard, snapshots.
- **Keychain**: weak accessibility class (`kSecAttrAccessibleAlways`), items surviving reinstall, shared keychain groups.
- **Hardcoded secrets**: API keys, credentials, private keys, internal endpoints in the binary or bundle.
- **WebView**: `WKWebView` JS bridges (`messageHandlers`), loading attacker URLs, file access.
- **Crypto**: static keys, weak algorithms, predictable IVs, custom crypto.
- **Network**: cleartext, missing or weak pinning, custom trust evaluation accepting any cert.
- **Auth/session**: token storage, logout invalidation, Local Authentication (Face/Touch ID) bypass.

## Evidence
- The exact URL scheme / link and the payload that triggers it, or the Frida hook that demonstrates the bypass/leak.
- Extracted secret with the file/binary offset or class where it lives, plus proof it is live and sensitive (minimal use).
- Screenshot/video of the exploited flow on a test device.

## Severity cues
Remote-triggerable URL scheme/link reaching sensitive action/data, live high-privilege secret, keychain/token leakage across reinstall, and auth bypass rank highest. Local-only issues needing jailbreak/physical access rank lower.
