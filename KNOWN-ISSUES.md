# ESP32-DIV v1.9.8 Known Issues and Next-Version Plan

> Scope: `v1.9.8` (build 2026-12-14).
> This file tracks only the limitations that remain and the next-version plan. Items fixed in 1.9.8 are listed in [RELEASE-NOTES_1.9.8_EN.md](RELEASE-NOTES_1.9.8_EN.md).
> The corresponding GitHub issues remain open in `silentfox2023/ESP32-DIV`; titles and numbers are given in each section.

## 1. Priority overview

| Status | Priority | Issue | GitHub issue | Next-version action |
| --- | --- | --- | --- | --- |
| Next version | P1 | AP mode `/pc` heavy load drops free heap by about 31K in one step | [#11](https://github.com/silentfox2023/ESP32-DIV/issues/11) | Add a VERBOSE probe to locate the 31K owner, then choose capping / pagination / throttling |
| Next version | P1 | Occasional first-connection failure in AP mode | [#6](https://github.com/silentfox2023/ESP32-DIV/issues/6) | Collect association / DHCP logs; run an AP-only / APSTA comparison |
| Next version | P2 | Targets without a valid SN cannot be merged across links | [#7](https://github.com/silentfox2023/ESP32-DIV/issues/7) | Evaluate a conservative second criterion; do not merge by MAC |
| Next version | P2 | RID Spoof exit does not call `esp_wifi_stop` / does not restore STA | [#8](https://github.com/silentfox2023/ESP32-DIV/issues/8) | Unify with the shared Wi-Fi session layer |
| Next version | P2 | DroneX in STA mode occasionally shows a blank history page (free heap about 10-12K) | Local record | Probe the heap before and after the history request in STA mode; fix only without touching the verified heap paths |
| Next version | P3 | 244 pre-existing warnings under strict compile mode | [#9](https://github.com/silentfox2023/ESP32-DIV/issues/9) | Handle as a separate cleanup batch, not mixed with feature changes |
| Next version | P3 | Diagnostics have only the `VERBOSE` master switch, no LOG levels; a few error/degraded paths still print directly | Local record | Evaluate `LOG,0-3` levels and converge the remaining direct prints |
| Reception supported | Non-goal | BLE `0x0200` draft advertising | [#10](https://github.com/silentfox2023/ESP32-DIV/issues/10) | Reception is supported; transmission is explicitly not planned — keep the decision record |

## 2. AP mode `/pc` heavy load drops free heap by about 31K (P1, next version)

**Symptom**

- In AP mode, running the heavy `/pc` workload makes free heap drop in a single step from about 42K to 7.7-9.0K (about 31K) between 11:26:10 and 11:26:25, after which it plateaus.
- In the same boot cycle, switching to STA + `/m` and running the same functions (RID receive/transmit, viewing and deleting history) keeps the heap stable at about 40K, indicating recoverable temporary TX/driver buffers rather than a leak.

**Current assessment**

- The likely trigger is the 15-20KB maximum response burst from `/api/history`, which expands the buffer pool.

**Risk**

- A further large request during the trough may fail allocation and the connection may be dropped.

**Status**

- Deferred to the next version.

**Next steps**

Add a zero-risk VERBOSE probe first (print `free` and `blk` before and after `handleClient()`), reproduce `/api/history` once to identify the real owner of the ~31KB, then decide between capping/pagination and throttling. Do not change code before this analysis is complete.

**Related issue:** [#11](https://github.com/silentfox2023/ESP32-DIV/issues/11)

## 3. Occasional first-connection failure in AP mode (P1, next version)

**Symptom**

- When a phone connects to the DroneX / ESP32-DIV hotspot for the first time, it occasionally reports that no IP was obtained or refuses to join.
- Reconnecting once usually succeeds.

**Current assessment**

- The failure happens at the association / DHCP stage, not at the web server stage.
- There are zero HTTP requests during the failure and the heap is healthy, so it is unrelated to the web server or heap usage.
- It is a Wi-Fi coexistence / AP association issue; not fixed in this version.

**Status**

- Deferred to the next version.

**Next steps**

Collect serial logs from the association and DHCP stages, run AP-only versus APSTA comparison experiments, and test a controlled reassociation strategy. Temporary workaround: reconnect once after the first failure, or reboot the device.

## 4. Targets without a valid SN show `MACxxxx` (P2, next version)

**Symptom**

- When a target has no valid serial number, the list shows a `MACxxxx` placeholder.
- The Wi-Fi and BLE observations of the same drone cannot be merged, so two rows appear in the list.
- Within the 30-second window `DRN` briefly over-counts and falls back automatically after the timeout.

**Current assessment**

- By design, the SN is the target identity and the MAC is only a link identity; without an SN there is no safe merge key.
- This is not data corruption but a temporary duplicate count.

**Status**

- Deferred to the next version.

**Next steps**

Evaluate a conservative second criterion (for example model + position / time window), or only flag "possibly duplicate" in the UI without automatic merging. Do not merge by MAC alone, otherwise different links or different targets would be wrongly merged into one row.

## 5. Wi-Fi state not cleaned up when RID Spoof exits (P2, next version)

**Symptom**

- When exiting RID Spoof, the saved mode and AP channel are restored, but `esp_wifi_stop()` is not called consistently and the pre-entry STA state is not restored on all paths.

**Current assessment**

- Not done in this version, to avoid changing the shared Wi-Fi session lifecycle in a feature release.

**Status**

- Deferred to the next version.

**Next steps**

Integrate RID Spoof into the save / restore path of the shared Wi-Fi session, and regression-test both Spoof -> RID Scanner and Spoof -> other Wi-Fi tools.

## 6. 244 pre-existing warnings under strict compile mode (P3, next version)

**Symptom**

- Strict compile mode reports 244 pre-existing warnings, mainly unused functions / variables, `%lu` type mismatches, and `memset` on non-trivial structures.

**Current assessment**

- No runtime impact observed.
- Not cleaned up in this version, to keep the functional changes focused.

**Status**

- Deferred to the next version.

**Next steps**

Open a separate cleanup batch, enable `-Wall -Wextra`, fix by category, and do not mix it with behaviour changes in the same commit.

## 7. BLE `0x0200` draft advertising (reception supported, transmission not supported)

**Conclusion**

- Reception of BLE vendor-specific `0x0200` draft advertising is **supported**; transmission is **not supported**.

**Scope**

- Reception: the DroneX BLE receive path decodes `0x0200` frames as ODID payloads and feeds them into the same target and statistics pipeline as BLE ODID.
- Transmission: no `0x0200` transmit capability is provided; only the simulator injection (`SIM 0200`) remains, for local self-test.
- Counting basis (since 1.9.8): the `0x0200` counter is split into candidate frames and successfully parsed frames. The candidate count is not the number of received RID targets; a device that only broadcasts unrelated vendor data appears in the candidate count and not in the parsed count.

**Reasons**

- `0x0200` is vendor data at the draft stage; reception is cheap to implement and useful for field compatibility.
- Transmission lacks a stable specification and carries high false-positive and maintenance cost with no clear benefit.

**Status**

- Reception supported; transmission not supported (keep the decision record).

## 8. DroneX STA mode occasionally shows a blank history page at low free heap (P2, next version)

**Symptom**

- In STA mode, DroneX occasionally shows a blank history page when the page is opened, and free heap at that moment has dropped to about 10-12K.
- Refreshing the page or reopening it restores the list.

**Current assessment**

- The blank page coincides with the low-heap trough; at that point the history response cannot be built and sent completely.
- It is likely tied to the temporary TX / driver buffers used for the history response, in the same family as the `/pc` heap drop described in Section 2.
- The failure is recoverable and does not affect the persisted history data.

**Status**

- Not fixed in this version. Fixing it would require changes to heap-related logic, which could regress the already-verified normal AP/STA connections.

**Next steps**

Probe free heap before and after the history request in STA mode (same zero-risk VERBOSE probe approach as Section 2), identify whether the trough comes from response buffering or the connection pool, and only then pick a low-risk fix such as capping or paginating the response. Temporary workaround: refresh the page or reopen it.

## 9. Existing functional limitations (still present in 1.9.8)

The items below are not regressions from this round. They are long-standing boundaries or hardware limits, and their behaviour is unchanged in this version.

### 9.1 `ESP_ERR_NO_MEM` transmit failures in Beacon Spammer / Probe Flood

- At very high frame rates the management-frame transmit queue can fill up, and `esp_wifi_80211_tx` returns `ESP_ERR_WIFI_NO_MEM` (257).
- Some frames in that burst are skipped; the feature keeps running and usually recovers on the next transmit interval.
- This is not a crash or a disconnect. When a complete frame sequence matters, lower the rate or use a dedicated test environment.

### 9.2 Heap fragmentation after Packet Monitor

- The capture pool is allocated once on entry and released on exit, but the largest free block can still be fragmented.
- When only the six-slot tier fits, a one-time notice on entry states the degraded slot count and the cause (low headroom or failed allocation); capture continues after confirmation, and the degradation only reduces buffer depth.
- After leaving, a later feature that needs a large contiguous allocation may still degrade, refuse to start, or report low memory; rebooting restores it.
- Capture itself is unaffected. Entering after another large-memory feature is not recommended.

### 9.3 Packet Monitor SD write loss

- About 29% of capture slots are dropped when writing PCAP to SD because the card cannot keep up; the waterfall is unaffected.
- Captures are not guaranteed to be frame-complete. Use a fast card and keep individual sessions short when the capture matters.

### 9.4 Replay Hunt protocols that are not decoded

- Some rolling-code and vendor-proprietary remotes are still not decoded.
- Such captures can now be saved as `RAW-` profiles (with the `RAW / undecoded signal` note), but protocol-level field display and protocol-aware replay are not available for them yet.

### 9.5 NAN on-screen counter below the theoretical total

- NAN frames are received, parsed into targets, and counted into `DRN`. The on-screen `NAN` counter is lower than the theoretical total because Wi-Fi and BLE run in phases and the radio sleeps.
- A two-unit test measured about 81% of the theoretical count. This is a counting-basis difference and does not affect target discovery.

### 9.6 Station Scanner count is low

- The number of stations found is still noticeably lower than in v1.9.2. The station table (96 slots) and hop interval (350 ms) were adjusted, but the count itself is still under investigation.

### 9.7 Deauther channel-change window

- If the router changes channel between two 15-second re-checks, deauth frames keep going to the old channel for up to 15 seconds until the next check corrects it.

### 9.8 HaleHound validation scope

- HaleHound is mostly compile-validated; Station Scanner grading and the Deauther frame-form panel have not been tested on hardware.
- The Airoha Race read-only session, including the link-key read and flash paging added in this version, is **not verified on a real device** because no suitable Airoha RACE device was available.
- The Flock You fingerprint table is **not verified on real Flock hardware**; both its evidence mapping and its false-positive rate still need field confirmation.
- Wi-Fi Beacon has not been soak-tested with multiple clients; the three BLE Beacon presets are only verified to compile and to start advertising.
- After leaving Guardian, part of the heap is not returned. The feature remains usable; this is planned for a later release.

### 9.9 Diagnostic log granularity

- `VERBOSE,0/1` is the unified master switch and is off by default in release builds; most scan, heap and module diagnostics now follow it.
- Since 1.9.8 the heap watermark line printed when a feature is entered or left is always on and does not require `VERBOSE` first; these lines print once per entry and once per exit and do not flood the console from a feature loop.
- A few error/degraded paths still print directly, and there are no `LOG,0-3` levels yet; when finer control is needed, the only option is the master switch.

### 9.10 SubGHz Read list limit and over-long paths

- The list shows at most 16 `.sub` files and says so when more are present. The remaining files stay on the card; move or rename the earlier files and re-enter the module to see them.
- Files whose path is too long are skipped silently and do not appear in the list. Move such files to a shallower folder (the card root, `/subghz` or `/sub`) if they are needed.
- The transmit confirmation page shows at most 19 characters of the file name; the file that is selected and transmitted is still the complete one.

### 9.11 Flock You hit table holds 12 entries

- The hit table keeps at most 12 entries across two pages. A new hit does not push an existing entry out, so check or reset the list promptly when a site survey matters.
- The limit is fixed at 12 and does not scale with free memory.

### 9.12 `/api/drones` returns fewer targets at low free memory

- The target list endpoint now checks free memory before every chunk. At low memory it still returns valid JSON, but the number of targets may be lower than the number actually tracked; refreshing the page restores the full list.
- This is a deliberate degradation: a half-finished response is no longer produced. If only part of the list keeps appearing, free memory is genuinely low — leave other large-memory features or reboot.

### 9.13 BLE extended advertising label

- The Bluetooth report structure on this hardware does not expose a legacy/extended flag, so the BLE4 Legacy vs BLE5 extended label falls back to a length criterion: only advertising data longer than the legacy single-advertisement limit is treated as extended.
- As a result, a target sent over extended advertising but carrying a single 25-byte message may still be labelled `BLE4 Legacy`; anything longer than one 25-byte message is always labelled extended.
- The label affects display and troubleshooting only; decoding, merging and counting are unaffected.

## 10. Related documentation

- Release notes: [RELEASE-NOTES_1.9.8_EN.md](RELEASE-NOTES_1.9.8_EN.md)
- Developer notes: [DEV-NOTES_ESP32-DIV_HaleHound与Drone实现说明.md](DEV-NOTES_ESP32-DIV_HaleHound与Drone实现说明.md)
- README: [README.md](README.md)
