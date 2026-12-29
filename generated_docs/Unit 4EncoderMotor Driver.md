# Unit 4EncoderMotor Driver 原理图描述

## 快速信息

| 项目 | 内容 |
| --- | --- |
| 产品 | Unit 4EncoderMotor Driver |
| SKU | U233 |
| 产品 ID | `unit-4encodermotor-driver-70a1b6632e38` |
| 源文档 | `zh_CN/unit/Unit_4EncoderMotor_Driver.md` |

## 概述

U1 STM32F030C8T6 通过 I²C 与外部主机通信，控制 U2、U3、U8、U9 四颗 DRV8837DSGR，并采集四组 A/B 编码器信号。J3/J4 的 VIN_HV 输入进入 U4 SY8368QNC 降压电路形成 VM_5V；J1/J2 提供 BUS_5V、I²C_SCL 与 I²C_SDA，U5 将 BUS_5V 转为 MCU_3V3。R25 与 U7 INA199A1DCKR 构成 VM 电流采样，另有 ADC_VM 电压采样、SWD 调试接口和 WS2812C-2020 指示灯。

## 检索关键词

`Unit 4EncoderMotor Driver`、`U233`、`STM32F030C8T6`、`DRV8837DSGR`、`SY8368QNC`、`TPAP7343D-33FS4`、`INA199A1DCKR`、`WS2812C-2020`、`I2C_SCL`、`I2C_SDA`、`MCU_3V3`、`BUS_5V`、`VIN_HV`、`VM_5V`、`VM`、`ADC_INA`、`ADC_VM`、`MCU_PWM_M1`、`MCU_PWM_M2`、`MCU_PWM_M3`、`MCU_PWM_M4`、`MCU_DIR_M1R`、`MCU_DIR_M1F`、`MCU_DIR_M2R`、`MCU_DIR_M2F`、`MCU_DIR_M3R`、`MCU_DIR_M3F`、`MCU_DIR_M4R`、`MCU_DIR_M4F`、`E1_A`、`E1_B`、`E2_A`、`E2_B`、`E3_A`、`E3_B`、`E4_A`、`E4_B`、`SWDIO`、`SWCLK`

## 主要器件

| 位号 | 型号 | 作用 | 证据 |
| --- | --- | --- | --- |
| U1 | STM32F030C8T6 | 主控制器；连接 I²C、四路 PWM/方向控制、四组编码器输入、ADC 采样、RGB 指示灯和 SWD。 | 图 831073713522 / 第 1 页 / 网格1-C至1-D，U1 器件框顶部型号标注及左右引脚网络名 |
| U2/U3/U8/U9 | DRV8837DSGR | 四个单通道电机驱动器，分别连接 M1、M2、M3、M4 的差分输出。 | 图 831073713522 / 第 1 页 / 网格3-A至3-D，U2、U3、U8、U9 型号与 IN/OUT/VM 引脚标注 |
| U4 | SY8368QNC | VIN_HV 至 VM_5V 的 Buck DCDC 降压电路控制器/转换器。 | 图 831073713522 / 第 1 页 / 网格2-A，U4 的 VIN/LX/FB 引脚及标注 Buck DCDC 的电感输出网络 |
| U5 | TPAP7343D-33FS4 | 从 BUS_5V 生成 MCU_3V3 的稳压器；器件符号标有 VIN、EN、VOUT、GND。 | 图 831073713522 / 第 1 页 / 网格1-A，U5 的 VIN/EN/VOUT 引脚及 BUS_5V、MCU_3V3 网络标注 |
| U6 | WS2812C-2020 | 单线 RGB LED，DI 连接 RGB 网络，GND 接地。 | 图 831073713522 / 第 1 页 / 网格1-C，U6 型号、DI/RGB 与 GND 引脚 |
| U7 | INA199A1DCKR | 检测 VM 与 VM_5V 之间 R25 分流电阻两端电压，输出 ADC_INA。 | 图 831073713522 / 第 1 页 / 网格1-B，U7 的 IN−/IN+/OUT/V+ 引脚与 R25、ADC_INA 网络 |
| D6 | AON2801 | 位于 BUS_5V 与 VM_5V 之间的 MOSFET 功率路径器件；控制条件不从本页推断。 | 图 831073713522 / 第 1 页 / 网格2-D，D6 标注及 BUS_5V、VM_5V 两侧网络 |
| D8 | DSS34 | 连接 BUS_5V 与 VM_5V 网络的二极管。 | 图 831073713522 / 第 1 页 / 网格2-D，D8 DSS34 符号与两端网络 |
| D13/D14 | B5819WT | 连接 ADC_VM 与 GND 的电压采样钳位网络器件。 | 图 831073713522 / 第 1 页 / 网格2-B，D13、D14 B5819WT 标注及 ADC_VM 网络 |
| R25 | 10mR, 1%, 0805 | 串接在 VM_5V 与 VM 之间的电流采样分流电阻。 | 图 831073713522 / 第 1 页 / 网格1-B，R25 标注 10mR/1%/0805 及 VM、VM_5V 网络 |
| J1/J2 | HY2.0-4P Grove | 并接的外部主机接口，提供 I2C_SCL、I2C_SDA、BUS_5V 与 GND。 | 图 831073713522 / 第 1 页 / 网格1-A，J1/J2 Grove 4P 针脚及 I2C_SCL/I2C_SDA/BUS_5V/GND 网络 |
| J3/J4 | PH2.0-2P | 并接的 VIN_HV 与 GND 电源输入连接器。 | 图 831073713522 / 第 1 页 / 网格4-A，J3/J4 PH2.0-2P 的 1/2 脚及 VIN_HV/GND 网络 |
| J5/J6/J7/J8 | PH2.0-6P | 四路电机及编码器连接器，分别引出 M1–M4 的正负输出、编码器 A/B、BUS_5V 和 GND。 | 图 831073713522 / 第 1 页 / 网格4-B至4-D，J5-J8 六针网络标注 |
| SWD1 | SWD_5P | 五针调试连接器，引出 MCU_3V3、MCU_SWCLK、MCU_SWDIO、NRST 与 GND。 | 图 831073713522 / 第 1 页 / 网格2-D，SWD1 五针网络标注 |

## 系统结构

### 四通道电机控制架构

U1 STM32F030C8T6 连接四个 DRV8837DSGR（U2、U3、U8、U9），各驱动器分别连接 M1 至 M4 输出；MCU 同时连接四组编码器 A/B 网络。

- 参数与网络：`mcu=U1 STM32F030C8T6`；`driver_mapping=U2=M1; U3=M2; U8=M3; U9=M4`；`motor_channels=4`；`encoder_channels=4`
- 证据：图 831073713522 / 第 1 页 / 网格1-C至1-D 的 U1 与网格3-A至3-D 的四个驱动器、J5-J8 网络

## 核心器件

### U1

U233 的 U1 标注为 STM32F030C8T6，与产品页及 Unit-4EncoderMotor-Driver 的 APP、IAP 工程一致。

- 参数与网络：`reference=U1`；`part_number=STM32F030C8T6`
- 证据：图 831073713522 / 第 1 页 / 网格1-C，U1 器件框顶端型号文字

### U2/U3/U8/U9

U2、U3、U8、U9 均标注 DRV8837DSGR，输出分别连接 M1+/M1−、M2+/M2−、M3+/M3−、M4+/M4−。

- 参数与网络：`U2=M1`；`U3=M2`；`U8=M3`；`U9=M4`；`part_number=DRV8837DSGR`
- 证据：图 831073713522 / 第 1 页 / 网格3-A至3-D，四个 DRV8837DSGR 的 OUT1/OUT2 网络

### U6

U6 WS2812C-2020 的 DI 接 RGB 网络，该网络连接 U1 PB2（20 脚）。

- 参数与网络：`data_net=RGB`；`mcu_pin=PB2 pin 20`
- 证据：图 831073713522 / 第 1 页 / 网格1-C，U6 DI/RGB 与 U1 PB2/RGB

## 电源

### J3/J4

J3、J4 的 2 脚连接 VIN_HV，1 脚连接 GND；两接口并接到同一输入网络。

- 参数与网络：`connector=PH2.0-2P`；`positive_net=VIN_HV`；`return_net=GND`
- 证据：图 831073713522 / 第 1 页 / 网格4-A，J3/J4 针脚号与 VIN_HV/GND

### U4

U4 SY8368QNC 所在 Buck DCDC 电路以 VIN_HV 为输入，电感输出网络标注为 VM_5V。

- 参数与网络：`reference=U4`；`part_number=SY8368QNC`；`input=VIN_HV`；`output=VM_5V`；`inductor=L1 0530/22uH`
- 证据：图 831073713522 / 第 1 页 / 网格2-A，U4 VIN/LX/FB、L1 与 VM_5V 网络

### U5

U5 的输入连接 BUS_5V，输出连接 MCU_3V3，器件符号标明 VIN、EN、VOUT 与 GND。

- 参数与网络：`reference=U5`；`part_number=TPAP7343D-33FS4`；`input=BUS_5V`；`output=MCU_3V3`
- 证据：图 831073713522 / 第 1 页 / 网格1-A，U5 引脚及输入/输出网络

### R25/U7

R25 标注 10mR、1%、0805，串接 VM_5V 与 VM；U7 INA199A1DCKR 的 IN−/IN+ 跨接该电阻两端，OUT 网络标注 ADC_INA。

- 参数与网络：`shunt=R25 10mR 1% 0805`；`amplifier=U7 INA199A1DCKR`；`output=ADC_INA`；`polarity=not interpreted`
- 证据：图 831073713522 / 第 1 页 / 网格1-B，R25、U7 IN−/IN+/OUT 和 ADC_INA 网络

## 接口

### DRV8837DSGR 逻辑控制

四个驱动器的 VCC 接 MCU_3V3，nSLEEP 网络由 MCU_3V3 上拉；IN1/IN2 连接相应的 PWM 与方向控制网络。

- 参数与网络：`logic_supply=MCU_3V3`；`sleep_net=nSLEEP`；`channels=4`
- 证据：图 831073713522 / 第 1 页 / 网格3-A至3-D，各驱动器 VCC、nSLEEP、R14/R34/R35/R36 与 IN1/IN2

### J1/J2

J1 与 J2 为并接的 Grove 4P 接口，针脚网络为 I2C_SCL、I2C_SDA、BUS_5V 和 GND；R2/R3 各标注 4.7K 并将 I²C 信号上拉到 MCU_3V3。

- 参数与网络：`connectors=J1,J2`；`signals=I2C_SCL,I2C_SDA,BUS_5V,GND`；`pullups=R2/R3 4.7K to MCU_3V3`
- 证据：图 831073713522 / 第 1 页 / 网格1-A，J1/J2 Grove 针脚和 R2/R3 上拉网络

### J5-J8

J5-J8 各为六针接口；每路引出对应编码器 E1-E4 的 A/B、BUS_5V、GND 和电机 M1-M4 的正负输出。

- 参数与网络：`J5=E1_A,E1_B,BUS_5V,GND,M1-,M1+`；`J6=E2_A,E2_B,BUS_5V,GND,M2-,M2+`；`J7=E3_A,E3_B,BUS_5V,GND,M3-,M3+`；`J8=E4_A,E4_B,BUS_5V,GND,M4-,M4+`
- 证据：图 831073713522 / 第 1 页 / 网格4-B至4-D，J5/J6/J7/J8 六针编号与网络名

## 总线

### U1 I²C

I2C_SCL 与 I2C_SDA 分别连接 U1 的 PB10（21 脚）和 PB11（22 脚）。

- 参数与网络：`SCL=U1 PB10 pin 21`；`SDA=U1 PB11 pin 22`
- 证据：图 831073713522 / 第 1 页 / 网格1-C，U1 右侧 PB10/I2C_SCL 与 PB11/I2C_SDA

### E1-E4 编码器信号

E1_A/B 至 E4_A/B 分别经 R15/R16、R19/R20、R21/R22、R23/R24（均标注 1K）连接 MCU_ENC_M1A/B 至 MCU_ENC_M4A/B。

- 参数与网络：`series_resistors=R15-R24 populated values shown for R15,R16,R19-R24: 1K`；`signals=8 encoder A/B nets`
- 证据：图 831073713522 / 第 1 页 / 网格2-B，E1_A/B 至 E4_A/B 与 R15/R16、R19-R24 及 MCU_ENC_* 网络

## 总线地址

### I²C 地址

本页原理图未标注固定 I²C 地址或硬件地址选择引脚；地址值不能仅由此图确认。U233 产品页与 APP 固件（M5Unit-EncoderMotor-Driver-Internal-FW 57ce3a8，Unit-4EncoderMotor-Driver/code/APP/Core/Inc/main.h）给出的默认地址为 0x24，可配置范围为 0x08 至 0x77。

- 参数与网络：`interface=I2C_SCL/I2C_SDA`；`hardware_address_straps=not shown`
- 证据：图 831073713522 / 第 1 页 / 网格1-A、1-C 的 I²C 连接及 U1；图中未见地址选择器件

## GPIO 与控制信号

### 电机控制网络

U1 引出 MCU_PWM_M1 至 MCU_PWM_M4，以及各通道 MCU_DIR_M1R/M1F 至 MCU_DIR_M4R/M4F 网络；这些网络连接对应驱动器输入级。

- 参数与网络：`pwm=MCU_PWM_M1,M2,M3,M4`；`direction=MCU_DIR_M1R,M1F,M2R,M2F,M3R,M3F,M4R,M4F`；`driver_mapping=M1=U2; M2=U3; M3=U8; M4=U9`
- 证据：图 831073713522 / 第 1 页 / 网格1-C 的 U1 引脚标签与网格3-A至3-D 驱动器输入网络

### U1 外设引脚映射

原理图标注 PA8/PA9/PA10/PA11 分别连接 MCU_PWM_M2/M1/M4/M3；PB10/PB11 连接 I2C_SCL/SDA；PB0/PB1/PB2 连接 ADC_VM/ADC_INA/RGB。

- 参数与网络：`pwm=PA8=M2; PA9=M1; PA10=M4; PA11=M3`；`i2c=PB10=SCL; PB11=SDA`；`sense_led=PB0=ADC_VM; PB1=ADC_INA; PB2=RGB`
- 证据：图 831073713522 / 第 1 页 / 网格1-C，U1 PA8-PA11、PB0-PB2、PB10/PB11 网络标签

## 复位

### U1 NRST

U1 的 NRST 网络经 R28（10K）连接 MCU_3V3，并连接一个到 GND 的电容。

- 参数与网络：`pin=U1 NRST pin 7`；`pullup=R28 10K to MCU_3V3`；`capacitor=NRST to GND`
- 证据：图 831073713522 / 第 1 页 / 网格1-D，U1 NRST、R28 10K 与接地电容

## 调试与烧录

### SWD1

SWD1 引出 MCU_SWCLK、MCU_SWDIO、NRST、MCU_3V3 和 GND。

- 参数与网络：`pins=1 MCU_3V3; 2 MCU_SWCLK; 3 MCU_SWDIO; 4 NRST; 5 GND`
- 证据：图 831073713522 / 第 1 页 / 网格2-D，SWD1 针脚号与网络名

## 模拟电路

### ADC_VM

VM 经电阻分压网络形成 ADC_VM，并连接到 U1 的 PB0；D13、D14 标注 B5819WT，接在 ADC_VM 与 GND 相关网络中。

- 参数与网络：`mcu_pin=U1 PB0`；`net=ADC_VM`；`diodes=D13,D14 B5819WT`
- 证据：图 831073713522 / 第 1 页 / 网格1-B 的 VM 分压/D13/D14 与网格1-C 的 U1 PB0 ADC_VM

## 参数与信号索引

| 分类 | 对象 | 参数 |
| --- | --- | --- |
| 系统结构 | 四通道电机控制架构 | `mcu=U1 STM32F030C8T6`；`driver_mapping=U2=M1; U3=M2; U8=M3; U9=M4`；`motor_channels=4`；`encoder_channels=4` |
| 核心器件 | U1 | `reference=U1`；`part_number=STM32F030C8T6` |
| 核心器件 | U2/U3/U8/U9 | `U2=M1`；`U3=M2`；`U8=M3`；`U9=M4`；`part_number=DRV8837DSGR` |
| 接口 | DRV8837DSGR 逻辑控制 | `logic_supply=MCU_3V3`；`sleep_net=nSLEEP`；`channels=4` |
| 电源 | J3/J4 | `connector=PH2.0-2P`；`positive_net=VIN_HV`；`return_net=GND` |
| 电源 | U4 | `reference=U4`；`part_number=SY8368QNC`；`input=VIN_HV`；`output=VM_5V`；`inductor=L1 0530/22uH` |
| 电源 | U5 | `reference=U5`；`part_number=TPAP7343D-33FS4`；`input=BUS_5V`；`output=MCU_3V3` |
| 电源 | BUS_5V 与 VM_5V | `from=BUS_5V`；`to=VM_5V`；`devices=D8 DSS34; D6 AON2801` |
| 电源 | R25/U7 | `shunt=R25 10mR 1% 0805`；`amplifier=U7 INA199A1DCKR`；`output=ADC_INA`；`polarity=not interpreted` |
| 模拟电路 | ADC_VM | `mcu_pin=U1 PB0`；`net=ADC_VM`；`diodes=D13,D14 B5819WT` |
| 接口 | J1/J2 | `connectors=J1,J2`；`signals=I2C_SCL,I2C_SDA,BUS_5V,GND`；`pullups=R2/R3 4.7K to MCU_3V3` |
| 总线 | U1 I²C | `SCL=U1 PB10 pin 21`；`SDA=U1 PB11 pin 22` |
| 接口 | J5-J8 | `J5=E1_A,E1_B,BUS_5V,GND,M1-,M1+`；`J6=E2_A,E2_B,BUS_5V,GND,M2-,M2+`；`J7=E3_A,E3_B,BUS_5V,GND,M3-,M3+`；`J8=E4_A,E4_B,BUS_5V,GND,M4-,M4+` |
| 总线 | E1-E4 编码器信号 | `series_resistors=R15-R24 populated values shown for R15,R16,R19-R24: 1K`；`signals=8 encoder A/B nets` |
| GPIO 与控制信号 | 电机控制网络 | `pwm=MCU_PWM_M1,M2,M3,M4`；`direction=MCU_DIR_M1R,M1F,M2R,M2F,M3R,M3F,M4R,M4F`；`driver_mapping=M1=U2; M2=U3; M3=U8; M4=U9` |
| GPIO 与控制信号 | U1 外设引脚映射 | `pwm=PA8=M2; PA9=M1; PA10=M4; PA11=M3`；`i2c=PB10=SCL; PB11=SDA`；`sense_led=PB0=ADC_VM; PB1=ADC_INA; PB2=RGB` |
| 复位 | U1 NRST | `pin=U1 NRST pin 7`；`pullup=R28 10K to MCU_3V3`；`capacitor=NRST to GND` |
| 调试与烧录 | SWD1 | `pins=1 MCU_3V3; 2 MCU_SWCLK; 3 MCU_SWDIO; 4 NRST; 5 GND` |
| 核心器件 | U6 | `data_net=RGB`；`mcu_pin=PB2 pin 20` |
| 总线地址 | I²C 地址 | `interface=I2C_SCL/I2C_SDA`；`hardware_address_straps=not shown` |

## 待确认事项

- `power.bus5v-additional-path`：原理图显示 D8 DSS34 与 D6 AON2801 位于 BUS_5V 和 VM_5V 之间的附加电源路径；该路径的切换条件需结合控制网络进一步确认。（证据：图 831073713522 / 第 1 页 / 网格2-D，D8/D6 与 BUS_5V、VM_5V 网络连接）
- `review.power-path-control`：请根据完整电源控制逻辑确认 D6 AON2801 的栅极控制条件，以及 BUS_5V 向 VM_5V 供电的切换条件。；原因：单页连接关系显示 D6、D8 位于两条 5V 网络之间，但无法从当前标注确定全部功率切换语义。
- `review.motor-rating-conditions`：请以 U233 的电气规格、驱动器数据手册和热设计确认输入范围、四路输出电流及 5V 总功率的测试条件。；原因：原理图未标注输入电压范围和负载额定值；产品页同时列出 6–12V 输入、单路 1.2A 以及 5V 总输出 8A，需核对这些规格之间的适用条件。

## 原理图来源

| 资源 | 页码 | SHA-256 | 原始地址 |
| --- | --- | --- | --- |
| 1 | 1 | `8310737135220525d4eeb9114fc7cdc2afe0a08bfa38001f0a33bc961eda1095` | `https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/4Encoder_2026_07_08_10_46_52.png` |

---

源文档：`zh_CN/unit/Unit_4EncoderMotor_Driver.md`

源文档 SHA-256：`ec0e32042afa224d2b1b47d3ca681b65a4a9bc19aac21dfc907043697c837fab`

*该文档由专用原理图子智能体基于原理图证据自动生成；无法确认的内容集中列在“待确认事项”章节。*
