# Controller Setup

Controller support comes from the installed XInput proxy DLL. It forwards gamepad calls to the companion unlocker, then to Windows' own XInput, and finally to the legacy joystick API for the slot you selected (`gimzzy_controller_slot.txt` beside the DLL). Picking the right slot is the only manual step.

## Picking the joystick number

- Slots are numbered starting at `0`; for most single-controller setups, `0` is correct.
- The wizard's **Check controller** button (or `--check-controller` on the command line) samples Windows XInput and the legacy joystick API live for 15 seconds and prints device names and stick/button readings. Move every control for a couple of seconds — the index whose readings change is the number to select.
- Reconnecting devices (or plugging in a wheel/HOTAS) can shift numbering — if the controller stops working, rerun the check and re-pick the slot, then rerun the installer (only the slot file changes).

## Running the diagnostic

```powershell
UltimateVintageUnlocker.exe --check-controller        # 15 seconds (default)
UltimateVintageUnlocker.exe --check-controller 30     # 1–120 seconds
```

From a terminal it prints into that terminal; from the wizard it opens its own console window (in-process since v2.0.8). Nothing is saved or sent anywhere.

Example output lines:

```text
XInput 0: buttons=0x1000 LT=0 RT=0 left=(123,-456) right=(0,0) packet=42
Joystick 0: Xbox 360 Controller (6 axes, 11 buttons)
Joystick 0: buttons=0x00000100 axes=(32768,32768,32768,32768,0,0) POV=65535
```

- `XInput <n>` lines come from modern XInput devices.
- `Joystick <n>` lines come from the legacy API — the number after `Joystick` is the slot to select in the wizard.
- The diagnostic reads Windows APIs, **not the game or SDL**: a detected device is not a guarantee it works in-game.

## "Controller not recognised" in game

If the game sees no controller:

1. **Make sure you're on v2.0.7 or newer.** Before v2.0.7 the proxy exported only `XInputGetState/SetState/GetCapabilities`; SDL3 (Vodka) and LarpCity need `XInputEnable` and the rest of the standard XInput surface by name, so gamepad init failed silently. Rerun the v2.0.8 installer to install the fixed proxy.
2. **Verify the DLLs are in the game folder:** `xinput1_4.dll` (the proxy) and `unlocker_original.dll` must sit beside the exe the game actually loads from (the `bin` folder for Gimzzy/LarpCity, the exe folder for Vodka/MiniXS). A game update may have overwritten them — rerun the installer.
3. **Re-pick the slot** with the diagnostic (see above) — device numbers shift when devices are reconnected.
4. **Close and relaunch the game** after installing; DLLs are picked up at process start only.

## Battery / audio / keystroke queries

Games and SDL also call `XInputGetBatteryInformation`, `XInputGetAudioDeviceIds` and `XInputGetKeystroke`. The proxy exports all of them: they forward to the companion/system XInput when available; for joystick-only devices the proxy reports a wired, full battery and no audio devices, which SDL/games handle gracefully.
