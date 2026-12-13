# FAQ

### Is this a virus? Windows says the file is unrecognised.

No — SmartScreen flags **unsigned** binaries, and this installer (and the bundled DLLs) has no Authenticode signature, so the warning is expected. Verify the SHA-256 hash on [Verify-Your-Download](Verify-Your-Download). That said, a DLL runs code inside the game process and the payload's origin has not been independently verified: only use it if you trust the source and are entitled to use the content.

### Do I need administrator rights or drivers?

No. The installer never asks for elevation and installs no drivers. You only need write access to the selected game folder, and the game must be closed while installing.

### Which folder do I pick?

The `bin` folder containing `larp.exe` (or the top folder above it) for Gimzzy/CNF/LarpCity/larp-amd; the folder containing `vodka.exe` for Vodka; the folder containing `MiniXS.exe`/`MiniVI.exe` for MiniXS. If the installer found your folder automatically, keep it. Details: [Supported-Runners](Supported-Runners).

### My controller doesn't work in game. What now?

First make sure you're on installer **v2.0.7+** (earlier proxies broke SDL3/LarpCity gamepad init) and rerun it. Then run **Check controller** / `--check-controller`, move the sticks, and select the joystick index that reacts. Full guide: [Controller-Setup](Controller-Setup).

### Does it work after a game update?

Updates can overwrite files in `bin` — rerun the installer. On Vodka and LarpCity the proxy DLL re-applies the license override in memory at every launch, so an exe-only update no longer strips the unlock. See [How-It-Works](How-It-Works).

### How do I undo the installation?

Use the **Recovery** card in the installer (restore a backup, restore the original unlocker/exe, or disable the unlocker) or the `--restore-*` command-line flags. For Vodka, rename `vodka.exe.backup-<id>` back to `vodka.exe`. See [Recovery-and-Backups](Recovery-and-Backups).

### How does the unlock work on LarpCity / Vodka?

Licensing lives inside the exe on those runners. Setup patches the exe (with a backup first) — five verified byte sites for recognised `larp.exe` builds, the `is_license_valid` override fallback otherwise, and the override for `vodka.exe` — and the proxy DLL re-applies the override in memory on every launch. Details: [How-It-Works](How-It-Works).

### Is anything sent anywhere / are drivers installed?

No. The installer works fully offline on your local folder; the controller diagnostic only reads Windows APIs locally and saves nothing. No drivers, no services, no scheduled tasks.

### Where do I report a problem?

Open an [issue](https://github.com/Qu34tin/VI-Larp-UED-VVC-Unlocker/issues) with your runner/folder layout, installer version, the exact message shown, and (for controller issues) the `--check-controller` output.
