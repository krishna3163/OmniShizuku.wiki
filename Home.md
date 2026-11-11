# Welcome to the OmniShizuku Wiki!

Welcome to the **OmniShizuku** project documentation hub. OmniShizuku is an enhanced, multi-module Android system management framework built upon Shizuku, incorporating autonomous diagnosis (AGY Shell / Comput Agent), stealth stubbing, advanced ADB module virtualization, Call Recorder modeling, WallYou wallpaper integration, and security-hardened toolchains.

---

## 🗺️ Project Roadmap & Milestones

| Milestone | Target Status | Key Deliverables |
| :--- | :--- | :--- |
| **v1.0.0-alpha** | **Completed** | Initial core migration, Android Gradle Plugin 9.5+, OpenJDK 21, multi-module consolidation. |
| **v1.0.0-rc** | **Active / Current** | AGY Shell debugging, autonomous bug remediation, Maestro E2E test flows, full SAST/CodeQL/MobSF clean passes. |
| **v1.1.0** | **Upcoming** | Android 17 compatibility validations, advanced kernel module sandboxing, and expanded Tasker automation plugins. |

---

## 📊 Current Project Status

- **Android SDK Target**: API 37 (`Android 16 / VanillaIceCream+`)
- **Minimum Supported SDK**: API 26 (`Android 8.0 Oreo`)
- **Compilation Toolchain**: OpenJDK 21, AGP 9.5.0-rc01, Kotlin 2.4.21, NDK 29.0.14206865, CMake 3.22.1
- **Security & Quality Status**:
  - **CodeQL SAST**: Active & Passing
  - **MobSF Scanner**: Integrated with `.mobsf` rule suppressions
  - **Code Scanning Alerts**: 0 Open
  - **Dependabot Alerts**: 0 Open
  - **Secret Scanning Alerts**: 0 Open
  - **Unit Tests**: 63/63 passing (100% pass rate)

---

## 📚 Core Documentation Index

- [Integration Architecture](https://github.com/krishna3163/OmniShizuku/blob/main/docs/integration-architecture.md) — Architectural blueprints & component interactions
- [Comput Agent Guide](https://github.com/krishna3163/OmniShizuku/blob/main/docs/comput-agent.md) — Built-in autonomous terminal engine & bug diagnosis
- [ADB Modules Guide](https://github.com/krishna3163/OmniShizuku/blob/main/docs/adb-modules-guide.md) — Shizuku ADB module virtualization and APIs
- [Stealth & Stubs](https://github.com/krishna3163/OmniShizuku/blob/main/docs/stealth-and-stubs.md) — Detection evasion and root/hook stubs
- [NightDog Overview](https://github.com/krishna3163/OmniShizuku/blob/main/docs/nightdog.md) — Background monitoring and keep-alive subsystem
- [Tasker Plugin Guide](https://github.com/krishna3163/OmniShizuku/blob/main/docs/tasker-plugin.md) — Automation integration and intent specifications
- [Compatibility Matrix](https://github.com/krishna3163/OmniShizuku/blob/main/docs/compatibility-matrix.md) — Device manufacturer (OneUI, HyperOS, ColorOS, Pixel) matrix
- [Autonomous Test Report](https://github.com/krishna3163/OmniShizuku/blob/main/docs/qa/autonomous-test-report.md) — Regression suites and Maestro flow coverage

---

## 🛠️ Quick Start & Build Instructions

```bash
# Clone the repository
git clone https://github.com/krishna3163/OmniShizuku.git
cd OmniShizuku

# Build manager APK
./gradlew :manager:assembleDebug --no-daemon

# Run all unit tests
./gradlew testDebugUnitTest --no-daemon
```