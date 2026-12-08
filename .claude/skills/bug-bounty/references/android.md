# Android App

Test the in-scope package on a researcher-controlled device or emulator. Its backend APIs follow `web.md`.

## Setup
- Pull the APK/AAB (store or program-provided). Decompile: `jadx` for Java/Kotlin, `apktool` for resources and smali. Note `minSdk`, `targetSdk`, signing.
- Read `AndroidManifest.xml` first: exported components, permissions, `debuggable`, `allowBackup`, `usesCleartextTraffic`, network security config.
- Dynamic: rooted emulator or device, proxy traffic (Burp), bypass pinning with Frida/objection when needed to observe the API.

## Attack surface
- **Exported components**: activities, services, receivers, content providers reachable by other apps without a permission → invoke them with `adb`/`am`/`content`.
- **Deep links / intents**: unvalidated URL handlers, intent redirection, `WebView` loading attacker URLs.
- **WebView**: `setJavaScriptEnabled` + `addJavascriptInterface`, file access, universal file access from file URLs.
- **Storage**: secrets, tokens, PII in SharedPreferences, SQLite, files, logs, backups, external storage.
- **Hardcoded secrets**: API keys, credentials, private keys, internal endpoints in code or resources.
- **Crypto**: weak/static keys, ECB, predictable IVs, custom crypto, improper keystore use.
- **Network**: cleartext, weak pinning, trust-all TrustManager/HostnameVerifier.
- **Auth/session**: token storage, refresh, logout invalidation, biometric bypass.

## Evidence
- The exact component/deep link and the `adb` command or PoC app that triggers it.
- Extracted secret with the file/class/line where it lives, plus proof it is live and sensitive (minimal use).
- Screenshot/video of the exploited flow on a test device.

## Severity cues
Remote-triggerable exported component or deep link reaching sensitive action/data, live high-privilege secret, and auth bypass rank highest. Local-only issues needing root/physical access rank lower.
