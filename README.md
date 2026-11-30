# LED Display Engineering Reference — RUISEE

Practical planning checklists and links to RUISEE's bilingual LED display guides and free online quantity, drawing and visualization tools.

This repository contains **documentation only**, not the calculator's private server-side implementation, product database, credentials or customer data.

## Usage

No local installation is required.

- [LED quantity calculator — English](https://www.ruisee.net/tools/?lang=en)
- [LED 数量计算器 — 中文](https://www.ruisee.net/tools/?lang=zh)
- [System topology editor](https://www.ruisee.net/tools/topology-editor/?lang=en)
- [Visual mockup editor](https://www.ruisee.net/tools/effect-studio/index.html?lang=en)

Choose a screen model and receiving card, enter the target dimensions, then review material quantities and available drawings. The calculator provides quantities, not a price quotation. Calculations are performed on the server.

### Module-layout example

For a 4.8 m × 1.6 m display using 320 mm × 160 mm modules:

- 4,800 / 320 = 15 modules across.
- 1,600 / 160 = 10 modules high.
- 15 × 10 = **150 modules**.

This example fits the module dimensions exactly. For other dimensions, agree whether the finished display must fit inside, cover or approximate the target area. Check actual assembled size, cabinet layout and installation clearances before ordering.

## Engineering planning checklist

| Item | What to check |
| --- | --- |
| Modules and cabinets | Physical dimensions, actual pixel matrix, indoor/outdoor use, layout and maintenance access |
| Power supplies | Module maximum power, supply rating, operating conditions and manufacturer derating requirements |
| Receiving cards | Exact model, compatible HUB board, scan mode, firmware and supported loading dimensions |
| Ethernet outputs | Controller model, bit depth, frame rate, output loading limits, cable route and redundancy |
| DC power cables | Branch current, length, conductor material, connector rating, voltage drop and installation conditions |
| HUB75/HUB75E ribbons | Board-specific pinout, pitch, keying and pin-1 orientation; similar-looking connectors do not prove compatibility |

Do not use one universal pixels-per-port or modules-per-power-supply figure for every device. Confirm the selected equipment's official specifications and project conditions.

## Bilingual engineering guides

| Topic | English | 中文 |
| --- | --- | --- |
| Guide index | [Browse](https://www.ruisee.net/en/guides/) | [浏览](https://www.ruisee.net/zh-cn/guides/) |
| Screen BOM planning | [Guide](https://www.ruisee.net/en/guides/led-screen-bom-calculation/) | [指南](https://www.ruisee.net/zh-cn/guides/led-screen-bom-calculation/) |
| Pixel pitch and viewing distance | [Guide](https://www.ruisee.net/en/guides/led-pixel-pitch-viewing-distance/) | [指南](https://www.ruisee.net/zh-cn/guides/led-pixel-pitch-viewing-distance/) |
| Power cable sizing | [Guide](https://www.ruisee.net/en/guides/led-power-cable-sizing/) | [指南](https://www.ruisee.net/zh-cn/guides/led-power-cable-sizing/) |
| HUB75 ribbon checks | [Guide](https://www.ruisee.net/en/guides/hub75-ribbon-cable-guide/) | [指南](https://www.ruisee.net/zh-cn/guides/hub75-ribbon-cable-guide/) |
| Receiving cards and port loading | [Guide](https://www.ruisee.net/en/guides/led-receiving-card-port-loading/) | [指南](https://www.ruisee.net/zh-cn/guides/led-receiving-card-port-loading/) |
| Display troubleshooting | [Guide](https://www.ruisee.net/en/guides/led-display-troubleshooting-guide/) | [指南](https://www.ruisee.net/zh-cn/guides/led-display-troubleshooting-guide/) |

## Safety and scope

These materials support preliminary planning; they are not certified electrical, structural or installation designs. Have qualified personnel verify the final design and local requirements. Isolate power before inspecting or changing wiring. Never assume a connector pinout or power rating from appearance alone.

Reference drawings and mockups are not fabrication or construction approvals. Manufacturer documentation takes precedence over generic examples. Search-engine indexing and AI citation are not guaranteed.

## 中文说明

本仓库提供 LED 显示屏算料示例、工程核对清单及中英文指南入口，不包含计算器核心源码。在线工具只计算数量，不提供价格报价；电源与接收卡数量需结合具体型号和项目条件复核。图纸用于方案参考，不能替代正式电气、结构与施工设计。

## Maintainer and feedback

Maintained by **RUISEE — Quanzhou Ruiqi Intelligent Technology Co., Ltd.**

- [Official website](https://www.ruisee.net/)
- [LED display cable supply](https://www.ruisee.net/en/led-display-cables/)

For documentation corrections, open an issue with the guide URL, equipment model and relevant public manufacturer specification. Do not post passwords, private customer drawings or personal data in issues.

## License and software boundary

No open-source license is granted by this documentation publication. The hosted calculator and its server-side code are separate and are not released here. Third-party brands belong to their respective owners; mention does not imply endorsement.
