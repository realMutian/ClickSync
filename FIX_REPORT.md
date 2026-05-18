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
