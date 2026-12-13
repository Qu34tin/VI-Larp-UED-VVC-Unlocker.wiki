# Troubleshooting

| Problem | Fix |
| --- | --- |
| **Folder rejected** | Pick the `bin` folder containing `larp.exe` (or the folder containing `vodka.exe` / `MiniXS.exe`). The installer validates the layout and refuses unsupported folders. On the command line you may also pass the exe file itself. |
| **File-in-use / permission error** | Close the game (and any launcher locking the folder) and make sure your account can write to the selected folder. No administrator rights are needed. |
| **"Already installed"** | The DLL in the folder already matches the bundled one — nothing was changed. The controller slot can still be updated by rerunning the install. |
| **Controller not recognised in game** | (1) Use installer **v2.0.7 or newer** — earlier proxies lacked `XInputEnable` & friends, which SDL3 (Vodka) and LarpCity require. (2) Rerun the installer so the fixed proxy + `unlocker_original.dll` are in the folder the game loads from. (3) Re-pick the slot with **Check controller** — device numbers shift when devices are reconnected. See [Controller-Setup](Controller-Setup). |
| **Controller shows in the diagnostic but not in game** | The diagnostic reads Windows APIs, not the game. Try a different slot number; verify `xinput1_4.dll` + `unlocker_original.dll` sit beside the exe the game launches (a game update may have overwritten them — rerun the installer). |
| **After a game update the unlock is gone** | Updates may overwrite `bin` files — rerun the installer. On Vodka/LarpCity the runtime patcher re-applies the unlock in memory every launch, so an exe-only update no longer strips it (but a replaced DLL still needs a reinstall). |
| **Windows SmartScreen warning** | Expected: the binaries are unsigned. Verify the SHA-256 on [Verify-Your-Download](Verify-Your-Download), then choose **More info → Run anyway** only if you trust the source. |
| **Antivirus flags the DLL** | Unsigned DLLs that patch a game exe trip heuristic detections. The payload's origin has not been independently verified — decide based on the hashes and source, or don't use it. See the safety note on [Home](Home). |
| **Installer can't find my game automatically** | Auto-detection scans Documents, Desktop, Downloads and Program Files. Use **Browse…** and select the folder (top folder or `bin`) manually. |
| **Wrong joystick slot selected** | Run **Check controller**, note the index that reacts, rerun the installer, and pick that number. Only `gimzzy_controller_slot.txt` changes. |
| **Want to undo everything** | Use the **Recovery** card (restore backups / restore original exe / disable unlocker) or the `--restore-*` flags. See [Recovery-and-Backups](Recovery-and-Backups) (for Vodka, rename `vodka.exe.backup-<id>` back manually). |

Still stuck? Open an [issue](https://github.com/Qu34tin/VI-Larp-UED-VVC-Unlocker/issues) with: runner/folder layout, installer version, the exact message shown, and — for controller problems — the `--check-controller` output.
