---
name: winrust
description: Use when working with Lemxy/WinRust, its Windows shell plugins, installer, mods, or Rust workspace.
---

# WinRust

Source: https://github.com/Lemxy/WinRust

## Purpose

Assist with WinRust installation, removal, plugin management, building, mod development, and troubleshooting on Windows 10/11 x64.

## Installation

- Download `WinRust.exe` from https://github.com/Lemxy/WinRust/releases/latest.
- Run as administrator and use **Express (recommended)** unless the user explicitly wants custom components.
- Warn that WinRust modifies Explorer/taskbar/search behavior and SmartScreen may warn about the unsigned executable.
- A restore point is created and changes are reversible; users can uninstall from WinRust or Settings.

## Development

- Requires Windows x64, Rust stable 1.85+ with MSVC.
- Build with `powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1`.
- Test with `cargo test --workspace` and `cargo test` in `plugins\rust-search`.
- Preserve original Windows values before changing them so uninstall can restore them.

## Safety

- Do not recommend purge or irreversible changes for routine use.
- For a missing taskbar or desktop, use Ctrl+Alt+Del → Task Manager → Run → `explorer.exe` before removal.
