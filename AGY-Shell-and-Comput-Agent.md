# 🤖 AGY Shell & Autonomous Comput Agent

OmniShizuku features an innovative, embedded autonomous diagnostic runtime known as the **AGY Shell** and **Comput Agent**.

---

## 🎯 Purpose & Capabilities

Traditional Android terminal utilities fail silently when system permissions or binder handles disconnect. The **Comput Agent** acts as an autonomous pair-programmer and system debugger directly on your Android device:

<p align="center">
  <img src="images/comput.png" alt="Comput UI" width="360" />
</p>

### Key Features
1. **Interactive Terminal (`AgyCliEngine`)**:
   - Executes commands inside the elevated `rish` environment.
   - Built-in regex search, text selection, and multi-line script execution.
2. **Autonomous Crash Diagnosis (`agy bug-report`)**:
   - Captures logcat buffers, stacktraces, and system environment info upon failure.
   - Filters out harmless localized warning messages (e.g. standard empty output indicators).
   - Prompts for issue context if invoked interactively without arguments.
3. **Safety & Inactive Guarding**:
   - Automatically checks `Shizuku.pingBinder()` before initiating operations.
   - Disables reporting triggers gracefully when Shizuku service is not running to avoid false positive error reports.
4. **Auto-Fix Remediator**:
   - Ingests stderr logs and recommends immediate shell fixes (e.g. restarting ADB server, adjusting SELinux permissive flags for testing, or granting missing appops permissions).

