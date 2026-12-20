# OneSay OS (`v0.1.20`)

Turnkey voice AI firmware for supported screen-equipped ESP32 hardware boards, connecting directly to OneSay Cloud and OneSay Agent Workspace (**Xibao**).

- **One-Click USB Flasher (Personal):** [OneSay Agent Workspace](https://agent.onesay.com) (My Xibao -> USB one-click flash, desktop Chrome or Edge; the OneSay Desktop app does not flash boards)
- **One-Click USB Flasher (Cloud / Developer):** [OneSay Cloud Web Flasher](https://cloud.onesay.com/cloud/devices/flash/) (desktop Chrome or Edge)
- **Developer Guides:**
  - [Rotating Miaoban V2.0 Quickstart](https://developers.onesay.com/docs/guides/rotating-miaoban/)
  - [ESP-Mosaico & OneSay OS Quickstart](https://developers.onesay.com/docs/guides/esp-mosaico/)
  - [OneSay OS Hardware & Chip Capability Library](https://developers.onesay.com/docs/guides/onesay-os-hardware-library/)

---

## Supported Boards (`v0.1.20`)

Every board receives a dedicated, reproducibly built firmware bundle under [GitHub Releases](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.20) (with `manifest.json`, `SHA256SUMS`, and `THIRD_PARTY_NOTICES.txt`):

| Board ID | Hardware Model | Chip & Display | Flash Mode | Built-in Capabilities | Release Bundle |
| --- | --- | --- | --- | --- | --- |
| `waveshare-175c` | Waveshare ESP32-S3-Touch-AMOLED-1.75C | `ESP32-S3`, `466×466` round AMOLED | Full flash + NVS | Full-duplex voice, live captions, Plush Xibao avatar, bilingual UI (`en`/`zh-CN`) | `onesay-os-0.1.20-waveshare-175c.zip` |
| `esp-mosaico` | ESP-Mosaico | `ESP32-S31`, `480×480` rounded-square touchscreen | App-only (`main_app`) | Full-duplex voice, Vibe Mode coexistence, on-screen QR pairing, Plush Xibao avatar | `onesay-os-0.1.20-esp-mosaico.zip` |
| `rotating-miaoban-v20` | Rotating Miaoban V2.0 (`CyberVoc-Board-V2_0`) | `ESP32-S3`, `360×360` round QSPI touchscreen | Full flash + NVS | Dual-mic acoustic DOA tracking, `AA 55` rotating base, `QMI8658A` 6-axis IMU, `AI01H` head-top touch, glitch-free `PG2` RTC pad hold | `onesay-os-0.1.20-rotating-miaoban-v20.zip` |

> **Rotating Miaoban V2.0 First-Flash Note:** Plug USB-C into the **head unit** (never reflash the `ESP32-C3` rotating base). When replacing factory firmware (`esp-vocat`) with OneSay OS for the first time, press and hold the power key (`SW3`) until flashing reaches 100%. Once OneSay OS is installed, `PG2` (`GPIO7`) RTC pad hold keeps power latched across software resets and USB updates—all subsequent updates are 100% hands-free.

## Highlights (`v0.1.20`)

- **Screen text shown as written:** the on-device language layer translates only the firmware's own screen text; text you type (such as Wi-Fi passwords), AI Agent replies, notifications, and app and network names appear exactly as written.
- **Smooth on-screen text:** 4-bpp anti-aliased Chinese status bar and title fonts, with a 6,763-glyph `GB2312` fallback font for conversation text, and live streaming call captions.
- **Steadier speaker button and clearer talk hints:** on Rotating Miaoban V2.0 the speaker button no longer jumps when pressed; the talk hint names each board's own button in Simplified Chinese.
- **On-device screen layout engine:** presets, widget visibility, and Xibao avatar size and position with per-board defaults. Layouts can be configured and previewed in OneSay Cloud and OneSay Agent Workspace now; boards connected through the OneSay gateway start applying them, without a reboot, in an upcoming platform update.

---

## Reusable Hardware & Chip Capability Library

OneSay OS layers board wiring and chip drivers strictly as additive external modules with **zero modifications to upstream firmware sources**, keeping upstream synchronization seamless across releases. Reusable chip channels—including `QMI8658A/C` 6-axis IMU, `AI01H` head-top touch, `ES7210` + `esp_apa_doa` dual-mic acoustic DOA, `AA 55` UART rotating base control, glitch-free `PG2/PG1` soft-latch power hold, `BQ27220` fuel gauge, `ST77916` / `CO5300` displays, and `CST816S` touch—are indexed in [`CHIP_CAPABILITY_CATALOG.md`](CHIP_CAPABILITY_CATALOG.md) so new hardware boards using the same chips reuse verified communication channels immediately.

---

## Offline Flashing (`esptool`)

1. Download your board's release archive from [Releases (`v0.1.20`)](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.20) and verify its checksum against `SHA256SUMS.txt`.
2. Extract the archive and check `manifest.json` for exact partition offsets and `chipFamily`.
3. For browser-based one-click flashing with automatic Wi-Fi and device provisioning, use [OneSay Agent Workspace](https://agent.onesay.com) or [OneSay Cloud Web Flasher](https://cloud.onesay.com/cloud/devices/flash/).

---

## Licensing & Third-Party Notices

This repository metadata is licensed under the [Apache License 2.0](LICENSE). Complete third-party component licenses and attributions for every board's firmware binary are bundled in each release archive and mirrored under `releases/v0.1.20/<board>/THIRD_PARTY_NOTICES.txt`.
