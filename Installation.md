# Installation

## Requirements

- Windows 10 or 11 (64-bit)
- An existing, supported game folder (see [Supported-Runners](Supported-Runners))
- Write access to that folder — **no administrator rights required**
- The game must be closed while installing (otherwise the DLL/exe is locked)

## Download

Download [`UltimateVintageUnlocker.exe`](https://github.com/Qu34tin/VI-Larp-UED-VVC-Unlocker/releases/latest/download/UltimateVintageUnlocker.exe) from the [latest release](https://github.com/Qu34tin/VI-Larp-UED-VVC-Unlocker/releases/latest). It is a single self-contained executable (~5.5 MB); nothing else is needed. Verify the SHA-256 before running it — see [Verify-Your-Download](Verify-Your-Download).

## First run / SmartScreen

The installer is **unsigned**, so Windows SmartScreen will typically show a blue warning on first launch. That is expected for unsigned binaries. Verify the file hash (see [Verify-Your-Download](Verify-Your-Download)), then choose **More info → Run anyway** only if you trust the source.

## Step-by-step

1. **Close the game** (and any launcher that locks the game folder).
2. **Double-click `UltimateVintageUnlocker.exe`.**
3. **Step 1 — Choose your game folder.** The installer scans Documents, Desktop, Downloads and Program Files and pre-fills the detected folder ("found automatically"). Use **Browse…** to pick another folder. You can select either the top game folder (e.g. `…\Larp`) or its `bin` folder — the installer resolves both, classifies the runner, and validates the exe before touching any file. If the folder is rejected, see [Troubleshooting](Troubleshooting).
4. **Step 2 — Pick your controller.** Select the joystick number (usually `0`). Not sure? Click **Check controller**, move the sticks and buttons for a few seconds — the diagnostic shows live readings and device names; the index whose readings change is the one to select. Details: [Controller-Setup](Controller-Setup).
5. **Step 3 — Confirm and play.** Click **Install + controller**, confirm the summary (runner, exe state, controller slot), then start the game with your existing launcher (`play.cmd`, LarpCity/larp-amd launcher, Vodka launcher, MiniXS, …) exactly as before.

## What gets installed

Into the resolved `bin` folder (or beside the exe for MiniXS/Vodka layouts):

- `xinput1_4.dll` — the controller proxy (or the bundled unlocker DLL, depending on the flow)
- `unlocker_original.dll` — companion payload the proxy forwards controller calls to
- `gimzzy_controller_slot.txt` — your selected joystick slot
- Backups of anything replaced: `xinput1_4.dll.backup-<id>`, and where applicable `<exe>.backup-<id>`

On LarpCity and Vodka, the game exe (`larp.exe` / `vodka.exe`) is also patched in place after a backup. Nothing else in the folder changes — your `play.cmd` launcher is never touched. See [How-It-Works](How-It-Works) for the full picture.

## After a game update

Game updates may overwrite files in `bin`, which can remove the DLL-side unlock — simply rerun the installer; it detects the already-configured setup and only changes what is needed. On **Vodka and LarpCity** the proxy DLL additionally re-applies the license override in memory at every launch, so an update to the game executable alone no longer strips the unlock.

## Uninstall / undo

Anytime, from the installer's **Recovery** card or the command line — see [Recovery-and-Backups](Recovery-and-Backups).
