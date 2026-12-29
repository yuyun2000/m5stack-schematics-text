# Unit 4EncoderMotor Driver

<span class="product-sku">SKU:U233</span>

<PictureViewer>
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_01.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_02.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_03.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_04.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_05.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_06.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_07.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_08.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_09.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_10.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_11.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_12.jpg">
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233-weight.jpg">
</PictureViewer>

## 描述

**Unit 4EncoderMotor Driver** 是一款 **4 通道**编码器直流电机驱动单元，内置 **STM32F030C8T6** 核心主控，采用 I2C 通信接口，提供 **4 路** DC 5V 直流电机驱动输出及对应的 A/B 相编码器输入接口，适用于带编码器的 6 线直流减速电机及 TT 减速电机。驱动单元支持 PWM 调速、正反转控制、速度环及位置环闭环控制，并集成 INA199A 电流检测电路与电机工作电压检测电路，可实时监测电机工作电流与电压。

板载两组 HY2.0-4P Grove 接口，硬件上共用同一 I2C 总线，便于扩展连接其他 I2C 设备；同时支持通过软件配置 I2C 地址，可在同一总线上连接多个驱动单元，扩展电机驱动通道。本单元支持外部 DC 6 ~ 12V 输入，经板载 DC-DC 降压后可提供最高 DC 5V@8A 的总输出能力，在为电机供电的同时，也可通过 Grove 接口为主控设备供电。配备可编程 RGB LED 指示灯，用于显示设备运行状态，适用于多关节机器人、轮式底盘及机械臂等应用场景。

## 产品特性

- STM32F030C8T6 主控
- 4 路编码电机驱动
  - 适配 6 线编码器减速电机 / TT 减速电机（M+ / M- / GND / 5V / EN_B / EN_A）
  - 支持 3 ~ 15 PPR 编码器
- 电机控制
  - PWM 调速
  - 正反转 / 停止
  - A/B 相计数
  - 速度环 / 位置环闭环
  - 软启动 / 软停止
  - 休眠
- I2C 通信接口
  - 默认地址 0x24，支持软件配置（0x08 ~ 0x77）
  - 2x HY2.0-4P 支持传感器 / 电机驱动通道扩展
- 灵活供电
  - 2x 外部供电接口：DC 6 ~ 12V 输入
  - Grove 接口供电：DC 5V 输入
  - 内置 DC-DC 降压电路，用于电机供电与 Grove 接口输出，最大负载可达 DC 5V@8A
- 电机通道输出能力
  - 外部供电：单路电机通道最大输出能力 DC 5V@1.2A
  - Grove 接口供电：四路电机总负载 ≤ DC 5V@1A
- 电源监测
  - INA199A 电机电流检测
  - 电机 DC 5V 工作电压检测
- 可编程 RGB 指示灯

## 包装内容

- 1 x Unit 4EncoderMotor Driver
- 1 x HY2.0-4P Grove 连接线 (20cm)
- 2 x PH2.0-2P 端子线（100mm）
- 4 x PH2.0-6P 端子线（100mm）

## 应用场景

- 多路机器人关节驱动
- 轮式底盘 / 四驱小车
- 机械臂、传送带
- 多电机同步控制
- STEAM 教育与电机控制教学

## 规格参数

| 规格             | 参数                                                                                    |
| ---------------- | --------------------------------------------------------------------------------------- |
| MCU              | STM32F030C8T6                                                                           |
| 通信接口         | I2C 通信 @ 0x24，支持软件配置（0x08 ~ 0x77）                                            |
| 电机驱动         | 4 通道 DRV8837DSGR，H 桥电机驱动芯片                                                    |
| 电机通道输出能力 | 单通道最大负载：DC 5V@1.2A（外部输入供电 DC 6 ~ 12V）                                   |
| 电机工作模式     | PWM 调速、正反转、软启动 / 软停止、速度环、位置环、休眠                                 |
| 编码器           | 4 通道 AB 编码器输入，支持 3 ~ 15 PPR                                                   |
| 编码器电机接口   | 4x PH2.0-6P，适配 6 线编码器减速电机 / TT 减速电机 （M+ / M- / GND / 5V / EN_B / EN_A） |
| 供电方式         | 2x PH2.0-2P 外部 DC 供电接口：DC 6 ~ 12V <br> HY2.0-4P Grove 供电接口：DC 5V            |
| 电流检测         | INA199A                                                                                 |
| RGB LED          | 1x WS2812C-2020                                                                         |
| 产品尺寸         | 56.5 x 24.0 x 12.8mm                                                                    |
| 产品重量         | 10.0g                                                                                   |
| 包装尺寸         | 138.0 x 93.0 x 21.0mm                                                                   |
| 毛重             | 25.5g                                                                                   |

## 原理图

- [Unit 4EncoderMotor Driver 原理图 PDF](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/4Encoder_2026_07_08_10_46_52.pdf)

<SchViewer>
<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/4Encoder_2026_07_08_10_46_52.png">
</SchViewer>

## 管脚映射

<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1280/EncoderMotor_Driver_pinmap.jpg">

### HY2.0-4P

::grove-table
| HY2.0-4P | Black | Red | Yellow | White |
| -------- | ----- | --- | ------ | ----- |
| PORT.A   | GND   | 5V  | SDA    | SCL   |
::

## 尺寸图

- [Unit 4EncoderMotor Driver 模型尺寸PDF](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/Unit_4EncoderMotor_Driver_model_size.pdf)

<img src="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/Unit_4EncoderMotor_Driver_model_size_page_01.png" width="100%">

## 结构文件

- [Unit 4EncoderMotor Driver 结构文件](https://github.com/m5stack/M5_Hardware/tree/master/Products/U233_Unit_4EncoderMotor_Driver/Structures)

<StlViewer>
  <StlItem src="https://github.com/m5stack/M5_Hardware/blob/master/Products/U233_Unit_4EncoderMotor_Driver/Structures/Unit_4EncoderMotor_Driver.stl" />
</StlViewer>

## 数据手册

- [STM32F030C8T6 数据手册](https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/datasheet/unit/Unit%208Encoder/STM32F030C8T6.pdf)
- [INA199A1DCKR 数据手册](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1300/ina199.pdf)
- [DRV8837DSGR 数据手册](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1300/drv8837.pdf)

## 软件开发

### Arduino

- [Unit 4EncoderMotor Driver Arduino 驱动库](https://github.com/m5stack/M5Unit-EncoderMotor-Driver)
- [Unit 4EncoderMotor Driver Arduino 使用文档](/zh_CN/arduino/projects/unit/unit_4encoder_motor_driver)

### UiFlow2

- [Unit 4EncoderMotor Driver UiFlow2 文档](https://uiflow-micropython.readthedocs.io/zh-cn/latest/unit/encoder4_motor_driver.html)

### ESP-IDF

- [Unit 4EncoderMotor Driver 用户案例](https://github.com/m5stack/M5Unit-EncoderMotor-Driver-UserDemo)

### 内置固件

- [Unit 4EncoderMotor Driver 内置固件](https://github.com/m5stack/M5Unit-EncoderMotor-Driver-Internal-FW)

### 通信协议

<MarkdownPreview src="/zh_CN/protocol/U233/I2C" title="查看通信协议" />

## 相关视频

<VideoGallery>
  <VideoItem title="Unit 4EncoderMotor Driver与Unit EncoderMotor Driver 产品介绍以及功能展示" url="https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1300/U232_U233_Unit_EncoderMotor_Driver_video_CN.mp4" /> <!--英文link：https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1300/U232_U233_Unit_EncoderMotor_Driver_video_EN.mp4-->
</VideoGallery>

## 产品对比

::compare-table
| 产品对比表       | [Unit 4EncoderMotor Driver](/zh_CN/unit/Unit_4EncoderMotor_Driver) ![Unit 4EncoderMotor Driver](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1301/U233_Unit_4EncoderMotor_Driver_main_pictures_02.jpg) | [Unit EncoderMotor Driver](/zh_CN/unit/Unit_EncoderMotor_Driver) ![Unit EncoderMotor Driver](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1300/U232_Unit_EncoderMotor_Driver_main_pictures_02.jpg) |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 通信接口         | I2C                                                                                                                                                                                                        | I2C                                                                                                                                                                                                    |
| 通道数量         | 4 通道编码电机驱动                                                                                                                                                                                         | 1 通道编码电机驱动                                                                                                                                                                                     |
| 电机驱动芯片     | 4x DRV8837DSGR                                                                                                                                                                                             | 1x DRV8837DSGR                                                                                                                                                                                         |
| 主控芯片         | STM32F030C8T6                                                                                                                                                                                              | STM32G031G8U6                                                                                                                                                                                          |
| 编码器电机接口   | 4x PH2.0-6P                                                                                                                                                                                                | 1x PH2.0-6P                                                                                                                                                                                            |
| 外部电源输入     | DC 6 ~ 12V（2x PH2.0-2P）                                                                                                                                                                                  | DC 6 ~ 12V（1x PH2.0-2P）                                                                                                                                                                              |
| 电机通道输出能力 | 单路 DC 5V@1.2A                                                                                                                                                                                            | DC 5V@1.2A                                                                                                                                                                                             |
| 电流检测         | INA199                                                                                                                                                                                                     | INA199                                                                                                                                                                                                 |
| Grove 接口       | 2 x HY2.0-4P                                                                                                                                                                                               | 1 x HY2.0-4P                                                                                                                                                                                           |
::
