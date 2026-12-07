# jedToolKit

> What started as a side project is now a growing toolkit for iOS and Android. No jailbreak or root required.

![Version](https://img.shields.io/badge/version-27.1%20\(jedIntelligence\)-blue)
![iOS Target](https://img.shields.io/badge/iOS-15.0%2B-black)
![Android](https://img.shields.io/badge/Android-supported-3DDC84)
![License](https://img.shields.io/badge/Jailbreak%20%2F%20Root-Not%20Required-success)

`jedToolKit` is a modular diagnostics and utility suite for **iPhone** and **Android**. It works within the normal limits of each system, so there is nothing to jailbreak or root. Both apps are on version **27.1**.

| | iOS | Android |
| :-- | :-- | :-- |
| **Version** | 27.1 | 27.1 (initial release) |
| **Jump to** | [iOS](#-ios) | [Android](#-android) |
| **Download** | [Releases](../../releases) | [Releases](../../releases) |

---

# iOS

> jedToolKit for **jailed iOS devices** running **iOS 15 and later**.

## What's New in v27.1

### Smarter jedHome

* **Recent Row:** Your last 5 opened modules appear as tappable chips, newest first, with a Clear button.
* **Ranked Search:** Results are ordered by relevance, ignore case and accents, show a count, and open the only match when you press Return.
* **Remembers Your Category:** All, jedModules, or Others is restored on launch.

### jedRAMChecker Upgrades

* **Working Live Graph:** The 30s / 60s / 5m buttons now show the window you pick.
* **System Memory Breakdown:** Wired, active, compressed, inactive, and free memory at a glance.
* **Memory Lab:** Allocate real memory 100 MB at a time to test your limits, then release it.
* **More Insight:** Session Peak, Pressure Events, and a Copy Report button.

### New Hardware Tests

* **GPS & Location Test:** Confirms your GPS can get a real, recent fix, with accuracy, altitude, and time to fix.
* **Barometer Test:** Live pressure, min/max, and relative altitude.
* **Safer Cellular Test:** No longer dials a number. It opens the dialer with a harmless code that shows the IMEI.

### jedPhoneInfo Does More

* **Apple Intelligence Status**, live connectivity details, purgeable space, richer display info, and more system details.
* More accurate battery, uptime, and IP readings.

### More Honest Disk Speeds

* jedDiskChecker now reads straight from storage, so read speeds are lower but real.
* New Copy Results, haptics, a history summary, and the screen stays awake during tests.

### Stability & Security

* **jedBenchmark 2:** Stop now stops right away, scores are more accurate, and several crashes and a memory leak are fixed.
* **jedOSSecuCheck 5.0:** Broader coverage and fewer false alarms on Mac and Simulator.

See the [full release notes](../../releases) for everything that changed.

<details>
<summary><b>View Legacy Updates (v27.0.1 and v26.4)</b></summary>

### Version 27.0.1

#### jedAI Recents Widget

* **Home Screen Integration:** Access your recent `jedAI` conversations directly from your Home Screen.
* **Detailed Insights:** View active conversation modes, titles, latest messages, and timestamps (`2h ago`).
* **Direct Navigation:** Tap any conversation to jump directly back into the session.

#### Widget Refinements & Sync

* **Redesigned UI:** Updated with expanded large-title styling, tinted rounded-square badges, and card-style row layouts.
* **Live Sync:** Instant automatic updates across new messages, replies, and deleted conversations.
* **Clearer Error Diagnostics:** Enhanced error-state messaging for sideloaded installations, distinguishing sync issues from setup or reinstallation requirements.

### Version 26.4

* **Dual Update Tracks:** Support for Stable and Legacy release channels.
* **Header Release Switcher:** Quick-toggle switcher integrated into the header.
* **Persistent Preferences:** Selected release track is saved across launches.
* **Context-Aware Status Cards:** Clear indicators for active reporting tracks.

</details>

## iOS Modules

| Category         | Module                 | Description                                                                                                                                                                                                                  |
| :--------------- | :--------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Intelligence** | **jedAI (Beta)**       | Fully on-device assistant built on Apple's Foundation Models framework. Offers a **Diagnostics Assistant** mode that reads live device, storage, CPU, RAM, and system status (and can run jedBenchmark 2 on request) and a **General Chatbot** mode. Conversations are stored locally in jedAI Recents and feed the Home Screen widget. |
| **Navigation**   | **jedHome**            | Your home for all modules. Includes a **Recent** row, pinned modules, ranked search, and remembers your selected category.                                                                                                   |
| **Diagnostics**  | **jedRAMChecker**      | Monitors memory usage in real time, including memory headroom, system memory breakdown, and memory-pressure events. Includes a live 30s / 60s / 5m graph, Session Peak, a **Memory Lab** for testing limits, and a Copy Report button. |
|                  | **jedPhoneInfo**       | Detailed device intelligence including per-core CPU usage, process and thread information, Metal GPU details, ANE capabilities, Apple Intelligence status, live connectivity, display details, and hardware insights.        |
|                  | **jedDiskChecker**     | Measures real storage performance with live I/O monitoring, optimized test routines, detailed performance logging, saved history, and one-tap copy of results.                                                               |
|                  | **jedHWChecker**       | 20 guided hardware tests plus Battery Health Info. Covers display, brightness, touch, charger, physical buttons, biometrics, gyroscope, accelerometer, magnetometer, barometer, GPS & location, proximity, vibration, speaker, microphone, camera, LED flash, Wi-Fi, Bluetooth, and Cellular/VoLTE. Results are rolled into a single health score (pass, partial, fail). |
| **Performance**  | **jedBenchmark 2**     | Lightweight benchmark suite covering CPU (single and multi-core), RAM, and Metal GPU workloads. Each test is scored against a 2500-point baseline, with dynamic hardware classification, multi-core safety controls, and a Stop button that stops right away. |
| **Security**     | **jedOSSecuCheck 5.0** | Offline security and environment assessment with heuristic scanning, **Fast** and **Deep Core** scan profiles, runtime verification, and detection of jailbreak environments, runtime tampering, and active debug hooks. On a compromised device the app falls back to **jedToolKit (Lite)** with a reduced toolset. |
|                  | **App Lock**           | Local passcode protection with optional Face ID or Touch ID authentication.                                                                                                                                                  |
| **Utilities**    | **jedTerminal Lite**   | Sandboxed terminal with command history, command recall (`▲`/`▼`), and a protected 500-line session buffer. Commands: `help`, `device`, `ping <host>`, `meminfo`, `df`, `ls`, `battery`, `uptime`, `date`, `jtkcheck`, `clear`. |
|                  | **IPSW Downloader**    | Browses signed and unsigned firmware for your device (via the ipsw.me API) with in-app download management, resumable downloads, automatic retry, and SHA256 checksum verification.                                          |
|                  | **jedTSSChecker**      | Shows which iOS versions Apple is currently signing for your device, with pull-to-refresh and Offline Mode awareness.                                                                                                        |
|                  | **jedPanicAnalyzer**   | Offline panic-log analyzer with 38 bundled signatures loaded from `panic_signatures.json` and compiled once for fast matching.                                                                                               |
|                  | **jedXIP**             | ZIP archive manager for creating, viewing, editing, and extracting archives with duplicate handling and collision-free file paths.                                                                                           |
|                  | **Icon Themer**        | Batch home screen icon customization using WebClip-based configuration profiles (`.mobileconfig`) with your own photos, colors, or SF Symbols.                                                                                |
|                  | **jedSysPatcher**      | Configuration-profile utility for installing the **OTA Update Blocker** and the **SSL & DoH Fix**.                                                                                                                           |
|                  | **jedAccount**         | Local profile system with custom usernames, avatars, and module pinning. Nothing leaves the device.                                                                                                                          |
|                  | **jedOSUpdateChecker** | Native update checker for new `jedToolKit` releases, with **Stable** and **Legacy** release channels.                                                                                                                         |

## iOS Architecture & Security

* **`jedOSSecuCheck 5.0` (Core Security Engine):** Evaluates runtime integrity and application health via low-level environmental verification, ensuring safe execution within the sandbox.
* **`jedUI 6.0` (Presentation Shell):** Powers navigation, theme synchronization, profile management, and dynamic layout rendering.
  *Note: `jedUI 6.0` is an application interface harness and does not modify or extend iOS.*

### iOS Permissions

Requested only when a feature needs them:

* **Network:** update checks, jedTSSChecker lookups, IPSW downloads, the Wi-Fi test in jedHWChecker, and the `ping` command in jedTerminal Lite.
* **Photos:** picking icons in Icon Themer.
* **Files:** importing and exporting panic logs and IPSW files, and creating, editing, and extracting ZIPs.
* **Biometrics:** the Biometric Test and App Lock.
* **Location:** the GPS & Location Test only. Your location stays on your device and is never sent anywhere.
* **Motion & Fitness:** the Barometer Test only.
* **Camera, Microphone & Bluetooth:** the matching tests in jedHWChecker. Microphone test recordings are temporary and deleted when you leave the test.

### iOS On-Device AI

jedAI runs entirely on the device through Apple Intelligence. Prompts and conversations are never sent to jedPlatforms, Apple, or anyone else.

## iOS Requirements

```
jedToolKit Core
├── OS: iOS 15.0 or later
└── Device: iPhone 6s or later
```

```
jedAI (Beta)
├── OS: iOS 26.0 or later
├── Device: iPhone 15 Pro or later
└── Setup: Apple Intelligence enabled + on-device model downloaded
```

## iOS Updates

The in-app update checker reads `update.json` from this repository and supports **Stable** and **Legacy** release channels.

## iOS Tech Stack

* **Language:** Swift 5+
* **Frameworks:** SwiftUI, UIKit (hybrid `jedUI` engines), Foundation Models (jedAI)
* **Low-Level Subsystems:** Darwin C APIs (`host_processor_info`, `task_threads`, `host_statistics64`, `task_info`), Metal API

---

# Android

> jedToolKit for **Android**, launching as version **27.1** to match jedToolKit for iOS.

## What's New in v27.1

### Initial Release

jedToolKit is now on Android. The first release includes:

* **jedPhoneInfo:** Detailed information about your device, its hardware, system, and network.
* **jedHWChecker:** Guided hardware tests, including camera, microphone, vibration, Wi-Fi, Cellular/VoLTE, GPS & location, barometer, accelerometer, gyroscope, magnetometer, physical buttons, and battery info.
* **jedBenchmark 2:** CPU and GPU benchmarks (including OpenGL ES and OpenCL compute) with thermal monitoring and saved history.
* **jedRAMChecker & jedDiskChecker:** Live memory usage and memory-pressure events, plus storage speed tests with history.
* **jedTerminal Lite, jedXIP & jedPanicAnalyzer:** A sandboxed terminal, a ZIP archive manager, and an analyzer for your app's crash and exit history.
* **App Manager (Android only):** Browse installed apps, their details and permissions, and open an app or its system App Info page.
* **jedOSSecuCheck:** On-device integrity checks. On a compromised device the app falls back to a reduced toolset (Lite mode).
* **Make It Yours:** Accent color, theme, and a customizable tab bar. App Lock uses your device's screen lock.
* **Software Update:** Checks for new Android releases from within Settings.

### Why 27.1?

jedToolKit for Android launches as version **27.1** instead of 27.0 so that it matches jedToolKit for iOS, which is also on 27.1. Both apps share the same version number.

## Android Modules

| Category         | Module                 | Description                                                                                                                                                                                                                  |
| :--------------- | :--------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Navigation**   | **jedHome**            | Your home for all modules, with a customizable tab bar.                                                                                                                                                                      |
| **Diagnostics**  | **jedPhoneInfo**       | Detailed device information covering system, hardware, CPU, memory, battery, thermal, and sensors.                                                                                                                           |
|                  | **jedRAMChecker**      | Monitors memory usage in real time, including memory-pressure events.                                                                                                                                                        |
|                  | **jedDiskChecker**     | Measures storage performance with live monitoring, saved history, and a free-space overview.                                                                                                                                 |
|                  | **jedHWChecker**       | Guided hardware tests, including camera, microphone, vibration, Wi-Fi, Cellular/VoLTE, GPS & location, barometer, accelerometer, gyroscope, magnetometer, physical buttons, and battery info.                                |
| **Performance**  | **jedBenchmark 2**     | CPU and GPU benchmarks, including OpenGL ES and OpenCL compute, with thermal monitoring that backs off when the phone gets hot, and saved history.                                                                          |
| **Security**     | **jedOSSecuCheck**     | Offline environment assessment with **Fast** and **Deep Core** scan profiles. Looks for root, hooking and injection frameworks (such as Frida and Xposed), debuggers, and tampering. On a compromised device the app falls back to **Lite mode** with a reduced toolset. Emulators are not scanned. |
|                  | **App Lock**           | Protects the app with your device's fingerprint, face, PIN, pattern, or password. If you remove your screen lock, the app unlocks instead of trapping you.                                                                  |
| **Utilities**    | **jedTerminal Lite**   | Sandboxed terminal with real data about your device and the app: device, battery, uptime, storage, memory, and the app's own files.                                                                                          |
|                  | **jedXIP**             | ZIP archive manager for opening, creating, editing, and extracting archives, with protection against unsafe archive paths.                                                                                                   |
|                  | **jedPanicAnalyzer**   | Reads the app's own exit history (including stored ANR and native crash traces on Android 11 and later) and its own log lines. It never reads other apps.                                                                    |
|                  | **App Manager**        | Android only. Lists installed apps that have a launcher icon, with version, size, installer, and permissions, plus shortcuts to open an app or its system App Info page.                                                    |
|                  | **jedAccount**         | Local profile with a name and photo. Nothing leaves the device.                                                                                                                                                              |
|                  | **Settings**           | Accent color, theme, tab bar customization, What's New, Security Disclosure, and Software Update.                                                                                                                            |

## Android Architecture & Security

* **`jedOSSecuCheck` (Core Security Engine):** Evaluates runtime integrity and application health. The engine is written in Java and talks to the app through a platform channel.
* **`jedUI` (Presentation Shell):** Powers navigation, theme synchronization, and profile management. The Android app carries the iOS design across with its own Flutter implementation.
  *Note: `jedUI` is an application interface harness and does not modify or extend Android.*

### Android Permissions

Requested only when a feature needs them:

* **Internet:** update checks only (it reads a small public version file).
* **Camera & Microphone:** the matching tests in jedHWChecker. Microphone test recordings are temporary and deleted when you leave the test.
* **Location:** the GPS & Location Test only. Your location stays on your device and is never sent anywhere.
* **Bluetooth, Wi-Fi state, network state & phone state:** the matching tests in jedHWChecker and device information in jedPhoneInfo.
* **Biometrics:** App Lock and the biometric test.
* **Vibration:** the vibration test.
* **Package visibility:** App Manager lists apps that have a launcher icon, and jedOSSecuCheck checks whether a known root manager is installed. Neither sends anything anywhere.

## Android Requirements

```
jedToolKit for Android
├── OS: Android [minimum version]
└── Device: Any Android phone or tablet (some tests need the matching hardware, such as a barometer)
```

Hardware tests that need a sensor your device doesn't have are marked as unavailable instead of failing.

## Android Updates

**Settings → Software Update** reads `update_android.json` from the `main` branch of this repository. It shows the latest version and what changed, and opens the download page when you tap Update Now.

## Android Tech Stack

* **Language:** Dart (Flutter) for the app, Java for the platform channels
* **Frameworks:** Flutter (Cupertino-style `jedUI`), AndroidX
* **Low-Level Subsystems:** `/proc` and `/sys` readers, `ApplicationExitInfo`, OpenGL ES 3.1 compute, OpenCL

---

# Privacy Principles (iOS and Android)

* **100% Sandbox Compliant:** Works within the stock limits of iOS and Android.
* **Offline-First:** Offline Mode is on by default. Zero telemetry, zero tracking, no cloud sync, and no collection of UDIDs, serial numbers, advertising IDs, or personal data.
* **No Servers:** jedPlatforms does not operate any backend, so there is nowhere for user data to be sent.
* **Local Data Only:** Recents, pins, and benchmark and disk test history stay on your device.
* **Minimal Permissions:** Requested only when a feature needs them.

The full policy is available in each app under **Privacy Policy**.

---

**Developer:** jedPlatforms ([Website](https://jedplatforms.vercel.app))

.--- / . / -.. / .. / .- / ....   / .-. / . / -..
