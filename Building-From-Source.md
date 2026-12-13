# Building From Source

## Prerequisites

- [Rust](https://rustup.rs) with `cargo` on PATH (installer)
- Visual Studio Build Tools (MSVC `cl.exe` + Windows 10/11 SDK) — only for rebuilding the proxy DLL and embedding the exe icon

## Build the installer

```powershell
cargo build --release --manifest-path installer-rust/Cargo.toml
Copy-Item installer-rust\target\release\larp-unlocker-installer.exe .\UltimateVintageUnlocker.exe
```

Notes:

- The payloads are embedded at compile time (`include_bytes!`): the bundled unlocker DLL (`xinput1_4.dll` in the repo root) and the controller proxy (`proxy/xinput1_4.dll`). The installer refuses mismatched payloads at install time.
- The exe icon is embedded by the `winresource` build dependency (`installer-rust/build.rs`) when the Windows SDK resource compiler is available; otherwise the build continues with a warning and no icon.
- Run the test suite (16 tests: detection, patch cycles, backup/restore, controller slot, end-to-end beta install):

```powershell
cargo test --manifest-path installer-rust/Cargo.toml
```

## Rebuild the controller proxy

Open the *x64 Native Tools Command Prompt* (installed with Visual Studio), then from the repo root:

```bat
cl -nologo -LD -W3 -GS- -DNDEBUG proxy\proxy.c proxy\proxy.def -Feproxy\xinput1_4.dll winmm.lib
```

After rebuilding, update `EXPECTED_PROXY_HASH` in `installer-rust/src/core.rs` to the new file's SHA-256:

```powershell
Get-FileHash proxy\xinput1_4.dll -Algorithm SHA256
```

then rebuild the installer. The export surface must stay complete (ordinals 2–8: GetState, SetState, GetCapabilities, Enable, GetAudioDeviceIds, GetBatteryInformation, GetKeystroke) — SDL3/LarpCity fail gamepad init if any standard XInput function is missing.

## Repository layout

| Path | Contents |
| --- | --- |
| `installer-rust/` | Native installer (Rust + egui): wizard GUI, file operations, exe patching, controller diagnostic; `build.rs` embeds the icon via `winresource` |
| `proxy/` | Controller-proxy C source (`proxy.c`, `mapping.h`), `proxy.def` exports, prebuilt `xinput1_4.dll` |
| `xinput1_4.dll` | Bundled unlocker payload (embedded at build time) |
| `assets/` | Project banner artwork |
| `docs/` | Project website (GitHub Pages) |

## License

Installer source code is MIT licensed (see `LICENSE` in the repo). The bundled DLL payloads, artwork and website assets are not covered by that license and are provided as-is without warranty.
