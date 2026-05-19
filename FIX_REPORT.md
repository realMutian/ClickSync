# CRDRAKO Mouse Support Fix Report

## 1. Modified Files

- `src/core/device_runtime.js`
  - Registered device id `crdrako`.
  - Added WebHID filters and known-device matching for VID `0x373e`, PID `0x006a` and `0x006b`.
  - Added VID/PID fallback inference to return `crdrako`.
  - Mapped `crdrako` to the existing protocol file `src/protocols/protocol_api_crdrkao.js`.

- `src/protocols/protocol_api_crdrkao.js`
  - Reused the existing CRDRAKO driver implementation.
  - Added PID `0x006a` while keeping PID `0x006b`.
  - Added `ProtocolApi.CRDRAKO_HID`; kept legacy CRDRAKO-in-this-file aliases for compatibility.
  - Corrected polling encode/decode values to official values:
    `125=0x08`, `250=0x04`, `500=0x02`, `1000=0x01`, `2000=0x20`, `4000=0x40`, `8000=0x80`.
  - Set KO-ONE capability limits to DPI `50-30000`, step `50`, and DPI stage cap `5`.
  - Applied official report routing:
    - normal command report header `[2]` is built as `2`;
    - wired PID `0x006a` rewrites report header `[2]` to `0` immediately before `sendFeatureReport`, matching official `WiredDeviceID`;
    - wireless lighting/brightness commands keep `LightDeviceID = 1`;
    - ordinary command parameter `[6]` is now the active profile id, not the report device id.
  - Kept macro and firmware commands blocked.

- `src/refactor/refactor.core.js`
  - Added `ranges.crdrako`.
  - Added polling range `[125, 250, 500, 1000, 2000, 4000, 8000]`.
  - Added DPI range `min=50`, `max=30000`, `step=50`.
  - Added debounce range `0-8ms`.
  - Added LOD range metadata for official values `0.7 / 1 / 2 mm`.

- `src/refactor/refactor.profiles.js`
  - Added `CrdrakoProfile`.
  - Registered `crdrako` in `DEVICE_PROFILES`.
  - Mapped standard UI keys to existing CRDRAKO protocol fields.
  - Set `keymapButtonCount` to `5` for KO-ONE.
  - Reused `./assets/images/default.webp`; no new image asset was added.

## 2. Original Gap

The repository already had a CRDRAKO protocol file, but CRDRAKO was not active because runtime registration and profile registration were missing. The protocol also only declared PID `0x006b`, exported CRDRAKO metadata under a Razer name, used a polling map that did not match the official JS, and exposed a 6-stage / 50000 DPI capability that did not match KO-ONE official config.

## 3. Current Integration

CRDRAKO now enters through the same layered path as other mice:

`DeviceRuntime` identifies VID/PID -> loads `protocol_api_crdrkao.js` -> `CrdrakoProfile` maps standard UI keys -> `DeviceWriter` writes through existing `setFeature` / CRDRAKO protocol methods.

No official JS file in `crdrako-official-js/` is used as a runtime dependency.

## 4. Verification

Passed:

- `node --check src/core/device_runtime.js`
- `node --check src/protocols/protocol_api_crdrkao.js`
- `node --check src/refactor/refactor.core.js`
- `node --check src/refactor/refactor.profiles.js`

Project build/test/lint:

- No `package.json` exists.
- Per project context, this static app has no build step and no automated test pipeline.

Manual validation path:

1. Start `python -m http.server 8000`.
2. Open `http://localhost:8000/index.html` in Chrome or Edge.
3. Connect a CRDRAKO KO-ONE device.
4. Confirm WebHID chooser lists VID `0x373e` with PID `0x006a` or `0x006b`.
5. Confirm runtime identifies the device as `crdrako`.
6. Confirm the mouse config page opens with CRDRAKO profile data.
7. Read/write polling, DPI stages, active DPI stage, debounce, LOD, motion sync, angle snap, ripple control, and non-left button mappings.

## 5. Requires Real Device Testing

- Actual WebHID authorization and reconnect behavior for PID `0x006a` and `0x006b`.
- Whether wired PID `0x006a` reliably returns battery state.
- Whether polling write/readback matches official codes on real firmware.
- Whether 5-stage DPI write works across all profiles stored on the device.
- Whether button source order matches KO-ONE firmware for all 5 exposed buttons.
- Wireless lighting effect values `4` and `5` need device-side visual confirmation.

## 6. Why Macro Is Not Enabled

The official JS indicates macro support exists, but this project does not currently have a safe CRDRAKO macro UI and write/read integration path. The request also explicitly says not to enable macro UI or implement full macro support. Therefore macro remains disabled and macro/firmware commands are still blocked by the protocol layer.

## 7. Not Implemented Yet

- Full macro editor and macro report transfer: not enabled because there is no existing CRDRAKO macro UI contract in this app.
- Firmware upgrade / bootloader flow: out of scope and explicitly blocked in the current protocol.
- DPI color picker write-through: not enabled because the current color picker path calls `setDpi(..., { color })`, while the existing CRDRAKO `setDpi` implementation does not consume color data.
- Receiver-specific light cycle UI: not enabled because the official evidence used here only proves `LightEffects=4,5` with `LightDeviceID=1` for PID `0x006b`; it does not provide a separate receiver light mapping compatible with current UI semantics.

## 8. Real Device Protocol Fix Round 1

Date: 2026-05-19

Changed file:

- `src/protocols/protocol_api_crdrkao.js`

What was missing:

- The protocol layer previously reused one `deviceId` for both report header `[2]` and command parameter `[6]`.
- Official JS shows `[6]` is `profileSelectValue` for ordinary mouse settings. The official page reads it via `getProfileID()` and then passes it into polling, DPI, LOD, debounce, MotionSync, Ripple, and button commands.
- Return parsing relied on implicit `arguments[1]` offsets, while official JS reads most ordinary get values from `response[8 - hidIndex]`.

How it was fixed:

- Split report routing from profile target:
  - report header `[2]` stays `2` for ordinary new-protocol packets;
  - wired PID `0x006a` changes `[2]` to `0` only at send time;
  - command parameter `[6]` is the active profile id, defaulting to `1` and updated from `getProfileID()`.
- Added `getProfileId()` / `getProfileList()` packet helpers.
- Updated ordinary get/set packet builders for polling, DPI stages, active DPI stage, sleep, LOD, angle snap, MotionSync, Ripple, hyper mode, DPI XY, DPI indicator, button combine, debounce, speed, DPI colors, and button mapping.
- Made readback parsing explicit:
  - command echo: `response[6 - hidIndex]`;
  - ordinary value base: `response[8 - hidIndex]`;
  - DPI stage count: `response[8 - hidIndex]`;
  - DPI stage data: `response[9 - hidIndex]` onward.
- Added polling decode compatibility for official legacy value `0x10 -> 1000Hz`.
- Added gated debug logging with `localStorage.DEBUG_CRDRAKO = "1"`; disabled by default.

Verification:

- Passed `node --check src/protocols/protocol_api_crdrkao.js`.
- No build step or automated test suite exists in this static app.

Needs real device verification:

- Polling get/set/readback for all supported values.
- DPI stage get/set/readback, including 5-stage KO-ONE data.
- Active DPI stage read/write.
- LOD get/set/readback for `0.7 / 1 / 2`.
- Debounce get/set/readback.
- MotionSync and Ripple Control get/set/readback.
- Button mapping read for five mouse buttons.

Macro status:

- Macro remains disabled. Official JS contains macro paths, but this app does not have a safe CRDRAKO macro UI/contract, and the current task explicitly excludes enabling macro support.

## 9. CRDRAKO Fix Round 2: Competitive Mode and Battery

Date: 2026-05-19

Changed files:

- `src/protocols/protocol_api_crdrkao.js`
- `src/refactor/refactor.core.js`
- `src/refactor/refactor.profiles.js`

What was fixed:

- CRDRAKO no longer falls back to the static four-mode performance list. The profile now exposes only the existing `hp` and `sport` UI slots for CRDRAKO:
  - `hp` maps to standard mode / `competitiveMode=false`.
  - `sport` maps to competitive mode / `competitiveMode=true`.
- CRDRAKO competitive mode now uses the official FixedFPSState packets:
  - get: `[2]=2, [3]=2, [4]=1, [5]=147, [6]=profile`.
  - set: `[2]=2, [3]=2, [4]=1, [5]=19, [6]=profile, [7]=0/1`.
  - readback uses the normalized value at `response[8 - hidIndex]`.
- Battery parsing now follows official `getBatPer()` ordering:
  - `arguments[0]` is charging state.
  - `arguments[1]` is battery percent.
  - The existing `getBatteryStatus` command format was kept unchanged.

Verification:

- Passed `node --check src/protocols/protocol_api_crdrkao.js`.
- Passed `node --check src/refactor/refactor.core.js`.
- Passed `node --check src/refactor/refactor.profiles.js`.

Manual real-device checks:

1. Open the CRDRAKO profile page and confirm the basic mode area shows only standard and competitive entries.
2. Select standard mode, trigger a readback, and confirm `competitiveMode` reads back as `false`.
3. Select competitive mode, trigger a readback, and confirm `competitiveMode` reads back as `true`.
4. On wireless CRDRAKO, confirm battery percent no longer stays at `0%` when the official packet returns a non-zero percent.
5. Confirm charging state changes independently from percent when the device is charging.

Not changed in this round:

- Device registration and `src/core/device_runtime.js`.
- DPI, polling, LOD, debounce, MotionSync, Ripple, and button mapping logic.
- Other mouse models, keyboard logic, macro support, UI styles, and `crdrako-official-js/`.

## 10. CRDRAKO Fix Round 3: Button Mapping and Preview Image

Date: 2026-05-19

Changed files:

- `src/protocols/protocol_api_crdrkao.js`
- `src/refactor/refactor.profiles.js`
- `src/core/app.js`
- `assets/images/CRDRAKO_KO_ONE.png`

What was fixed:

- CRDRAKO button source order now follows official `KeyBindingSeq=01;04;05;02;03`:
  - UI 1 -> left button / source `0x01`.
  - UI 2 -> back button / source `0x04`.
  - UI 3 -> forward button / source `0x05`.
  - UI 4 -> right button / source `0x02`.
  - UI 5 -> middle button / source `0x03`.
- CRDRAKO mouse-button action encoding now uses official `ButtonCode=1` plus the mouse key payload for left, right, middle, back, forward, wheel up, wheel down, and DPI Loop Up.
- CRDRAKO `DPI Loop` now uses official `DPI=7` plus `DPIStageCycleUp=6`.
- CRDRAKO disable mapping now uses official `OFF=0`.
- CRDRAKO profile now points the keymap preview to `./assets/images/CRDRAKO_KO_ONE.png`.
- The keymap UI can read profile-specific default labels via `adapter.ui.keymap.defaultLabels`. Devices without this profile field still use the previous global defaults.

Verification:

- Passed `node --check src/protocols/protocol_api_crdrkao.js`.
- Passed `node --check src/refactor/refactor.profiles.js`.
- Passed `node --check src/core/app.js`.

Manual real-device checks:

1. Open the CRDRAKO keymap page and confirm the preview image is the KO-ONE image.
2. Confirm the five UI points correspond to left, back, forward, right, and middle in that order.
3. Read existing button mappings and confirm the labels match the physical buttons.
4. Change back, forward, right, and middle to supported mouse actions, write them, then read back to confirm they persist.
5. Confirm UI 1 / left button is still protected and cannot be accidentally reset or disabled.
6. Confirm `DPI Loop`, wheel up/down, and disable write/readback use the expected labels after readback.

Not changed in this round:

- Device registration and `src/core/device_runtime.js`.
- DPI, polling, LOD, debounce, MotionSync, Ripple, competitive mode, and battery logic.
- Other mouse models, keyboard logic, macro support, UI styles, and `crdrako-official-js/`.

## 11. CRDRAKO Fix Round 4: Keyboard/Media Key Mapping and Bubble Overlap

Date: 2026-05-19

Changed files:

- `src/protocols/protocol_api_crdrkao.js`
- `src/refactor/refactor.profiles.js`

What was fixed:

- CRDRAKO keyboard actions now use the official `KeyboardCode=4` action type.
- Keyboard actions keep the project public representation `keycode=(modifier << 8) | hidUsage`, and the CRDRAKO adapter converts it to the official two-byte payload `[modifier, hidUsage]`.
- CRDRAKO media/system actions now use the official `ConsumerKeys=5` action type.
- Media actions keep `keycode` as the Consumer usage and the CRDRAKO adapter converts it to `[usageHi, usageLo]`.
- Added official-evidence media actions: Volume Up, Volume Down, Mute, Play/Pause, Next Track, Previous Track, Stop, Calculator, This PC, Browser, Mail, Media Player, WWW Home, WWW Refresh, Lighting Up, and Lighting Down.
- The middle-button keymap bubble now opens to the left and is slightly lower, avoiding overlap with the right-button bubble on the CRDRAKO KO-ONE preview.

Verification:

- Passed `node --check src/protocols/protocol_api_crdrkao.js`.
- Passed `node --check src/refactor/refactor.profiles.js`.

Manual real-device checks:

1. Set CRDRAKO back/forward/right/middle to basic keyboard keys such as `A`, `Enter`, and `F5`; write and read back.
2. Set a key to modifier or shortcut actions such as `Left Ctrl`, `Copy Ctrl + C`, and `Switch Window Alt + Tab`; write and read back.
3. Set a key to media actions such as Volume Up, Volume Down, Mute, Play/Pause, Next Track, Previous Track, and Stop; write and read back.
4. Confirm media actions also trigger the expected system behavior.
5. Confirm mouse-button mappings, Disable, DPI Loop, and left-button protection still behave as before.
6. Open the CRDRAKO keymap page and confirm the right-button and middle-button labels no longer overlap.

Not changed in this round:

- `src/core/app.js`, `src/refactor/refactor.core.js`, and `src/core/device_runtime.js`.
- DPI, polling, LOD, debounce, MotionSync, Ripple, competitive mode, battery, device recognition, preview image assets, and mouse-button-to-mouse-button mapping logic.
- Other mouse models, keyboard feature implementation, macro support, UI/CSS styles, and `crdrako-official-js/`.

## 12. CRDRAKO Cleanup: Remove DPI Light Effect Entry

Date: 2026-05-19

Changed files:

- `src/refactor/refactor.profiles.js`

What was changed:

- Disabled the CRDRAKO DPI light effect advanced panel.
- Removed the CRDRAKO `ui.lights.dpi` options that exposed unsupported DPI light effect choices.
- Cleared the CRDRAKO `keyMap.dpiLightEffect` mapping so the generic DPI light control no longer writes to `lightingEffect`.
- Removed the CRDRAKO `transforms.dpiLightEffect` mapping and the local helpers that only supported that unsupported UI entry.
- Set `features.hasDpiLightCycle` to `false` for CRDRAKO.

Verification:

- Passed `node --check src/refactor/refactor.profiles.js`.

Manual real-device checks:

1. Open the CRDRAKO settings page and confirm the DPI light effect entry is not shown.
2. Confirm normal DPI read/set still works and DPI stages still render correctly.
3. Confirm polling, LOD, debounce, MotionSync, competitive mode, battery, key mapping, and preview image still behave as before.

Not changed in this round:

- `src/protocols/protocol_api_crdrkao.js`, `src/refactor/refactor.core.js`, `src/core/app.js`, and `src/core/device_runtime.js`.
- CRDRAKO protocol `lightingEffect` / `lightness` code.
- DPI read/set, polling, LOD, debounce, MotionSync, Ripple, competitive mode, battery, button mapping, keyboard/media key mapping, preview image, and device recognition.
- Other mouse models, keyboard features, UI/CSS styles, image assets, and `crdrako-official-js/`.

## 13. CRDRAKO Feature: SpeedClick / SPDT Quick Trigger

Date: 2026-05-19

Changed files:

- `src/protocols/protocol_api_crdrkao.js`
- `src/refactor/refactor.profiles.js`
- `src/refactor/refactor.core.js`
- `src/refactor/refactor.ui.js`
- `src/core/app.js`
- `index.html`

What was added:

- Added CRDRAKO-only SpeedClick / SPDT quick trigger controls for left and right mouse buttons.
- Left SpeedClick maps to the existing protocol field `speedEnable`.
- Right SpeedClick maps to the existing internal field `speedWindow`, now treated as a boolean right-button SpeedClick state.
- The get command remains `[2]=2, [3]=3, [4]=0, [5]=0x9a, [6]=profile`.
- The set command remains `[2]=2, [3]=3, [4]=0, [5]=0x1a, [6]=profile, [7]=left, [8]=right`.
- Readback parses left from `response[8 - hidIndex]` and right from `response[9 - hidIndex]`.
- Added profile/core/UI registry entries gated by CRDRAKO `hasSpeedClick` and protocol `speedEnable` capability.
- Added app readback sync and `enqueueDevicePatch` write binding for `speedClickLeft` and `speedClickRight`.

Verification:

- Passed `node --check src/protocols/protocol_api_crdrkao.js`.
- Passed `node --check src/refactor/refactor.profiles.js`.
- Passed `node --check src/refactor/refactor.core.js`.
- Passed `node --check src/refactor/refactor.ui.js`.
- Passed `node --check src/core/app.js`.

Manual real-device checks:

1. Open the CRDRAKO settings page and confirm the SpeedClick controls are visible only for CRDRAKO.
2. Confirm the left and right SpeedClick switches read the current device state independently.
3. Toggle left SpeedClick, write, then read back and confirm only left changes.
4. Toggle right SpeedClick, write, then read back and confirm only right changes.
5. Toggle both switches, refresh/reconnect, and confirm both states persist.
6. Confirm DPI, polling, LOD, debounce, MotionSync, competitive mode, battery, button mapping, keyboard/media mapping, preview image, and device recognition still behave as before.

Not changed in this round:

- `src/core/device_runtime.js`.
- CSS/UI style files, image resources, `crdrako-official-js/`, AGENTS.md, and PROJECT_CONTEXT.md.
- DPI read/set, DPI lighting removal state, polling, LOD, debounce, MotionSync, competitive mode, battery, key mapping, keyboard/media key mapping, preview image, device recognition, other mouse models, and macro support.
