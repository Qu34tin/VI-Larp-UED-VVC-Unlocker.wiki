# Command-Line Reference

Every wizard action is also available as a flag. Unless noted otherwise, `<folder>` accepts the top game folder, its `bin` folder, or the exe file itself, and both `--flag <path>` and `--flag=<path>` forms work.

| Command | Effect |
| --- | --- |
| `--check-controller [seconds]` | Live controller diagnostic for 1–120 seconds (default 15). |
| `--patch-larpcity-exe <folder> [--force]` | Patch `larp.exe` / `vodka.exe` in place. `--force` also patches unrecognised builds via the `is_license_valid` override fallback. |
| `--restore-larp-backup <folder>` | Restore the pristine `larp.exe` from its newest backup (the patched exe is backed up first). |
| `--patch-minixs-exe <folder>` | Patch the license references in `MiniXS.exe` / `MiniVI.exe` in place. |
| `--restore-minixs-backup <folder>` | Restore the pristine MiniXS/MiniVI exe from its newest backup. |
| `--patch-icon <folder-or-exe>` | Replace the runner exe's icon with the embedded GTA VI icon (original backed up as `<exe>.icon-backup` first). Works for every runner (Gimzzy/LarpCity `larp.exe`, Vodka `vodka.exe`, MiniXS/MiniVI). Also available as **Patch exe icon (GTA VI)** in the installer's Recovery card. |

## Examples

```powershell
# Controller diagnostic
UltimateVintageUnlocker.exe --check-controller 15

# Patch a LarpCity / Vodka folder (recognised or unrecognised build)
UltimateVintageUnlocker.exe --patch-larpcity-exe C:\Games\LarpCity
UltimateVintageUnlocker.exe --patch-larpcity-exe C:\Games\vodka-win64 --force

# Undo the exe patch
UltimateVintageUnlocker.exe --restore-larp-backup C:\Games\LarpCity

# Patch / restore MiniXS
UltimateVintageUnlocker.exe --patch-minixs-exe C:\Games\MiniXS
UltimateVintageUnlocker.exe --restore-minixs-backup C:\Games\MiniXS
```

## Notes

- Exit code `0` = success, `1` = error (message printed), `2` = usage error (e.g. conflicting flags or a missing folder value).
- Pass only one of `--patch-larpcity-exe` / `--restore-larp-backup` (likewise for the MiniXS pair).
- CLI/diagnostic windows pause for Enter before closing when they created the console. Set `LARP_NO_PAUSE=1` to skip the pause:

```powershell
$env:LARP_NO_PAUSE = '1'; .\UltimateVintageUnlocker.exe --check-controller 5
```

- With no flags, the installer opens the GUI wizard.
