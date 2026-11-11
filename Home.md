# 🚀 Welcome to the OmniShizuku Wiki!

<p align="center">
  <img src="images/logo.png" alt="OmniShizuku Logo" width="180" />
</p>

<p align="center">
  <b>The next-generation Android elevated execution, system virtualization, and autonomous diagnostic environment.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/API-26%20to%2037-blue.svg" alt="API Support" />
  <img src="https://img.shields.io/badge/Kotlin-2.4.21-purple.svg" alt="Kotlin Version" />
  <img src="https://img.shields.io/badge/NDK-29.0-green.svg" alt="NDK Version" />
  <img src="https://img.shields.io/badge/Tests-63%2F63%20Passing-brightgreen.svg" alt="Test Status" />
  <img src="https://img.shields.io/badge/Security-0%20Alerts-success.svg" alt="Security Alerts" />
</p>

---

## 📖 Table of Contents
- [Overview & Vision](#-overview--vision)
- [System Architecture](#-system-architecture)
- [Visual Tour & App UI](#-visual-tour--app-ui)
- [Core Features Deep Dive](#-core-features-deep-dive)
  - [1. AGY Shell & Autonomous Comput Agent](#1-agy-shell--autonomous-comput-agent)
  - [2. Virtualized ADB & System Modules](#2-virtualized-adb--system-modules)
  - [3. Application Management & Permission Control](#3-application-management--permission-control)
  - [4. ShizuWall & Dynamic Wallpaper Engine](#4-shizuwall--dynamic-wallpaper-engine)
  - [5. Labs & Advanced Diagnostic Stubs](#5-labs--advanced-diagnostic-stubs)
  - [6. NightDog Background Keep-Alive](#6-nightdog-background-keep-alive)
- [Roadmap & Release Milestones](#-roadmap--release-milestones)
- [Developer & Build Guide](#-developer--build-guide)

---

## 🌟 Overview & Vision

**OmniShizuku** expands the proven foundation of Shizuku into a comprehensive, hardened Android system toolkit. While traditional Shizuku allows third-party applications to run with ADB or root permissions via standard binder transactions, **OmniShizuku** adds:
1. **Autonomous Diagnostics (`AGY Shell` / `Comput Agent`)**: Self-healing crash analysis, real-time log ingestion, command execution, and automated remediation.
2. **ADB Module Virtualization**: Run modular system tweaks, hooks, and virtualized packages without flashing Magisk/KernelSU modules.
3. **Enterprise & Stealth Management**: Device Owner provisions, root/hook detection evasion stubs, and hidden API reflection engines.
4. **Complete Media & System Utilities**: Call recording engine, WallYou wallpaper integrations, and background keep-alive daemons (`NightDog`).

---

## 🏛 System Architecture

OmniShizuku coordinates seamlessly between user-space applications, manager controls, privileged native daemons, and system server interfaces:

```text
+-------------------------------------------------------------------+
|                   Client Apps & Tasker Plugins                    |
|    - Shizuku Client Apps     - Tasker Automation    - WallYou     |
+---------------------------------+---------------------------------+
                                  | (AIDL Binder IPC / Broadcasts)
                                  v
+-------------------------------------------------------------------+
|               OmniShizuku Manager (moe.shizuku.manager)           |
|    - Jetpack Compose UI              - AGY Terminal Engine        |
|    - Comput Autonomous Agent         - Virtualized Module Loader  |
+---------------------------------+---------------------------------+
                                  | (PTY Pipes & Server IPC)
                                  v
+-------------------------------------------------------------------+
|                OmniShizuku Server (UID 2000 / UID 0)              |
|    - Shizuku Service Binder          - rish PTY Client            |
|    - NightDog Keep-Alive Daemon      - DFRoot Sandbox             |
+---------------------------------+---------------------------------+
                                  | (Privileged System Trampoline)
                                  v
+-------------------------------------------------------------------+
|                   Android OS Platform (API 26 - 37)               |
|    - ActivityManager / PackageManager Services                     |
|    - Binder IPC Driver & SELinux Domain Transition                |
+-------------------------------------------------------------------+
```

---

## 📸 Visual Tour & App UI

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="images/home.png" alt="Home Dashboard" width="360" /><br />
      <b>Home Dashboard</b><br />
      <i>Status overview, wireless debugging pairing, and root activation toggle.</i>
    </td>
    <td align="center" width="50%">
      <img src="images/manage_apps.png" alt="Authorized Applications" width="360" /><br />
      <b>Application Permissions</b><br />
      <i>Granular per-application ADB binder access granting and revocation.</i>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="images/comput.png" alt="Comput Autonomous Agent" width="360" /><br />
      <b>AGY Comput Agent</b><br />
      <i>Real-time system diagnostics, logcat inspection, and automated bug reporting.</i>
    </td>
    <td align="center" width="50%">
      <img src="images/modules.png" alt="Module Manager" width="360" /><br />
      <b>Virtualized ADB Modules</b><br />
      <i>Install and control system scripts and user-space enhancements dynamically.</i>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="images/labs_tools.png" alt="Labs & Diagnostic Tools" width="360" /><br />
      <b>Labs & System Tools</b><br />
      <i>Root checkers, hook detection diagnostics, and package disablers.</i>
    </td>
    <td align="center" width="50%">
      <img src="images/shizuwall.png" alt="ShizuWall Engine" width="360" /><br />
      <b>ShizuWall & Wallpaper Engine</b><br />
      <i>System-level wallpaper modifications without OEM launcher restrictions.</i>
    </td>
  </tr>
</table>

---

## 🔬 Core Features Deep Dive

### 1. AGY Shell & Autonomous Comput Agent
OmniShizuku includes an embedded intelligent terminal agent (`AgyCliEngine`) and UI screen (`ComputScreen`):
- **Autonomous Remediation**: Analyzes log outputs, catches binder disconnects, and automatically generates reproducible diagnostic packages.
- **Safety Guards**: Detects inactive binder states to prevent spurious crash reports and protects user privacy by redacting device identifiers.
- **PTY Native Execution**: Full interactive terminal session using native pseudo-terminals (`rish`).

### 2. Virtualized ADB & System Modules
Enables non-root and rooted devices to run modular enhancements:
- Dynamic mounting and environment path injection for scripts.
- Sandboxed isolation preventing conflicts with device OEM security layers.

### 3. Application Management & Permission Control
- Real-time notification of client apps requesting elevated binder tokens.
- Automatic revocation for uninstalled or tampered client APKs.
- Device Owner provisioning and Knox/SELinux compatibility profiles.

### 4. ShizuWall & Dynamic Wallpaper Engine
- Directly interfaces with Android's `IWallpaperManager` via privileged binder.
- Bypasses OEM restrictions on Xiaomi HyperOS, Samsung OneUI, and ColorOS.

### 5. Labs & Advanced Diagnostic Stubs
- **Anti-Detection Testbeds**: Tests root evasion against SafetyNet, Play Integrity, and enterprise MDM scanners.
- **Local Shell**: Embedded local terminal with search, copy, and syntax highlighting.

### 6. NightDog Background Keep-Alive
- A persistent daemon preventing OEM background app killers (e.g. Samsung Phantom Process Killer) from terminating the active ADB pairing daemon.

---

## 🗺️ Roadmap & Release Milestones

```text
[v1.0.0 Alpha]              [v1.0.0 RC (Current)]             [v1.1.0 (Upcoming)]
      |                              |                                |
  Core Shizuku Refactor       AGY Comput Terminal             Android 17 Validation
  Gradle 9.5 & JDK 21         0 Security Alerts               Multi-Device Mesh ADB
  Multi-Module Structure      63/63 Automated Unit Tests      Extended Tasker Plugins
```

| Milestone | Status | Key Highlights |
| :--- | :--- | :--- |
| **v1.0.0-alpha** | **Completed** | Clean architectural separation (`:server`, `:starter`, `:manager`, `:database`, `:wallpaper-apis`, `:nightdog`). |
| **v1.0.0-rc** | **Active** | 63 automated tests with 100% pass rate, CodeQL SAST integration, zero vulnerabilities. |
| **v1.1.0** | **Planned** | Enhanced Android 17 readiness, automated cross-device ADB pairing via QR code mesh, expanded Tasker actions. |

---

## 💻 Developer & Build Guide

### Prerequisites
- **JDK**: OpenJDK 21
- **Android SDK**: Build Tools `37.0.0`, NDK `29.0.14206865`, CMake `3.22.1`

### Build Command
```bash
# Clone the repository
git clone https://github.com/krishna3163/OmniShizuku.git
cd OmniShizuku

# Compile Manager APK
./gradlew :manager:assembleDebug --no-daemon

# Execute Full Automated Unit Test Suite
./gradlew testDebugUnitTest --no-daemon
```

---

<p align="center">
  <b>OmniShizuku Project</b> &bull; Maintained by <a href="https://github.com/krishna3163">@krishna3163</a>
</p>
