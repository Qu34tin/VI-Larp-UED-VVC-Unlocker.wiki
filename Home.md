# Ultimate + Vintage Unlocker — Wiki

Welcome to the wiki of the **Ultimate + Vintage Unlocker**: a one-click, native Windows installer (written in Rust) that unlocks the **Ultimate Edition + Vintage Vice City Pack** in your existing game folder and adds controller support — no extraction, no drivers, no launcher modifications.

> **Current version:** v2.0.11 · [Download the latest release](https://github.com/Qu34tin/VI-Larp-UED-VVC-Unlocker/releases/latest/download/UltimateVintageUnlocker.exe)

## Quick start

1. Download `UltimateVintageUnlocker.exe` and close the game.
2. Double-click it — your game folder is auto-detected and pre-filled; adjust with *Browse…* if needed.
3. Pick your controller (**Check controller** helps find the right joystick number).
4. Click **Install + controller**, confirm, and launch the game with your existing launcher as always.

Step-by-step details: [Installation](Installation).

## Supported runners

| Runner | Folder to select | Unlock | Controller |
| --- | --- | --- | --- |
| Gimzzy-Larp / CNF Larp / larp-amd | Folder (or `bin`) containing `larp.exe` | Bundled unlocker DLL | Proxy + slot file |
| Gimzzy 2.0–4.0 (any top-folder name) | Top folder (or `bin`) containing `larp.exe` | Bundled unlocker DLL | Proxy + slot file |
| LarpCity | Folder (or `bin`) containing `larp.exe` | `larp.exe` patched in place + runtime patcher | Proxy, full XInput surface |
| Vodka (vodka-win64) | Folder containing `vodka.exe` | `vodka.exe` license override + runtime patcher | Proxy, full XInput surface (SDL3) |
| MiniXS / MiniVI | Folder containing `MiniXS.exe` / `MiniVI.exe` | Exe license references patched | Proxy beside the exe |

Full details: [Supported-Runners](Supported-Runners).

## Wiki contents

- [Installation](Installation) — download, verification, first run, step-by-step
- [Supported-Runners](Supported-Runners) — per-runner layouts and unlock methods
- [How-It-Works](How-It-Works) — detection, backups, exe patching, runtime patcher, controller proxy
- [Controller-Setup](Controller-Setup) — joystick slots, the built-in diagnostic, common fixes
- [Command-Line-Reference](Command-Line-Reference) — every flag, with examples
- [Recovery-and-Backups](Recovery-and-Backups) — undo anything, restore the original exe/DLL
- [Troubleshooting](Troubleshooting) — problem → fix table
- [Verify-Your-Download](Verify-Your-Download) — published SHA-256 hashes and how to check them
- [Building-From-Source](Building-From-Source) — Rust installer build, proxy DLL rebuild
- [FAQ](FAQ) — SmartScreen/virus warnings, administrator rights, updates, undoing

## Project links

- [Repository](https://github.com/Qu34tin/VI-Larp-UED-VVC-Unlocker)
- [Website](https://qu34tin.github.io/VI-Larp-UED-VVC-Unlocker/)
- [Releases](https://github.com/Qu34tin/VI-Larp-UED-VVC-Unlocker/releases)
- [Issues](https://github.com/Qu34tin/VI-Larp-UED-VVC-Unlocker/issues)

> **Safety note:** the installer and bundled DLLs are unsigned, so Windows SmartScreen will warn you — that is expected for unsigned binaries. A DLL runs code inside the game process; only use it if you trust the source and are entitled to use the content. Every change is backed up first and fully reversible — see [Recovery-and-Backups](Recovery-and-Backups).
