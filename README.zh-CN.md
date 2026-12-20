# OneSay OS（`v0.1.20`）

面向支持屏幕的 ESP32 硬件开发板的开箱即用语音 AI 固件，直连 OneSay Cloud 与 OneSay Agent Workspace（**喜宝**）。

- **一键 USB 烧录（个人空间推荐）：** [OneSay Agent Workspace](https://agent.onesay.com)（我的喜宝 -> USB一键烧录，桌面版 Chrome / Edge；OneSay Desktop 桌面客户端不支持烧录开发板）
- **一键 USB 烧录（云控制台）：** [OneSay Cloud Web Flasher](https://cloud.onesay.com/zh-CN/cloud/devices/flash/)（桌面端 Chrome / Edge）
- **开发者文档与上手指南：**
  - [旋转喵伴 V2.0 快速入门](https://developers.onesay.com/zh-CN/docs/guides/rotating-miaoban/)
  - [ESP-Mosaico 与 OneSay OS 快速入门](https://developers.onesay.com/zh-CN/docs/guides/esp-mosaico/)
  - [OneSay OS 硬件与芯片能力支持库](https://developers.onesay.com/zh-CN/docs/guides/onesay-os-hardware-library/)

---

## 支持硬件列表（`v0.1.20`）

每款支持板型均在 [GitHub Releases (`v0.1.20`)](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.20) 提供独立、字节级可复现的专属固件包（内含 `manifest.json`、`SHA256SUMS` 与 `THIRD_PARTY_NOTICES.txt`）：

| 板型 ID | 硬件型号 | 主控与屏幕 | 烧录方式 | 内置硬件能力 | 发布固件包 |
| --- | --- | --- | --- | --- | --- |
| `waveshare-175c` | 微雪 ESP32-S3-Touch-AMOLED-1.75C | `ESP32-S3`，`466×466` 圆形 AMOLED | 全量烧录 + NVS | 全双工语音对话、实时字幕、喜宝动态形象、中英双语界面 | `onesay-os-0.1.20-waveshare-175c.zip` |
| `esp-mosaico` | ESP-Mosaico | `ESP32-S31`，`480×480` 圆角方形触摸屏 | 应用分区更新（`main_app`） | 全双工语音、Vibe Mode 共存、屏幕二维码配对、喜宝动态形象 | `onesay-os-0.1.20-esp-mosaico.zip` |
| `rotating-miaoban-v20` | 旋转喵伴 V2.0（`CyberVoc-Board-V2_0`） | `ESP32-S3`，`360×360` 圆形 QSPI 触摸屏 | 全量烧录 + NVS | 双麦听声辨位 DOA 转向、`AA 55` 旋转底座、`QMI8658A` 6 轴陀螺仪、`AI01H` 头顶触摸、`PG2` 跨重启免按键供电保持 | `onesay-os-0.1.20-rotating-miaoban-v20.zip` |

> **旋转喵伴 V2.0 首次烧录提示：** 请将 USB-C 数据线插入**头部主体**接口（请勿改刷 `ESP32-C3` 旋转底座）。首次从出厂固件（`esp-vocat`）替换为 OneSay OS 时，请持续按住电源键（`SW3`）直至烧录达到 100%；安装 OneSay OS 后，`PG2`（`GPIO7`）RTC 引脚保持会在软件重启与 USB 更新期间持续锁住供电，后续更新 100% 免按键。

## 版本亮点（`v0.1.20`）

- **屏幕文字按原文显示：** 设备端语言层只翻译固件自身的界面文字；你输入的文字（例如 Wi-Fi 密码）、AI Agent 回复、通知以及应用和网络名称都按原文显示。
- **平滑的屏幕文字：** 状态栏与标题采用 4-bpp 抗锯齿中文字体，对话文字配有 6,763 字 `GB2312` 回退字库，通话字幕实时流式显示。
- **更稳定的扬声器按钮与更清楚的对话提示：** 旋转喵伴 V2.0 的扬声器按钮按下时不再跳动；对话提示会用简体中文说明各开发板自己的按键。
- **设备端屏幕布局引擎：** 支持预设、组件显示与喜宝形象大小和位置，并按板型提供默认布局。布局现已可在 OneSay Cloud 与 OneSay Agent Workspace 中配置和预览；通过 OneSay 网关连接的开发板将在后续平台更新中免重启应用这些布局。

---

## 可复用硬件与芯片能力支持库

OneSay OS 采用**零上游源码修改**的附加式模块化架构，确保随上游固件无障碍同步升级。包括 `QMI8658A/C` 6 轴陀螺仪、`AI01H` 头顶触摸、`ES7210` + `esp_apa_doa` 双麦听声辨位、`AA 55` 旋转底座串口协议、`PG2/PG1` 无毛刺软锁供电保持、`BQ27220` 电量计、`ST77916` / `CO5300` 显示屏与 `CST816S` 触摸屏在内的 10 条已验证芯片通道均已沉淀至 [`CHIP_CAPABILITY_CATALOG.md`](CHIP_CAPABILITY_CATALOG.md)，后续新硬件遇到同类型芯片即可直接复用已跑通的通信通道与架构。

---

## 许可与第三方声明

本仓库元数据采用 [Apache License 2.0](LICENSE) 许可。每款开发板固件二进制所包含的全部第三方组件许可与归属声明均随固件包提供，并在 `releases/v0.1.20/<board>/THIRD_PARTY_NOTICES.txt` 中公开展示。
