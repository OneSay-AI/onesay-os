# OneSay OS（`v0.1.29`）

面向ESP32硬件开发板的开箱即用语音AI固件，直连OneSay Cloud与OneSay Agent Workspace（**喜宝**）。

- **一键USB烧录（个人空间推荐）**：[OneSay Agent Workspace](https://agent.onesay.com)（我的喜宝 -> USB一键烧录，桌面版Chrome / Edge；OneSay Desktop桌面客户端不支持烧录开发板）
- **一键USB烧录（云控制台）**：[OneSay Cloud Web Flasher](https://cloud.onesay.com/zh-CN/cloud/devices/flash/)（桌面版Chrome / Edge；ESP32-S3桌面机器人在Agent Workspace中烧录）
- **一键烧录目前仍安装`0.1.27`**：在下一次平台更新之前，OneSay Agent Workspace、OneSay Cloud网页烧录器以及OneSay的开发者网站和官网安装的都是`0.1.27`，也没有sdgoods。现在就要使用`0.1.29`，请从[Releases](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.29)下载并烧录对应开发板的固件包。
- **ESP-Mosaico无线安装**：喜宝在[mosaico.ai](https://mosaico.ai/zh-hans/software)上架后，可在Mosaico Vibe Mode中输入6位IDEA码安装
- **开发者文档与上手指南**：
  - [旋转喵伴V2.0快速入门](https://developers.onesay.com/zh-CN/docs/guides/rotating-miaoban/)
  - [ESP-Mosaico和Waveshare 1.75C快速入门](https://developers.onesay.com/zh-CN/docs/guides/esp-mosaico/)
  - [DFRobot DFR1221快速入门](https://developers.onesay.com/zh-CN/docs/guides/dfrobot-dfr1221/)
  - [ESP32-S3桌面机器人快速入门](https://developers.onesay.com/zh-CN/docs/guides/esp32s3-desk-robot/)
  - [OneSay OS硬件与芯片能力支持库](https://developers.onesay.com/zh-CN/docs/guides/onesay-os-hardware-library/)

---

## 支持硬件列表（`v0.1.29`）

每款支持板型均在[GitHub Releases（`v0.1.29`）](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.29)提供独立、可复现的专属固件包（内含`manifest.json`、`SHA256SUMS`与`THIRD_PARTY_NOTICES.txt`）：

| 板型ID | 硬件型号 | 主控与屏幕 | 烧录方式 | 内置硬件能力 | 发布固件包 |
| --- | --- | --- | --- | --- | --- |
| `waveshare-175c` | 微雪ESP32-S3-Touch-AMOLED-1.75C | `ESP32-S3`，`466×466`圆形AMOLED | 全量烧录 + NVS | 与喜宝语音对话；任何音量都开启回声消除，喜宝说话时也可以开口（不是每次都能听到）、字幕、喜宝动态形象、中英双语界面 | `onesay-os-0.1.29-waveshare-175c.zip` |
| `esp-mosaico` | ESP-Mosaico | `ESP32-S31`，`480×480`圆角方形触摸屏 | 应用分区更新（`main_app`） | 与喜宝语音对话（轮流说话）、Vibe Mode共存、屏幕二维码配对、喜宝动态形象 | `onesay-os-0.1.29-esp-mosaico.zip` |
| `rotating-miaoban-v20` | 旋转喵伴V2.0（`CyberVoc-Board-V2_0`） | `ESP32-S3`，`360×360`圆形QSPI触摸屏 | 全量烧录 + NVS | 双麦听声辨位DOA转向、`AA 55`旋转底座、可自动恢复的`QMI8658A` 6轴陀螺仪、`AI01H`头顶轻点通话、`PG2`跨重启免按键供电保持 | `onesay-os-0.1.29-rotating-miaoban-v20.zip` |
| `dfrobot-dfr1221` | DFRobot DFR1221圆屏（2025年7月之后出售、配PDM麦克风的批次） | `ESP32-S3`，`360×360`圆形QSPI触摸屏 | 全量烧录 + NVS | 外接有源音箱或耳机与喜宝语音对话、字幕、喜宝动态形象、中英双语界面 | `onesay-os-0.1.29-dfrobot-dfr1221.zip` |
| `esp32s3-oled-pantilt` | ESP32-S3桌面机器人 | `ESP32-S3`，`128×64`单色OLED | 全量烧录 + NVS | 与喜宝语音对话（轮流说话）、动态眼睛、`PAJ7620`手势、双舵机云台头部 | [`v0.1.27`](https://github.com/OneSay-AI/onesay-os/releases/tag/v0.1.27)：`onesay-os-0.1.27-esp32s3-oled-pantilt.zip` |
| `sdgoods-round-185` | sdgoods | `ESP32-S3`，`360×360`圆形QSPI触控屏 | 全量烧录 + NVS（低16 MB） | 与喜宝语音对话（轮流说话）、`QMI8658`六轴陀螺仪、供电保持锁存、电量读取、中英双语界面 | `onesay-os-0.1.29-sdgoods-round-185.zip` |

> **旋转喵伴V2.0首次烧录提示**：请将USB-C数据线插入**头部主体**接口（请勿改刷`ESP32-C3`旋转底座）。首次从出厂固件（`esp-vocat`）替换为OneSay OS时，请持续按住电源键（`SW3`）直至烧录达到100%；安装OneSay OS后，`PG2`（`GPIO7`）RTC引脚保持会在软件重启与USB更新期间持续锁住供电，后续更新无需按键。

## 版本亮点（`v0.1.29`）

- **新增一款支持开发板**：`sdgoods`（`sdgoods-round-185`）。
- **边说边听（Waveshare 1.75C AMOLED）**：免提通话中，音量从0到100，开发板都会消除自己的回声并持续收音，Agent说话时你可以直接开口。目前不是每次都有效：用一块开发板测试，在Agent说话时说一句话，音量50时5次听到2次，音量70时4次听到3次，音量90时4次听到2次；音量100还没有测过。音量较高时，Agent也可能把自己的声音当成你的声音而停顿。
- **其他开发板轮流说话**：Agent说话时不会收音。
- **ESP32-S3桌面机器人**：不在本版中，仍使用`v0.1.27`。
- **声音设置（ESP32-S3桌面机器人）**：在OneSay Agent Workspace和OneSay Cloud中，现在可以调节机器人的扬声器音量、开关扬声器，并把麦克风增益从30 dB调高到最多36 dB。机器人联网且不在通话中时，一小时内生效；重启机器人立刻生效。
- **通话字幕（带触摸屏的开发板）**：免提通话的字幕最多显示三行，逐行滚动；说完后字幕留在原位。
- **没有空方框（带触摸屏的开发板）**：℃等符号、带重音的字母、希腊字母、西里尔字母，以及绝大多数汉字和日文汉字都能正常显示，任何字都不会变成空方框。
- **隐私**：USB串口日志不包含你说的话和Wi-Fi名称，开发板不上传你的Wi-Fi名称，服务器也无法读取开发板的日志。
- **只连接OneSay服务器**：开发板只登录其固件所属的OneSay环境，语音和账号数据也只发送到该环境。如果已保存的配对指向其他地址，开发板会提示重新配对。固件更新只接受来自OneSay服务器的版本。
- **ESP32-S3桌面机器人的手势**：头部转动时和停下后约半秒内，机器人不响应手势，以免把自身的转动误认成你的手势。这款开发板只能通过USB更新。
- **点一下头顶就和喜宝通话（旋转喵伴V2.0）**：无论息屏还是亮屏，轻点一下头顶即可与喜宝发起语音通话，再点一下挂断。`AI01H`触摸只认上升沿，并按实际时间做60 ms防抖，手一直放在头顶也不会变成语音留言。
- **语音留言未开放**：按住通话键，或在旋转喵伴V2.0上按住屏幕上的喜宝，会录制留言；被服务拒绝的留言不会再重复发送，屏幕只提示一次OneSay拒绝了这条消息。
- **配置更可靠**：显示忙碌时收到的屏幕布局会在下一次读取配置时应用，设备设置只按准确的名称读取。
- **旋转喵伴V2.0日志更干净**：息屏时不再记录错误；`QMI8658A`读取失败每分钟汇总一次；陀螺仪停止应答时仍会自动重新配置（每次开机有次数上限，不会复位共享I2C总线）。
- **英文名为Hebo**：英文界面的应用标题、对话提示和配对界面显示Hebo，中文界面仍为喜宝；中文界面字体压缩存储，由LVGL自身解码。
- **屏幕文字按原文显示**：设备端语言层只翻译固件自身的界面文字；你输入的文字（例如Wi-Fi密码）、AI Agent回复、通知以及应用和网络名称都按原文显示。
- **设备端屏幕布局引擎**：支持预设、组件显示与喜宝形象大小和位置，并按板型提供默认布局。布局可在OneSay Cloud与OneSay Agent Workspace中配置和预览；通过OneSay网关连接的开发板会免重启实时应用这些布局和屏幕语言。

---

## 可复用硬件与芯片能力支持库

OneSay OS以外部模块的形式加入板级接线与芯片驱动，**开发板与芯片功能不修改上游固件源码**。对上游源码的补丁只有所有开发板共用的两处小改动：屏幕语言选择和产品服务器主机列表。包括`QMI8658A/C` 6轴陀螺仪、`AI01H`头顶触摸、`ES7210` + `esp_apa_doa`双麦听声辨位、`AA 55`旋转底座串口协议、`PG2/PG1`无毛刺软锁供电保持、`BQ27220`电量计、`ST77916` / `CO5300`显示屏、`CST816S`触摸屏、无编解码芯片的I2S音频、`SSD1306` OLED、`PAJ7620`手势和双舵机云台在内的芯片通道均已沉淀至[`CHIP_CAPABILITY_CATALOG.md`](CHIP_CAPABILITY_CATALOG.md)，后续新硬件遇到同类型芯片即可直接复用已跑通的通信通道与架构。

---

## 许可与第三方声明

本仓库元数据采用[Apache License 2.0](LICENSE)许可。每款开发板固件二进制所包含的第三方组件（含固件内嵌的字体、符号字形与CA证书库）许可与归属声明均随固件包提供，并在`releases/v0.1.29/<board>/THIRD_PARTY_NOTICES.txt`中公开展示。
