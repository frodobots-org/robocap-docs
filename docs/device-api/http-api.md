# RoboCap Device API Reference

Applies to firmware: 1.4.3-rc7 (latest release). Items marked "1.4.4 (not yet released)" are only in development builds and may still change.

Every endpoint lists the firmware version that introduced it ("Since"). "1.4.1 or earlier" means it is in 1.4.1, the oldest release whose source is on record. Items marked "1.4.4 (not yet released)" are not in any official release yet; the latest release is 1.4.3-rc7.

---

## 1. Overview

RoboCap is an RK3588-based head-mounted multi-stream capture device with 6 cameras, IMUs, microphones and more. It can bind several RoboWrists (wrist devices) over WiFi and record in sync with them.

Client applications control the device through three kinds of interfaces:

| Channel | Protocol / port | Purpose |
|-|-|-|
| **HTTP REST API** | HTTP, port **80**, prefix `/api/v1` | Device information and status, recording control, browsing and downloading recordings, copying recordings to a USB stick, pairing, WiFi, capture metadata, encryption, events, Bluetooth headset and recording audio, calibration and geometry self-check |
| **MQTT** | Native MQTT **1883**; MQTT over WebSocket **8083** (path `/mqtt`) | Periodic status push (`prop/all`), event push, camera preview switches, IMU live stream, ISP / segment length settings, storage format / factory reset |
| **Live preview streams** | RTSP **8554**; WebRTC (WHEP) **8889** | Low-bitrate preview of the 6 cameras and the wrist cameras |

Design conventions:

- **Control commands go over HTTP; live push goes over MQTT.** HTTP, MQTT and the physical record button on the device share the same state machine and the same set of error codes.
- Preview and recording are **mutually exclusive**: when recording starts, the device first closes all previews; a request to open a preview during recording is rejected.
- All JSON is UTF-8. Unless stated otherwise, timestamps are Unix epoch **milliseconds**.

---

## 2. Connecting to the device

### 2.1 Network options

| Option | Device address | Notes |
|-|-|-|
| **Device hotspot (AP)** | `192.168.11.1` | The device starts its hotspot at boot. The SSID is `Robocap_xxxxxx` (first 3 + last 3 characters of the CPU serial number), **password `12345678`**. Clients get `192.168.11.50`–`192.168.11.150` via DHCP. DNS on the hotspot resolves every domain to `192.168.11.1` (captive portal), so the internet is not reachable from the hotspot. |
| **USB network** | `192.168.13.1` | After the USB-C data port is switched to `network` mode (see GET /api/v1/usb/mode), the computer gets an address in `192.168.13.10`–`192.168.13.50`. |
| **LAN (STA)** | Assigned by DHCP; see `ip` in `GET /api/v1/wifi/status` | After `POST /api/v1/wifi/connect` joins the device to your WiFi, it is reachable on the same LAN. |

Notes:

- The device **does not provide mDNS / Bonjour** discovery. Use the fixed addresses above, or in STA mode get the IP from your router / `wifi/status`.
- **While pairing a wrist**, the device's STA interface (`wlan0`) temporarily joins the wrist hotspot, so the device's connection to your LAN drops and is restored automatically when pairing ends. The hotspot (`wlan1`) is unaffected, so **perform pairing while connected to the device hotspot**.

### 2.2 Ports

| Port | Protocol | Purpose |
|-|-|-|
| 80 | HTTP | REST API + built-in web page |
| 1883 | MQTT 3.1.1 | Native MQTT |
| 8083 | MQTT over WebSocket (`ws://<ip>:8083/mqtt`) | Browser MQTT |
| 8554 | RTSP | Preview streams |
| 8889 | HTTP (WebRTC WHEP) | Preview streams (recommended for browsers) |

None of these channels use TLS; the URLs are `http://`, `ws://` and `rtsp://` respectively.

### 2.3 Device ID

The device ID (`device_id`) is the CPU serial number, 16 lowercase hexadecimal digits. It is used in MQTT topics, recording directory names, and so on. Get it with `GET /api/v1/device`.

---

## 3. Authentication

### 3.1 HTTP API

The HTTP API **requires no authentication**: requests carry no token or account information.

### 3.2 MQTT

The broker allows **anonymous** connections; no username or password is required.

### 3.3 Preview streams

Reading RTSP / WebRTC video streams **requires no authentication**.

---

## 4. Quick start

The examples below assume the computer is connected to the device hotspot and the device address is `192.168.11.1`.

```bash
IP=192.168.11.1

# 1) Device information (get device_id)
curl -s http://$IP/api/v1/device

# 2) Health status: check operational_state and guard_reason
curl -s http://$IP/api/v1/health

# 3) (Optional) Write metadata for this capture; it is written into subsequent recording files
curl -s -X POST http://$IP/api/v1/metadata \
     -H 'Content-Type: application/json' \
     -d '{"items":{"operator":"alice","task":"kitchen_01"}}'

# 4) Start recording (asynchronous: accepted only means the request was accepted)
curl -s -X POST http://$IP/api/v1/recording/start \
     -H 'Content-Type: application/json' -d '{"req_id":"app-001"}'

# 5) Poll to confirm it has started (is_recording=true, operational_state=RECORDING)
curl -s http://$IP/api/v1/recording

# 6) Stop recording
curl -s -X POST http://$IP/api/v1/recording/stop \
     -H 'Content-Type: application/json' -d '{"req_id":"app-002"}'

# 7) List recent recording sessions
curl -s "http://$IP/api/v1/sessions?limit=5"

# 8) View the file list of a session (id from the previous step)
curl -s http://$IP/api/v1/sessions/20261116_101500_session3

# 9) Download a file (url field from the previous step; resumable via Range)
curl -O -C - "http://$IP/api/v1/files/<device_id>/20261116_101500_session3/robocap_segment1_video_left_front.mp4"
```

Subscribe to events in real time (SSE):

```bash
curl -N http://$IP/api/v1/events/stream
```

Or with MQTT:

```bash
DEV=$(curl -s http://$IP/api/v1/device | python3 -c 'import sys,json;print(json.load(sys.stdin)["data"]["device_id"])')
mosquitto_sub -h $IP -p 1883 -v -t "robocap/$DEV/prop/all" -t "robocap/$DEV/event/#" -t "robocap/$DEV/servicecall-reply/#"
```

> The file name above is illustrative only; the actual file names are given by `files[].url` in `GET /api/v1/sessions/{id}`.

**Recommended recording flow**

1. `GET /api/v1/health`: start recording only when `guard_reason` is an empty string and `operational_state` is `STANDBY`.
2. `POST /api/v1/recording/start`.
3. Confirm the result via `GET /api/v1/recording` (poll at 1 Hz) or the events `RECORD_START` / `RECORD_START_FAIL`.
4. During recording, watch for the events `RECORD_ABORTED` (forcibly stopped to guarantee no frames are lost) and `RECORD_STOP` (`reason` gives the cause).
5. `POST /api/v1/recording/stop`, then wait until `is_recording=false` (after stopping, the device needs a few seconds to flush data to disk).
6. Export data: for large volumes, connect USB-C to a computer and copy it as a USB drive (USB export is far faster than WiFi); without a computer, plug a USB stick into the USB-C port and copy to it (7.4.1, 1.4.4, not yet released); small numbers of files can be downloaded over the network with sessions + files.

---

## 5. HTTP conventions

### 5.1 Response envelope

Nearly all endpoints under `/api/v1` return a uniform envelope:

Success:

```json
{"ok": true, "req_id": "app-001", "data": { ... }}
```

Failure:

```json
{"ok": false, "req_id": "app-001", "code": "disk_unmounted", "message": "recording guard active"}
```

| Field | Type | Description |
|-|-|-|
| `ok` | bool | Whether the request succeeded |
| `req_id` | string | Echoed only when the request body includes `req_id` and the endpoint supports it (recording, identify, wifi/connect, recording/format) |
| `data` | any | Data on success; `{}` when there is no data |
| `code` | string | Machine-readable error code on failure; see Section 11 |
| `message` | string | English description on failure, for logging/display only; do not use it in program logic |

Endpoints that do not use the envelope or use a different format are noted in their own sections: `/api/v1/files/*` (raw files), `/api/v1/events/stream` (SSE), diagnostic bundle download (binary), `/api/v1/usb/mode` (envelope without `req_id`), `/api/v1/imu/stream` (HTTP status stays 200 on failure; check `ok`), and the calibration status endpoints marked "raw JSON" in Section 8.

### 5.2 HTTP status codes

| Status code | Corresponding `code` |
|-|-|
| 200 | Success |
| 400 | `bad_request`, `invalid_id`, `invalid_argument`, `out_of_range`, `invalid_mode` (`usb/mode`) |
| 404 | `not_found`, `unsupported_target` |
| 409 | All other error codes (state conflicts, e.g. `disk_unmounted`, `pairing_busy`, `too_many_streams`, `preview_active`) |
| 429 | Diagnostic bundle requested too frequently |
| 503 | `core_unavailable`, `timeout` |

**Determine the result from `ok` + `code`**; the HTTP status is supplementary only.

### 5.3 Request bodies

- `POST` / `PUT` request bodies are JSON; send `Content-Type: application/json`.
- Control commands are queued and executed inside the device. If there is no result within **3 seconds**, `503 timeout` is returned; the command still executes later, so query the status again to confirm.
- Status GETs read a snapshot the device refreshes once per second (recording state, power, etc. lag by up to about 1 second).

---

## 6. Device status snapshot fields

`GET /api/v1/health`, `/recording`, `/device`, `/topology` and MQTT `prop/all` all come from the same device snapshot. The fields are defined below (each endpoint returns only a subset).

### 6.1 Basic information

| Field | Type | Description |
|-|-|-|
| `device_id` | string | Device ID (16 hex digits) |
| `software_version` | string | Software version |
| `hardware_version` | string | Hardware version |
| `structure_version` | string | Mechanical structure version |
| `pcb_version` | string | PCB version |
| `camera` | string | Camera model |
| `release_date` | string | Firmware release date |
| `mac` | string | WiFi (wlan0) MAC address |
| `temp` | number | CPU temperature in **millidegrees Celsius** (e.g. `52000` = 52 °C) |
| `timestamp` | number | Snapshot time, epoch milliseconds |

### 6.2 Operating state

| Field | Type | Description |
|-|-|-|
| `operational_state` | string | `CREATE` / `INIT` / `STANDBY` (idle, ready to record) / `STARTING` / `RECORDING` / `STOPPING` / `ERROR` / `EXIT` |
| `guard_reason` | string | The reason currently **preventing recording from starting**; an empty string means recording is allowed. Values: see 11.2 |
| `calibration_task` | string | Calibration / self-check task in progress: `calibrating` (RoboCap or wrist camera calibration) / `selfcheck_running` (manual geometry self-check) / `imu_calibrating` (IMU intrinsic calibration); recording is rejected while non-empty; an empty string means none. **Not returned by any endpoint**: `GET /api/v1/health`, `GET /api/v1/recording` and MQTT `prop/all` all leave it out. Detect the condition from the `code` of `POST /api/v1/recording/start`, the `RECORD_REFUSED` event, or the status endpoints of each task in Section 8 |
| `is_recording` | bool | Whether the recording pipeline is running |
| `is_recording_key_on` | bool | Desired recording state (true once a start is requested via button / API) |
| `session_dir` | string | Current recording session directory (path on the device); empty when not recording |
| `recording_format` | string | Format used for the next recording: `mp4_db` or `mcap` |
| `last_abort` | object \| null | Information about the last forcibly aborted recording; `null` if none. Fields: `reason`, `device`, `stream`, `detail` (string), `last_good_seq`, `ts` (number, milliseconds) |
| `identify_active` | bool | Whether the device is blinking for identification |
| `identify_remaining_s` | number | Remaining blink time in seconds |
| `usbc_connected` | bool | Whether USB-C is connected to a host |

### 6.3 Sensors

| Field | Type | Description |
|-|-|-|
| `camera_status` | object | `{"chn0":"online", … "chn5":"online"}`, values `online` / `offline` |
| `imu_status` | object | `{"chn0":…}`, same as above |
| `mic_status` / `mag_status` / `baro_status` | string | `online` / `offline` |
| `sensors_absent` | string[] | Names of sensors not present on this hardware model by design |

### 6.4 Power `power`

| Field | Type | Description |
|-|-|-|
| `charging_status` | int | 0 unknown / 1 discharging / 2 charging / 3 full / 4 not charging |
| `charging_type` | int | 0 unknown / 1 fast / 2 trickle / 3 standard |
| `charging_power` | number | Charging power, **µW** |
| `charging_current` | number | Charging current, **µA** |
| `charging_voltage` | number | Charging voltage, **µV** |
| `battery_capacity_uah` | number | Battery charge, **µAh** |
| `charger_available` | bool | Whether the charger chip is available |
| `vin_voltage_uv` | number | Input voltage, µV |
| `vin_state` | string | `ok` / `low` / `critical` / `unknown`. Recording is allowed only when `ok`; below 6.5 V for 5 seconds, recording stops automatically |
| `vin_raw` / `vin_source` | number / string | Raw ADC reading / always `adc` |

### 6.5 Storage `storage`

| Field | Type | Description |
|-|-|-|
| `disk_size` | number | Total storage capacity, **KB** |
| `disk_used` | number | Used capacity, KB (from the same sample as `disk_size`) |
| `total_mins` | number | Total recording duration, **minutes**. Appears in `storage.total_mins` of `GET /api/v1/health`, `storage.total_mins` of MQTT `prop/all`, and `data.total_mins` of the `RECORD_STOP` event |
| `segment_duration` | number | Recording segment length, seconds |

Recording is not allowed when free space is below 500 MiB (`guard_reason=disk_low_space`).

### 6.6 Network `network`

| Field | Type | Description |
|-|-|-|
| `ip` | string | STA (wlan0) IP |
| `ssid` | string | Configured STA SSID |
| `status` | int | 0 disconnected / 1 connecting / 2 connected / 3 unknown |

### 6.7 Time `time`

| Field | Type | Description |
|-|-|-|
| `utc` | string | Current device UTC time, ISO 8601 |
| `epoch_s` | number | Current device time, epoch seconds |
| `ntp_synced` | bool | Whether NTP has synced successfully since this boot |
| `ntp_sync_count` | number | Number of successful NTP syncs |
| `ntp_last_sync_utc` | string | Time of the last successful NTP sync |
| `plausible` | bool | Whether the time is plausible (later than 2026-01-01) |
| `rtc` | string | `valid` / `invalid` (RTC lost power) / `unknown` |

Without internet access the device does not sync via NTP; use `POST /api/v1/time/set` to write the client time to the device.

### 6.8 ISP `isp`

`{"country":"CN","scene":"outdoor","manual_exposure":{"enabled":false,"time_ns":0}}`; for how to set it, see 9.5.

### 6.9 Wrists `slave_*`

| Field | Type | Description |
|-|-|-|
| `slave_whitelist` | string[] | IDs of bound wrists |
| `slave_discovered` | string[] | IDs of wrists discovered but not bound |
| `slave_runtime` | object[] | Runtime state of each bound wrist, reported by the wrist: `device_name` (string), `online` (bool), `time_sync_status` (string, see table below), `record_status` (bool), `position` (string, wearing position such as `left`/`right`, up to 32 characters), `position_conflict` / `conflict_with` (present only on a position conflict) |

`time_sync_status` values:

| Value | Meaning |
|-|-|
| `boot` | Time sync not yet completed (initial value when the wrist comes online) |
| `track` | Locked to RoboCap time |
| `holdover` | Predictive holdover (sync temporarily lost; time continues to be extrapolated from the known offset) |

A wrist must be in `track` or `holdover` to record. Wrist camera calibration and IMU intrinsic calibration require the wrist to be in `track` (see Section 8).

---

## 7. HTTP API reference

### 7.1 Device information and status

#### GET /api/v1/device

Since: firmware 1.4.1 or earlier

Device identity and versions.

Response `data`:

| Field | Type | Description |
|-|-|-|
| `device_id`, `software_version`, `hardware_version`, `structure_version`, `pcb_version`, `camera`, `release_date`, `mac` | string | See 6.1 |
| `build_info` | object | Firmware build information (e.g. `profile`, `version_string`) |
| `mqtt.auth_required` | bool | Always `false` |
| `mqtt.auth_mode` | string | Always `anonymous` |

```bash
curl -s http://192.168.11.1/api/v1/device
```

#### GET /api/v1/health

Since: firmware 1.4.1 or earlier

Operating state overview. `data` contains: `operational_state`, `guard_reason`, `temp`, `power`, `storage`, `network`, `camera_status`, `imu_status`, `mic_status`, `mag_status`, `baro_status`, `sensors_absent`, `slave_runtime`, `slave_whitelist`, `slave_discovered`, `is_recording`, `identify_active`, `identify_remaining_s`, `session_dir`, `last_abort`, `time`. For field meanings, see Section 6.

Returns `503 core_unavailable` when the snapshot is not available (just after boot).

#### GET /api/v1/topology

Since: firmware 1.4.1 or earlier

Device topology: this device + bound wrists.

```json
{"ok":true,"data":{
  "self":{"device_id":"…","id":"…","type":"robocap","software_version":"…","operational_state":"STANDBY"},
  "children":[{"device_name":"…","id":"…","type":"robowrist","online":true,
               "time_sync_status":"track","record_status":false,"position":"left"}]
}}
```

Each item in `children[]` is the same as in GET /api/v1/slaves.

#### POST /api/v1/identify

Since: firmware 1.4.1 or earlier

Makes the device (or a bound wrist) blink for 10 seconds, to locate it among multiple devices. Repeated calls do not extend the time.

Request body:

| Field | Type | Required | Description |
|-|-|-|-|
| `target` | string | No | `self` (default) or the 16-digit ID of a bound wrist |
| `req_id` | string | No | Echoed |

Response `data`: `{"target":"self","remaining_s":10}`.

Errors: `invalid_id` (400), `not_found` (wrist not bound, 404), `slave_offline` (409), `core_unavailable` (503).

#### DELETE /api/v1/identify

Since: firmware 1.4.1 or earlier

Cancels blinking. Request body `{"target":"self"}` (optional). Response `data`: `{"cancelled":true|false}`; for a wrist target, the response format is the same as for POST (`remaining_s` is 0).

#### POST /api/v1/time/set

Since: firmware 1.4.1 or earlier

Writes the client time to the device system clock and RTC (use when the device cannot sync via NTP). Logs a `TIME_SET_MANUAL` event.

Request body:

| Field | Type | Required | Description |
|-|-|-|-|
| `epoch_ms` | number | Yes | Current client time, epoch milliseconds |
| `confirm` | string | Yes | Must be `"set-time"` |

Response `data`: `{"epoch_s": 1794000000, "step_s": 12}` (`step_s` is the adjustment in seconds).

Errors: `bad_request` (wrong confirm), `out_of_range` (time outside the range the firmware accepts), `set_failed` (409).

```bash
curl -s -X POST http://192.168.11.1/api/v1/time/set -H 'Content-Type: application/json' \
     -d "{\"epoch_ms\": $(date +%s%3N), \"confirm\": \"set-time\"}"
```

#### POST /api/v1/time

Since: firmware 1.4.2

Automatic clock handoff: the client sends its time every time it connects to the device, and the device corrects its system clock **only if NTP has never succeeded since this boot and the difference exceeds 5 seconds** (no RTC write, no event). The device's built-in web page calls it when opened and every 10 minutes thereafter. For unconditional time setting, use `POST /api/v1/time/set`.

Request body: `{"epoch_ms": 1794000000000}` (client time; must be later than 2024-01-01, otherwise no correction is made).

Response `data`:

| Field | Type | Description |
|-|-|-|
| `device_epoch_ms` | number | Device time when the request was received (before correction), epoch milliseconds |
| `delta_ms` | number | Client time − device time, milliseconds |
| `applied` | bool | Whether the device clock was corrected this time |
| `ntp_synced` | bool | Whether NTP has succeeded since this boot (when true, no correction is ever made) |

### 7.2 Recording control

#### GET /api/v1/recording

Since: firmware 1.4.1 or earlier

Response `data`: `operational_state`, `guard_reason`, `is_recording`, `session_dir`, `last_abort`, `recording_format`, and `slaves` (array, same format as `GET /api/v1/slaves`). For the total recording duration `total_mins`, read `storage.total_mins` from `GET /api/v1/health`.

#### POST /api/v1/recording/start

Since: firmware 1.4.1 or earlier

Requests the start of recording. **Asynchronous**: success only means the request was accepted; actual start takes a few seconds (`STARTING` → `RECORDING`). Bound, online wrists record along with it.

Request body (optional): `{"req_id":"app-001"}`.

Success response `data`:

| Case | `data` |
|-|-|
| Accepted | `{"accepted":true,"queued":false,"state":"STANDBY"}` (`queued=true` means it is queued behind a preceding stop) |
| Already recording | `{"already":true,"state":"RECORDING"}` |

Failure `code` (HTTP 409): any value in 11.2 Recording guard, or `calibrating` / `selfcheck_running` / `imu_calibrating` (calibration or self-check in progress; the `RECORD_REFUSED` event is also emitted).

After starting, confirm with `GET /api/v1/recording` or the events `RECORD_START`, `RECORD_START_FAIL`.

#### POST /api/v1/recording/stop

Since: firmware 1.4.1 or earlier

Requests the stop of recording. Request body (optional): `{"req_id":"…"}`.

Success response `data`: `{"accepted":true,"state":"RECORDING"}`; if not recording: `{"already":true,"recording":false}`.

After stopping, the device flushes buffered data to disk; do not power off or remove storage before `is_recording` becomes `false`.

#### POST /api/v1/recording/format

Since: firmware 1.4.3

Sets the file format for the **next** recording. Can be changed only while idle.

Request body:

| Field | Type | Required | Description |
|-|-|-|-|
| `format` | string | Yes | `mp4_db` (default: one MP4 per camera + sensor database files, supports encryption) or `mcap` |
| `token` | string | Required when switching to `mcap` | A one-time **release code** specific to this device. MCAP is not encrypted, so switching requires authorization; switching back to `mp4_db` does not. **Contact the FrodoBots backend developers to obtain a release code** |
| `req_id` | string | No | Echoed |

The device verifies the release code online against the FrodoBots backend, so the device must have internet access during verification. A release code can be used only once.

Success response `data`: `{"recording_format":"mcap"}`. The `RECORD_FORMAT_SET` event is emitted; when a release code is used, `RECORD_MCAP_AUTHORIZED` is also emitted.

Error `code`:

| code | Description |
|-|-|
| `invalid_argument` | `format` is not `mp4_db` / `mcap` |
| `recording_active` | Recording in progress |
| `token_required` | Switching to `mcap` without `token` |
| `core_unavailable` | Device ID not yet available (just after boot) |
| `refused` | The backend rejected the release code (already used, expired, or not for this device); `message` is the reason given by the backend |
| `no_internet` | The device cannot reach the backend (no internet / timeout) |
| `tls_error` | TLS handshake with the backend failed |
| `device_not_registered` | The backend cannot find this device |
| `rate_limited` | Too many requests; `message` gives the required wait time |
| `bad_reply` / `server_error` | The backend returned an abnormal response |

### 7.3 Capture metadata

Custom key-value pairs (operator, task, environment, GPS, etc.) written into every subsequent recording file (mp4 udta tags and the sqlite `metadata` table, with keys prefixed `user_`, plus an aggregate JSON `user_metadata`). Changes take effect from the **next recording (mp4: next segment)**. Persisted; cleared by factory reset.

Rules:

- Keys: 1–32 characters, only `a-z`, `0-9`, `_`
- Values: 0–256 bytes of UTF-8, no control characters
- At most 32 keys
- Reserved keys cannot be used: `product`, `version`, `structure_version`, `pcb_version`, `author`, `deviceid`, `camera`, `release_date`, `imu`, `mag`, `subdevices`, `host`, `username`, `key_version`, `user_metadata`, `segment_open_wallclock_utc_ms`, `segment_open_monotonic_us`, `session_id`, `stream`, `position`, `device_id`, `robocap_id`, `hardware_version`, `software_version`

All metadata endpoints return the same `data` on success:

```json
{"items":{"operator":"alice"},"count":1,"updated_at":"2026-11-16T02:15:00Z",
 "limits":{"max_keys":32,"max_key_len":32,"max_value_len":256},"recording":false}
```

Error `code`: `bad_request` (400, request body is not a JSON object / a value is not a string), `invalid_key`, `reserved_key`, `invalid_value`, `too_many_keys`, `io_error` (these are 409). `message` names the offending key.

#### GET /api/v1/metadata

Since: firmware 1.4.1 or earlier

Reads the current metadata.

#### PUT /api/v1/metadata

Since: firmware 1.4.1 or earlier

**Replaces everything.** Request body `{"items":{"k":"v",…}}`; `{"k":"v"}` passed directly is also accepted.

#### POST /api/v1/metadata

Since: firmware 1.4.1 or earlier

**Merges** (adds or overwrites the given keys; other keys are kept). Request body same as PUT.

#### DELETE /api/v1/metadata

Since: firmware 1.4.1 or earlier

Clears all metadata.

#### DELETE /api/v1/metadata/{key}

Since: firmware 1.4.1 or earlier

Deletes one key (`key` must match `[a-z0-9_]+`). Returns success even if the key does not exist.

### 7.4 Browsing and downloading recordings

Device storage is mounted on the device as `/frodobots_disk`, with this directory structure:

```
<device_id>/                                 # 16 hex digits
  <YYYYmmdd_HHMMSS>_session<N>/              # one recording = one session
    robocap_segment<k>_video_<camera_position>.mp4  # one file per camera per segment (mp4_db format)
    robocap_segment<k>_audio_bt.mka                 # Bluetooth headset audio, only when audio recording is on (see 7.12)
    robocap_segment<k>_audio.mka                    # board microphone audio, when the audio source is "mic" (see 7.12)
    …                                        # IMU/magnetometer database files, metadata json, mcap, etc.
    rcalib/<calibration_record>/             # RoboCap's latest calibration result at recording start (see 8.7)
    robowrist_<wrist_id>_<position>/         # one subdirectory per wrist (includes that wrist's rcalib/)
device_calib/                                # all calibration records of each device (see 8.7)
```

Use the file names returned by the API; do not construct them yourself.

#### GET /api/v1/sessions

Since: firmware 1.4.1 or earlier

Lists recording sessions, newest first. If the storage holds directories of more than one device ID, sessions are grouped by device ID and are newest first within each group.

Query parameters: `limit` (default 50, minimum 1, no maximum). There is no offset or paging: to reach older sessions, raise `limit`.

Response `data` (array):

| Field | Type | Description |
|-|-|-|
| `id` | string | Session ID, e.g. `20261116_101500_session3` |
| `device_id` | string | ID of the recording device |
| `started_at` | string | Start time, parsed from the directory name, **UTC**, without a time zone suffix |
| `segments` | number | Highest segment number |
| `bytes` | number | Total session size in bytes (including wrist subdirectories) |
| `recording` | bool | Whether this is the session currently being recorded |
| `url` | string | Path of the detail endpoint |

#### GET /api/v1/sessions/{id}

Since: firmware 1.4.1 or earlier

`id` format: `YYYYmmdd_HHMMSS_session<N>`.

Response `data`: `id`, `device_id`, `segments`, `bytes`, `recording`, and the `files` array:

| Field | Type | Description |
|-|-|-|
| `name` | string | Path relative to the session directory (wrist files carry a subdirectory prefix) |
| `size` | number | Bytes |
| `mtime` | number | Modification time, epoch seconds |
| `kind` | string | `video` / `mcap` / `mcap_incomplete` (`.part` while recording) / `imu` / `mag` / `tactile` / `emg` / `audio` / `metadata` / `other` (inferred from the file name) |
| `url` | string | Download path `/api/v1/files/<device_id>/<id>/<name>` |

Session does not exist: `404 not_found`.

#### GET /api/v1/files/{path}

Since: firmware 1.4.1 or earlier

Static file download; the root is the device storage root (`/frodobots_disk`). **Does not use the JSON envelope**; returns the file content directly. Supports HTTP `Range` (resumable and parallel chunked downloads).

```bash
curl -C - -O "http://192.168.11.1/api/v1/files/<device_id>/<session_id>/<name>"
```

Notes:

- In a session being recorded, files are still being written; wait until recording ends before downloading.
- With encryption enabled, camera MP4s are CENC-encrypted files; see 7.10.
- For large volumes, use USB export (next section): USB export is far faster than WiFi download. Without a computer, copy to a USB stick (7.4.1).

#### GET /api/v1/usb/mode

Since: firmware 1.4.3

USB-C data port mode. Response (no `req_id`): `{"ok":true,"data":{"mode":"export","cap_ip":"192.168.13.1"}}`.

| `mode` | Meaning |
|-|-|
| `export` | When a computer is connected, device storage is presented to it as a **USB drive** (exFAT). **Recording is stopped during export** and cannot be started (`guard_reason=usb_export`) |
| `network` | The device acts as a USB network adapter at `192.168.13.1`; the computer gets `192.168.13.x` via DHCP |

#### POST /api/v1/usb/mode

Since: firmware 1.4.3

Request body: `{"mode":"export"}` or `{"mode":"network"}`. Persisted, takes effect within about 1 second, emits the `USB_MODE_SET` event. Response same as GET. Error: HTTP 400, `{"ok":false,"code":"invalid_mode",…}`.

### 7.4.1 USB stick (copying recordings to a flash drive)

Since: firmware 1.4.4 (not yet released).

A USB flash drive can be plugged into the USB-C data port (directly or through an OTG adapter). The port switches to host role by itself and the device mounts the stick within about 1 second; `GET /api/v1/storage/external` then reports it. Recordings can be copied from device storage to the stick. **Recording straight to the stick is not supported**: a flash drive cannot keep up with the 7+ files a recording writes in parallel.

- File systems: exFAT and FAT32 are recommended; NTFS is also writable. FAT32 cannot hold files of 4 GB or more, so a copy that contains one is refused (`file_too_large_fat32`).
- Copying runs in the background, one job at a time, limited to about 20 MB/s so that recording keeps priority. It is allowed during recording: files of the session being recorded that were written within the last 15 seconds are skipped and listed in `skipped`.
- Each file is written as `<name>.part`, flushed and then renamed, so a cancelled or failed copy leaves no partial file; files already completed stay on the stick. File modification times are preserved.
- All paths are relative to the root of their disk: device storage paths are the same as in `/api/v1/files/` (e.g. `<device_id>/20261116_101500_session3`), stick paths are relative to the stick root. Paths outside the disk and symbolic links are rejected.
- Before unplugging, call `POST /api/v1/storage/external/eject`.

Typical flow:

```bash
IP=192.168.11.1
# 1) Is a stick mounted? (present / mounted / free_kb)
curl -s http://$IP/api/v1/storage/external
# 2) Pick what to copy (or use the ids from GET /api/v1/sessions)
curl -s "http://$IP/api/v1/storage/internal/files?path=<device_id>"
# 3) Start the copy
curl -s -X POST http://$IP/api/v1/storage/copy -H 'Content-Type: application/json' \
     -d '{"sources":["<device_id>/20261116_101500_session3"],"dest_dir":"robocap"}'
# 4) Poll the job until state is done / failed / cancelled
curl -s http://$IP/api/v1/storage/jobs/c1
# 5) Eject, then unplug
curl -s -X POST http://$IP/api/v1/storage/external/eject
```

#### GET /api/v1/storage/external

Since: firmware 1.4.4 (not yet released).

State of the USB stick.

```json
{"ok":true,"data":{"present":true,"mounted":true,"ejected":false,"read_only":false,"device":"/dev/sda1","mount_point":"/mnt/udisk","fs":"exfat","label":"DATA","total_kb":62914560,"free_kb":60817408,"port_mode":"host","recording":false,"copy_job":"c1"}}
```

| Field | Type | Description |
|-|-|-|
| `present` | bool | A stick is plugged in |
| `mounted` | bool | The stick is mounted and can be used |
| `ejected` | bool | Ejected with the eject endpoint and still plugged in: safe to remove. To use it again, unplug and re-plug it |
| `read_only` | bool | Mounted read-only (cannot be a copy target) |
| `fs` / `label` | string | File system (`exfat`, `fat32`, `ntfs`, …; empty if unknown) / volume label |
| `total_kb` / `free_kb` | number | Capacity / free space of the stick, KB |
| `device` / `mount_point` | string | Device-side names, for display only |
| `port_mode` | string | `host` (a stick is attached) / `device` (a computer or charger is attached) / `none` |
| `recording` | bool | A recording is running |
| `copy_job` | string | ID of the most recent copy job (also after it has finished); empty if there has been none since boot |

#### GET /api/v1/storage/internal/files, GET /api/v1/storage/external/files

Since: firmware 1.4.4 (not yet released).

Lists one directory of device storage (`internal`) or of the stick (`external`). Query parameter `path`: directory relative to the disk root; empty = root.

```json
{"ok":true,"data":{"root":"emmc","path":"<device_id>","entries":[{"name":"20261116_101500_session3","dir":true,"size":4096,"mtime":1794000000,"writing":false}]}}
```

`root` is `emmc` or `usb`. Entries are sorted directories first, then by name; `mtime` is epoch seconds. `writing=true` (device storage only) marks a file of the session being recorded that was written within the last 15 seconds; a copy skips it. Symbolic links and special files are not listed.

Errors: `usb_disk_absent` (external: no usable stick mounted), `invalid_argument` (path not found, not a directory, or outside the disk), `io_error`.

#### POST /api/v1/storage/copy

Since: firmware 1.4.4 (not yet released).

Starts copying files and directories from device storage to the stick. Asynchronous: returns the new job at once; follow it with `GET /api/v1/storage/jobs/{id}`.

| Field | Type | Required | Description |
|-|-|-|-|
| `sources` | string[] | Yes | Files or directories relative to the device storage root, e.g. `<device_id>/20261116_101500_session3`. Directories are copied recursively; the storage root itself is not allowed |
| `dest_dir` | string | No | Target directory relative to the stick root; empty = stick root; created if missing. Each source is copied into it under its own name (the last path component) |

Before starting, the device checks that the total size plus 1 MiB fits in the free space of the stick and, on FAT32, that no file is 4 GB or larger. Success data: the job (same format as `GET /api/v1/storage/jobs/{id}`, `state=running`).

| code | Description |
|-|-|
| `invalid_argument` | `sources` empty; a source does not exist or is outside device storage; `dest_dir` is outside the stick |
| `usb_disk_absent` | No stick mounted, or it is mounted read-only |
| `copy_running` | Another copy job is still running |
| `file_too_large_fat32` | The stick is FAT32 and a file is 4 GB or larger; `message` names the file |
| `insufficient_space` | Not enough free space on the stick |

#### GET /api/v1/storage/jobs/{id}

Since: firmware 1.4.4 (not yet released).

State of a copy job. The device keeps the latest 10 jobs; job IDs (`c1`, `c2`, …) restart after a reboot.

```json
{"ok":true,"data":{"id":"c1","state":"running","code":"","message":"","current":"<device_id>/20261116_101500_session3/robocap_segment1_video_left_front.mp4","total_bytes":5368709120,"done_bytes":1073741824,"total_files":42,"done_files":7,"skipped_files":0,"skipped":[],"elapsed_ms":53000}}
```

| Field | Description |
|-|-|
| `state` | `running` / `done` / `failed` / `cancelled` |
| `code` / `message` | When `failed`: `usb_removed` (stick unplugged), `write_failed`, `read_failed`, `insufficient_space` (stick became full) |
| `current` | File being copied (relative to the device storage root); empty when finished |
| `total_bytes` / `done_bytes` | Bytes to copy / copied so far (progress = done_bytes / total_bytes) |
| `total_files` / `done_files` | Files to copy / completed |
| `skipped_files` / `skipped` | Files skipped because they were still being recorded, and their paths |
| `elapsed_ms` | Running time of the job, milliseconds |

Unknown ID: 404 `not_found`. When the job ends, the event `STORAGE_COPY_ENDED` (done / cancelled) or `STORAGE_COPY_FAILED` is emitted.

#### POST /api/v1/storage/jobs/{id}/cancel

Since: firmware 1.4.4 (not yet released).

Cancels a copy job. No request body. The job becomes `cancelled` shortly afterwards; the file being copied is removed, files already completed stay. Success data: the job. Unknown ID: 404 `not_found`.

#### POST /api/v1/storage/external/eject

Since: firmware 1.4.4 (not yet released).

Flushes and unmounts the stick so that it can be removed safely. No request body. Success data: `{"ejected":true}`; afterwards `GET /api/v1/storage/external` shows `ejected=true` until the stick is unplugged. Emits `STORAGE_USB_EJECTED`.

Errors: `usb_disk_absent` (no stick), `copy_running` (cancel the copy first), `busy` (the stick is in use and cannot be unmounted).

#### POST /api/v1/storage/external/format (high risk)

Since: firmware 1.4.4 (not yet released).

Erases everything on the stick and creates a new file system, then mounts it again. Device storage is not touched.

| Field | Type | Required | Description |
|-|-|-|-|
| `fs` | string | Yes | `exfat` or `fat32` |
| `label` | string | No | Volume label (adjusted to what the file system allows) |
| `confirm` | string | Yes | Must be `"format"` |

Success data: `{"formatted":true,"fs":"exfat","label":"DATA"}`. Emits `STORAGE_USB_FORMATTED`, or `STORAGE_USB_FORMAT_FAILED` on failure.

Errors: `invalid_argument` (bad `fs` or `confirm`), `usb_disk_absent`, `copy_running`, `busy` (cannot unmount), `format_failed`, `mount_failed` (formatted, but mounting failed: re-plug the stick). Require a second confirmation in the client UI.

### 7.5 Camera preview (HTTP part)

Previews are switched on and off via the MQTT services `preview_switch` / `wrist_preview_switch` (see 9.4); HTTP provides querying and close-all. For pulling streams, see Section 10.

#### GET /api/v1/preview/channels

Since: firmware 1.4.1 or earlier

Description of the 6 onboard cameras.

```json
{"ok":true,"data":{"channels":[
  {"index":0,"path":"ch0","position":"left_front","device":"/dev/video…"}, …]}}
```

| Field | Type | Description |
|-|-|-|
| `index` | number | 0–5, the index into `channels` of `preview_switch` |
| `path` | string | Stream path (`ch0`–`ch5`) |
| `position` | string | Camera mounting position; empty string when not configured |
| `device` | string | Camera device name (configured value) |

#### GET /api/v1/preview/state

Since: firmware 1.4.3

Previews **actually** running on the device (regardless of which client opened them).

```json
{"ok":true,"data":{
  "channels":[{"index":0,"path":"ch0","position":"…","active":true,"on_s":12}, …],
  "wrists":[{"device":"…","position":"left","online":true,"active":false}],
  "any_active":true,"any_wrist_active":false,"held_by":""}}
```

A non-empty `held_by` (`selfcheck` / `calib_capture` / `wrist_calib` / `imu_intrinsic`) means the cameras are held by a calibration or self-check task (see Section 8); in that state previews cannot be opened and close_all is not possible.

#### POST /api/v1/preview/close_all

Since: firmware 1.4.3

Closes all onboard and wrist previews (regardless of who opened them). No request body.

Success `data`: `{"closed":"ch0,ch3","wrists":"left"}` (comma-separated lists of what was closed).

Errors: `task_running` (409, held by a `held_by` task), `preview_unavailable`.

### 7.6 IMU live stream

Pushes raw data from the left and right onboard IMUs in real time on the MQTT topic `robocap/<device_id>/data/imu/<0|1>` (0 = left, 1 = right); for the format, see 9.3. It behaves like a preview: off by default, off after reboot, **cannot be enabled during recording, and stops automatically when recording starts**. IMU intrinsic calibration cannot start while the IMU live stream is on (`blocked_by=imu_stream`).

#### GET /api/v1/imu/stream

Since: firmware 1.4.3

Response: `{"ok":true,"data":{"running":false,"batch":10,"channels":[false,false],"sent":[0,0],"dropped":[0,0]}}`

#### POST /api/v1/imu/stream

Since: firmware 1.4.3

Request body:

| Field | Type | Required | Description |
|-|-|-|-|
| `enable` | bool | Yes | On / off |
| `channels` | bool[2] | No | `[left, right]`; both on by default |
| `batch` | int | No | Samples per packet, 1–100; default 10 |

Response: `{"ok":…,"code":"…","message":"…","data":<same as GET>}`. **HTTP status stays 200 on failure.**`code` values: `invalid_payload`, `not_ready`, `recording`, `invalid_batch`, `invalid_channels`, `no_imu`.

Equivalent MQTT service: `imu_switch` (see 9.4).

### 7.7 Wrists (RoboWrist)

Wrists connect through the RoboCap hotspot. Client applications communicate only with RoboCap, which relays to the wrists.

**Binding**: scan and pair with `pairing/scan` → `pairing/start`. RoboCap connects to the wrist hotspot (`Robowrist_xxxxxx`) and writes the binding configuration to the wrist; after rebooting, the wrist joins automatically and becomes a bound wrist. To unbind, use `DELETE /api/v1/slaves/{id}`.

Each wearing position (position) can have only one wrist; on a conflict, recording cannot start (`guard_reason=position_conflict`).

#### GET /api/v1/slaves

Since: firmware 1.4.1 or earlier

List of bound wrists. `data` is an array:

| Field | Type | Description |
|-|-|-|
| `id` / `device_name` | string | Wrist ID (16 hex digits) |
| `type` | string | Always `robowrist` |
| `online` | bool | Whether online |
| `time_sync_status` | string | `boot` (time sync not yet completed) / `track` (time locked) / `holdover` (predictive holdover). Must be `track` or `holdover` to record |
| `record_status` | bool | Whether recording |
| `position` | string | Wearing position, up to 32 characters |
| `position_conflict` / `conflict_with` | string | Present only on a position conflict |

#### GET /api/v1/slaves/discovered

Since: firmware 1.4.1 or earlier

Array of IDs of wrists discovered but not bound: `{"ok":true,"data":["0123456789abcdef"]}`.

#### DELETE /api/v1/slaves/{id}

Since: firmware 1.4.1 or earlier

Unbinds a wrist. The device tells the wrist to clear its binding and reboot (events `SLAVE_UNBIND_SENT`, `SLAVE_UNBIND_ACK`); if the wrist is offline at the time, this is recorded and the wrist is notified automatically the next time it comes online (`SLAVE_UNBIND_PENDING`). RoboCap's copy of that wrist's calibration is deleted at the same time.

Success `data`: `{"count":1}` (number of bound wrists remaining after unbinding).

#### POST /api/v1/pairing/scan

Since: firmware 1.4.1 or earlier

Synchronously scans for nearby wrist hotspots (takes a few seconds). No request body.

```json
{"ok":true,"data":{"found":[{"ssid":"Robowrist_a1b2c3","bssid":"…","signal":-48,"freq":2437}],"paired_count":1}}
```

`signal` is in dBm, `freq` in MHz; `paired_count` is the current number of bound wrists.

#### POST /api/v1/pairing/start

Since: firmware 1.4.1 or earlier

Starts pairing (asynchronous); poll progress with `GET /api/v1/pairing/status`. Pairing is not possible during recording.

Request body (one of three forms):

```json
{"ssid":"Robowrist_a1b2c3","position":"left"}
{"targets":[{"ssid":"Robowrist_a1b2c3","position":"left"},{"ssid":"Robowrist_d4e5f6","position":"right"}]}
{"all":true}
```

| Field | Description |
|-|-|
| `ssid` | Must start with `Robowrist_` |
| `position` | Optional wearing position: 1–32 characters from `a-z0-9_` (e.g. `left`, `right`, `waist`, `arm2`). If omitted, the device chooses automatically |
| `all` | Pairs **all** wrists in range (rewrites their configuration and reboots them; in a lab with multiple devices, use `targets` instead) |

Success `data`: `{"started":true,"targets":2}`.

Error `code`: `bad_request`, `pairing_busy`, `recording_busy`, `core_unavailable`.

#### POST /api/v1/pairing/identify

Since: firmware 1.4.3

Makes an **unbound** wrist blink (briefly joins its hotspot, writes no configuration), to confirm which SSID belongs to the wrist in hand. Request body: `{"ssid":"Robowrist_a1b2c3"}`. Success `data`: `{"started":true}`; for progress, see `pairing/status` (`action="identify"`).

#### GET /api/v1/pairing/status

Since: firmware 1.4.1 or earlier

```json
{"ok":true,"data":{"state":"waiting_online","action":"pair","blink_s":0,"ssid":"Robowrist_a1b2c3",
  "device_id":"0123456789abcdef","error":"","conflict_position":"","conflict_with":"",
  "done":1,"total":2,"paired":["0123456789abcdef"]}}
```

| Field | Description |
|-|-|
| `action` | `pair` or `identify` |
| `state` | pair: `idle` / `scanning` / `connecting` / `writing` / `waiting_online` / `done` / `failed` / `cancelled`; identify: `connecting` / `identifying` / `identified` / `failed` / `cancelled` |
| `blink_s` | Blink duration reported by the wrist during identify (seconds) |
| `ssid` / `device_id` | The wrist currently being processed |
| `error` | Failure reason: `no_wrist_found`, `bad_ssid`, `wrist_info_failed`, `wrist_id_invalid`, `position_conflict`, `wrist_bind_write_failed`, `whitelist_add_failed`, `cancelled`, etc. |
| `conflict_position` / `conflict_with` | When `error=position_conflict`: the conflicting position and the wrist occupying it |
| `done` / `total` | Completed / total |
| `paired` | IDs of wrists successfully paired in this run |

#### DELETE /api/v1/pairing

Since: firmware 1.4.1 or earlier

Cancels pairing in progress. `data`: `{"cancelled":true|false}`.

### 7.8 WiFi (connecting the device to an external network)

#### POST /api/v1/wifi/scan

Since: firmware 1.4.1 or earlier

Scans all nearby WiFi networks.

```json
{"ok":true,"data":{"networks":[{"ssid":"Office","signal":-55,"freq":5180,"security":"WPA2","robowrist":false}]}}
```

`security`: `OPEN` / `WPA2` / `WPA3`; `robowrist=true` means this is a wrist hotspot.

#### POST /api/v1/wifi/connect

Since: firmware 1.4.1 or earlier

Joins the device (STA) to the specified WiFi. **Asynchronous**; poll the result via the `connect` field of `GET /api/v1/wifi/status`. Only one connect request is allowed at a time.

| Field | Type | Required | Description |
|-|-|-|-|
| `ssid` | string | Yes | 1–32 bytes, no control characters |
| `psk` | string | No | 8–63 printable ASCII characters, or a 64-digit hex raw PSK; leave empty for open networks |
| `security` | string | No | `WPA2` / `WPA3` / `OPEN`, etc. |
| `req_id` | string | No | Echoed |

Success `data`: `{"accepted":true,"op_id":3}`.

Errors: `invalid_argument` (400, `message` gives the reason, without the password), `wifi_busy`, `device_busy` (409).

The password is written only to the device's WiFi configuration file and never appears in logs, events or responses. Factory reset clears the STA configuration.

#### GET /api/v1/wifi/status

Since: firmware 1.4.1 or earlier

```json
{"ok":true,"data":{
  "ssid":"Office","state":"COMPLETED","bssid":"…","key_mgmt":"WPA2-PSK","freq":5180,
  "ip":"192.168.1.88","connected":true,
  "connect":{"active":false,"op_id":3,"phase":"connected","reason":"","ssid":"Office","ip":"192.168.1.88","elapsed_s":6.2},
  "internet":{"reachable":true,"checked":true,"host":"…","age_s":12.0}}}
```

| Field | Description |
|-|-|
| `state` | wpa_supplicant state; `COMPLETED` means connected |
| `ip` | Set only when connected |
| `connect.phase` | Most recent connect request: `idle` / `applying` / `associating` / `dhcp` / `connected` / `failed` |
| `connect.reason` | Failure reason: `wrong_password`, `timeout` (network not found or not associated), `dhcp_timeout` (associated but no address obtained), `device_busy` |
| `internet.reachable` | Whether the device can reach the FrodoBots cloud (probed in the background at most once every 30 seconds; `checked=false` means not yet probed) |

Failure: `core_unavailable` (WiFi service unreachable).

### 7.9 Events

For the event model, see Section 12.

#### GET /api/v1/events/stream

Since: firmware 1.4.1 or earlier

Server-Sent Events (`text/event-stream`), pushing device events in real time (including WARN-and-above events relayed from bound wrists).

```
event: device
data: {"ts":"2026-11-16T02:15:00.123Z","boot_id":"…","uptime_ms":123456,"seq":42,"sev":"INFO","code":"RECORD_START","msg":"…","data":{…}}

: keepalive
```

- The SSE event name is always `device`; `data` is one line of event JSON.
- A comment line `: keepalive` is sent after 15 seconds without events.
- **At most 4 concurrent subscriptions**; beyond that, `409 too_many_streams` is returned. Reuse connections, and reconnect after disconnecting.
- Browsers can use `new EventSource("http://<ip>/api/v1/events/stream")` directly.

#### GET /api/v1/events/recent

Since: firmware 1.4.1 or earlier

Recent event log (oldest to newest). Query parameter `limit`: 1–1000, default 200. `data` is an array of event JSON.

### 7.10 Data encryption

When enabled, camera MP4s are encrypted with ISO CENC (AES-128-CTR), and each file's content key is wrapped with RSA-OAEP and written into the file metadata; only the holder of the paired private key can decrypt. Other sensor data is not encrypted.

- **Enabling**: completes as long as the device is online; the device fetches its own public key from the FrodoBots backend, with no backend confirmation needed.
- **Disabling**: not possible. Once encryption is enabled on a device it stays enabled; there is no API, release code or other way to turn it off.

#### GET /api/v1/encryption

Since: firmware 1.4.1 or earlier

```json
{"ok":true,"data":{"enabled":true,"key_version":3,"fingerprint":"…","generated_at":"…",
  "enabled_at":"…","updated_at":"…","username":"…","key_loaded":true}}
```

| Field | Description |
|-|-|
| `enabled` | Whether enabled |
| `key_version` | Public key version (written into every encrypted file; the decrypting side uses it to select the private key) |
| `fingerprint` | Public key fingerprint |
| `key_loaded` | `true` = recordings are encrypted; `false` = recordings are not encrypted |
| `username` | Operator username written into recording file metadata |

#### POST /api/v1/encryption/enable

Since: firmware 1.4.1 or earlier

Enables encryption (refreshes the public key if already enabled). Request body: `{"confirm":"ENABLE"}` (required). On success, returns the same `data` as GET and emits the event `ENCRYPTION_ENABLED` (first enable) or `ENCRYPTION_KEY_REFRESHED`.

Error `code`:

| code | Description |
|-|-|
| `bad_request` | `confirm` is not `"ENABLE"` |
| `core_unavailable` | Device ID not yet available (just after boot) |
| `no_internet` | The device cannot reach the backend (no internet / timeout) |
| `tls_error` | TLS handshake with the backend failed |
| `device_not_registered` | The backend has no registration for this device |
| `id_mismatch` / `key_invalid` / `key_downgrade` | The public key issued by the backend does not match this device / is invalid / has a lower version than the device's current one; the device keeps its previous state |
| `server_error` | The backend returned an abnormal response |

On failure, the `ENCRYPTION_ENABLE_FAILED` event is also emitted.

#### POST /api/v1/encryption/username

Since: firmware 1.4.1 or earlier

Sets the operator username (1–256 characters). Request body: `{"username":"alice"}`. On success, returns the same `data` as GET. Error: `bad_request` (invalid length).

### 7.11 Diagnostic bundles

Used by technical support for troubleshooting. Only one can be generated at a time.

#### GET /api/v1/diag/bundle

Since: firmware 1.4.1 or earlier

Generates and downloads a RoboCap diagnostic bundle (logs, events, redacted configuration, system state) as `application/gzip` with `Content-Disposition: attachment`. Generation takes up to about 90 seconds. Requests must be at least 10 seconds apart, otherwise `429` is returned (`code` is `busy` or indicates the cooldown). Failures: `504 timeout`, `500 diag_failed`.

#### GET /api/v1/slaves/{id}/diag

Since: firmware 1.4.1 or earlier

Fetches a wrist's diagnostic bundle (`.tar` or `.tar.gz`) via RoboCap. `id` is 16 hex digits. Requests must be at least 30 seconds apart, otherwise `429` is returned. Other failures return the corresponding HTTP status and envelope.

---

### 7.12 Bluetooth headset and recording audio

A Bluetooth headset (HFP) can record the operator's voice together with the video. The headset is paired on the device; its microphone is recorded into one audio file per segment, next to the camera files (see 7.4):

```
robocap_segment<k>_audio_bt.mka     # Bluetooth headset: Matroska, PCM s16le, mono, 16 kHz (mSBC) or 8 kHz (CVSD)
robocap_segment<k>_audio.mka        # board microphone (source "mic"): Matroska, PCM, 48 kHz, 2 channels
```

Audio timing (important for alignment): the time of sample *i* = tag `FIRST_SAMPLE_MONOTONIC_US` + *i* × 10⁶ / `SAMPLE_RATE` (µs, `CLOCK_MONOTONIC`, the same clock as the camera frames: MP4 `comment` = `first_frame_monotonic_us`). The tag `BT_LATENCY_US` (currently `85000`) is the fixed audio delay of the Bluetooth path; subtract it to put audio on the video's timeline. The samples and `FIRST_SAMPLE_MONOTONIC_US` themselves are **not** shifted. Other tags: `OPEN_WALLCLOCK_UTC_MS` (reference only, not for alignment), `SOURCE=bluetooth`, `SAMPLE_RATE`, `CHANNELS`, `CODEC` (`mSBC` / `CVSD`), `BT_MAC`, `BT_NAME`, `BT_CONNECTED_AT_START`. Matroska tag names are upper-case; match them case-insensitively. While the headset is disconnected during a recording, silence is written (no gaps) and the device reconnects it by itself.

Bluetooth headsets, audio recording and the board microphone are new in 1.4.4 (not yet released); nothing in this section is in 1.4.3-rc7.

Long Bluetooth operations (scan, connect, disconnect, forget) run in the background: the POST only starts them (`{"started":true}`), then poll `GET /api/v1/bt/status` (`busy`, `step`, `last_error`, `last_ok`). Only one operation runs at a time; another one returns `busy`.

#### GET /api/v1/recording/audio

Since: firmware 1.4.4 (not yet released)

Audio settings of the recording.

| Field | Type | Description |
|-|-|-|
| `enabled` | bool | Record audio (persisted, default `false`) |
| `source` | string | `bt` (Bluetooth headset) or `mic` (board microphone) |
| `denoise` | bool | Board microphone only: noise reduction (RNNoise) keeps voices and removes claps / ambient sound (persisted, default `true`; takes effect at the next recording start). The Bluetooth path is never denoised |
| `mic` | object | Board microphone description: `supported` (true), `channels`, `sample_rate`, `sample_fmt` |
| `bt_mac` | string | MAC of the recording headset, `""` when none was added |
| `bt_volume_pct` | number | Recording level of the headset microphone, 0–150 % |
| `recording` | bool | A recording is running (settings are locked) |

#### POST /api/v1/recording/audio

Since: firmware 1.4.4 (not yet released)

Request body: any of `{"enabled": true}`, `{"source": "bt"}` / `{"source": "mic"}`, `{"denoise": false}` (at least one field). Persisted; takes effect at the **next** recording start. Response: same as GET.

Error `code`: `invalid_argument` (bad types, unknown source, empty body); `recording` (HTTP 409, a recording is running).

#### GET /api/v1/bt/status

Since: firmware 1.4.4 (not yet released)

| Field | Type | Description |
|-|-|-|
| `available` | bool | A powered Bluetooth controller exists |
| `address` | string | Controller address |
| `busy` | string | Running operation: `""`, `scan`, `connect`, `disconnect`, `forget` |
| `busy_mac` | string | Headset the running operation is about |
| `step` | string | Human-readable progress of the running operation |
| `last_error` / `last_ok` | string | Result of the last finished operation (`last_error` empty = success) |
| `scan_age_s` | number | Age of the scan result in seconds |
| `devices` | array | Scan result and paired devices: `mac`, `name`, `icon` (BlueZ icon, e.g. `audio-headset`), `audio` (is an audio device), `paired`, `connected`, `rssi` (0 = unknown), `battery` (%, −1 = not reported) |
| `recording_headset` | object | The headset the recording uses: `mac`, `name`, `paired`, `connected`, `hfp` (HFP link up), `feeding` (patched into the recording input), `codec` (`mSBC` / `CVSD` / `""`), `sample_rate` (16000 / 8000 / 0), `channels`, `battery`, `mic_pct`, `speaker_pct` |
| `echo_enabled` / `echo_running` | bool | Echo test switch / echo loopback active |
| `recording` | bool | A recording with Bluetooth audio is running |
| `mic_volume_pct` | number | Persisted recording level |
| `max_pct` | number | Upper limit for volumes (150) |

Headsets report battery only in steps of 10 % and only on connect or change; some report it for the charging case rather than the earbuds.

#### POST /api/v1/bt/scan

Since: firmware 1.4.4 (not yet released)

Starts a 12 s discovery (put the headset in pairing mode first). No body. Result in `GET /api/v1/bt/status` → `devices`.

#### POST /api/v1/bt/connect

Since: firmware 1.4.4 (not yet released)

Body: `{"mac":"AA:BB:CC:DD:EE:FF"}`. Pairs if needed, trusts, connects HFP and makes this headset the **recording headset** (persisted). The device reconnects it automatically after it is switched off/on or after a reboot.

Error `code`: `invalid_argument` (bad MAC), `busy` (another operation is running).

#### POST /api/v1/bt/disconnect

Since: firmware 1.4.4 (not yet released)

Body: `{"mac":"…"}`. Drops the link; automatic reconnection of this headset stops until the next connect or reboot. Errors as for connect.

#### POST /api/v1/bt/forget

Since: firmware 1.4.4 (not yet released)

Body: `{"mac":"…"}`. Unpairs the headset; if it was the recording headset, the recording headset is cleared. Errors as for connect.

#### POST /api/v1/bt/volume

Since: firmware 1.4.4 (not yet released)

Body: `{"which":"mic","pct":120}` or `{"which":"speaker","pct":80}`, `pct` 0–150. `mic` = recording level (persisted, applied at once); `speaker` = headset speaker level of the echo test. Synchronous; response `{"which":"mic","pct":120}`.

#### POST /api/v1/bt/echo

Since: firmware 1.4.4 (not yet released)

Body: `{"on":true}` / `{"on":false}`. Echo test: the headset microphone is played back on the headset speaker, to check the headset works. Switched off automatically when a recording starts.

Error `code`: `invalid_argument` (`on` missing or not a bool); `recording` (HTTP 409, a recording is running).

### 7.13 Other endpoints (internal, factory and legacy)

Not intended for client applications; listed so that every endpoint the firmware serves is accounted for.

| Endpoint | Since | Purpose |
|-|-|-|
| `POST /api/v1/admin/login`, `POST /api/v1/admin/logout` | 1.4.3 | Administrator session of the device web page (factory use) |
| `GET /api/v1/admin/hardware`, `POST /api/v1/admin/hardware` | 1.4.3 | Structure / PCB / hardware version written at the factory (`/userdata/robocap_version.json`); admin session required |
| `POST /api/v1/slaves` | 1.4.1 or earlier | Add one wrist ID (`{"id":"…"}`) to the bound-wrist list without the pairing flow; use 7.7 pairing instead |
| `GET /api/v1/slaves/{id}/ip` | 1.4.3 | Current IP of a bound wrist (`{"ip":"…"}`, empty when unknown); used by the wrist diagnostic bundle |
| `POST /api/v1/slam/start`, `POST /api/v1/slam/stop`, `GET /api/v1/slam/status` | 1.4.3 | On-device SLAM evaluation (development) |
| `GET /api/v1/speaker`, `POST /api/v1/speaker`, `POST /api/v1/speaker/test` | 1.4.4 (not yet released) | Voice prompts on the board speaker (test version, off by default). `data`: `{"enabled":false,"volume":80,"available":true}`. POST body: `enabled` (bool) and/or `volume` (0–100, clamped), persisted; otherwise `invalid_argument`. `speaker/test` plays a test prompt |
| `GET /api/v1/dmc_lock` | 1.4.3 | State of the DDR frequency lock held during recording (diagnostics) |
| `GET /api/v1/preview/bitrate`, `POST /api/v1/preview/bitrate` | 1.4.1 or earlier | **Removed behaviour**: GET only says the setting no longer applies; POST returns HTTP 410 `gone`. Pass `bitrate_kbps` in `preview_switch` instead (9.4) |
| `GET /api/status`, `GET /api/device` | 1.4.1 or earlier | Legacy endpoints from before `/api/v1`; use `GET /api/v1/health` / `GET /api/v1/device` |

## 8. Calibration and geometry self-check

RoboCap performs all calibration on the device, and the results are delivered directly with the recorded data, with no dependency on a server. There are four tasks:

| Task | What is calibrated | Endpoint prefix | Duration |
|-|-|-|-|
| **RoboCap camera-IMU calibration** | Intrinsics of the 6 cameras (KB4 fisheye model), inter-camera extrinsics, and the extrinsics and time offset between the left/right side cameras and the IMUs | `/api/v1/calib/capture/*`, `/api/v1/calib/result*` | Several minutes of capture, several minutes of solving |
| **Wrist camera calibration** | Intrinsics and camera-IMU extrinsics of each wrist camera (up to 4 at once) | `/api/v1/calib/wrist/*` | Several minutes of capture, about 1 minute of solving |
| **IMU intrinsic calibration** | Noise model (noise density, random walk) of the RoboCap left/right IMUs and the selected wrist IMUs | `/api/v1/calib/imu_intrinsic/*` | Fixed 75 minutes (5 minutes of warm-up + 70 minutes of stationary capture) |
| **Geometry self-check (Sampson)** | Uses ordinary scene images to check that the geometry of the front stereo pair and the eye stereo pair still matches the latest calibration; read-only, does not modify calibration | `/api/v1/selfcheck*` | About 30 seconds, at most 120 seconds |

There are also two summary endpoints: GET /api/v1/progress (capture / solve progress of each task) and GET /api/v1/calib/factory_status (the most recent result of each calibration).

Recommended order: perform IMU intrinsic calibration first (the camera-IMU solve uses its noise model), then RoboCap camera-IMU calibration and wrist camera calibration, and finally confirm with the geometry self-check.

### 8.1 Common conventions

**Response format**. Calibration endpoints fall into two groups:

- **Raw JSON** (no envelope, the object is returned directly): `GET /calib/capture/status`, `GET /calib/board`, `GET /calib/rig`, `GET /calib/result/latest`, `GET /calib/result/list`, `GET /calib/result`, `GET /calib/wrist/status`, `GET /calib/wrist/board`, `GET /calib/wrist/current`, `GET /calib/imu_intrinsic/status`, `GET /calib/imu_intrinsic/list`, `GET /progress` (when the parameters are valid).
- **Envelope** (5.1): all other `POST` endpoints, plus `GET /calib/auto_solve`, `GET /calib/factory_status`, `GET /calib/wrist/records`, `GET /calib/wrist/record` (without `file`), `GET /calib/imu_intrinsic/wrist_records`, `GET /calib/imu_intrinsic/wrist_record` (without `file`), `GET /selfcheck`, `GET /selfcheck/list`, `POST /selfcheck/limits`.

**File download endpoints** (`.../file`, `.../archive`, and `.../record` with the `file` parameter) return the file content directly with `Content-Disposition: attachment`; when the file is not found they return HTTP 404 and `{"ok":false,"code":"not_found"}`.

**Error codes** map to HTTP status per 5.2: `bad_request` is 400, `not_found` is 404, and all other calibration error codes are 409.

**Keep-alive**. Capture for RoboCap camera-IMU calibration and wrist camera calibration requires the client to keep polling the corresponding `status` endpoint (2 times per second is appropriate): **if nobody polls for 60 consecutive seconds, the device stops capture automatically** (data is kept, and the status contains `"auto_stopped":true`). This prevents the preview encoders from running indefinitely after the page is closed.

**Mutual exclusion**. Calibration and self-check both require exclusive use of the cameras or IMUs:

- No calibration / self-check can start while recording is in progress; while any calibration / self-check is in progress, `recording/start` and the record key are rejected (`code` is `calibrating` / `selfcheck_running` / `imu_calibrating`; see `calibration_task` in 6.2). Starting a recording ends any wrist camera calibration capture in progress (data is kept).
- No calibration / self-check can start while a camera preview is open (`preview_active`, `wrist_preview_active`): close previews first with `POST /api/v1/preview/close_all`. While any calibration / self-check is in progress, opening the onboard preview with `preview_switch` is rejected; while wrist camera calibration or IMU intrinsic calibration is in progress, opening the wrist preview with `wrist_preview_switch` is rejected (`errmsg=calibrating`).
- While the storage is connected to a computer as a USB drive, RoboCap camera-IMU calibration and the geometry self-check cannot start (`usb_export`).
- Mutual exclusion between tasks is defined by the error codes listed for each endpoint.

**Calibration board**. All camera calibration uses a 6×6 tag36h11 AprilGrid (tag spacing ratio 0.3). The presets are the same pattern printed on 150 / 200 / 300 / 500 mm square sheets, with tag edge lengths of 16.5 / 22 / 33 / 55 mm respectively; the default is 500 mm. A tag needs at least about 25 pixels in the image to be detected reliably, so the maximum working distance is about 25 × the tag edge length (about 0.4 m for the 150 mm board, about 1.4 m for the 500 mm board).

### 8.2 RoboCap camera-IMU calibration

One calibration = one capture + one solve. During capture the device opens all 6 camera previews and the left/right IMUs, and detects calibration board corners on the raw frames in real time. Solving is done in three groups: `front_eye` (left_front, right_front, left_eye, right_eye solved jointly), `left` (left side camera + left IMU), and `right` (right side camera + right IMU).

**Typical flow**

1. Confirm that no recording is in progress and USB is not connected to a computer, and close all previews (`POST /api/v1/preview/close_all`).
2. (Optional) Select the calibration board with `POST /api/v1/calib/board`.
3. `POST /api/v1/calib/capture/start`.
4. Poll `GET /api/v1/calib/capture/status` 2 times per second (this also serves as keep-alive). During capture the 6 cameras stream at raw resolution to `ch0`–`ch5`, viewable over WebRTC / RTSP (Section 10).
5. Move the calibration board as prompted by `cameras[].hints` / `cameras[].cue`: let each camera see the board across the whole frame (especially the edges) and at different tilt angles. For the left/right side camera stage, **rotate the device itself** (about ±30° per axis, peak angular velocity 1–1.5 rad/s); moving only the board cannot calibrate the IMU.
6. `ready` becomes `true`: when auto-solve is on (default), the device stops capture automatically and starts solving; when it is off, call `POST /api/v1/calib/capture/stop` and then `POST /api/v1/calib/capture/solve`.
7. Poll status until `solve.state` is `2` (done) or `3` (failed), or check progress with `GET /api/v1/progress?task=calib_capture`.
8. Read the result with `GET /api/v1/calib/result/latest` and check `acceptance.verdict`.
9. Release this session with `POST /api/v1/calib/capture/reset` (the next `start` also releases it automatically).

A successfully solved result automatically becomes a **calibration record** (see 8.7); every subsequent recording carries it, and the geometry self-check uses it as its reference. A failed solve produces no record.

**Acceptance (`acceptance`)**: the result is `pass` when the reprojection error RMS of all 6 cameras is < 1 px, and the eye stereo baseline deviates from its design value of 106.3 mm and the front stereo baseline from its design value of 86.8 mm by no more than ±5 %; otherwise it is `fail`, and `failures[]` lists each reason.

#### POST /api/v1/calib/capture/start

Since: firmware 1.4.2

Starts capture. No request body. The device opens the 6 previews and the IMUs, and verifies that the exposure phases of the 6 cameras are aligned (≤ 1 ms; re-triggered automatically if not) before it starts collecting data. This takes a few seconds.

Success: `{"ok":true,"data":{}}`. Success is also returned when capture is already in progress.

Error `code`:

| code | Description |
|-|-|
| `recording` | Recording in progress |
| `usb_export` | Storage is connected to a computer as a USB drive |
| `preview_active` | A camera preview is open |
| `selfcheck_running` | Manual geometry self-check in progress |
| `imu_calibrating` | IMU intrinsic calibration in progress |
| `wrist_calibrating` | Wrist camera calibration in progress |
| `solving` | The previous solve is still in progress |
| `unsupported_transform` | The device camera configuration contains mirroring / flipping / 90° rotation, which calibration does not support |
| `trigger_sync_failed` | After re-triggering, the exposure phases of the 6 cameras are still not aligned; `message` gives the difference in milliseconds |
| `session_start_failed` | The calibration session cannot start (cameras or calibration board not configured) |
| `not_ready` | The device is not yet internally ready (just booted) |
| `preview_unavailable`, etc. | Preview error codes when the preview fails to start |

#### POST /api/v1/calib/capture/stop

Since: firmware 1.4.2

Stops capture, closes the previews and IMUs, and **keeps the captured data** for solving. No request body. Success: `{"ok":true,"data":{}}` (also success when capture is not in progress).

#### POST /api/v1/calib/capture/solve

Since: firmware 1.4.2

Starts solving in the background and returns immediately; progress and results are in the `solve` field of status. Solving uses all CPU cores.

Request body (optional): `{"force":true}` skips the readiness check and forces a solve (with insufficient data, the result is less accurate or the solve fails).

Success: `{"ok":true,"data":{}}`.

Error `code`:

| code | Description |
|-|-|
| `no_session` | No captured data |
| `capturing` | Still capturing; call `stop` first |
| `already_solved` | This capture has already been solved; `start` again |
| `not_ready` | The data does not meet the readiness requirements (and `force` was not given) |
| `recording` / `selfcheck_running` / `preview_active` | Recording / manual self-check / camera preview in progress |
| `solve_busy` | A solve is already in progress |

#### POST /api/v1/calib/capture/reset

Since: firmware 1.4.2

Discards the current session (unsolved data is discarded with it). No request body. Success: `{"ok":true,"data":{}}`. Errors: `capturing` (`stop` first), `solving` (solve in progress).

#### GET /api/v1/calib/capture/status

Since: firmware 1.4.2

**Raw JSON**. Polling this endpoint serves as the capture keep-alive.

When there is no session:

```json
{"state":"idle","auto_solve":true,"blocked_by":"preview","cameras":[],"pairs":[],"groups":[],
 "board":{"preset":"500","tag_rows":6,"tag_cols":6,"tag_size_m":0.055,"tag_spacing":0.3,
          "pattern_width_m":0.4125,"pattern_height_m":0.4125}}
```

`blocked_by` (present only when capture cannot start): `usb_export` / `imu_intrinsic` / `preview`. `auto_stopped:true` means the previous capture was stopped automatically because nobody polled for 60 seconds.

Main fields when there is a session:

| Field | Description |
|-|-|
| `state` | `capturing` (capture in progress) / `solving` / `done` / `failed`; `idle` when capture has stopped but has not been solved (the data is still there, `cameras` is non-empty, and `stage` in progress is `collected`) |
| `ready` | Whether all readiness requirements are met (auto-solve is triggered by this) |
| `board` | The calibration board used for this capture |
| `auto_solve` / `auto_solve_error` | Auto-solve switch; the reason the previous auto-solve could not start |
| `trigger_sync` | `phase_spread_ms`: maximum exposure phase difference among the 6 cameras at start (milliseconds); `out_of_phase_frames`: number of frames discarded because they were not on the same trigger edge |
| `sync_max_ms` | Maximum time offset between camera pairs, in milliseconds |
| `targets` | Thresholds for the readiness requirements: `frames` (accepted frames per camera, 40), `coverage` (12×8 grid coverage, 0.75), `tilt_min_frames`, `theta_min_corners`, `pair_target` (co-visible frames, 30), `imu_samples`, etc. |
| `cameras[]` | Per camera: `name`, `seen` / `dropped` / `detected` / `accepted` (frame counts), `coverage`, `ready`, `model` (whether the initial intrinsics have been solved), `hints` (comma-separated hints: `SLOW_DOWN` slow down / `LIGHTING` insufficient light / `TILT_MORE` increase tilt / `EDGE_LEFT`, `EDGE_RIGHT`, `EDGE_TOP`, `EDGE_BOTTOM` cover that edge / `PERIPHERY` cover the periphery / `MORE_FRAMES` keep capturing; `-` means none), `missing[]` (unmet conditions: `model`, `frames`, `coverage`, `tilt`, `tilt_dir`, `theta`), `cue` (current operating prompt, with `text_zh` / `text_en`), `cells` (frame count per cell of the 6×4 operating grid), `corners` (pixel coordinates of the most recently detected corners, alternating x, y) |
| `pairs[]` | Co-visibility progress of camera pairs within a group: `a`, `b`, `count`, `target`, `ok`, `dt_ms` (median time difference between the two cameras) |
| `imus[]` | Per IMU: `id`, `gyro` / `accel` (sample counts), `travel_deg` (accumulated rotation angle on three axes), `gyro_rms`, `short[]` (items with insufficient excitation), `ok` |
| `groups[]` | Per solve group: `name`, `cameras`, `imu`, `cameras_ok`, `pairs_ok`, `imu_ok`, `ready` |
| `solve` | `state` (0 not started / 1 solving / 2 done / 3 failed), `message`, `seconds`, `progress` (`done` / `total` group counts, `current` current group, `elapsed_s`), `summaries[]` |

#### GET /api/v1/calib/auto_solve

Since: firmware 1.4.3

Auto-solve switches. `data`: `{"robocap":true,"wrist":true}`. Both are on by default and persist across power cycles.

- `robocap`: when the RoboCap capture meets the readiness requirements, the device stops capture automatically and solves (equivalent to calling `stop` and then `solve`, without `force`).
- `wrist`: each wrist is solved automatically on its own as soon as it meets the readiness requirements; when off, all wrists in the same batch must be ready, and then the client calls `solve` for all of them.

#### POST /api/v1/calib/auto_solve

Since: firmware 1.4.3

Request body: one or both items to change, e.g. `{"robocap":false}`, `{"wrist":true}`. On success, returns the same `data` as GET. Error: `bad_request` (neither item given, or not a bool).

#### GET /api/v1/calib/board

Since: firmware 1.4.2

The calibration board used for RoboCap capture. **Raw JSON**:

```json
{"presets":[{"id":"150","sheet_mm":150,"tag_size_m":0.0165,"pattern_width_m":0.12375}, …],
 "current":{"preset":"500","tag_rows":6,"tag_cols":6,"tag_size_m":0.055,"tag_spacing":0.3,
            "pattern_width_m":0.4125,"pattern_height_m":0.4125},
 "target_file":""}
```

`pattern_width_m` / `pattern_height_m` are the outer dimensions of the pattern (meters).

#### POST /api/v1/calib/board

Since: firmware 1.4.2

Sets the calibration board used for the **next** capture; persists across power cycles. Cannot be changed during capture.

Request body:

| Form | Description |
|-|-|
| `{"preset":"150"}` / `"200"` / `"300"` / `"500"` | Preset board |
| `{"preset":"custom","tag_size_m":0.0335,"tag_rows":6,"tag_cols":6,"tag_spacing":0.3}` | Custom AprilGrid; `tag_size_m` 0.005–0.5, `tag_rows` / `tag_cols` 2–12, `tag_spacing` 0.05–1; items not given keep the previous custom values |

Success `data`: the calibration board after the change (same as `current` in GET). Errors: `capturing` (capture in progress), `bad_request` (invalid preset name or value out of range; `message` gives the range).

#### GET /api/v1/calib/result/latest

Since: firmware 1.4.2

The latest calibration record. **Raw JSON**; returns `{}` if the device has never been calibrated.

```json
{"dir":"rcalib_<device_id>_20261116_101500_7","id":7,"stamp":"20261116_101500",
 "path":"/userdata/selfcheck/rcalib_<device_id>_20261116_101500_7",
 "files":["imus_cam_l_extrinsic/imus_cam_l_extrinsic-camchain-imucam.yaml", …],
 "result":{"success":true,"seconds":182.4,"groups":[ … ]},
 "rig":{ … },
 "acceptance":{"verdict":"pass",
   "limits":{"rms_px":1.0,"eye_baseline_mm":106.3,"front_baseline_mm":86.8,"baseline_tolerance":0.05},
   "cameras":[{"name":"left_front","rms_px":0.4123,"pass":true}, …],
   "baselines":{"eye":{"mm":106.1,"design_mm":106.3,"deviation_pct":-0.19,"pass":true},
                "front":{"mm":86.9,"design_mm":86.8,"deviation_pct":0.12,"pass":true}},
   "failures":[]}}
```

| Field | Description |
|-|-|
| `dir` | Record name `rcalib_<device_id>_<YYYYMMDD>_<HHMMSS>_<id>`, used as the `dir` parameter of the download endpoints |
| `id` | Record sequence number; larger is newer |
| `stamp` | The time in the record name (device clock, UTC) |
| `path` | Path of the record on the device |
| `files` | Downloadable yaml files in the record, in the form `<group>/<file>`, corresponding to the `group` and `file` parameters of result/file |
| `result` | Solve summary: `success`, `seconds`, and `groups[]` (per group: `group`, `success`, `cameras[]`: `name`, the 8 intrinsics, `error_px` (reprojection error statistics such as `rms`), `T_ci_c0_colmajor` (4×4 pose relative to the first camera in the group, column-major); side groups also include the camera-IMU extrinsics and time offset) |
| `rig` | Whole-rig view (poses of the 6 cameras relative to the reference IMU, and between IMUs); `null` when absent |
| `acceptance` | Acceptance verdict; criteria above |

#### GET /api/v1/calib/result/list

Since: firmware 1.4.2

All calibration records on the device (newest first, at most 100). **Raw JSON**:

```json
{"sessions":[{"dir":"rcalib_<device_id>_20261116_101500_7","id":7,"stamp":"20261116_101500",
  "success":true,"verdict":"pass","seconds":182.4,
  "groups":[{"group":"front_eye","success":true,"rms_px":0.412}, …]}]}
```

`groups[].rms_px` is the maximum RMS among the cameras in that group.

#### GET /api/v1/calib/result

Since: firmware 1.4.2

Query parameter `dir` (record name). Returns that record, in the same format as `result/latest`. Not found: 404 `{"ok":false,"code":"not_found"}`.

#### GET /api/v1/calib/result/file

Since: firmware 1.4.2

Downloads a single file from a record. Query parameters: `dir` (record name), `group` (subdirectory, e.g. `imus_cam_lr_front_extrinsic`, `imus_intrinsic`), `file` (`.yaml` or `.json` file name). Use the two parts before and after `/` in `files[]` directly as the values.

```bash
curl -OJ "http://192.168.11.1/api/v1/calib/result/file?dir=rcalib_<device_id>_20261116_101500_7&group=imus_cam_lr_front_extrinsic&file=imus_cam_lr_front_extrinsic-camchain-imucam.yaml"
```

#### GET /api/v1/calib/result/archive

Since: firmware 1.4.3

Query parameter `dir`. Packs the entire record (including the `.raw/` raw observation data) into a zip for download (`application/zip`, file name `<dir>.zip`).

#### GET /api/v1/calib/rig

Since: firmware 1.4.2

Whole-rig camera model, used to stitch the 6 views into a panorama. **Raw JSON**:

```json
{"frame":"left_front","cameras":[{"name":"left_front","width":1920,"height":1080,
  "params":[615,615,960,540,0,0,0,0],"R_rig_cam":[1,0,0,0,1,0,0,0,1],"source":"nominal","portrait":false}, …]}
```

| Field | Description |
|-|-|
| `frame` | Reference frame: the left_front camera frame (X right, Y down, Z forward) |
| `params` | KB4 intrinsics `fx, fy, cx, cy, k1, k2, k3, k4` |
| `R_rig_cam` | Rotation from camera to reference frame, 3×3 row-major |
| `source` | `local` = from the latest calibration record; `nominal` = nominal values (f 615 px, eye cameras pitched down 50°, side cameras yawed ∓90°) |
| `portrait` | Side cameras are mounted in portrait orientation |

### 8.3 Wrist camera calibration

RoboCap calibrates the camera intrinsics (KB4 / Kalibr `pinhole-equi` model) and camera-IMU extrinsics of bound wrists, up to 4 at once, with one "job" per wrist. During capture the wrist streams video and IMU data to RoboCap (without recording); a solved result that passes acceptance is **automatically sent to the wrist for storage**. The wrist reports its stored calibration each time it binds, and from then on that wrist's directory in every recording session carries this calibration.

**Start conditions** (per wrist): bound and online, `time_sync_status` is `track`, not recording or streaming, the wrist has reported its camera configuration, no more than 4 jobs running at once, and no wrist currently solving.

**Job states**: `capturing` (capture in progress) → `collected` (stopped, data kept) → `solving` → (pass) `applying` (being sent to the wrist) → `applied` (stored by the wrist) / `apply_failed` (send failed); or `failed` (solve failed, or the result did not pass acceptance and was not sent).

**Acceptance**: `pass` when the reprojection error RMS is < 1 px and the camera-IMU extrinsics have been solved.

**Typical flow**

1. The wrist is bound, online, and `time_sync_status=track`; RoboCap is not recording and all previews are closed.
2. (Optional) Select the calibration board with `POST /api/v1/calib/wrist/board`.
3. `POST /api/v1/calib/wrist/start` with body `{"device_ids":["<wrist_id>", …]}`; check `data.results` to confirm whether each wrist started.
4. Poll `GET /api/v1/calib/wrist/status` 2 times per second (keep-alive). Once `jobs.<id>.preview.ready=true`, view the wrist's live image over WebRTC: `POST http://<ip>:8889/wcal_<wrist_id>/whep` (H.264, 15 fps; 960×540 when capturing a single wrist, lower resolution when capturing several wrists at once).
5. Move the calibration board in front of the wrist camera while rotating the wrist, until `jobs.<id>.session.ready=true`. When auto-solve is on (default), the device stops and solves automatically; when it is off, wait until the whole batch is ready and then call `POST /api/v1/calib/wrist/solve`.
6. A result that passes acceptance is sent to the wrist automatically and the job becomes `applied`; `wrists.<id>.record` is the wrist's current calibration record name.
7. When a job is `apply_failed`, call `POST /api/v1/calib/wrist/apply` once the wrist is online to resend.
8. Clear completed jobs with `POST /api/v1/calib/wrist/reset`.

Related events: `WRIST_CALIB_START`, `WRIST_CALIB_STOP`, `WRIST_CALIB_SOLVED`, `WRIST_CALIB_FAILED`, `WRIST_CALIB_APPLIED`, `WRIST_CALIB_REFUSED`.

**Batch endpoint responses**: `start` / `stop` / `solve` / `reset` / `apply` process each wrist individually, and `data.results` gives the result for each:

```json
{"ok":true,"data":{"results":{"0123456789abcdef":{"ok":true,"code":"","message":"capturing"},
                              "fedcba9876543210":{"ok":false,"code":"wrist_not_synced","message":"no time sync yet (boot)"}}}}
```

`ok=true` when at least one wrist succeeds; when all fail, `ok=false` and `code` / `message` are taken from the first wrist's error (`message` is prefixed with the wrist ID), and `data.results` still includes the result for each wrist.

#### POST /api/v1/calib/wrist/start

Since: firmware 1.4.3

Request body: `{"device_ids":["<wrist_id>", …]}` (required; a single `{"device_id":"<wrist_id>"}` is also accepted).

Per-wrist error `code`:

| code | Description |
|-|-|
| `recording` / `calibrating` / `imu_calibrating` / `selfcheck_running` | Recording / RoboCap camera calibration / IMU intrinsic calibration / manual geometry self-check in progress |
| `preview_active` / `wrist_preview_active` | Onboard / wrist camera preview is open |
| `wrist_offline` | The wrist is not bound or not online |
| `wrist_not_synced` | The wrist's time sync is not `track` |
| `wrist_busy` | The wrist is streaming (recording) |
| `busy` | This wrist's job is capturing / solving / sending |
| `solving` | A wrist is solving; wait for the solve to finish |
| `full` | 4 wrists are already being calibrated |
| `wrist_no_report` | The wrist has not yet reported its camera configuration; the device has re-requested it, retry in a few seconds |
| `listen_failed` / `storage` / `not_ready` | Device internal error (cannot listen on the calibration data port / cannot create the working directory / not internally ready) |
| `bad_request` | No valid wrist ID given |

Problems found only after the start are recorded in the job's `error` field: `geometry_mismatch` (the wrist's stream resolution differs from the reported one), `decoder` (no matching hardware decoder), `session_start_failed`.

#### POST /api/v1/calib/wrist/stop

Since: firmware 1.4.3

Ends capture; data is kept. Request body `{"device_ids":[…]}`; without `device_ids`, all captures are ended. Wrists that are not capturing return `not_capturing`; when there is no job to stop, `ok=true` is returned.

#### POST /api/v1/calib/wrist/solve

Since: firmware 1.4.3

Solves. Request body `{"device_ids":[…]}`; without it, all `capturing` / `collected` jobs are solved. Jobs that are still capturing and already ready are stopped automatically and then solved. Optional `"force":true` skips the readiness check.

Per-wrist error `code`: `not_ready` (not ready), `no_data` (no data to solve), `solve_failed` (the solve cannot start), `others_not_ready` (auto-solve is off and other wrists in the same batch are not ready).

#### POST /api/v1/calib/wrist/apply

Since: firmware 1.4.3

Resends a wrist's accepted result to it (used after `apply_failed`). Request body: `{"device_id":"<wrist_id>"}`.

Per-wrist error `code`: `wrist_offline`, `no_result` (no result to send), `verdict_fail` (the result did not pass acceptance), `mqtt` (the command cannot be sent).

#### POST /api/v1/calib/wrist/reset

Since: firmware 1.4.3

Deletes jobs (jobs that are capturing are stopped first; data that has not become a record is discarded with them). Request body `{"device_ids":[…]}`; without it, all jobs are deleted. Jobs that are solving or sending return `busy`.

#### GET /api/v1/calib/wrist/status

Since: firmware 1.4.3

**Raw JSON**. Polling this endpoint serves as the capture keep-alive.

```json
{"max_jobs":4,"board":{ … },"blocked_by":"","capturing":1,
 "batch":{"wrists":["0123456789abcdef"],"not_ready":["0123456789abcdef"],"solvable":[],
          "solve_allowed":false,"per_wrist":true,"solving":false,"auto_solve":true,"auto_solve_error":""},
 "jobs":{"0123456789abcdef":{"state":"capturing","geometry":{"width":1920,"height":1080,"rotate":180},
   "board":{ … },"input":{"video_units":1520,"frames_fed":1498,"decode_errors":0,"gyro":10230,"accel":10230,"streams":{ … }},
   "preview":{"path":"wcal_0123456789abcdef","webrtc_port":8889,"ready":true,"frames":700,"width":960,"height":540,"kbps":500,"fps":15},
   "session":{ … },"apply":{"req_id":"","record":"","tries":0},
   "progress":{"stage":"collecting","collect":{"elapsed_s":42.0,"percent":61},"solve":{"elapsed_s":0.0,"percent":0}}}},
 "wrists":{"0123456789abcdef":{"status":"ok","record":"rcalib_0123456789abcdef_20261110_101500_4","seq":4,
   "calib_id":"…","sync":"synced","sync_ms":0,"received_ms":0,"quality":{ … }}}}
```

| Field | Description |
|-|-|
| `blocked_by` | Reason wrist calibration cannot start right now (values are the same as the first two rows of start error codes); an empty string means it can start |
| `batch` | The current batch of jobs: `not_ready` (not ready), `solvable` (can be solved now), `solve_allowed`, `per_wrist` (= auto-solve on, solved per wrist), `auto_solve_error` (the reason the previous auto-solve could not start) |
| `jobs.<id>.state` | Job state, see above; `error` / `message` give the error reason; `auto_stopped:true` means it was stopped automatically because nobody polled for 60 seconds |
| `jobs.<id>.preview` | Live image: once `ready` is true, pull `path` over WebRTC |
| `jobs.<id>.session` | Capture progress, same format as the session part of RoboCap capture status (single camera `wrist`, single IMU) |
| `jobs.<id>.calibration` / `verdict` / `verdict_reason` | Solve result (see record) and acceptance verdict |
| `jobs.<id>.apply` | Send status: `record` (record name after the wrist stores it), `tries` |
| `wrists.<id>` | Calibration reported by the wrist: `status` (`ok` valid / `stale` stored but the camera configuration has changed / `none` none / `invalid` unreadable), `record`, `calib_id`, `sync` (state of the RoboCap copy: `synced` / `updated` / `none` / `invalid`), `quality` |

#### GET /api/v1/calib/wrist/board

Since: firmware 1.4.3

The calibration board used for wrist calibration (set separately from the RoboCap capture board). **Raw JSON**, same format as GET /api/v1/calib/board (without `target_file`).

#### POST /api/v1/calib/wrist/board

Since: firmware 1.4.3

Request body: `{"preset":"150"|"200"|"300"|"500"}` or `{"preset":"custom","tag_size_m":0.055[,"tag_rows","tag_cols","tag_spacing"]}`, with the same ranges as RoboCap. Success `data` is the same as GET. Errors: `capturing` (a wrist is capturing), `bad_request`.

#### GET /api/v1/calib/wrist/current

Since: firmware 1.4.3

The calibration most recently reported by each wrist. Query parameter `device_id` (optional; all are returned when omitted). **Raw JSON**:

```json
{"wrists":[{"device_id":"0123456789abcdef","received_at_ms":1794000000000,
  "report":{"status":"ok","reason":"","calib_id":"…","record":"rcalib_0123456789abcdef_20261110_101500_4","seq":4,
            "geometry":{"width":1920,"height":1080,"rotate":180,"mirror":false,"flip":false},
            "calibration":{ … }}}]}
```

#### GET /api/v1/calib/wrist/records

Since: firmware 1.4.3

Queries the wrist for all calibration records it stores (waits up to 3 seconds). Query parameter `device_id`.

`data`: `{"records":[{"name":"rcalib_<id>_20261110_101500_4","seq":4,"calib_id":"…","created_at_ms":1794000000000,"rms_px":0.56,"verdict":"pass","has_yaml":true}]}` (newest first; the wrist keeps the latest 10, and the one with the highest sequence number is the active record).

Errors: `wrist_offline`, `timeout` (the wrist did not respond).

#### GET /api/v1/calib/wrist/record

Since: firmware 1.4.3

Reads one record from the wrist. Query parameters: `device_id`, `name` (record name), `file` (optional: `calibration.json` / `camchain-imucam.yaml` / `imu.yaml`).

Without `file`, `data` is `{"name":"…","ok":true,"error":"","calibration":{…}}`, where `calibration` is the calibration object:

| Field | Description |
|-|-|
| `calib_id` / `device_id` / `host_id` / `created_at_ms` | Calibration ID, wrist ID, ID of the RoboCap that performed the calibration, creation time |
| `camera` | `model` (`pinhole-equi`), `width` / `height`, `rotate` / `mirror` / `flip` (the wrist's encoding configuration at calibration time; the intrinsics correspond to the encoded image, i.e. the image in the recorded files), `intrinsics` (`fx, fy, cx, cy`), `distortion` (`k1..k4`) |
| `imu` | `model`, `gyro_scale` (rad/s per LSB), `acc_scale` (m/s² per LSB) |
| `T_cam_imu` | 16 numbers, row-major, IMU coordinates → camera coordinates: `p_cam = T_cam_imu · p_imu` |
| `timeshift_cam_imu_s` | Time offset: `t_imu = t_cam + timeshift_cam_imu_s` |
| `quality` | `rms_px`, `frames`, `rate_correlation`, `gyro_rms`, `acc_rms`, `verdict` |
| `target` | The calibration board used |
| `kalibr` | Kalibr-format text: `camchain_imucam`, `imu` |

With `file`, the file is downloaded directly (`calibration.json` is the object without `kalibr`).

Errors: `bad_request` (invalid record name), `wrist_offline`, `timeout`, `not_found` (the wrist does not have this record).

#### GET /api/v1/calib/wrist/file

Since: firmware 1.4.3

Downloads the copy of the wrist's **current** calibration stored on RoboCap (i.e. the one carried by recording sessions); available even when the wrist is offline. Query parameters: `device_id`, `file` (`calibration.json` / `camchain-imucam.yaml` / `imu.yaml`).

### 8.4 IMU intrinsic calibration

Measures the IMU noise model: the noise density and bias random walk of the gyroscope and accelerometer (Kalibr `imu.yaml` format). A run is fixed at **5 minutes of warm-up + 70 minutes of capture**, during which the device must **remain stationary** on a stable flat surface. The RoboCap left/right IMUs and the IMUs of the selected wrists are measured in the same run, and each is judged pass/fail independently.

Method: the IMU is sampled at 200 Hz, averaged in 50 ms bins, the warm-up segment is discarded, an Allan variance fit (IEEE 952) is performed per axis, and the three axes are averaged and multiplied by an inflation factor of 14.142.

**Pass conditions**: sample rate within 200 Hz ±10 %; no more than 1 % of bins without samples; the fit succeeds on every axis; the Allan curve reaches 300 s, and the random walk is measured in this run. An IMU fails if it has no data for 3 seconds; a wrist fails if it has no data for 30 seconds (without affecting the other devices).

**Where results go**: the RoboCap result becomes an IMU intrinsic record, and the latest passing record is used for subsequent RoboCap camera-IMU solves; a passing wrist result is automatically sent to the wrist for storage (events `WRIST_IMU_INTRINSIC_APPLIED` / `WRIST_IMU_INTRINSIC_REFUSED`) and is then used for that wrist's camera calibration. A cancelled run leaves no result; a failed run is also a record (its `report.json` states the reason).

**Typical flow**

1. The device is stationary and not recording, the previews and the IMU live stream are closed, and no other calibration / self-check is in progress.
2. `POST /api/v1/calib/imu_intrinsic/start` with body `{"robocap":true,"wrists":["<wrist_id>"]}`; check `data.results` to confirm whether each device started.
3. Poll `GET /api/v1/calib/imu_intrinsic/status` (or `GET /api/v1/progress?task=imu_intrinsic`); after about 75 minutes `state` becomes `done` / `failed`.
4. View RoboCap results with `GET /api/v1/calib/imu_intrinsic/list`; view wrist results in `wrist_results` of `status`.

#### POST /api/v1/calib/imu_intrinsic/start

Since: firmware 1.4.3

Request body (all optional):

| Field | Type | Description |
|-|-|-|
| `robocap` | bool | Whether to measure the RoboCap IMUs; default `true` |
| `wrists` | string[] | Wrist IDs to measure together; default none |
| `warmup_s` | number | Warm-up duration, 60–1800 seconds, default 300 (this run only) |
| `data_s` | number | Capture duration, 3000–14400 seconds, default 4200 (this run only) |

Success `data`: `{"results":{"robocap":{"ok":true,"code":"","message":""},"<wrist_id>":{"ok":false,"code":"wrist_not_synced","message":"…"}}}`. The call succeeds if at least one device starts; when a run is already in progress, success is returned directly.

Error `code`:

| code | Description |
|-|-|
| `bad_request` | Duration out of range, or `robocap=false` with no wrist selected |
| `recording` | Recording in progress |
| `calibrating` | RoboCap or wrist camera calibration in progress |
| `selfcheck_running` | Manual geometry self-check in progress |
| `imu_stream` | The IMU live stream is open (close it with `POST /api/v1/imu/stream`) |
| `preview_active` / `wrist_preview_active` | Onboard / wrist camera preview is open |
| `no_imu` | The device configuration has no left/right IMUs |
| `no_participant` | `robocap=false` and none of the selected wrists can start |
| `not_ready` | The device is not yet internally ready |

Per-wrist errors (in `data.results`): `wrist_offline`, `wrist_not_synced` (must be `track`), `wrist_busy` (streaming), `busy` (the wrist is in camera calibration), `bad_request`, `listen_failed`.

#### POST /api/v1/calib/imu_intrinsic/stop

Since: firmware 1.4.3

Cancels the run without saving any result. No request body. Success: `{"ok":true,"data":{}}` (also success when no run is in progress).

#### GET /api/v1/calib/imu_intrinsic/status

Since: firmware 1.4.3

**Raw JSON**.

| Field | Description |
|-|-|
| `state` | `idle` / `warming_up` / `collecting` / `computing` / `done` / `failed` / `cancelled` |
| `message` | Failure reason |
| `record` | RoboCap record name written by the last run |
| `can_start` / `blocked_by` | Whether a run can start now; the reason when it cannot: `running` / `recording` / `calibration` / `selfcheck` / `imu_stream` / `preview_active` / `wrist_preview_active` |
| `planned_s` | Planned duration of a run (seconds, default 4500) |
| `total_s` / `warmup_s` / `data_s` / `elapsed_s` / `phase_elapsed_s` | Durations of this run and the time elapsed (present while running) |
| `robocap` / `robocap_state` / `robocap_message` | Whether RoboCap participates; `running` / `failed` and the reason |
| `imus[]` | RoboCap IMUs: `name` (`imu_right_1`, `imu_left_2`), `gyro_samples`, `acc_samples`, `gyro_step_rad_s` / `acc_step_m_s2` (amount of motion in the last second, used to confirm the device is stationary) |
| `wrists.<id>` | Participating wrists: `state`, `message`, sample counts, amount of motion |
| `last_parts[]` | Result of each participant in the last run: `kind`, `device_id`, `state`, `message`, `record` |
| `paired_wrists[]` | Bound wrists that can participate: `device_id`, `position`, `online`, `time_sync`, `recording` |
| `wrist_results.<id>` | IMU intrinsics of each wrist: `report` (the current record reported by the wrist and the RoboCap copy state `sync`), `values` (`noise_density`, `random_walk` of `gyro` / `acc`, and `quality`), `last_run` (`verdict`, `reason`), `apply` (`state`, `error`, `tries`, `pending`: whether a result is awaiting wrist confirmation) |

#### GET /api/v1/calib/imu_intrinsic/list

Since: firmware 1.4.3

All RoboCap IMU intrinsic records (newest first). **Raw JSON array**:

```json
[{"name":"imus_intrinsic_<device_id>_20261116_090000_3","id":3,"stamp":"20261116_090000",
  "verdict":"pass","reason":"","collected_s":4200,"warnings":0,
  "imus":[{"name":"imu_right_1",
           "gyro":{"noise_density":0.0021,"random_walk":3.0e-5,"random_walk_source":"fitted"},
           "acc":{"noise_density":0.019,"random_walk":4.0e-4,"random_walk_source":"fitted"}}]}]
```

Units: gyroscope noise density rad/s/√Hz, random walk rad/s²/√Hz; accelerometer noise density m/s²/√Hz, random walk m/s³/√Hz. `random_walk_source`: `fitted` (measured in this run) / `previous` (the value last measured on this device) / `default` (factory default value).

#### GET /api/v1/calib/imu_intrinsic/file

Since: firmware 1.4.3

Downloads a file from a record. Query parameters: `name` (record name), `file` (optional, default `report.json`; or `imu_right_1.yaml`, `imu_left_2.yaml`, only passing records have yaml), `download` (optional; when present, the file is downloaded as an attachment).

`report.json` contents: `verdict`, `reason`, `warnings`, `planned_s`, `warmup_s`, `collected_s`, and for each sensor of each IMU the sample count, sample rate, empty bin count, `noise_density`, `random_walk`, `random_walk_source`, raw fit values and the Allan deviation curve.

#### POST /api/v1/calib/imu_intrinsic/wrist_apply

Since: firmware 1.4.3

Resends a wrist's passing IMU intrinsic result to it. Request body: `{"device_id":"<wrist_id>"}`. Success: `{"ok":true,"data":{}}`. Errors: `wrist_offline`, `no_result` (no result waiting to be sent), `mqtt`.

#### GET /api/v1/calib/imu_intrinsic/wrist_records

Since: firmware 1.4.3

Queries the wrist for the IMU intrinsic records it stores (waits up to 3 seconds). Query parameter `device_id`.

`data`: `{"records":[{"name":"imus_intrinsic_<id>_…","seq":2,"calib_id":"…","created_at_ms":…,"verdict":"pass","gyro_noise_density":…,"gyro_random_walk":…,"acc_noise_density":…,"acc_random_walk":…}]}` (newest first). Errors: `wrist_offline`, `timeout`.

#### GET /api/v1/calib/imu_intrinsic/wrist_record

Since: firmware 1.4.3

Reads one IMU intrinsic record from the wrist. Query parameters: `device_id`, `name`, `file` (optional: `imu_intrinsic.json` / `imu_wrist.yaml`; when present, the file is downloaded directly).

Without `file`, `data` is `{"name":"…","ok":true,"error":"","imu_intrinsic":{…}}`; `imu_intrinsic` contains `calib_id`, `imu` (`rate_hz`, etc.), `gyro` / `acc` (`noise_density`, `random_walk`, `random_walk_source`), `quality`, `kalibr.imu`.

Errors: `bad_request`, `wrist_offline`, `timeout`, `not_found`, `read_failed`, `bad_json`.

#### GET /api/v1/calib/imu_intrinsic/wrist_file

Since: firmware 1.4.3

Downloads the copy of the wrist's current IMU intrinsics stored on RoboCap. Query parameters: `device_id`, `file` (`imu_intrinsic.json` / `imu_wrist.yaml` / `report.json` (full run report, including the Allan curve)), `download` (optional).

### 8.5 Geometry self-check (Sampson)

Uses ordinary scene images to check that the relative geometry of the front stereo pair (left_front / right_front) and the eye stereo pair (left_eye / right_eye) still matches the device's latest calibration record. The metric is the **Sampson epipolar error** (pixels). No calibration board is needed, and no calibration is modified. The self-check cannot run if the device has never completed RoboCap camera-IMU calibration.

Two ways to run it:

- **Recording self-check**: runs automatically in the background during every recording; the report is written to that recording session directory (`sampson_<device_id>_<session>.json`).
- **Manual self-check**: call `POST /api/v1/selfcheck/manual/start` while the device is idle; it ends after collecting 10 image pairs per stereo pair (or when stop is called, or after 120 seconds), typically in about 30 seconds.

**Verdict** (based on the median p50; p95 is displayed only and not used for the verdict):

| Verdict | Condition |
|-|-|
| `pass` | p50 ≤ threshold (default 1.0 px) |
| `warn` | Above the threshold, but after a small-angle rotation correction the p50 of the held-out samples is ≤ the threshold: the extrinsics have drifted, and recalibration eliminates it |
| `fail` | Above the threshold and the rotation correction does not help, or the error decreases when left and right are swapped (wiring / naming reversed), or the required rotation is > 4° |
| `skip` | Too few matched points (front < 500, eye < 300), for example when the lenses face a white wall |

The overall verdict is the worse of the two stereo pairs.

#### GET /api/v1/selfcheck

Since: firmware 1.4.1 or earlier

Self-check overview. `data`:

| Field | Description |
|-|-|
| `live` | Live state of the current run (recording self-check or manual self-check): `armed`, `matching`, `session`, `pairs_formed` (pairs collected for `front` / `eye`), `pairs_wanted`, `complete`, `elapsed_s`, `window_remaining_s`, `rejected` (`picture_moving` the image is moving / `after_window` / `geometry_mismatch` / `out_of_phase`), `frames_dropped` |
| `limits` | Verdict thresholds: `front_p50_px`, `eye_p50_px` (default 1.0), `front_p95_px`, `eye_p95_px` (default 2.0), `p95_gates` (fixed `false`; p95 is not used for the verdict) |
| `manual` | Manual self-check: `state` (`idle` / `running` / `finishing` / `done` / `failed`), `session`, `elapsed_s`, `max_seconds` (120), `report_file`, `message`, `can_start`, `blocked_by` (`recording` / `usb_export` / `calibration` / `imu_intrinsic` / `preview`) |
| `report_count` | Number of manual self-check reports |
| `latest` | The latest manual self-check report (full JSON, with a `file` field); `null` when there is none |

A report has two parts: `report` (verdict and data: `verdict`, and per stereo pair `n_matches`, `delivered{p50,p95,mean,max}`, `limit_p50_px`, `p50_if_sides_swapped`, `rotation_delta_deg`, `verdict`, `cause`) and `selfcheck` (the collection process: the calibration record used `calibration_dir`, frame count statistics, rejection reasons, the capture time of each image pair, etc.).

#### POST /api/v1/selfcheck/manual/start

Since: firmware 1.4.2

Starts a manual self-check. No request body. The device opens the four stereo camera previews, verifies the exposure phase, and then starts collecting. Success: `{"ok":true,"data":{}}`; success is also returned when a self-check is already running.

Error `code`:

| code | Description |
|-|-|
| `recording` | Recording in progress (the self-check runs automatically during recording) |
| `usb_export` | Storage is connected to a computer as a USB drive |
| `calibrating` | RoboCap camera-IMU calibration in progress |
| `imu_calibrating` | IMU intrinsic calibration in progress |
| `preview_active` | A camera preview is open |
| `busy` | A self-check is already in progress |
| `arm_failed` | Cannot start; `message` gives the reason (for example, the device has no calibration record yet) |
| `no_stereo_cameras` | The device configuration lacks the four stereo cameras |
| `trigger_sync_failed` | Camera exposure phases are not aligned |
| `not_ready` / `preview_unavailable`, etc. | The device is not internally ready / the preview failed to start |

#### POST /api/v1/selfcheck/manual/stop

Since: firmware 1.4.2

Ends collection early and produces a report from the images collected so far. No request body. Success: `{"ok":true,"data":{}}`.

#### GET /api/v1/selfcheck/list

Since: firmware 1.4.1 or earlier

List of manual self-check reports (newest first; the device keeps the latest 10). `data` is an array:

```json
[{"file":"sampson_<device_id>_20261116_103000_5.json","id":5,"stamp":"20261116_103000","mtime":1794000000,
  "session":"…","generated_at":"…",
  "blocks":{"front":{"verdict":"pass","p50":0.41,"p95":1.12},"eye":{"verdict":"pass","p50":0.52,"p95":1.30}}}]
```

#### GET /api/v1/selfcheck/raw

Since: firmware 1.4.1 or earlier

Downloads the full JSON of a manual self-check report. Query parameters: `file` (a file name returned by `list`), `download` (optional; when present, the file is downloaded as an attachment). Not found: `404 not_found`.

#### POST /api/v1/selfcheck/limits

Since: firmware 1.4.1 or earlier

Changes the verdict thresholds; persists across power cycles. The request body gives the items to change: `{"front_p50_px":1.0,"eye_p50_px":1.2,"front_p95_px":2.0,"eye_p95_px":2.0}`; each must be a number in (0, 50]. Success `data` is the same as `limits` in GET. Error: `bad_request` (not JSON or value out of range).

### 8.6 Progress and factory status

#### GET /api/v1/progress

Since: firmware 1.4.3

Capture and solve progress of each calibration task; read-only. Query parameter `task` (optional): `selfcheck` / `imu_intrinsic` / `calib_capture` / `wrist_calib`; all four are returned when omitted. **Raw JSON**; returns 400 `bad_request` when the `task` value is invalid.

```json
{"selfcheck":{"stage":"idle","collect":{"elapsed_s":0.0,"percent":0},"solve":{"elapsed_s":0.0,"percent":0}},
 "imu_intrinsic":{"stage":"collecting","collect":{"elapsed_s":610.2,"percent":13},"solve":{"elapsed_s":0.0,"percent":0}},
 "calib_capture":{"stage":"solving","collect":{"elapsed_s":245.0,"percent":100},"solve":{"elapsed_s":40.1,"percent":33},
                  "current_group":"left","groups_done":1,"groups_total":3},
 "wrist_calib":{"stage":"collecting", … ,"jobs":{"0123456789abcdef":{ … }}}}
```

| Field | Description |
|-|-|
| `stage` | `idle` (not run since boot) / `collecting` / `collected` (capture stopped, not solved; `calib_capture` and `wrist_calib` only) / `solving` / `done` / `failed` / `cancelled` |
| `elapsed_s` | Time elapsed in this stage; when the stage ends the timer stops and the value is kept until the next run |
| `percent` | 0–100. For `calib_capture`, capture is the fraction of readiness requirements met (at most 99 until all are met), and solving advances by 3 groups (33 % per group); for `imu_intrinsic`, capture is computed by time (including warm-up); for `selfcheck`, capture is the fraction of image pairs collected |
| `current_group` / `groups_done` / `groups_total` | `calib_capture` only: the group being solved |
| `jobs` | `wrist_calib` only: progress of each wrist; the top level reflects the wrist that is furthest along |

#### GET /api/v1/calib/factory_status

Since: firmware 1.4.3

The result of the **most recent attempt** at each calibration of RoboCap and its bound wrists (including failed attempts). Kept across reboots and re-pairing; used on the production line to determine whether a device is fully calibrated.

`data`:

```json
{"device_id":"<RoboCap ID>","overall":"pass",
 "robocap":{"overall":"pass",
   "imu_intrinsic":{"result":"pass","reason":"","record":"imus_intrinsic_…","stamp":"20261116_090000"},
   "camera_imu":{"result":"pass","reason":"","record":"rcalib_…","at_ms":1794000000000},
   "sampson":{"result":"pass","reason":"","record":"sampson_….json","stamp":"…","limit_p50_px":1.0,"front_p50_px":0.41,"eye_p50_px":0.52}},
 "wrists":[{"device_id":"0123456789abcdef","position":"left","online":true,"overall":"pass",
   "imu_intrinsic":{"result":"pass","reason":"","calib_id":"…","record":"…","stored":true,"at_ms":…,"sync":"pass","sync_reason":""},
   "camera_imu":{"result":"pass","reason":"","calib_id":"…","record":"…","stored":true,"at_ms":…,"sync":"pass","sync_reason":""}}]}
```

| Item | Condition for `result=pass` |
|-|-|
| `robocap.imu_intrinsic` | The latest IMU intrinsic record passed |
| `robocap.camera_imu` | The most recent solve succeeded and passed acceptance (RMS of all 6 cameras < 1 px, stereo baseline deviation within ±5 %) |
| `robocap.sampson` | In the latest manual self-check report, the p50 of both the front and eye stereo pairs is < 1 px |
| Wrist `camera_imu` / `imu_intrinsic` | The result most recently received by the wrist has been stored and passed |
| Wrist `sync` | RoboCap has no result waiting to be sent, and the RoboCap copy matches the wrist's report (`pending`: awaiting wrist confirmation; `fail`: sending failed repeatedly or the copy is invalid; `none`: the wrist has never reported) |

`result` / `overall` take the values `pass` / `fail` / `none` (never attempted). Device `overall`: `pass` when all items and `sync` of that device pass, `none` when none has ever been attempted, otherwise `fail`; the RoboCap `overall` includes the `sync` of its wrists.

### 8.7 Where calibration data is stored and delivered

Calibration records are stored in an internal device partition and are **not deleted by formatting the storage or by a factory reset**; internally the device keeps the latest 10 of each kind ("latest" is by record sequence number, not by time). All records are also mirrored to the recording storage and can be exported over USB or downloaded via `GET /api/v1/files/device_calib/...`:

```
device_calib/
  robocap_<device_id>/
    rcalib/rcalib_<device_id>_<YYYYMMDD>_<HHMMSS>_<id>/            RoboCap camera-IMU calibration (including .raw/)
    imus_intrinsic/imus_intrinsic_<device_id>_<YYYYMMDD>_<HHMMSS>_<id>/  RoboCap IMU intrinsics
    sampson/sampson_<device_id>_<YYYYMMDD>_<HHMMSS>_<id>.json      Manual geometry self-check report
  robowrist_<wrist_id>/
    rcalib/<record>/               Each camera calibration of this wrist
    imus_intrinsic/<record>/       Each IMU intrinsic record of this wrist
    rcalib_current.json            Camera calibration most recently reported by the wrist
    imus_intrinsic_current.json    IMU intrinsics most recently reported by the wrist
```

A RoboCap camera-IMU calibration record (Kalibr format):

| Path | Contents |
|-|-|
| `imus_cam_lr_front_extrinsic/`, `imus_cam_lr_eye_extrinsic/` | Front stereo pair, eye stereo pair: `<dir_name>-camchain-imucam.yaml` + `<dir_name>-imu.yaml` |
| `imus_cam_l_extrinsic/`, `imus_cam_r_extrinsic/` | Left and right side cameras with their corresponding IMUs: same as above |
| `imus_cam_all_extrinsic/` | Whole-rig extrinsics of the 6 cameras relative to the reference IMU, and poses between IMUs |
| `imus_intrinsic/` | IMU noise parameters used by this solve (`<imu>.yaml`) and their source `source.json` |
| `result.json` / `acceptance.json` | Solve summary / acceptance verdict |
| `.raw/` | Corner observations, raw IMU samples, solve output of each group (can be re-solved on a PC; no images or video are stored) |

**Delivered with recordings**: each time a recording starts, the device copies RoboCap's latest calibration record (without `.raw/`) to `<session>/rcalib/<record>/`; each wrist's directory `<session>/robowrist_<wrist_id>_<position>/rcalib/<record>/` contains that wrist's current `calibration.json`, `camchain-imucam.yaml`, `imu.yaml`, `imu_intrinsic.json`, `imu_wrist.yaml` and `report.json` (the wrist's report status; `status=stale` means this calibration was done under a different camera configuration). When the wrist has no calibration, there is only `rcalib/report.json`.

---

## 9. MQTT interface

### 9.1 Connection

| Item | Value |
|-|-|
| Broker | `<device_ip>:1883` (TCP) or `ws://<device_ip>:8083/mqtt` (WebSocket) |
| Protocol | MQTT 3.1.1 |
| Authentication | Anonymous |
| client_id | Any; ensure each client is unique |

Below, `<id>` is the device ID.

### 9.2 Topic overview

| Direction | Topic | QoS | Description |
|-|-|-|-|
| Device → client | `robocap/<id>/prop/all` | 1 | Full status, once **every 10 seconds** |
| Device → client | `robocap/<id>/event` | 1 | Events (one line of JSON each, same as SSE) |
| Device → client | `robocap/<id>/servicecall-reply/<service>` | 1 | Service call replies |
| Device → client | `robocap/<id>/data/imu/<0\|1>` | 0 | IMU live stream (when enabled) |
| Client → device | `robocap/<id>/servicecall/<service>` | 1 | Service calls |
| Client → device | `robocap/<id>/prop-set/<prop>` | 1 | Set properties (no reply) |
| Bidirectional | `robocap/clients/status/online` / `offline` | 1 | Client online/offline notifications (optional) |

Events are published only on the single topic `robocap/<id>/event` (subscribing to `robocap/<id>/event/#` also receives them).

### 9.3 Topics published by the device

#### robocap//prop/all

The payload contains all fields in Section 6 except some fields of 6.2 "Operating state" (`operational_state`, `guard_reason`, `calibration_task`, `identify_*`, `session_dir`, `recording_format`), flattened at the top level (not wrapped in `payload`):

```json
{"timestamp":1794000000000,"temp":52000,"device_id":"…","hardware_version":"…","software_version":"…",
 "structure_version":"…","sensors_absent":[],"pcb_version":"…","camera":"…","release_date":"…","mac":"…",
 "camera_status":{"chn0":"online",…},"mic_status":"online","imu_status":{"chn0":"online",…},
 "mag_status":"online","baro_status":"online",
 "power":{…},"network":{"ip":"…","ssid":"…","status":2},"storage":{"disk_size":…,"disk_used":…,"total_mins":…,"segment_duration":600},
 "isp":{…},"usbc_connected":false,"is_recording":false,"is_recording_key_on":false,"time":{…},
 "last_abort":null,"slave_whitelist":[…],"slave_runtime":[…],"slave_discovered":[…]}
```

For more real-time recording state, use HTTP `GET /api/v1/recording` (refreshed at about 1 Hz) or events.

#### robocap//event

One line of event JSON per message; see Section 12 for the format.

#### robocap//servicecall-reply/

```json
{"timestamp":1794000000000,"req_id":1794000000001,"errcode":0,"errmsg":"Success","payload":{…}}
```

| Field | Type | Description |
|-|-|-|
| `req_id` | number | Echoes the request's `req_id` (a **number**) |
| `errcode` | int | 0 success; non-zero failure (meanings per service below) |
| `errmsg` | string | Result description |
| `payload` | object | Optional, service-specific data |

#### robocap//data/imu/

```json
{"seq":1024,"channel":1,"imu":"right","rate_hz":200.0,"dropped":0,
 "samples":[[1234567890123,0.0123,9.8012,0.1021,0.00012,-0.00034,0.00056]]}
```

Each item of `samples` is `[t_ns, ax, ay, az, gx, gy, gz]`: acceleration in m/s², angular velocity in rad/s, and `t_ns` is a device-clock timestamp in **ns**. `seq` increments by 1 per packet, and `dropped` is the cumulative number of dropped samples.

### 9.4 servicecall (service calls)

Request format (published to `robocap/<id>/servicecall/<service>`):

```json
{"timestamp":1794000000000,"req_id":1794000000001,"payload":{…}}
```

- `req_id` must be a **non-negative integer**; it is returned unchanged in the reply and is used to match requests with replies.
- When the request body is not valid JSON, the device replies with `errcode=1` (6 for `wrist_preview_switch`), `errmsg="invalid_payload"`, `req_id=0`.
- When the device's internal command queue is busy, it replies with `errcode=1`, `errmsg="device_busy"`; resend later.

#### preview_switch — onboard camera preview switch

`payload`:

| Field | Type | Required | Description |
|-|-|-|-|
| `channels` | bool[6] | Yes | **Target** on/off state of the 6 channels (the index is the `index` in `preview/channels`); `true` on, `false` off |
| `bitrate_kbps` | int | No | Bitrate for streams opened by this call; omitted / 0 = 500 kbps |
| `codec` | string | No | Default `h264` (best browser WebRTC compatibility); `h265` is also accepted |
| `width` / `height` | int | No | Preview encoding resolution, default 960×540 (affects only the preview encoding, not recording) |
| `server_ip` / `server_port` | string / int | No | Stream target, default the device itself `127.0.0.1:8554`. **Clients must not pass these**: if another address is passed, the stream does not appear on the device's RTSP / WebRTC service |

Channels that are already streaming stay as they are (bitrate/codec unchanged); only newly opened channels use the parameters of this call. Preview bitrate and codec are independent of recording (recording always uses each camera's own configuration).

Reply `payload`:

```json
{"channels":[false,true,false,false,false,false],"ready":[false,true,false,false,false,false],
 "paths":["ch0","ch1","ch2","ch3","ch4","ch5"],"errors":["","","","","",""],
 "recording":false,"webrtc_port":8889,"rtsp_port":8554}
```

`errcode`: 0 success; 1 failure, with `errmsg` being `recording` (recording or starting to record), `selfcheck_running` (manual geometry self-check in progress), `imu_calibrating` (IMU intrinsic calibration in progress), `calibrating` (RoboCap or wrist camera calibration in progress), `preview_unavailable`, `handler_rejected` (invalid parameters, e.g. missing `channels`), or a channel error (see `errors[]`).

#### wrist_preview_switch — wrist camera preview switch

`payload`:

| Field | Type | Required | Description |
|-|-|-|-|
| `enable` | bool | Yes | On / off |
| `positions` | string[] | No | Wearing positions of the wrists to operate on; empty or omitted = all bound wrists that have a position |
| `bitrate_kbps` | int | No | Passed through to the wrist; defaults to the wrist's own default |
| `codec` / `width` / `height` | string / int | No | Passed through to the wrist |

The device forwards the command to each wrist, aggregates the acknowledgements, and replies once (within about 3 seconds).

Reply `payload`:

```json
{"rtsp_port":8554,"webrtc_port":8889,
 "wrists":[{"deviceid":"…","position":"left","online":true,"path":"wrist_left","enable":true,"ready":true,"errmsg":"ok"}]}
```

The stream path is `wrist_<position>` (e.g. `wrist_left`).

`errcode` (the worst among all wrists):

| errcode | errmsg | Description |
|-|-|-|
| 0 | `ok` | Success (0 and an empty list are also returned when there are no bound wrists) |
| 1 | `recording` / `calibrating` | Recording, or wrist camera calibration / IMU intrinsic calibration in progress |
| 2 | `camera_offline` | Wrist camera offline |
| 3 | `rtsp_connect_failed` | Stream output failed / timed out / unknown reason |
| 4 | `not_bound` | No bound wrist at the specified position (no command is sent in this case) |
| 6 | `invalid_payload` | Invalid parameters |

#### imu_switch — IMU live stream switch

`payload`: `{"enable":true,"channels":[true,true],"batch":10}`, with the same meaning as `POST /api/v1/imu/stream`. The reply `payload` is the IMU stream status (same as `data` of `GET /api/v1/imu/stream`); `errcode` 0 success, 1 failure (`errmsg` is an error code from 7.6).

#### disk_format — format storage (high risk)

**Permanently deletes all recorded data on the storage.**`payload`: `{}`. If recording is in progress, it is stopped first. A reply with `errcode=0` only means the request was accepted; track progress and the result with the events `STORAGE_FORMAT_START`, `STORAGE_FORMAT_DONE` (`result`), `STORAGE_FORMAT_REJECTED`. During formatting, `guard_reason=disk_formatting`.

Require a second confirmation in the client UI (the device's built-in web page requires typing `FORMAT`).

#### factory_reset — factory reset (high risk)

`payload`: `{}`. The device: notifies and unbinds all wrists → **formats the storage (deletes all recorded data)** → deletes the device configuration, capture metadata, and STA WiFi configuration → reboots. A reply with `errcode=0` only means the request was accepted.

Require a second confirmation in the client UI (the device's built-in web page requires typing `RESET`).

### 9.5 prop-set (setting properties)

Publish to `robocap/<id>/prop-set/<prop>` in this format:

```json
{"timestamp":1794000000000,"payload":{"value":…}}
```

**prop-set has no reply topic**, and invalid values are silently ignored. Confirm whether the change took effect in the next `prop/all` (≤10 seconds).

#### segment_duration — recording segment length

`value`: integer, seconds (e.g. `600`). Persisted, and takes effect from the next segment. The firmware does not range-check it; the client is responsible for passing a reasonable value.

#### isp — camera ISP (anti-flicker and exposure)

```json
{"timestamp":1794000000000,"payload":{"value":{
  "country":"CN","scene":"outdoor","manual_exposure":{"enabled":false,"time_ns":0}}}}
```

| Field | Description |
|-|-|
| `country` | ISO 3166-1 alpha-2 country code (required); determines the anti-flicker frequency (50 Hz / 60 Hz) |
| `scene` | Required: `outdoor` (auto exposure) / `indoor_reduce_flicker_motion_blur` (10 ms in 50 Hz countries, 8.33 ms in 60 Hz countries) / `reduce_flicker` (20 ms / 16.67 ms) |
| `manual_exposure.enabled` | When true, the fixed exposure `time_ns` is used (overrides scene) |
| `manual_exposure.time_ns` | 1–33,000,000 nanoseconds; values above the maximum are clamped to the maximum; 0 is rejected when enabled |

Persisted and applied to the cameras immediately.

---

## 10. Live preview streams

1. Open the required channels with MQTT `preview_switch` (onboard) or `wrist_preview_switch` (wrist), and wait for `ready[i]=true` / `wrists[].ready=true` in the reply.
2. Pull the stream by path:

| Source | Path |
|-|-|
| Onboard cameras 0–5 | `ch0` … `ch5` (see `GET /api/v1/preview/channels` for the position mapping) |
| Wrist camera | `wrist_<position>`, e.g. `wrist_left` |

| Protocol | URL |
|-|-|
| WebRTC (WHEP, recommended for browsers) | `POST http://<ip>:8889/<path>/whep` (standard WHEP signaling) |
| RTSP | `rtsp://<ip>:8554/<path>` (UDP / TCP) |

```bash
ffplay -rtsp_transport tcp rtsp://192.168.11.1:8554/ch0
```

1. Close previews when not in use (set the corresponding positions to `false` with `preview_switch`, or `POST /api/v1/preview/close_all`): previews occupy encoders and bandwidth, and they prevent calibration and self-check from starting.

Key points:

- Default encoding is **H.264, 500 kbps, 960×540**. Use H.264 for browser WebRTC (most browsers do not support WebRTC playback of H.265).
- During calibration capture, `ch0`–`ch5` stream at the cameras' raw resolution; the live image path for wrist camera calibration is `wcal_<wrist_id>` (see 8.3).
- Preview and recording are mutually exclusive: starting a recording closes all previews, and previews cannot be opened during recording.
- Preview quality is independent of recording; lowering the bitrate does not affect the recorded video.

---

## 11. Error codes

### 11.1 General

| code | HTTP | Description |
|-|-|-|
| `bad_request` | 400 | Request parameters missing or malformed |
| `invalid_argument` | 400 | Invalid parameter value |
| `invalid_id` | 400 | ID is not 16 hexadecimal digits |
| `out_of_range` | 400 | Value out of range |
| `not_found` | 404 | Resource does not exist (session, wrist) |
| `core_unavailable` | 503 | Device core not yet ready (just booted) or a subsystem is unavailable |
| `timeout` | 503 | The core did not respond within 3 seconds (the command still executes later; query the status again) |
| `too_many_streams` | 409 | The limit of 4 SSE subscriptions has been reached |
| `recording_active` | 409 | The operation is not allowed during recording |
| `token_required` | 409 | A release code is required (Contact the FrodoBots backend developers to obtain a release code.) |
| `refused` | 409 | The backend rejected the release code |
| `no_internet` / `tls_error` / `device_not_registered` / `rate_limited` / `bad_reply` / `server_error` | 409 | Communication with the FrodoBots backend failed (release code verification, encryption switch) |
| `wifi_busy` / `device_busy` | 409 | A request is already in progress / the device queue is busy |
| `pairing_busy` / `recording_busy` | 409 | Pairing already in progress / cannot pair during recording |
| `slave_offline` | 409 | Wrist offline |
| `task_running` | 409 | The cameras are occupied by an internal task |
| `io_error` | 409 | The device failed to write a file |
| `calibrating` / `selfcheck_running` / `imu_calibrating` | 409 | Camera calibration / manual geometry self-check / IMU intrinsic calibration in progress |
| `preview_active` / `wrist_preview_active` | 409 | Onboard / wrist camera preview is open; calibration or self-check cannot start |
| `wrist_offline` / `wrist_not_synced` / `wrist_busy` | 409 | Wrist not online / time sync is not `track` / streaming |

Error codes specific to each calibration endpoint are listed under that endpoint in Section 8.

### 11.2 Recording guard (guard_reason)

When `guard_reason` is non-empty, `recording/start` returns that value as the `code` (HTTP 409).

| Value | Meaning | Action |
|-|-|-|
| `disk_formatting` | Storage format / factory reset in progress | Wait for completion |
| `usb_export` | Storage is exported to a computer as a USB drive | Unplug the USB cable or switch to `network` mode |
| `ota` | Firmware update in progress | Wait for completion; do not power off |
| `low_vin` | Input voltage too low (< 6.5 V) | Check the power supply |
| `vin_unknown` | Input voltage cannot be read | Reboot; if it persists, contact support |
| `disk_unmounted` | Storage not mounted | Check the storage |
| `disk_usage_unknown` | Storage is mounted but usage has not yet been reported | Wait a moment |
| `disk_low_space` | Free space < 500 MiB | Export and clean up data |
| `position_conflict` | Two wrists declare the same wearing position | Re-pair one of them to another position |

When `calibration_task` is non-empty, recording requests are also rejected with `calibrating`, `selfcheck_running`, `imu_calibrating` (see Section 8).

### 11.3 Recording stop reasons

The values of `data.reason` in the `RECORD_STOP` event and `data.reason` in `RECORD_ABORTED` are listed in 12.3. Summary:

- `RECORD_STOP.reason`: `key_off` (stopped by the user), `disk_formatting`, `disk_low_space`, `disk_unmounted`, `disk_usage_unknown`, `low_vin`, `vin_unknown`, `ota`, `usb_export`, `state_guards`, `aborted`
- `RECORD_ABORTED.reason`: `capture_drop`, `disk_too_slow`, `mcap_write_failed`, `stream_gap`, `wrist_abort`, `wrist_link_congested`, `wrist_link_lost`

An aborted recording **does not restart automatically**; segments already written are complete and usable.

---

## 12. Events

### 12.1 Event format

SSE, MQTT `robocap/<id>/event` and `GET /api/v1/events/recent` use the same JSON:

```json
{"ts":"2026-11-16T02:15:00.123Z","boot_id":"…","uptime_ms":123456,"seq":42,
 "sev":"WARN","code":"RECORD_STOP","msg":"input voltage critical, stopping recording",
 "data":{"reason":"low_vin","vin_mv":6300,"active":true}}
```

| Field | Type | Description |
|-|-|-|
| `ts` | string | UTC time, ISO 8601 |
| `boot_id` | string | ID of this boot (changes on every boot; use with `seq` for deduplication) |
| `uptime_ms` | number | Milliseconds since boot |
| `seq` | number | Sequence number, incrementing within this boot |
| `sev` | string | `INFO` < `WARN` < `ERROR` < `CRITICAL` |
| `code` | string | Event code (see the catalog) |
| `msg` | string | English description (for display only; wording changes between firmware versions) |
| `data` | object | Optional, event fields |

Events forwarded from a wrist additionally carry `"device":"<wrist_id>","origin":"wrist"`, and carry `suppressed_before` (number of dropped events) when earlier events were dropped by rate limiting. Wrists forward only events of **WARN and above**, at most 10 per wrist per minute.

**Clients must program against `code` and `data`, not parse `msg`.**

### 12.2 Most commonly used events

| Scenario | Event codes |
|-|-|
| Recording start / failure / stop / abort | `RECORD_REQUEST`, `RECORD_START`, `RECORD_START_FAIL`, `RECORD_STOP`, `RECORD_ABORTED` |
| Data quality warnings during recording | `CAPTURE_DROP`, `DISK_SLOW`, `RECORD_SEGMENT_FRAME_LOSS`, `CAMERA_NO_FRAMES`, `CAMERA_STALLED` |
| Storage | `STORAGE_MOUNTED`, `STORAGE_UNMOUNTED`, `STORAGE_FORMAT_START`, `STORAGE_FORMAT_DONE`, `STORAGE_EXPORTED`, `STORAGE_EXPORT_ENDED` |
| Wrists | `PAIR_*`, `SLAVE_ONLINE`, `SLAVE_OFFLINE`, `SLAVE_POSITION_CONFLICT`, wrist link events (see "Wrist link" in the catalog) |
| Calibration | `WRIST_CALIB_*`, `WRIST_IMU_INTRINSIC_*`, `RECORD_REFUSED` (recording refused because of calibration / self-check) |
| WiFi | `WIFI_CONNECT_RESULT` |
| Firmware update | `OTA_START`, `OTA_STAGED`, `OTA_REBOOT`, `OTA_RESULT`, `OTA_FAILED` |
| Identify blinking | `IDENTIFY_START`, `IDENTIFY_END` |

### 12.3 Event catalog

The tables below list every event a client can receive: events generated by RoboCap itself ("Device" column is RoboCap or Both), and WARN-and-above events forwarded by bound wrists ("Device" column is Wrist or Both; wrist INFO events are not forwarded).

Events whose level is written as `INFO / WARN` take one of those levels depending on the situation; see the "Meaning" column.

#### Recording (22)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `BT_HEADSET_CONNECTED` | RoboCap | INFO | The recording Bluetooth headset connected (including the automatic reconnect at power-on). Since 1.4.4 (not yet released). | `device`, `mac` |
| `BT_HEADSET_DISCONNECTED` | RoboCap | INFO | The recording Bluetooth headset disconnected (not recording); the device reconnects it when it is switched on again. Since 1.4.4 (not yet released). | `device`, `mac` |
| `CAPTURE_DROP` | Both | WARN | A camera/sensor occasionally dropped frames (recorded in the metadata); recording continues. If there is no data for 3 consecutive seconds, the whole recording is stopped (capture_drop). | `device`, `stream`, `lost`, `lost_total`, `total_lost`, `mode` |
| `DISK_SLOW` | Both | WARN | Storage writes are slow: more than half of the write cache is in use (up to 20 seconds can be buffered). If it slows further, the whole recording is stopped (disk_too_slow). | `writer`, `depth`, `capacity`, `horizon_s`, `stream`, `pending`, `budget`, `free_kb` |
| `METADATA_UPDATED` | RoboCap | INFO | Capture information (operator, task, environment, GPS and other custom fields) was modified; it is written to files from the next recording (the next mp4 segment) onward. | `keys`, `op`, `changed`, `key` |
| `RECORD_ABORTED` | Both | ERROR | To guarantee no frame loss, the entire recording (RoboCap and all wrists) was forcibly stopped; for a standalone wrist recording, the wrist's local recording is stopped. reason is the stop reason, and device/stream identify which device and which data stream. Segments already recorded are complete and usable. | `reason`, `device`, `stream`, `last_good_seq`, `detail`, `state` |
| `RECORD_ABORT_REQUESTED` | Wrist | ERROR | The wrist detected a problem that would lose data and requested RoboCap to stop the entire recording (abort_reason is the reason). | `abort_reason`, `detail` |
| `RECORD_AUDIO_BT_DISCONNECTED` | RoboCap | WARN | The Bluetooth headset disconnected during a recording; recording goes on and the audio is silent until the headset is back (it reconnects by itself). Since 1.4.4 (not yet released). | `device`, `mac` |
| `RECORD_AUDIO_BT_RECONNECTED` | RoboCap | INFO | The Bluetooth headset is back during a recording; its audio is recorded again. Since 1.4.4 (not yet released). | `device`, `mac` |
| `RECORD_AUDIO_START_FAILED` | RoboCap | ERROR | Bluetooth audio capture could not start with the recording; this recording has no audio file (video is fine). Since 1.4.4 (not yet released). | `device`, `source` |
| `RECORD_FORMAT_SET` | RoboCap | INFO | The recording format was changed (mp4_db or mcap); takes effect from the next recording. | `source`, `req_id`, `format` |
| `RECORD_JOB_DONE` | RoboCap | INFO | The background job for starting/stopping recording completed (with duration). | `op`, `result`, `duration_ms` |
| `RECORD_MCAP_AUTHORIZED` | RoboCap | WARN | A backend release code was used to allow this device to record unencrypted MCAP; any encryption public key on the device is kept. | `token_tail`, `consumed_at` |
| `RECORD_PTS_BACKWARD` | RoboCap | ERROR | The timestamps of a video source jumped backward (usually because the wrist re-synchronized its time); these frames cannot be written to the file, and the whole recording has been stopped. | `device`, `stream`, `backward_ns`, `dropped`, `suppressed`, `duration_ms` |
| `RECORD_PTS_BACKWARD_SUMMARY` | RoboCap | ERROR | Summary of backward timestamp jumps at segment end: how many frames were dropped in total, how long it lasted, and the largest backward jump. | `device`, `stream`, `dropped`, `backward_ns`, `duration_ms` |
| `RECORD_REFUSED` | RoboCap | INFO / WARN | A request to start recording was refused because calibration or the geometry self-check is in progress (reason is calibrating / selfcheck_running / imu_calibrating); WARN when the record key press was refused. | `source`, `req_id`, `reason`, `state` |
| `RECORD_REQUEST` | RoboCap | INFO | A request to start or stop recording was received (from the key, the app, the web page or MQTT). | `source`, `req_id`, `enable`, `state`, `queued` |
| `RECORD_SEGMENT_FRAME_LOSS` | RoboCap | WARN | Frame loss was found when a video segment ended (more input frames than written frames). | `camera`, `frames_in`, `frames_out`, `frames_dropped` |
| `RECORD_START` | RoboCap | INFO | Recording started. | `active`, `disk_free_mb`, `battery_uah` |
| `RECORD_START_FAIL` | RoboCap | ERROR | Starting the recording failed (camera, storage or sensor initialization failed). | `duration_ms` |
| `RECORD_STOP` | Both | INFO / WARN | Recording stopped. INFO for a normal stop by the user; WARN for a passive stop due to low voltage, storage, export, update, etc. (see reason). | `reason`, `active`, `total_mins`, `vin_mv` |
| `STREAM_TAIL_UNSENT` | Wrist | ERROR | When recording stopped, the wrist still had captured data that could not be sent to RoboCap within 20 seconds; that data is lost. | `stage`, `stream`, `frames`, `bytes` |

#### Cameras (12)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `CAMERA_CALIB_REFUSED` | Wrist | WARN | The wrist refused the camera calibration sent by RoboCap, and its previously stored calibration is unchanged; error gives the reason (e.g. geometry_mismatch: the resolution/rotation at calibration time differs from the wrist's current camera configuration). | `error`, `req_id` |
| `CAMERA_DISABLED` | RoboCap | ERROR | A camera failed to initialize; this recording has no image from it (other data is recorded as usual). | `camera`, `reason` |
| `CAMERA_NO_FRAMES` | RoboCap | ERROR | A camera produced no image during recording; the system is restarting that camera automatically. | `camera`, `device`, `silent_ms`, `restart` |
| `CAMERA_RESTARTED` | RoboCap | INFO | The camera was reopened and is producing images again. | `camera`, `device`, `restart` |
| `CAMERA_STALLED` | RoboCap | ERROR | The camera still has no image after several restarts; given up. | `camera`, `device`, `restarts` |
| `RECORD_TRIGGER_START_FAIL` | RoboCap | ERROR | The camera synchronization trigger signal failed to start; the cameras will produce no image. | — |
| `WRIST_CALIB_APPLIED` | RoboCap | INFO | The wrist confirmed that it stored the new camera calibration; subsequent recordings carry this calibration. | `device`, `calib_id`, `record` |
| `WRIST_CALIB_FAILED` | RoboCap | WARN | The wrist camera calibration solve failed and produced no result. | `device`, `message` |
| `WRIST_CALIB_REFUSED` | RoboCap | WARN | The wrist refused the camera calibration that was sent (error gives the reason); the wrist's previous calibration is unchanged. | `device`, `error` |
| `WRIST_CALIB_SOLVED` | RoboCap | INFO | The wrist camera calibration solve completed; verdict=pass means it can be sent to the wrist, and on fail, reason states which acceptance item failed (reprojection error, IMU correlation, time offset). | `device`, `calib_id`, `verdict`, `reason` |
| `WRIST_CALIB_START` | RoboCap | INFO | Capture of camera calibration data for a wrist started: the wrist streams video and IMU data to the RoboCap calibration port, without recording. | `device`, `port` |
| `WRIST_CALIB_STOP` | RoboCap | INFO | Wrist camera calibration capture ended (reason: request manual stop / solve solve started / idle_timeout nobody polled the page for 60 seconds / recording recording started / stream\_\* streaming error); captured data is kept. | `device`, `reason`, `frames` |

#### Sensors (6)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `IMU_INTRINSIC_REFUSED` | Wrist | WARN | The wrist refused the IMU intrinsics sent by RoboCap, and its previously stored values are unchanged; error gives the reason (e.g. not_passed: the result did not pass, device_mismatch: the result is not for this wrist). | `error`, `req_id` |
| `RWST_NO_FRAMES` | Wrist | WARN | A wrist sensor is connected but produces no data. | `stream`, `seconds` |
| `RWST_STREAM_ABSENT` | Wrist | WARN | A wrist sensor was absent at start; this data stream will not be recorded. | `stream`, `reason` |
| `SENSOR_OPEN_FAILED` | RoboCap | ERROR | The device node of the IMU or magnetometer cannot be opened (usually because another process holds it, such as a leftover child process after the program was force-killed); this recording has no file for that sensor, and other data is recorded as usual. | `sensor`, `device`, `reason` |
| `WRIST_IMU_INTRINSIC_APPLIED` | RoboCap | INFO | The wrist confirmed that it stored the IMU intrinsics RoboCap solved for it. | `device`, `calib_id`, `record` |
| `WRIST_IMU_INTRINSIC_REFUSED` | RoboCap | WARN | The wrist refused the IMU intrinsics RoboCap solved for it, and the wrist's previous values are unchanged; error gives the reason. | `device`, `error` |

#### Storage (39)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `RECORD_SEGMENT_FSYNC_FAIL` | RoboCap | ERROR | Write-to-disk confirmation of a finished video segment failed; that segment is not guaranteed to be complete. | `writer`, `path`, `step`, `errno`, `error` |
| `RECORD_SEGMENT_FSYNC_RECOVERED` | RoboCap | INFO | Segment write-to-disk confirmation is back to normal. | `writer`, `path` |
| `RECORD_SEGMENT_SWITCH_FAIL` | RoboCap | ERROR | Switching to a new recording segment file failed; it is retried on the next frame. | `writer` |
| `RECORD_SEGMENT_SWITCH_RECOVERED` | RoboCap | INFO | The segment switch succeeded after retrying. | `writer` |
| `RECORD_SEGMENT_SYNC_FAIL` | RoboCap | WARN | The full-disk sync after a segment switch failed; a power loss at this point loses the most recently written data. | `path`, `errno`, `error` |
| `RECORD_SEGMENT_SYNC_RECOVERED` | RoboCap | INFO | The full-disk sync after segment switches is back to normal. | `path` |
| `SD_FAULT` | Wrist | ERROR | The wrist encountered an error writing to the SD card (card full, read-only or damaged). | `kind`, `source`, `free_kb` |
| `SD_LOW_SPACE` | Wrist | WARN | The wrist SD card is low on free space. | `free_kb`, `threshold_kb` |
| `SD_UNMOUNTED` | Wrist | WARN | The wrist SD card was unmounted or removed. | `mount_point`, `message` |
| `STORAGE_EXPORTED` | RoboCap | INFO | The storage is presented to the computer as a USB drive; data can be copied. | — |
| `STORAGE_EXPORT_BLOCKED` | RoboCap | ERROR | USB drive export failed: recording did not stop in time or the storage cannot be unmounted. | `mount_point` |
| `STORAGE_EXPORT_DEFERRED` | RoboCap | WARN | A firmware update is in progress; USB drive export takes place after the update releases the storage. | `mount_point`, `reason` |
| `STORAGE_EXPORT_ENDED` | RoboCap | INFO | The computer disconnected; the storage is back to local recording. | — |
| `STORAGE_FORMAT` | RoboCap | WARN | A storage format request was received (it erases all recorded data). | `recording`, `state` |
| `STORAGE_FORMAT_DONE` | RoboCap | INFO | ERROR | Formatting finished; ERROR when result is a failure. |
| `STORAGE_FORMAT_REJECTED` | RoboCap | WARN | The format request was rejected (a format is already in progress). | `reason`, `factory_reset` |
| `STORAGE_FORMAT_START` | RoboCap | WARN | Storage formatting started. | `factory_reset` |
| `STORAGE_MCAP_REPAIRED` | RoboCap | WARN | The previous recording was interrupted abnormally; unclosed MCAP files were repaired automatically, truncated at the last complete data chunk. | `count` |
| `STORAGE_MCAP_REPAIR_FAILED` | RoboCap | ERROR | Some unclosed MCAP files cannot be repaired automatically; the original files are kept as .mcap.part. | `count` |
| `STORAGE_MOUNTED` | RoboCap | INFO | The recording storage is mounted; recording is possible. | — |
| `STORAGE_MOUNT_FAIL` | RoboCap | ERROR | Mounting the recording storage failed; recording is not possible. | `image`, `mount_point`, `error` |
| `STORAGE_UNMOUNTED` | RoboCap | INFO | The recording storage was unmounted (usually because USB export was connected). | `usb_event`, `usbc_connected` |
| `STORAGE_UNMOUNT_FAIL` | RoboCap | ERROR | Unmounting the recording storage failed (before export or formatting). | `mount_point`, `error` |
| `STORAGE_WAL_RECOVERED` | RoboCap | WARN | The previous recording was interrupted abnormally; the sensor database was repaired automatically. | `count` |
| `STORAGE_WAL_RECOVERY_ABORTED` | RoboCap | WARN | Sensor database repair was aborted early (e.g. a new recording started). | `reason`, `count` |
| `STORAGE_WAL_RECOVERY_FAILED` | RoboCap | ERROR | Repairing the sensor database of the previously interrupted recording failed; some sensor data is missing. | `count` |
| `TRIM_ABORTED` | RoboCap | INFO | Reclamation stopped midway: the device started recording/export/update, the per-round time limit was reached, or fstrim reported an error. The stopping point is recorded, and the next run continues from there instead of starting over. | `reason`, `offset`, `slices`, `rc` |
| `TRIM_DONE` | RoboCap | INFO | Space reclamation completed; the event states how many slices were used, the total duration, the **longest single-slice duration**, and the free space after reclamation. | `source`, `slices`, `duration_ms`, `worst_slice_ms`, `free_mb` |
| `TRIM_SKIPPED` | RoboCap | INFO | No reclamation this time; reason in the event states why: the device is busy (recording/update/export), there is no newly freed space, the freed amount is too small and is being accumulated, or the last reclamation was too recent. | `source`, `reason` |
| `TRIM_START` | RoboCap | INFO | The device started reclaiming the space occupied by deleted files on the recording disk (telling the storage chip which blocks are free). This runs only when the device is idle, in small chunks, and can be interrupted by recording at any time. | `source`, `offset`, `chunk_mb` |
| `USB_DEVICE_ROLE` | RoboCap | INFO | The USB-C port is back in device role (USB stick removed); USB drive export and the USB network are available again. Since 1.4.4 (not yet released). | — |
| `USB_EXPORT_PREPARE` | RoboCap | INFO | A computer connection was detected; recording is being stopped before export. | `recording` |
| `USB_HOST_CONNECTED` | RoboCap | INFO | A computer USB data cable was plugged in; the storage switches to USB drive mode. | `recording` |
| `USB_HOST_DISCONNECTED` | RoboCap | INFO | The computer USB data cable was unplugged; the storage is back on the device. | — |
| `USB_HOST_ROLE` | RoboCap | INFO | The USB-C port switched to host role (a USB stick is plugged in); USB drive export and the USB network are unavailable meanwhile. Since 1.4.4 (not yet released). | — |
| `USB_MODE_SET` | RoboCap | INFO | The USB-C data port mode was changed (export or network). | `mode` |
| `USB_NET_CONNECTED` | RoboCap | INFO | A computer connected in USB network mode; the device address is cap_ip. | `cap_ip` |
| `USB_NET_UNSUPPORTED` | RoboCap | ERROR | The kernel does not support the USB network adapter function; USB network mode is unavailable. | — |
| `USB_NET_UP` | RoboCap | INFO | The USB network interface is up. | `if`, `cap_ip` |

#### USB stick (7)

Since: firmware 1.4.4 (not yet released) (see 7.4.1).

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `STORAGE_USB_ATTACHED` | RoboCap | INFO | A USB stick was plugged in. | `device`, `fs`, `mounted` |
| `STORAGE_USB_REMOVED` | RoboCap | INFO | The USB stick was unplugged. | `device` |
| `STORAGE_USB_EJECTED` | RoboCap | INFO | The USB stick was unmounted and is safe to remove. | `device` |
| `STORAGE_USB_FORMATTED` | RoboCap | INFO | The USB stick was formatted. | `device`, `fs`, `label`, `mounted` |
| `STORAGE_USB_FORMAT_FAILED` | RoboCap | ERROR | Formatting the USB stick failed. | `device`, `fs`, `rc` |
| `STORAGE_COPY_ENDED` | RoboCap | INFO | A copy to the USB stick finished or was cancelled (`state` is `done` / `cancelled`). | `job`, `state`, `files` |
| `STORAGE_COPY_FAILED` | RoboCap | WARN | A copy to the USB stick failed (`code`: `usb_removed`, `write_failed`, `read_failed`, `insufficient_space`). | `job`, `code`, `message` |

#### Wrist link (19)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `CONTROL_LINK_DOWN` | Wrist | WARN | The control channel (MQTT) between the wrist and RoboCap is down; data streams continue for now. | `data_links` |
| `LINK_ABORT` | Wrist | WARN | While not recording, the control channel was down for too long and the wrist stopped its data streams. (A link drop during recording does not produce this event; it produces LINK_OUTAGE_BUFFERING instead, a wrist INFO event that is not forwarded.) | `reason`, `control_down_ms` |
| `LINK_STATE` | Wrist | INFO / WARN | The connection state between the wrist and RoboCap changed (WARN means disconnected). | `state` |
| `SLAVE_DISCOVERED` | RoboCap | INFO | An unpaired wrist requesting binding was discovered. | `device` |
| `SLAVE_OFFLINE` | RoboCap | WARN | A bound wrist's heartbeat timed out; it is offline. | `device`, `timeout_ms` |
| `SLAVE_ONLINE` | RoboCap | INFO | A bound wrist came online (or its heartbeat recovered). | `device`, `via` |
| `SLAVE_POSITION` | RoboCap | INFO | The wrist's wearing position was recorded (written during pairing, reported when the wrist binds, or confirmed when a data stream connects). | `device`, `position`, `source` |
| `SLAVE_POSITION_CONFLICT` | RoboCap | WARN | The wearing position reported by the wrist is already occupied by another wrist (holder); this wrist will not join recording and must be re-paired to another position. | `device`, `position`, `holder`, `source` |
| `SLAVE_STREAM_BOUND` | RoboCap | INFO | A data stream of the wrist connected. | `stream`, `device`, `wrist`, `slot` |
| `SLAVE_STREAM_DETACHED` | RoboCap | WARN | During recording, a data connection of the wrist dropped; waiting for the wrist to reconnect and resend the data (no data is lost if it recovers within 20 seconds). | `stream`, `device`, `last_seq`, `resume` |
| `SLAVE_STREAM_EVICTED` | RoboCap | WARN | The wrist data stream reconnected and the old connection was replaced. | `stream`, `device`, `wrist`, `slot` |
| `SLAVE_STREAM_HANDSHAKE_TIMEOUT` | RoboCap | WARN | A device connected to the data port but did not send information according to the protocol; it was disconnected. | `peer_ip`, `peer_port`, `waited_ms`, `rx_bytes` |
| `SLAVE_STREAM_LOSS_SUMMARY` | RoboCap | WARN | Summary of missing packets when a wrist data stream ended. | `stream`, `device`, `payloads`, `gaps`, `lost_total` |
| `SLAVE_STREAM_RECONNECT` | RoboCap | WARN | A wrist data stream reconnected after a disconnection during recording. | `stream`, `device`, `prev_gen`, `gen` |
| `SLAVE_STREAM_RESUMED` | RoboCap | WARN | The wrist data stream reconnected successfully and resumed from the break point into the same file; the data is complete. | `stream`, `device`, `resume_from`, `wrist_first_seq`, `gen`, `reconnects` |
| `SLAVE_STREAM_SEQ_GAP` | RoboCap | WARN | Data packets are missing from a wrist data stream (frame loss). | `stream`, `device`, `gaps`, `lost_total` |
| `SLAVE_STREAM_STOP_DRAIN` | RoboCap | INFO | The wrist data streams finished draining after recording stopped. | `open_at_stop`, `forced_close`, `waited_ms` |
| `SLAVE_STREAM_UNBOUND` | RoboCap | INFO | A data stream of the wrist disconnected (normal at the end of recording). | `stream`, `device`, `wrist`, `slot` |
| `WRIST_LINK_CONGESTED` | Wrist | WARN | The wireless link from the wrist to RoboCap is congested: more than half of the send buffer is in use (up to 20 seconds). Further degradation stops the entire recording (wrist_link_congested). | `stream`, `stage`, `pending`, `budget`, `unsent_bytes`, `limit_bytes`, `connected` |

#### Time sync (2)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `PTP_RESYNC` | Wrist | WARN | Time sync between the wrist and RoboCap was judged invalid and re-established; reason gives the cause: link_reconnect control link dropped and reconnected, wifi_down WiFi dropped, cap_reboot RoboCap rebooted, offset_step clock jump, lock_timeout no lock for a long time. If this happens during recording, recording is stopped first. | `reason`, `step_ns`, `prev_offset_ns`, `new_offset_ns`, `downtime_ms`, `stopped_recording` |
| `PTP_WARM_REJECTED` | Wrist | WARN | The fast-start time did not match the live measurement; it was discarded and sync restarted. | `phase`, `residual_ns`, `suppressed` |

#### Pairing (14)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `BIND_APPLIED` | Wrist | INFO / WARN | The wrist applied a new binding configuration (WARN means applying failed). | `linkage` |
| `FACTORY_UNBIND` | RoboCap | INFO | During factory reset, there were no paired wrists to unbind. | `devices` |
| `FACTORY_UNBIND_DONE` | RoboCap | WARN | Before the factory reset, all paired wrists were notified to unbind; offline wrists unbind automatically the next time they come online. | `devices`, `confirmed`, `silent` |
| `PAIRING_HOST_MISMATCH` | RoboCap | WARN | This wrist is already bound to another RoboCap. | `device`, `host_id` |
| `PAIRING_ID_REJECTED` | RoboCap | WARN | The received wrist ID has an invalid format and was rejected. | `id` |
| `PAIR_DONE` | RoboCap | INFO | The wrist paired successfully and is online. | `ssid`, `wrist_id` |
| `PAIR_FAILED` | RoboCap | WARN | Wrist pairing failed. | `ssid`, `wrist_id` |
| `PAIR_RETRY` | RoboCap | INFO | RoboCap connected to the wrist's pairing hotspot and obtained an address, but could not reach the wrist's interface for a full round; it is automatically disconnecting and reconnecting once (the message includes the address/route/ping state at the time). | `ssid` |
| `PAIR_START` | RoboCap | INFO | Pairing with a wrist started. | `ssid`, `wrist_id` |
| `PAIR_STEP` | RoboCap | INFO | A step in pairing progress (writing the binding, saving the token, waiting for the wrist to come online). | `ssid`, `wrist_id` |
| `SLAVE_UNBIND_ACK` | RoboCap | INFO | The wrist confirmed unpairing; both sides are consistent. | `device` |
| `SLAVE_UNBIND_PENDING` | RoboCap | WARN | The wrist was offline when unpaired; this device has recorded it and will notify it to unbind automatically when it next comes online and reconnects. | `device` |
| `SLAVE_UNBIND_SENT` | RoboCap | INFO | The wrist was notified to unpair from this device (the wrist clears its binding information and reboots automatically). | `device`, `how` |
| `UNBIND_APPLIED` | Wrist | WARN | RoboCap unpaired this wrist: the binding information was cleared and the wrist is about to reboot. | `reason`, `req_id`, `saved` |

#### Power (12)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `POWER_CHARGER_RESTORED` | RoboCap | INFO | The charger chip is readable again. | — |
| `POWER_CHARGER_UNAVAILABLE` | RoboCap | WARN | The charger chip cannot be read; battery readings are unavailable, and recording protection uses only voltage. | `error` |
| `POWER_CHARGE_STATE` | RoboCap | INFO | Charging state changed (charging started/stopped, fully charged). | `prev`, `next`, `battery_uah`, `charging_power`, `charging_voltage` |
| `POWER_LOW` | RoboCap | WARN | Battery charge is below the low-battery threshold (`threshold_uah`, 7,000,000 µAh) and the battery is not charging. Warning only: it does not set `guard_reason` and does not block recording; recording is gated on input voltage (`low_vin`). | `battery_uah`, `threshold_uah`, `charge_status` |
| `POWER_OK` | RoboCap | INFO | Battery charge is back above the low-battery threshold, or charging started. | `battery_uah`, `charge_status` |
| `POWER_PD_INPUT_LIMIT` | RoboCap | INFO | The input current limit was adjusted based on the fast-charge negotiation result. | `limit_ua` |
| `POWER_SUPPLY_FAULT` | RoboCap | WARN | A power supply is connected but there is no charging current (insufficient supply power or a cable problem). | `charging_current_ua`, `battery_uv` |
| `POWER_VBUS_LOST` | RoboCap | INFO / WARN | External power (USB-C/power supply) was disconnected; running on battery. | `vbus_uv`, `iin_ua`, `battery_uv` |
| `POWER_VBUS_RESTORED` | RoboCap | INFO / WARN | External power was connected. | `vbus_uv`, `iin_ua`, `battery_uv` |
| `POWER_VIN_LOW` | RoboCap | INFO / WARN | Input voltage is too low; recording is stopped/disabled to protect the data. | `prev`, `next`, `vin_mv`, `low_mv`, `recover_mv` |
| `POWER_VIN_OK` | RoboCap | INFO / WARN | Input voltage is back to normal. | `prev`, `next`, `vin_mv`, `low_mv`, `recover_mv` |
| `POWER_VIN_UNKNOWN` | RoboCap | INFO / WARN | Input voltage cannot be read; recording protection is temporarily unavailable. | `prev`, `next`, `vin_mv`, `low_mv`, `recover_mv` |

#### Network (10)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `NET_MQTT_CLIENT_OFFLINE` | RoboCap | INFO | A client disconnected from the messaging service. | `client_id` |
| `NET_MQTT_CLIENT_ONLINE` | RoboCap | INFO | A client (app/web page/wrist) connected to the messaging service. | `client_id` |
| `NET_MQTT_CONNECTED` | RoboCap | INFO | The internal messaging service (MQTT) is connected. | `errcode` |
| `NET_MQTT_DISCONNECTED` | RoboCap | WARN | The internal messaging service (MQTT) disconnected; the app and wrists temporarily cannot control the device. | `errcode` |
| `NET_WIFI_CONNECTED` | RoboCap | INFO | The external WiFi (wlan0) is connected again after a `NET_WIFI_DISCONNECTED`. Since 1.4.4 (not yet released). | `if` |
| `NET_WIFI_DISCONNECTED` | RoboCap | WARN | The external WiFi (wlan0) was connected and has now been down for more than 6 seconds. A device that never joined a network does not emit it. Since 1.4.4 (not yet released). | `if`, `down_ms` |
| `WIFI_CONFIG_REQUEST` | RoboCap | INFO | A configuration request to connect to an external WiFi network was received. | `source`, `ssid`, `req_id` |
| `WIFI_CONNECT_RESULT` | RoboCap | INFO | A WiFi connection initiated from the web page has a result: connected means the device joined the network and obtained an IP; for failed, reason is wrong_password (wrong password), timeout (network not found or not associated), or dhcp_timeout (associated but no address obtained). | `ssid`, `result`, `reason`, `ip`, `elapsed_ms` |
| `WIFI_POWER_SAVE` | Wrist | INFO / WARN | Wrist WiFi power-save mode state (WARN means power save cannot be disabled, and time sync accuracy degrades). | `ifname`, `iw`, `iw_detail`, `driver_lps_off`, `lps_detail` |
| `WIFI_WEAK` | Wrist | WARN | The wrist WiFi signal is weak, which causes frame loss or disconnection. | `ifname`, `rssi_dbm`, `threshold_dbm`, `samples`, `bitrate_mbps`, `freq_mhz` |

#### Firmware update (14)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `OTA_DEFERRED` | RoboCap | INFO | Recording is in progress; the update takes place after recording stops. | `image`, `reason` |
| `OTA_ENGINE_FAIL` | RoboCap | ERROR | The update program failed; the firmware is unchanged. | `image`, `rc`, `detail`, `log` |
| `OTA_ENGINE_OK` | RoboCap | INFO | The update write completed; the new firmware is flashed on the next reboot. | `image`, `from`, `to` |
| `OTA_FAILED` | RoboCap | ERROR | The update failed (or was deferred because recording did not stop); the device keeps using the old firmware. | `image`, `reason`, `detail`, `renamed` |
| `OTA_PROFILE_UNCHECKED` | RoboCap | WARN | The update package was accepted without a hardware model check; the event records the model information of the device and the package. | `image`, `device_structure`, `device_pcb`, `device_camera`, `image_structure` |
| `OTA_REBOOT` | RoboCap | WARN | The device is rebooting into update mode. | `image`, `disk_released` |
| `OTA_REBOOT_FAIL` | RoboCap | ERROR | The automatic reboot after the update failed. | `errno`, `error` |
| `OTA_RECORD_STOP_TIMEOUT` | RoboCap | ERROR | Recording did not stop in time before the update. | `timeout_ms` |
| `OTA_REJECTED` | RoboCap | WARN | The update package was rejected (invalid signature/version/format). | `image`, `reason`, `detail` |
| `OTA_RESULT` | Both | INFO / WARN / ERROR | Update result: INFO on success; WARN/ERROR when the update did not take effect or the package was rejected. | `result`, `image`, `from`, `to`, `running`, `build_time`, `detail`, `via`, `verdict`, `signature_skipped` |
| `OTA_RESUME_REBOOT` | RoboCap | WARN | The previous update was interrupted; rebooting now to continue the update. | `image`, `to` |
| `OTA_STAGED` | RoboCap | INFO | The update package is staged and has been verified again. | `image`, `bytes`, `sha256` |
| `OTA_STALE_IMAGE_REMOVED` | RoboCap | INFO | A leftover old update package was deleted. | `bytes` |
| `OTA_START` | RoboCap | INFO | The firmware update package passed verification; the update is starting. | `image`, `from`, `to`, `bytes`, `sha256`, `signed` |

#### Security (4)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `KEY_FILE_CORRUPT` | RoboCap | ERROR | The data encryption public key file is invalid; recordings will not be encrypted (plaintext). | `path`, `error`, `fallback`, `quarantine_error` |
| `KEY_RESTORED_FROM_BACKUP` | RoboCap | WARN | The data encryption public key was restored from backup. | `path`, `backup` |
| `KEY_RESTORE_FAILED` | RoboCap | ERROR | Restoring the data encryption public key failed; recordings are not encrypted. | `path`, `error` |
| `WIFI_CONFIG_VIA_MQTT` | RoboCap | WARN | WiFi credentials were sent over the old MQTT path (deprecated; use `POST /api/v1/wifi/connect`). Emitted once per boot; the password is not part of the event. | `ssid`, `service` |

#### Configuration (4)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `CFG_CORRUPT` | RoboCap | ERROR | The configuration file is corrupted; the backup or default values were tried. | `path`, `fallback` |
| `CFG_RESTORED_FROM_BACKUP` | RoboCap | WARN | The configuration file was restored from backup. | `path`, `backup`, `primary` |
| `CFG_SAVE_FAILED` | RoboCap | ERROR | Saving the configuration failed; changed settings are lost after a reboot. | `path`, `error` |
| `CFG_SAVE_RECOVERED` | RoboCap | INFO | Configuration saving is back to normal. | `path` |

#### System (18)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `BOOT_FAIL` | RoboCap | CRITICAL | The configuration file lacks version information; the program cannot start. | — |
| `BOOT_READY` | RoboCap | INFO | All services have started; the device is ready for use. | — |
| `BOOT_START` | Both | INFO / WARN | The program started. If it says "after crash" (WARN), the program exited abnormally last time and was restarted automatically. | `version`, `build_info`, `pid` |
| `EVENT_LOG_DROPPED` | RoboCap | WARN | The event log was written too slowly and some entries were dropped (the lines field is how many were dropped). Device functions are unaffected; only the event record for this period is incomplete. | `lines` |
| `FACTORY_RESET` | Wrist | WARN | The wrist was reset to factory settings: pairing information and all settings returned to factory values, recorded data on the SD card is kept, and the device reboots. | `source`, `ok` |
| `FACTORY_RESET_WIFI_CLEARED` | RoboCap | WARN | The external WiFi (STA) configuration was deleted during factory reset. | `conf_removed`, `backup_removed` |
| `LOOP_STALL` | RoboCap | WARN | One tick of the device's main control loop exceeded 0.3 seconds: work_ms is the time this tick spent doing its own work, and late_ms is how late it was relative to its period (the two mean different things; phases identifies the specific segment). During this time, key presses, web page status and remote commands respond with a delay; a recording in progress is unaffected. | `timer`, `work_ms`, `late_ms`, `phases`, `suppressed` |
| `NTP_REJECTED` | RoboCap | WARN | A received network time reply is untrustworthy (the server claims to be unsynchronized, it is not a server reply, it came from the wrong source, the timestamp is 0, or the time is clearly unreasonable); it was discarded, and the device time was not changed. | `server`, `reason`, `stratum`, `trans_ts` |
| `RCC_QUEUE_OVERFLOW` | RoboCap | ERROR | The device's internal event queue is full; some status polls were dropped and the device responds more slowly. | `cap`, `dropped`, `event_id`, `state` |
| `RCC_QUEUE_SATURATED` | RoboCap | CRITICAL | The device's internal event queue is severely congested; external control requests (app/MQTT) are rejected. | `cap`, `ceiling`, `rejected`, `event_id` |
| `RTC_INVALID` | RoboCap | WARN | The backup battery of the real-time clock chip has failed: time is not retained after power loss, and the device returns to 2021-01-01 on every boot until it syncs time over the network. | `kernel`, `boot_epoch_s`, `looks_like_fallback` |
| `SYS_BLOCKED` | RoboCap | WARN | Recording is not allowed right now (recording protection active); reason is the `guard_reason` value (11.2): low input voltage, storage not mounted or out of space, formatting, USB drive export, update in progress, or a wrist position conflict. `battery_uah` is informational; battery charge is not a guard. | `reason`, `battery_uah`, `disk_mounted`, `disk_free_mb` |
| `SYS_EXIT` | RoboCap | INFO | The program exited normally. | — |
| `SYS_SHUTDOWN` | RoboCap | INFO | The program received a shutdown/reboot signal and is exiting. | `signal` |
| `SYS_STATE` | RoboCap | INFO / WARN | The device operating state changed (initializing/ready/recording/stopping, etc.). WARN when entering INIT, with the reason recording is not possible. | `prev`, `next`, `key_on`, `disk_ok`, `power_ok`, `reason` |
| `SYS_UNBLOCKED` | RoboCap | INFO | Recording protection was lifted; recording is possible. | `previous_reason` |
| `SYS_WEB_STOP_TIMEOUT` | RoboCap | WARN | The web service did not stop in time during shutdown (usually because a page was still connected). | `timeout_ms` |
| `TIME_SET_MANUAL` | RoboCap | WARN | Someone manually set the device clock from the browser time on the device web page; the times before and after the adjustment and the jump in seconds are recorded. | `from`, `before_epoch_s`, `after_epoch_s`, `step_s` |

#### User actions (5)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `IDENTIFY_END` | RoboCap | INFO | "Find device" ended or was cancelled. | `source`, `target`, `reason` |
| `IDENTIFY_START` | RoboCap | INFO | "Find device" started: the device light blinks for 10 seconds (or the request was forwarded to the wrist). | `source`, `target`, `reason` |
| `USER_FACTORY_RESET` | RoboCap | WARN | The user requested a factory reset (it erases data and configuration). | — |
| `USER_KEY_RECORD` | RoboCap | INFO | The user pressed the record key. | `state`, `key_on` |
| `USER_REBOOT_LOADER` | RoboCap | WARN | The user pressed a key combination to put the device into flashing mode. | `state` |

#### Encryption (5)

| Event code | Device | Level | Meaning | data fields |
|-|-|-|-|-|
| `ENCRYPTION_ENABLED` | RoboCap | WARN | Recording encryption is enabled: the device obtained its public key from the FrodoBots server; all files recorded from now on are encrypted, and encryption cannot be disabled on the device. | `key_version`, `fingerprint`, `rsa_bits` |
| `ENCRYPTION_ENABLE_FAILED` | RoboCap | WARN | Obtaining the encryption public key from the server failed (no internet, device not registered, server error or certificate problem). | `reason`, `detail`, `was_enabled` |
| `ENCRYPTION_KEY_REFRESHED` | RoboCap | INFO | The encryption public key was checked/updated with the server. | `key_version`, `fingerprint`, `changed` |
| `ENCRYPTION_REVERTED` | RoboCap | WARN | The public key file on the device is missing (usually due to wire flashing or storage damage); the device automatically reverted to unencrypted recording, and files recorded from now on are not encrypted. | `key_version`, `path` |

---

## 13. Firmware update (OTA)

The firmware has **no** endpoint for uploading update packages over HTTP / MQTT. To update, place the update package in the root directory of the device storage:

1. Connect USB-C to a computer (`usb/mode` is `export`); the device storage appears as a USB drive.
2. Copy the update image to the **root directory** of the USB drive. The file name must start with `robocap` and end with `.img` (e.g. `robocap_<…>.img` released by FrodoBots); optionally include a `.sha256` checksum file with the same name (`sha256sum` output format).
3. Disconnect USB. When the device detects the image, it automatically verifies it, stages it, and reboots into the update (1–3 minutes, with no UI during this time; **do not power off**). If recording is in progress, the update waits until recording ends.
4. Track progress through events: `OTA_START`, `OTA_DEFERRED`, `OTA_STAGED`, `OTA_ENGINE_OK`, `OTA_REBOOT`, and `OTA_RESULT` after the reboot (success/failure); on failure, `OTA_FAILED` / `OTA_ENGINE_FAIL`, and the image is renamed to `*.failed`. During the update, `guard_reason=ota`.
5. After the update completes, confirm the version with `software_version` from `GET /api/v1/device`.