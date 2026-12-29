# AtomS3U 原理图描述

## 快速信息

| 项目 | 内容 |
| --- | --- |
| 产品 | AtomS3U |
| SKU | K125 |
| 产品 ID | `atoms3u-52428c0e2839` |
| 源文档 | `zh_CN/core/AtomS3U.md` |

## 概述

AtomS3U 以 U1 ESP32-S3FN8 为主控，配置 X1 40MHz 晶体和 PROANT440/IPEX 射频路径，连接原生 USB Type-A、SPM1423HM4H-B PDM 麦克风、WS2812、红外发射、用户键及扩展 GPIO。USB VBUS 经 F1 6V/1A PPTC 形成 VIN_5V，U4 SY8089 再降压生成 VDD_3V3。原理图还给出 GS321 BOOT 辅助电路、UART0 测试点，以及带 ESD 保护的 JP2 六针扩展口和 J6 GH2.0-4P 接口。

## 检索关键词

`AtomS3U`、`K125`、`ESP32-S3FN8`、`SY8089`、`SPM1423HM4H-B`、`WS2812`、`GS321`、`PROANT440`、`IPEX`、`40MHz`、`USB Type-A`、`USB OTG`、`USB_D_P`、`USB_D_N`、`VIN_5V`、`VDD_3V3`、`GPIO39 MIC_CLK`、`GPIO38 MIC_DATA`、`PDM`、`GPIO12 IR`、`GPIO35 SK_DIN`、`GPIO41 USER_BUT`、`ESP_EN`、`GPIO0`、`GPIO14`、`GPIO17`、`GPIO42`、`GPIO40`、`GPIO1`、`GPIO2`、`GH2.0-4P`、`JP2`、`UART0`、`TX`、`RX`、`F1 6V/1A/PPTC`、`ESD5Z3V3`、`PESDNC2FD5VB`、`FLASH_VCC`

## 主要器件

| 位号 | 型号 | 作用 | 证据 |
| --- | --- | --- | --- |
| U1 | ESP32-S3FN8 | 主控 SoC，连接射频、USB、PDM 麦克风、RGB、红外、按键、BOOT 电路和扩展 GPIO | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A2-C2：U1 ESP32-S3FN8 全部电源、时钟、射频与 GPIO |
| U4 | SY8089 | VIN_5V 到 VDD_3V3 的同步降压转换器 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 D1-D2：DCDC 区 U4 SY8089、L4、R11/R12、C19-C22 |
| X1 | 40MHz | ESP32-S3 主时钟晶体 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 B1：X1 40MHz、L3 5.1nH、C9/C14 12pF |
| ANT1 | PROANT440 | ESP32-S3 板载 2.4GHz 射频天线 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A1：ANT1 PROANT440、L1、C1、C2 与 ESP_LNA |
| J1 | IPEX | 射频节点上的外置天线连接器 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A1：J1 IPEX 中心端连接 ANT1/L1 节点，外壳接 GND |
| USB1 | USB Type-A | 原生 USB D+/D- 与 5V 电源输入连接器 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 C4：Type-A USB 区 USB1 pins1-4、F1、D2/D4/D14 |
| F1 | 6V/1A/PPTC | USB VBUS 到 VIN_5V 的自恢复保险丝 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 C4：USB1 pin1 VCC 经 F1 6V/1A/PPTC 接 VIN_5V |
| U2 | SPM1423HM4H-B | 数字 PDM 麦克风，DAT 接 GPIO38、CLK 接 GPIO39 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 B4：MIC 区 U2 SPM1423HM4H-B pins1-6 |
| U3 | WS2812 | 由 GPIO35/SK_DIN 驱动的可编程 RGB LED | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 B3-B4：RGB LED 区 U3 WS2812、SK_DIN、SK_DOUT、C17 |
| IR,R16 | IR LED / 22R/1% | GPIO12 直接驱动的红外发射支路 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A2-B3：U1 GPIO12 经 R16 22R/1% 和 IR LED 接 GND |
| S1 | SMT_SW_PTS_820 | USER_BUT 低有效用户按键 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 B3：BTN-USER 区 S1、R4、D1 |
| S2 | SMT_SW_TS_015 | 将 ESP_EN 拉低的硬件复位按键 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 C3：BTN-RST 区 S2、D3、ESP_EN |
| U5 | GS321 | BOOT 辅助比较器，输出驱动 GPIO0 与绿色 LED1 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 D2-D3：BOOT 区 U5 GS321、GPIO0、LED1 |
| JP2 | 未标注 | 引出 GND、VIN_5V、GPIO14、GPIO17、GPIO42、GPIO40 的六针扩展连接器 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A4：Ext.IO 区 JP2 pins1-6 |
| J6 | GH2.0-4P | 引出 GPIO1、GPIO2、VIN_5V 与 GND 的四针 Grove 形态接口 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 D4：HY2.0-4P 区 J6 GH2.0-4P pins1-4 |
| D2,D4,D14 | ESD5Z3V3 / PESDNC2FD5VB | USB D-/D+ 与 VBUS 静电和瞬态保护 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 C4：USB1 周围 D2/D4 ESD5Z3V3 与 D14 PESDNC2FD5VB |
| D5,D8,D15 | ESD5Z3V3 / PESDNC2FD5VB | J6 GPIO1、GPIO2 与 VIN_5V 接口保护 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 D4：J6 左侧 D5/D8/D15 |
| D9,D10,D12,D13 | ESD5Z3V3 / PESDNC2FD5VB | JP2 四路外部 GPIO 的接口保护 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A4：JP2 下方 D9/D10/D12/D13 |
| JP5,JP7 | 未标注 | ESP32-S3 UART0 TX/RX 调试测试点 | 图 70e612bfcb0f / 第 1 页 / 第 1 页网格 C2：U1 U0TXD/U0RXD、R5、TX/RX、JP5/JP7 |

## 系统结构

### AtomS3U 系统架构

U1 ESP32-S3FN8 连接 40MHz 晶体、PROANT440/IPEX 射频、原生 USB-A、PDM 麦克风、WS2812、红外、用户/复位按键、BOOT 辅助电路和两组扩展接口；U4 从 USB 5V 生成 VDD_3V3。

- 参数与网络：`soc=U1 ESP32-S3FN8`；`power=F1 + U4 SY8089`；`usb=USB1 native USB`；`audio=U2 SPM1423HM4H-B PDM`；`rgb=U3 WS2812`；`rf=ANT1 PROANT440 + J1 IPEX`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页完整单页 ESP32、DCDC、USB、MIC、RGB、BOOT、Ext.IO 分区

## 电源

### USB 5V 输入

USB1 pin1 VCC 经 F1 6V/1A/PPTC 形成 VIN_5V；VIN_5V 为 U4 输入并直接供给 JP2 pin2 和 J6 pin3。

- 参数与网络：`connector=USB1 pin1`；`fuse=F1 6V/1A/PPTC`；`rail=VIN_5V`；`consumers=U4 IN/EN; JP2 pin2; J6 pin3`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 C4-D4：USB1/F1/VIN_5V 与 DCDC、JP2、J6 同名网络

### VDD_3V3 降压电源

U4 SY8089 的 IN/EN 接 VIN_5V，LX 经 L4 2.2uH/1.2A/0806 输出 VDD_3V3，反馈分压为 R11 100K/1% 与 R12 22.1K/1%；输入 C19 10uF/C20 100nF，输出 C21/C22 各 10uF。

- 参数与网络：`converter=U4 SY8089`；`input=VIN_5V`；`enable=VIN_5V`；`inductor=L4 2.2uH/1.2A/0806`；`feedback=R11 100K/1%; R12 22.1K/1%`；`output=VDD_3V3`；`input_caps=C19 10uF/10V; C20 100nF/25V`；`output_caps=C21/C22 10uF/10V`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 D1-D2：DCDC 区 U4/L4/R11/R12/C19-C22

## 接口

### JP2 六针扩展接口

JP2 pin1=GND、pin2=VIN_5V、pin3=GPIO14、pin4=GPIO17、pin5=GPIO42、pin6=GPIO40；四个 GPIO 均配对地 ESD 器件，VIN_5V 由 C16 100nF/25V 去耦。

- 参数与网络：`pin1=GND`；`pin2=VIN_5V`；`pin3=GPIO14`；`pin4=GPIO17`；`pin5=GPIO42`；`pin6=GPIO40`；`protection=D13/D9/D10/D12`；`power_cap=C16 100nF/25V`；`gpio_level=VDD_3V3 domain`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A4：Ext.IO 区 JP2 pins1-6、C16、D9/D10/D12/D13

### J6 GH2.0-4P 接口

J6 pin1=GPIO1、pin2=GPIO2、pin3=VIN_5V、pin4=GND；GPIO1/GPIO2 分别由 D5/D8 ESD5Z3V3 保护，VIN_5V 由 D15 PESDNC2FD5VB 和 C25 100nF/25V 保护/去耦。

- 参数与网络：`connector=J6 GH2.0-4P`；`pin1=GPIO1`；`pin2=GPIO2`；`pin3=VIN_5V`；`pin4=GND`；`gpio_esd=D5/D8 ESD5Z3V3`；`power_esd=D15 PESDNC2FD5VB`；`power_cap=C25 100nF/25V`；`gpio_level=VDD_3V3 domain`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 D4：HY2.0-4P 区 J6/D5/D8/D15/C25

## 总线

### ESP32-S3 原生 USB

USB1 pin2 D- 形成 USB_D_N 并连接 U1 GPIO19 pin25，pin3 D+ 形成 USB_D_P 并连接 GPIO20 pin26；该页未画 USB-UART 桥。

- 参数与网络：`controller=U1 ESP32-S3FN8`；`dm=USB1 pin2 -> USB_D_N -> GPIO19 pin25`；`dp=USB1 pin3 -> USB_D_P -> GPIO20 pin26`；`bridge_shown=false`；`direction=bidirectional USB`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页 U1 GPIO19/20 与网格 C4 USB1 pins2/3 同名 USB_D_N/P 网络

## GPIO 与控制信号

### RGB 与红外输出

U1 GPIO35 形成 SK_DIN 并连接 U3 WS2812 DI；U1 GPIO12 经 R16 22R/1% 和 IR LED 接地。

- 参数与网络：`rgb=GPIO35 -> SK_DIN -> U3 DI`；`rgb_out=U3 DO -> SK_DOUT`；`rgb_supply=VDD_3V3`；`ir=GPIO12 -> R16 22R/1% -> IR -> GND`；`direction=output`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A2-B4：U1 GPIO12/GPIO35、IR/R16 与 U3 WS2812

### USER_BUT 用户按键

USER_BUT 连接 U1 MTDI pin47，R4 10K/1% 上拉到 VDD_3V3，S1 按下接地，D1 ESD5Z3V3 对地保护。

- 参数与网络：`soc_pin=U1 MTDI pin47`；`net=USER_BUT`；`pullup=R4 10K/1%`；`switch=S1 SMT_SW_PTS_820 to GND`；`active=low`；`protection=D1 ESD5Z3V3`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 B3：BTN-USER 区 R4/S1/D1 与 U1 USER_BUT

## 时钟

### 40MHz 主时钟

X1 40MHz 连接 U1 XTAL_P/XTAL_N，XTAL_P 支路串联 L3 5.1nH，C9/C14 各 12pF 对地。

- 参数与网络：`crystal=X1 40MHz`；`soc_pins=U1 XTAL_P pin54; XTAL_N pin53`；`series=L3 5.1nH`；`loads=C9 12pF; C14 12pF`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 B1：X1/L3/C9/C14 与 XTAL_40M_P/N

## 复位

### ESP_EN 复位按键

S2 按下将 ESP_EN 拉到 GND，D3 ESD5Z3V3 对 ESP_EN 提供对地保护；ESP_EN 同时连接 U1 CHIP_PU pin4 和 BOOT 区上拉/延时网络。

- 参数与网络：`soc_pin=U1 CHIP_PU pin4`；`net=ESP_EN`；`switch=S2 SMT_SW_TS_015 to GND`；`active=low`；`protection=D3 ESD5Z3V3`；`boot_network=R7/C23/D6/R10`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 C3-D2：BTN-RST S2/D3 与 BOOT 区 ESP_EN

### GPIO0 BOOT 辅助电路

BOOT 区以 R7 10K/1% 将 ESP_EN 上拉并用 C23 1uF/10V 对地延时，D6/D7 1N4148WT、R10 270K/1%、C18 10uF/10V、R8 680K/1%、R13/R14 10K/1% 形成 U5 GS321 输入网络；U5 pin4 输出 GPIO0，并连接 R9 10K/1% 上拉及 LED1 GREEN/R15 2K/1% 指示支路。

- 参数与网络：`enable=ESP_EN`；`enable_pullup=R7 10K/1%`；`enable_capacitor=C23 1uF/10V`；`diodes=D6/D7 1N4148WT`；`comparator=U5 GS321`；`output=GPIO0`；`output_pullup=R9 10K/1%`；`indicator=LED1 GREEN + R15 2K/1%`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 D2-D3：完整 BOOT 区 R7/C23/D6/D7/R8/R10/R13/R14/U5/R9/LED1/R15

## 保护电路

### USB 数据与电源保护

D2/D4 ESD5Z3V3 分别对 USB_D_N/USB_D_P 提供对地保护，D14 PESDNC2FD5VB 保护 USB VBUS，F1 6V/1A/PPTC 提供过流保护。

- 参数与网络：`dm_esd=D2 ESD5Z3V3`；`dp_esd=D4 ESD5Z3V3`；`vbus_esd=D14 PESDNC2FD5VB`；`overcurrent=F1 6V/1A/PPTC`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 C4：Type-A USB 区 D2/D4/D14/F1

### 扩展接口 ESD 保护

JP2 的 GPIO14/GPIO17/GPIO42/GPIO40 分别连接 D13/D9/D10/D12 对地保护；J6 的 GPIO1/GPIO2 分别连接 D5/D8 ESD5Z3V3，J6 VIN_5V 连接 D15 PESDNC2FD5VB。

- 参数与网络：`JP2=GPIO14-D13; GPIO17-D9; GPIO42-D10; GPIO40-D12`；`J6=GPIO1-D5; GPIO2-D8; VIN_5V-D15`；`return=GND`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A4/D4：JP2 与 J6 下方全部 ESD 支路

## 关键网络

### 主要电源网络

VIN_5V 来自 USB1/F1并供给 DCDC 与外部接口；VDD_3V3 由 U4/L4 生成并供给 U1、U2、U3、BOOT 和按键网络；FLASH_VCC 仅在 U1 VDD_SPI 去耦区可见。

- 参数与网络：`VIN_5V=USB1/F1 -> U4, JP2, J6`；`VDD_3V3=U4/L4 -> U1, U2, U3, U5 and logic`；`FLASH_VCC=U1 VDD_SPI pin29 with C4/C26`；`ground=GND`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页完整单页 VIN_5V、VDD_3V3、FLASH_VCC 同名网络

## 内存与 Flash

### ESP32-S3FN8 存储连接可见性

U1 型号标为 ESP32-S3FN8，VDD_SPI pin29 由 FLASH_VCC 供电并由 C4 1uF/C26 100nF 去耦；SPIHD/SPIWP/SPICS0/SPICLK/SPIQ/SPID pins30-35 标为未连接，页面未画外部 Flash、PSRAM 或存储卡。

- 参数与网络：`soc=ESP32-S3FN8`；`flash_supply=FLASH_VCC / U1 pin29`；`decoupling=C4 1uF/10V; C26 100nF/25V`；`external_flash_shown=false`；`psram_shown=false`；`memory_card_shown=false`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A2：U1 VDD_SPI pin29、pins30-35、FLASH_VCC/C4/C26

## 音频

### SPM1423 PDM 连接

原理图中 U2 SPM1423HM4H-B DAT pin5 接 GPIO38，CLK pin4 接 GPIO39，3V3 pin6 接 VDD_3V3，SELECT pin2 与 GND pins1/3 接地；C3 10uF 和 C15 100nF 为电源去耦。

- 参数与网络：`device=U2 SPM1423HM4H-B`；`data=DAT pin5 -> GPIO38`；`clock=CLK pin4 -> GPIO39`；`select=pin2 GND`；`supply=pin6 VDD_3V3`；`ground=pins1/3 GND`；`decoupling=C3 10uF/10V; C15 100nF/25V`；`interface=PDM`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 B4：MIC 区 U2/C3/C15 与 U1 GPIO38/GPIO39

### AtomS3U v1.0 的 PDM 数据与时钟

K125 v1.0 的 U2 SPM1423 使用 GPIO38 作为 MIC_DATA（DAT pin5），GPIO39 作为 MIC_CLK（CLK pin4）。M5Unified 的 board_M5AtomS3U 分支设置 pin_data_in=38、pin_ws=39，与现行三语产品页一致。归档产品页的旧表不适用于该版本。

- 参数与网络：`MIC_DATA=GPIO38`；`MIC_CLK=GPIO39`；`schematic_version=v1.0`；`pin_table=https://docs.m5stack.com/zh_CN/core/AtomS3U`；`software=https://github.com/m5stack/M5Unified/blob/9aac9ffe76ad186583d9a155dc45bb98e551976c/src/M5Unified.inl#L2325-L2331`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页 U1 GPIO38/GPIO39 与 MIC 区 U2 DAT/CLK 网络

## 射频

### 板载与 IPEX 射频路径

U1 LNA_IN 经 ESP_LNA、L1 1.8nH 连接 ANT1 PROANT440 与 J1 IPEX 共用射频节点；C1 2.7pF 位于 ESP 侧对地，C2 2.2pF 位于天线侧对地。

- 参数与网络：`soc=U1 LNA_IN`；`series=L1 1.8nH`；`onboard=ANT1 PROANT440`；`external=J1 IPEX`；`shunt=C1 2.7pF; C2 2.2pF`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 A1：ANT1/J1/L1/C1/C2 到 U1 ESP_LNA

## 调试与烧录

### UART0 TX/RX 测试点

U1 U0TXD pin49 经 R5 510R/1% 形成 TX 并引到 JP5，U0RXD pin50 形成 RX 并引到 JP7。

- 参数与网络：`tx=U1 U0TXD pin49 -> R5 510R/1% -> TX -> JP5`；`rx=U1 U0RXD pin50 -> RX -> JP7`；`interface=UART0`
- 证据：图 70e612bfcb0f / 第 1 页 / 第 1 页网格 C2：U1 pins49/50、R5、TX/RX、JP5/JP7

## 参数与信号索引

| 分类 | 对象 | 参数 |
| --- | --- | --- |
| 系统结构 | AtomS3U 系统架构 | `soc=U1 ESP32-S3FN8`；`power=F1 + U4 SY8089`；`usb=USB1 native USB`；`audio=U2 SPM1423HM4H-B PDM`；`rgb=U3 WS2812`；`rf=ANT1 PROANT440 + J1 IPEX` |
| 内存与 Flash | ESP32-S3FN8 存储连接可见性 | `soc=ESP32-S3FN8`；`flash_supply=FLASH_VCC / U1 pin29`；`decoupling=C4 1uF/10V; C26 100nF/25V`；`external_flash_shown=false`；`psram_shown=false`；`memory_card_shown=false` |
| 内存与 Flash | 集成 Flash 容量 | `soc_marking=ESP32-S3FN8`；`capacity_text_shown=false`；`external_flash_shown=false` |
| 时钟 | 40MHz 主时钟 | `crystal=X1 40MHz`；`soc_pins=U1 XTAL_P pin54; XTAL_N pin53`；`series=L3 5.1nH`；`loads=C9 12pF; C14 12pF` |
| 射频 | 板载与 IPEX 射频路径 | `soc=U1 LNA_IN`；`series=L1 1.8nH`；`onboard=ANT1 PROANT440`；`external=J1 IPEX`；`shunt=C1 2.7pF; C2 2.2pF` |
| 电源 | USB 5V 输入 | `connector=USB1 pin1`；`fuse=F1 6V/1A/PPTC`；`rail=VIN_5V`；`consumers=U4 IN/EN; JP2 pin2; J6 pin3` |
| 电源 | VDD_3V3 降压电源 | `converter=U4 SY8089`；`input=VIN_5V`；`enable=VIN_5V`；`inductor=L4 2.2uH/1.2A/0806`；`feedback=R11 100K/1%; R12 22.1K/1%`；`output=VDD_3V3`；`input_caps=C19 10uF/10V; C20 100nF/25V`；`output_caps=C21/C22 10uF/10V` |
| 总线 | ESP32-S3 原生 USB | `controller=U1 ESP32-S3FN8`；`dm=USB1 pin2 -> USB_D_N -> GPIO19 pin25`；`dp=USB1 pin3 -> USB_D_P -> GPIO20 pin26`；`bridge_shown=false`；`direction=bidirectional USB` |
| 保护电路 | USB 数据与电源保护 | `dm_esd=D2 ESD5Z3V3`；`dp_esd=D4 ESD5Z3V3`；`vbus_esd=D14 PESDNC2FD5VB`；`overcurrent=F1 6V/1A/PPTC` |
| 音频 | SPM1423 PDM 连接 | `device=U2 SPM1423HM4H-B`；`data=DAT pin5 -> GPIO38`；`clock=CLK pin4 -> GPIO39`；`select=pin2 GND`；`supply=pin6 VDD_3V3`；`ground=pins1/3 GND`；`decoupling=C3 10uF/10V; C15 100nF/25V`；`interface=PDM` |
| 音频 | AtomS3U v1.0 的 PDM 数据与时钟 | `MIC_DATA=GPIO38`；`MIC_CLK=GPIO39`；`schematic_version=v1.0`；`pin_table=https://docs.m5stack.com/zh_CN/core/AtomS3U`；`software=https://github.com/m5stack/M5Unified/blob/9aac9ffe76ad186583d9a155dc45bb98e551976c/src/M5Unified.inl#L2325-L2331` |
| GPIO 与控制信号 | RGB 与红外输出 | `rgb=GPIO35 -> SK_DIN -> U3 DI`；`rgb_out=U3 DO -> SK_DOUT`；`rgb_supply=VDD_3V3`；`ir=GPIO12 -> R16 22R/1% -> IR -> GND`；`direction=output` |
| GPIO 与控制信号 | USER_BUT 用户按键 | `soc_pin=U1 MTDI pin47`；`net=USER_BUT`；`pullup=R4 10K/1%`；`switch=S1 SMT_SW_PTS_820 to GND`；`active=low`；`protection=D1 ESD5Z3V3` |
| 复位 | ESP_EN 复位按键 | `soc_pin=U1 CHIP_PU pin4`；`net=ESP_EN`；`switch=S2 SMT_SW_TS_015 to GND`；`active=low`；`protection=D3 ESD5Z3V3`；`boot_network=R7/C23/D6/R10` |
| 复位 | GPIO0 BOOT 辅助电路 | `enable=ESP_EN`；`enable_pullup=R7 10K/1%`；`enable_capacitor=C23 1uF/10V`；`diodes=D6/D7 1N4148WT`；`comparator=U5 GS321`；`output=GPIO0`；`output_pullup=R9 10K/1%`；`indicator=LED1 GREEN + R15 2K/1%` |
| 接口 | JP2 六针扩展接口 | `pin1=GND`；`pin2=VIN_5V`；`pin3=GPIO14`；`pin4=GPIO17`；`pin5=GPIO42`；`pin6=GPIO40`；`protection=D13/D9/D10/D12`；`power_cap=C16 100nF/25V`；`gpio_level=VDD_3V3 domain` |
| 接口 | J6 GH2.0-4P 接口 | `connector=J6 GH2.0-4P`；`pin1=GPIO1`；`pin2=GPIO2`；`pin3=VIN_5V`；`pin4=GND`；`gpio_esd=D5/D8 ESD5Z3V3`；`power_esd=D15 PESDNC2FD5VB`；`power_cap=C25 100nF/25V`；`gpio_level=VDD_3V3 domain` |
| 保护电路 | 扩展接口 ESD 保护 | `JP2=GPIO14-D13; GPIO17-D9; GPIO42-D10; GPIO40-D12`；`J6=GPIO1-D5; GPIO2-D8; VIN_5V-D15`；`return=GND` |
| 调试与烧录 | UART0 TX/RX 测试点 | `tx=U1 U0TXD pin49 -> R5 510R/1% -> TX -> JP5`；`rx=U1 U0RXD pin50 -> RX -> JP7`；`interface=UART0` |
| 关键网络 | 主要电源网络 | `VIN_5V=USB1/F1 -> U4, JP2, J6`；`VDD_3V3=U4/L4 -> U1, U2, U3, U5 and logic`；`FLASH_VCC=U1 VDD_SPI pin29 with C4/C26`；`ground=GND` |

## 待确认事项

- `memory.flash-capacity`：原理图器件字段为 ESP32-S3FN8，但页面未单独打印 Flash 容量数值或存储器 BOM；量产容量需由对应器件资料确认。（证据：图 70e612bfcb0f / 第 1 页 / 第 1 页 U1 ESP32-S3FN8 与 FLASH_VCC 区，未见独立容量字段）
- `review.flash-capacity`：K125 当前 ESP32-S3FN8 量产器件的集成 Flash 容量是否固定为 8MB？；原因：原理图仅打印器件型号和 FLASH_VCC，未单独打印容量数值或存储器 BOM。

## 原理图来源

| 资源 | 页码 | SHA-256 | 原始地址 |
| --- | --- | --- | --- |
| 1 | 1 | `70e612bfcb0f11e30545c224da41f1915fd9de738662164330480c582bcf41ef` | `https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/477/Sch_AtomS3U_v1.0_sch_01.png` |

---

源文档：`zh_CN/core/AtomS3U.md`

源文档 SHA-256：`b3a99fb2971f1c1f4a00786699b8680b7fcda46cafc50f73cd96f86a169574d5`

*该文档由专用原理图子智能体基于原理图证据自动生成；无法确认的内容集中列在“待确认事项”章节。*
