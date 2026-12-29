# StickS3 原理图描述

## 快速信息

| 项目 | 内容 |
| --- | --- |
| 产品 | StickS3 |
| SKU | K150 |
| 产品 ID | `sticks3-c6d889ecb262` |
| 源文档 | `zh_CN/core/StickS3.md` |

## 概述

StickS3 v0.6 以 ESP32-S3-PICO-1 为主控，PY32L020F15U6/PY32_PMIC 管理 L0、L1、L2、L3A、L3B 电源状态和 EXT_5V 方向；板上集成 BMI270、ES8311、MSM381A3729H9BPC 麦克风、AW8737A 功放、LCD BTB、USB-C、Hat2/Grove、按键和 IPEX 天线。独立 IR/扬声器小板含 VSOP3838 接收、IR928-6C/F1 发射和扬声器连接器。源文档给出的器件地址、N8R8 容量、LCD/扬声器/电池规格与功耗测试条件未全部标在图面，集中列为待确认。

## 检索关键词

`StickS3`、`K150`、`v0.6`、`ESP32-S3-PICO-1-N8R8`、`ESP32-S3-PICO-1`、`8MB Flash`、`8MB PSRAM`、`PY32L020F15U6`、`PY32_PMIC`、`M5PM1`、`0x6E`、`BMI270`、`0x68`、`ES8311`、`0x18`、`AW8737A`、`MSM381A3729H9BPC`、`ST7789P3`、`CM1801F33`、`JW5712`、`AW35122FDR`、`SY7088`、`CH213K`、`AW32901FCR`、`Hat2-Bus`、`HY2.0-4P`、`EXT_5V_EN`、`G48_SCL`、`G47_SDA`、`VSOP3838`、`IR928-6C/F1`、`250mAh`

## 主要器件

| 位号 | 型号 | 作用 | 证据 |
| --- | --- | --- | --- |
| U20 | ESP32-S3-PICO-1 | StickS3 主控制器 | 图 8ad2e2249601 / 第 1 页 / B2-D4 Core MCU 区域 U20 ESP32-S3-PICO |
| U16 | PY32_PMIC / PY32L020F15U6 | 多级电源、ADC、唤醒、Boot 和状态灯管理控制器 | 图 7331f0025c71 / 第 1 页 / B3-D4 PMIC 区域 U16 PY32_PMIC; 图 de59ea40a3b0 / 第 1 页 / A1 Functions 表 PMIC Features 标 PY32L020F15U6 |
| U17 | BMI270 | 六轴 IMU | 图 8ad2e2249601 / 第 1 页 / A1 IMU 区域 U17 BMI270 |
| U18 | ES8311 | 单声道 I2S 音频编解码器 | 图 8ad2e2249601 / 第 1 页 / B1-C2 AUDIO 区域 U18 ES8311 |
| U19 | AW8737A | 差分扬声器功率放大器 | 图 8ad2e2249601 / 第 1 页 / C1-D2 SPKER 区域 U19 AW8737A |
| U21 | MSM381A3729H9BPC | 模拟 MEMS 麦克风 | 图 8ad2e2249601 / 第 1 页 / A4 MIC 区域 U21 MSM381A3729H9BPC |
| U7 | AW32901FCR | USB VBUS 输入过压保护 | 图 7331f0025c71 / 第 1 页 / A2 PROTECTION 区域 U7 AW32901FCR |
| U13/U14/U6/U11 | CH213K | USB、5VIN、电池与 Hat2 输入电源路径 OR | 图 7331f0025c71 / 第 1 页 / A2-A3 Charge/PowerPath 与 D3 Hat2 区域 U13/U14/U6/U11 CH213K |
| U3/U4/U1 | CM1801F33 | L0、L1 和 L3B 音频 3.3V LDO | 图 7331f0025c71 / 第 1 页 / B1-D1 L0/L1/L3B 区域 U3/U4/U1 CM1801F33 |
| U2 | JW5712 | L2 主控 3V3_L2 降压转换器 | 图 7331f0025c71 / 第 1 页 / C1 L2 区域 U2 JW5712 |
| U5/U12 | AW35122FDR | L3B LCD 电源与 EXT_5V 输入方向控制负载开关 | 图 7331f0025c71 / 第 1 页 / D1 L3B U5 与 C2-D3 Hat2 U12 AW35122FDR |
| U9 | SY7088 | Grove/IR 5V 升压转换器 | 图 7331f0025c71 / 第 1 页 / B2-C2 GROVE 区域 U9 SY7088 |
| U8 | TPS22916CNYFPR | BOOST_OUT 至 GROVE_5V 输出负载开关 | 图 7331f0025c71 / 第 1 页 / C2 GROVE 区域 U8 TPS22916CNYFPR |
| LCD_BTB | AXE512127D | LCD、触摸 I2C 与背光连接器 | 图 8ad2e2249601 / 第 1 页 / A3 LCD_BTB 区域 AXE512127D |
| J5 | ANT_PAD | ESP32-S3 外部天线焊接接口 | 图 8ad2e2249601 / 第 1 页 / B2-C3 J5 ANT_PAD 与 U20 LNA_IN 匹配网络 |
| IR-U1/IR-U3 | VSOP3838/IR928-6C-F1 | IR 子板红外接收与发射器件 | 图 a3253ca2ff5a / 第 1 页 / A1-C2 IR_TX/RX 区域 U1 VSOP3838 与 U3 IR928-6C/F1 |
| CN1/CN2 | AXE524124 / 2x8 header | IR/扬声器子板 BTB 与 Hat2 排针 | 图 a3253ca2ff5a / 第 1 页 / B3-C4 CN1 AXE524124 与 CN2 2x8 排针 |

## 系统结构

### L0/L1/L2/L3A/L3B 电源状态

功能页定义 L0=Shipping、L1=Standby、L2=DeepSleep、L3A=CORE ACTIVE、L3B=All ACTIVE；PMIC/PWR_BTN 在低功耗级保持，IMU 从 L1 起工作，ESP32-S3 与按键在 L2/L3A/L3B 工作，LCD/音频/IR 在 L3B 使用。

- 参数与网络：`l0=Shipping`；`l1=Standby`；`l2=DeepSleep`；`l3a=CORE ACTIVE`；`l3b=All ACTIVE`
- 证据：图 de59ea40a3b0 / 第 1 页 / A1-B8 Functions/Power Network 的 L0-L3B 状态矩阵

### StickS3 主控制器

U20 原理图器件值为 ESP32-S3-PICO，GPIO0-21、GPIO38-48、原生 USB GPIO19/20、LCD/I2S/IR/按键和 LNA_IN 网络均明确连接。

- 参数与网络：`reference=U20`；`part_number=ESP32-S3-PICO`；`native_usb=GPIO19 USB_D-,GPIO20 USB_D+`；`rf=LNA_IN`；`peripherals=LCD,I2S,IR,KEY,I2C`
- 证据：图 8ad2e2249601 / 第 1 页 / B2-D4 Core MCU 区域 U20 ESP32-S3-PICO 全部网络

## 电源

### 内置 5V 至电池充电

U15 充电器以 Internal_5V 为 VCC、VBAT_L0 为 BAT，CHRG/DONE/CE 连接 PYG0_CHG_STAT 与 CHG_EN 周边网络；图面明确标注充电电流 190mA。

- 参数与网络：`reference=U15`；`input=Internal_5V`；`battery=VBAT_L0`；`status=PYG0_CHG_STAT`；`enable=CHG_EN`；`charge_current_ma=190`
- 证据：图 7331f0025c71 / 第 1 页 / A3 CHARGE 区域 U15、Internal_5V/VBAT_L0 与 190mA 注记

### USB、5VIN 与电池电源 OR

U13 CH213K 将 Internal_5V 送入 VBUS_L0，U14 CH213K 将 VBAT_L0 送入 VBUS_L0，U6 CH213K 将 5VIN_L0 送入 Internal_5V，U11 CH213K 将 HAT2_5VIN 送入 Internal_5V。

- 参数与网络：`u13=Internal_5V->VBUS_L0`；`u14=VBAT_L0->VBUS_L0`；`u6=5VIN_L0->Internal_5V`；`u11=HAT2_5VIN->Internal_5V`；`part_number=CH213K`
- 证据：图 7331f0025c71 / 第 1 页 / A2-A3 U13/U14/U6 与 D3 U11 CH213K 电源路径

### 3V3_L0 与 3V3_L1

U3 CM1801F33 以 VBUS_L0 生成常开 3V3_L0，图面标 Iq 0.8µA；U4 CM1801F33 以 VBUS_L0 生成 3V3_L1，EN 由 3V3_L1_EN 控制并经 R5 1 MΩ 下拉，同样标 Iq 0.8µA。

- 参数与网络：`l0=U3 CM1801F33 VBUS_L0->3V3_L0 always on`；`l1=U4 CM1801F33 VBUS_L0->3V3_L1 enable 3V3_L1_EN`；`iq=0.8uA each`
- 证据：图 7331f0025c71 / 第 1 页 / B1-C1 L0常开/L1开关 区域 U3/U4 与 Iq 注记

### 3V3_L2 主控电源

U2 JW5712 以 VBUS_L0 为输入，EN 接 3V3_L2_EN，经 L1 FTC121065S2R2MBCA 生成 3V3_L2。

- 参数与网络：`converter=U2 JW5712`；`input=VBUS_L0`；`enable=3V3_L2_EN`；`inductor=L1 FTC121065S2R2MBCA`；`output=3V3_L2`
- 证据：图 7331f0025c71 / 第 1 页 / C1 L2开关 区域 U2、L1、VBUS_L0 与 3V3_L2

### L3B LCD 与音频电源

U1 CM1801F33 以 VBUS_L0 生成 3V3_L3B_AU 音频电源，U5 AW35122FDR 由 3V3_L2 生成 3V3_L3B LCD 电源；两路均由 PYG2_L3B_EN 控制。

- 参数与网络：`audio=U1 CM1801F33 VBUS_L0->3V3_L3B_AU`；`lcd=U5 AW35122FDR 3V3_L2->3V3_L3B`；`enable=PYG2_L3B_EN`
- 证据：图 7331f0025c71 / 第 1 页 / D1 L3B开关 区域 U1/U5、3V3_L3B_AU/3V3_L3B

### Grove/Hat2 EXT_5V 双向路径

U9 SY7088 以 VBUS_L0 升压生成 BOOST_OUT，图面标最大 0.6A；U8 TPS22916CNYFPR 在 EXT_5V_EN 控制下将 BOOST_OUT 输出为 GROVE_5V。U12 AW35122FDR 与 Q1 2N7002T 构成 GROVE_5V 至 Internal_5V 的反向输入路径，HAT2_5VIN 另经 U11 CH213K 输入 Internal_5V。

- 参数与网络：`boost=U9 SY7088 VBUS_L0->BOOST_OUT max 0.6A`；`output_switch=U8 TPS22916CNYFPR BOOST_OUT->GROVE_5V`；`input_switch=U12 AW35122FDR GROVE_5V->Internal_5V via Q1 control`；`hat_input=U11 CH213K HAT2_5VIN->Internal_5V`；`control=EXT_5V_EN`
- 证据：图 7331f0025c71 / 第 1 页 / B2-C2 GROVE U9/U8 与 C2-D3 HAT2 U12/Q1/U11 电源路径

## 接口

### USB Type-C 输入

J1 USB_C_16P_Horizontal 的 VBUS 输出 VUSBIN_L0，A6/B6 并接 USB_P，A7/B7 并接 USB_N，CC1/CC2 分别经 R3/R4 5.1 kΩ 下拉到 GND；数据线由 D1/D2 ESDS311 保护。

- 参数与网络：`connector=J1 USB_C_16P_Horizontal`；`power=VUSBIN_L0`；`d_plus=A6,B6 USB_P`；`d_minus=A7,B7 USB_N`；`cc_pulldowns=R3=5.1k,R4=5.1k`；`esd=D1,D2 ESDS311`
- 证据：图 7331f0025c71 / 第 1 页 / A1 TYPEC 区域 J1、R3/R4、D1/D2 与 USB_P/N

### Hat2 16 针外部接口

CN2 的图纸脚号从 1 到 16 依次为GND、5V_VBUS、BOOT_OUT、EXT_GPIO1、EXT_GPIO8、EXT_BAT、SYS_3V3、5V_IN、EXT_GPIO3、EXT_GPIO2、EXT_GPIO44、EXT_GPIO43、EXT_GPIO7、EXT_GPIO6、EXT_GPIO4、EXT_GPIO5。其中第 2 脚沿折线接 5V_VBUS，第 3 脚为 BOOT_OUT。面向图纸符号，左列自上而下为 1 至 8，右列自上而下为 16 至 9。产品页 Hat2-Bus 表右列自上而下的行号 9 至 16 不能直接当作 CN2 的脚号。

- 参数与网络：`reference=CN2`；`pin1=GND`；`pin2=5V_VBUS`；`pin3=BOOT_OUT`；`pin4=EXT_GPIO1`；`pin5=EXT_GPIO8`；`pin6=EXT_BAT`；`pin7=SYS_3V3`；`pin8=5V_IN`；`pin9=EXT_GPIO3`；`pin10=EXT_GPIO2`；`pin11=EXT_GPIO44`；`pin12=EXT_GPIO43`；`pin13=EXT_GPIO7`；`pin14=EXT_GPIO6`；`pin15=EXT_GPIO4`；`pin16=EXT_GPIO5`
- 证据：图 a3253ca2ff5a / 第 1 页 / B3-C4 CN2，两列编号、2 脚折线与 3 脚网络标签

### HY2.0-4P Grove 接口

J3 CON4 的 1 至 4 脚依次为 GND、GROVE_5V、GROVE_G9、GROVE_G10。图纸符号从上到下的脚号为 4、3、2、1。TVS1 接 GROVE_G10，TVS2 接 GROVE_G9，型号均为 ESDS311。

- 参数与网络：`reference=J3`；`pin1=GND`；`pin2=GROVE_5V`；`pin3=GROVE_G9`；`pin4=GROVE_G10`；`esd=TVS1:G10,TVS2:G9`
- 证据：图 7331f0025c71 / 第 1 页 / C2 GROVE，J3 左侧四根引线、TVS1 和 TVS2

### LCD BTB 接口

AXE512127D 连接 3V3_L3B、G41_LCD_CS、G40_SCK、G39_MOSI、G45_LCD_RS、G21_LCD_RST、G48_SCL、G47_SDA 与 G38_LCD_BL；Q6 2N7002T 参与背光控制。

- 参数与网络：`connector=AXE512127D`；`spi=G41_LCD_CS,G40_SCK,G39_MOSI,G45_LCD_RS,G21_LCD_RST`；`i2c=G48_SCL,G47_SDA`；`backlight=G38_LCD_BL via Q6 2N7002T`；`supply=3V3_L3B`
- 证据：图 8ad2e2249601 / 第 1 页 / A3 LCD_BTB 区域 AXE512127D、Q6 与全部 LCD/I2C 网络

### ESP32-S3 原生 USB

USB_N/USB_P 通过两只 22 Ω 电阻和 FT1 SDMM0806H-2-900T 共模器件形成 G19_DM/G20_DP，并连接 U20 GPIO19/USB_D- 与 GPIO20/USB_D+。

- 参数与网络：`d_minus=USB_N-22R-FT1-G19_DM/U20 USB_D-`；`d_plus=USB_P-22R-FT1-G20_DP/U20 USB_D+`；`filter=FT1 SDMM0806H-2-900T`
- 证据：图 8ad2e2249601 / 第 1 页 / D2-D3 USB差分走线 FT1 与 U20 GPIO19/20

### IR 与扬声器子板

IR 子板 U1 VSOP3838 由 5V_VBUS 供电，RX 经 R6 10 kΩ 输出 LED_RX并由 R5 20 kΩ 下拉；IR928-6C/F1 经 R2 10 Ω 和 Q1 低端开关发射，LED_TX 经 R3 22 Ω 驱动并由 R1 10 kΩ 下拉；U4 两针接口接 SPK_P/N。

- 参数与网络：`receiver=U1 VSOP3838,5V_VBUS,LED_RX`；`transmitter=U3 IR928-6C/F1,R2 10R,Q1,LED_TX via R3 22R`；`speaker=U4 pin2 SPK_P,pin1 SPK_N`
- 证据：图 a3253ca2ff5a / 第 1 页 / A1-C2 IR_TX/RX/SPK 区域 U1/U3/Q1/U4 与 LED_RX/TX/SPK_P/N

## 总线

### 音频 I2C 电源域隔离

AUDIO_I2C_SCL/SDA 通过 Q4A/Q4B/Q5A/Q5B 四个 2N7002DW 与 G48_SCL/G47_SDA 双向连接，音频侧以 3V3_L3B_AU、主控侧以 3V3_L2 供电，R33/R34 为 2.2 kΩ 音频侧上拉。

- 参数与网络：`audio_side=AUDIO_I2C_SCL,AUDIO_I2C_SDA at 3V3_L3B_AU`；`system_side=G48_SCL,G47_SDA at 3V3_L2`；`switches=Q4A,Q4B,Q5A,Q5B 2N7002DW`；`pullups=R33=2.2k,R34=2.2k`
- 证据：图 8ad2e2249601 / 第 1 页 / A2 I2C HOT PLUGIN 区域全部 MOSFET 与双电源域

## GPIO 与控制信号

### PY32_PMIC 控制映射

U16 通过 G48_SCL/G47_SDA 接 I2C，输出 3V3_L2_EN、3V3_L1_EN、EXT_5V_EN、CHG_EN、VBAT_ADC_EN、PY_STATUS_LED 与 G0_BOOT_OUT，并采集 EXT_5V_ADC、5VIN_ADC、VBAT_ADC、PYG0_CHG_STAT、PYG2_L3B_EN、PYG4_IMU_INT、PYG3_SPK_Pulse、PYG1_IRQ 和 PWR_BTN。

- 参数与网络：`i2c=G48_SCL,G47_SDA`；`outputs=3V3_L2_EN,3V3_L1_EN,EXT_5V_EN,CHG_EN,VBAT_ADC_EN,PY_STATUS_LED,G0_BOOT_OUT`；`signals=EXT_5V_ADC,5VIN_ADC,VBAT_ADC,PYG0_CHG_STAT,PYG2_L3B_EN,PYG4_IMU_INT,PYG3_SPK_Pulse,PYG1_IRQ,PWR_BTN`
- 证据：图 7331f0025c71 / 第 1 页 / B3-D4 U16 PY32_PMIC 全部控制、ADC、I2C、唤醒和按键网络

### KEY1 与 KEY2

S2 按下将 G11_KEY1 接地，R37 10 kΩ 上拉至 3V3_L2、C52 1 nF 对地；S3 对 G12_KEY2 使用相同结构，R36 10 kΩ、C53 1 nF。

- 参数与网络：`key1=S2 G11_KEY1,R37 10k,C52 1nF`；`key2=S3 G12_KEY2,R36 10k,C53 1nF`
- 证据：图 8ad2e2249601 / 第 1 页 / C2 KEY 区域 S2/S3、G11/G12、R36/R37 与 C52/C53

### PWR_BTN 与状态 LED

S1 按下将 PWR_BTN 接地，R17 10 kΩ 上拉至 3V3_L0、C27 10 nF 对地；绿色 LED1 由 3V3_L0 经 R25 1 kΩ 和 Q3 2N7002T 控制，Q3 栅极接 PY_STATUS_LED。

- 参数与网络：`button=S1 PWR_BTN,R17 10k,C27 10nF`；`status_led=3V3_L0-R25 1k-LED1-Q3 2N7002T`；`led_control=PY_STATUS_LED`
- 证据：图 7331f0025c71 / 第 1 页 / B3 PMIC 上方 PWR_BTN 与 STATUS LED 电路

## 复位

### SOC_RESET 与 GPIO0 Boot

SOC_RESET 由 R40 10 kΩ 上拉至 3V3_L2、C16 1 µF 对地并接 U20 CHIP_PU；G0_BOOT_OUT 由 R46 10 kΩ 上拉至 3V3_L2并接 U20 GPIO0(strap)。

- 参数与网络：`reset=R40 10k,C16 1uF to U20 CHIP_PU`；`boot=G0_BOOT_OUT,R46 10k to U20 GPIO0`
- 证据：图 8ad2e2249601 / 第 1 页 / C2-D3 RC_RESET/G0_BOOT_OUT 与 U20 CHIP_PU/GPIO0

## 保护电路

### USB 输入 5V 过压保护

U7 AW32901FCR 的三路 IN 接 VUSBIN_L0、三路 OUT 输出 5VIN_L0，图面标注 OVP=5V，输入 C13 22 µF、输出 C19 22 µF。

- 参数与网络：`reference=U7 AW32901FCR`；`input=VUSBIN_L0`；`output=5VIN_L0`；`ovp_note=OVP=5V`；`capacitors=C13=22uF,C19=22uF`
- 证据：图 7331f0025c71 / 第 1 页 / A2 PROTECTION 区域 U7、OVP=5V、VUSBIN_L0/5VIN_L0

## 音频

### ES8311 音频编解码

U18 ES8311 通过 AUDIO_I2C_SCL/SDA 配置，G18_I2S_MCLK、G17_I2S_BCLK、G15_I2S_LRCK、G16_I2S_DADC、G14_I2S_DDAC 连接主控；MIC1_P/N 接麦克风输入，DAC_L_P/N 接功放输入链。

- 参数与网络：`reference=U18 ES8311`；`i2c=AUDIO_I2C_SCL,AUDIO_I2C_SDA`；`i2s=G18_MCLK,G17_BCLK,G15_LRCK,G16_DADC,G14_DDAC`；`microphone=MIC1_P,MIC1_N`；`dac=DAC_L_P,DAC_L_N`；`supply=3V3_L3B_AU`
- 证据：图 8ad2e2249601 / 第 1 页 / B1-C2 U18 ES8311 全部 I2C、I2S、麦克风与 DAC 网络

### MEMS 麦克风

U21 MSM381A3729H9BPC 由 3V3_L3B_AU 经 R52 100 Ω 和 C65 100 nF 供电，OUT 经 R48 0 Ω 输出 MIC1_P，MIC1_N 通过 R49/R26 0 Ω 参考 AGND。

- 参数与网络：`reference=U21 MSM381A3729H9BPC`；`supply=3V3_L3B_AU via R52 100R`；`output=MIC1_P via R48 0R`；`reference_net=MIC1_N via R49/R26 0R to AGND`
- 证据：图 8ad2e2249601 / 第 1 页 / A4 MIC 区域 U21、R48/R49/R26/R52、C65 与 MIC1_P/N

### AW8737A 扬声器功放

U19 AW8737A 的 INP/INN 通过 R31/R32 10 kΩ 接 DAC_L_P/N，SHDN 由 PYG3_SPK_Pulse 控制，电源接 VBUS_L0，VOP/VON 经 FB1/FB2 120Ω@100MHz 输出 SPK_P/N。

- 参数与网络：`reference=U19 AW8737A`；`inputs=DAC_L_P,DAC_L_N via R31/R32 10k`；`shutdown=PYG3_SPK_Pulse`；`supply=VBUS_L0`；`outputs=SPK_P,SPK_N via FB1/FB2 120R@100MHz`
- 证据：图 8ad2e2249601 / 第 1 页 / C1-D2 SPKER 区域 U19、R31/R32、PYG3_SPK_Pulse 与 SPK_P/N

## 传感器

### BMI270 连接

U17 BMI270 由 3V3_L1 供电，SCL/SDA 接 G48_SCL/G47_SDA，INT1 接 PYG4_IMU_INT，CSB 接 3V3_L1；ASDx/ASCx 和 INT2 标未连接。

- 参数与网络：`reference=U17 BMI270`；`supply=3V3_L1`；`scl=G48_SCL`；`sda=G47_SDA`；`interrupt=INT1 PYG4_IMU_INT`；`chip_select=CSB to 3V3_L1`；`nc=ASDx,ASCx,INT2`
- 证据：图 8ad2e2249601 / 第 1 页 / A1 U17 BMI270、3V3_L1、G48/G47、PYG4_IMU_INT 与 NC 标记

## 射频

### ESP32-S3 天线匹配

J5 ANT_PAD 经两组 0Ω(TBD) 串联位 L3/L5 和 C67/C68/C62/C63 NC(TBD) 对地匹配位，以 50Ω 受控阻抗连接 U20 LNA_IN。

- 参数与网络：`connector=J5 ANT_PAD`；`series=L3 0R(TBD),L5 0R(TBD)`；`shunt=C67,C68,C62,C63 NC(TBD)`；`impedance=50R controlled`；`destination=U20 LNA_IN`
- 证据：图 8ad2e2249601 / 第 1 页 / B2-C3 J5 至 U20 LNA_IN 的两组匹配网络与 50Ω 注记

## 模拟电路

### 电池与 5V 电源检测

VBAT_ADC 由 Q2A/Q2B CJ3439KDW 和 VBAT_ADC_EN 控制后经 R23/R24 分压、C30 滤波；GROVE_5V 经 R21/R22 分压形成 EXT_5V_ADC，5VIN_L0 经 R19/R20 分压形成 5VIN_ADC。

- 参数与网络：`battery=VBAT_L0-Q2A/Q2B-VBAT_ADC_EN-R23/R24-C30-VBAT_ADC`；`external_5v=R21/R22 divider to EXT_5V_ADC`；`input_5v=R19/R20 divider to 5VIN_ADC`
- 证据：图 7331f0025c71 / 第 1 页 / A4 ADC DET 区域 VBAT_ADC、EXT_5V_ADC 与 5VIN_ADC

## 参数与信号索引

| 分类 | 对象 | 参数 |
| --- | --- | --- |
| 系统结构 | L0/L1/L2/L3A/L3B 电源状态 | `l0=Shipping`；`l1=Standby`；`l2=DeepSleep`；`l3a=CORE ACTIVE`；`l3b=All ACTIVE` |
| 系统结构 | StickS3 主控制器 | `reference=U20`；`part_number=ESP32-S3-PICO`；`native_usb=GPIO19 USB_D-,GPIO20 USB_D+`；`rf=LNA_IN`；`peripherals=LCD,I2S,IR,KEY,I2C` |
| 接口 | USB Type-C 输入 | `connector=J1 USB_C_16P_Horizontal`；`power=VUSBIN_L0`；`d_plus=A6,B6 USB_P`；`d_minus=A7,B7 USB_N`；`cc_pulldowns=R3=5.1k,R4=5.1k`；`esd=D1,D2 ESDS311` |
| 保护电路 | USB 输入 5V 过压保护 | `reference=U7 AW32901FCR`；`input=VUSBIN_L0`；`output=5VIN_L0`；`ovp_note=OVP=5V`；`capacitors=C13=22uF,C19=22uF` |
| 电源 | 内置 5V 至电池充电 | `reference=U15`；`input=Internal_5V`；`battery=VBAT_L0`；`status=PYG0_CHG_STAT`；`enable=CHG_EN`；`charge_current_ma=190` |
| 电源 | USB、5VIN 与电池电源 OR | `u13=Internal_5V->VBUS_L0`；`u14=VBAT_L0->VBUS_L0`；`u6=5VIN_L0->Internal_5V`；`u11=HAT2_5VIN->Internal_5V`；`part_number=CH213K` |
| 电源 | 3V3_L0 与 3V3_L1 | `l0=U3 CM1801F33 VBUS_L0->3V3_L0 always on`；`l1=U4 CM1801F33 VBUS_L0->3V3_L1 enable 3V3_L1_EN`；`iq=0.8uA each` |
| 电源 | 3V3_L2 主控电源 | `converter=U2 JW5712`；`input=VBUS_L0`；`enable=3V3_L2_EN`；`inductor=L1 FTC121065S2R2MBCA`；`output=3V3_L2` |
| 电源 | L3B LCD 与音频电源 | `audio=U1 CM1801F33 VBUS_L0->3V3_L3B_AU`；`lcd=U5 AW35122FDR 3V3_L2->3V3_L3B`；`enable=PYG2_L3B_EN` |
| 电源 | Grove/Hat2 EXT_5V 双向路径 | `boost=U9 SY7088 VBUS_L0->BOOST_OUT max 0.6A`；`output_switch=U8 TPS22916CNYFPR BOOST_OUT->GROVE_5V`；`input_switch=U12 AW35122FDR GROVE_5V->Internal_5V via Q1 control`；`hat_input=U11 CH213K HAT2_5VIN->Internal_5V`；`control=EXT_5V_EN` |
| 模拟电路 | 电池与 5V 电源检测 | `battery=VBAT_L0-Q2A/Q2B-VBAT_ADC_EN-R23/R24-C30-VBAT_ADC`；`external_5v=R21/R22 divider to EXT_5V_ADC`；`input_5v=R19/R20 divider to 5VIN_ADC` |
| GPIO 与控制信号 | PY32_PMIC 控制映射 | `i2c=G48_SCL,G47_SDA`；`outputs=3V3_L2_EN,3V3_L1_EN,EXT_5V_EN,CHG_EN,VBAT_ADC_EN,PY_STATUS_LED,G0_BOOT_OUT`；`signals=EXT_5V_ADC,5VIN_ADC,VBAT_ADC,PYG0_CHG_STAT,PYG2_L3B_EN,PYG4_IMU_INT,PYG3_SPK_Pulse,PYG1_IRQ,PWR_BTN` |
| 接口 | Hat2 16 针外部接口 | `reference=CN2`；`pin1=GND`；`pin2=5V_VBUS`；`pin3=BOOT_OUT`；`pin4=EXT_GPIO1`；`pin5=EXT_GPIO8`；`pin6=EXT_BAT`；`pin7=SYS_3V3`；`pin8=5V_IN`；`pin9=EXT_GPIO3`；`pin10=EXT_GPIO2`；`pin11=EXT_GPIO44`；`pin12=EXT_GPIO43`；`pin13=EXT_GPIO7`；`pin14=EXT_GPIO6`；`pin15=EXT_GPIO4`；`pin16=EXT_GPIO5` |
| 接口 | HY2.0-4P Grove 接口 | `reference=J3`；`pin1=GND`；`pin2=GROVE_5V`；`pin3=GROVE_G9`；`pin4=GROVE_G10`；`esd=TVS1:G10,TVS2:G9` |
| 传感器 | BMI270 连接 | `reference=U17 BMI270`；`supply=3V3_L1`；`scl=G48_SCL`；`sda=G47_SDA`；`interrupt=INT1 PYG4_IMU_INT`；`chip_select=CSB to 3V3_L1`；`nc=ASDx,ASCx,INT2` |
| 总线 | 音频 I2C 电源域隔离 | `audio_side=AUDIO_I2C_SCL,AUDIO_I2C_SDA at 3V3_L3B_AU`；`system_side=G48_SCL,G47_SDA at 3V3_L2`；`switches=Q4A,Q4B,Q5A,Q5B 2N7002DW`；`pullups=R33=2.2k,R34=2.2k` |
| 接口 | LCD BTB 接口 | `connector=AXE512127D`；`spi=G41_LCD_CS,G40_SCK,G39_MOSI,G45_LCD_RS,G21_LCD_RST`；`i2c=G48_SCL,G47_SDA`；`backlight=G38_LCD_BL via Q6 2N7002T`；`supply=3V3_L3B` |
| 音频 | ES8311 音频编解码 | `reference=U18 ES8311`；`i2c=AUDIO_I2C_SCL,AUDIO_I2C_SDA`；`i2s=G18_MCLK,G17_BCLK,G15_LRCK,G16_DADC,G14_DDAC`；`microphone=MIC1_P,MIC1_N`；`dac=DAC_L_P,DAC_L_N`；`supply=3V3_L3B_AU` |
| 音频 | MEMS 麦克风 | `reference=U21 MSM381A3729H9BPC`；`supply=3V3_L3B_AU via R52 100R`；`output=MIC1_P via R48 0R`；`reference_net=MIC1_N via R49/R26 0R to AGND` |
| 音频 | AW8737A 扬声器功放 | `reference=U19 AW8737A`；`inputs=DAC_L_P,DAC_L_N via R31/R32 10k`；`shutdown=PYG3_SPK_Pulse`；`supply=VBUS_L0`；`outputs=SPK_P,SPK_N via FB1/FB2 120R@100MHz` |
| GPIO 与控制信号 | KEY1 与 KEY2 | `key1=S2 G11_KEY1,R37 10k,C52 1nF`；`key2=S3 G12_KEY2,R36 10k,C53 1nF` |
| 射频 | ESP32-S3 天线匹配 | `connector=J5 ANT_PAD`；`series=L3 0R(TBD),L5 0R(TBD)`；`shunt=C67,C68,C62,C63 NC(TBD)`；`impedance=50R controlled`；`destination=U20 LNA_IN` |
| 复位 | SOC_RESET 与 GPIO0 Boot | `reset=R40 10k,C16 1uF to U20 CHIP_PU`；`boot=G0_BOOT_OUT,R46 10k to U20 GPIO0` |
| 接口 | ESP32-S3 原生 USB | `d_minus=USB_N-22R-FT1-G19_DM/U20 USB_D-`；`d_plus=USB_P-22R-FT1-G20_DP/U20 USB_D+`；`filter=FT1 SDMM0806H-2-900T` |
| 接口 | IR 与扬声器子板 | `receiver=U1 VSOP3838,5V_VBUS,LED_RX`；`transmitter=U3 IR928-6C/F1,R2 10R,Q1,LED_TX via R3 22R`；`speaker=U4 pin2 SPK_P,pin1 SPK_N` |
| GPIO 与控制信号 | PWR_BTN 与状态 LED | `button=S1 PWR_BTN,R17 10k,C27 10nF`；`status_led=3V3_L0-R25 1k-LED1-Q3 2N7002T`；`led_control=PY_STATUS_LED` |
| 核心器件 | M5PM1/PY32 PMIC 身份与地址 | `source_name=M5PM1`；`source_address=0x6E`；`function_page=PY32L020F15U6`；`schematic_value=PY32_PMIC` |
| 存储 | ESP32-S3-PICO N8R8 容量 | `source_document=ESP32-S3-PICO-1-N8R8`；`flash=8MB`；`psram=8MB`；`schematic_value=ESP32-S3-PICO` |
| 总线地址 | BMI270 I2C 地址 | `source_address=0x68`；`device=BMI270`；`schematic_bus=G48_SCL,G47_SDA` |
| 总线地址 | ES8311 I2C 地址 | `source_address=0x18`；`device=ES8311`；`schematic_bus=AUDIO_I2C_SCL,AUDIO_I2C_SDA` |
| 核心器件 | LCD 型号与分辨率 | `source_controller=ST7789P3`；`source_resolution=135x240`；`schematic_interface=AXE512127D LCD_BTB` |
| 电源 | 250mAh 电池 | `source_capacity_mah=250`；`schematic_connector=J4 Battery 2-pin`；`battery_net=VBAT_L0` |
| 音频 | 扬声器负载规格 | `source_document=8ohm@1W 2011 speaker`；`amplifier=AW8737A`；`connector=IR daughterboard U4 SPK_P/SPK_N` |
| 电源 | 电池功耗与 Grove 带载指标 | `source_power=off 14.02uA,L1 52.47uA,L2 102.40uA,L3A 36.69mA,full 519.02mA at 4.2V`；`source_grove=4.88V@0.38A max`；`drawing_boost=SY7088 max 0.6A`；`test_conditions=not specified` |

## 待确认事项

- `component.pmic-identity-address`：源文档称 M5PM1 且给出 I2C 地址 0x6E，功能页标 PMIC 特征为 PY32L020F15U6，详细页 U16 器件值为 PY32_PMIC；图面未标 0x6E，需确认品牌名、芯片型号和地址对应关系。（证据：图 de59ea40a3b0 / 第 1 页 / A1 Functions 表 PMIC Features 标 PY32L020F15U6; 图 7331f0025c71 / 第 1 页 / B3-D4 U16 仅标 PY32_PMIC，G48/G47 I2C 无地址注记）
- `storage.pico-variant`：源文档标注 ESP32-S3-PICO-1-N8R8、8MB Flash 和 8MB PSRAM，功能页也写 N8R8，但详细原理图 U20 只标 ESP32-S3-PICO 且没有外部存储器；实装封装容量需由 BOM 或器件标识确认。（证据：图 de59ea40a3b0 / 第 1 页 / C5-D7 I/O Map 主控标题 ESP32-S3-PICO-1-N8R8; 图 8ad2e2249601 / 第 1 页 / B2-D4 U20 仅标 ESP32-S3-PICO，无外部 Flash/PSRAM）
- `address.imu`：源文档标注 BMI270 地址 0x68，原理图显示 SCL/SDA/CSB/SDO 连接但未写 0x68，需按 SDO 电平或实物确认地址。（证据：图 8ad2e2249601 / 第 1 页 / A1 U17 BMI270 总线与地址选择脚，页面无 0x68 注记）
- `address.audio-codec`：源文档标注 ES8311 地址 0x18，原理图只显示 AUDIO_I2C_SCL/SDA 和 CE 脚，没有地址注记或地址配置说明，需由器件配置确认。（证据：图 8ad2e2249601 / 第 1 页 / B1-C2 U18 ES8311 I2C 与 CE，页面无 0x18 注记）
- `component.display`：源文档标注 ST7789P3、135x240，原理图只显示 AXE512127D LCD_BTB 连接器及 SPI/I2C/背光网络，没有面板控制器或分辨率标注。（证据：图 8ad2e2249601 / 第 1 页 / A3 LCD_BTB 仅绘连接器与网络，无 LCD 型号或分辨率）
- `power.battery-capacity`：源文档标注 250mAh，原理图只显示 J4 两针 Battery 接口、VBAT_L0、电源路径和充电器，没有电芯料号、电压平台、容量或保护参数。（证据：图 7331f0025c71 / 第 1 页 / A3 J4 Battery 与 VBAT_L0，未标容量或电芯料号）
- `audio.speaker-load`：源文档标注 8Ω@1W 2011 型腔体喇叭，主板图只输出 SPK_P/N，子板图只给出 U4 两针 SPK 接口，没有扬声器器件和额定条件。（证据：图 a3253ca2ff5a / 第 1 页 / B2 U4 仅为 SPK_P/N 两针接口，无扬声器负载）
- `power.performance-specs`：源文档给出关机/L1/L2/L3A/满载电流和 Grove 最大 4.88V@0.38A；原理图给出 L0-L3B 电源架构、SY7088 最大 0.6A 和多级负载开关，但没有测试固件、输入电压、温度、音量、射频或持续时间边界，无法从图面复核整机指标。（证据：图 de59ea40a3b0 / 第 1 页 / A1-C4 L0-L3B 功能与 Power Network 架构; 图 7331f0025c71 / 第 1 页 / B2-C2 GROVE SY7088 max 0.6A 与 EXT_5V 路径）
- `review.pmic-identity-address`：M5PM1、PY32L020F15U6 与原理图 PY32_PMIC 是否指同一器件，0x6E 地址如何确认？；原因：源文档、功能页和详细页使用不同名称，图面未标地址。
- `review.pico-variant`：K150 实装是否确认为 ESP32-S3-PICO-1-N8R8，Flash 和 PSRAM 是否各为 8MB？；原因：详细图未显示 N8R8 后缀或外部存储器。
- `review.imu-address`：BMI270 的 SDO 电平是否使 StickS3 地址固定为 0x68？；原因：源文档给出 0x68，原理图未直接标地址。
- `review.audio-codec-address`：StickS3 的 ES8311 I2C 地址是否固定为 0x18？；原因：源文档给出 0x18，原理图没有地址注记。
- `review.display`：LCD_BTB 所接面板是否确认为 ST7789P3、135x240，具体模组料号是什么？；原因：图面只绘连接器和信号。
- `review.battery-capacity`：StickS3 的 250mAh 电芯料号、电压平台和保护参数是什么？；原因：图面未标电芯信息。
- `review.speaker-load`：8Ω@1W 2011 扬声器的具体料号和 AW8737A 额定条件是什么？；原因：原理图只给出 SPK_P/N 连接器。
- `review.performance-specs`：各电源模式功耗与 Grove 4.88V@0.38A 指标的完整测试条件是什么？；原因：图面提供架构和器件上限，但没有整机测试边界。

## 原理图来源

| 资源 | 页码 | SHA-256 | 原始地址 |
| --- | --- | --- | --- |
| 1 | 1 | `de59ea40a3b0bfa73b0083ec53597e7e71347d9be71e6e4848c3032c35850630` | `https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1207/K150_Stick_S3_PRJ_V0.6_20251111_2025_11_17_16_10_24_page_02.png` |
| 2 | 1 | `7331f0025c716c03ef50cbcee8eb7d2e57c3babcfa096297e3b54115b7e737d3` | `https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1207/K150_Stick_S3_PRJ_V0.6_20251111_2025_11_17_16_10_24_page_03.png` |
| 3 | 1 | `8ad2e2249601d467a7b1e17683d409182d98b93c74173388e5013ff1583482aa` | `https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1207/K150_Stick_S3_PRJ_V0.6_20251111_2025_11_17_16_10_24_page_04.png` |
| 4 | 1 | `a3253ca2ff5abc4087ca15b9ddbc959051760022144557feee9eaf6f3df1058f` | `https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1207/K150_Stick_S3_PRJ_V0.6_20251111_2025_11_17_16_10_24_page_05.png` |

---

源文档：`zh_CN/core/StickS3.md`

源文档 SHA-256：`5fc0ee1fa1793237a25fc7d8f6ffa8829620c60c446e09e18c1681931633aeea`

*该文档由专用原理图子智能体基于原理图证据自动生成；无法确认的内容集中列在“待确认事项”章节。*
