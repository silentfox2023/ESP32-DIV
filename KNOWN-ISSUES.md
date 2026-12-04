# ESP32-DIV v1.9.5 Known Issues and Next-Version Plan

> Scope: `v1.9.5` (build 2026-12-04).
> This file tracks known issues, next-version plans, and key status updates. Fixed items are listed in the release notes.
> The corresponding GitHub issues are open in `silentfox2023/ESP32-DIV`; titles and numbers are given in each section.
> Updated 2026-12-04: NAN reception was confirmed working through two-unit mutual testing, and the original issue #5 is closed. The DroneX web streaming loop-freeze has been fixed and flash-verified. All other remaining items are deferred to the next version.

## 1. Priority overview

| Status | Priority | Issue | GitHub issue | Next-version action |
| --- | --- | --- | --- | --- |
| Verified working | P0 (closed) | NAN reception | [#5](https://github.com/silentfox2023/ESP32-DIV/issues/5) (closed) | No action needed; two-unit mutual test passed |
| Fixed / verified | P1 | DroneX web streaming chunking blocks the main loop (loop freeze) | Local record | Fixed this round and flash-verified; see Section 3 |
| Next version | P1 | AP mode `/pc` heavy load drops free heap by about 31K in one step | [#11](https://github.com/silentfox2023/ESP32-DIV/issues/11) | Add a VERBOSE probe to locate the 31K owner, then choose capping / pagination / throttling |
| Next version | P1 | Occasional first-connection failure in AP mode | [#6](https://github.com/silentfox2023/ESP32-DIV/issues/6) | Collect association / DHCP logs; run an AP-only / APSTA comparison |
| Next version | P2 | Targets without a valid SN cannot be merged across links | [#7](https://github.com/silentfox2023/ESP32-DIV/issues/7) | Evaluate a conservative second criterion; do not merge by MAC |
| Next version | P2 | RID Spoof exit does not call `esp_wifi_stop` / does not restore STA | [#8](https://github.com/silentfox2023/ESP32-DIV/issues/8) | Unify with the shared Wi-Fi session layer |
| Next version | P3 | 244 pre-existing warnings under strict compile mode | [#9](https://github.com/silentfox2023/ESP32-DIV/issues/9) | Handle as a separate cleanup batch, not mixed with feature changes |
| Not planned | Non-goal | BLE `0x0200` draft advertising | [#10](https://github.com/silentfox2023/ESP32-DIV/issues/10) | Explicitly not planned; keep the decision record |

## 2. NAN reception verified working (formerly P0, #5 closed)

**Measured (2026-12-04, two-unit mutual test)**

- The transmitting unit ran RID Spoof in two-segment transmission with `nan_ok=1320` and `nan_fail=0`, that is, 10 frames per second, one per each of the 10 identities.
- The receiving unit's RID Scanner displayed `NAN=552`; new targets appeared in the list and `DRN` grew with NAN, showing that the frames were received and successfully parsed into targets rather than only counted by the driver.
- Conclusion: the NAN transmit and receive path works; the earlier conclusion that "the receiver receives no frames" is withdrawn. GitHub #5 was updated with the above measurements and closed.

## 3. DroneX web streaming chunking blocks the main loop (fixed and flash-verified, P1)

**Symptom**

- When a browser or phone stops ACKing a large JSON response (zero window) or the link drops, `sendContent` retries inside `WiFiClient::write` for about 1 second x 10 attempts, blocking the main loop for up to about 10 seconds; buttons, screen refresh, and RID packet reception all stall during this time.

**Current assessment**

- The root cause is not checking the TCP send buffer before writing. lwIP 2.1.2 does not implement `FIONWRITE` / `SO_SNDBUF`, so the connection's `tcp_pcb` `tcp_sndbuf` must be read directly.

**Status**

- Fixed and flash-verified: the writable space is probed before writing, waiting at most 200 ms; if the data does not fit, the connection is closed directly instead of entering the core's long retry path. The code change was delivered in another session and has been flashed and verified; this round updates the documentation and issue.

## 4. Occasional first-connection failure in AP mode (P1, next version)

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

## 5. Targets without a valid SN show `MACxxxx` (P2, next version)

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

## 6. Wi-Fi state not cleaned up when RID Spoof exits (P2, next version)

**Symptom**

- When exiting RID Spoof, the saved mode and AP channel are restored, but `esp_wifi_stop()` is not called consistently and the pre-entry STA state is not restored on all paths.

**Current assessment**

- Explicitly not done this round, to avoid changing the shared Wi-Fi session lifecycle in an RID-focused release.

**Status**

- Deferred to the next version.

**Next steps**

Integrate RID Spoof into the save / restore path of the shared Wi-Fi session, and regression-test both Spoof -> RID Scanner and Spoof -> other Wi-Fi tools.

## 7. 244 pre-existing warnings under strict compile mode (P3, next version)

**Symptom**

- Strict compile mode reports 244 pre-existing warnings, mainly unused functions / variables, `%lu` type mismatches, and `memset` on non-trivial structures.

**Current assessment**

- No runtime impact observed.
- Not cleaned up in this version, to keep the functional changes focused.

**Status**

- Deferred to the next version.

**Next steps**

Open a separate cleanup batch, enable `-Wall -Wextra`, fix by category, and do not mix it with behaviour changes in the same commit.

## 8. BLE `0x0200` draft advertising (explicitly not planned)

**Conclusion**

- Support for the BLE vendor-specific `0x0200` draft advertising is **explicitly not planned** and is not on the next-version plan.

**Reasons**

- `0x0200` is vendor data at the draft stage, not a stable ASTM F3411 / GB 46750 broadcast.
- Compared with the already supported Wi-Fi Beacon, NAN, and BLE ODID paths, its field value is low.
- It adds maintenance cost and false-positive risk without a clear user benefit.

**Status**

- Not planned (keep the decision record).

**Next steps**

None. Keep the issue as a public decision record; the implemented RID paths remain Wi-Fi Beacon, NAN, and BLE ODID.

## 9. AP mode `/pc` heavy load drops free heap by about 31K (P1, next version)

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

## 10. Related documentation

- Release notes: [GitHub Releases](https://github.com/silentfox2023/ESP32-DIV/releases)
- Drone feature guide: [Drone_Feature.md](Drone_Feature.md)
- README: [README.md](README.md)
