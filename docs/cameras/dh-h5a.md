# Dahua `DH-H5A` / `IPC-H5A` (Hero Series 5MP 360° Indoor Wi-Fi 6 PTZ)

<p align="center">
  <img src="../../assets/dahua-h5a-camera.webp" alt="Dahua DH-H5A / Hero Series Indoor PT Camera" width="200" />
</p>

- **Support Tier:** **Tier 1 — 100% Verified (Reference Hardware)**
- **Form Factor:** Indoor 5MP (`2880 × 1620`) Pan/Tilt Wi-Fi 6 (`802.11ax`) Camera
- **Tested Firmware:** `V2.860.0000000.26.R` (`BuildDate: 2024-06-21`)
- **Open TCP Ports:** `80` (ONVIF `gSOAP/2.8` only — `SupportWebService: false`), `554` (RTSP H.265/H.264), `37777` (NetSDK DVR2 `0xa0` + JSON-RPC `0xf6`)
- **Capability Dump:** [`../h5a_capabilities.json`](../h5a_capabilities.json)
- **Maintainer:** [`@wojciehm`](https://github.com/wojciehm)

---

## Exposed Home Assistant Entities (`31` entities per camera)

![Dahua H5A Live Device View in Home Assistant](../../assets/dahua-h5a-home-assistant-live-device.webp)

- **Camera (`1`)**: 5MP H.265 Live Stream (`subtype=0`) or Sub Stream (`subtype=1`), RTSP JPEG Snapshots, Turn On/Off mapped to physical Privacy Shutter, plus entity services (`dahua_h5a.ptz_move`, `dahua_h5a.ptz_goto_preset`, `dahua_h5a.ptz_set_preset`, `dahua_h5a.ptz_remove_preset`, `dahua_h5a.trigger_siren`).
- **Switches (`9`)**: Privacy Mask (Hide Lens), AI Human Detection, AI Pet Detection, AI Smart Auto-Tracking, Motion Detection, Abnormal Sound / Baby Cry Detection, Stream Audio Recording, Image Mirror, Image Flip (180° Ceiling Mount).
- **Selects (`2`)**: Night Vision IR Mode (`auto` / `off` / `on`), Dynamic PTZ Preset Selector.
- **Numbers (`3`)**: Speaker Volume (`0–100%`), Microphone Sensitivity (`0–100%`), Sound Detection Sensitivity (`1–100%`).
- **Buttons (`6`)**: PTZ Up, PTZ Down, PTZ Left, PTZ Right, Trigger Siren, Calibrate PTZ.
- **Binary Sensors (`5`)**: Motion (`VideoMotion`), Person Detected (`SmartMotionHuman`), Sound / Cry Detected (`AudioMutation` / `BabyCry`), Privacy Shutter Closed, Status Indicator LED (read-only diagnostic).
- **Sensors (`5`)**: MicroSD Card Status, MicroSD Used (`%`), MicroSD Free Space (`GB`), PTZ Pan Angle, PTZ Tilt Angle.

---

## Supported Camera Features (`DH-H5A`)

| Feature | Status | Home Assistant Entity / Service | Port `37777` RPC / Config Table | CLI Subcommand (`odh`) |
| :--- | :---: | :--- | :--- | :--- |
| **Privacy Mode (Physical Lens Mask)** | ✅ | `switch.<cam>_privacy_mode`, `binary_sensor.<cam>_privacy_active` | `AELensMask` (`Status: true/false`) | `odh privacy [on\|off]` |
| **AI Human Detection** | ✅ | `switch.<cam>_human_detection`, `binary_sensor.<cam>_human_detected` | `SmartMotionDetect` (`ObjectTypes.Human`) | `odh human-detect [on\|off]` |
| **AI Pet / Animal Detection** | ✅ | `switch.<cam>_pet_detection` | `SmartMotionDetect` (`ObjectTypes.Animal`) | `odh pet-detect [on\|off]` |
| **Smart Auto-Tracking (PTZ)** | ✅ | `switch.<cam>_smart_tracking` | `SmartMotionDetect` (`SmartTrack`) | `odh smart-track [on\|off]` |
| **Motion Detection & Sensitivity** | ✅ | `switch.<cam>_motion_detection`, `binary_sensor.<cam>_motion` | `MotionDetect` + `SmartMotionDetect` (`Low`/`Middle`/`High`) | `odh motion-detect [on\|off] [--sensitivity ...]` |
| **Abnormal Sound / Baby Cry Detection** | ✅ | `switch.<cam>_audio_detection`, `number.<cam>_audio_sensitivity`, `binary_sensor.<cam>_sound_detected` | `AudioDetect` (`Enable`, `AnomalyDetect`, `AnomalySensitive`) | `odh audio-detect [on\|off] [--sensitivity 1..100]` |
| **Front Status Indicator LED** | 📖 Read-Only | `binary_sensor.<cam>_status_led` *(diagnostic)* | `LightGlobal` (`Enable` — *see firmware warning below*) | `odh status` *(avoid `odh led`)* |
| **Night Vision & ICR Filter** | ✅ | `select.<cam>_night_vision_mode` (`auto` / `off` / `on`) | `Lighting` (`Auto`/`Manual`/`Off`) + `VideoInDayNight` (`Brightness`/`Color`/`BlackWhite`) | `odh night-vision [auto\|night\|day]` |
| **Image 180° Flip & Horizontal Mirror** | ✅ | `switch.<cam>_flip`, `switch.<cam>_mirror` | `VideoInOptions` + `VideoImageControl` | `odh flip [on\|off]`, `odh mirror [on\|off]` |
| **Mic / Speaker Volume & Denoise** | ✅ | `number.<cam>_microphone_volume`, `number.<cam>_speaker_volume`, `switch.<cam>_audio_encode` | `AudioInputVolume`, `AudioOutputVolume`, `AudioInDenoise`, `Encode` | `odh volume [--mic N] [--speaker N] [--denoise on\|off]` |
| **Built-in Siren / Audio Alarm** | ✅ | `button.<cam>_siren`, `dahua_h5a.trigger_siren` | `CoaxialControlIO` + `speak.startPlay` + `Sound` | `odh siren [status\|on\|off] [--duration S] [--volume N]` |
| **PTZ Pan / Tilt / Presets / Calibration** | ✅ | `button.<cam>_ptz_*`, `select.<cam>_ptz_preset`, `sensor.<cam>_ptz_*`, `dahua_h5a.ptz_*` | `ptz.factory.instance` -> `ptz.start`, `ptz.stop`, `ptz.gotoPreset`, `ptz.restartPtz` | `odh ptz <up\|down\|left\|right\|preset\|calibrate>` |
| **MicroSD Storage Telemetry** | ✅ | `sensor.<cam>_sd_status`, `sensor.<cam>_sd_used_percent`, `sensor.<cam>_sd_free_gb` | `storage.getDeviceAllInfo` | `odh storage` |
| **Real-Time Event Stream** | ✅ | Real-time push binary sensors & `dahua_h5a_event` bus events | `eventManager.attach` -> `client.notifyEventStream` & `eventManager.getEventIndexes` | `odh events` |
| **5MP RTSP Snapshot & Streams** | ✅ | `camera.<cam>` | `rtsp://<host>:554/cam/realmonitor?channel=1&subtype=0\|1` | `odh snapshot -o snap.jpg` |
| **Binary NVRAM Backup / Restore** | ✅ | Python API (`export_pack_config` / `import_pack_config`) | `configManager.exportPackConfig` / `configManager.importPackConfig` | Python API |

---

## Known Firmware Quirks (`DH-H5A`)

> [!CAUTION]
> **Front Green Status LED (`LightGlobal` on `V2.860.0000000.26.R`):**  
> In Home Assistant, `Status Indicator LED` is intentionally exposed **only as a read-only diagnostic binary sensor** (`binary_sensor.<camera>_status_led`), with no writable switch entity.  
> On `DH-H5A` firmware `V2.860.0000000.26.R`, calling `configManager.setConfig("LightGlobal", ...)` over Port `37777` JSON-RPC (even with `{"Enable": true}`) overwrites an internal 16-byte block in the camera's encrypted flash configuration at offset `0x23760` (`4d85760d2339312ec949ed08e6d75ec7` → `37afe76e65aafaac7cecf9270520d4d6`), which **permanently turns off the front green status LED** across reboots even though `getConfig("LightGlobal")` still reports `Enable: true`.  
> Do **not** run `odh led` via CLI on `DH-H5A` unless you intend to keep the green status LED permanently off (or have backed up your `146,240`-byte binary flash configuration via `await client.export_pack_config()` / `await client.import_pack_config(pack_bytes)`).

- **Privacy Mask (`AELensMask`) & LED behavior:** Toggling Privacy Mode (`AELensMask.Status = true`) physically rotates the camera eyeball down into the housing without modifying `LightGlobal`; the green power/network status LED remains on while the lens is physically concealed.
- **PTZ Presets (`PtzPreset`):** `configManager.setConfig("PtzPreset", ...)` is read-only (`error 268959743`); presets are managed via the `ptz` component instance (`ptz.setPreset`, `ptz.gotoPreset`, `ptz.clearPreset`).
