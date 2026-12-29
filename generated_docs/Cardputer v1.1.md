# Cardputer v1.1 原理图描述

## 快速信息

| 项目 | 内容 |
| --- | --- |
| 产品 | Cardputer v1.1 |
| SKU | K132-V11 |
| 产品 ID | `cardputer-v1-1-ac071156e7c9` |
| 源文档 | `zh_CN/core/Cardputer V1.1.md` |

## 概述

Cardputer v1.1 以 M1 STAMP-S3-DIP-1.27/Stamp-S3A 为控制核心，模组内 U1 ESP32-S3FN8 配有 40MHz 晶振、板载天线、原生 USB-C、JW5712 3.3V 电源、显示背光开关和 WS2812。主板由 TP4057 充电、LP3218DT1G 电源路径、SY7088 5V 升压和 SY8089 3.3V 降压组成，并连接 SPM1423 PDM 麦克风、NS4168 I2S 功放、红外 LED、Grove 与 microSD。U7 74HC138 使用 G8/G9/G11 选择 Y0-Y7，与 G13/G15/G3/G4/G5/G6/G7 组成 4×14、共 56 键的键盘矩阵；底座 P1 通过 6V/2A 保险丝连接 VBAT。原理图未直接标电池容量、屏幕面板型号/分辨率、音频额定性能、红外/功耗测试、Flash 容量或优化天线性能。

## 检索关键词

`Cardputer v1.1`、`K132-V11`、`Stamp-S3A`、`STAMP-S3-DIP-1.27`、`ESP32-S3FN8`、`TP4057`、`CN809J`、`LP3218DT1G`、`SY7088`、`SY8089`、`JW5712`、`SPM1423HM4H-B`、`NS4168`、`74HC138`、`ST7789V2`、`WS2812`、`AW35122FDR`、`microSD`、`SPI`、`I2S`、`PDM`、`USB_D_P`、`USB_D_N`、`+5VIN`、`+5VOUT`、`+3.3V`、`VBAT_IN`、`VBAT_OUT`、`BAT+`、`G10 battery detect`、`G44 IR`、`G46 MIC_DAT`、`G43 MIC_CLK`、`G41 BCLK`、`G42 SDATA`、`G12 SD_CS`、`G14 SD_MOSI`、`G40 SD_CLK`、`G39 SD_MISO`、`56-key keyboard`

## 主要器件

| 位号 | 型号 | 作用 | 证据 |
| --- | --- | --- | --- |
| M1 (主板) | STAMP-S3-DIP-1.27 | Cardputer 主控模组接口，承载 GPIO、电源、EN、UART 与 Boot 信号 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 D2-D3，M1 与 P1/P2 两侧针脚 |
| U1 (主板) | TP4057 | 从 +5VIN 为 VBAT_IN 充电的单节电池充电器 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 A1，U1 TP4057、R1/R5、C1/C6 与 VBAT_IN |
| U3 | CN809J | 监测 +5VIN 并通过 RESET 网络控制 Q1 电池路径 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 A2，U3 CN809J RESET 与 Q1 栅极 |
| Q1-Q3 | LP3218DT1G | VBAT_IN/VBAT_OUT 与 BAT+ 的电源选择和开关网络 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 A2-B2，Q1-Q3、SW1、VBAT_IN/VBAT_OUT/BAT+ |
| U2 | SY7088 | 将 VBAT_OUT 经 L1/D2 转换为 +5VOUT 的开关升压器 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 A3-A4 虚线框，U2 SY7088、L1、R4/R6、D2 |
| U4 | SY8089 | 从 VBAT_OUT 生成 +3.3V 的开关降压器 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 B3-B4，U4 SY8089、L2、R11/R13、C8/C9 |
| U5 | SPM1423HM4H-B | G46 数据、G43 时钟的数字 PDM MEMS 麦克风 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 C2-C3，U5 SPM1423HM4H-B、R16/R17、C13 |
| U6 | NS4168 | G41/G42/G43 I2S 输入并差分驱动 J4 喇叭接口的功放 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 D3-D4，U6 NS4168、R23-R25、FB1-FB3、J4 |
| U7 | 74HC138 | 使用 G8/G9/G11 选择 Y0-Y7 的键盘矩阵 3-to-8 译码器 | 图 1437934f56e6 / 第 1 页 / 主板第 2 页网格 B1-B2，U7 74HC138、A0-A2、Y0-Y7、R27-R34 |
| S1-S56 | SW-PB | 4×14、共 56 键的键盘矩阵 | 图 1437934f56e6 / 第 1 页 / 主板第 2 页网格 B2-D4，S1-S56 全部矩阵按键 |
| J3 | TF-015 | 带 SPI 信号与 ESD 防护的 microSD 卡座 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 D1-D2，J3 TF-015、R19-R22、D9-D12 |
| J2 (主板) | HY-2.0_IIC | GI（GPIO1）/GO（GPIO2）与可选 +5VOUT/+5VIN 电源的 Grove/HY2.0-4P 接口 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 C4，J2、SW2、R3/R10、D6-D8 |
| IR1 | IR | 由 G44 经 R14 22Ω 驱动的红外发射二极管 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 B3-C4，G44、IR1、R14 |
| BTN1,BTN2 | SW-PB | EN 复位与 G0 Boot/用户按键，带 ESD 与上拉 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 C1，BTN1/BTN2、D4/D5、R15/R18 |
| J1,SW1 | Header 2 / SW-SPDT | 主板 BAT+/BAT- 电池接口和电源开关 | 图 357b7181a648 / 第 1 页 / 主板第 1 页网格 B1-B2，J1、SW1、Q2/Q3 |
| P1,F1 (底座) | 2P@1.25 / Fuse 0805 6V 2A | 底座电池连接器及串联 VBAT 保险丝 | 图 cc14296e8216 / 第 1 页 / 底座第 1 页网格 B2-B3，P1、F1、VBAT、JP1-JP4 |
| U1 (Stamp-S3A) | ESP32-S3FN8 | Stamp-S3A 内部主控 SoC，连接射频、USB、显示、RGB 与模组 GPIO | 图 1156e645de35 / 第 1 页 / Stamp 页网格 A2-C2，U1 ESP32-S3FN8 全部 GPIO/电源/时钟引脚 |
| X1 | 40MHz | ESP32-S3FN8 外部主晶振 | 图 1156e645de35 / 第 1 页 / Stamp 页网格 B1-B2，X1 40MHz、L3、C9/C14、XTAL_40M_P/N |
| ANT1 (Stamp-S3A) | 未标注 | ESP_LNA 射频端板载天线与匹配网络 | 图 1156e645de35 / 第 1 页 / Stamp 页网格 A1-A2，ANT1、L6/C19/C20/L1/C2/C1 与 ESP_LNA |
| U4 (Stamp-S3A) | JW5712 | Stamp-S3A 内部 VIN_5V 到 VDD_3V3 DC/DC，图注 IOUT 0-0.6A | 图 1156e645de35 / 第 1 页 / Stamp 页网格 D1-D3，U4 JW5712、L4 与 IOUT:0~0.6A |
| U2 (Stamp-S3A) | AW35122FDR | DISP_BL 控制 VDD_3V3 到 BL_3V3 的显示/RGB 电源开关 | 图 1156e645de35 / 第 1 页 / Stamp 页网格 A3-A4 LCD 区，U2 AW35122FDR、DISP_BL、BL_3V3 |
| U3 (Stamp-S3A) | WS2812 | 由 SK_DIN 控制并使用 BL_3V3 供电的 RGB LED | 图 1156e645de35 / 第 1 页 / Stamp 页网格 B3-B4 RGB LED 区，U3 WS2812、SK_DIN/SK_DOUT/BL_3V3 |
| J2 (Stamp-S3A) | USB-TYPEC | 带共模电感、ESD、PPTC 与 CC 下拉的原生 USB-C | 图 1156e645de35 / 第 1 页 / Stamp 页网格 D3-D4 Type-A USB 区，J2、L5、D3/D5、F1、R1/R2 |
| J3 (Stamp-S3A) | HDGC/0.5K-HX-8PWB | LCD 背光、电源、复位、命令与 SPI 八针接口 | 图 1156e645de35 / 第 1 页 / Stamp 页网格 A3-A4 LCD 区，J3 pin1-pin8 |
| S1 (Stamp-S3A) | SMT_SW_1TS026A | GPIO0 低有效 Boot/用户按键，带 10KΩ 上拉和 ESD | 图 1156e645de35 / 第 1 页 / Stamp 页网格 B3-C3 BTN-USER 区，S1、R4、D1、GPIO0 |

## 系统结构

### Cardputer v1.1 系统架构

M1 Stamp-S3A/ESP32-S3FN8 连接 56 键矩阵、microSD、SPM1423 PDM 麦克风、NS4168 I2S 功放、IR、Grove 和显示/RGB；主板还包含 TP4057 充电、LP3218DT1G 电源路径、SY7088 +5VOUT 与 SY8089 +3.3V，底座通过保险丝接入 VBAT。

- 参数与网络：`controller_module=M1 STAMP-S3-DIP-1.27`；`soc=ESP32-S3FN8`；`keyboard=U7 74HC138 + S1-S56`；`storage=J3 microSD`；`microphone=U5 SPM1423HM4H-B`；`amplifier=U6 NS4168`；`power=TP4057 + LP3218DT1G + SY7088 + SY8089`；`base=P1/F1 -> VBAT`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页完整功能分区; 图 1437934f56e6 / 第 1 页 / 主板第 2 页完整键盘矩阵; 图 cc14296e8216 / 第 1 页 / 底座第 1 页 P1/F1/VBAT; 图 1156e645de35 / 第 1 页 / Stamp 页完整 SoC/USB/LCD/RGB/DCDC 功能分区

### Stamp-S3A 内部架构

Stamp-S3A 页以 U1 ESP32-S3FN8 为核心，连接 40MHz X1、ANT1 匹配网络、J2 原生 USB-C、U4 JW5712 3.3V DC/DC、J3 显示接口、U2 AW35122FDR 背光/RGB 电源开关、U3 WS2812 与 GPIO0 按键，并通过 M1/J1 引出 GPIO 和电源。

- 参数与网络：`soc=U1 ESP32-S3FN8`；`clock=X1 40MHz`；`rf=ANT1`；`usb=J2 USB-TYPEC`；`dcdc=U4 JW5712`；`display=J3 + U2 AW35122FDR`；`rgb=U3 WS2812`；`module_headers=M1/J1`
- 证据：图 1156e645de35 / 第 1 页 / Stamp 页完整 A1-D4 功能分区

## 核心器件

### Stamp-S3A RGB LED

U3 WS2812 的 DI 接 SK_DIN，SK_DIN 来自 U1 GPIO21；VDD 接 BL_3V3，GND 接地，DO 输出 SK_DOUT。

- 参数与网络：`led=U3 WS2812`；`data_in=GPIO21 SK_DIN`；`data_out=SK_DOUT`；`supply=BL_3V3`；`ground=GND`
- 证据：图 1156e645de35 / 第 1 页 / Stamp 页网格 B2-B4，U1 GPIO21 SK_DIN 与 U3 WS2812

## 电源

### +5VIN 到 VBAT_IN 充电路径

+5VIN 经 R1 0.8Ω 接 U1 TP4057 VCC pin4，BAT pin3 输出 VBAT_IN；PROG pin6 通过 R5 3.3KΩ 接 GND，C1/C6 各 10uF 分别位于输入与 VBAT_IN 侧。

- 参数与网络：`input=+5VIN`；`series_resistor=R1 0.8Ω`；`charger=U1 TP4057`；`battery_net=VBAT_IN`；`program_resistor=R5 3.3KΩ`；`status_outputs=CHRG,STDBY`；`caps=C1 10uF,C6 10uF`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 A1，U1/R1/R5/C1/C6/+5VIN/VBAT_IN

### VBAT_IN、+5VIN 与 VBAT_OUT 路径

VBAT_IN 经 Q1 LP3218DT1G 连接 VBAT_OUT，U3 CN809J RESET 连接 Q1 栅极且 R7 100KΩ 下拉；+5VIN 另经 D1 SS34 接 VBAT_OUT。

- 参数与网络：`battery_input=VBAT_IN`；`battery_switch=Q1 LP3218DT1G`；`supervisor=U3 CN809J`；`gate_pulldown=R7 100KΩ`；`usb_path=+5VIN -> D1 SS34 -> VBAT_OUT`；`output=VBAT_OUT`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 A2-A3，Q1/U3/R7/D1/VBAT_IN/VBAT_OUT

### BAT+ 开关与 G10 电池检测

J1 BAT+ 经 Q2、Q3 两颗 LP3218DT1G 与 SW1/R9 100KΩ 接入 VBAT_IN；VBAT_IN 经 R8/R12 各 100KΩ 分压并由 C10 100nF 滤波后形成 G10。

- 参数与网络：`battery_connector=J1 pin2 BAT+,pin1 BAT-`；`switches=Q2/Q3 LP3218DT1G`；`power_switch=SW1 SW-SPDT`；`gate_resistor=R9 100KΩ`；`detect_gpio=G10`；`divider=R8/R12 100KΩ`；`filter=C10 100nF`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 B1-B2，J1/Q2/Q3/SW1/R8/R9/R12/C10/G10

### VBAT_OUT 到 +5VOUT

VBAT_OUT 经 R2 0Ω 与 L1 3015 1.5uH 进入 U2 SY7088，反馈为 R4 150KΩ/R6 47KΩ，输出经 D2 SS34 形成 +5VOUT；C4 22uF/C5 1uF 位于输入侧，C3 22uF 位于输出侧。

- 参数与网络：`input=VBAT_OUT`；`converter=U2 SY7088`；`series=R2 0Ω`；`inductor=L1 3015 1.5uH`；`feedback=R4 150KΩ,R6 47KΩ`；`diode=D2 SS34`；`output=+5VOUT`；`caps=C4 22uF,C5 1uF,C3 22uF`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 A3-A4，U2/L1/R2/R4/R6/D2/+5VOUT

### VBAT_OUT 到 +3.3V

U4 SY8089 的 IN/EN 接 VBAT_OUT，LX 经 L2 3015 4.7uH 输出 +3.3V，反馈网络为 R11 68KΩ 与 R13 15KΩ，C8 22uF/C9 100nF 位于输出侧。

- 参数与网络：`input=VBAT_OUT`；`converter=U4 SY8089`；`enable=VBAT_OUT`；`inductor=L2 3015 4.7uH`；`feedback=R11 68KΩ,R13 15KΩ`；`output=+3.3V`；`output_caps=C8 22uF,C9 100nF`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 B3-B4，U4/L2/R11/R13/C8/C9/+3.3V

### 底座电池输入与保险丝

底座 P1 pin1 经 F1 Fuse 0805 6V 2A 连接 VBAT，P1 pin2 接 GND；VBAT/GND 另引到 JP1-JP4 测试/连接点。

- 参数与网络：`connector=P1 2P@1.25`；`positive=P1 pin1 -> F1 -> VBAT`；`negative=P1 pin2 -> GND`；`fuse=F1 0805 6V 2A`；`test_points=JP1/JP3 VBAT,JP2/JP4 GND`
- 证据：图 cc14296e8216 / 第 1 页 / 底座第 1 页网格 B2-B3，P1/F1/VBAT/JP1-JP4

### 显示背光与 RGB 共用 BL_3V3

U2 AW35122FDR 从 VDD_3V3 生成 BL_3V3，EN 由 DISP_BL/GPIO38 控制；BL_3V3 同时连接 J3 pin8 显示背光电源和 U3 WS2812 VDD，因此 RGB 与背光共用该受控电源轨。

- 参数与网络：`load_switch=U2 AW35122FDR`；`input=VDD_3V3`；`enable=DISP_BL GPIO38`；`output=BL_3V3`；`consumers=J3 pin8 display backlight,U3 WS2812 VDD`；`decoupling=C3 100nF,C17 10uF`
- 证据：图 1156e645de35 / 第 1 页 / Stamp 页网格 A3-B4，U2/J3/U3/BL_3V3/DISP_BL

## 接口

### J2 Grove/HY2.0-4P

主板 J2（HY2.0-4P Grove）pin1 为 IIC_SCL，网络 GI（字母 I）接 M1 的 G1（GPIO1），pin2 为 IIC_SDA，网络 GO（字母 O）接 M1 的 G2（GPIO2）。pin3 为 VCC，pin4 为 GND。R3/R10 各 10KΩ 将 GI/GO 上拉到 +3.3V，SW2 在 +5VOUT 与 +5VIN 之间选择 VCC，D6-D8 提供 ESD 保护。

- 参数与网络：`reference=J2`；`pin1=GI / IIC_SCL / GPIO1`；`pin2=GO / IIC_SDA / GPIO2`；`pin3=VCC selected by SW2`；`pin4=GND`；`pullups=R3/R10 10KΩ to +3.3V`；`power_select=SW2 pin1 +5VOUT,pin3 +5VIN,common VCC`；`esd=D6 GI,D7 GO,D8 VCC`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 C3-C4，J2/SW2/R3/R10/D6-D8，沿 GI、GO 至 M1 第 1、2 脚 G1、G2

### M1 Stamp-S3A 主板针脚映射

P1 pins1-17 依次为 GI（GPIO1）,GO（GPIO2）,G3,G4,G5,G6,G7,G8,G9,G10,GND,G11,+5VIN,G12,G13,G14,G15；P2 pins1-11 依次为 +3.3V,G46,G43,G42,G44/Rx,G41/MTDI,EN,G40/MTDO,G0/Boot,G39/MTCK,GND。

- 参数与网络：`P1=1 GI (GPIO1),2 GO (GPIO2),3 G3,4 G4,5 G5,6 G6,7 G7,8 G8,9 G9,10 G10,11 GND,12 G11,13 +5VIN,14 G12,15 G13,16 G14,17 G15`；`P2=1 +3.3V,2 G46,3 G43,4 G42,5 G44/Rx,6 G41/MTDI,7 EN,8 G40/MTDO,9 G0/Boot,10 G39/MTCK,11 GND`；`module=M1 STAMP-S3-DIP-1.27`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 D2-D3，P1/M1/P2 pins1-28

## 总线

### 56 键键盘矩阵

U7 74HC138 的 A0/A1/A2 分别接 G8/G9/G11，Y0-Y7 经 R34-R27 各 22Ω 驱动八条选择线；S1-S56 构成 4×14 矩阵，另外七条扫描网络为 G13、G15、G3、G4、G5、G6、G7。

- 参数与网络：`decoder=U7 74HC138`；`address=A0 G8,A1 G9,A2 G11`；`outputs=Y0-Y7 via R34-R27 22Ω`；`scan_lines=G13,G15,G3,G4,G5,G6,G7`；`switches=S1-S56`；`layout=4x14`；`key_count=56`
- 证据：图 1437934f56e6 / 第 1 页 / 主板第 2 页完整 U7 与 S1-S56 矩阵

### Stamp-S3A 显示 SPI 与控制

U1 GPIO33/34/35/36/37/38 分别形成 DISP_RST、DISP_RS、DISP_MOSI、DISP_SCK、DISP_CS、DISP_BL；J3 pin8 BL_3V3、pin7 DISP_RST、pin6 DISP_RS、pin5 DISP_MOSI、pin4 DISP_SCK、pin3 VDD_3V3、pin2 GND、pin1 DISP_CS。

- 参数与网络：`reset=GPIO33 DISP_RST`；`dc=GPIO34 DISP_RS`；`mosi=GPIO35 DISP_MOSI`；`sck=GPIO36 DISP_SCK`；`cs=GPIO37 DISP_CS`；`backlight_enable=GPIO38 DISP_BL`；`connector=J3 HDGC/0.5K-HX-8PWB`；`supply=VDD_3V3 and BL_3V3`
- 证据：图 1156e645de35 / 第 1 页 / Stamp 页网格 B2 与 A3-A4，U1 GPIO33-38、U2、J3

### Stamp-S3A 原生 USB

U1 GPIO20/GPIO19 分别形成 USB_DU_P/USB_DU_N，经 L5 共模电感到 USB_D_P/USB_D_N 并连接 J2 USB-C DP1/DN1；D3/D5 对地 ESD 保护，R1/R2 各 5.1KΩ 连接 CC1/CC2，F1 6V/1A PPTC 串接 VCC 到 VIN_5V。

- 参数与网络：`controller=U1 ESP32-S3FN8`；`dp=GPIO20 USB_DU_P -> L5 -> USB_D_P -> J2 DP1`；`dn=GPIO19 USB_DU_N -> L5 -> USB_D_N -> J2 DN1`；`esd=D3/D5 PESDNC2FD3V3B`；`cc=R1/R2 5.1KΩ`；`fuse=F1 6V/1A PPTC`；`power=J2 VCC -> VIN_5V`
- 证据：图 1156e645de35 / 第 1 页 / Stamp 页网格 D3-D4，U1 USB pins、L5、J2、D3/D5、R1/R2、F1

## GPIO 与控制信号

### 红外发射 GPIO

G44 连接 IR1 红外二极管，IR1 经 R14 22Ω 接 GND，构成由 Stamp-S3A GPIO44 直接控制的发射支路。

- 参数与网络：`gpio=G44`；`emitter=IR1`；`series_resistor=R14 22Ω`；`return=GND`；`direction=output`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 B3-C4，G44/IR1/R14/GND

## 时钟

### ESP32-S3FN8 40MHz 主时钟

X1 标注 40MHz，连接 U1 XTAL_P/XTAL_N 网络 XTAL_40M_P/XTAL_40M_N；L3 10nH 跨接晶振两端，C9 与 C14 各 12pF 对地。

- 参数与网络：`crystal=X1 40MHz`；`mcu=U1 ESP32-S3FN8`；`pins=XTAL_P/XTAL_N`；`nets=XTAL_40M_P/XTAL_40M_N`；`inductor=L3 10nH`；`load_caps=C9 12pF,C14 12pF`
- 证据：图 1156e645de35 / 第 1 页 / Stamp 页网格 B1-B2，X1/L3/C9/C14/U1 XTAL_P/N

## 复位

### EN 与 G0 按键

BTN1 按下将 EN 接 GND，R15 10KΩ 将 EN 上拉到 +3.3V，D4 PESDNC2FD3V3B 对地保护；BTN2 对 G0 使用相同结构，R18 10KΩ 上拉且 D5 做 ESD 保护。Stamp-S3A 页另显示 S1 将 GPIO0 按下接地。

- 参数与网络：`reset=BTN1 -> EN low,R15 10KΩ,D4`；`boot=BTN2 -> G0 low,R18 10KΩ,D5`；`module_button=Stamp S1 -> GPIO0 low,R4 10KΩ,D1`；`supply=+3.3V`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 C1，BTN1/BTN2/D4/D5/R15/R18; 图 1156e645de35 / 第 1 页 / Stamp 页网格 B3-C3，S1/R4/D1/GPIO0

## 保护电路

### 按键、Grove、microSD 与 USB 保护

主板 D4/D5 保护 EN/G0，D6-D8 保护 Grove GI/GO/VCC，D9-D12 保护 microSD 四根 SPI 信号；Stamp 页 D3/D5 保护 USB D+/D-，D14 保护 VIN_5V，F1 为 6V/1A PPTC。

- 参数与网络：`buttons=D4 EN,D5 G0`；`grove=D6 GI,D7 GO,D8 VCC`；`microsd=D9-D12 CS/MOSI/CLK/MISO`；`usb=Stamp D3/D5 USB_D_P/USB_D_N`；`power=Stamp D14 VIN_5V,F1 6V/1A PPTC`；`esd_part=PESDNC2FD3V3B/PESDNC2FD5VB`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页 C1、C4、D1-D2 的 D4-D12; 图 1156e645de35 / 第 1 页 / Stamp 页 D3-D4 的 D3/D5/D14/F1

## 存储

### microSD SPI 映射

J3 TF-015 pin2 CS 经 R19 33Ω 接 G12，pin3 MOSI 经 R20 33Ω 接 G14，pin5 CLK 经 R21 33Ω 接 G40，pin7 MISO 经 R22 33Ω 接 G39；pin4 为 +3.3V，pin6/pin8 为 GND，D9-D12 对四根 SPI 信号做 ESD 保护。

- 参数与网络：`connector=J3 TF-015`；`cs=G12 via R19 33Ω`；`mosi=G14 via R20 33Ω`；`clk=G40 via R21 33Ω`；`miso=G39 via R22 33Ω`；`supply=+3.3V`；`ground=pins6,8`；`esd=D9-D12 PESDNC2FD3V3B`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 D1-D2，J3/R19-R22/D9-D12

## 音频

### SPM1423 PDM 麦克风

U5 SPM1423HM4H-B 由 +3.3V 供电，SELECT 与 GND pins1-3 接地，DAT pin5 经 R16 33Ω 接 G46，CLK pin4 经 R17 33Ω 接 G43，C13 100nF 去耦。

- 参数与网络：`microphone=U5 SPM1423HM4H-B`；`interface=PDM`；`data=G46 via R16 33Ω`；`clock=G43 via R17 33Ω`；`select=GND`；`supply=+3.3V`；`decoupling=C13 100nF`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 C2-C3，U5/R16/R17/C13/G46/G43

### NS4168 I2S 喇叭路径

U6 NS4168 的 LRCLK/BCLK/SDATA 分别经 R23/R24/R25 各 33Ω 接 G43/G41/G42；VON/VOP 经 FB2/FB3 1000Ω/MB 接 J4 两针喇叭接口并各有 C19/C20 1nF 对 DGND，VDD/CTRL 经 FB1 从 +3.3V 供电。

- 参数与网络：`amplifier=U6 NS4168`；`lrclk=G43 via R23 33Ω`；`bclk=G41 via R24 33Ω`；`sdata=G42 via R25 33Ω`；`outputs=VON/VOP -> FB2/FB3 -> J4`；`filters=FB2/FB3 1000Ω/MB,C19/C20 1nF`；`supply=+3.3V via FB1 120Ω/MB`
- 证据：图 357b7181a648 / 第 1 页 / 主板第 1 页网格 D3-D4，U6/R23-R25/FB1-FB3/C19/C20/J4

## 射频

### Stamp-S3A 板载天线匹配

ANT1 经 L6 0Ω、L1 2.7nH 与 ESP_LNA 连接 U1 LNA_IN；C19 标注 4.3nH、C20 NC、C2 2.2pF、C1 1.8pF 构成图示匹配支路。

- 参数与网络：`antenna=ANT1`；`mcu_pin=U1 LNA_IN`；`net=ESP_LNA`；`series=L6 0Ω,L1 2.7nH`；`shunt=C19 4.3nH,C20 NC,C2 2.2pF,C1 1.8pF`
- 证据：图 1156e645de35 / 第 1 页 / Stamp 页网格 A1-A2，ANT1/L6/C19/C20/L1/C2/C1/ESP_LNA

## 参数与信号索引

| 分类 | 对象 | 参数 |
| --- | --- | --- |
| 系统结构 | Cardputer v1.1 系统架构 | `controller_module=M1 STAMP-S3-DIP-1.27`；`soc=ESP32-S3FN8`；`keyboard=U7 74HC138 + S1-S56`；`storage=J3 microSD`；`microphone=U5 SPM1423HM4H-B`；`amplifier=U6 NS4168`；`power=TP4057 + LP3218DT1G + SY7088 + SY8089`；`base=P1/F1 -> VBAT` |
| 电源 | +5VIN 到 VBAT_IN 充电路径 | `input=+5VIN`；`series_resistor=R1 0.8Ω`；`charger=U1 TP4057`；`battery_net=VBAT_IN`；`program_resistor=R5 3.3KΩ`；`status_outputs=CHRG,STDBY`；`caps=C1 10uF,C6 10uF` |
| 电源 | VBAT_IN、+5VIN 与 VBAT_OUT 路径 | `battery_input=VBAT_IN`；`battery_switch=Q1 LP3218DT1G`；`supervisor=U3 CN809J`；`gate_pulldown=R7 100KΩ`；`usb_path=+5VIN -> D1 SS34 -> VBAT_OUT`；`output=VBAT_OUT` |
| 电源 | BAT+ 开关与 G10 电池检测 | `battery_connector=J1 pin2 BAT+,pin1 BAT-`；`switches=Q2/Q3 LP3218DT1G`；`power_switch=SW1 SW-SPDT`；`gate_resistor=R9 100KΩ`；`detect_gpio=G10`；`divider=R8/R12 100KΩ`；`filter=C10 100nF` |
| 电源 | VBAT_OUT 到 +5VOUT | `input=VBAT_OUT`；`converter=U2 SY7088`；`series=R2 0Ω`；`inductor=L1 3015 1.5uH`；`feedback=R4 150KΩ,R6 47KΩ`；`diode=D2 SS34`；`output=+5VOUT`；`caps=C4 22uF,C5 1uF,C3 22uF` |
| 电源 | VBAT_OUT 到 +3.3V | `input=VBAT_OUT`；`converter=U4 SY8089`；`enable=VBAT_OUT`；`inductor=L2 3015 4.7uH`；`feedback=R11 68KΩ,R13 15KΩ`；`output=+3.3V`；`output_caps=C8 22uF,C9 100nF` |
| 电源 | 底座电池输入与保险丝 | `connector=P1 2P@1.25`；`positive=P1 pin1 -> F1 -> VBAT`；`negative=P1 pin2 -> GND`；`fuse=F1 0805 6V 2A`；`test_points=JP1/JP3 VBAT,JP2/JP4 GND` |
| 接口 | J2 Grove/HY2.0-4P | `reference=J2`；`pin1=GI / IIC_SCL / GPIO1`；`pin2=GO / IIC_SDA / GPIO2`；`pin3=VCC selected by SW2`；`pin4=GND`；`pullups=R3/R10 10KΩ to +3.3V`；`power_select=SW2 pin1 +5VOUT,pin3 +5VIN,common VCC`；`esd=D6 GI,D7 GO,D8 VCC` |
| 存储 | microSD SPI 映射 | `connector=J3 TF-015`；`cs=G12 via R19 33Ω`；`mosi=G14 via R20 33Ω`；`clk=G40 via R21 33Ω`；`miso=G39 via R22 33Ω`；`supply=+3.3V`；`ground=pins6,8`；`esd=D9-D12 PESDNC2FD3V3B` |
| 音频 | SPM1423 PDM 麦克风 | `microphone=U5 SPM1423HM4H-B`；`interface=PDM`；`data=G46 via R16 33Ω`；`clock=G43 via R17 33Ω`；`select=GND`；`supply=+3.3V`；`decoupling=C13 100nF` |
| 音频 | NS4168 I2S 喇叭路径 | `amplifier=U6 NS4168`；`lrclk=G43 via R23 33Ω`；`bclk=G41 via R24 33Ω`；`sdata=G42 via R25 33Ω`；`outputs=VON/VOP -> FB2/FB3 -> J4`；`filters=FB2/FB3 1000Ω/MB,C19/C20 1nF`；`supply=+3.3V via FB1 120Ω/MB` |
| GPIO 与控制信号 | 红外发射 GPIO | `gpio=G44`；`emitter=IR1`；`series_resistor=R14 22Ω`；`return=GND`；`direction=output` |
| 复位 | EN 与 G0 按键 | `reset=BTN1 -> EN low,R15 10KΩ,D4`；`boot=BTN2 -> G0 low,R18 10KΩ,D5`；`module_button=Stamp S1 -> GPIO0 low,R4 10KΩ,D1`；`supply=+3.3V` |
| 总线 | 56 键键盘矩阵 | `decoder=U7 74HC138`；`address=A0 G8,A1 G9,A2 G11`；`outputs=Y0-Y7 via R34-R27 22Ω`；`scan_lines=G13,G15,G3,G4,G5,G6,G7`；`switches=S1-S56`；`layout=4x14`；`key_count=56` |
| 接口 | M1 Stamp-S3A 主板针脚映射 | `P1=1 GI (GPIO1),2 GO (GPIO2),3 G3,4 G4,5 G5,6 G6,7 G7,8 G8,9 G9,10 G10,11 GND,12 G11,13 +5VIN,14 G12,15 G13,16 G14,17 G15`；`P2=1 +3.3V,2 G46,3 G43,4 G42,5 G44/Rx,6 G41/MTDI,7 EN,8 G40/MTDO,9 G0/Boot,10 G39/MTCK,11 GND`；`module=M1 STAMP-S3-DIP-1.27` |
| 系统结构 | Stamp-S3A 内部架构 | `soc=U1 ESP32-S3FN8`；`clock=X1 40MHz`；`rf=ANT1`；`usb=J2 USB-TYPEC`；`dcdc=U4 JW5712`；`display=J3 + U2 AW35122FDR`；`rgb=U3 WS2812`；`module_headers=M1/J1` |
| 总线 | Stamp-S3A 显示 SPI 与控制 | `reset=GPIO33 DISP_RST`；`dc=GPIO34 DISP_RS`；`mosi=GPIO35 DISP_MOSI`；`sck=GPIO36 DISP_SCK`；`cs=GPIO37 DISP_CS`；`backlight_enable=GPIO38 DISP_BL`；`connector=J3 HDGC/0.5K-HX-8PWB`；`supply=VDD_3V3 and BL_3V3` |
| 电源 | 显示背光与 RGB 共用 BL_3V3 | `load_switch=U2 AW35122FDR`；`input=VDD_3V3`；`enable=DISP_BL GPIO38`；`output=BL_3V3`；`consumers=J3 pin8 display backlight,U3 WS2812 VDD`；`decoupling=C3 100nF,C17 10uF` |
| 核心器件 | Stamp-S3A RGB LED | `led=U3 WS2812`；`data_in=GPIO21 SK_DIN`；`data_out=SK_DOUT`；`supply=BL_3V3`；`ground=GND` |
| 总线 | Stamp-S3A 原生 USB | `controller=U1 ESP32-S3FN8`；`dp=GPIO20 USB_DU_P -> L5 -> USB_D_P -> J2 DP1`；`dn=GPIO19 USB_DU_N -> L5 -> USB_D_N -> J2 DN1`；`esd=D3/D5 PESDNC2FD3V3B`；`cc=R1/R2 5.1KΩ`；`fuse=F1 6V/1A PPTC`；`power=J2 VCC -> VIN_5V` |
| 时钟 | ESP32-S3FN8 40MHz 主时钟 | `crystal=X1 40MHz`；`mcu=U1 ESP32-S3FN8`；`pins=XTAL_P/XTAL_N`；`nets=XTAL_40M_P/XTAL_40M_N`；`inductor=L3 10nH`；`load_caps=C9 12pF,C14 12pF` |
| 射频 | Stamp-S3A 板载天线匹配 | `antenna=ANT1`；`mcu_pin=U1 LNA_IN`；`net=ESP_LNA`；`series=L6 0Ω,L1 2.7nH`；`shunt=C19 4.3nH,C20 NC,C2 2.2pF,C1 1.8pF` |
| 保护电路 | 按键、Grove、microSD 与 USB 保护 | `buttons=D4 EN,D5 G0`；`grove=D6 GI,D7 GO,D8 VCC`；`microsd=D9-D12 CS/MOSI/CLK/MISO`；`usb=Stamp D3/D5 USB_D_P/USB_D_N`；`power=Stamp D14 VIN_5V,F1 6V/1A PPTC`；`esd_part=PESDNC2FD3V3B/PESDNC2FD5VB` |
| 电源 | 120mAh 与 1400mAh 电池规格 | `documented_internal_capacity=120mAh`；`documented_base_capacity=1400mAh`；`main_connector=J1 BAT+/BAT-`；`base_connector=P1 -> F1 -> VBAT`；`charger=TP4057 with R5 3.3KΩ`；`cell_part_number=null`；`chemistry=null`；`protection=null`；`temperature_monitor=null` |
| 核心器件 | ST7789V2 显示面板规格 | `documented_driver=ST7789V2`；`documented_size=1.14 inch`；`documented_resolution=240x135`；`schematic_connector=J3 HDGC/0.5K-HX-8PWB`；`schematic_driver=null`；`schematic_resolution=null` |
| 音频 | 麦克风与喇叭性能 | `microphone=SPM1423HM4H-B`；`amplifier=NS4168`；`documented_speaker=8Ω@1W`；`documented_features=recording,wake-up`；`mic_sensitivity=null`；`mic_snr=null`；`speaker_impedance_shown=null`；`measured_power=null`；`thd=null` |
| 其他事实 | 红外距离与功耗测试 | `documented_ir_0deg=410cm`；`documented_ir_45deg=170cm`；`documented_ir_90deg=66cm`；`documented_sleep=4.2V@0.15uA`；`documented_ir_mode=4.2V/148.07mA`；`documented_key_mode=4.2V/138.93mA`；`test_conditions=null`；`firmware_state=null` |
| 内存与 Flash | ESP32-S3FN8 的 8MB Flash | `part_number=ESP32-S3FN8`；`documented_flash=8MB`；`external_memory=null`；`schematic_capacity_field=null` |
| 射频 | 优化天线性能 | `antenna=Stamp ANT1`；`matching=L6/C19/C20/L1/C2/C1`；`gain=null`；`efficiency=null`；`range=null`；`return_loss=null`；`radiation_pattern=null`；`certification=null` |

## 待确认事项

- `power.documented-batteries`：正文称主机内置 120mAh、电池底座 1400mAh；原理图只显示主板 J1 BAT+/BAT-、TP4057/VBAT_IN 和底座 P1/F1/VBAT，未标电芯型号、容量、化学体系、保护板、极性定义或温度监测。（证据：图 357b7181a648 / 第 1 页 / 主板第 1 页 A1-B2，TP4057/J1/VBAT 路径，无容量或电芯规格; 图 cc14296e8216 / 第 1 页 / 底座第 1 页 P1/F1/VBAT，无容量或电芯规格）
- `component.documented-display`：正文称屏幕为 ST7789V2、1.14 英寸、240×135；Stamp-S3A 原理图只显示 J3/J1 显示连接器、SPI/控制信号与背光电源，没有面板位号、驱动 IC 型号、尺寸或分辨率。（证据：图 1156e645de35 / 第 1 页 / Stamp 页 LCD 区 J3/J1/U2，仅有接口与背光，无 ST7789V2/尺寸/分辨率文字）
- `audio.documented-performance`：正文称 SPM1423 支持录音/唤醒并称喇叭为 8Ω@1W、I2S@NS4168；原理图确认型号和数字音频连接，但未标麦克风灵敏度/SNR/PDM 时钟范围、喇叭阻抗/额定功率、功放输出条件或整机失真。（证据：图 357b7181a648 / 第 1 页 / 主板第 1 页 U5/U6/J4 音频连接，无性能表）
- `other.documented-ir-power-performance`：正文列出红外 0°/45°/90° 距离 410/170/66cm、4.2V 休眠电流 0.15uA，以及 IR/按键模式 148.07/138.93mA；原理图只显示 IR1/R14、G10 分压和电源路径，未给出测试条件、固件状态、测量点或容差。（证据：图 357b7181a648 / 第 1 页 / 主板第 1 页电源、G10 检测与 G44/IR1/R14 区，无测试数据）
- `memory.documented-esp32-s3fn8`：Stamp-S3A 原理图明确标 U1 为 ESP32-S3FN8，正文将其解释为 8MB Flash；本页未单列容量字段或外部存储器，容量含义需由该 SoC datasheet 或实机确认。（证据：图 1156e645de35 / 第 1 页 / Stamp 页 U1 ESP32-S3FN8 型号，图中无独立容量字段）
- `rf.documented-optimized-antenna`：原理图确认 Stamp-S3A 的 ANT1 及匹配元件，但正文所称优化天线和更佳信号接收未在图中量化增益、效率、范围、回波损耗、方向图或认证结果。（证据：图 1156e645de35 / 第 1 页 / Stamp 页 A1-A2 ANT1 匹配网络，无射频性能表）
- `review.battery-safety-capacity`：请按 K132-V11 量产 BOM 确认 120mAh 与 1400mAh 电芯型号、化学体系、极性、保护板、充电参数及温度安全边界。；原因：容量和电池安全边界未标在四张原理图中。
- `review.display-panel`：请用当前屏幕模组 BOM/丝印确认 ST7789V2、1.14 英寸、240×135 及初始化参数。；原因：原理图只有显示接口与背光电源。
- `review.audio-performance`：请用 SPM1423/NS4168 datasheet、喇叭 BOM 和整机实测确认麦克风参数、PDM 时钟、8Ω@1W、输出功率与失真。；原因：连接图不能证明额定与整机音频性能。
- `review.ir-power-performance`：请提供三角度红外距离及休眠/IR/按键电流的硬件版本、固件状态、测量点、仪器和环境条件。；原因：这些测量值无法由原理图独立验证。
- `review.flash-capacity`：请用 ESP32-S3FN8 datasheet 或实机确认集成 Flash 容量为 8MB。；原因：板级原理图仅标 SoC 型号，未写容量字段。
- `review.rf-performance`：Stamp-S3A 优化天线的增益、效率、范围、回波损耗、方向图和认证结果是什么？；原因：原理图只确认天线与匹配网络。

## 原理图来源

| 资源 | 页码 | SHA-256 | 原始地址 |
| --- | --- | --- | --- |
| 1 | 1 | `357b7181a648833a1883c80e5e8602538ead24efac80074f1942f786b95b7d0a` | `https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1127/Sch_M5Cardputer_sch_01.png` |
| 2 | 1 | `1437934f56e61ed90222d8a0ed70ed9f82264036223cdea685878320e4cacc12` | `https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1127/Sch_M5Cardputer_sch_02.png` |
| 3 | 1 | `cc14296e8216974859d827a0530ad8664109317a45da7f2a4a65ba35358fae35` | `https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1127/M5Cardputer_Base_sch_01.png` |
| 4 | 1 | `1156e645de35fe68e6458e9131657c8f02045bbcd14f97ab190bb1486ee7a1c5` | `https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1150/Sch_StampS3_v0.3.3_page_01.png` |

---

源文档：`zh_CN/core/Cardputer V1.1.md`

源文档 SHA-256：`76319744b87b328d55a7b351ec80e2e153eeaa23e4a32278c1208f89efdeaaf4`

*该文档由专用原理图子智能体基于原理图证据自动生成；无法确认的内容集中列在“待确认事项”章节。*
