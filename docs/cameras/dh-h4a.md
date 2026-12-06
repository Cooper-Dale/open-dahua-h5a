# Dahua `DH-H4A` (Hero A1)

- **Support Tier:** **Tier 2 — Community Tested: detection controls and state polling**
- **Form Factor:** Indoor 4MP Wi-Fi pan/tilt camera
- **Tested Firmware:** `2.840.0000000.9.R` (`BuildDate: 2025-05-15`)
- **Tested Home Assistant:** `2026.11.3`, with integration `0.3.0` and these compatibility fixes
- **Tested By:** [`@Cooper-Dale`](https://github.com/Cooper-Dale)
- **Open TCP Ports:** `80` (TCP connection accepted, HTTP requests timed out), `554` (RTSP), `37777` (NetSDK DVR2 + JSON-RPC), `8086` (HTTP Digest challenge observed; authenticated CGI commands were not verified)

## Verified features

| Feature | Verification | RPC / configuration |
| :--- | :--- | :--- |
| Authentication and device identity | Successful local login and model/firmware reads | NetSDK on TCP `37777`, `magicBox.*` |
| Full state polling | Repeated polling succeeds after the optional-RPC fallbacks below | `get_full_state()` |
| Motion detection switch | Disabled and re-enabled, read back from the camera, and tested through Home Assistant | `MotionDetect[0].Enable` |
| AI human detection switch | Disabled and re-enabled, with state read back and the original table restored | `SmartMotionDetect[0].Enable` |
| Existing detection schedule | Full `MotionDetect` table compared before and after switch tests; unchanged | `MotionDetect[0].EventHandler.TimeSection` |
| RTSP live video | Existing RTSP connection and Home Assistant camera view work | RTSP on TCP `554` |
| MicroSD telemetry | Status and capacity/usage values readable in Home Assistant | `storage.getDeviceAllInfo` |
| Event subscription | `eventManager.attach` accepted a subscription and returned a SID | Actual motion/person `Start` / `Stop` delivery remains unverified |

Other controls exposed by the integration, including siren playback, pet detection,
privacy mode, PTZ movement, presets, and audio settings, were not verified on this
camera. Their presence as entities should not be read as a compatibility claim.

## Firmware quirks

### Optional RPCs must not block setup

`speak.factory.instance` and `ptz.getPresets` return:

```json
{"code": 268632064, "message": "InterfaceNotFound"}
```

Previously, either response stopped `get_full_state()` and left the integration
retrying setup. The client now treats only this specific error as an absent
optional interface. It keeps the independent `CoaxialControlIO` status, returns
an empty preset list, and avoids retrying the absent RPC on every poll. A new
connection probes again. Authentication, connection, permission, and other RPC
errors still propagate.

`eventManager.getSupportEventDetailList` also returned `InterfaceNotFound` on
the tested firmware. This does not prevent `eventManager.attach` from accepting
a subscription.

### Human detection uses the parent Enable flag

The tested camera reports this table:

```json
[
  {
    "Enable": true,
    "Sensitivity": "Middle",
    "ObjectTypes": {"Human": true, "Vehicle": false, "Animal": false}
  }
]
```

Writing `ObjectTypes.Human = false` timed out, including when accompanied by
`Enable = false`. Changing only `Enable` was acknowledged immediately and
confirmed by reading the configuration back. For the exact reported model
`DH-H4A`, `set_human_detection()` therefore changes `Enable` while preserving
the object filter and other settings. Other models retain the existing
`ObjectTypes.Human` control path.

The reported human-detection switch state now requires both `Enable` and
`ObjectTypes.Human` to be true.

### Preserve the camera's armed periods

Neither switch rewrites the camera's existing schedule. Switching detection
back on re-enables it within its configured armed periods; it does not create
a schedule override. Live motion/person events still need verification during
an active armed period. The schedule was not widened for the hardware tests.
