# Dahua `DH-F3D-PV` (3MP Full-Color Active Deterrence Wi-Fi Bullet)

<p align="center">
  <img src="../../assets/dahua-f3d-pv-camera.webp" alt="Dahua DH-F3D-PV Outdoor Active Deterrence Bullet Camera" width="200" />
</p>

- **Support Tier:** **Tier 2 — Community Tested (PR in Progress — [Issue #1](https://github.com/wojciehm/open-dahua-h5a/issues/1))**
- **Form Factor:** Outdoor IP67 Fixed-Focal (`2.8 mm`) Wi-Fi Bullet with Warm Deterrence LEDs, IR LEDs, Mic & Speaker
- **Open TCP Ports:** `80` (open TCP socket, no HTTP service responds), `554` (RTSP), `37777` (NetSDK DVR2 `0xa0` + JSON-RPC `0xf6`)
- **Tested & Reverse-Engineered By:** [`@alexanderwohlrab1982-a11y`](https://github.com/alexanderwohlrab1982-a11y)

---

## Supported & Investigated Camera Features (`DH-F3D-PV`)

| Feature | Status | Port `37777` RPC / Config Table | Notes & Behavior on `DH-F3D-PV` |
| :--- | :---: | :--- | :--- |
| **RTSP Live Stream & Snapshots** | ✅ | `rtsp://<host>:554/cam/realmonitor?channel=1&subtype=0\|1` | Works natively via `camera` entity & `odh snapshot` |
| **AI Human / Vehicle Detection** | ✅ | `SmartMotionDetect` (`ObjectTypes.Human`, `Vehicle`) | Writable via `configManager.setConfig` |
| **Motion Detection** | ✅ | `MotionDetect` (`Enable`) | Writable via `configManager.setConfig` |
| **Deterrence Floodlight on Motion (`LightingLink`)** | ✅ *(PR Welcome)* | `MotionDetect.EventHandler.LightingLink` (`Enable`, `LightLinkType: "Filcker"`, `FilckerLightType: "WhiteLight"`, `FilckerTimes`, `LightDuration`) | **Works 100% locally** without Dahua cloud when `MotionDetect.Enable = true` and `SmartMotionDetect.ObjectTypes.Human = true` |
| **White Deterrence Light State (Read-Only)** | 📖 Read-Only | `CoaxialControlIO.getStatus` (`WhiteLight: "On"/"Off"`) | Accurately tracks live lamp state (including toggles from DMSS app) |
| **Manual White Light Toggle (`CoaxialControlIO.control`)** | ❌ Cloud-Only | `CoaxialControlIO.control` | Hardware advertises `SupportControlLight: 1` in `getCaps`, but local `CoaxialControlIO.control` is a no-op; DMSS toggles manual floodlight via Dahua Cloud TLS push |
| **Built-in Siren / Audio Alarm** | ✅ | `speak.startPlay` | Works reliably via `speak.startPlay` (`CoaxialControlIO.control` speaker call is a no-op on this model) |
| **Image Flip / Mirror & Audio Volumes** | ✅ | `VideoInOptions`, `AudioInputVolume`, `AudioOutputVolume`, `Encode` | Supported via `configManager` |
| **MicroSD Storage Telemetry** | ✅ | `storage.getDeviceAllInfo` | Supported |
| **Real-Time Event Stream** | ✅ | `eventManager.attach` -> `client.notifyEventStream` | Supported |
| **Privacy Lens Mask (`AELensMask`)** | ➖ N/A | *Not served by fixed-lens bullet hardware* | Fixed outdoor camera (no motorized privacy shutter) |
| **PTZ Pan / Tilt / Presets** | ➖ N/A | *Not served by fixed-lens bullet hardware* | Fixed outdoor camera (no PTZ motors) |

---

## Known Firmware Quirks (`DH-F3D-PV`)

1. **Missing Fixed-Camera Config Tables (`error 268959743`):**
   - Because `DH-F3D-PV` is a fixed-lens outdoor bullet camera, querying indoor/PTZ-only tables throws `{'code': 268959743, 'message': 'Unknown error! error code was not set in service!'}`. Graceful per-table fallback in `get_full_state()` allows clean setup with all supported entities.
2. **Manual Floodlight vs. Local `LightingLink` Deterrence:**
   - Wireshark packet captures of the DMSS mobile app ([Issue #1](https://github.com/wojciehm/open-dahua-h5a/issues/1)) confirmed that manual floodlight switching does not traverse LAN Port `37777`—it goes over TLS `1.3` to Dahua's cloud (`8.211.82.48:443`).
   - For **100% cloud-free local active deterrence**, configure `MotionDetect[0].EventHandler.LightingLink` (`Enable: true`, `FilckerLightType: "WhiteLight"`), which drives the white floodlight directly on the camera when a person is detected.
