# 无刷电机驱动 · 第三代 / BLDC Motor Driver — Gen 3

> 基于 **AT32M412 + DRV8300** 的三相无刷电机驱动板，**12–27 V 宽压输入**，支持 CAN、SPI 磁编码器、USB 串口与 SWD 调试。
>
> A 3-phase BLDC motor driver board based on **AT32M412 + DRV8300**, with **12–27 V wide input**, CAN, SPI magnetic encoder, USB serial and SWD debug.

![3D View 1](images/3d-view-1.png)
![3D View 2](images/3d-view-2.png)

---

## 相关仓库 / Related Repositories

| 仓库 / Repository | 内容 / Content |
|---|---|
| **本仓库 / This repo** | 硬件：原理图、PCB、3D 模型 / Hardware: schematic, PCB, 3D model |
| [**bldc-driver-gen3-fw**](https://github.com/licnsug/bldc-driver-gen3-fw) | **固件**：AT32M412KBT7 驱动程序（开发中）/ **Firmware**: AT32M412 driver code (WIP) |

---

## 简介 / Overview

本工程是第三代无刷电机驱动硬件，采用圆形小板设计，适合直接安装在 **PM/GB4310 电机**尾部。主控为雅特力 **AT32M412KBT7**（Cortex-M4F，180 MHz），栅极驱动使用 TI **DRV8300**，功率级为 6 颗 **WSD70N06GDN33**（60 V N 沟道 MOSFET），配合双 20 mΩ 采样电阻实现两相电流检测。

输入电压范围 **12–24 V**，板上集成 5 V / 3.3 V / 24-5 V 三级电源，可直接由电池组供电。

This is the third-generation BLDC motor driver hardware. The circular PCB can be mounted directly on the back of a PM/GB4310 motor. The MCU is an Artery **AT32M412KBT7** (Cortex-M4F, 180 MHz), the gate driver is TI **DRV8300**, and the power stage uses six **WSD70N06GDN33** 60 V N-channel MOSFETs with two 20 mΩ shunts for two-phase current sensing.

Input voltage range is **12–27 V**, with on-board 5 V / 3.3 V / 15 V rails, so it can run directly from a battery pack.

**网表规模 / Netlist:** 99 components, 81 nets.

---

## 硬件规格 / Specifications

| 项目 / Item | 型号 / Part | 立创编号 / LCSC | 说明 / Note |
|---|---|---|---|
| **主控 / MCU** | AT32M412KBT7 | C47090438 | Cortex-M4F @180 MHz, LQFP-32 |
| **栅极驱动 / Gate driver** | DRV8300DPWR-JSM | C41421800 | 3-phase, TSSOP-20，内置自举二极管 |
| **功率 MOSFET** | WSD70N06GDN33 × 6 | C52034112 | 60 V N-channel，上桥 Q1/Q2/Q4，下桥 Q6/Q7/Q12 |
| **输入电压 / Input** | — | — | **12–24 V DC**（XT30PW 2+2 连接器，同时走 CAN） |
| **降压 / Buck** | TPS54360BDDAR | C524806 | 12–27 V → 5 V，60 V 耐压同步降压 |
| **3.3 V LDO** | TLV70233DBVR | C26833 | 5 V → 3.3 V，300 mA 低静态电流 |
| **栅极供电 / Gate supply** | MD7680AF0PA1 | C42377930 | 15 V LDO → GVDD |
| **电流采样 / Current sense** | RSA240AXQ × 2 | C54300727 | 配 20 mΩ 分流电阻（R2/R3 = JER1206F1R020） |
| **PWM** | — | — | TMR1 CH1~CH3 + CH1C-CH3C 硬件互补，带死区 |
| **编码器 / Encoder** | MT6826SGT-STD-R | C27636731 | AMR 磁编码器，TSSOP-16，SPI 接口（CS/SCLK/MISO/MOSI） |
| **CAN 收发器** | SIT1051ATK/3 | C5382552 | CAN 2.0B，带 120 Ω 终端电阻 |
| **USB 转串口** | CH340E | C99652 | USB-C（161N-4BVS11, C5440752）→ UART |
| **调试 / Debug** | CN2（4 pin） | — | 3.3 V / GND / SWDCLK / SWDIO |
| **保护 / Protection** | PTVS33VS1UR / SMF6.0A / AOD409 | — | TVS + 过压保护 + 反接保护 MOSFET |

---

## 功能框图 / Block Diagram

```
XT30PW(2+2) ──┬── 反接保护(Q8) ── VBAT0 ──┬── 三相 MOSFET 桥 ── U / V / W
 12–27V + CAN │                            │   (6× WSD70N06GDN33)
              ├── TVS + 过压保护            └── 自举电容 C7/C8/C9
              │
              ├── TPS54360 (12–27V→5V) ─┬── TLV70233 (5V→3.3V) ── MCU / 编码器
              │                          ├── CAN 收发器 SIT1051
              │                          └── CH340E ←── USB-C
              │
              └── MD7680 (15V) ── GVDD (栅极驱动供电)
```

---

## 接口说明 / Connectors

| 接口 / Connector | 型号 / Part | 引脚 / Pins | 说明 / Description |
|---|---|---|---|
| 电源 + CAN | XT30PW(2+2)-M.G.B (U12) | VBAT, BAT_NEG, CAN_L, CAN_H | 12–27 V 输入 + CAN 总线 |
| USB | 161N-4BVS11 (U10) | VBUS, GND, D+, D-, CC1/CC2 | 5 V 供电 + 串口（CH340E） |
| 烧录 | CN2（4 pin） | 3.3V, GND, SWDCLK, SWDIO | SWD 下载调试 |
| 编码器 | MT6826SGT-STD-R (U6) | 3.3V, GND, CS, SCLK, MISO, MOSI | SPI 磁编码器（AMR） |
| 三相输出 | 焊盘 / Pads | U, V, W | 接电机三相 |

---

## 目录结构 / Repository Structure

```
.
├── hardware/
│   └── 无刷电机驱动.epro2      # 嘉立创EDA专业版工程（原理图 + PCB）
├── images/
│   ├── 3d-view-1.png
│   ├── 3d-view-2.png
│   ├── pcb-top-routing.png
│   └── stackup.png
├── docs/
│   ├── netlist.md              # 网表（99 器件 / 81 网络）
│   └── simulation/             # 保护电路 Multisim 仿真图表（5 张）
├── README.md
└── LICENSE
```

---

## 打开工程 / Opening the Project

1. 安装 **嘉立创EDA专业版**（EasyEDA Pro），版本 ≥ 3.2.149
   Install **EasyEDA Pro**, version ≥ 3.2.149
2. 直接双击 `hardware/无刷电机驱动.epro2`，或在 EDA 中选择「打开工程」
   Double-click `hardware/无刷电机驱动.epro2`, or use "Open Project" in the EDA
3. 工程包含原理图、PCB 与 3D 模型
   The project contains schematic, PCB and 3D models

> 注意：`.epro2` 为压缩包格式，直接解压可看到内部 JSON/WebP 数据，但建议用 EDA 打开。
> Note: `.epro2` is a ZIP archive; open it with EasyEDA Pro rather than extracting it.

---

## 设计要点 / Design Notes

- **栅极驱动接线**：BSTx 与 SHx 之间接自举电容（C7/C8/C9 = 100 nF），GVDD 接 10 µF（C6）；六路栅极均串 22 Ω 电阻
  Bootstrap capacitors (100 nF) between BSTx and SHx, 10 µF on GVDD, 22 Ω gate resistors on all six gates.
- **互补 PWM**：INH1~3 接 TMR1_CH1~CH3，INL1~3 接 TMR1_CH1C~CH3C，硬件死区
  Complementary PWM: INH1–3 from TMR1_CH1–CH3, INL1–3 from TMR1_CH1C–CH3C.
- **双电阻采样**：U、V 相下桥源极各串 20 mΩ，经 RSA240AXQ 放大后送 ADC
  Two-shunt sensing on the low-side sources of phases U and V.
- **反接保护**：N-MOSFET 置于电池负极回路，栅极由分压 + 稳压管驱动
  Reverse-polarity protection with an N-MOSFET in the battery return path.
- **宽压输入**：TPS54360 支持 60 V 耐压，输入 12–27 V 均能稳定输出 5 V
  Wide input range: TPS54360 rated to 60 V, stable 5 V output from 12–27 V.

---

## 硬件更新记录 / Hardware Revision Notes

### 2026-12-31：PCB 添加泪滴

- **更新内容**：在 PCB 的焊盘与走线连接处添加**泪滴**（Teardrop），加强焊盘与走线的连接，减小钻孔偏位、蚀刻误差导致断线的风险，提升焊接和长期使用可靠性。
- **范围**：仅 PCB 版图修改（原理图、器件、网表未变），工程文件 `hardware/无刷电机驱动.epro2` 已更新。

### 2026-12-27：磁编码器更换为 MT6826SGT-STD-R

- **更换内容**：磁编码器由 **KTH7823-X-N-QN16**（U16，霍尔效应，QFN-16，LCSC C20623409）更换为 **MT6826SGT-STD-R**（U6，AMR 各向异性磁阻，TSSOP-16，LCSC C27636731）。原理图与 PCB 已同步修改：U6 使用 SPI 接口（CS/SCLK/MISO/MOSI），原 MGH/MGL 两路不再使用；编码器电源补充了去耦电容 C19（2.2 µF）与保护器件 U8（PTVS6V0S1UR）。更新后的工程文件、网表与 3D/PCB 渲染图均已同步到本仓库。
- **为什么要换**：KTH7823-X-N-QN16 焊接完成后，硬件实测一直报“磁场过弱”。检查后确认是两款磁编码器的工作原理与磁路要求不同：
  - **KTH7823-X-N-QN16（霍尔效应型）**：感应**垂直于芯片表面**的磁场分量，输出信号与磁场强度成正比，必须工作在 **30–150 mT 的线性区间**；当芯片表面垂直磁场低于约 30 mT 时，内部采样电路无法正常工作，会直接触发“磁场过弱”报警。
  - **MT6826SGT-STD-R（AMR 各向异性磁阻型）**：感应**平行于芯片表面**的磁场方向，器件工作在**磁饱和区**（饱和阈值约 30 mT / 300 高斯）；只要磁场达到饱和阈值，芯片只对磁场角度变化响应，输出与磁场强度大小无关，也没有“磁场强度过低”的检测和报警机制，因此不会出现该报错，对磁铁加工误差和安装气隙也更宽容。
  - 本工程原 PCB 的磁铁选型、充磁方向与安装气隙是按 AMR 编码器（MT6826S）的工作条件设计的，不满足 KTH7823 对垂直磁场强度的要求，所以换用 MT6826S 后工作正常。
- **选型提醒**：不同磁编码器的传感原理（霍尔 / AMR / GMR / TMR）、磁场敏感方向、工作区间（线性区 / 饱和区）和输出接口都不同；更换型号前务必核对数据手册，并确认磁铁的充磁方向、安装距离和气隙匹配，不要只看封装或价格，避免踩坑。

更新后的 PCB 顶层布线与四层板叠层（顶层 / GND / PWR / 底层）：

![PCB 顶层布线](images/pcb-top-routing.png)
![叠层结构](images/stackup.png)

---

## 保护电路仿真 / Protection Circuit Simulation
使用 **Multisim** 对本工程输入保护级（PTC 保险丝 + TVS + 反接 MOSFET + 过压关断）进行仿真，结果如下。

The input protection stage (PTC fuse + TVS + reverse-polarity MOSFET + over-voltage cutoff) was simulated in **Multisim**.

| 仿真项 | 条件 | 关键结果 |
|---|---|---|
| **防反接** | 输入 −30 V ~ +30 V 扫描 | 正向压降仅 0.03 V；反向电流骤增（约 82 A），由 PTC 跳闸切断 |
| **上电浪涌** | 24 V 阶跃，47 µF 输出电容 | 峰值 **66.7 A**，约 40 µs 回落至 1 A |
| **过压保护** | 10 V ~ 45 V 扫描 | **约 28 V 时 Q5 关断**；D3 将基准钳在 27 V；36 V 起 TVS 吸收 |
| **浪涌抑制** | 8/20 µs、100 V | 钳位后节点电压约 35~40 V（峰值 60~80 V） |
| **过流 / 短路** | 负载突加 20 A | 短路电流约 21 A，靠 PTC 的 I²t 累积跳闸 |

![防反接](docs/simulation/01-reverse-polarity.png)
![上电浪涌](docs/simulation/02-inrush-current.png)
![过压保护](docs/simulation/03-overvoltage.png)
![浪涌抑制](docs/simulation/04-surge.png)
![过流保护](docs/simulation/05-overcurrent.png)

> 仿真基于 EDA 导出的网表，器件模型为通用功率模型；结果用于趋势判断，**不等同于实物测试**。
> Simulations use generic power-device models derived from the exported netlist; they indicate trends, not measured hardware results.


---

## 许可证 / License

本项目采用 **MIT License** 开源，详见 [LICENSE](LICENSE)。

This project is released under the **MIT License**, see [LICENSE](LICENSE).

> 硬件设计文件（原理图 / PCB）可自由用于学习、修改与二次开发；如需商用请自行评估风险。
> Hardware design files may be freely used, modified and redistributed for study and further development.

---

## 作者说 / The author said
   去年做电赛云台的时候买了两块无刷电机驱动，很贵，而且买回来用了不到一个星期就出了点问题（其实是自己操作不当弄坏的），那个时候只是觉得这东西卖这么贵还容易坏，不如自己做一块，于是有了现在的工程，标题已经写了这是第三代硬件版本，也是我个人认为比较完美第一代，但要是让专业人士来评判的话肯定还差的远，至少凑合能用。这块板子设计的时候就考虑了手工焊接的场景，如果有电烙铁和热风枪焊接就没问题，RSA240AXQ可直接在pcb上替换成INA240A1PWR，毕竟外围器件和封装都一样，mcu用国产是图便宜，如果想使用CAN FD功能的话把芯片换成AT32M416KBT7就好了，还想更省钱直接把那个输入保护电路去掉也能用，反正用起来很灵活嘛，至于代码部分，我其实给第一代硬件写过，但那颗mcu是stm32的，而且还是用AI写的，这一版的固件我想自己慢慢写，平时拿Git来推，写代码是我的弱项，应该会写的很慢······- 致谢 / 参考：PCB 外形设计与原理图器件选型参考了 [**Liu-Curiousity/QDrive-Hardware**](https://github.com/Liu-Curiousity/QDrive-Hardware)。

---
