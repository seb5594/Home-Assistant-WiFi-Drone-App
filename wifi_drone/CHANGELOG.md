# Changelog

## 2027.1.1

- Rebuild on Home Assistant Base 2026.12.0 (Alpine 3.25), align the Python and wpa_supplicant patch pins with the Alpine package indexes, and normalize workflow and entrypoint line endings.

## 2026.11.26.1

- Fix `/bin/bash: /entrypoint.sh: Permission denied` on start: the AppArmor profile did not allow reading the entrypoint or running `/run.sh`.

## 2026.11.26

- Find WiFi App Helper by its Home Assistant host name (option `wifi_helper_host`, default `4c7fee11-wifi-helper`) instead of a pairing secret. This needs a helper with protocol 4.
- New option `record_traffic`: save everything the drone radio sends and receives as a pcap file, to find the port and framing of a camera whose video does not show up. Open it in Wireshark through the helper's optional capture feature.
- Report the recording's file name in `GET /api/v1/status` and show a refused helper request as its own connection state.
- Switch to calendar versioning.

## 0.3.2

- Log JieLi camera replies and packet counts per UDP listener when video times out.

## 0.3.1

- Support the Sky Cam CTP access version observed in a hardware capture.

## 0.3.0

- Receive the H.264 camera stream from Lewei / WiFi-720P toys over TCP and show it as MJPEG.

## 0.2.0

- Connect to a drone access point using an isolated WiFi App Helper radio lease.
- Support open networks and WPA2-Personal with a dedicated DHCP camera route.
- Add KY UFO RTSP with video heartbeats and JieLi/HF CTP with JPEG reception.
- Show the WiFi connection stage in the web view.

## 0.1.0

- Added a local bridge for RTSP and HTTP(S) camera sources.
- Added live MJPEG, JPEG snapshots, an authenticated API and a Home Assistant Ingress view.
