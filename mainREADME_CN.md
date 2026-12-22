<div align="center">

# TI-84 Plus x XIAO ESP32S3 Sense 嵌入式视觉与联网改造

**系统架构、核心攻关与端到端落地路径**

[English](./README.md) | [简体中文](./README_CN.md)

![宿主机](https://img.shields.io/badge/Host-TI--84%20Plus-2C3E50)
![主控](https://img.shields.io/badge/MCU-XIAO%20ESP32S3%20Sense-1A73E8)
![摄像头](https://img.shields.io/badge/Camera-OV3660%20%2F%20OV5640-12B5CB)
![供电](https://img.shields.io/badge/Power-4x%20AAA%20NiMH%20%2F%20S9V11F5-0F9D58)
![深睡功耗](https://img.shields.io/badge/Deep%20Sleep-~1.4%20mA%20(0x3008)-E37400)

</div>

本改造项目的核心目标，是在不破坏 **TI-84 Plus** 图形计算器外观与原生计算功能的前提下，向机身内部嵌入 **Seeed Studio XIAO ESP32S3 Sense** 模块，复用原有的 **4 节 AAA 串联电池仓** 供电，通过内部飞线接入 **2.5mm TRS 通信口（TI DBus）** 实现双向交互，构建 **“按需深度唤醒 -> 多帧拍照采集（典型 3 连拍） -> Wi-Fi/TLS 云端推理求解 -> 结果回传计算器 -> 全链路深度休眠”** 的嵌入式闭环。[^1][^2][^3][^4]

整条开发路线本质上是对 **微空间、高脉冲负载、混合电压域与硬件漏电失控** 四重瓶颈的系统攻坚，最终锁定四项决定性工程解法：

1. **供电链路定型**：摒弃在碱性电池上串联多颗 `1N4007` 硅管的方案，改用 **4 节低内阻 NiMH 充电电池 + 单颗 `1N5819` 肖特基二极管 + 220 uF 储能电容**（或兼顾碱性电池的 **Pololu S9V11F5 升降压模块**），同步消除静态超压与 500 mA 峰值欠压重启。[^13][^25][^28]
2. **拍后深睡漏电破局**：针对 Sense 扩展板摄像头 LDO 常电且缺乏硬件 `PWDN` 引脚导致拍后深睡漏电高达 50–90 mA 的缺陷，在卸载摄像头前通过 SCCB 向 `0x3008` 寄存器写入软待机指令；依据社区实测可将 OV5640 整机深睡电流压低至约 **1.4 mA**，使 800 mAh NiMH 电池理论待机续航从不足 1 天跃升至 **23.8 天**。[^34][^35]
3. **通信与脱机固件加固**：在通信与固件层落地双向 MOSFET 电平转换、ESP32-S3 原生 `ESP_EXT1_WAKEUP_ANY_LOW` 唤醒、`rtc_gpio_deinit()` 引脚释放及关闭生产构建 `USB CDC On Boot`，彻底根除 5 V 烧毁风险与脱机卡死。[^5][^39][^41]
4. **宿主机救砖闭环**：固化 TI-84 Plus 本体四级排障救砖 SOP，确保改装全过程主机可恢复。[^42]

---

## 目录

- [一、目标边界与系统总体架构](#一目标边界与系统总体架构)
- [二、四大核心工程难题与终局解法](#二四大核心工程难题与终局解法)
  - [2.1 供电危机：静态超压与动态坍塌的剪刀差](#21-供电危机静态超压与动态坍塌的剪刀差)
  - [2.2 视觉链路与深度休眠漏电攻坚（90 mA 降至 1.4 mA）](#22-视觉链路与深度休眠漏电攻坚90-ma-降至-14-ma)
  - [2.3 通信协议与固件深水坑：DBus 握手、唤醒逻辑与脱机卡死](#23-通信协议与固件深水坑dbus-握手唤醒逻辑与脱机卡死)
  - [2.4 宿主机 TI-84 Plus 排障与救砖路径](#24-宿主机-ti-84-plus-排障与救砖路径)
- [三、端到端完整落地执行路径](#三端到端完整落地执行路径)
  - [第一阶段：供电链路定型与防浪涌改造](#第一阶段供电链路定型与防浪涌改造)
  - [第二阶段：信号隔离与机身物理集成](#第二阶段信号隔离与机身物理集成)
  - [第三阶段：低功耗固件状态机标准实现](#第三阶段低功耗固件状态机标准实现)
  - [第四阶段：整机台架验收门禁](#第四阶段整机台架验收门禁)

---

## 一、目标边界与系统总体架构

与早期基于 XIAO ESP32-C3、仅面向纯文本联网与 ChatGPT 交互的开源项目 **TI-32** 相比，本方案换装具备 **8 MB OPI PSRAM** 与可插拔 **OV3660 / OV5640** 摄像头扩展板的 **XIAO ESP32S3 Sense**，将计算器扩展为端云协同视觉终端，但同时把供电瞬态、热管理、引脚复用与待机功耗推至微型硬件的物理边界。[^1][^5][^6][^8][^9]

系统必须在四项刚性硬件约束内完成耦合：

- **电源电压与瞬态电流约束**：TI-84 Plus 的 4 节 AAA 串联电池组覆盖 **4.4 V（亏电）至 6.4 V（全新碱性空载）**，而 XIAO ESP32S3 内部 `SGM6029C` 同步降压芯片推荐输入上限仅 **5.5 V**（绝对耐压上限 **6.0 V**），社区电路分析亦提示 `VBUS` 侧贴片滤波电容耐压可能仅为 6.3 V。[^2][^13][^14] 同时，ESP32-S3 单 3.3 V 电源轨需具备至少 **500 mA** 供电能力（工作电压范围 3.0–3.6 V），以应对板级拍照峰值（Seeed 规格表测得 347–366 mA，OV3660/OV2640 在 640x480 下最大峰值可达 0.60–0.65 A）以及 Wi-Fi 发射/校准尖峰（外部工程记录测得 ESP32-S3-MINI-1-N8 射频发射达 355 mA，技术博客指出 ESP32 系列射频校准微秒级尖峰可超 400 mA），轨压一旦跌破 ESP-IDF 默认约 **2.44 V**（可配范围 2.43–2.80 V）的欠压检测（BOD）阈值即触发重启。[^8][^17][^18][^19][^20][^21][^22]
- **逻辑电平约束**：TI-84 内部 2.5mm TRS 链路为 **5 V 上拉双向开漏总线**，而 XIAO ESP32S3 所有边缘 GPIO 严格限定 **3.3 V**（绝对上限 3.6 V，不耐 5 V）。[^1][^37][^38]
- **扩展板物理与供电约束**：Sense 扩展板虽极为紧凑（合体尺寸 21 x 17.8 x 15 mm），但其板载摄像头 1.8 V / 2.8 V LDO 无开关 MOSFET 隔离，且摄像头 `PWDN`、`RESET` 引脚硬连 `VCC_3V3` 未引出至 GPIO，软件反初始化无法切断静态耗电。[^1][^34]

### 硬件拓扑与电源/信号隔离架构

```mermaid
flowchart LR
    subgraph TI84 ["TI-84 Plus 宿主机"]
        BATT["4 节 AAA 串联电池仓<br/>4.4-5.6 V NiMH / 4.4-6.4 V 碱性"]
        DBUS["2.5mm TRS 通信口 (DBus)<br/>Tip=红 / Ring=白 / Sleeve=地<br/>5 V 上拉双向开漏"]
    end

    subgraph PWR ["电源调理与防倒灌级"]
        STAGE["方案 A: 1x 1N5819 肖特基<br/>方案 B: Pololu S9V11F5 + 1N5819"]
        CAPS["储能与去耦电容<br/>220 uF 10 V + 100 nF"]
    end

    subgraph LVL ["双向信号隔离级"]
        SHIFT["双通道 N-MOSFET<br/>5 V <-> 3.3 V 双向电平转换"]
    end

    subgraph XIAO ["XIAO ESP32S3 主板"]
        VBUS["5V 引脚 (原始 VBUS)"]
        LMBR["LMBR4010 肖特基"]
        BUCK["SGM6029C 降压芯片<br/>推荐 <= 5.5 V / 绝对 <= 6.0 V -> 3.3 V"]
        MCU["ESP32-S3R8 (8 MB OPI PSRAM)<br/>RTC GPIO: D0-D5 (GPIO1-6)<br/>EXT1 ANY_LOW 深度唤醒"]
        RF["U.FL 外置 2.4 GHz 天线"]
    end

    subgraph SENSE ["Sense 扩展板 (30-Pin B2B J3)"]
        LDO["常电 1.8 V / 2.8 V LDO<br/>无 MOSFET 开关隔离"]
        CAM["OV3660 / OV5640 传感器<br/>PWDN 与 RESET 硬连 3V3"]
        SD["microSD SPI (D8-D10)<br/>SD_CS 与 LED 复用 (GPIO21)"]
    end

    BATT -->|"短粗硅胶线直焊 <= 0.15 Ohm"| STAGE
    STAGE --> CAPS --> VBUS
    VBUS --> LMBR --> BUCK --> MCU
    MCU <--> RF
    DBUS <-->|"5 V 侧"| SHIFT
    SHIFT <-->|"3.3 V 侧 (D0-D5)"| MCU
    BUCK -->|"常电 3V3"| LDO --> CAM
    MCU -->|"14 路 DVP + SCCB 0x3008 软待机"| CAM
    MCU <-->|"共享总线"| SD
```

<!-- 可选：将高清硬件架构图保存至 ./assets/hardware_architecture.png 后取消下方注释即可显示 -->
<!-- ![TI-84 Plus 与 XIAO ESP32S3 Sense 嵌入式改造全链路硬件架构](./assets/hardware_architecture.png) -->

### 引脚分配与电源路径边界

XIAO ESP32S3 与 Sense 扩展板之间存在多处隐蔽的引脚共享与电源路径限制，飞线前必须严格锁定下表中的引脚边界，避免外设冲突、电压倒灌或深睡无法唤醒：[^1][^11][^12]

| 系统子模块 | 关联引脚 / 物理接口 | 电平与电源域属性 | 核心硬件限制与工程避坑规范 |
| :--- | :--- | :--- | :--- |
| **主电源输入** | 边缘 `5V` 引脚（即原始 `VBUS`） | 经 `LMBR4010` 进 `SGM6029C`（推荐 <= 5.5 V，绝对 <= 6.0 V） | 无内置防倒灌保护，接外部电源时插入 USB 会反灌电脑接口，**必须串联防倒灌二极管**或烧录前断电。[^1][^13][^14] |
| **锂电焊盘** | 背面 `BAT+` / `BAT-` 焊盘 | 经 P-MOS `LP0404N3T5G` 进 `SGM6029C`；连 `SGM40567-4.2` | 仅适配单节 3.7–4.2 V 锂电，**严禁接入 4 节 AAA 电池组**；插 USB 时 `SGM40567` 会以 100–110 mA 向焊盘充电，不可对碱性/干电池充电。[^1][^2] |
| **3.3 V 稳压轨** | 边缘 `3V3` 引脚 | `SGM6029C` 降压输出（芯片额定 1 A @ VIN >= 2.3 V，板载标注 600–700 mA） | 仅作输出或脱机测试注入，**禁止在接 USB 时从 `3V3` 外部反灌**，避免轨压冲突与主板异常锁死。[^1][^13][^15][^16] |
| **TI-Link 与唤醒** | `D0-D5`（GPIO1–6） | 3.3 V 逻辑，全系属 **RTC GPIO** 与 ADC1 | 优先分配给 TI-Link（Tip/Ring）及物理触发键；支持深睡唤醒且不与 Wi-Fi 或 SD 卡总线冲突。[^1] |
| **串口 / 禁唤醒** | `D6`（GPIO43）、`D7`（GPIO44） | 3.3 V 逻辑，默认 UART0 TX/RX | **非 RTC GPIO，无法唤醒深度睡眠**；严禁将任何深睡触发线或通信唤醒线接至 `D6`/`D7`。[^1] |
| **扩展板占用脚** | `D8-D10`（GPIO7–9）、`GPIO21` | `D8-D10` 为 RTC + SPI；`GPIO21` 为 LED + `SD_CS` | 插接 Sense 扩展板时 `D8-D10` 已被 microSD SPI 占用，`GPIO21` 同时连接主板用户 LED 与 `SD_CS`（经 0 Ohm 电阻 R12）。[^12] |
| **摄像头与麦** | 背面 30-pin B2B 接口（`J3`） | 摄像头占 14 路专用 GPIO；扩展板自带常电 1.8 V / 2.8 V LDO | 摄像头 `PWDN`/`RESET` 未接 GPIO；PDM 麦克风占用 `MTMS`/`MTDI`（割断 `JP1`/`JP2` 跳线可释放）。[^11][^12][^34] |

> [!CAUTION]
> **硬件电气红线**：严禁将 4 节 AAA 电池组接至背面 `BAT+` 焊盘（会导致过压且插 USB 时 `SGM40567` 对干电池进行 100 mA 危险充电）；严禁将 TI-84 的 5 V DBus 信号线直接接入 XIAO GPIO（ESP32-S3 IO 绝对耐压上限 3.6 V），必须经双向电平转换隔离。[^1][^14]

---

## 二、四大核心工程难题与终局解法

### 2.1 供电危机：静态超压与动态坍塌的剪刀差

供电问题是整条开发链路最棘手的物理瓶颈。早期直觉往往是在 4 节 AAA 碱性电池（满电空载约 **6.4 V**）后串联 2–3 颗 `1N4007` 硅管（Vishay 手册规定 1 A 最大压降 1.1 V，轻载压降约 0.55–0.7 V）以压低静态电压；[^23][^24] 但结合元器件参数进行电路建模后可见，该做法在真实负载下陷入无解的 **“静态超压—动态欠压剪刀差”**。

在 500 mA 瞬态负载下，当输入逼近输出时 `SGM6029C` 进入 100% 占空比直通区，整条电源链路的 3.3 V 轨压由电池内阻、引线接触电阻、外部二极管压降、板载肖特基 `LMBR4010` 压降，以及 `SGM6029C` 典型高边导通电阻（手册 185 mOhm）叠加微型 470 nH 电感估算直流内阻（约 120 mOhm，合计按 0.305 Ohm 建模）共同拉低：[^1][^13]

$$V_{\text{3V3}} = \min\!\left(3.30,\; V_{\text{OCV}} - I_{\text{batt}}(R_{\text{batt}} + R_{\text{wire}}) - V_{F,\text{ext}}(I_{\text{batt}}) - V_{F,\text{LMBR}}(I_{\text{batt}}) - I_{\text{3V3}} \cdot 0.305\,\Omega\right)$$

**历史方案失效根因**：Energizer E92 碱性 AAA 电池手册标称全新内阻即达 **150–300 mOhm/节**（建模取 4 节新鲜合计 0.88 Ohm，用至中段 1.3 V/节时按内阻攀升至 1.80 Ohm 估算），叠加上杜邦线/接触阻抗（估算 0.50 Ohm）与 3 颗串联 `1N4007`（500 mA 下单颗典型压降升至 ~0.90 V，三颗合计吃掉 2.70 V）。[^23][^24] 建模显示，该链路在 3 mA 休眠态下虽将 `VBUS` 稳妥压到 **4.75 V**，但一旦触发 **500 mA** 采图或 Wi-Fi 脉冲，`VBUS` 瞬间坍塌至 **3.01 V**，`SGM6029C` 输入仅剩 **2.59 V**，`3V3` 轨直接跌至 **2.44 V**，精准撞上默认 BOD 复位线。[^20] 即便减为 2 颗 `1N4007` 并改为直焊（线阻压至 0.15 Ohm），在碱性电池中段（5.20 V）遭遇 500 mA 脉冲时，`3V3` 轨仍会暴跌至 **1.85 V** 导致必然重启。而“从 4 节中抽头取 3 节碱性电池直连”虽躲开了静态超压（4.80 V），但中段（3.90 V）在 500 mA 下轨压同样坍塌至 **2.58 V**（远低于 3.0 V 工作下限），且破坏 4 节串联放电均衡并丧失 USB 防倒灌保护。[^1][^18]

#### 供电拓扑电压剪刀差物理仿真数据

<!-- 可选：将静态/动态电压对比图保存至 ./assets/power_scissor_gap.png 后取消下方注释即可显示 -->
<!-- ![供电拓扑电压剪刀差分析](./assets/power_scissor_gap.png) -->

**动态极限测试：500 mA Wi-Fi + 采图峰值下 3.3 V 轨压（安全区：3.00–3.60 V；默认 BOD 复位线：2.44 V）**[^18][^20]

| 供电拓扑（500 mA 瞬态峰值） | VBUS 引脚 (V) | SGM6029C 输入 (V) | 3.3 V 轨压 (V) | 验收结论 |
| :--- | :--- | :--- | :--- | :--- |
| 4 节碱性（中段 5.2 V）+ 2x `1N4007` 直焊 | 2.43 V | 2.01 V | **1.85 V** | 失效（触发 BOD 复位） |
| 4 节碱性（全新 6.4 V）+ 3x `1N4007` 杜邦线 | 3.01 V | 2.59 V | **2.44 V** | 失效（触及 2.44 V BOD） |
| 3 节碱性（中段 3.9 V）抽头直连 | 3.15 V | 2.73 V | **2.58 V** | 失效（低于 3.00 V 规格） |
| 4 节 NiMH（低电 4.4 V）+ 1x `1N4007` 直焊 | 3.31 V | 2.89 V | **2.73 V** | 失效（低于 3.00 V 规格） |
| **4 节 NiMH（低电 4.4 V）+ 1x `1N5819` 直焊** | **3.79 V** | **3.37 V** | **3.21 V** | **达标（>= 3.00 V）** |
| **4 节 NiMH（平台 5.0 V）+ 1x `1N5819` 直焊** | **4.42 V** | **4.00 V** | **3.30 V** | **达标（>= 3.00 V）** |
| **4 节碱性（中段 5.2 V）+ `S9V11F5` + `1N5819`** | **4.58 V** | **4.16 V** | **3.30 V** | **达标（>= 3.00 V）** |
| **4 节 NiMH（低电 4.4 V）+ `S9V11F5`** | **5.00 V** | **4.58 V** | **3.30 V** | **达标（>= 3.00 V）** |

**静态耐压测试：3 mA 休眠空载下 VBUS 输入电压（SGM6029C 推荐上限：5.50 V；绝对上限：6.00 V）**[^13]

| 供电拓扑（3 mA 休眠空载） | VBUS 静态电压 (V) | SGM6029C 输入 (V) | 验收结论 |
| :--- | :--- | :--- | :--- |
| 4 节碱性（全新）无降压直连 | **6.40 V** | **6.22 V** | 高危（超过 6.00 V 绝对上限） |
| **4 节 NiMH（全新）+ 1x `1N5819` 直焊** | **5.42 V** | **5.24 V** | **推荐方案（静态动态双通过）** |
| 4 节碱性（全新）+ 2x `1N4007` 杜邦线 | 5.30 V | 5.12 V | 历史对照（动态峰值失败） |
| 4 节 NiMH（全新）+ 1x `1N4007` 直焊 | 5.05 V | 4.87 V | 历史对照（低电峰值失败） |
| **Pololu `S9V11F5`（5 V 稳压输出）** | **5.00 V** | **4.58 V** | **推荐方案（静态动态双通过）** |
| 3 节碱性（全新）抽头直连 | 4.80 V | 4.62 V | 历史对照（中段峰值失败） |
| 4 节碱性（全新）+ 3x `1N4007` 杜邦线 | 4.75 V | 4.57 V | 历史对照（动态峰值失败） |

**终局供电方案选型对比**：常规降压板（Pololu `D36V6F5`/`D24V5F5` 或常见 `MP1584`）需要输入电压高于输出至少 0.1–1.0 V（输出 5 V 时下限达 5.1–5.5 V），电池进入 4.4–5.0 V 区间即掉出稳压区；线性稳压器（`LM7805`、`AMS1117`）压差高达 1.0–2.0 V 且自身静态电流约 5–8 mA，在电池供电中不可接受。[^22][^30] 最终可稳定落地的方案收敛为以下两条路径（表中 NiMH 建模按 AAA 镍氢电池典型低内阻特性取直流内阻 50–60 mOhm/节，对照行业标准 AAA NiMH 1 kHz 交流内阻 30–40 mOhm；手头未检索到松下 Eneloop BK-4MCC 官方毫欧级内阻表，实际大电流性能以实测为准）：[^27]

| 候选方案 | 输入电压窗口 | 输出与电流能力 | 额外静态电流 IQ | 物理尺寸 | 工程评估与边界风险 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **终局方案 A（极简首选）：4x NiMH + 1x `1N5819` + 储能电容** | 4.4–5.6 V（NiMH 满电至低电全周期） | 建模 500 mA 峰值下全程维持 3.21–3.30 V | **~0 mA**（串联无对地分流；仅插 USB 时存在反向漏电，40 V 满额上限 1 mA @ 25 °C） | 单颗 DO-41 / SMA 贴片 + 5 x 11 mm 电容 | **最紧凑、零开关噪声、天然防 USB 倒灌**；低内阻 NiMH（如 Eneloop 800 mAh）兼顾静态不超压与大电流不掉压，无需外接稳压板。[^25][^26][^27][^31] |
| **终局方案 B（全兼容首选）：Pololu `S9V11F5`（#2836）升降压** | 3.0 V 启动，运行低至 **2.0–16 V** | 固定 5.0 V；连续 **1.5 A**（启动限流 ~700 mA） | **< 0.2 mA**（EN 拉低时 ~10 uA/V） | **7.6 x 11.4 x 3.8 mm**（0.5 g） | 兼容碱性与 NiMH 稳压 5 V；**无反接保护与防 USB 倒灌**，输出端建议串 `1N5819`；注意极亏电高内阻碱性电池（4.4 V，2.2 Ohm）在升压恒功率拉载下会因抽流飙至 ~1.48 A 而触发输入崩塌，配 NiMH 可彻底免疫。[^28][^29] |
| **备选升降压：Pololu `S7V7F5`（#2119）** | 2.7–11.8 V | 固定 5.0 V；降压 1 A / 升压 ~500 mA | **< 0.1 mA** | 9 x 12 x 3 mm（0.4 g） | 静态电流略优，但升压模式 500 mA 峰值裕量偏紧，且部分经销商推荐以 `S9V11F5` 或 `S7V8F5` 替代。[^30] |
| **淘汰：纯降压（`D36V6F5` / `MP1584`）** | >= 5.2 V（`D36V6F5`）或 >= 5.5 V（`MP1584` 5 V 输出） | 600 mA–3 A | 0.1–0.16 mA | 13 x 10 mm 或更大 | 无法覆盖 4x NiMH 平台期（5.0 V）与 4x 碱性中后段（4.4–5.2 V）。[^30] |
| **淘汰：线性 LDO（`LM7805` / `AMS1117`）** | 压差 1.0–2.0 V | 0.8–1.5 A | **~5–8 mA** | 体积大且发热严重 | 压差与静态电流双项超标，直接造成电池速耗与欠压重启。[^22][^30] |

无论采用方案 A 还是方案 B，硬件层面都必须配套三项补强：
1. **取消杜邦线插接**：改用短粗硅胶线直焊至电池仓主焊盘，将线阻压至 <= 0.15 Ohm。
2. **紧贴并联储能与去耦电容**：在 XIAO 电源输入端并联 **220 uF / 10 V** 径向电解电容（常见尺寸 5 x 11 mm，比 25 V 规格更省空间）与 **100 nF** 陶瓷去耦电容，吸收微秒级射频尖峰（若用 `S9V11F5` 且引线较长，输入端还应按 Pololu 指南并联 >= 33 uF / 16 V 电解电容抑制 LC 上电振铃）。[^22][^29][^31]
3. **NiMH 方案务必使用肖特基二极管**：即便改用 4 节 NiMH，若仍凑合用 `1N4007` 替代肖特基二极管，低电（4.4 V）峰值时 `3V3` 轨建模仍会跌至 **2.73 V**（低于 3.0 V 工作规格），因此务必换用 `1N5819` 或贴片 `SS14`（手册标称 0.5 A 典型压降仅 0.39–0.41 V）。[^18][^26]

---

### 2.2 视觉链路与深度休眠漏电攻坚（90 mA 降至 1.4 mA）

打通摄像头采图后，XIAO ESP32S3 Sense 在内存分配、温控与休眠功耗上暴露出三类隐蔽陷阱，其中摄像头待机漏电直接决定了电池改造的生死。

**第一，OPI PSRAM 开关与“旧帧/发绿首帧”问题**。Arduino IDE 默认关闭 PSRAM，必须在编译菜单启用 **OPI PSRAM** 并设置 `CAMERA_FB_IN_PSRAM`，否则高分辨率 JPEG 帧缓冲分配将失败或导致 `esp_camera_fb_get()` 超时。[^1][^36] 在抓拍策略上，`CAMERA_GRAB_WHEN_EMPTY` 会按先入先出顺序返回上次休眠或唤醒初期滞留在缓冲区的过期画面；同时传感器刚上电时自动曝光（AEC）与自动白平衡（AWB）尚未收敛，首帧常发暗或泛绿。[^36] 成熟做法是在 8 MB PSRAM 空间内配置 `fb_count = 2` 搭配 `CAMERA_GRAB_LATEST` 实时覆写旧帧，或在 `fb_count = 1` 模式下 **先连续抓取并立即 `esp_camera_fb_return()` 丢弃前 2–3 帧热身图像**，再保存有效帧。[^36]

**第二，OV5640 发热约束与峰值错峰调度**。XIAO Sense 出货批次经历了 OV2640 -> OV3660 -> OV5640 的迭代。[^8][^9][^10] OV5640 数据手册标称传感器自身工作电流达 **140 mA**（待机典型值仅 20 uA），Seeed 社区用户实测 XIAO ESP32S3 Sense 在 HD 分辨率 MJPEG 连续推流时，即便贴装随附双散热片，温度仍可逼近 **100 °C**。[^10][^32][^33] 因此必须严禁常驻视频流，并严格执行 **“采图—软待机—联网”时序错峰**：唤醒后快速连拍并将 JPEG 驻留至 PSRAM，**立即执行摄像头软待机与卸载，随后再启动 Wi-Fi 射频传输**，从而同步规避热累积与摄像头/射频双峰值叠加。

**第三，Sense 扩展板拍后 50–90 mA 深睡漏电与 `0x3008` 寄存器破局**。Seeed 官方规格表显示，裸板 XIAO ESP32S3 深睡电流仅 **14 uA**（社区实测经 `BAT+` 焊盘供电时因 `LMBR4010` 在 25 °C 下 8 uA 且随温度升高倍增的反向漏电，整体约 30 uA）；插上 Sense 扩展板但未初始化摄像头时，深睡电流上升至约 **2.8–3.98 mA**（官方标称单接摄像头 3.00 mA、同接摄像头与 SD 卡 3.98 mA，社区空载实测约 2.8 mA），根源在于扩展板 1.8 V / 2.8 V 摄像头 LDO 无法通过 GPIO 断电。[^1][^8][^10][^16][^34] 更致命的是，因为 `PWDN` 与 `RESET` 引脚硬连 `VCC_3V3`，Seeed 社区实测在老款 OV2640 扩展板上 **一旦拍过照，仅调用 `esp_camera_deinit()` 根本无法关停传感器**，整机深睡电流被锁死在 **~90 mA**（普遍位于 50–90 mA 区间）。[^34] 按模型以保守下限 50 mA 估算，4 节 800 mAh NiMH 电池仅 **16 小时（0.7 天）** 即彻底放空。

**终局解法与证据边界**：需要如实注明，公开可查的 OV5640 数据手册摘录仅标明传感器待机电流典型值 20 uA 及 `0x3008[7]` 为软复位，未公开 Section 7.1 中 `0x3008` 寄存器的完整位定义表；[^32] 但经 `espressif/esp32-camera` Issue #672 与 Seeed 官方社区实测验证，在调用 `esp_camera_deinit()` 之前，通过 SCCB 向系统控制寄存器 **`0x3008`** 置位 Bit 6（掩码写 `0x40`，部分开源固件亦直接写入 `0x42`；恢复流为 `0x02`，软复位为 `0x82`），可强制 **OV3660 与 OV5640** 进入硬件级软件待机：[^35]

```cpp
sensor_t *s = esp_camera_sensor_get();
if (s) {
    // 置位 0x3008[6] 令 OV3660 / OV5640 进入软件待机（部分实现直接写 0x42）
    s->set_reg(s, 0x3008, 0x40, 0x40);
}
esp_camera_deinit();
```

社区实测数据表明，该命令对 OV3660 可令板级电流从 ~135 mA 降至 50 mA、深睡降至 **< 1 mA**，对 OV5640 则可将整机深睡电流压低至 **1.4 mA**（实测连续唤醒拍照超百次无异常）；[^35] 但 **老款 OV2640 不支持该 `0x3008` 寄存器软待机**，若手中仍为早期 OV2640 模组，需直接更换即插即用兼容的 OV3660 或 OV5640 镜头模组。[^34][^35]

#### 功耗与待机续航仿真数据

> [!TIP]
> **核心续航指标**：OV5640 `0x3008` 软待机实测深睡电流 **`1.4 mA`**（较拍后 50 mA 漏电降低 >97%）| 800 mAh NiMH 理论待机时长 **`23.8 天`**（较无待机 0.7 天提升 34 倍）| 单次 3 连拍 + TLS 求解能耗 **`1.64 mAh`**（~34 s 活跃：4 s @ 350 mA + 30 s @ 150 mA；忽略待机理论上支持 ~488 次求解）。[^35]

<!-- 可选：将续航对比图保存至 ./assets/sleep_standby_comparison.png 后取消下方注释即可显示 -->
<!-- ![SCCB 0x3008 软待机续航对比](./assets/sleep_standby_comparison.png) -->

| 深睡控制策略 | 建模深睡电流 | 4 节 Eneloop AAA (800 mAh) | 4 节碱性 AAA (1000 mAh) | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| 无 `0x3008` 软待机（拍后漏电异常） | ~50.0 mA | **0.7 天 (16 h)** | **0.8 天 (20 h)** | 致命续航陷阱，传感器卡在活跃态 |
| Sense 板载 LDO 基线（未初始化） | ~3.0 mA | 11.1 天 (267 h) | 13.9 天 (333 h) | 板载常电 1.8 V / 2.8 V LDO 底噪 |
| **`0x3008` 软待机 + `S9V11F5`** | **~1.6 mA** | **20.8 天 (500 h)** | **26.0 天 (625 h)** | 含 `S9V11F5` < 0.2 mA 静态电流 |
| **`0x3008` 软待机 + `1N5819` 直连** | **~1.4 mA** | **23.8 天 (571 h)** | **29.8 天 (714 h)** | OV5640 社区实测最优值（提升 34 倍）[^35] |

---

### 2.3 通信协议与固件深水坑：DBus 握手、唤醒逻辑与脱机卡死

供电与休眠收敛后，联调阶段另有三类极易引发“插 USB 桌面测试完美、脱机装壳即死机”的软件与接口陷阱。

**难题一：TI-84 2.5mm DBus 物理电平与位序误区**。TI-84 Plus 顶部的 2.5mm TRS 接口（Tip = 红线、Ring = 白线、Sleeve = 地线）为 **5 V 上拉双向开漏半双工总线**。[^37][^38] 由于 ESP32-S3 引脚最高耐压 3.6 V，双线必须通过双通道 **N-MOSFET 双向电平转换器**（5 V 侧与 3.3 V 侧各自带上拉电阻）接入，防止过压击穿 GPIO 或信号失真。[^1][^5][^7] 在协议层，DBus 采用四步握手：发送 `0` 时先拉低 **红线（Tip）** -> 等待对方拉低白线应答 -> 释放红线 -> 等待白线释放；发送 `1` 时先拉低 **白线（Ring）** 并由红线应答；双线同拉低约 **250 us** 表示错误中止，单比特协议超时上限为 **2 秒**。[^37][^38] 此处必须警惕一处常见的网络文档矛盾：部分个人开发博客误将 TI-83/84 DBus 位序记为高位优先（MSb-first），而标准 TI Link Protocol Guide 与 `libticables` 底层协议明确为 **低位优先（LSb-first）**，实现时须以 LSb-first 为准。[^37][^38] 此外，据 Z80 汇编链路开发文档，计算器侧直接读写 Port `00` 时极性反转（读 `0` 为低、写 `1` 才拉低），且须屏蔽 Port `03` 链路中断并处理 Port `08` 硬件链路辅助（Link Assist），以免 TI-OS 抢占总线。[^38]

**难题二：ESP32-S3 深睡唤醒（`ext0` vs `ext1`）与引脚锁死**。XIAO ESP32S3 边缘仅 `D0-D5` 与 `D8-D10` 属于 RTC GPIO，`D6`/`D7` 无法用于深度睡眠唤醒。[^1] 更关键的芯片代际差异在于：初代 ESP32 的 `ext1` 仅提供 `ALL_LOW` 与 `ANY_HIGH`，导致多路低电平唤醒不得不混用 `ext0` 与 `ext1`；而在 **ESP32-S3（ESP-IDF v5.1+ / Arduino-ESP32 3.x）** 上，`esp_sleep_enable_ext1_wakeup()` 原生支持 **`ESP_EXT1_WAKEUP_ANY_LOW`** 与 **`ESP_EXT1_WAKEUP_ANY_HIGH`**。[^39] 虽然 `ext0` 与 `ext1` 在底层使用独立标志位且社区实测在异极性需求下可并存，但 `ext0` 会强制保持 `RTC_PERIPH` 电源域开启（增加待机电流，且在初代 ESP32 上与 Touch/ULP 冲突），因此双路或多路低电平触发应 **全部收口至单一 `ext1`（`ESP_EXT1_WAKEUP_ANY_LOW`）**。[^39] 同时须严格遵守两条 ESP-IDF 硬性规则：
- `ext1` 在 `RTC_PERIPH` 关闭时 **内部上下拉失效**，必须确保外部已有确定上拉（例如电平转换器 3.3 V 侧上拉电阻）或显式调用 `esp_sleep_pd_config(ESP_PD_DOMAIN_RTC_PERIPH, ESP_PD_OPTION_ON)` 配合 `rtc_gpio_pullup_en()`，杜绝浮空误唤醒。[^39]
- **唤醒后凡用于 `ext0`/`ext1` 的引脚均锁定在 RTC IO 模式，在将其作为普通数字 GPIO 读写前，必须显式调用 `rtc_gpio_deinit(gpio_num)`**，否则引脚将失去正常数字控制能力。[^39]

**难题三：`USB CDC On Boot` 诱发的脱机静默死机**。`espressif/arduino-esp32` 的已知缺陷报告（#6089、#6983）证实，若编译时开启了 `USB CDC On Boot`，当拔掉 USB-C 线改由电池独立运行时，固件中的 `Serial.print()` 一旦写满 `HWCDC` 环形缓冲区，或执行 `Serial.flush()`，程序就会永久阻塞挂死。[^41] 解法十分彻底：**装机生产构建必须关闭 `USB CDC On Boot`**，并用编译宏隔离所有调试串口输出。

> [!WARNING]
> **装机生产构建红线**：编译时必须启用 **OPI PSRAM**、关闭 **USB CDC On Boot**；唤醒入口对全部唤醒脚调用 **`rtc_gpio_deinit()`**；并在 `esp_camera_deinit()` **之前** 写入 **`0x3008`** 软待机指令。[^1][^35][^39][^41]

---

### 2.4 宿主机 TI-84 Plus 排障与救砖路径

焊接电池触片、拆装外壳或电源瞬态拉低总线后，TI-84 Plus 常表现为“按 `[ON]` 全黑无响应”。切勿直接判定主板损毁，严格按以下四级顺序排查即可定位或恢复：[^42]

1. **排查零对比度假黑屏**：按下 `[ON]` 后，反复交替按 `[2ND]` 再按 `[上方向键]` 逐级调高对比度——异常断电重置 RAM 常将液晶对比度归零，导致机器已开机却满屏空白。[^42]
2. **核查 4 节 AAA 串联链路与触片张力**：TI-84 Plus 的 4 节 AAA 呈正反交替串联，焊接过热导致弹簧回缩、铜触点氧化或飞线顶起电池均会造成开路；逐节核对正负极，清洁铜触点并适度掰起弹簧恢复顶紧力，用万用表实测电池仓总正负输出确认串联导通。[^42]
3. **强制清 RAM 与彻底泄放残余电荷**：取出 1 节 AAA 电池 -> 按住 `[CLEAR]` 不放 -> 装回电池并按 `[ON]`，正常应出现 `RAM Cleared` 提示；若仍无反应，卸下全部 4 节 AAA 及顶部纽扣备份电池，长按 `[ON]` 键 10–20 秒并静置 5 分钟彻底放电，随后装回电池再按步骤 1 调高对比度。[^42]
4. **进入底层 Bootloader 重刷系统（OS Recovery）**：若断电波及系统区导致 OS 损坏，取出 1 节 AAA 电池 -> 按住 `[DEL]` 不放 -> 装回电池并按 `[ON]`，待屏幕出现 `Waiting... Please install calculator software now` 后通过电脑端 TI Connect 重刷 OS（社区实测若 Mini-USB 连接失败，改按 `[STAT]` 键装电池进入强制 USB 接收模式重试）。[^42]

---

## 三、端到端完整落地执行路径

按“供电定型 -> 物理集成 -> 固件状态机 -> 台架验收”四个阶段执行，即可将上述全部攻关结论一次性工程落地。

### 第一阶段：供电链路定型与防浪涌改造

1. **选定供电拓扑（推荐首选方案 A）**：采用 **方案 A（极简高可靠版）** 时，装入 4 节低内阻 NiMH AAA 充电电池（如松下 Eneloop 800 mAh），在电池总正极与 XIAO `5V` 引脚之间 **串联单颗 `1N5819`（直插）或 `SS14`（贴片）肖特基二极管**（阳极接电池正，阴极接 XIAO `5V`）。[^1][^26][^27] 若必须兼容普通碱性 AAA 电池，则采用 **方案 B（全兼容稳压版）**：在 4 节电池总输出后接入 **Pololu `S9V11F5`（#2836）** 升降压模块（严格核对 `VIN`/`GND` 极性，反接必烧），并在其 `VOUT` 与 XIAO `5V` 之间串联 1 颗 `1N5819` 阻断 USB 调试时的 5 V 反灌。[^28][^29]
2. **焊接储能与去耦电容**：紧贴 XIAO `5V`/`GND` 焊盘并联 1 颗 **220 uF / 10 V** 径向电解电容（5 x 11 mm 封装，严防极性接反）与 1 颗 **100 nF** 陶瓷电容；采用 `S9V11F5` 且电源引线偏长时，在其 `VIN`/`GND` 侧额外并联 >= 33 uF / 16 V 电解电容吸收 LC 上电尖峰。[^22][^29][^31]
3. **直焊降阻**：全链路摒弃杜邦线和鳄鱼夹，使用短截多股硅胶线直接点焊至电池仓主正负焊盘（将引线总阻控制在 <= 0.15 Ohm）。

### 第二阶段：信号隔离与机身物理集成

1. **搭建双向电平转换**：在 TI-84 Plus 主板 2.5mm TRS 接口内部焊点（Tip = 红、Ring = 白、Sleeve = GND）与 XIAO 之间焊接双通道 **N-MOSFET 双向电平转换器**（5 V 侧接计算器原生上拉，3.3 V 侧接 XIAO `3V3` 上拉）。[^5][^37][^38]
2. **锁定安全 RTC 引脚**：将电平转换器 3.3 V 侧的红/白信号线及可选独立拍照键全部接入 **`D0-D5`（GPIO1–6）** 区间，彻底避开不可唤醒的 `D6`/`D7`，以及已被 Sense 扩展板占用的 `D8-D10` 与 `GPIO21`。[^1][^12]
3. **射频与热布局**：扣紧外置 U.FL 天线并贴附于远离金属电池弹簧片和主板的塑料内壁；若搭载 OV5640 传感器，贴装随附散热片并开好镜头视窗。[^1][^10][^11] 合盖前先按 2.4 节验证 TI-84 Plus 本体开机、对比度与按键行程无干涉。

### 第三阶段：低功耗固件状态机标准实现

在 Arduino IDE / ESP-IDF 工程配置中启用 **OPI PSRAM**，并在脱机生产构建中 **关闭 `USB CDC On Boot`**。[^1][^41] 固件每次上电或唤醒严格按以下 7 步单向状态机运行，实现热/电流错峰与毫安级深睡闭环：

```mermaid
stateDiagram-v2
    [*] --> WakeupInit: "EXT1 ANY_LOW 低电平唤醒 (D0-D5)"
    WakeupInit --> CameraBurst: "1. esp_sleep_get_wakeup_cause()<br/>+ rtc_gpio_deinit() 释放唤醒脚"
    CameraBurst --> CameraStandby: "2. 初始化摄像头 (PSRAM / GRAB_LATEST)<br/>丢弃 2-3 热身帧 + 3 连拍存 PSRAM"
    CameraStandby --> WifiSolve: "3. SCCB 0x3008[6]=1 软待机<br/>+ esp_camera_deinit() 后再开 Wi-Fi"
    WifiSolve --> RfTeardown: "4. RTC BSSID/信道快连 Wi-Fi<br/>+ HTTPS/TLS 上传云端求解"
    RfTeardown --> DbusReply: "5. WiFi.disconnect(true)<br/>+ WiFi.mode(WIFI_OFF)"
    DbusReply --> DeepSleep: "6. TI DBus LSb-First 回传结果<br/>(2 s 超时 / 250 us 中止保护)"
    DeepSleep --> [*]: "7. esp_sleep_enable_ext1_wakeup(ANY_LOW)<br/>+ esp_deep_sleep_start() (~1.4 mA)"
```

1. **唤醒源判别与引脚释放**：`setup()` 入口调用 `esp_sleep_get_wakeup_cause()` 判定唤醒原因，并立即对所有唤醒用 RTC 引脚调用 **`rtc_gpio_deinit(gpio_num)`** 恢复数字 GPIO 功能。[^39]
2. **初始化摄像头并清洗旧帧**：配置 `fb_location = CAMERA_FB_IN_PSRAM`、`pixel_format = PIXFORMAT_JPEG`，启用 `fb_count = 2` + `CAMERA_GRAB_LATEST`（或在 `fb_count = 1` 下连续抓取并释放前 2–3 帧待 AEC/AWB 收敛），随后完成目标连拍（如 3 帧）并将 JPEG 数据拷贝驻留至 PSRAM。[^36]
3. **立即软待机并卸载摄像头（核心错峰动作）**：拍照结束瞬间、**开启 Wi-Fi 之前**，通过 `sensor_t *s = esp_camera_sensor_get()` 执行 `s->set_reg(s, 0x3008, 0x40, 0x40)`（或写入 `0x42`），随即调用 `esp_camera_deinit()` 卸载驱动，立刻令 OV3660/OV5640 退至待机态，切断热累积并避开射频峰值叠加。[^35]
4. **快速联网与云端求解**：读取存储在 `RTC_DATA_ATTR` 中的历史路由器 BSSID 与信道，调用 `WiFi.begin(ssid, pass, channel, bssid)` 将重连耗时由 2–3 秒压至 1 秒内，经 HTTPS/TLS 上传 PSRAM 中的图像并接收结果文本。[^40]
5. **优雅关闭射频协议栈**：通信结束后显式关闭 Wi-Fi 与蓝牙栈（`WiFi.disconnect(true)` / `WiFi.mode(WIFI_OFF)`），避免直接进入深睡造成协议栈状态残留与额外漏电。[^39]
6. **DBus 回传结果**：严格按 **LSb-first** 位序与四步握手协议向 TI-84 Plus 分包发送答案；每比特设置 **2 秒** 超时保护，遇异常执行 **250 us** 双线拉低中止并释放总线回高。[^37]
7. **配置多路低电平唤醒并深睡**：将 DBus 线与触发键组成位掩码，调用 `esp_sleep_enable_ext1_wakeup(pin_mask, ESP_EXT1_WAKEUP_ANY_LOW)`（确认电平转换器外部上拉可靠，或显式开启 `RTC_PERIPH` 内部上拉），最后调用 `esp_deep_sleep_start()` 回归 ~1.4 mA 深度睡眠。[^35][^39]

### 第四阶段：整机台架验收门禁

最终合壳服役前，逐项对照下表完成实测验收，6 项全过即达成长期稳定运行标准：

| 验收项目 | 测量方法 | 合格门禁标准 | 失效排查指向 |
| :--- | :--- | :--- | :--- |
| **1. 静态耐压安全** | 装入满电电池并进入休眠，万用表测 XIAO `5V` 引脚 | **<= 5.45 V**（经内部 `LMBR4010` 后 <= 5.28 V） | 检查是否误用碱性电池直连，或 `1N5819`/`S9V11F5` 漏焊、反接。[^13] |
| **2. 峰值轨压稳定** | 触发 3 连拍 + Wi-Fi 上传，示波器（或峰谷表）监测 `3V3` 轨 | 全程 **>= 3.15 V**，零 BOD 复位 | 淘汰 `1N4007` 与高内阻碱性电池；缩短直焊线；补焊 220 uF 电解电容。[^20][^22] |
| **3. 脱机冷启动** | 拔除 USB-C 线，纯电池供电跑通 1 次完整求解闭环 | 无阻塞挂死，完整走完拍图 -> 联网 -> 回传 -> 休眠 | 确认已关闭 `USB CDC On Boot` 且无阻塞型 `Serial.flush()`。[^41] |
| **4. 图像时效与画质** | 连续两次对不同题面触发拍照，检查云端收到原图 | 画面为当次实时内容，无绿偏、欠曝或残帧 | 核对 OPI PSRAM 已开启、已启用 `CAMERA_GRAB_LATEST` 或丢弃前 2–3 帧。[^1][^36] |
| **5. 拍后深睡漏电** | 完成一次拍照求解并入睡后，电池回路串表测静态电流 | **<= 1.6 mA**（直连目标 ~1.4 mA；含 `S9V11F5` 目标 ~1.6 mA） | 若测得 50–90 mA，核查 `0x3008` 是否在 `esp_camera_deinit()` **之前** 写入，或是否误用了旧版 OV2640。[^34][^35] |
| **6. 宿主机与通信闭环** | 多轮休眠/唤醒触发 TI-84 收发并校验原生计算功能 | 每次均可靠唤醒、零错乱字节、计算器无黑屏/重启 | 检查 `rtc_gpio_deinit()`、外部上拉、LSb-first 位序及 2.4 节电池触片张力。[^37][^39][^42] |

---

[^1]: DeepBlueMbedded — [Seeed Studio XIAO ESP32S3 引脚图、数据手册与原理图解析](https://deepbluembedded.com/xiao-esp32s3-pinout-datasheet-schematic/)
[^2]: Texas Instruments — [TI-84 Plus 图形计算器硬件规格](https://education.ti.com/en/products/calculators/graphing-calculators/ti-84-plus)
[^3]: ChromaLock — [TI-32 开源仓库（GitHub）](https://github.com/chromalock/TI-32)
[^4]: Hacker News — [TI-32 架构解析（内部 TI-Link 与 ESP32-C3）](https://news.ycombinator.com/item?id=41550907)
[^5]: Reddit r/esp32 — [ChromaLock TI-32 改造与 MOSFET 电平转换讨论](https://www.reddit.com/r/esp32/comments/1gll4fo/chromalock_shares_a_mod_that_turns_ti84/)
[^6]: Log4Jake — [TI-32 衍生分支与摄像头规划（GitHub）](https://github.com/Log4Jake/TI-32)
[^7]: Windows Central — [TI-84 接入 ChatGPT 改造（电压不兼容与信号完整性分析）](https://www.windowscentral.com/software-apps/tech-wizard-brings-chatgpt-and-internet-to-ti-84-calculator)
[^8]: Seeed Studio Wiki — [XIAO ESP32S3 入门文档与功耗规格](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/)
[^9]: Seeed Studio — [XIAO ESP32-S3 Sense 产品数据手册（PDF）](https://arvidtek.com/wp-content/uploads/2026/09/Seeed-Studio-XIAO-ESP32-S3-Sense-Datasheet.pdf)
[^10]: The Pi Hut — [Seeed Studio XIAO ESP32S3 Sense 规格与深睡细分数据](https://thepihut.com/products/seeed-studio-xiao-esp32s3-sense)
[^11]: Seeed Studio Wiki — [XIAO ESP32S3 Sense 摄像头使用与引脚占用](https://wiki.seeedstudio.com/xiao_esp32s3_camera_usage/)
[^12]: ESPBoards — [XIAO ESP32S3 Sense 引脚与扩展板映射](https://www.espboards.dev/esp32/xiao-esp32s3-sense/)
[^13]: 圣邦微 SG Micro — [SGM6029C 同步降压转换器数据手册（PDF）](https://www.sg-micro.com/rect/assets/3323f5dc-718f-4b81-b820-398ddb702989/SGM6029.pdf)
[^14]: Seeed Studio Forum — [XIAO ESP32S3 Sense 电池充电与 VBUS 电容耐压讨论](https://forum.seeedstudio.com/t/xiao-esp32s3-sense-battery-charging/272947)
[^15]: Seeed Studio Forum — [XIAO 通过 5V/3V3 引脚供电死机与反灌排查](https://forum.seeedstudio.com/t/xiao-freezing-when-powered-through-5v-pin/295133)
[^16]: Seeed Studio Forum — [XIAO S3 稳压器效率与 LMBR4010 漏电实测](https://forum.seeedstudio.com/t/xiao-s3-low-performance-voltage-regulator/280201)
[^17]: HilPCB — [ESP32-S3 电源完整性与 500 mA 最小 3.3 V 预算](https://hilpcb.com/en/blog/esp32-s3-power-integrity-tinyml-motor-driver/)
[^18]: Espressif — [ESP32-S3-WROOM-1 / WROOM-1U 数据手册（PDF）](https://cdn-shop.adafruit.com/product-files/5310/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
[^19]: Flux.ai — [ESP32-S3-MINI-1-N8 射频发射峰值电流实测（355 mA）](https://www.flux.ai/manudi469/esp32-s3-brushed-quadcopter-fc~e5/files/project-specification~73)
[^20]: STONE HMI — [ESP32 供电指南与默认欠压阈值（~2.44 V）](https://stonehmi.com/hmi-guides/how-to-power-esp32/)
[^21]: Espressif — [ESP-FAQ 欠压检测阈值范围（2.43–2.80 V，PDF）](https://docs.espressif.com/projects/esp-faq/en/latest/esp-faq-en-master.pdf)
[^22]: BlueGrays — [ESP32 欠压复位排查](https://bluegrays.com/en/blog/esp32-brownout-detector-was-triggered-fix) 与 [线性稳压器对比降压模块](https://bluegrays.com/en/blog/linear-regulator-vs-buck-converter)
[^23]: Vishay — [1N4001–1N4007 数据手册（PDF）](https://www.vishay.com/docs/88503/1n4001.pdf) 与 [Electro-Tech-Online 1N4007 压降实测](https://www.electro-tech-online.com/threads/1n4007-diode.128377/)
[^24]: Energizer — [E92 AAA 碱性电池数据手册（PDF）](https://data.energizer.com/pdfs/E92NA0425.pdf)
[^25]: Vishay — [1N5817–1N5819 肖特基二极管数据手册（PDF）](https://www.vishay.com/docs/88525/1n5817.pdf)
[^26]: 台湾半导体 — [SS14ALH 肖特基数据手册（PDF）](https://services.taiwansemi.com/storage/resources/datasheet/SS14ALH%20SERIES_B2103.pdf) 与 [Panjit SS14-AU 数据手册（PDF）](https://www.panjit.com.tw/upload/datasheet/SS14-AU.pdf)
[^27]: 圆柱形 Ni-MH 规格书 — [AAA 镍氢电池交流内阻参考](https://www.scribd.com/document/398209396/Ni-MH-Cylindrical-Capincrease) 与 [松下 Eneloop 800 mAh AAA 规格](https://shop.baltrade.eu/en/ladowarka-everactive-nc-450-black-4-x-r03-aaa-everactive-800-p15328.html)
[^28]: Pololu — [5V 升降压稳压模块 S9V11F5（#2836）官方规格](https://www.pololu.com/product/2836)
[^29]: Tinkered.ai — [Pololu S9V11F5 接线指南](https://www.tinkered.ai/components/s9v11f5) 与 [Pololu 官方论坛反灌失效排查](https://forum.pololu.com/t/d24v5f5-and-s9v11f5-failure-troubleshooting/16204)
[^30]: 稳压芯片对比参考 — [Pololu S7V7F5](https://www.pololu.com/product/2119/specs)、[Pololu D36V6F5](https://www.pololu.com/product/3792)、[Pololu D24V5F5](https://www.pololu.com/product/2843/specs)、[MPS MP1584](https://www.monolithicpower.com/en/mp1584.html) 与 [LM7805 规格](https://www.orwintech.com/TechnologyDetail/lm7805-voltage-regulator-pinout-application-and-alternative)
[^31]: Arduino Store — [直插电解电容封装尺寸参考](https://store-usa.arduino.cc/products/box-500-electrolytic-capacitors)
[^32]: OmniVision — [OV5640 图像传感器规格书（PDF）](https://cdn.sparkfun.com/datasheets/Sensors/LightImaging/OV5640_datasheet.pdf)
[^33]: Seeed Studio Forum — [XIAO ESP32S3 摄像头连续推流发热实测](https://forum.seeedstudio.com/t/my-xiao-esp32s3-with-camera-attached-is-overheating/276523?page=2)
[^34]: Seeed Studio Forum — [XIAO ESP32S3 Sense 摄像头休眠漏电排查（第 1 页）](https://forum.seeedstudio.com/t/xiao-esp32s3-sense-camera-sleep-current/271258)
[^35]: Seeed Studio Forum — [0x3008 软待机实测（第 2 页）](https://forum.seeedstudio.com/t/xiao-esp32s3-sense-camera-sleep-current/271258?page=2) 与 [espressif/esp32-camera Issue #672](https://github.com/espressif/esp32-camera/issues/672)
[^36]: ProjectsLearner — [ESP32-CAM 帧缓冲与首帧预热指南](https://projectslearner.com/esp32-cam/camera-settings-quality-framesize) 与 [espressif/esp32-camera Issue #357](https://github.com/espressif/esp32-camera/issues/357)
[^37]: TI Link Protocol Guide — [硬件 DBus 传输协议规范](https://merthsoft.com/linkguide/hardware.html)
[^38]: TI-83+ Linkport Breakdown — [Z80 端口 00/03/08 底层控制](https://keshavdeeljur.wordpress.com/2015/09/12/ti-83-linkport-breakdown/) 与 [Arduino Forum TI Link 握手协议](https://forum.arduino.cc/t/diy-ti-89-silverlink-cable/993590)
[^39]: Espressif ESP-IDF — [ESP32-S3 睡眠模式官方文档（Stable）](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/system/sleep_modes.html)
[^40]: Zbotic — [ESP32 深睡唤醒源与 RTC 缓存 BSSID/信道快速重连](https://zbotic.in/esp32-wakeup-sources-gpio-timer-and-touch-triggers-for-deep-sleep/)
[^41]: espressif/arduino-esp32 — [Issue #6089（脱机时 HWCDC 阻塞）](https://github.com/espressif/arduino-esp32/issues/6089) 与 [Issue #6983（关闭串口监视器后卡死）](https://github.com/espressif/arduino-esp32/issues/6983)
[^42]: Texas Instruments KB #37315 — [TI-84 Plus 无法开机官方排障](https://education.ti.com/en/customer-support/knowledge-base/ti-83-84-plus-family/troubleshooting-messages-unexpected-results/37315)、[iFixit 电池触片修复](https://www.ifixit.com/Answers/View/510126/Calculator+won%27t+turn+on) 与 [Reddit OS 恢复（`DEL`/`STAT`）](https://www.reddit.com/r/TI_Calculators/comments/ixt4cj/ti84_plus_os_wont_install_bricked/)
