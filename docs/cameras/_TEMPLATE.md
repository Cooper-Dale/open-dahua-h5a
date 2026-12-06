# `<Vendor> <Model>` (`<Short Marketing Name>`)

<!--
HOW TO ADD A NEW CAMERA MODEL:
1. Copy this file to `docs/cameras/<model-slug>.md` (lowercase, e.g. `dh-p5ae-pv.md` or `imou-ranger-rc.md`).
2. Place a 512x512 transparent `.webp` product image in `assets/<model-slug>-camera.webp` (recommended < 30 KB).
3. Probe your camera with the CLI:
     odh --host <IP> --username admin --password '<PASS>' info
     odh --host <IP> --username admin --password '<PASS>' status
4. Fill out the sections below with verified features and any firmware quirks.
5. Add one row to the "Supported Cameras & Community Compatibility Matrix" table in `README.md` linking to `docs/cameras/<model-slug>.md`.
6. Run `.venv/bin/pytest -v` and open a Pull Request!
-->

<p align="center">
  <img src="../../assets/<model-slug>-camera.webp" alt="<Vendor> <Model>" width="200" />
</p>

- **Support Tier:** **Tier 2 — Community Verified**
- **Form Factor:** *(e.g. Indoor Pan/Tilt Wi-Fi 6 / Outdoor Turret / Bullet)*
- **Tested Firmware:** `V2.xxx.xxxxxxx.xx.R` (`BuildDate: YYYY-MM-DD`)
- **Open TCP Ports:** `80` *(ONVIF / closed / silent)*, `554` *(RTSP)*, `37777` *(NetSDK DVR2 `0xa0` + JSON-RPC `0xf6`)*
- **Tested By:** [`@your-github-handle`](https://github.com/your-github-handle)

---

## Supported Camera Features (`<Model>`)

Use:
- `✅` — Verified working (read & write)
- `📖 Read-Only` — State readable, write unsupported or unsafe on this firmware
- `❌` — Advertised or expected, but non-functional over local Port `37777`
- `➖ N/A` — Hardware does not have this physical feature (e.g. no PTZ on fixed bullet camera)

| Feature | Status | Home Assistant Entity / Service | Port `37777` RPC / Config Table | CLI Subcommand (`odh`) |
| :--- | :---: | :--- | :--- | :--- |
| **RTSP Live Stream & Snapshots** | ✅ | `camera.<cam>` | `rtsp://<host>:554/cam/realmonitor?channel=1&subtype=0\|1` | `odh snapshot -o snap.jpg` |
| **Privacy Mode (Physical Lens Mask)** | ✅ / ➖ N/A | `switch.<cam>_privacy_mode` | `AELensMask` (`Status: true/false`) | `odh privacy [on\|off]` |
| **AI Human Detection** | ✅ | `switch.<cam>_human_detection` | `SmartMotionDetect` (`ObjectTypes.Human`) | `odh human-detect [on\|off]` |
| **AI Pet / Vehicle Detection** | ✅ | `switch.<cam>_pet_detection` | `SmartMotionDetect` (`ObjectTypes.Animal` / `Vehicle`) | `odh pet-detect [on\|off]` |
| **Smart Auto-Tracking (PTZ)** | ✅ / ➖ N/A | `switch.<cam>_smart_tracking` | `SmartMotionDetect` (`SmartTrack`) | `odh smart-track [on\|off]` |
| **Motion Detection & Sensitivity** | ✅ | `switch.<cam>_motion_detection` | `MotionDetect` + `SmartMotionDetect` | `odh motion-detect [on\|off]` |
| **Abnormal Sound / Baby Cry Detection** | ✅ / ➖ N/A | `switch.<cam>_audio_detection` | `AudioDetect` | `odh audio-detect [on\|off]` |
| **Night Vision & Illumination** | ✅ | `select.<cam>_night_vision_mode` | `Lighting` / `Lighting_V2` + `VideoInDayNight` | `odh night-vision [auto\|night\|day]` |
| **Image 180° Flip & Horizontal Mirror** | ✅ | `switch.<cam>_flip`, `switch.<cam>_mirror` | `VideoInOptions` + `VideoImageControl` | `odh flip`, `odh mirror` |
| **Mic / Speaker Volume** | ✅ | `number.<cam>_microphone_volume`, `number.<cam>_speaker_volume` | `AudioInputVolume`, `AudioOutputVolume`, `Encode` | `odh volume` |
| **Built-in Siren / Audio Alarm** | ✅ | `button.<cam>_siren` | `speak.startPlay` / `CoaxialControlIO` | `odh siren` |
| **PTZ Pan / Tilt / Presets** | ✅ / ➖ N/A | `button.<cam>_ptz_*`, `select.<cam>_ptz_preset` | `ptz.factory.instance` -> `ptz.*` | `odh ptz ...` |
| **MicroSD Storage Telemetry** | ✅ | `sensor.<cam>_sd_*` | `storage.getDeviceAllInfo` | `odh storage` |
| **Real-Time Event Stream** | ✅ | Push `binary_sensor.*` & `dahua_h5a_event` | `eventManager.attach` -> `client.notifyEventStream` | `odh events` |

---

## Known Firmware Quirks & Notes (`<Model>`)

- Document any unsupported config tables (e.g. `error 268959743`), read-only registers, or NVRAM/flash side effects discovered during testing so Home Assistant only exposes safe, working entities for this model.
