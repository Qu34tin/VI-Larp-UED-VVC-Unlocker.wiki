# Supported Runners

The installer auto-detects and validates your folder. You may pick either the top game folder or its `bin` folder (or, on the command line, the exe file itself) — the installer resolves the layout, shows which executable and runner it detected, and refuses anything that is not a supported layout.

## Gimzzy-Larp / CNF Larp / larp-amd

- **Select:** the game folder or its `bin` folder containing `larp.exe`.
- **Unlock:** the bundled unlocker DLL (`xinput1_4.dll`) placed in `bin`.
- **Controller:** proxy DLL + `gimzzy_controller_slot.txt`; the proxy forwards XInput calls to the companion `unlocker_original.dll`, then system XInput, then your joystick slot.

## Gimzzy 2.0–4.0 variants (any top-folder name)

- **Select:** the top folder (any name across Gimzzy releases) or its `bin` folder containing `larp.exe`.
- **Unlock / controller:** identical to Gimzzy-Larp above. Folder-name variants are accepted automatically as long as the corroborating exe is present.

## LarpCity (larpcity / larp)

LarpCity is an Xbox-emulator runner whose licensing lives inside `larp.exe` itself, so the DLL alone is not enough.

- **Select:** the game folder or its `bin` folder containing `larp.exe`.
- **Unlock:** setup patches `larp.exe` in place — five exact byte sites for recognised builds (each verified unique), with the `is_license_valid` override fallback for unrecognised builds. The original is backed up first as `larp.exe.backup-<id>`.
- **Runtime patcher:** the installed proxy DLL re-applies the `is_license_valid` override in memory on every launch, so LarpCity exe updates cannot strip the unlock.
- **Controller:** proxy DLL exporting the full standard XInput surface (ordinals 2–8).
- **Undo:** **Recovery → Restore original larp.exe**, or `--restore-larp-backup` (see [Recovery-and-Backups](Recovery-and-Backups)).

## Vodka (vodka-win64)

Vodka is a standalone NVIDIA RTX runner (a fork of larp) that launches **your own copy** of the Xbox Series title; the folder contains `vodka.exe`, `vodka-launcher.exe` and `SDL3.dll` — no original game files.

- **Select:** the folder containing `vodka.exe`.
- **Unlock:** setup patches `vodka.exe`'s `is_license_valid` check to always report licences as valid (original backed up first as `vodka.exe.backup-<id>`).
- **Runtime patcher:** the proxy DLL re-applies the override in memory at every launch, so Vodka updates cannot strip the unlock.
- **Controller:** proxy DLL exporting the complete standard XInput surface (GetState, SetState, GetCapabilities, Enable, GetAudioDeviceIds, GetBatteryInformation, GetKeystroke). This matters because SDL3 loads these functions **by name** and aborts gamepad initialization if any is missing — the cause of the "controller not recognised" issue fixed in v2.0.7.
- **Undo:** rename `vodka.exe.backup-<id>` back to `vodka.exe` (the Recovery card's exe restore currently targets `larp.exe`).

## MiniXS / MiniVI

- **Select:** the folder containing `MiniXS.exe` or `MiniVI.exe` (MiniXS ships a loose exe with no `bin` folder).
- **Unlock:** setup patches the exe's license-object references in place (original backed up as `MiniXS.exe.backup-<id>`), plus installs the controller DLL beside the exe.
- **Undo:** **Recovery → Restore original MiniXS.exe**, or `--restore-minixs-backup`.

## Detection notes

- Runner classification uses the exe's SHA-256 against known builds first, then filename (`vodka.exe`, `minixs.exe`, `larp.exe`, …), corroborated by the package `BUILD.txt` or folder name.
- Anything unrecognised or foreign is **refused, never overwritten** — including a `xinput1_4.dll` that doesn't match the bundled payload (move it aside yourself if you intentionally replaced it).
- Already-configured folders are detected: rerunning the installer on an installed folder only updates what changed (e.g. the controller slot).
