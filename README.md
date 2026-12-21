# OneSay OS (`v0.1.21`)

Turnkey voice AI firmware for supported screen-equipped ESP32 hardware boards, connecting directly to OneSay Cloud and OneSay Agent Workspace (**Hebo**).

- **One-Click USB Flasher (Personal):** [OneSay Agent Workspace](https://agent.onesay.com) (My Hebo -> USB one-click flash, desktop Chrome or Edge; the OneSay Desktop app does not flash boards)
- **One-Click USB Flasher (Cloud / Developer):** [OneSay Cloud Web Flasher](https://cloud.onesay.com/cloud/devices/flash/) (desktop Chrome or Edge)
- **ESP-Mosaico over Wi-Fi:** Mosaico Vibe Mode 6-digit IDEA code, once the OneSay Hebo listing is live on [mosaico.ai](https://mosaico.ai/zh-hans/software)
- **Developer Guides:**
  - [Rotating Miaoban V2.0 Quickstart](https://developers.onesay.com/docs/guides/rotating-miaoban/)
  - [ESP-Mosaico & OneSay OS Quickstart](https://developers.onesay.com/docs/guides/esp-mosaico/)
  - [OneSay OS Hardware & Chip Capability Library](https://developers.onesay.com/docs/guides/onesay-os-hardware-library/)

---

## Supported Boards (`v0.1.21`)

Every board receives a dedicated, reproducibly built firmware bundle under [GitHub Releases](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.21) (with `manifest.json`, `SHA256SUMS`, and `THIRD_PARTY_NOTICES.txt`):

| Board ID | Hardware Model | Chip & Display | Flash Mode | Built-in Capabilities | Release Bundle |
| --- | --- | --- | --- | --- | --- |
| `waveshare-175c` | Waveshare ESP32-S3-Touch-AMOLED-1.75C | `ESP32-S3`, `466×466` round AMOLED | Full flash + NVS | Full-duplex voice, live captions, Plush Hebo avatar, bilingual UI (`en`/`zh-CN`) | `onesay-os-0.1.21-waveshare-175c.zip` |
| `esp-mosaico` | ESP-Mosaico | `ESP32-S31`, `480×480` rounded-square touchscreen | App-only (`main_app`) | Full-duplex voice, Vibe Mode coexistence, on-screen QR pairing, Plush Hebo avatar | `onesay-os-0.1.21-esp-mosaico.zip` |
| `rotating-miaoban-v20` | Rotating Miaoban V2.0 (`CyberVoc-Board-V2_0`) | `ESP32-S3`, `360×360` round QSPI touchscreen | Full flash + NVS | Dual-mic acoustic DOA tracking, `AA 55` rotating base, `QMI8658A` 6-axis IMU with self-recovery, `AI01H` head-top touch, glitch-free `PG2` RTC pad hold | `onesay-os-0.1.21-rotating-miaoban-v20.zip` |

> **Rotating Miaoban V2.0 First-Flash Note:** Plug USB-C into the **head unit** (never reflash the `ESP32-C3` rotating base). When replacing factory firmware (`esp-vocat`) with OneSay OS for the first time, press and hold the power key (`SW3`) until flashing reaches 100%. Once OneSay OS is installed, `PG2` (`GPIO7`) RTC pad hold keeps power latched across software resets and USB updates—all subsequent updates are 100% hands-free.

## Highlights (`v0.1.21`)

- **Hebo in English:** the app title, the talk hint and the pairing screens name the product Hebo on every board (the Chinese name stays 喜宝).
- **Same fonts, more free flash:** the Chinese screen fonts are stored compressed and decoded by LVGL itself; text looks exactly the same, and nearly 100 KB more flash is free on every board.
- **Options panel in your language:** the options panel's connection-lost message now follows the device language too.
- **IMU self-recovery on Rotating Miaoban V2.0:** if the `QMI8658A` IMU stops answering or loses its settings, OneSay OS probes and configures it again (bounded per boot, cause logged) without resetting the shared I2C bus.
- **Screen text shown as written:** the on-device language layer translates only the firmware's own screen text; text you type (such as Wi-Fi passwords), AI Agent replies, notifications, and app and network names appear exactly as written.
- **On-device screen layout engine:** presets, widget visibility, and Hebo avatar size and position with per-board defaults. Layouts are configured and previewed in OneSay Cloud and OneSay Agent Workspace, and boards connected through the OneSay gateway apply them, with the screen language, live and without a reboot.

---

## Reusable Hardware & Chip Capability Library

OneSay OS layers board wiring and chip drivers strictly as additive external modules with **zero modifications to upstream firmware sources**, keeping upstream synchronization seamless across releases. Reusable chip channels—including `QMI8658A/C` 6-axis IMU, `AI01H` head-top touch, `ES7210` + `esp_apa_doa` dual-mic acoustic DOA, `AA 55` UART rotating base control, glitch-free `PG2/PG1` soft-latch power hold, `BQ27220` fuel gauge, `ST77916` / `CO5300` displays, and `CST816S` touch—are indexed in [`CHIP_CAPABILITY_CATALOG.md`](CHIP_CAPABILITY_CATALOG.md) so new hardware boards using the same chips reuse verified communication channels immediately.

---

## Offline Flashing (`esptool`)

1. Download your board's release archive from [Releases (`v0.1.21`)](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.21) and verify its checksum against `SHA256SUMS.txt`.
2. Extract the archive and check `manifest.json` for exact partition offsets and `chipFamily`.
3. For browser-based one-click flashing with automatic Wi-Fi and device provisioning, use [OneSay Agent Workspace](https://agent.onesay.com) or [OneSay Cloud Web Flasher](https://cloud.onesay.com/cloud/devices/flash/).

---

## Licensing & Third-Party Notices

This repository metadata is licensed under the [Apache License 2.0](LICENSE). Complete third-party component licenses and attributions for every board's firmware binary, including the fonts, symbol glyphs and CA certificate store it embeds, are bundled in each release archive and mirrored under `releases/v0.1.21/<board>/THIRD_PARTY_NOTICES.txt`.
