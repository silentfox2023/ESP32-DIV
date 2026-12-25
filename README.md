<div align="center">

  <img src="https://github.com/user-attachments/assets/1f70e8ba-d8be-4889-959a-700294068a3e" alt="ESP32-DIV V2 banner" width="100%"/>

  <h1>ESP32-DIV V2</h1>

  <h3>Multi-band wireless research platform &mdash; SilentFOX Edition</h3>

  <p><strong>Firmware v1.9.9 &middot; DroneX 2.2.0 &middot; ESP32-S3</strong></p>

  <p>
    <a href="https://github.com/silentfox2023/ESP32-DIV/releases/latest"><img src="https://img.shields.io/github/v/release/silentfox2023/ESP32-DIV?color=orange&label=firmware" alt="Latest firmware release"/></a>
    <img src="https://img.shields.io/badge/hardware-ESP32--DIV%20V2%20%2F%20ESP32--S3-orange" alt="Hardware"/>
    <img src="https://img.shields.io/badge/radio-WiFi%20%7C%20BLE%20%7C%202.4GHz%20%7C%20Sub--GHz%20%7C%20IR-orange" alt="Supported radios"/>
    <img src="https://img.shields.io/badge/license-MIT-orange" alt="MIT license"/>
  </p>

  <h3><a href="https://github.com/silentfox2023/ESP32-DIV/releases/latest">Download the latest firmware</a></h3>

  <p>
    <a href="#feature-overview">Feature overview</a> &middot;
    <a href="#screenshots">Screenshots</a> &middot;
    <a href="#flashing">Flashing</a> &middot;
    <a href="#quick-start">Quick start</a>
  </p>

</div>

> **Legal notice:** ESP32-DIV is intended for **education, research, and authorized testing only**. Radio regulations differ by country. Operate only on devices, networks, and frequencies you own or have written permission to test. Unauthorized use may violate local law. You are responsible for your own compliance.

---

## Overview

ESP32-DIV V2 is a handheld multi-band wireless laboratory built around the **ESP32-S3**. It combines Wi-Fi, Bluetooth Low Energy, 2.4 GHz (nRF24), Sub-GHz (CC1101), and infrared in one touchscreen device, with optional RFID/NFC and GPS modules.

This SilentFOX edition adds a dedicated **drone Remote ID (RID)** toolchain, including support for the Chinese **GB 46750-2025** standard that became mandatory on 2026-05-01, plus the **DroneX** monitoring platform and the **HaleHound** wireless experiment suite.

- **Main processor:** ESP32-S3, 16 MB flash, 8 MB OPI PSRAM
- **Display:** 2.8-inch ILI9341 touchscreen (240 x 320) with five physical buttons
- **Radios:** Wi-Fi 2.4 GHz, BLE 5.0, 3 x nRF24, CC1101 Sub-GHz, IR transmit/receive
- **Optional:** PN532 RFID/NFC (SPI), GNSS module
- **Feedback:** 4 x WS2812 RGB LEDs, buzzer, IP5306 battery management with live voltage and charge state
- **UI languages:** English on-device UI and English DroneX Web UI (localized variants exist for some companion screens)

### DroneX and Drone highlights

- **One aircraft, one row.** RID Scanner merges the Wi-Fi and BLE sightings of the same Remote ID serial number into a single target. When both links are present, the list shows both (for example `1+3`) and the detail page shows the second link's MAC, instead of two duplicate rows.
- **Wi-Fi scanning that recovers.** After RID Spoof, or any other feature that turns Wi-Fi off, RID Scanner restarts the radio and returns to full Wi-Fi + BLE scanning instead of staying BLE-only.
- **A detail card made for field use.** Tap any target for a two-page card with the full MAC, second-link MAC, packet count, Basic ID slots, operator ID, position, altitude, speed, heading and timestamps. The centre key is `Back`; physical SELECT returns to the list without accidentally leaving the scanner.
- **Readouts that make sense.** BLE-only targets no longer show a misleading Wi-Fi channel (`CH --`), large counters switch to `9.9K`, and `ODID ... pkt` states exactly what it counts.
- **A list and a grid.** Tap the list header to switch between the list and an on-screen 2D grid that plots this page's targets by bearing, with pilot positions, the last 10 track points and a distance scale; tap a dot to open that target.
- **Link quality on the row and in the card.** Every row shows packets per second, and the detail page adds lost and re-acquired counters plus a packet-loss percentage, so an intermittent link can be told apart from a target that has left.
- **Targets that stay put.** When the target table is full the longest-unseen target is evicted instead of the new sighting being dropped, the table steps 12 → 8 → 4 under memory pressure, and the target open on the detail page is protected from eviction.
- **Demo and validation without a real drone.** RID Spoof turns one unit into 10-12 virtual aircraft broadcasting ASTM F3411, GB 46750-2025 and DJI DroneID over Wi-Fi beacons and BLE, so you can test a detector or demonstrate RID reception anywhere.
- **DroneX: continuous monitoring on device and in a browser.** DroneX runs continuous BLE + Wi-Fi Remote ID detection, tracks and alerts on targets, keeps black/white lists and SD track logs, and serves mobile `/m` and PC `/pc` dashboards over its own hotspot; the DroneRX phone app mirrors the view. Dynamic JSON streaming uses 2 KB chunks again, keeping large target and track lists responsive.

---

## What's new in v1.9.9

v1.9.9 is a feature release: a serial machine interface, a heap-watermark gate, Fox Hunt direction finding, GPX export, SD-injected portal templates, expanded DuckyScript / SD File Manager / BLE Spam / Sub-GHz / IR capabilities, WDG Wars upload and a read-only Ninebot probe.

**New features**

- **Serial machine interface (JSON telemetry + SD file pull).** In the main system the USB serial port (115200) is scriptable: `json` / `json,now` prints a one-line JSON snapshot (version, uptime, free heap, largest block, heap-gate state and counters, SD, battery), and `json,on[,<ms>]` streams it every 1–60 s (default 5 s). `export,list[/dir]` and `export,<path>` read SD files straight over serial with `[DIV-EXPORT BEGIN] … [DIV-EXPORT END] bytes=… fnv1a=…` framing (≤4 MB per file; send any byte to abort). `help` lists the full command set.
- **Heap-watermark hysteresis gate.** A 32-byte gate samples free heap and the largest contiguous block every 100 ms. It closes below 12 KB free or 5 KB max block and reopens only at 18 KB / 8 KB, so memory-hungry features are refused before they half-start instead of crashing after. Entering a WiFi / Bluetooth / 2.4 GHz / Sub-GHz feature while it is closed shows `Low heap, try later`; menu navigation and exit are always allowed. State, denial and recovery counters appear in the serial `json` snapshot.
- **Fox Hunt — single-target direction finding.** WiFi menu, second page → `Fox Hunt`. It lists nearby access points (UP/DOWN select, SELECT locks, LEFT exits/rescans); the lock screen shows one target's live RSSI as a large number with signal bars, the session PEAK, a CLOSER / FARTHER / STEADY trend and a frame counter, so you can physically walk toward a specific AP.
- **GPX track export.** The serial command `gpx [csvpath]` converts a GPS Wardriver CSV (default: newest `/wd_*.csv`) into a standard GPX 1.1 track at `/wd_gpx_<millis>.gpx` on the SD — streamed conversion, epoch-deduplicated, valid fixes only — ready to open in any mapping tool.
- **Captive Portal template from SD.** Put a UTF-8 HTML page (≤32 KB) at `SD:/captive_portal/portal.html` and the portal serves it instead of the built-in login page (streamed in 512-byte chunks; falls back to the built-in page when the file is missing, oversized, or the card is out). Credential capture works with any template: a request carrying a non-empty `username`/`password` is stored to EEPROM and appended to `captured.csv` regardless of the form's `method` or `action` path.
- **DuckyScript expansion (BLE Rubber Ducky).** The interpreter (Bluetooth → BLE Rubber Ducky, scripts from `SD:/ducky`) now supports five keyboard layouts US / DE / FR / UK / ES (switch on the Info page, remembered in `/ducky/layout.cfg`), `DEFINE` variables with `$NAME` expansion, `STRING_DELAY` / `DEFAULT_STRING_DELAY`, `ALTCODE`/`ALTCHAR` for layout-independent characters, media/consumer keys (play-pause, stop, next/prev, volume, mute, FF/REW) and more key tokens (INSERT, MENU/APP, arrows, F1–F12, CAPSLOCK) on top of the existing REM / DELAY / WAIT_FOR / STRING / ENTER set.
- **SD File Manager expansion.** Tools → SD File Manager gained a full operations menu (`Menu` button): New folder, Rename, Copy, Cut, Paste (folders included, streamed in 256-byte chunks) and Refresh, plus delete confirmation, a per-entry info page (name, type, size, path) and a clipboard line in the header. Prev/Next select, Open enters a folder; touch and D-pad both work.
- **Flipper `.sub` playback in the Sub-GHz menu.** SubGHz → Saved Profile now lists `.sub` files from `SD:/subghz` and transmits them through the device's own CC1101 path — Flipper Key and RAW_Data formats, Princeton / CAME / Nice FLO static codes and raw pulse sequences; unsupported files state why on screen. Profiles saved on the device are mirrored to `.sub` so they open in Flipper tools; the HaleHound `SubGHz Read` module plays the same file family.
- **IR `.ir` import/export.** The IR Remote browser (More → IR Remote) exchanges codes with the Flipper ecosystem: every capture saved to `SD:/ir` is mirrored as a Flipper-text `.ir`, and the save icon exports the selected `.bin` on demand; `.ir` files copied onto the card are listed and can be transmitted directly (fixed codes parsed on the fly); deleting a capture removes its mirror.
- **BLE Spam payload expansion.** BLE Spoofer (Bluetooth → BLE Spoofer) now rotates 48 payloads: the 21 Apple / Beats / Samsung / Google popups plus 25 Google Fast Pair model IDs (labelled `FP xxxxxx`) and Windows Swift Pair (`Win SwiftPair` / `MS SwiftPair`, whose advertised name is what the Windows prompt shows). Next/Prev cycle payloads (manual selection exits CHAOS), Power starts/stops advertising, Type toggles CHAOS — where Swift Pair is weighted to 25% (≈ every 17 s) and the rotation readout is a 4-second sliding window.
- **WDG Wars upload.** GPS → Wardriver → Settings page gained a `WDG` action (UP key / third touch button): it streams the newest wardrive CSV to wdgwars.pl over HTTPS (`POST /api/upload-csv` with `X-API-Key`). One-time setup on `SD:/config/wdgwars.txt`: line 1 = site API key, lines 2–3 = optional Wi-Fi SSID/password (otherwise a previously saved STA connection is reused). A contiguous-memory pre-check refuses doomed uploads, and failures distinguish `WiFi/DNS` from `TLS handshake`.
- **Ninebot probe (read-only).** Bluetooth, second page → `Ninebot`: lists nearby BLE devices (up to 16 from the scanner cache) and marks scooter candidates with `*` — Nordic UART service, or names matching ninebot / segway / scooter / m365 / mi electric. Scan reruns the normal scan, Prev/Next or a tap selects, and Link connects once, queries only the NUS service and its TX characteristic properties, then disconnects. No characteristic is ever written — it is discovery, not control.
- **On-screen self-proof counters.** Probe Request Flood (WiFi) and HaleHound Auth Flood now show `RSP: x/y`: x counts the target AP's replies to the MACs we injected, y counts any matching frames on the channel — so "no response at all" is distinguishable from "the AP ignores us" without a laptop.

**Fixes and hardening (summary)**

Wi-Fi and HaleHound tools that had silently degraded were restored — Probe Request Flood (beacon-style pacing, unique random source MACs, honest `ESP_ERR_NO_MEM` handling), HaleHound Auth Flood (per-frame random MAC, channel set once), Full Spectrum (shared-SPI convergence, `No CC1101` fallback) and BLE Jammer (radio init after bus takeover). Stability work removed the BLE Rubber Ducky exit → re-enter crash, returns ~32 KB of Wi-Fi driver memory on HaleHound Stations exit, and corrected Captive Portal credential slots (20 → 19) and empty-submission handling. Smaller fixes cover Ninebot key/touch handling, DroneX `/pc` ghost markers, Sub-GHz Replay redraw and the 2.4 GHz Spectrum page no longer booting BLE for a 2 s scan. A `VERBOSE,1` diagnostic family (`[CP]`, `[WDG]`, `[PROBE-TX]`, `[BleJammer]`, `[HH][wifi]`) was added and stays silent in release builds; the non_compat variant now builds with `CDCOnBoot=default`, and the variant table below is a three-row matrix.

## What's new in v1.9.8

**Added**

- **RID Scanner list and grid views:** tap the list header to switch to an on-screen 2D grid that plots this page's targets by bearing, with pilot positions, the last 10 track points and a distance scale; tap a dot to open that target, tap the header again to return to the list.
- **Link quality readouts:** every row shows packets per second, and the detail page adds lost and re-acquired counters plus a packet-loss percentage, so an intermittent link can be told apart from a target that has left.
- **Detail-page channel pinning:** while a target's detail page is open, about half of the scanning time sits on that target's Wi-Fi channel, so its position refreshes faster; closing the card returns to full-channel rotation.
- **A target table that keeps what matters:** when the table is full the longest-unseen target is evicted instead of the new sighting being dropped, the table steps 12 → 8 → 4 under memory pressure, and the target open on the detail page is protected.
- **BLE4 legacy and BLE5 extended advertising are labelled:** each target states which kind of BLE advertising it arrived on.

**Fixed**

- **RID frame parsing:** each information element is read with its own length, so a trailing element is no longer mistaken for an ODID payload, and DJI proprietary serial numbers are checked for printable characters so shifted frames no longer produce garbled IDs.
- **Height and speed sanity:** placeholder values a manufacturer never fills in now show `--` instead of impossible numbers such as 31767.5 m.
- **No double counting:** a frame that carries two BLE bearers at once is counted once, so packet counts and rates no longer double.
- **Honest `0x0200` statistics:** the counter is split into candidate frames and successfully parsed frames, so unrelated vendor broadcasts are no longer counted as received RID.

**Improved**

- **Lower static memory:** about 5.4 KB less is reserved across the HaleHound modules (SubGHz Read list of 16 entries, a 12-entry Flock You hit table, chunked handshake hash export), and cold-boot free heap rises by the same amount.
- **Much faster `/pc` page:** compressed from 48 KB to 17 KB (about 65% smaller) and loaded in tens of milliseconds instead of roughly 450 ms.
- **Better behaviour at low memory:** fixed-size pages give up after 200 ms per chunk instead of 1.5 s and close the connection rather than leaving a half-finished response; the history endpoint limits data in flight per connection; the target list endpoint reports lower memory per chunk and emits valid but shorter JSON instead of being cut off, and its worst-case request drops from 8.5 s to a few hundred milliseconds.
- **Always-on heap watermark:** entering and leaving a feature always prints a heap line and no longer needs `VERBOSE,1`; all other diagnostics still follow `VERBOSE,1` / `VERBOSE,0`.
- **Clear list limits:** SubGHz Read shows up to 16 files and skips over-long paths, its transmit confirmation shows up to 19 characters of the file name, and Flock You shows up to 12 hits.
- **RID Spoof default origin:** the simulated fleet now sits near 26.583936, 106.712248 with the drone-to-pilot geometry unchanged, and the DroneX simulator start point moves east with it.

## What's new in v1.9.7

**Added**

- **HaleHound Flock You:** passive identification of Flock Safety cameras, Raven acoustic sensors and related hardware from their Bluetooth advertisements. Device name, vendor registration number, vendor identification and service identifiers are scored as separate evidence, and the list shows which one matched. The module never connects to or writes to a target, and refuses to start when free memory is too low.
- **HaleHound BLE Beacon:** iBeacon, Eddystone-UID and Eddystone-URL presets with fixed parameters and a fixed advertising interval; the page shows live state, elapsed time and an estimate of broadcasts sent, advertising stops on exit, and the module refuses to start when free memory is too low.
- **HaleHound SubGHz Read:** plays Flipper-format Sub-GHz files from the SD card, including raw pulse sequences and Princeton / CAME / Nice FLO fixed codes; unsupported file types, frequencies and modulations are stated on screen instead of failing silently.
- **Airoha Race link key and flash paging:** the read-only session now also reads the link key and browses flash one page at a time with up/down paging; all-zero and all-FF keys are rejected instead of being shown as valid.

**Fixed**

- **EAPOL PMKID and hash export:** the PMKID field length is parsed correctly, all-zero and all-FF placeholder PMKIDs are dropped instead of being written as valid hashes, the list marks a session whose PMKID is invalid, and a handshake hash is skipped when its random value or integrity check value is all zero.
- **SubGHz Read list and key bar:** the repeat-count label is no longer truncated after returning from another screen, duplicate entries and false truncation notices are gone, and the folder scan can no longer stall on an odd card or directory.

**Improved**

- **Wi-Fi driver memory returned on exit:** leaving HaleHound reclaims Wi-Fi driver memory only when the driver was started by this visit, no STA connection is active and no hotspot is running, and the result is confirmed by a memory delta. AP and Captive Portal scenarios are unaffected.
- **Packet Monitor degradation notice:** when the capture pool falls back from ten to six slots, entering the feature now reports the slot count and the reason (low free-memory headroom or failed allocation), and capture continues after confirmation.
- **SubGHz Read file origin:** files are merged from three folders without duplicates and tagged with their origin in the list, the detail page and the transmit page.
- **Flock You diagnostics:** per-device diagnostics follow the shared `VERBOSE` switch and are off by default in release builds.

## Earlier changes (v1.9.7)

**Fixed**

- **Battery gauge stability:** reading the battery gauge could occasionally reboot the device while other features were running. Battery percentage and charge state now stay stable during long sessions.
- **Status bar:** battery, charge state, Wi-Fi/BLE activity, SD and GPS indicators now keep updating reliably while the screen is otherwise idle.
- **Replay Attack saving:** a capture that was not decoded no longer blocks the save flow.

**Added**

- **Save raw Sub-GHz signals:** Replay Attack can now store undecoded/raw captures. The naming screen states that the signal is raw, the saved profile uses a `RAW-` prefix, and the result is marked `RAW / undecoded signal`.
- **Clone SSID captive page:** joining the cloned open network now opens a simple local page automatically, and `192.168.4.1` opens the same page in a browser.
- **Serial command help:** `HELP` (or `?`) now lists the full command set by category, including `VERBOSE,1` / `VERBOSE,0` to turn detailed diagnostics on or off at runtime.

**Improved**

- **Proto Kill settings:** `UP` / `DOWN` select a row, `LEFT` / `RIGHT` adjust the value, and the centre key saves and exits. `RESET DEF` restores the defaults and then saves and exits.
- **AirTag Sniffer:** `UP` / `DOWN` scroll the hit list without wrapping, `LEFT` starts or stops scanning, and `RIGHT` clears the list. The touch bar shows the same actions.
- **Replay Hunt:** a valid decode is now required only when a protocol preset is explicitly selected; other captures can be saved as raw profiles.
- **Wi-Fi tool hand-over:** leaving the cloned AP releases its local web and DNS ports so the next Wi-Fi tool or DroneX can start cleanly.

---

## Feature overview

| Menu | Capabilities |
| --- | --- |
| **WiFi** | Packet Monitor, Wi-Fi Scanner, Beacon Spammer, WiFi Deauther (target action panel), Deauth Detector, Captive Portal, Probe Flood, Hidden SSID Revealer, WPS Scanner, ARP Scanner, Karma Attack (portal with credential capture) |
| **2.4GHz** | 2.4 GHz Scanner (three radios in parallel, WIDE/ZOOM spectrum views), 2.4 GHz Watchdog, Proto Kill (with persisted parameter page), ESB Sniffer, ESB Replay, MouseJack Scan, MouseJack Inject |
| **Bluetooth** | BLE Scanner, BLE Sniffer, BLE Spoofer (single identity / CHAOS rotation), Sour Apple, BLE Jammer, BLE Rubber Ducky, AirTag Spoofer, AirTag Sniffer, Skimmer Detect |
| **SubGHz** | Replay Attack (REPLAY HUNT presets), Sub-GHz Jammer, Saved Profiles, De Bruijn / Brute Force, Jamming Detector (Sentinel patrol + alerts) |
| **More** | IR remote tools, RFID/NFC (8 tools), GPS tools, **Drone** submenu (4 tools), HaleHound (20 modules) |
| **DroneX** | Continuous BLE + Wi-Fi Remote ID detection, target tracking, alerts, black/white lists, SD track logs, browser dashboard (mobile `/m` and PC `/pc` layouts), and the DroneRX phone app |
| **Tools** | Serial Monitor, Update Firmware (Web OTA / SD), Touch Calibrate, SD File Manager, DEV Info |
| **Settings / About** | Theme, brightness, five NeoPixel effects with three brightness levels, Idle AutoScan, persistent settings, version and credits |

### Drone Remote ID

| Tool | Location | Purpose | Access |
| --- | --- | --- | --- |
| **RID Scanner** | More > Drone | Fast, zero-configuration RID detection over Wi-Fi channels 1-13 and BLE; merges Wi-Fi and BLE sightings of the same aircraft into one target and shows both links, with list and 2D grid views, packet rate, packet-loss and detail-page channel pinning | No license required |
| **RID Spoof** | More > Drone | Multi-protocol RID transmitter simulating up to 12 drones for detector validation and demos | No license required |
| **Drone Deauth** | More > Drone | Selective deauthentication against Wi-Fi drone control links | No license required |
| **Drone Jelly** | More > Drone | 2.4 GHz carrier / sweep confined to 2400-2525 MHz | No license required |
| **DroneX** | Main menu | Flagship continuous detection and management platform | Paid ECDSA license |

All RID tools decode **ASTM F3411**, **GB 46750-2025**, and **DJI proprietary DroneID**, covering current DJI models, older DJI aircraft, and other compliant manufacturers.

### HaleHound

HaleHound bundles 20 wireless experiment modules behind a single menu: Radio Test, IOT Recon, Deauther & EAPOL, Auth Flood, WiFi Stations, WiFi Beacon, KARR, Flock You, Predator, WhisperPair, Airoha Race, SkeletonKey, AirTag Scream, Guardian, Spectrum, Probe Sniffer, Full Spectrum, BLE Beacon, SubGHz Read, and RFID Classic.

> **HaleHound is restricted to devices manufactured by Cirket.** The entry is gated by the device MAC whitelist in `rid_feature_lock.h`; on any other unit the menu only shows a licence notice and no module is loaded.

---

## Screenshots

### Main menu

<img src="docs/images/menu-main.jpg" alt="ESP32-DIV V2 main menu with WiFi, 2.4GHz, Bluetooth, SubGHz, More, DroneX, Tools, Settings and About tiles" width="420"/>

*Main menu of the current firmware. DroneX occupies the second row, third tile; Drone and HaleHound are reached from the More menu.*

### More menu

<img src="docs/images/menu-more.jpg" alt="More menu with IR Remote, RFID/NFC, GPS, Drone, HaleHound and Main Menu tiles" width="420"/>

*More menu: IR Remote, RFID/NFC, GPS, Drone, HaleHound, and a Main Menu shortcut. The Drone submenu opens directly on every device; HaleHound remains gated by the device MAC whitelist.*

### Tools menu

<img src="docs/images/menu-tools.jpg" alt="Tools menu showing Serial Monitor, Update Firmware, Touch Calibrate and SD File Manager" width="420"/>

*Tools menu: serial monitor, firmware update, touch calibration, Device Info, and the SD card file manager.*

### Settings

<img src="docs/images/menu-settings.jpg" alt="Settings screen with Brightness 87, Dark theme, Cyan accent, Marquee LED mode, Low LED brightness and Idle AutoScan ON" width="420"/>

*Settings: brightness, Dark/Light theme, accent colour, LED mode and brightness, and the Idle AutoScan switch (row 6). Back / Save / Reboot are on the touch bar.*

### HaleHound module list

<img src="docs/images/feature-halehound.jpg" alt="HaleHound menu bundling 20 wireless experiment modules" width="420"/>

*HaleHound bundles 20 wireless experiment modules behind a single menu: hardware and environment checks (Radio Test, IOT Recon), BLE discovery and analysis (Predator, WhisperPair, Airoha Race, SkeletonKey, AirTag Scream, Flock You, BLE Beacon), passive monitoring (Guardian, 2.4GHz Spectrum, Spectrum, Full Spectrum, Probe Sniffer), Wi-Fi attack and capture (Deauther & EAPOL, Auth Flood, WiFi Stations, WiFi Beacon, KARR), Sub-GHz playback (SubGHz Read), and RFID (RFID Classic). Next / Prev / Page move between the pages; Open launches the selected module.*

### Predator

<img src="docs/images/feature-predator.jpg" alt="Predator BLE device scanner listing nearby advertisers with name, address, category tag and RSSI" width="420"/>

*Predator scans nearby BLE advertisers and lists each device with its name, address, category tag and RSSI. Back / Next / View / Prev / Scan are on the touch bar for browsing and rescanning.*

### Full Spectrum

<img src="docs/images/feature-full-spectrum.jpg" alt="Full Spectrum multi-band activity view for Wi-Fi, 2.4 GHz and Sub-GHz with a jamming indication" width="420"/>

*Full Spectrum aggregates Wi-Fi, 2.4 GHz and Sub-GHz activity in one view, with per-band bars for relative load and peak readings for the dominant frequency. It raises a jamming banner when the combined energy is abnormal. Sampling is time-sliced rather than simultaneous, so very short pulses can be missed between polls.*

### EAPOL Capture

<img src="docs/images/feature-eapol-capture.jpg" alt="EAPOL Capture screen with AP SilentFOX, BSSID, TX paused state, EAPOL 118 and Full HS 2/2" width="420"/>

*EAPOL Capture tracks WPA handshakes for the selected AP. The header shows AP, BSSID and channel (`CH 1`) plus the state (`TX paused`, `UP=Burst`); the body shows the EAPOL frame count, `Full HS 2/2`, and per-client message counters. `UP = Burst`, `RIGHT = Save PCAP` and `CENTER = Back to list`, mirrored by the Back / Burst / Save touch buttons.*

### Deauther & EAPOL

<img src="docs/images/feature-eapol-page.jpg" alt="EAPOL page of the HaleHound Deauther and EAPOL module" width="420"/>

*The EAPOL page under HaleHound > Deauther & EAPOL shows the handshake capture state for the selected target and lets you save captured frames as PCAP.*

### AirTag Scream

<img src="docs/images/feature-scream.jpg" alt="AirTag Scream BLE name and payload rotation screen showing names, cycle time and transmit counters" width="420"/>

*AirTag Scream rotates BLE advertisement payloads and device names (8 names, 40 ms cycle). It does not perform MAC flooding and cannot make nearby AirTags play a sound.*

### Guardian

<img src="docs/images/feature-guardian.jpg" alt="Guardian passive monitoring screen showing frame counters, deauthentication counts and alert state" width="420"/>

*Guardian learns a per-channel baseline and flags management-frame anomalies against it. It is receive-only.*

### Spectrum

<img src="docs/images/feature-spectrum.jpg" alt="Spectrum view showing Wi-Fi frame activity per channel and BLE advertiser count" width="420"/>

*Spectrum sweeps channels 1-13 and charts the number of 802.11 frames per channel, plus nearby BLE advertisers.*

### Radio Test

<img src="docs/images/feature-radio-test.jpg" alt="Radio Test screen checking three nRF24 modules, CC1101, PN532 and GPS" width="420"/>

*Radio Test verifies the three nRF24 modules, CC1101, PN532, and GPS in one pass. Missing modules report NO FIX or FAIL without blocking the rest of the firmware.*

### HaleHound Stations Scanner

<img src="docs/images/feature-halehound-stations.jpg" alt="HaleHound Stations scanner listing connected clients with MAC, RSSI, access point and per-client frame counts" width="420"/>

*Stations lists associated clients with their MAC, RSSI, and parent access point. The header shows the total client count and the active channel mode, a pinned row is marked `[>]`, and the footer reports the current scan channel and total stations. Back / Next / Info / Prev / Stop are on the touch bar.*

### Proto Kill parameter page

<img src="docs/images/feature-proto-kill-set.jpg" alt="Proto Kill SET page with POWER, MOD, DATA RATE, DWELL, GFSK LEN and RESET DEF rows plus the key hints U/D move, L/R adjust and SEL confirm/save/exit" width="420"/>

*Proto Kill / SET configuration page. POWER is shown in dBm, followed by MOD (CW), DATA RATE (1M), DWELL (MAX), GFSK LEN (24 B) and RESET DEF (OK). The footer documents the v1.9.8 key map: `U/D move` and `L/R adjust` change the selected row, while `SEL confirm/save/exit` stores the settings.*

### Replay Hunt (Sub-GHz)

<img src="docs/images/feature-replay-hunt.jpg" alt="Replay Hunt screen with a 1/15 counter and named Sub-GHz captures such as Rolling Code, RF600-FM, Gate-Garage433 and Car-Alarm433" width="420"/>

*Replay Hunt lists saved Sub-GHz captures with a preset name, frequency and tag. The `1/15` header counts the stored entries; the first row is Rolling Code 433.98 tagged `OOK grab <NR replay>`, followed by RF600-FM, Gate-Garage433, Car-Alarm433 and further 433 MHz and 868 MHz captures. `UP/DN move`, `RIGHT=Sel`, `LEFT=Back`.*

### BLE Rubber Ducky

<img src="docs/images/feature-ble-rubber-ducky.jpg" alt="BLE Rubber Ducky Bluetooth keyboard emulation with Ducky Script payloads loaded from SD" width="420"/>

*BLE Rubber Ducky emulates a Bluetooth keyboard and runs Ducky Script payloads loaded from the SD card. The list shows scripts such as Chrome open url, Chrome search, Dialer digits and Type only url. Double-tap executes a script, and Exit / Next / Open / Prev / Reload browse, open or reload the list.*

### HaleHound Stations detail

<img src="docs/images/feature-halehound-station-detail.jpg" alt="Stations detail page with STATION INFO GOOD, MAC, AP vendor, RSSI, channel, frames, AP BSSID, TX counters and CLOSE/STOP/PIN/AP FLT buttons" width="420"/>

*Opening a Stations row shows STATION INFO: MAC, AP/vendor, RSSI, channel, frame count, seen time, parent AP BSSID, association reason, and TX ok/fail counters. CLOSE, STOP, PIN and AP FLT are available in the panel; the footer reports the ATK channel and TX count.*

### Auth Flood

<img src="docs/images/feature-auth-flood.jpg" alt="Auth Flood screen showing target AP, BSSID, virtual station count and transmit statistics" width="420"/>

*Auth Flood target selection. All offensive modules are restricted to authorized testing.*

### 2.4 GHz Scanner

<img src="docs/images/feature-24ghz-scanner.jpg" alt="2.4 GHz Scanner RF status panel with peak frequency, mapped Wi-Fi channel, activity and a 2.400-2.500 GHz spectrum chart" width="420"/>

*2.4 GHz Scanner. The RF Status panel shows the peak frequency, the matching Wi-Fi channel, signal strength, the number of active channels, the configured range (2.4-2.483 GHz, 128 channels), and the monitoring state; the spectrum chart spans 2.400-2.500 GHz. Cal / Scan / Exit are on the touch bar.*

### More > Drone submenu

<img src="docs/images/menu-drone.jpg" alt="More > Drone submenu with RID Scanner, RID Spoof, Drone Deauth and Drone Jelly" width="420"/>

*More > Drone submenu: RID Scanner, RID Spoof, Drone Deauth and Drone Jelly. All four open directly on every device; this layer no longer requires a device license.*

### Drone RID Scan

<img src="docs/images/feature-rid-scan.jpg" alt="RID Scan dual-band page with WIFI, AUTO and Channle selectors, counters and an identity list showing MAC, RSSI and channel" width="420"/>

*RID Scan detects Remote ID broadcasts over Wi-Fi and BLE. The header offers WIFI / AUTO / Channle selection and reports the packet count; the identity list shows each target's MAC, RSSI and channel. Ch- / Lock / Exit / Page / Ch+ are on the touch bar.*

### Drone Deauth

<img src="docs/images/feature-drone-deauth.jpg" alt="Drone Deauth page for selective deauthentication of Wi-Fi drone control links" width="420"/>

*Drone Deauth listens for Wi-Fi drone control links and lists SSID or RID targets with RSSI and channel. The header reports the number of drones and links found, the current channel and the TX rate. `SELECT/tap=arm` and `RIGHT=ATK` are shown above the Back / Next / Pin / Prev / ATK tabs. It opens without a device license; use it only against links you are authorized to test.*

### Drone Jelly

<img src="docs/images/feature-Drone-Jelly.jpg" alt="Three NRF24 modules transmit continuous carriers on 2.4 GHz while hopping channels rapidly" width="420"/>

*built for testing drone links under heavy interference.*

### Drone on-device RID Spoof

<img src="docs/images/feature-RID-SPOOF.jpg" alt="Turns the device into a virtual drone signal source: by default it simulates 10 distinct drone identities at once, up to 12, broadcasting standard Remote ID data over Wi-Fi beacons and BLE advertisements." width="420"/>

*A single unit is enough to test, validate and demo any RID detection system — no real drone required.*

### DroneX on-device RID detector

<img src="docs/images/feature-rid-detector.jpg" alt="DroneX RID Detector screen listing detected DJI Mavic targets with distance and signal strength" width="420"/>

*DroneX RID Detector showing multiple DJI targets, distance, and RSSI. Scan, Setup, Info, Sim, and Atk tabs are available at the bottom.*

### DroneX Attack tab

<img src="docs/images/feature-dronex-attack.jpg" alt="DroneX Attack tab in Idle state with Scan ON, listing AP and client targets with channel and RSSI and the hint Tap=Select Double-tap=Attack/Stop" width="420"/>

*The DroneX Attack tab lists nearby access points and clients with type, SSID or MAC, channel and RSSI while `Scan ON` and the `Idle` state are shown in the header. A row is highlighted for selection; `Tap=Select` and `Double-tap=Attack/Stop` drive the list, and Prev / Next page through the results.*

### DroneX Info page

<img src="docs/images/feature-dronex-info.jpg" alt="DroneX Info page with uptime, free memory, client count, RX statistics, version v2.2.0, RID priority all-ch and AP address 192.168.4.1" width="420"/>

*The DroneX Info page reports uptime, free memory and client count, then RX statistics for BLE advertisements, RID messages, Wi-Fi RID and live targets. The footer shows the firmware version and device ID, the hotspot address and the home state. Scan / Setup / Info / Sim / Atk are at the bottom, and Exit DIV returns to ESP32-DIV.*

### DroneX Web UI

<img src="docs/images/feature-dronerx-webui.jpg" alt="DroneX device info page next to a phone browser showing detected drone targets" width="420"/>

*The DroneX browser dashboard on a phone displays tracked targets, serial numbers, altitude, speed, and pilot position. The device keeps a local info page with heap, uptime, and packet counters.*

### DroneX PC management UI

<img src="docs/images/feature-dronerx-pc-webui.jpg" alt="DroneX PC management UI with electronic fence controls, black/white list editor, live target monitor and trajectory control" width="420"/>

*The `/pc` layout adds an electronic fence anchored to a centre point, a black/white list editor that accepts one prefix per line, a live target monitor (model / serial / distance / altitude / speed / list), and a trajectory control panel with a circling mode and cluster auto-simulation.*

### DroneX tactical map

<img src="docs/images/feature-dronerx-map.jpg" alt="DroneX browser tactical map showing relative drone and pilot positions around the observer" width="420"/>

*The tactical map plots aircraft, pilots, and the observer. It falls back to an offline tactical view when map tiles cannot be loaded.*

### DroneX Phone APP (DroneRXApp)

<img src="docs/images/feature-dronerx-app.jpg" alt="DroneRX phone app showing live decode counters, a map with aircraft, remote controller and observer markers, and observer coordinates" width="420"/>

*The DroneRX phone app mirrors the device view: live counters for tracked targets, RID, BLE, Wi-Fi, DJI, and the current listener window; target, history, and simulation tabs; and standard / satellite / tactical map layers. Aircraft, remote controllers/pilots, and the observer point use distinct markers (hollow aircraft markers mean the target is on the ground). Tiles load over the phone network with WGS84 to GCJ02 correction, and the app falls back to the offline tactical map when offline.*

### DroneX Activation lock screen

<img src="docs/images/feature-dronerx-lock.jpg" alt="DroneX license lock screen showing the device MAC, the three activation methods and the auto-return countdown" width="420"/>

*When no DroneX license is present, the lock screen shows the device MAC and the three activation methods (web, SD card, serial). The unit returns to ESP32-DIV after five minutes, or immediately on a long SELECT press.*

---

## Hardware

### Specifications

| Item | Specification |
| --- | --- |
| MCU | ESP32-S3, dual-core, 240 MHz |
| Flash / PSRAM | 16 MB flash, 8 MB OPI PSRAM |
| Display | 2.8-inch ILI9341 TFT, 240 x 320, SPI |
| Touch | XPT2046 resistive touch controller |
| Wi-Fi | 2.4 GHz 802.11 b/g/n |
| Bluetooth | BLE 5.0 |
| 2.4 GHz | 3 x nRF24L01 modules |
| Sub-GHz | CC1101 transceiver |
| Infrared | IR receiver and IR transmitter, 38 kHz carrier |
| Optional | PN532 RFID/NFC over SPI, GNSS module |
| Storage | microSD card slot (FAT32) |
| Feedback | 4 x WS2812 RGB LEDs, buzzer |
| Power | IP5306 management IC at I2C address 0x75, 5 V / 2 A input or internal battery |
| Buttons | 5 keys through a PCF8574 I2C expander |
| Serial | USB CDC/JTAG at 115200 bps |

### Pin map

**Display and touch (HSPI / SPI3)**

| Signal | GPIO |
| --- | --- |
| TFT_MOSI | 35 |
| TFT_MISO | 37 |
| TFT_SCLK | 36 |
| TFT_CS | 17 |
| TFT_DC | 16 |
| Backlight | 7 (LEDC channel 0) |
| Touch CS | 18 |

**Shared SPI bus (FSPI / SPI2) for microSD, CC1101, and nRF24**

| Signal | GPIO |
| --- | --- |
| Shared SCK | 12 |
| Shared MISO | 13 |
| Shared MOSI | 11 |
| microSD CS | 10 |
| microSD card detect | 38 |
| CC1101 CS | 5 |
| nRF24 #1 | CE 15, CSN 4 |
| nRF24 #2 | CE 47, CSN 48 |
| nRF24 #3 | CE 14, CSN 21 |

**I2C bus**

| Device | Address | Pins |
| --- | --- | --- |
| IP5306 power management | 0x75 | SDA 8, SCL 9 |
| PCF8574 button expander | 0x20-0x27 (auto-detect) | SDA 8, SCL 9 |

**Buttons, IR, and indicators**

| Function | GPIO / bit |
| --- | --- |
| Button UP | PCF8574 bit 7 |
| Button DOWN | PCF8574 bit 5 |
| Button LEFT | PCF8574 bit 3 |
| Button RIGHT | PCF8574 bit 4 |
| Button SELECT | PCF8574 bit 6 |
| IR receiver | 21 |
| IR transmitter | 14 |
| Buzzer | 2 |
| NeoPixel data | 1 (4 LEDs) |
| USB D- / D+ | 19 / 20 |
| BOOT | 0 |

> Pin assignments are compile-time macros and can be overridden for custom boards. The V2 display is mounted 180 degrees rotated, so the firmware uses rotation 2.

---

## Menus and modules

### WiFi

| Tool | Description |
| --- | --- |
| Packet Monitor | Real-time channel waterfall across all 14 channels, optional PCAP logging to SD; the capture pool is allocated on demand in two tiers (10 slots, or 6 when post-allocation heap headroom is insufficient), and a degraded pool is announced on entry |
| Wi-Fi Scanner | Lists nearby access points with SSID, channel, RSSI, and security details |
| Beacon Spammer | Broadcasts forged SSIDs, either custom or randomized |
| WiFi Deauther | Sends deauthentication and disassociation frames to selected, authorized targets; a target action panel adds Deauth / Clone SSID (open AP) / Details; idle channel re-checks use a single-channel fast probe before falling back to a full scan |
| Deauth Detector | Passive detection of deauthentication attacks |
| Captive Portal | Soft AP with captive DNS and a web server, supporting SSID cloning |
| Probe Sniffer | Collects probe requests with a source-MAC table, Dev / SSID / P counters, and one-tap Evil Twin cloning of the selected SSID |
| Probe Flood | Floods probe requests to stress-test access point discovery |
| Hidden SSID Revealer | Forces hidden networks to expose their SSID |
| WPS Scanner | Identifies access points with WPS enabled |
| ARP Scanner | Maps IP and MAC addresses of devices on a joined network |
| Karma Attack | Learns SSIDs from probe requests and impersonates them to demonstrate auto-connect risks |

**Karma Attack notes:** the sniffer captures probe requests, stores up to 32 learned SSIDs, transmits beacons every 15 ms, switches the SoftAP to the most active SSID every 2.5 seconds, and redirects clients to a captive portal. Channel hopping runs every 800 ms. The portal now serves a sign-in page and stores submitted username / password / SSID pairs in EEPROM (up to 20 entries). The firmware does not send deauthentication frames to the real access point.

**Probe Sniffer notes:** entering the feature pauses background radio tasks and saves any existing SoftAP configuration. The Evil Twin clone copies the SSID only, not the key. On exit the saved AP is restored, or the radio is switched off if there was no AP session before entry.

**WiFi Deauther notes:** while idle, the target AP channel is re-checked every 15 seconds. The check first probes only the recorded channel (blocking, 60-120 ms residency, about 0.4 s per check) and falls back to a full scan only on a miss; a confirmed channel is written back to the AP record. This removes the periodic 8-10 s main-loop freeze. If the router changes channel between two checks, deauth keeps going to the old channel for up to 15 seconds until the next check corrects it.

**Packet Monitor notes:** the PCAP pool is allocated on entry. The 10-slot tier (23,620 B) is used only when free heap and the largest free block both stay at or above 24 KB after allocation; otherwise it degrades to 6 slots (14,172 B) with an 8 KB floor, and a one-time popup on entry states the degraded slot count and whether the cause was low headroom or a failed allocation — capture continues after confirmation. If neither tier fits, a popup reports the minimum requirement and Packet Monitor exits instead of starting a half-initialised capture. About 29% of capture slots are dropped on SD writes because the card cannot keep up; the waterfall is unaffected.

### Bluetooth

| Tool | Description |
| --- | --- |
| BLE Scanner | Discovers visible and hidden BLE devices |
| BLE Sniffer | Tracks MAC address, RSSI, packet count, and last-seen time |
| BLE Spoofer | Broadcasts custom BLE advertisements; a status-bar mode key switches between a single identity and CHAOS rotation (payload and random static address every 0.8-1.5 s) |
| Sour Apple | Emulates Apple-style BLE advertisements and popups |
| BLE Jammer | Disrupts BLE and classic Bluetooth channels |
| BLE Rubber Ducky | Acts as a BLE HID keyboard and runs scripts from `/ducky` on SD |
| AirTag Spoofer | Broadcasts AirTag-style advertisements for Find My research |
| AirTag Sniffer | Detects nearby AirTag-like trackers; the MAC column shows a derived pseudo-address (`~XX:XX:XX:XX`) so identities sharing one BLE address stay distinct |
| Skimmer Detect | Matches BLE signatures associated with known card skimmers |

**BLE Rubber Ducky:** create `/ducky/` on a FAT32 microSD card, place `.txt` scripts inside, insert the card, select a script, and run it with the target cursor in a text field you control.

### 2.4 GHz (nRF24)

| Tool | Description |
| --- | --- |
| 2.4 GHz Scanner | Scans 128 channels and visualizes activity beyond Wi-Fi (Zigbee, proprietary remotes), with WIDE (126-channel panorama) and ZOOM (2400-2484 MHz) spectrum views |
| 2.4 GHz Watchdog | 128-channel RPD watchdog with a 200 ms window; CLEAR → WATCH at 30% duty, JAMMED at 60% for 2 s, clears below 40% for 2 s |
| Proto Kill | Transmits disruptive 2.4 GHz waveforms against Zigbee and neighboring ISM traffic; the on-device parameter page sets POWER / MOD / DATA RATE / DWELL / GFSK LEN and persists them across reboots |
| ESB Sniffer | Passively captures Enhanced ShockBurst packets |
| ESB Replay | Replays captured ESB packets |
| MouseJack Scan | Detects wireless mice and keyboards vulnerable to MouseJack |
| MouseJack Inject | Injects test keystrokes into vulnerable receivers you own |

The nRF24 and CC1101 paths share the FSPI bus with the SD card, so the firmware performs explicit chip-select arbitration before every transfer. The 2.4 GHz Scanner performs a full SPI lifecycle handover on entry, so it works immediately after a cold boot without visiting another radio feature first.

Since v1.9.2 the 2.4 GHz Scanner uses all three nRF24 modules at the same time, each listening on a different channel with an equal 154 µs window and rotating channel groups every round; measured coverage is about 1.4× the older single-module sweep with unchanged sensitivity. One failed module is dropped and the scanner falls back to module #3 alone. Entry forces Wi-Fi off (about 31.6 KB released) and stops BLE scanning and advertising; Wi-Fi is not restored automatically afterwards, so a later Wi-Fi feature has to initialise it again. Per-frame `[Scan]` debug output was removed.

### Sub-GHz (CC1101)

| Tool | Description |
| --- | --- |
| Replay Attack | Learns and replays fixed-code remote controls; REPLAY HUNT adds seven capture presets (Rolling Code, RF600-FM, Gate-Garage433, Car-Alarm 433, Garage-Car 315, Fixed Code, Wide Recon) |
| Sub-GHz Jammer | Transmits continuous or swept carriers across Sub-GHz ISM bands |
| Saved Profiles | Browses, loads, and transmits previously captured signals |
| De Bruijn / Brute Force | Iterates fixed-code space using a De Bruijn sequence |
| Jamming Detector | Receive-only monitoring for jamming and abnormal noise, with Sentinel patrol over 300-925 MHz and an alerts panel |

Replay Attack and Saved Profiles support all five CC1101 modulations: **2-FSK, GFSK, ASK/OOK, 4-FSK, and MSK**. A valid capture triggers a short buzzer confirmation (2000 Hz for RSSI events, 2600 Hz for DECODE events, 70 ms). Invalid or noisy signals are filtered before they can be saved or transmitted, and CC1101 communication has timeout protection so a missing module cannot hang the boot process.

**Raw replay criteria:** raw waveforms are validated on a 25 us pulse-width histogram. In addition to the top three bins, each bin's +/-1 neighbours are counted, so jitter that splits one pulse across two adjacent bins no longer rejects a valid capture; the capture must still reach 60% coverage with the top bin at 20% or more. Raw capture now runs up to six 400 ms slices and stops at the first slice with 32 or more edges. Capture and criteria were verified against a real 315 MHz short-press remote (Garage-Car 315 preset): the first 400 ms slice hit with `edges=78 changes=78`, shape `n=78 m=57 avg=360 top=87:22%/37:21%/137:10% cov=68% top1=22% ok=1`, so the remaining slices were skipped. The captured waveform could not be replayed end-to-end because the target is a 2014 BMW 5-series rolling-code key, which is mechanically non-replayable; target-side replay with fixed-code (garage / rolling-shutter) remotes is deferred to a later release.

### More

**Infrared**

| Tool | Description |
| --- | --- |
| IR Record | Learns IR remote buttons (air conditioners, TVs, and similar) |
| IR Saved Profiles | Reloads and replays saved IR captures |
| Universal Controller | Built-in brand code library with favorites |

IR captures and profiles are stored on the microSD card under `/ir/` and `/ir_profiles.json`. IR learning and replay require an inserted card.

**RFID / NFC (optional PN532, SPI)**

Eight tools are available: Card Reader, Card Clone, Dump, Decode Access, Erase, Jam Reader, Tag Disrupt, and Disrupt Emulate. Card Reader reports the UID and tag type (for example ISO14443A). Use only on tags you own. Avoid hot-plugging the microSD card during an RFID session because PN532 and the card slot may share the SPI bus.

**GPS (optional)**

| Tool | Description |
| --- | --- |
| GPS Wardriver | Logs GNSS position together with Wi-Fi and BLE observations to SD |
| Satellite Scanner | Displays satellites in view, signal strength, and fix diagnostics |

Satellite Scanner allocates a full-screen off-screen buffer of about 143 KB. If memory is fragmented after other radio features, it automatically falls back to direct rendering instead of failing.

**Drone (More > Drone)**

| Tool | Description |
| --- | --- |
| RID Scanner | Fast drone RID scanner over Wi-Fi channels 1-13 and BLE, with a list / grid switch, packet rate and packet-loss readouts, and detail-page channel pinning |
| RID Spoof | Multi-protocol RID transmitter simulating up to 12 aircraft |
| Drone Deauth | Passive drone-link identification followed by selective deauthentication of the Wi-Fi control link |
| Drone Jelly | 2.4 GHz carrier or sweep limited to 2400-2525 MHz, aimed at drone control and video links |

The **More > Drone** layer performs no device authorization check: it opens on every device, and the individual tools inside it are not checked. **More > HaleHound** remains gated by the device MAC whitelist.

**Drone Deauth** identifies targets passively from Wi-Fi management frames: Wi-Fi Remote ID vendor IEs (ASTM F3411 / GB 46750 OUI `FA:0B:BC` and `90:3A:E6`), DJI DroneID vendor IE OUI `26:37:12`, NAN / Public Action RID broadcasts, and — as weak evidence only — beacon SSIDs matching drone prefixes such as `DJI-`, `TELLO-`, or `MAVIC-`. When a client (phone or controller app) is observed associated with the target, three out of four frames are sent directly to it; otherwise all frames are broadcast. This only affects 802.11 links such as a drone's own access point. It has no effect on OcuSync / Lightbridge or other proprietary frequency-hopping links, and it cannot reach 5 GHz.

**Drone Jelly** offers two modes over the three nRF24 modules, which transmit on the same channel for higher combined output: **BARRAGE** covers channels 0-125 (2400-2525 MHz) and **FOCUS** covers channels 20-80 (2420-2480 MHz), where drone control and video links are most concentrated. It refuses to start while another nRF24 feature still owns the shared SPI bus and shows `BUS BUSY` instead.

### DroneX

See [DroneX and Remote ID](#dronex-and-remote-id).

### Tools

| Tool | Description |
| --- | --- |
| Serial Monitor | Mirrors serial output on the TFT at 115200 bps |
| Update Firmware | Web OTA and microSD firmware update entry points |
| Touch Calibrate | Four-corner XPT2046 calibration |
| SD File Manager | Browse, open, and manage files on the microSD card |
| DEV Info | Device, version, chip, CPU, flash, PSRAM, free heap, MAC, uptime, and project links |

The two RID tools previously listed here now live in **More > Drone**.

### Settings and About

Settings covers theme colors, display brightness, NeoPixel effects, Idle AutoScan (row 6), and saving the configuration. The NeoPixel section offers five effects — solid, breath, off, marquee, and blink — plus three brightness levels (low, medium, high). Solid, breath, and blink follow the accent color; the marquee completes one lap in 300 ms. Settings are written to NVS namespace `esp32div` first and mirrored to `/config/settings.json` on SD when a card is present, so settings survive power loss even without a card. LittleFS is not used.

About shows the firmware version, build information, and project credits.

---

## DroneX and Remote ID

DroneX is the flagship continuous monitoring platform. It performs time-sliced BLE and Wi-Fi Remote ID detection, merges observations into stable targets, and provides on-device and browser-based management. A consolidated guide for DroneX and the **More > Drone** tools is in [Drone_Feature.md](Drone_Feature.md).

### Entry and exit

- Select the **DroneX** tile on the main menu. The firmware stores DroneX as the boot system and reboots into it; there is no in-place return to the main menu.
- Leave DroneX from **Info > Exit DIV**, or hold **SELECT** for 1.5 seconds. The device reboots back into ESP32-DIV.
- If the DroneX license is missing, the lock screen is shown instead. It returns to ESP32-DIV after 5 minutes, or immediately on a long SELECT press.

### Detection

- Decodes **ASTM F3411**, **GB 46750-2025**, and **DJI proprietary DroneID**
- Displays serial number, operator registration number, position, altitude, horizontal and vertical speed, heading, and pilot location
- Merges BLE and Wi-Fi observations of the same aircraft by Remote ID serial number
- Keeps up to 6 live targets; the Scan tab shows 3 cards and points to the web UI for the rest
- Marks a target gray after 8 seconds without an advertisement and removes it after 30 seconds
- Supports observer mode: send `HOME,<latitude>,<longitude>` over serial to set a protected point; range and bearing are then shown per target and persisted in NVS. `HOME,CLEAR` restores the default observer point `26.4875092, 106.7232399`.

### Alerts, lists, and logs

- New target: audible alert and red RGB indication
- Emergency, fault, and blacklisted targets trigger visible alarms on screen and in the browser UI
- Black and white lists support serial-number, real-name registration number, or MAC-prefix entries
- Each target creates an SD card track session under `/dronerx/` for later route review
- The **Sim** tab and serial commands inject 1-3 virtual targets for demonstrations and training without affecting real detection: `SIM START`, `SIM STOP`, `SIM SWAP`, `SIM PAT`, `SIM N <1-3>`

### Browser dashboard

Connect to the device hotspot and open `http://192.168.4.1`:

| Setting | Default |
| --- | --- |
| Hotspot SSID | `DroneX-xxxx` |
| Hotspot password | `dronerx88` |
| Dashboard URL | `http://192.168.4.1` |

The root page offers a mobile management UI (`/m`) and a PC management UI (`/pc`); the choice is remembered. The dashboard shows live statistics, a target list, a map or tactical view, alert state, history, and editable lists and settings. All HTTP responses use `Connection: close`, and static asset paths are versioned to avoid stale browser caches. When map tiles cannot be fetched, the UI falls back to an offline tactical view.

The PC layout (`/pc`) adds workspace controls around the map: an electronic fence centred on a selectable coordinate with **Set as observer**, **Locate observer**, and **Return to origin** actions; a black/white list editor that accepts one prefix per line with save and sound toggles; a live target monitor listing model, serial number, distance, altitude, speed, and list membership; and a trajectory control panel with a circling (1-2 km, observe only) mode, cluster size / altitude / speed, and start/stop auto-simulation.

**AP+STA:** the DroneX hotspot is always kept on, anchored to channel 6, while the device may also join a router. Access the dashboard from the same LAN at `http://dronerx.local` (when the mDNS service has enough heap) or the device STA IP. Internet access remains available for map tiles. In STA mode the single radio is locked to the router channel, so Wi-Fi RID is only received on that channel; BLE detection continues. The firmware does not shut the hotspot down in STA mode.

### Phone app (DroneRX)

The DroneRX companion app shows the device view on a phone: live decode counters (tracked targets, RID, BLE, Wi-Fi, DJI, and the current listener window), target and history tabs, and a simulation tab. The map offers standard, satellite, and tactical layers with a locate action. Aircraft, remote controllers/pilots, and the observer point are drawn with distinct markers; hollow aircraft markers mean the target is on the ground. Map tiles load over the phone's cellular connection and positions are corrected from WGS84 to GCJ02 so on-screen coordinates match Chinese map providers; without connectivity the app switches to the offline tactical map. The observer point is shown at the bottom, and the map auto-centres when it is not set.

### DroneX activation

DroneX requires a paid license. The device ID (Wi-Fi STA MAC address) is shown on the lock screen and in the browser. A license is bound to that MAC address and signed with ECDSA over secp256r1; only the public key is embedded in the firmware, so copying a license to another device fails verification.

Activation methods:

| Method | Procedure |
| --- | --- |
| Web | Connect to the hotspot, open `192.168.4.1`, paste the Base32 license, and submit |
| SD card | Save the license as a plain ASCII/UTF-8 text file named `dronex.lic` in the card root, then power on with the card inserted |
| Serial | Send `DRONEXKEY,<license>` at 115200 bps |

A successful activation is stored permanently and revalidated on every boot.

### RID Scanner

RID Scanner is a zero-configuration scanner for field checks. It alternates between a 6.5-second Wi-Fi phase (channels 1-13, 500 ms each) and a 5-second BLE phase, then lists active targets with serial number, latitude/longitude, RSSI and source interface. Wi-Fi and BLE sightings that carry the same serial number are merged into one row: the `IF` column shows both links (for example `1+3`), and the detail page adds a `MAC2` line for the second link. Targets without a valid serial number fall back to a `MACxxxx` label and cannot be merged across links. Protocol counters show management frames, BLE callbacks, BLE ODID, NAN, RID beacons, DJI, parse failures, all beacons, vendor IEs, and GB frames; counters above 9999 switch to a `9.9K` form. A target turns gray after 5 seconds without an advertisement and is removed after 30 seconds. Each row also shows packets per second, and the detail page adds lost and re-acquired counters with a packet-loss percentage, so a link that keeps dropping can be told apart from a target that has left. The table holds 12 targets, steps down to 8 and then 4 when free memory is tight, and evicts the longest-unseen target when it is full instead of discarding the new sighting.

Opening a target shows a two-page detail card: the first page covers MAC, second-link MAC, packet count, the five Basic ID slots and the system EU fields; the second page covers operator ID, self-description, authentication, position, altitude, speed, heading, area count and timestamps. The centre key is **Back**; physical **SELECT** also returns to the list (it no longer exits the scanner), and the firmware waits for the key to be released before returning. While the card is open, about half of the scanning time is spent on that target's Wi-Fi channel so its position refreshes faster, and the target is protected from eviction; BLE-only targets have no channel to pin.

Tap the list header to switch to the **grid view**: the device is the origin, and the targets on the current page are plotted by bearing with the pilot positions, the last 10 track points and a distance scale. Tap a dot to open that target; tap the header again to return to the list. The detail card names the link as `BLE4 Legacy` or `BLE5 Ext`, so the kind of BLE advertising a target arrived on is visible.

Two channel modes are available: **AUTO** (default, rotates 1-13) and **LOCK** (stays on one channel for a higher hit rate). On exit the channel is reset to `AUTO / CH1`. Targets on other channels are naturally invisible while locked.

Controls: **LEFT / RIGHT** step the locked channel (pressing either while in AUTO switches to LOCK), **DOWN** toggles AUTO/LOCK, **UP** pages the list, and **SELECT** exits. The touch navigation bar exposes the same actions, and tapping the list header switches between the list and the grid. BLE-only rows show `CH --` because a BLE advertisement has no Wi-Fi channel.

If the Wi-Fi driver cannot start, or the heap gate rejects the Wi-Fi allocation, the scanner continues in BLE-only mode. A heap-gate skip shows `BLE only (WiFi skipped)`; the raw free/need figures stay in the serial log. After a feature that stopped Wi-Fi (for example RID Spoof), the scanner now restarts the radio and returns to Wi-Fi + BLE instead of staying BLE-only.

### RID Spoof

RID Spoof (formerly RID Sim) turns the device into a virtual drone fleet. It simulates **10 aircraft by default and up to 12**, each with a unique identity, transmitting standard RID data over Wi-Fi beacons and BLE advertising.

| Bearer | Protocol |
| --- | --- |
| Wi-Fi beacon | ASTM F3411, dual OUI |
| Wi-Fi beacon | GB 46750-2025 |
| Wi-Fi beacon | DJI proprietary DroneID |
| BLE advertising | ASTM F3411 service data (0xFFFA) |

Each aircraft is placed at a different bearing, starting at 300 m and increasing by 80 m per aircraft, with incremental altitude, speed, and heading. Identities are randomized on boot and include model names such as Mini 2 and Mavic Air 2. RID Spoof emits RID frames that carry these identities; it does not emulate OcuSync radio links. Wi-Fi beacons are sent on channel 6; BLE uses 31-byte legacy advertising with a 120 ms time slice per identity.

The screen shows **RUN / PAUSED**, **STEADY / FLOOD**, the active protocol preset, the identity count, packet rate, and three identities per page. **START / STOP** toggles transmission, **STEADY / FLOOD** selects a 1000 ms or 250 ms Wi-Fi burst, **BLE ON / OFF** toggles the BLE channel, and the protocol button cycles **DEF / ASTM / GB / DJI**. Physical controls: SELECT starts or stops, RIGHT toggles STEADY/FLOOD, DOWN cycles the protocol, UP pages, LEFT exits.

Serial commands while RID Spoof is running:

| Command | Action |
| --- | --- |
| `start` / `stop` | Start or stop transmission |
| `status` / `list` | Show status or list all virtual identities |
| `regen` | Regenerate the virtual fleet |
| `n <1..12>` | Set the number of simulated aircraft |
| `pos <lat> <lon> [alt]` | Move the virtual fleet to a coordinate |
| `wifi <0\|1>` | Enable or disable all Wi-Fi RID output |
| `astm <0\|1>` / `gb <0\|1>` / `dji <0\|1>` | Enable or disable individual Wi-Fi protocols |
| `ble <0\|1>` | Enable or disable BLE output |
| `exit` | Leave RID Spoof |

---

## HaleHound

HaleHound is a self-contained suite of 20 wireless experiment modules, implemented in its own namespace with a shared UI, button handling, and SPI arbitration. Open it from **More > HaleHound**. HaleHound is licensed exclusively for devices manufactured by Cirket; other units only see a licence notice. Leaving HaleHound returns Wi-Fi driver memory when the driver was started by the visit, no STA connection is active and no hotspot is running.

| Module | Purpose |
| --- | --- |
| Radio Test | Checks nRF24 #1-#3, CC1101, PN532 firmware, GPS satellite count, and fix time |
| IOT Recon | Passive Wi-Fi AP scan with vendor identification and default-credential hints |
| Deauther & EAPOL | Targeted deauthentication with channel hopping, reason-code selection, client detection, a six-slot frame-form panel (MIXED / BCAST / UNICAST defined), and a Capture action that hands the target to the EAPOL monitor while deauth keeps running |
| Auth Flood | Authentication request flood with a four-column network list (SSID / channel / RSSI / encryption), a large START/STOP control, a 56-segment rate bar and six live counters |
| Stations | Connected client scanner with PRIME / GOOD / WEAK / NO grading, AP filter, channel lock, RSSI sort, single-row pinning, and optional deauth handoff |
| Beacon | Beacon flood in LOCK (one channel) or HOP mode (channels 1-13 every 250 ms), with a random SSID and BSSID per frame |
| KARR | Read-only BLE detection by device name; never connects and never transmits |
| Predator | BLE device profiling: self-contained scan and classification (name / 16-bit UUID / vendor ID / OUI / 128-bit RACE), Top20 list, detail page, P2 RECON GATT enumeration and P3 Honeypot |
| WhisperPair | Fast Pair probing per CVE-2025-36911: 25-model public key table, four verdicts, error codes, 2 × 3 s interruptible connection |
| Airoha Race | Detects BLE devices advertising the Airoha RACE service; a pairing-free read-only session returns the build version, the BD_ADDR, one flash page at a time (up/down paging) and the link key, with all-zero / all-FF keys rejected |
| SkeletonKey | Real connection with full GATT enumeration: three-level tree (24 services / 96 characteristics / 192 descriptors), five screens, read, write and notify |
| AirTag Scream | Rotates BLE advertisement payloads and names (8 names, 40 ms cycle; no AirTag audio trigger) |
| Guardian | Passive per-channel baseline learning for deauth / disassoc / beacon traffic, with rate bars, RSSI, and an event log |
| Spectrum | Channel activity bar chart (802.11 frame counts) plus BLE advertiser count |
| Probe Sniffer | Probe-request collector bridged from the Wi-Fi module; source-MAC table, Dev / SSID / P counters, and Evil Twin cloning |
| Full Spectrum | Combined activity meter: Wi-Fi 13 channels, 128 nRF channels, and Sub-GHz 433.92 / 868.35 MHz samples in one view |
| EAPOL Capture | Passive WPA/WPA2 four-way handshake capture, exportable as PCAP and as PMKID / handshake hashes; all-zero and all-FF placeholder PMKIDs are filtered out |
| Flock You | Passive BLE fingerprinting for Flock Safety cameras, Raven acoustic sensors and related hardware; name, vendor registration, vendor ID and service evidence are scored separately and the matched evidence is shown per row |
| BLE Beacon | iBeacon, Eddystone-UID and Eddystone-URL broadcast presets with live state, elapsed time and a broadcast estimate |
| SubGHz Read | Plays Flipper-format Sub-GHz files from the SD card: raw pulse sequences plus Princeton / CAME / Nice FLO fixed codes, with origin and repeat count on screen; the list holds up to 16 files and skips over-long paths |
| RFID Classic | PN532 target-mode MIFARE Classic 1K UID emulation |

**Notes:**

- Stations holds 96 station slots and hops across channels 1-13 every 350 ms by default. You can lock a single channel or select a specific access point; results are sorted by signal strength, and one row can be pinned while scanning continues. The deauth handoff only runs for a client whose access point is known — without that association it is refused.
- If the device hotspot has associated clients, changing channel fails at the driver level. The firmware briefly detaches the hotspot client and retries; if the channel still cannot be set, it stays on the real channel and tells you so instead of pretending to scan elsewhere.
- Frame capture re-initialises promiscuous mode in a fixed order (off, set filter, register callback, on, read back) and verifies the result, so a scan no longer appears to run while silently capturing nothing.
- Stations grades each client **PRIME / GOOD / WEAK / NO**, with `?` (PENDING) while there is not enough evidence; the grade is advisory and does not change attack admission. The P/G/W/N grading has not yet been validated on hardware.
- Beacon stays on channels 1-13 and never selects channel 14. LOCK targets about 30 fps on one channel; HOP rotates every 250 ms. A channel change that fails while a client is attached triggers a deauth and one retry, then `HOLD chN`. Long-run stability and multi-client scenarios have not been tested.
- KARR scans BLE advertisements for a device name containing `karr`, in six one-second non-blocking slices. It never connects and never transmits.
- The Deauther frame-form panel defines MIXED, BCAST and UNICAST; SLOT4-6 are placeholders shown as N/A and cannot be pinned. Default MIXED + PIN keeps the previous behaviour. The panel has not yet been validated on hardware.
- Guardian is receive-only and learns a per-channel baseline on entry (11 channels, about 22 seconds); channels with too few samples fall back to the global mean. A channel is flagged when its rate exceeds `baseline × 2 + floor` (deauth / disassoc 5, beacon 15), and a threat clears only after 2 seconds below the threshold.
- EAPOL Capture only records handshakes from clients that reconnect naturally; it does not disconnect clients or crack keys. Save raw frames to a `.pcap` file for Wireshark. PMKID extraction reads only the fixed-length PMKID field, and a PMKID that is entirely `00` or entirely `FF` is treated as an invalid placeholder: it is not written to the hash file, the session row is marked invalid, and the skip reason is printed only with `VERBOSE` enabled. A handshake hash is skipped when its random value or integrity check value is all zero.
- Spectrum displays frame counts, not calibrated RF energy. The SoftAP follows the scanned channel and connected clients may briefly drop.
- RFID Classic emulates UID-level behavior only; authenticated sectors are not answered, and the `0x8C` raw command path has not been hardware-validated.
- **Predator:** P1 scan/classification and the detail page are usable; P2 RECON requires a connectable target and marks `TRUNC` when the heap or time limit is hit; **P3 Honeypot has not been hardware-validated** (continuous start/stop, SD loot writing and exit cleanup are still to be confirmed). Loot is written to `/loot/hp_*.txt`.
- **WhisperPair:** verdicts are only given for devices advertising the Fast Pair service and matching the 25-model key table; everything else reports `UNKNOWN`. Failed probes show an error code.
- **SkeletonKey:** requires the target to accept a connection; enumeration is capped at 24/96/192 and marks truncation. Writes are limited to writable characteristics and the value must be entered as hex.
- **Airoha Race:** read-only only — no flash writing and no RAM read path yet. The session reads the build version, the BD_ADDR, the link key and one flash page per read, with up/down paging across a 256-page window. **The read-only session has not been tested, because no suitable Airoha RACE device was available.**
- **Flock You:** matches device name, vendor registration number, vendor identification and service identifiers as separate evidence, so a hit always names the evidence that produced it. It scans actively to obtain names that only appear in the scan response, never connects and never writes to a target. The hit table holds 12 entries across two pages. **Matching has not been verified against real Flock hardware.**
- **BLE Beacon:** parameters and advertising interval are fixed per preset; there is no field to edit the UUID, namespace or URL yet. The module refuses to start below 30 KB of free heap so the shared Bluetooth stack is not pushed into a low-memory state.
- **SubGHz Read:** reads Flipper-format `.sub` files from `/subghz`, `/sub` and the card root, merging duplicates and tagging the origin per row. Raw pulse sequences and Princeton / CAME / Nice FLO fixed codes are supported; other types, frequencies and modulations are reported as unsupported. Playback uses the same Sub-GHz transmit path as the rest of the firmware. The list shows at most 16 files and skips files whose path is too long, and the transmit confirmation shows at most 19 characters of the file name.
- HaleHound modules are compile-validated but were not all hardware-validated at release time.

---

## Serial console

Connect over USB at **115200 bps** with newline or CRLF line endings. Commands work from any firmware state. Serial input is ignored for the first 5 seconds after boot to avoid startup noise from USB CDC enumeration.

`HELP` (or `?`) prints the complete command set grouped by category. Command names are case-insensitive, and `,` or a space can separate a command from its arguments.

### System

| Command | Action |
| --- | --- |
| `help` / `?` | Print the full command help |
| `version` / `ver` | Print firmware version and build time |
| `reboot` / `restart` / `rst` | Save pending settings and reboot immediately |

### Diagnostics

| Command | Action |
| --- | --- |
| `verbose[,]<1\|0\|ON\|OFF>` | Master switch for detailed diagnostics; no argument prints the current state |
| `scanch <1-13\|all>` | Per-channel active-scan diagnostic; requires `VERBOSE,1` |
| `hopch <1-13\|all>` | Per-channel beacon/management counter; requires `VERBOSE,1` |
| `battery` / `bat` | Battery voltage, percentage, and charge state |
| `status` | Battery voltage, free heap, largest free block, and uptime |
| `heap` | Free heap and largest free block |
| `settings` / `cfg` | Print the current settings (read-only) |

Heap watermark lines are printed whenever a feature is entered or left and are always on, so a memory regression can be spotted without enabling anything. Everything else listed under `verbose` stays off in release builds until `VERBOSE,1` is sent, and `VERBOSE,0` turns it back off.

### Display and I/O

| Command | Action |
| --- | --- |
| `brightness <0-255>` / `bright` | Set the TFT backlight; no argument prints the current value |
| `tftbench` | Measure full-screen fill throughput |
| `gpioscan [pin]` | Print a read-only GPIO status table, or inspect one pin |
| `gpioscan -l <pin> <0\|1>` | Drive one pin for one second |
| `gpioscan -t <pin> [sec]` | Toggle one pin (default 5 s, maximum 10 s) |

### Storage

| Command | Action |
| --- | --- |
| `ls [dir] [all\|n]` / `dir` | List an SD directory (default `/`, 40 entries by default) |

### Network

| Command | Action |
| --- | --- |
| `ssid` | Current SoftAP SSID and IP address |
| `sta` | STA connection state, SSID, RSSI, and IP address |

### DroneX mode

These commands are available while the DroneX system is running.

| Command | Action |
| --- | --- |
| `DRONEXKEY,<license>` | Activate DroneX with a Base32 license |
| `HOME,<lat>,<lon>` / `HOME,CLEAR` | Set or clear the observer position |
| `LIST` | Print the current target list |
| `SIM` | Print simulator status |
| `SIM START` / `SIM STOP` / `SIM SWAP` / `SIM PAT` | Control the target simulator and its motion pattern |
| `SIM N <1-3>` | Set the number of simulated targets |
| `SIM DJI <0\|1>` | Enable or disable DJI DroneID injection |
| `SIM 0200 <0\|1>` | Simulator-only BLE 0x0200 injection (0x0200 reception is supported; transmission is not supported) |
| `STA,<ssid>,<pass>` / `STA,CONNECT` / `STA,DISCONNECT` / `STA,CLEAR` | Manage the router STA connection |
| `DHCPDBG[,]<1\|0\|ON\|OFF>` | Enable or disable DHCP/deauth capture diagnostics |
| `TAP <x> <y>` | Inject a touch at pixel coordinates |
| `BUTTON` / `BTN [sec\|ONCE]` | Read the GPIO/PCF8574 buttons (default 10 s) |
| `VERBOSE,1` / `VERBOSE,0` | Enable or disable detailed runtime logs |
| `help` / `?` | Show DroneX-specific commands |

`gpioscan` labels reserved pins (display, SPI, SD, I2C, USB, PSRAM/flash, serial, boot) and reads the remaining pins with internal pull-ups, reporting HIGH or LOW.

---

## Web interfaces

### DroneX dashboard

- Address: `http://192.168.4.1` on the device hotspot, or `http://dronerx.local` in STA mode
- Default hotspot: `DroneX-xxxx`, password `dronerx88`
- Features: live statistics, target list, map and tactical view, alerts, black/white lists, settings

### Web OTA

1. Connect the device to the same LAN as your computer through **Settings > WiFi** (STA mode).
2. Open **Update Firmware > Web OTA** and note the address shown on screen.
3. Browse to `http://<device-ip>/`, then log in with the default credentials `admin` / `div` (or your changed password).
4. Select a `.bin` file and press **Update**. The device reboots when flashing completes.

> **Web OTA needs a two-slot partition table.** The update is written into the second application slot, so the device must already carry the `default_8MB` layout with both `app0` (`ota_0`) and `app1` (`ota_1`). Web OTA cannot create that layout — if the device was flashed with a single-slot (no-OTA) scheme, the update will abort and the device will restart on the old firmware. Recover by flashing the complete image at `0x0` once; see [Flashing](#flashing).

Do not interrupt power during the update; the bootloader falls back to the previous slot if the new image is incomplete. The progress bar is an estimate because the browser does not send a content length.

---

## Licensing and restricted features

Only **More > HaleHound** is restricted. **More > Drone** no longer performs a device authorization check and opens directly on every device.

- Both menu entries are always visible and can always be opened.
- **More > Drone** (RID Scanner, RID Spoof, Drone Deauth, Drone Jelly) opens directly; no license and no MAC allowlist.
- On a device whose MAC is not in the HaleHound allowlist, opening **More > HaleHound** shows a single English license notice page instead of its contents.
- The HaleHound check is made once, when the layer is opened; its modules are not checked again.
- Press **LEFT** / **SELECT**, or tap **Back**, to return to the previous menu.
- HaleHound authorization is bound to the device Wi-Fi STA MAC address.
- DroneX uses a separate paid ECDSA license. The HaleHound MAC allowlist and the DroneX ECDSA license are independent.
- At boot the serial console prints `[license] MAC=<MAC> HaleHound: LOCKED` or `... HaleHound: UNLOCKED`.

<img src="docs/images/license-required.jpg" alt="License notice page shown when a restricted feature is opened on an unauthorized device" width="420"/>

*The license notice page shown only by More > HaleHound on an unauthorized device.*

---

## Flashing

Firmware binaries are published on the [Releases](https://github.com/silentfox2023/ESP32-DIV/releases) page. Release assets contain **binaries only**; source code is not included in release assets.

> **Always prefer the complete image.** In-device updates (Web OTA and SD Card Update) only work when the partition table on the device has two application slots (`app0` / `ota_0` and `app1` / `ota_1`). The complete image carries that table; the application-only image does not. If a device was ever flashed with a single-slot (no-OTA) layout, an in-device update cannot repair it — it aborts and the device reboots back into the old firmware after a couple of seconds. Flashing the complete image at `0x0` once restores the two-slot layout, after which Web OTA and SD Card Update work normally. Repeating the in-device update will never fix this.

### Firmware variants

v1.9.9 is published in two pin-compatible variants built from the same source. The microSD chip-select and IR transmitter pins differ, and the USB/CDC board options must differ with them — the two boards do not expose USB the same way:

| Variant | microSD CS | IR TX | USB | `CDCOnBoot` | Use on |
| --- | --- | --- | --- | --- | --- |
| **compat** | GPIO 10 | GPIO 14 | Native USB (`USBMode=hwcdc`); D-/D+ reach the connector | `cdc` (Enabled) | ESP32-DIV V2 hardware with the standard wiring and a working native USB port; start here. |
| **non_compat** | GPIO 20 | GPIO 10 | CP2102 USB-UART bridge; D-/D+ are not routed to the connector | `default` (Disabled, CDC off) | Boards wired to the alternative pins, whose console is the CP2102 port rather than native USB. |
| Development default (not published) | GPIO 10 | GPIO 46 | Native USB (`USBMode=hwcdc`) | `cdc` (Enabled) | Local test boards only: built with no pin overrides, i.e. the `BOARD_ESP32_DIV_V2` defaults in `shared.h`. Never a release asset. |

If you are unsure, flash **compat** first. Both the pins and the CDC option have to match the board:

- Building non_compat with `CDCOnBoot=cdc` leaves `Serial` on the native USB peripheral, which has no connector on that board, so the firmware runs but the serial console stays blank.
- non_compat drives GPIO 20, which is the native USB D+ line on boards that do use native USB. Such a board still boots normally and download mode still works, but the computer no longer enumerates the device — it looks bricked although the firmware is running.

### Release files

| File | Purpose | Flash address |
| --- | --- | --- |
| [`ESP32-DIV-V2-v1.9.9-compat-full.bin`](https://github.com/silentfox2023/ESP32-DIV/releases/download/v1.9.9/ESP32-DIV-V2-v1.9.9-compat-full.bin) | **Recommended (compat).** Complete image: bootloader, partition table (two application slots), OTA data, and application | `0x0` |
| [`ESP32-DIV-V2-v1.9.9-non_compat-full.bin`](https://github.com/silentfox2023/ESP32-DIV/releases/download/v1.9.9/ESP32-DIV-V2-v1.9.9-non_compat-full.bin) | **Recommended (non_compat).** Complete image for the alternative SD/IR wiring | `0x0` |
| [`ESP32-DIV-V2-v1.9.9-compat-app.bin`](https://github.com/silentfox2023/ESP32-DIV/releases/download/v1.9.9/ESP32-DIV-V2-v1.9.9-compat-app.bin) | compat application image only, for a device that already has the two-slot layout | `0x10000` |
| [`ESP32-DIV-V2-v1.9.9-non_compat-app.bin`](https://github.com/silentfox2023/ESP32-DIV/releases/download/v1.9.9/ESP32-DIV-V2-v1.9.9-non_compat-app.bin) | non_compat application image only, for a device that already has the two-slot layout | `0x10000` |
| [`sha256sums.txt`](https://github.com/silentfox2023/ESP32-DIV/releases/download/v1.9.9/sha256sums.txt) | SHA-256 checksums for every build artifact | - |
| [`DroneRX.apk`](https://github.com/silentfox2023/ESP32-DIV/releases/download/v1.9.9/DroneRX.apk) | DroneX phone app (Android companion app) | - |

### esptool

Complete image (recommended for a new device, after a full erase, or to restore a device that cannot update itself):

```
esptool.py --chip esp32s3 -p COMx -b 921600 write_flash 0x0 ESP32-DIV-V2-v1.9.9-compat-full.bin
esptool.py --chip esp32s3 -p COMx -b 921600 write_flash 0x0 ESP32-DIV-V2-v1.9.9-non_compat-full.bin
```

Application-only update (device must already use the `default_8MB` two-slot layout):

```
esptool.py --chip esp32s3 -p COMx -b 921600 write_flash 0x10000 ESP32-DIV-V2-v1.9.9-compat-app.bin
esptool.py --chip esp32s3 -p COMx -b 921600 write_flash 0x10000 ESP32-DIV-V2-v1.9.9-non_compat-app.bin
```

### Repository tools

The `tools/` directory contains build and distribution helpers:

| Path | Purpose |
| --- | --- |
| `tools/esp32-div-flasher/` | Desktop flasher with bundled ESP32 / ESP32-S3 images |
| `tools/esp32/`, `tools/esp32s3/` | Bootloader, partition table, ELF and MAP build artifacts per target |
| `tools/flash_download_tool_3.9.5.zip` | Espressif Flash Download Tool |
| `DroneRX.apk` (release asset) | DroneX phone app; the v1.9.9 source archive also bundles the same package as `tools/dronerxapp` |

Flashing from **Arduino IDE** works as well: enable **Erase All Flash Before Sketch Upload** and select the 16 MB flash size with the two-OTA-slot partition scheme used by this release.

### Build options when compiling from source

The official binaries are built with these board options:

| Option | Value | Why |
| --- | --- | --- |
| `FlashSize` | `16M` | Matches the hardware |
| `PartitionScheme` | `default_8MB` | Two application slots, required for Web OTA and SD Card Update |
| `PSRAM` | `disabled` | **Must stay disabled.** `PSRAM=opi` claims GPIO33-37, including the display's GPIO35/36/37, and the device boots to a white screen |
| `USBMode` | `hwcdc` | USB CDC console |
| `CDCOnBoot` | `cdc` (compat) / `default` (non_compat) | With `CDCOnBoot` disabled, `Serial` falls back to UART0, so compat must enable it to reach the native USB console; non_compat boards do not expose native USB and must disable it so `Serial` lands on the CP2102 bridge |
| `FlashMode` | `dio` | QIO can produce a white screen on this hardware |

FQBN, compat (native USB):

```
esp32:esp32:esp32s3:FlashSize=16M,PartitionScheme=default_8MB,PSRAM=disabled,USBMode=hwcdc,CDCOnBoot=cdc,FlashMode=dio
```

FQBN, non_compat (CP2102 console, add `-DSD_CS=20 -DIR_TX_PIN=10`):

```
esp32:esp32:esp32s3:FlashSize=16M,PartitionScheme=default_8MB,PSRAM=disabled,USBMode=hwcdc,CDCOnBoot=default,FlashMode=dio
```

### Flash Download Tool

| File | Offset | Required |
| --- | --- | --- |
| Bootloader | `0x0` | Yes for a blank or erased device |
| Partition table | `0x8000` | Yes |
| Application | `0x10000` | Yes |

Use **DIO** flash mode; the published images are built for 80 MHz. QIO or QOUT can produce a white screen with no serial output on ESP32-DIV V2 hardware. The full 16 MB image already contains all three parts and only needs the single `0x0` write.

### microSD update

1. Format a microSD card as FAT32.
2. Copy the application `.bin` to the card root and rename it `firmware.bin`.
3. Insert the card, power on, open **Update Firmware > SD Card Update**, select the file, and start the update.
4. The device reboots when flashing completes; the original file is renamed as a backup.

Like Web OTA, SD Card Update writes into the second application slot and therefore requires the two-slot partition table to be present already. It cannot add `app1` to a device that does not have it.

### Partition layout

| Partition | Offset | Size |
| --- | --- | --- |
| NVS | `0x9000` | `0x5000` |
| OTA data | `0xe000` | `0x2000` |
| app0 | `0x10000` | `0x330000` |
| app1 | `0x340000` | `0x330000` |
| SPIFFS | `0x670000` | `0x180000` |
| coredump | `0x7F0000` | `0x10000` |

Both `app0` and `app1` are required for in-device updates. Writing only the application at `0x10000` leaves the existing partition table untouched, so a single-slot device stays single-slot. The complete image at `0x0` rewrites the partition table together with the application and is the only way to guarantee the layout above.

> These images target **16 MB** ESP32-DIV V2 hardware. Do not flash them to 4 MB or 8 MB devices.

---

## Quick start

1. Flash the complete image for your variant at `0x0` (recommended; use **compat** unless your board uses the alternative SD/IR pins). Web OTA and SD Card Update can be used later, but only on a device that already has the two-slot partition table — see [Flashing](#flashing).
2. Power on and wait for the main menu. The status bar shows battery, charge state, Wi-Fi, and BLE indicators.
3. Use the touchscreen or the five buttons: up/down to move, SELECT to confirm, LEFT to go back.
4. For RID work, open **More > Drone > RID Scanner** for a quick scan, or select **DroneX** on the main menu for continuous monitoring. DroneX reboots into its own system; leave it with **Info > Exit DIV** or by holding **SELECT** for 1.5 seconds.
5. For DroneX browser access, join the `DroneX-xxxx` hotspot with password `dronerx88` and open `http://192.168.4.1`. The hotspot stays on in STA mode, but the radio follows the router channel.
6. Insert a FAT32 microSD card for PCAP logs, IR profiles, Ducky scripts, RID tracks, firmware updates, and settings mirroring.
7. Open **Settings** to adjust brightness, theme, NeoPixel effects, and background scanning.

---

## Earlier changes (v1.9.5)

- **RID Scanner gate:** the entry check now distinguishes “driver never initialized” from “driver initialized but stopped”. After RID Spoof, or another feature that turns Wi-Fi off, the scanner restarts the radio with a warm-start heap gate instead of falling back to BLE-only.
- **RID dual-link merge:** Wi-Fi and BLE sightings with the same Remote ID serial number are merged into one target; the list shows both interfaces (for example `1+3`) and the detail page adds a `MAC2` line.
- **RID detail page:** centre key `Back`, physical SELECT returns to the list only (and waits for release), two-page layout with an aligned label column, wrapped values, and a BLE `CH --` readout.
- **RID counters and prompts:** counters above 9999 display as `9.9K`; the info line is labelled `ODID ... pkt`; a heap-gate skip now shows `BLE only (WiFi skipped)` and no longer puts internal free/need estimates on screen.
- **DroneX web streaming:** dynamic JSON chunks are back to 2048 bytes, which keeps large target and track lists within the AP send budget.
- **Wi-Fi/BLE coexistence:** a shared netif guard reuses `WIFI_AP_DEF` / `WIFI_STA_DEF` instead of recreating them, and modem sleep follows the BLE state; repeated `duplicate key` errors, coexistence aborts and persistent `80211_tx rc=257` drops are gone.
- **WiFi Deauther:** idle channel re-checks probe one channel first (about 0.4 s) and fall back to a full scan only on a miss; the re-check timer is rebased to entry and scan completion, and exit takes priority. The periodic 8-10 s freeze is gone, the idle window is above 14.5 s, and Stop-to-exit is under one second.
- **Packet Monitor:** the PCAP pool is allocated in two tiers with heap-headroom checks (10 slots, or 6 when memory is tight); if neither fits, the feature shows a popup and exits.
- **Sub-GHz:** raw replay validation now counts +/-1 neighbour bins around the top pulse-width bins with a 20% top-bin floor; raw capture runs up to six 400 ms slices. Both were verified on a real 315 MHz remote (first 400 ms slice: 78 edges, cov=68%, top1=22%).
- **HaleHound Stations:** 96 station slots and a 350 ms hop interval.
- **Settings:** row 6 is renamed `Idle AutoScan` (behaviour unchanged).
- **SD File Manager:** directory entries are released from the dispatch layer, so both key exit and touch navigation clean up.
- **DroneX:** idle free heap after entry stays above 45 KB.

## Known limitations

The full v1.9.9 backlog, including current assessment and next-version plans, is tracked in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

- **Single radio:** Wi-Fi and BLE features are mutually exclusive while active. A STA connection locks the radio to the router channel, so full-channel Wi-Fi RID scanning is unavailable in STA mode.
- **STA and Wi-Fi RID:** while STA is connected, promiscuous sniffing stays enabled but the radio is locked to the router channel. Only Wi-Fi RID beacons on that channel are received; BLE RID detection continues normally. Use the DroneX hotspot (AP) for full-channel Wi-Fi RID detection.
- **DroneX target capacity:** DroneX keeps up to 6 live targets; the Scan tab displays 3 cards and the browser UI shows the full list.
- **RID prerequisites:** drones transmit GB 46750-2025 RID only after obtaining a GNSS fix, and Chinese-standard broadcasts apply to China-region firmware. Outdoor testing is required.
- **RID bands:** 5.8 GHz is not supported by ESP32-S3 hardware. BLE4 legacy and BLE5 extended advertising are both received and are labelled per target, but the label falls back to a length-based criterion in this build (the Bluetooth report here does not expose the legacy/extended flag), so a single 25-byte extended broadcast can still be shown as `BLE4 Legacy`; anything longer than one 25-byte message is always treated as extended.
- **Spectrum:** shows 802.11 frame counts rather than calibrated RF energy.
- **RFID Classic:** UID-level emulation only; authenticated sectors are not answered, and the `0x8C` command path is not hardware-validated.
- **RID Scanner after another Wi-Fi feature:** resolved in v1.9.5 for the common case where the driver is still initialized but stopped (after RID Spoof or Wardriver). A genuine driver-init failure still falls back to BLE-only. See [KNOWN-ISSUES.md](KNOWN-ISSUES.md).
- **DroneX AP first connection:** a phone connecting to the DroneX hotspot for the first time may be dropped once and has to connect a second time. This happens at association/DHCP, not in the web server; see [KNOWN-ISSUES.md](KNOWN-ISSUES.md).
- **DroneX STA history page:** in STA mode, the history page may occasionally appear blank when free heap is very low; refreshing or reopening the page restores the list. Tracked in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).
- **RID targets without a serial number:** they show a `MACxxxx` placeholder and cannot be merged across Wi-Fi and BLE, so `DRN` can briefly count two rows during the 30-second window.
- **NAN receive path:** NAN frames are received and parsed into targets and counted into `DRN`. The on-screen `NAN` counter is lower than the theoretical total because Wi-Fi and BLE run in phases and the radio sleeps; a two-unit test measured about 81% of the theoretical count.
- **DroneX simulated broadcast gap:** simulated targets have a gap of roughly 10 seconds per round.
- **Station Scanner count:** the number of stations found is still noticeably lower than in v1.9.2. The station table (96 slots) and hop interval (350 ms) were enlarged in this build; the count itself is still under investigation.
- **Deauther channel-change window:** if the router changes channel between two 15-second re-checks, deauth frames keep going to the old channel for up to 15 seconds until the next check corrects it.
- **Packet Monitor write loss:** about 29% of capture slots are dropped when writing PCAP to SD because the card cannot keep up. The waterfall is unaffected, but captures are not guaranteed to be frame-complete.
- **Packet Monitor heap fragmentation:** the capture pool is released on exit, but the largest free block can stay fragmented, so a later feature that needs one large contiguous allocation may degrade, refuse to start or report low memory. Rebooting restores it.
- **Beacon Spammer / Probe Flood frame drops:** at very high frame rates the management-frame transmit queue can fill up; the send call then reports a no-memory error and some frames in that burst are skipped. The feature keeps running and usually recovers on the next transmit interval; lower the rate when a complete frame sequence matters.
- **raw Replay target-side effect:** the six-slice 400 ms capture path and the neighbour-bin criteria were verified with a real 315 MHz remote, but the final transmit effect is unverified - the test target was a 2014 BMW 5-series rolling-code key, which cannot be replayed by design. Fixed-code (garage / rolling-shutter) replay testing is deferred to a later release.
- **HaleHound Guardian heap:** after leaving Guardian, part of the heap is not returned. The feature remains usable; the remaining allocation is planned to be handled in a later release.
- **HaleHound:** compile-validated; not every module has been hardware-validated. Station Scanner grading and the Deauther frame-form panel have not been tested on hardware. **Airoha Race and Flock You have not been verified against real devices.**
- **EAPOL Capture:** purely passive and requires a client to reconnect naturally.
- **In-device updates:** Web OTA and SD Card Update require the two-slot partition table to be present already; they write into the inactive slot and alternate on each update. On a device with a single-slot layout they fail and the device reboots on the old firmware — flash the complete image at `0x0` once to recover.
- **Battery and buzzer:** the buzzer shares a GPIO with the battery voltage divider on some hardware revisions; use it as an optional feature.

---

## FAQ

**The screen is white and there is no serial output.**
Two causes. If you flashed a binary built from source, make sure the build used **PSRAM=disabled** — with `PSRAM=opi` the PSRAM claims GPIO35/36/37, which the display uses, so the panel stays white. Also use **DIO** flash mode, not QIO or QOUT. If the screen is fine but the USB console stays silent, rebuild with **CDCOn Boot=Enabled** (`CDCOnBoot=cdc`); otherwise `Serial` goes to UART0.

**Web OTA reboots immediately after pressing Update, and the device comes back on the old firmware.**
The device has a single-slot partition table, so the update has nowhere valid to write. Web OTA and SD Card Update cannot fix this themselves. Flash `ESP32-DIV-V2-v1.9.9-compat-full.bin` (or the `non_compat` image for the alternative wiring) at `0x0` once (or upload from Arduino IDE with **Erase All Flash Before Sketch Upload** enabled); afterwards in-device updates work normally. See [Flashing](#flashing).

**HaleHound or DroneX shows a license page.**
The device MAC is not in the HaleHound allowlist, or the DroneX license is missing. More > Drone no longer requires a license; HaleHound uses the MAC allowlist and DroneX uses a separate ECDSA license.

**DroneX finds no drones indoors.**
RID requires an outdoor environment and a GNSS fix on the aircraft. Move outdoors and keep the device in AP mode for Wi-Fi RID reception.

**The hotspot disappeared after connecting to a router.**
It should not: current firmware keeps the `DroneX-xxxx` hotspot on in STA mode. The first phone association may still be dropped once, so reconnect. If the phone still cannot see the hotspot, reboot the device and check the Info tab for AP and client state.

**IR recording does not work without an SD card.**
IR profiles are stored on the microSD card. Insert a FAT32 card.

**Why do I not see my own phone's MAC address in a client scan?**
Modern phones use a private, randomly generated MAC address for each Wi-Fi network by default. The address on air is not the hardware address printed in the phone settings, so it will never match. This is operating system behaviour, not a limitation of the device.

**Why does the heartbeat show `sniff=0` in STA mode?**
It should stay at `sniff=1` while STA is connected; the radio is locked to the router channel but promiscuous sniffing remains enabled. A persistent `sniff=0` points to a failed sniffer task or very low heap, not to normal STA operation. Reboot and check the `[MEM]` and `[HB]` lines.

---

## Documentation and credits

- Upstream open-source project and wiki: [cifertech/ESP32-DIV](https://github.com/cifertech/ESP32-DIV)
- Firmware and product documentation for this edition: [silentfox2023/ESP32-DIV](https://github.com/silentfox2023/ESP32-DIV)
- Cirket: [https://dz-rf.com/](https://dz-rf.com/)
- GB 46750-2025 civilian unmanned aircraft system operational identification specification

Hardware design credits belong to the upstream ESP32-DIV project. DroneX, RID tooling, HaleHound, and the SilentFOX firmware customizations are maintained by SilentFOX.

Contact: btbt520@gmail.com

---

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.