# OneSay OS (`v0.1.29`)

Turnkey voice AI firmware for supported ESP32 hardware boards, connecting directly to OneSay Cloud and OneSay Agent Workspace (**Hebo**).

- **One-Click USB Flasher (Personal):** [OneSay Agent Workspace](https://agent.onesay.com) (My Hebo -> USB one-click flash, desktop Chrome or Edge; the OneSay Desktop app does not flash boards)
- **One-Click USB Flasher (Cloud / Developer):** [OneSay Cloud Web Flasher](https://cloud.onesay.com/cloud/devices/flash/) (desktop Chrome or Edge; the ESP32-S3 Desk Robot is flashed in Agent Workspace)
- **For now, one-click flashing still installs `0.1.27`:** until the next platform update, OneSay Agent Workspace, the OneSay Cloud Web Flasher and OneSay's websites install `0.1.27` and do not offer sdgoods. To use `0.1.29` now, flash your board's bundle from [Releases](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.29).
- **ESP-Mosaico over Wi-Fi:** Mosaico Vibe Mode 6-digit IDEA code, once the OneSay Hebo listing is live on [mosaico.ai](https://mosaico.ai/zh-hans/software)
- **Developer Guides:**
  - [Rotating Miaoban V2.0 Quickstart](https://developers.onesay.com/docs/guides/rotating-miaoban/)
  - [ESP-Mosaico and Waveshare 1.75C Quickstart](https://developers.onesay.com/docs/guides/esp-mosaico/)
  - [DFRobot DFR1221 Quickstart](https://developers.onesay.com/docs/guides/dfrobot-dfr1221/)
  - [ESP32-S3 Desk Robot Quickstart](https://developers.onesay.com/docs/guides/esp32s3-desk-robot/)
  - [OneSay OS Hardware & Chip Capability Library](https://developers.onesay.com/docs/guides/onesay-os-hardware-library/)

---

## Supported Boards (`v0.1.29`)

Every board receives a dedicated, reproducibly built firmware bundle under [GitHub Releases](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.29) (with `manifest.json`, `SHA256SUMS`, and `THIRD_PARTY_NOTICES.txt`):

| Board ID | Hardware Model | Chip & Display | Flash Mode | Built-in Capabilities | Release Bundle |
| --- | --- | --- | --- | --- | --- |
| `waveshare-175c` | Waveshare ESP32-S3-Touch-AMOLED-1.75C | `ESP32-S3`, `466×466` round AMOLED | Full flash + NVS | Voice with Hebo; echo cancelling at every volume, so you can speak during a reply (it is not heard every time), captions, Plush Hebo avatar, bilingual UI (`en`/`zh-CN`) | `onesay-os-0.1.29-waveshare-175c.zip` |
| `esp-mosaico` | ESP-Mosaico | `ESP32-S31`, `480×480` rounded-square touchscreen | App-only (`main_app`) | Voice with Hebo (take turns), Vibe Mode coexistence, on-screen QR pairing, Plush Hebo avatar | `onesay-os-0.1.29-esp-mosaico.zip` |
| `rotating-miaoban-v20` | Rotating Miaoban V2.0 (`CyberVoc-Board-V2_0`) | `ESP32-S3`, `360×360` round QSPI touchscreen | Full flash + NVS | Dual-mic acoustic DOA tracking, `AA 55` rotating base, `QMI8658A` 6-axis IMU with self-recovery, `AI01H` head-top tap that starts or ends a call, glitch-free `PG2` RTC pad hold | `onesay-os-0.1.29-rotating-miaoban-v20.zip` |
| `dfrobot-dfr1221` | DFRobot DFR1221 Round Display (units sold after July 2025, with a PDM microphone) | `ESP32-S3`, `360×360` round QSPI touchscreen | Full flash + NVS | Voice with Hebo through your powered speaker or headphones, captions, Plush Hebo avatar, bilingual UI (`en`/`zh-CN`) | `onesay-os-0.1.29-dfrobot-dfr1221.zip` |
| `esp32s3-oled-pantilt` | ESP32-S3 Desk Robot | `ESP32-S3`, `128×64` monochrome OLED | Full flash + NVS | Voice with Hebo (take turns), animated eyes, `PAJ7620` hand gestures, two-servo pan-tilt head | [`v0.1.27`](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.27): `onesay-os-0.1.27-esp32s3-oled-pantilt.zip` |
| `sdgoods-round-185` | sdgoods | `ESP32-S3`, `360×360` round QSPI touchscreen | Full flash + NVS (low 16 MB) | Voice with Hebo (take turns), `QMI8658` 6-axis IMU, power-hold latch, battery reading, bilingual UI (`en`/`zh-CN`) | `onesay-os-0.1.29-sdgoods-round-185.zip` |

> **Rotating Miaoban V2.0 First-Flash Note:** Plug USB-C into the **head unit** (never reflash the `ESP32-C3` rotating base). When replacing factory firmware (`esp-vocat`) with OneSay OS for the first time, press and hold the power key (`SW3`) until flashing reaches 100%. Once OneSay OS is installed, `PG2` (`GPIO7`) RTC pad hold keeps power latched across software resets and USB updates—later updates need no key press.

## Highlights (`v0.1.29`)

- **One newly supported board:** adds `sdgoods` (`sdgoods-round-185`).
- **Talking over a reply (Waveshare 1.75C AMOLED):** in a hands-free call, the board cancels its own echo and keeps listening at every volume from 0 to 100, so you can speak while the Agent is speaking. It does not work every time yet: in a test with one board, a sentence spoken over a reply was heard in 2 of 5 tries at volume 50, 3 of 4 at 70, and 2 of 4 at 90. Volume 100 has not been measured. At a high volume, the Agent can also take its own voice for yours and pause.
- **The other boards take turns:** they do not listen while the Agent is speaking.
- **ESP32-S3 Desk Robot:** it is not part of this release and stays at `v0.1.27`.
- **Sound settings (ESP32-S3 Desk Robot):** in OneSay Agent Workspace and OneSay Cloud you can now set the robot's speaker volume, turn the speaker off and on, and raise the microphone gain from 30 dB up to 36 dB. While the robot is online and not in a call, it takes a change within an hour; to apply it right away, restart the robot.
- **Call captions (boards with a touchscreen):** in a hands-free call, captions fill up to three lines and roll line by line; they stay in place when the voice ends.
- **No empty boxes (boards with a touchscreen):** signs such as ℃, accented letters, Greek, Cyrillic and most Chinese and Japanese characters are drawn; no character shows as an empty box.
- **Private by design:** the log on the USB port holds neither what you say nor the names of Wi-Fi networks, the board does not send the name of your Wi-Fi network, and no server can fetch the board's log.
- **OneSay servers only:** a board signs in to, and sends voice and account data to, only the OneSay environment its firmware was made for. A board whose saved pairing points elsewhere asks to be paired again. Firmware updates are accepted only from OneSay's servers.
- **ESP32-S3 Desk Robot gestures:** the robot ignores gestures while its head moves and for about half a second after, so it does not mistake its own movement for your hand. This board is updated over USB only.
- **Tap the head to call Hebo (Rotating Miaoban V2.0):** a tap on the head starts a voice call with Hebo whether the screen is asleep or awake, and a second tap hangs up. The `AI01H` touch is read on its rising edge with a 60 ms debounce in real time, so a hand left on the head never turns into a voice note.
- **Voice notes are not open yet:** holding the talk button, or Hebo on the Rotating Miaoban V2.0 screen, records a note; a note the service refuses is never sent again, and the screen says once that OneSay refused it.
- **Steadier configuration:** a screen layout that arrives while the display is busy is applied at the next configuration read, and device settings are read only under their exact names.
- **Cleaner logs on Rotating Miaoban V2.0:** the screen sleeps without an error line, and `QMI8658A` read failures are summarized once a minute; the IMU still sets itself up again if it stops answering (bounded per boot, without resetting the shared I2C bus).
- **Hebo in English:** the app title, the talk hint and the pairing screens name the product Hebo on every board (the Chinese name stays 喜宝); the Chinese screen fonts are stored compressed and decoded by LVGL itself.
- **Screen text shown as written:** the on-device language layer translates only the firmware's own screen text; text you type (such as Wi-Fi passwords), AI Agent replies, notifications, and app and network names appear exactly as written.
- **On-device screen layout engine:** presets, widget visibility, and Hebo avatar size and position with per-board defaults. Layouts are configured and previewed in OneSay Cloud and OneSay Agent Workspace, and boards connected through the OneSay gateway apply them, with the screen language, live and without a reboot.

---

## Reusable Hardware & Chip Capability Library

OneSay OS adds board wiring and chip drivers as external modules: **no board or chip feature changes the upstream firmware source**. The only patches to that source are small and shared by every board: the choice of screen language and the list of product server hosts. Reusable chip channels—including `QMI8658A/C` 6-axis IMU, `AI01H` head-top touch, `ES7210` + `esp_apa_doa` dual-mic acoustic DOA, `AA 55` UART rotating base control, glitch-free `PG2/PG1` soft-latch power hold, `BQ27220` fuel gauge, `ST77916` / `CO5300` displays, and `CST816S` touch, codec-less I2S audio, `SSD1306` OLED, `PAJ7620` gestures, and pan-tilt servos—are indexed in [`CHIP_CAPABILITY_CATALOG.md`](CHIP_CAPABILITY_CATALOG.md) so new hardware boards using the same chips reuse verified communication channels immediately.

---

## Offline Flashing (`esptool`)

1. Download your board's release archive from [Releases (`v0.1.29`)](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.29) and verify its checksum against `SHA256SUMS.txt`.
2. Extract the archive and check `manifest.json` for exact partition offsets and `chipFamily`.
3. For browser-based one-click flashing with automatic Wi-Fi and device provisioning, use [OneSay Agent Workspace](https://agent.onesay.com) or [OneSay Cloud Web Flasher](https://cloud.onesay.com/cloud/devices/flash/).

---

## Licensing & Third-Party Notices

This repository metadata is licensed under the [Apache License 2.0](LICENSE). Third-party component licenses and attributions for each board's firmware binary, including the fonts, symbol glyphs and CA certificate store it embeds, are bundled in each release archive and mirrored under `releases/v0.1.29/<board>/THIRD_PARTY_NOTICES.txt`.
