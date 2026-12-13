# How It Works

The installer is a single native Rust executable (egui wizard). Conceptually it does five things, in order:

## 1. Detection & validation

The selected folder is normalized (top folder → `bin` folder, or the exe file itself → its folder) and the game exe is classified:

- by **SHA-256** against known builds (e.g. the known `vodka.exe` hash),
- then by **filename** (`larp.exe`, `vodka.exe`, `MiniXS.exe`, `MiniVI.exe`),
- corroborated by the package `BUILD.txt` or the folder name (Gimzzy 2.0–4.0 variants, CNF forks, …).

Foreign or unrecognised files are refused rather than overwritten. The existing `xinput1_4.dll` in the folder is hash-checked before any replacement.

## 2. Backup first

Every file the installer replaces is backed up in the same folder with a unique name — `xinput1_4.dll.backup-<id>`, `larp.exe.backup-<id>`, `vodka.exe.backup-<id>`, `MiniXS.exe.backup-<id>` — before anything changes. Writes are staged and hash-verified before they land, and your `play.cmd` launcher is never touched. This makes every operation reversible from the **Recovery** card (see [Recovery-and-Backups](Recovery-and-Backups)).

## 3. Exe patching (where licensing lives in the exe)

Some runners check licences inside the exe itself, so the exe is patched in place after backup:

- **LarpCity (`larp.exe`):** five exact byte sites (each required to match exactly once for recognised builds); unrecognised builds fall back to the `is_license_valid` override (`mov al,1; ret` over the check's head).
- **Vodka (`vodka.exe`):** the `is_license_valid` override. Its S0–S3-style sites don't match LarpCity's, so the override is the patch — the same approach as Gimzzy UPDATED builds.
- **MiniXS/MiniVI:** the exe's license-object references are retargeted from the offline console to the valid tag.

CLI equivalents: `--patch-larpcity-exe [--force]`, `--patch-minixs-exe` (see [Command-Line-Reference](Command-Line-Reference)).

## 4. Runtime patcher (update-proof unlock)

The installed proxy DLL (`xinput1_4.dll`) carries a small runtime patcher: on `DLL_PROCESS_ATTACH` it spawns a worker thread that scans the host exe's loaded image for the `is_license_valid` pattern (`lea rax,[rip+disp]; cmp rdx,rax; sete al; ret`) and patches its head in memory to `mov al,1; ret` (with `VirtualProtect` + cache flush).

Because this runs **at every launch**, a game update that replaces the exe on disk cannot strip the unlock on Vodka/LarpCity — the next start re-applies the override in memory. This is the "survives exe updates" mechanism.

## 5. Controller proxy (full XInput surface)

The same DLL is an XInput 1.4 proxy. It exports **all standard XInput functions by name at their original ordinals** — 2 `XInputGetState`, 3 `XInputSetState`, 4 `XInputGetCapabilities`, 5 `XInputEnable`, 6 `XInputGetAudioDeviceIds`, 7 `XInputGetBatteryInformation`, 8 `XInputGetKeystroke` — because runners like Vodka (SDL3) and LarpCity load the surface by name and refuse to initialize gamepad input when a function is missing (the bug behind "controller not recognised" before v2.0.7).

Each call is resolved dynamically:

1. the companion `unlocker_original.dll` installed beside it, then
2. the system `xinput1_4.dll` (`System32`), then
3. your configured legacy joystick slot (`joyGetPosEx` via winmm, slot read from `gimzzy_controller_slot.txt` next to the DLL), mapped to XINPUT_GAMEPAD (buttons, POV hat, both sticks).

See [Controller-Setup](Controller-Setup) for picking the right slot.
