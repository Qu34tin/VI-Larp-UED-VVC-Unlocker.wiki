# Verify Your Download

The installer and bundled DLLs are **unsigned**, so Windows SmartScreen will warn you. Use the SHA-256 hashes below to confirm your files match the published ones.

## Published hashes (v2.0.11)

| File | SHA-256 |
| --- | --- |
| `UltimateVintageUnlocker.exe` (v2.0.11 installer) | `F02051691306D57BAFD28E3F7626C89A591CE2107A77E527BDDDBBF13AB4ED5E` |
| Bundled unlocker DLL (`xinput1_4.dll`) | `9DFEAE0B32A3E39377906707148235792CB167432911CAC60360B05D69533ECF` |
| Controller-proxy DLL (`proxy/xinput1_4.dll`) | `2F080DCC3B116133003AEBB59D2F94A6767907E85B5A4AC41F7AA6C45AA5023A` |

## How to check (PowerShell)

```powershell
Get-FileHash -LiteralPath '.\UltimateVintageUnlocker.exe' -Algorithm SHA256
```

Compare the `Hash` column with the table above — it must match exactly. To check a DLL inside your game folder:

```powershell
Get-FileHash -LiteralPath 'C:\Games\YourGame\bin\xinput1_4.dll' -Algorithm SHA256
```

## What a matching hash does (and doesn't) prove

A matching hash proves your file is byte-identical to the published one. It says nothing about safety: the bundled DLL payload's origin has not been independently verified, and a DLL runs code inside the game process. Only proceed if you trust the source and are entitled to use the content. Every change the installer makes is backed up first and reversible — see [Recovery-and-Backups](Recovery-and-Backups).

## Older releases

Hashes for older installers are in the [README](https://github.com/Qu34tin/VI-Larp-UED-VVC-Unlocker#verify-your-download) history and each release's notes. Always prefer the [latest release](https://github.com/Qu34tin/VI-Larp-UED-VVC-Unlocker/releases/latest).
