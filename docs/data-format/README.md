# Data format

What a recording session looks like on disk and how to read every file in it.

Planned content:

- Session directory layout and naming (`<device_id>/<date>_<time>_session<N>/`, segments)
- Camera video (MP4 / H.265), per-camera names and resolutions
- IMU, magnetometer and other sensor databases (SQLite `.db`)
- Audio (MKA, Bluetooth headset and on-board microphone) and its timestamp tags
- RoboWrist data
- Timestamps and cross-sensor alignment (monotonic clock, UTC, wrist time sync)
- Session metadata and capture metadata
- Encrypted recordings (ISO CENC) and how to decrypt them
- Format changes by firmware version
