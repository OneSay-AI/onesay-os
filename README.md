# OneSay OS (`v0.1.23`)

Turnkey voice AI firmware for supported screen-equipped ESP32 hardware boards, connecting directly to OneSay Cloud and OneSay Agent Workspace (**Hebo**).

- **One-Click USB Flasher (Personal):** [OneSay Agent Workspace](https://agent.onesay.com) (My Hebo -> USB one-click flash, desktop Chrome or Edge; the OneSay Desktop app does not flash boards)
- **One-Click USB Flasher (Cloud / Developer):** [OneSay Cloud Web Flasher](https://cloud.onesay.com/cloud/devices/flash/) (desktop Chrome or Edge)
- **ESP-Mosaico over Wi-Fi:** Mosaico Vibe Mode 6-digit IDEA code, once the OneSay Hebo listing is live on [mosaico.ai](https://mosaico.ai/zh-hans/software)
- **Developer Guides:**
  - [Rotating Miaoban V2.0 Quickstart](https://developers.onesay.com/docs/guides/rotating-miaoban/)
  - [ESP-Mosaico & OneSay OS Quickstart](https://developers.onesay.com/docs/guides/esp-mosaico/)
  - [OneSay OS Hardware & Chip Capability Library](https://developers.onesay.com/docs/guides/onesay-os-hardware-library/)

---

## Supported Boards (`v0.1.23`)

Every board receives a dedicated, reproducibly built firmware bundle under [GitHub Releases](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.23) (with `manifest.json`, `SHA256SUMS`, and `THIRD_PARTY_NOTICES.txt`):

| Board ID | Hardware Model | Chip & Display | Flash Mode | Built-in Capabilities | Release Bundle |
| --- | --- | --- | --- | --- | --- |
| `waveshare-175c` | Waveshare ESP32-S3-Touch-AMOLED-1.75C | `ESP32-S3`, `466×466` round AMOLED | Full flash + NVS | Full-duplex voice, live captions, Plush Hebo avatar, bilingual UI (`en`/`zh-CN`) | `onesay-os-0.1.23-waveshare-175c.zip` |
| `esp-mosaico` | ESP-Mosaico | `ESP32-S31`, `480×480` rounded-square touchscreen | App-only (`main_app`) | Full-duplex voice, Vibe Mode coexistence, on-screen QR pairing, Plush Hebo avatar | `onesay-os-0.1.23-esp-mosaico.zip` |
| `rotating-miaoban-v20` | Rotating Miaoban V2.0 (`CyberVoc-Board-V2_0`) | `ESP32-S3`, `360×360` round QSPI touchscreen | Full flash + NVS | Dual-mic acoustic DOA tracking, `AA 55` rotating base, `QMI8658A` 6-axis IMU with self-recovery, `AI01H` head-top tap that starts or ends a call, glitch-free `PG2` RTC pad hold | `onesay-os-0.1.23-rotating-miaoban-v20.zip` |

> **Rotating Miaoban V2.0 First-Flash Note:** Plug USB-C into the **head unit** (never reflash the `ESP32-C3` rotating base). When replacing factory firmware (`esp-vocat`) with OneSay OS for the first time, press and hold the power key (`SW3`) until flashing reaches 100%. Once OneSay OS is installed, `PG2` (`GPIO7`) RTC pad hold keeps power latched across software resets and USB updates—all subsequent updates are 100% hands-free.

## Highlights (`v0.1.23`)

- **Smoother Hebo on Rotating Miaoban V2.0:** the screen draws each frame of the animated Hebo at its full 320 px size with one drawing task instead of two, which takes less time per frame on this board, so the animation keeps its frame rate.
- **Tap the head to call Hebo (Rotating Miaoban V2.0):** a tap on the head starts a voice call with Hebo whether the screen is asleep or awake, and a second tap hangs up. The `AI01H` touch is read on its rising edge with a 60 ms debounce in real time, so a hand left on the head never turns into a voice note.
- **Voice notes are not open yet:** holding the talk button, or Hebo on the Rotating Miaoban V2.0 screen, records a note; a note the service refuses is never sent again, and the screen says once that OneSay refused it.
- **Steadier configuration:** a screen layout that arrives while the display is busy is applied at the next configuration read, and device settings are read only under their exact names.
- **Cleaner logs on Rotating Miaoban V2.0:** the screen sleeps without an error line, and `QMI8658A` read failures are summarized once a minute; the IMU still sets itself up again if it stops answering (bounded per boot, without resetting the shared I2C bus).
- **Hebo in English:** the app title, the talk hint and the pairing screens name the product Hebo on every board (the Chinese name stays 喜宝); the Chinese screen fonts are stored compressed and decoded by LVGL itself.
- **Screen text shown as written:** the on-device language layer translates only the firmware's own screen text; text you type (such as Wi-Fi passwords), AI Agent replies, notifications, and app and network names appear exactly as written.
- **On-device screen layout engine:** presets, widget visibility, and Hebo avatar size and position with per-board defaults. Layouts are configured and previewed in OneSay Cloud and OneSay Agent Workspace, and boards connected through the OneSay gateway apply them, with the screen language, live and without a reboot.

---

## Reusable Hardware & Chip Capability Library

OneSay OS layers board wiring and chip drivers strictly as additive external modules with **zero modifications to upstream firmware sources**, keeping upstream synchronization seamless across releases. Reusable chip channels—including `QMI8658A/C` 6-axis IMU, `AI01H` head-top touch, `ES7210` + `esp_apa_doa` dual-mic acoustic DOA, `AA 55` UART rotating base control, glitch-free `PG2/PG1` soft-latch power hold, `BQ27220` fuel gauge, `ST77916` / `CO5300` displays, and `CST816S` touch—are indexed in [`CHIP_CAPABILITY_CATALOG.md`](CHIP_CAPABILITY_CATALOG.md) so new hardware boards using the same chips reuse verified communication channels immediately.

---

## Offline Flashing (`esptool`)

1. Download your board's release archive from [Releases (`v0.1.23`)](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.23) and verify its checksum against `SHA256SUMS.txt`.
2. Extract the archive and check `manifest.json` for exact partition offsets and `chipFamily`.
3. For browser-based one-click flashing with automatic Wi-Fi and device provisioning, use [OneSay Agent Workspace](https://agent.onesay.com) or [OneSay Cloud Web Flasher](https://cloud.onesay.com/cloud/devices/flash/).

---

## Licensing & Third-Party Notices

This repository metadata is licensed under the [Apache License 2.0](LICENSE). Complete third-party component licenses and attributions for every board's firmware binary, including the fonts, symbol glyphs and CA certificate store it embeds, are bundled in each release archive and mirrored under `releases/v0.1.23/<board>/THIRD_PARTY_NOTICES.txt`.
