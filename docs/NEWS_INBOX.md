# News Inbox

Auto-collected inbox of news, upstream updates, security fixes, and ideas relevant to this repo, appended daily by News Bot.
A Cursor planning agent should review these items and fold the useful ones into BUILD_PLAN; entries are append-only, newest at the bottom.


## 2026-11-13

**News and updates**

- Android 17 QPR2 stable: lock-screen widget editing, status-bar notification filters, share-sheet changes, brightness override. [source](https://www.androidauthority.com/android-17-qpr2-stable-3733645/)
- Kotlin 2.5.0-RC released (fixes a reified Enum<T> inference regression); Gradle 9.9.1 / 8.14.7 patch releases. [source](https://github.com/JetBrains/kotlin/releases/tag/v2.5.0-RC)

**Tasks for the planning agent**

- [ ] Check detection with Android 17 QPR2 brightness override — Brightness override and QPR2 changes may alter screen-wake attribution. Label: `[ADB]` · Priority: P3 · https://www.androidauthority.com/android-17-qpr2-stable-3733645/
- [x] Plan dependency refresh (Compose BOM 2024.12, SDK 35) and Kotlin 2.5 — The app is far behind the rest of the portfolio's Android stack. Label: `[AGENT]` · Priority: P2 · https://github.com/JetBrains/kotlin/releases/tag/v2.5.0-RC (synced to BUILD_PLAN)

## 2026-11-20

**News and updates**

- Gradle 9.9.2 and 8.14.8 (Nov 19) fix four High-severity build-tool bugs: SFTP repositories didn't verify host keys, transitive snapshot dependencies skipped dependency verification, TestKit used a predictable temp directory, and the daemon registry was briefly readable by other local users. 9.9.2 also fixes a 9.9.0 plugin-resolution regression with registries that answer 401. Wrappers older than 9.9.1/8.14.7 also miss the earlier Critical fix (version-catalog values run as code). [9.9.2 notes](https://docs.gradle.org/9.9.2/release-notes.html) · [8.14.8 notes](https://docs.gradle.org/8.14.8/release-notes.html)
- Android developer verification goes global from January 2027 and will cover all install sources on certified devices: it starts with Play and six other distributors, then expands country by country over several months. Developers who ship only outside Play are told to create an Android Developer Console account and register package names plus signing-key SHA-256 fingerprints (a new open-source guide covers re-signing repos such as F-Droid). Unregistered apps stay installable only through a one-time "advanced flow" on each device; hobbyist accounts now allow 50 devices. F-Droid publicly opposes the scheme. [Android blog](https://developer.android.com/blog/posts/android-developer-verification-2027) · [open-source registration guide](https://developer.android.com/developer-verification/guides/open-source-app-registration) · [F-Droid open letter](https://f-droid.org/2026/02/24/open-letter-opposing-developer-verification.html)

**Tasks for the planning agent**

- [x] Bump the Gradle wrapper 8.11.1 to 8.14.8 (or 9.9.2 if you move off 8.x) and commit the regenerated wrapper jar and distributionSha256Sum — the patch fixes four High build-tool vulnerabilities (SFTP host keys, snapshot dependency verification, TestKit temp dir, daemon registry). It also picks up the 9.3 Critical version-catalog code-execution fix this wrapper lacks. Run ./gradlew wrapper --gradle-version=<ver> in the wrapper (gradle/wrapper/). Label: `[AGENT]` · Priority: P2 · https://docs.gradle.org/8.14.8/release-notes.html (synced to BUILD_PLAN)
- [ ] Decide whether to verify your identity and register this app with Google before January 2027 — if yes, create an Android Developer Console account and register the package name(s) with the SHA-256 of the GitHub Releases signing key (plus F-Droid's key if F-Droid re-signs it); if no, add an "advanced flow" install note to the README. The app is sideloaded (GitHub Releases/Obtainium/F-Droid), exactly the installs the rollout gates, and this is a personal identity/policy call. Label: `[HUMAN]` · Priority: P2 · https://developer.android.com/blog/posts/android-developer-verification-2027 (inbox only: no /build-parsed human group on this board)

## 2026-12-05

**News and updates**

- Android 18 [Beta 1](https://developer.android.com/blog/posts/the-first-beta-of-android-18) (Dec 4, API 38, platform stability targeted for February) adds per-process soft memory limits for processes running a service with no visible UI, including most foreground service types: crossing the limit doesn't kill the app, but the kernel evicts cold pages and swaps idle heap, so a monitor with a big working set gets slower. `WakeMonitorService` is a long-running `specialUse` foreground service in the main process, next to the notification listener.

**Tasks for the planning agent**

- [ ] Leave the wake monitor running overnight on an Android 18 Beta 1 emulator and check its memory against the new soft limit (dumpsys meminfo Memory Budget) and whether any wake events are missed — the monitor runs for hours without UI, exactly what the soft limits target, and missed events would break attribution. Label: `[AGENT]` · Priority: P3 · https://developer.android.com/blog/posts/the-first-beta-of-android-18

## 2026-12-11

**News and updates**

- Gradle [9.9.4](https://docs.gradle.org/9.9.4/release-notes.html) and [8.14.9](https://docs.gradle.org/8.14.9/release-notes.html) (Dec 10) fix a **Critical (9.3)** code-injection bug in Kotlin DSL plugin accessors and a High (8.9) bug where the repository content filter includeModule matched module names as regular expressions, so a filter could let in modules it was meant to exclude. Both also bump bundled Apache Commons Codec, Apache MINA SSHD (4 CVEs) and dd-plist. This repo's wrapper is on 8.11.1; the target is 8.14.9.

**Tasks for the planning agent**

- [x] Bump the Gradle wrapper 8.11.1 → 8.14.9 and commit the regenerated wrapper jar and distributionSha256Sum (Critical Kotlin DSL plugin-accessor code injection, High includeModule regex filter; supersedes the open 9.9.2/8.14.8 wrapper row) — It closes a Critical build-time code-injection hole and a dependency-filter bypass in every Gradle build of this repo. Label: [AGENT] · Priority: P1 · https://docs.gradle.org/8.14.9/release-notes.html (synced to BUILD_PLAN)
