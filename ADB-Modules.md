# 📦 Virtualized ADB Modules

The **OmniShizuku ADB Module System** enables Android enthusiasts and developers to run system-level enhancements and scripts without rooting the device or modifying system partitions.

---

<p align="center">
  <img src="images/modules.png" alt="Module Manager" width="360" />
</p>

## ⚙️ How ADB Modules Work

1. **Virtual Overlay & Path Injection**:
   - Modules are packaged as standard `.zip` archives containing an `install.sh`, `module.prop`, and optional executable payloads.
   - When enabled, OmniShizuku injects the module's binaries into the execution PATH of elevated shell sessions.
2. **Non-Root Persistence**:
   - Unlike Magisk modules which hook init stages, OmniShizuku modules operate via UID 2000 (`shell`) privileges, making them completely safe from bootloops.
3. **Hot Toggling**:
   - Modules can be enabled or disabled instantly without restarting the Android operating system.

