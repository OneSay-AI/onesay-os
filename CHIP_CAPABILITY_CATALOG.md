# OneSay OS Hardware & Chip Capability Catalog

All verified, reusable chip and peripheral channels internalized in the current OneSay OS release (`v0.1.24`). Every capability runs as an additive external module with **zero upstream firmware source modifications**.

| Capability ID | Chip / Peripheral | Bus / Interface | Summary | Verified On |
| --- | --- | --- | --- | --- |
| `cap-display-co5300-amoled` | `CO5300` (`466×466` AMOLED) | QSPI | Round AMOLED display driver with LVGL integration | `waveshare-175c` |
| `cap-display-st77916-qspi` | `ST77916` (`360×360` LCD) | QSPI | Round LCD display driver + `360×360` responsive pairing QR | `rotating-miaoban-v20`, `dfrobot-dfr1221` |
| `cap-screen-esp-iris` | `ESP-Iris` (`480×480` Vibe Mode) | RGB / SPI | Coexistence display bridge preserving Vibe Mode | `esp-mosaico` |
| `cap-touch-cst816s` | `CST816S` capacitive touch | I2C (`0x15`) | Round touchscreen input with optional interrupt pin | `rotating-miaoban-v20`, `dfrobot-dfr1221` |
| `cap-touch-ic-ai01h` | `AI01H` single-key touch IC | Digital GPIO (active-high) | Head-top tap that starts or ends a call (asleep or awake), rising edge only with a 60 ms real-time debounce and an 800 ms cooldown | `rotating-miaoban-v20` |
| `cap-imu-qmi8658` | `QMI8658A` / `QMI8658C` 6-axis IMU | Shared I2C (`0x6A` / `0x6B`) | Little-endian `±8g` / `±512 dps` polling, vigorous shake reaction, asleep lift-to-wake, and bounded per-boot self-recovery (locked re-probe and reconfigure, no shared-bus reset) | `rotating-miaoban-v20` |
| `cap-audio-dual-mic-doa` | `ES7210` + `esp_apa_doa` (`1.0.0`) | I2S codec data decorator | Zero-patch dual-mic acoustic DOA (`0°–180°`) with active-listening gate, speech-energy threshold, speaker echo hold, and stepper-motor noise blanking | `rotating-miaoban-v20` |
| `cap-base-uart-aa55` | Rotating stepper-motor base (`ESP32-C3`) | UART (`115200 8N1`, `AA 55`) | Non-blocking binary angle/action framing + heartbeat online tracking | `rotating-miaoban-v20` |
| `cap-power-pmos-soft-latch` | `PG2` PMOS soft-latch + `PG1` power key | RTC GPIO + `gpio_hold_en` | Early C-constructor glitch-free power hold surviving software & USB resets; clean release on long-press power-off | `rotating-miaoban-v20` |
| `cap-gauge-bq27220` | `BQ27220` fuel gauge | Shared I2C (`0x55`) | Battery SOC/voltage/charging status with wall-charger detection | `rotating-miaoban-v20`, `esp-mosaico` |
| `cap-audio-codecless-i2s` | PDM or I2S microphone + I2S DAC or amplifier, no codec chip | I2S / PDM | One capability for boards whose audio has no codec chip | `dfrobot-dfr1221`, `esp32s3-oled-pantilt` |
| `cap-display-ssd1306-i2c` | `SSD1306` (`128×64` mono OLED) | I2C (`0x3C` / `0x3D`) | ESP-IDF's own panel driver on the board's shared bus, which is never reset | `esp32s3-oled-pantilt` |
| `cap-expressive-eyes-mono` | Any 1-bit screen | — | Two animated eyes with 11 expressions, blinks and gaze | `esp32s3-oled-pantilt` |
| `cap-gesture-paj7620` | `PAJ7620U2` gesture sensor | I2C (`0x73`) | Nine gestures recognised by the sensor, with the board's mounting orientation | `esp32s3-oled-pantilt` |
| `cap-servo-pantilt-ledc` | Two PWM hobby servos (pan and tilt) | LEDC (`espressif/servo`) | Pan-tilt head with soft limits, speed and acceleration limits, nod, shake and look | `esp32s3-oled-pantilt` |

See the full developer guide at [OneSay OS Hardware & Chip Capability Library](https://developers.onesay.com/docs/guides/onesay-os-hardware-library/).
