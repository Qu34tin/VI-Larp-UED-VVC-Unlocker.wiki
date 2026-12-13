# Recovery and Backups

Everything the installer changes is reversible. Every replaced file is backed up in the same folder with a unique `backup-<id>` suffix **before** it is changed, and the **Recovery** card in the wizard can undo any of it at any time.

## Backup files

| File | Protects |
| --- | --- |
| `xinput1_4.dll.backup-<id>` | The DLL that was in `bin` before installation |
| `larp.exe.backup-<id>` | The pristine `larp.exe` before the LarpCity patch |
| `vodka.exe.backup-<id>` | The pristine `vodka.exe` before the Vodka patch |
| `MiniXS.exe.backup-<id>` | The pristine `MiniXS.exe`/`MiniVI.exe` before patching |

Backups live beside the files they protect. The installer's `play.cmd` launcher is never modified.

## Recovery card actions

Open the installer on an already-configured folder — the **Recovery** card offers:

- **Restore a backup** — pick a `xinput1_4.dll.backup-<id>` listed for the folder and put it back as `xinput1_4.dll`.
- **Restore original unlocker** — reinstall the bundled unlocker DLL (controller proxy disabled; the proxy is backed up first).
- **Disable unlocker** — move the exact bundled unlocker DLL out of `bin` into a backup, leaving no `xinput1_4.dll` behind.
- **Restore original larp.exe** — put back the pristine `larp.exe` from the newest `larp.exe.backup-<id>`; the patched exe is backed up first, so this is itself reversible.
- **Restore original MiniXS.exe** — same, for `MiniXS.exe`/`MiniVI.exe`.

## Command-line equivalents

```powershell
UltimateVintageUnlocker.exe --restore-larp-backup <folder>
UltimateVintageUnlocker.exe --restore-minixs-backup <folder>
```

(See [Command-Line-Reference](Command-Line-Reference).)

## Vodka note

Exe restore in the Recovery card currently targets `larp.exe`. For a Vodka folder, undo manually: close anything using `vodka.exe`, rename the newest `vodka.exe.backup-<id>` back to `vodka.exe`. (Renaming the patched exe aside first keeps it recoverable the same way.)

## Foreign backups are protected

Restore operations verify integrity before swapping files: a backup whose contents don't match what the installer recorded is refused with a clear error instead of being installed blindly.
