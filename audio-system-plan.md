# 麦克风阵列语音增强 —— 音频系统侧方案（v0.1，待评审）

> 本文只做方案，不含实现代码，未修改任何仓库内容（文件为新增的独立文档）。
> 读者：项目系统架构师（汇总进总体计划）、算法团队（确认第 6 节待办）、硬件/端侧团队。
> 覆盖范围：算法可行性验证 → 产品化（端侧运行 / 云端注册授权 / 管理后台）中，**属于"音频系统侧"的那一部分**。

## 0. 标注约定与一页结论

**标注约定（全文强制）**

| 标注 | 含义 |
| --- | --- |
| **[已验证]** | 本次挂载的 4 个仓库中可直接查到，附文件路径与行号 |
| **[假设]** | 基于声学/工程经验推断，仓库中无证据，必须实测或算法侧确认 |
| **[待确认]** | 需要算法团队或硬件团队书面确认后才能冻结的契约项 |
| **[估算]** | 由公式推算的数量级，非实测 |

本次未挂载的 5 个仓库（beamformers、beamforming、beamforming_2、Beamforming-for-speech-enhancement、BF-design-with-DL）在本文中**仅作类别定位**（前四者为通用波束成形算法实现类参考，后者为深度学习波束成形设计类参考），不描述其内部实现，也不作为本期依赖。

**一页结论（可直接进总体计划）**

1. 硬件基线明确：ReSpeaker USB 4 Mic Array（XVF3000 方案），4 麦、**16 kHz 固定采样率**、内置 AEC/VAD/DOA/BF/NS；6 通道固件输出「1 路处理音 + 4 路原始麦 + 1 路回采」[已验证：usb README L9-L14、L34-L38]。
2. **第一条硬约束**：算法验证期必须烧录 6 通道固件，并通过 USB 厂商控制口把固件内 AGC / 自适应 BF / NS / AEC 全部旁路 [已验证：tuning.py L19-L61]，否则"改进"无法归因（固件前处理与自研算法相互耦合）。
3. **第二条硬约束**：仿真阵列几何必须与实物几何一致。`odas.cfg` 给出的 4 麦坐标为 ±0.032 m 十字（等效半径 32 mm、相邻弦长 45.25 mm、孔径 64 mm）[已验证：usb `odas.cfg` L58-L92]，这是把 pyroomacoustics 仿真与实采对齐的锚点。
4. **第三条硬约束**：整链只允许一个采样率 16000 Hz，链路内部禁止二次重采样；所有时间量以"采样点 + CLOCK_MONOTONIC 纳秒"双记。
5. 结论级别：阵列形式（4 麦环形）与 16 kHz 采样率**可支撑**远场语音增强的可行性验证；但 64 mm 孔径在 1 kHz 以下的指向性极弱（孔径 < λ/2）[估算]，**低频增强不能指望 DAS/MVDR**，需在算法侧明确"低频靠单通道 NS、中高频靠空间滤波"的分工 [待确认]。
6. 最大的两个未闭环风险：**通道映射未在实机核实**（固件 README 的 ch0/ch1-4/ch5 与 ODAS 配置的 `mapping=(2,3,4,5)` 属于两套编号，见 2.3）、**多设备无法共享时钟**（方案默认单设备单时钟 [假设]）。

---

## 1. 支持的阵列形式与参数空间

### 1.1 三种阵列形式的定位

| 形式 | 麦数 M | 间距 d / 半径 r | 16 kHz 下空间无混叠上限 f_alias = c/(2d) | 优势 | 局限 | 本方案定位 |
| --- | --- | --- | --- | --- | --- | --- |
| 均匀线阵 ULA | 2–8 | d = 20 / 32 / 40 / 60 mm | 8.58 / 5.36 / 4.29 / 2.86 kHz [估算] | 结构简单、TDOA 与 DAS 成熟、波束可解析计算 | 前后（±）镜像模糊；仅 1 维方位；端射方向性能差 | 基线与回归测试的主力形态（易解析、易对比） |
| 均匀圆阵 UCA | 4 / 6 / 8 | r = 32 / 40 / 50 mm | 弦长 45.3 / 40.0 / 38.3 mm → 3.79 / 4.29 / 4.48 kHz [估算] | 360° 无镜像模糊、方位响应各向近似均匀 | 圆心处低频响应差；需环形几何标定 | **实物对齐形态（r = 32 mm, M = 4）**，产品主形态 |
| 差分阵列 DMA | 2（一阶）/ 3（二阶） | d = 8–15 mm（二阶需 d 与 2d 等间距） | 11.4–21.4 kHz [估算] | 小孔径下低频仍有一阶心形/二阶超心形指向；对混响鲁棒 | 白噪声增益（WNG）低、麦克风自噪声被放大、需严格匹配（±0.5 dB 内） | 备选：小尺寸产品/低频补强，需先评估自噪声 |

**取舍建议**

- 一期只做 **UCA(M=4, r=32 mm)** 与 **ULA(M=4, d=40 mm)** 两种；前者对齐实物、后者用于算法消融。差分阵列一期不做产品化，只做纸面评估（WNG 与自噪声需实测麦克风噪声底）[假设]。
- 麦数下限：2 麦只能给出 1 维、且有镜像模糊，不能作为产品下限；**4 麦是性价比拐点**，6/8 麦留给高配（需在总体计划里按成本单列）。
- 阵列孔径带来的物理下限（务必写进对用户的预期管理）：孔径 L → 有效指向性下限约 f_low ≈ c/(2L)。UCA r=32 mm（L=64 mm）对应 ≈ 2.7 kHz；ULA d=40 mm、M=4（L=120 mm）对应 ≈ 1.4 kHz [估算]。**这意味着 300–800 Hz 频段几乎没有空间选择性**，此频段的噪声抑制只能靠单通道统计方法。

### 1.2 参数空间（可直接作为配置项枚举）

| 参数 | 符号 | 推荐值 | 允许范围 | 单位 | 说明 |
| --- | --- | --- | --- | --- | --- |
| 采样率 | fs | 16000 | 16000（唯一）| Hz | 硬件固定 16 kHz [已验证：usb README L14]；产品若需 48 kHz 必须换 UAC2 阵列，属另一形态 |
| 麦数 | M | 4 | 2 / 4 / 6 / 8 | 个 | 算法入口固定 4，>4 走同一契约（n_ch 字段） |
| 阵元间距（ULA）| d | 40 | 20–60 | mm | 上限受 f_alias 约束，下限受低频灵敏度与相位失配约束 |
| 环形半径（UCA）| r | 32 | 30–50 | mm | 32 mm 与实物一致 [已验证：odas.cfg] |
| 阵列孔径 | L | 64（UCA4）/ 120（ULA4）| 40–200 | mm | 决定 f_low |
| 声速 | c | 343 | 331–349 | m/s | 随温度变化；仿真需与实测室温一致 |
| 帧长 | N | 512 | 256 / 512 / 1024 | 采样点 | 512 @16 kHz = 32 ms，频率分辨率 31.25 Hz |
| 帧移 | H | 160 | 128 / 160 / 256 | 采样点 | 10 ms 输出粒度 |
| 目标声源距离 | — | 1.0 | 0.3–3.0 | m | 远场假设在 ≥ 0.5 m 成立；< 0.3 m 需近场模型 [假设] |
| 方位覆盖 | — | 0–360 | 全向 | deg | UCA 全向；ULA 有效 ±60° |
| 俯仰覆盖 | — | 0 | −20–+20 | deg | 阵列共面时俯仰不可分辨，作为先验约束处理 |

### 1.3 几何误差预算（必须写进硬件规格与产线标定）

| 误差项 | 未校准典型值 | 校准后目标 | 对算法的影响 | 处理方式 |
| --- | --- | --- | --- | --- |
| 阵元位置偏差 | ±2 mm | ±0.5 mm | 相位失配 → DOA 偏差、MVDR 零陷偏移 | CAD 标称 + 脉冲法实测修正，写入 calib.json |
| 阵列旋转/朝向偏差 | ±5° | ±1° | DOA 系统性偏置（可整体校正） | 出厂朝向标定，安装朝向作为产品配置项 |
| 通道增益失配 | ±3 dB | ±0.5 dB | 破坏 MVDR/WNG，DAS 波束畸变 | 粉噪/扫频测频响，逐通道 EQ + 增益 |
| 通道相位/延迟失配 | ±0.5 采样 | ±0.05 采样 | 高频波束偏斜 | 分数延迟校正（与 4.2 的 `delay_samples` 对应） |
| 采样时钟偏差 | 20 ppm（器件级）| 单设备内 = 0（同一 ADC 时钟）| 多设备场景 100 s 漂移 32 采样（2 ms）| 单设备免校准；多设备必须软件对齐 [假设] |
| 温度漂移 | — | — | c 变化 0.17%/K → 1 m 距离上约 1.7 mm 等效偏差 | 可忽略，仿真按实测温度设 c |

---

## 2. 采集与同步链路（含 usb_4_mic_array 这类硬件接入）

### 2.1 链路总图

```mermaid
flowchart LR
  subgraph DEV["麦克风阵列设备 XVF3000 · 16 kHz"]
    MIC["4 x MEMS 麦<br/>环形 r=32mm"] --> ADC["ADC / TDM"]
    ADC --> FW["固件处理链<br/>验证期全部旁路"]
    FW --> UAC["UAC 音频流 6ch<br/>ch0 处理音 / ch1-4 原始 / ch5 回采"]
    FW -.-> CTL["USB 厂商控制口<br/>VID 0x2886 PID 0x0018"]
  end
  UAC --> ACQ["采集服务<br/>ALSA/PyAudio 16k x 6ch x int16"]
  ACQ --> STAMP["帧封装 + 时间戳<br/>seq / CLOCK_MONOTONIC"]
  STAMP --> CAL["通道校准<br/>映射 / 增益 / 分数延迟"]
  CAL --> FE["前端<br/>DC / HPF / VAD / DOA"]
  FE --> BF["波束成形 + 后滤波"]
  BF --> OUT["输出<br/>单通道增强音 + 元数据"]
  CTL --> CFG["参数配置器<br/>AGC/AEC/NS/HPF"]
  CFG --> DEV
  CAL --> REC["原始 4ch 落盘<br/>WAV + sidecar JSON"]
```

### 2.2 硬件接入（已验证事实）

| 项 | 事实 | 来源 |
| --- | --- | --- |
| 器件/平台 | ReSpeaker USB 4 Mic Array，XVF3000（README 讨论其 flash 90nm/65nm）| [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L40) |
| 能力 | 4 麦、12 颗 RGB LED、USB、内置 AEC/VAD/DOA/Beamforming/NS | [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L9-L14) |
| 采样率 | 16000 Hz（单值，无 48 kHz 选项）| [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L14) |
| 固件形态 | `1_channel_firmware.bin`＝1 路 ASR 处理音；`6_channels_firmware.bin`＝ch0 处理音、ch1–4 四路原始麦、ch5 播放回采 | [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L34-L38) |
| 固件升级 | USB DFU，`dfu.py --download`，Windows 需 libusb-win32（Zadig），Linux/macOS 免驱 | [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L19-L32)、[dfu.py](file:///workspace/usb_4_mic_array-xzmxofgg/dfu.py#L56-L84) |
| 设备标识 | VID 0x2886 / PID 0x0018 | [tuning.py](file:///workspace/usb_4_mic_array-xzmxofgg/tuning.py#L140) |
| 控制方式 | pyusb vendor ctrl transfer，写 12 字节 payload；读回 int/float（float 为尾数×2^指数）| [tuning.py](file:///workspace/usb_4_mic_array-xzmxofgg/tuning.py#L70-L116) |
| 可读状态 | `DOAANGLE`(0–359)、`VOICEACTIVITY`、`RT60`(0.25–0.9 s)、`SPEECHDETECTED`、`FSBUPDATED`、`AECPATHCHANGE` | [tuning.py](file:///workspace/usb_4_mic_array-xzmxofgg/tuning.py#L19-L61) |
| 可写关键项 | `AGCONOFF`、`FREEZEONOFF`（自适应 BF 冻结）、`STATNOISEONOFF`/`NONSTATNOISEONOFF`、`HPFONOFF`(70/125/180 Hz)、`GAMMA_NS`/`MIN_NS`、`GAMMAVAD_SR` | [tuning.py](file:///workspace/usb_4_mic_array-xzmxofgg/tuning.py#L19-L61) |
| 参考采集代码 | PyAudio，6 通道、16000 Hz、`paInt16`、分块读（默认块 = fs/100） | [test/rms.py](file:///workspace/usb_4_mic_array-xzmxofgg/test/rms.py#L19-L50) |
| 固件变体差异 | README 提到 `6_channels_firmware_6.02dB.bin` / `_12.04dB.bin` 两个增益变体，但仓库内只有 `6_channels_firmware.bin` | [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L96) |

> 由此得出两条工程结论：
> 1. **验证期固件参数基线**（必须在每次实验前由配置器下发并回读确认）：`AGCONOFF=0`、`FREEZEONOFF=1`、`STATNOISEONOFF=0`、`NONSTATNOISEONOFF=0`、`ECHOONOFF=0`、`HPFONOFF=0` [已验证这些开关存在，默认值需逐台回读]。
> 2. 6ch 固件的原始四路是否带固件增益（README 提到的 6.02 dB / 12.04 dB 变体）**必须实测确认**，否则仿真与实采的绝对电平对不上 [待确认]。

### 2.3 通道顺序与几何映射（关键契约风险点）

固件 README 定义的是"固件通道号"，`odas.cfg` 定义的是"声卡通道号 → 几何"，两者不是同一套编号：

- 固件侧：ch0 处理音 / ch1–4 原始麦 / ch5 回采 [已验证]。
- 声卡侧：`nChannels = 6`，`mapping: (2, 3, 4, 5)` 取四路原始麦 [已验证：[odas.cfg](file:///workspace/usb_4_mic_array-xzmxofgg/odas.cfg#L26-L31)]。
- 采集示例侧：6 通道流中取 `channels_mask = [1, 2, 3, 4]`（0-based 交织索引）作为四路原始麦 [已验证：[test/rms.py](file:///workspace/usb_4_mic_array-xzmxofgg/test/rms.py#L68-L69) + [L96-L97](file:///workspace/usb_4_mic_array-xzmxofgg/test/rms.py#L96-L97)] —— 与 ODAS 的 `(2,3,4,5)`（1-based）等价，两处仓库证据互相印证。
- 声卡通道 → 几何（ODAS 配置给出的坐标，单位 m）：Mic2 = (−0.032, 0, 0)、Mic3 = (0, −0.032, 0)、Mic4 = (+0.032, 0, 0)、Mic5 = (0, +0.032, 0) [已验证：[odas.cfg](file:///workspace/usb_4_mic_array-xzmxofgg/odas.cfg#L58-L92)]。

据此，逻辑对应关系为：

| 固件通道 | 声卡通道（推断）| 几何位置 (mm) | 方位角（0°=+x，逆时针）| 本文逻辑通道 |
| --- | --- | --- | --- | --- |
| ch0 处理音 | 1 | — | — | C5（仅监控，不进算法）|
| ch1 原始麦 | 2 | (−32, 0, 0) | 180° | C0 |
| ch2 原始麦 | 3 | (0, −32, 0) | 270° | C1 |
| ch3 原始麦 | 4 | (+32, 0, 0) | 0° | C2 |
| ch4 原始麦 | 5 | (0, +32, 0) | 90° | C3 |
| ch5 回采 | 6 | — | — | C4 |

**[待确认]** 上表的"哪几路是原始麦"已被三处证据印证（固件 README、ODAS `mapping`、`rms.py` 的 `channels_mask`），但**物理朝向仍未闭环**：仓库没有说明哪个阵元对应产品正前方，`DOAANGLE` 也只是"方向取决于编译配置"[已验证：tuning.py L60 原文 "Orientation depends on build configuration"]。因此**必须在实机上用脉冲法确认**（见 2.5），确认前不得冻结任何 DOA 结果符号约定。这是本方案里最容易引发"算法背锅"的接口风险。

### 2.4 时钟、时间戳与同步

| 层级 | 事实/假设 | 影响 | 方案 |
| --- | --- | --- | --- |
| 设备内通道间 | 4 麦共用同一 ADC/TDM 时钟，通道间无采样漂移 **[假设]**（硬件拓扑支持，但仓库未给时钟树）| 若成立：通道间只需固定延迟校准，不需要动态对齐 | 交付前用 1 kHz 正弦 10 min 长录，检查通道间相位是否线性漂移 |
| 设备 ↔ 主机 | UAC 异步端点 + 主机侧重采样，帧到达时间抖动 **[假设]** | 时间戳抖动 → 分帧错位、DOA 抖动 | 以"帧序号 × hop / fs"为逻辑时间主轴，主机 `CLOCK_MONOTONIC` 仅做监控与丢帧检测 |
| 多设备 | 无法共享时钟（各自独立晶振，典型 20 ppm）**[假设]** | 100 s 累积 2 ms（32 采样）漂移，分布式阵列/多设备 AEC 不可行 | 一期只支持**单设备**；多设备若必须，采用周期性 GCC-PHAT 校准 + 重采样纠偏，且写入风险清单 |
| 启动偏移 | 首帧到达时刻不定，进程启动到首帧 10–50 ms **[假设]** | 录音与参考信号（播放）对不齐 | 采集与播放共用一个会话，先播 50 ms 对数扫频做对齐锚点 |

**时间戳规范（写死，不允许实现方自定义）**

- `t_start_ns`：该帧第一个采样在设备侧被采样的时刻，映射到主机 `CLOCK_MONOTONIC`，int64，纳秒。
- `seq`：从 0 开始、逐帧 +1；允许空洞（丢帧），空洞即 `seq` 跳变，消费方必须能处理。
- 逻辑采样时间 = `seq × hop / fs`（秒），作为算法内部唯一时间真值；`t_start_ns` 只用于延迟测量与丢帧诊断。
- 抖动门限：`|t_start_ns − 期望时刻| ≤ 2 ms`，超限打 `TS_JITTER` 告警；连续 10 帧超限视为时钟异常，降级为单通道。

### 2.5 增益与延迟校准流程（可执行）

1. **环境**：低混响房间（RT60 < 0.15 s）或消声箱；声源正对阵列 0°、距离 1.0 m、高度与阵列同平面。
2. **激励**：对数扫频 100 Hz–7.5 kHz、10 s，重复 3 次；再放 30 s 粉噪（−20 dBFS）。
3. **测点**：0°、90°、180°、270° 四个方向各一轮（用于验证映射表与朝向）。
4. **计算**：逐通道 RMS 差 → `gain_db`（相对参考通道 C0）；互相关峰位置 → `delay_samples`（分数延迟，用抛物线插值或相位斜率法）；1/3 倍频程频响差 → `eq_bands`。
5. **判据**：`|gain_db| ≤ 0.5 dB`、`|delay_samples| ≤ 0.05`、映射表与几何一致（0° 方向 C2 最先到，180° 方向 C0 最先到）。
6. **留痕**：`calib.json` 带设备序列号、固件版本、温度湿度、时间戳；校准有效期 12 个月或结构拆装后作废。

---

## 3. 仿真数据与真实采集如何对齐

### 3.1 仿真链路

```mermaid
flowchart LR
  ROOM["ShoeBox<br/>尺寸 / 材质 / 温湿度"] --> RIR["compute_rir()<br/>分数延迟 + 空气吸收"]
  SRC["声源<br/>方位/距离/高度 + 干声"] --> RIR
  ARR["阵列几何<br/>UCA4 r=32mm 或 ULA4 d=40mm"] --> RIR
  RIR --> CONV["多通道卷积<br/>room.simulate()"]
  NOISE["噪声库<br/>babble/music/vehicle"] --> MIX["按 SNR 混合"]
  CONV --> MIX
  MIX --> IMP["失配注入<br/>增益 / 延迟 / 位置 / ppm"]
  IMP --> SIM["仿真集 4ch WAV + 真值 JSON"]
  REAL["实采 4ch WAV"] --> SAME["同一评估脚本"]
  SIM --> SAME
  SAME --> METRIC["STOI / PESQ / SI-SDR / DOA MAE / WER"]
```

### 3.2 仿真能力边界（已验证）

| 能力 | 结论 | 来源 |
| --- | --- | --- |
| 房间建模 | `ShoeBox(p, fs, t0, max_order, sigma2_awgn, sources, mics, materials, temperature, humidity, air_absorption, ray_tracing, use_rand_ism, min_phase)`；**默认 `fs=8000`，必须显式传 16000** | [room.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/room.py#L3043-L3113) |
| 材质库 | 由 `data/materials.json` 载入，`make_materials()` 批量构造 `Material`（吸收/散射系数）| [parameters.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/parameters.py#L380-L408)、[parameters.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/parameters.py#L575-L640) |
| 空气吸收 | `air_absorption=True` + `temperature`/`humidity`，内置倍频程吸收系数表 | [parameters.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/parameters.py#L262-L350) |
| 分数延迟 | 全局 `frac_delay_length=81`、`sinc_lut_granularity=20`，非整采样间距可直接建模 | [parameters.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/parameters.py#L187-L202) |
| 阵列几何 | `linear_2D_array` / `circular_2D_array` / `square_2D_array` / `poisson_2D_array` / `spiral_2D_array`，另有 `MicrophoneArray` 直接收坐标 | [beamforming.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/beamforming.py#L93-L205)、[beamforming.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/beamforming.py#L343) |
| DOA 算法 | MUSIC / NormMUSIC / SRP-PHAT / CSSM / WAVES / TOPS / FRIDA | [doa/__init__.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/doa/__init__.py#L5-L31) |
| 波束成形 | `Beamformer` 基类（麦克风坐标、fs、nfft、滤波器长度、hop），含 delay-and-sum / MVDR / MaxSIR / MaxSNR 类方法 | [beamforming.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/beamforming.py#L571-L623) |
| 指标 | `snr()`、`itakura_saito()`、`pesq()`（需外部二进制）、`sweeping_echo_measure()`；**无 STOI / SI-SDR** | [metrics.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/metrics.py#L146-L246) |
| 同步工具 | `sync.tdoa(signal, reference, interp, phat, fs)` 可做 GCC-PHAT 时延估计（用于对齐/漂移测量，**无漂移注入功能**）| [sync.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/sync.py#L13) |
| 现成示例 | `examples/room_from_rt60.py`（由 RT60 反推材质）、`doa_algorithms.py`、`beamforming_delay_and_sum.py` | 仓库 `examples/` 目录 |
| 噪声库 | 仓库内**未见**成套噪声/语音数据集模块 | — |

### 3.3 对齐清单（仿真 ↔ 真实，逐项对应）

| 维度 | 仿真怎么设 | 真实怎么测 | 对齐判据 |
| --- | --- | --- | --- |
| 房间几何 | `ShoeBox` 尺寸取现场实测（长×宽×高，±5 cm）| 激光测距/卷尺 | 一阶反射到达时间误差 ≤ 1 ms |
| 混响 | `max_order` 8–17 + `materials` 使 RT60 命中目标；可用 `room_from_rt60.py` 反推 | 实采 Schroeder 积分 + 硬件 `RT60` 读数（0.25–0.9 s）交叉验证 [已验证 hardware 提供该只读项] | RT60 相对误差 ≤ 15%；EDT 与 T30 差值 ≤ 20% |
| 材质 | 玻璃/石膏板/地毯/木质/吸音板，取自 `materials.json` | 现场归类 + RT60 校核 | 中频（500 Hz–2 kHz）RT60 命中 |
| 声源 | `SoundSource(signal, fs, position)`，方位 0–360° 步进 5°（72 点）、距离 0.5/1/2/3 m、高 1.2 m | 转台 + 扬声器，同网格 | 方位角以阵列坐标系定义，与 2.3 映射表一致 |
| 声源指向性 | 点源（全向）| 真人/扬声器有指向性 | 高频（> 4 kHz）允许 2–3 dB 偏差 [假设] |
| 噪声 | 外部噪声库按 SNR 加性混合；也可在房间内放噪声源 | 现场录背景噪（空调/风扇/多人 babble）| 长时平均谱差 ≤ 3 dB/倍频程 |
| 时钟 | 按 ppm 逐通道重采样注入（如 20 ppm）| 长录相位漂移测量 | 漂移曲线斜率一致（±20%）|
| 增益 | 逐通道 ±1 dB 随机 + 全局电平归一 | 校准后 `calib.json` | 校准后 `|gain_db| ≤ 0.5 dB` |
| 位置 | 标称坐标 + 随机扰动（σ = 0.5 / 2 mm 两档）| CAD + 脉冲法实测 | 位置误差 ≤ 0.5 mm |
| 自噪声 | 加 `sigma2_awgn` 或录设备本底 | 静音房长录本底（dBFS/Hz）| 本底谱差 ≤ 3 dB |

### 3.4 仿真可信度自检（防止"仿真过乐观"）

- 在同一测试集上分别跑「真实采集」与「仿真」，用**同一**基线算法（如 DAS + 单通道 NS），比较增益量级：若仿真相对提升比真实高出 > 5 个百分点（STOI），说明失配注入不足，须加大增益/位置/混响失配 [假设，阈值待算法侧确认]。
- 固定随机种子与 RIR 缓存（RIR 计算是主要耗时项，缓存后按"房间 ID + 阵列 ID + 方位"索引）。
- 每个仿真条件同时产出「理想条件」与「失配条件」两套，报告必须成对给出。

---

## 4. 算法模块与系统之间的接口契约（可执行定义）

> 本节是算法团队与系统团队之间**唯一有约束力的部分**。字段名、单位、量纲、取值范围一经确认即冻结，变更走 `contract_version`。

### 4.1 全局约定

| 约定项 | 定义 |
| --- | --- |
| 契约版本 | `contract_version = "1.0"`（semver）；主版本不一致直接拒绝启动 |
| 采样率 | `fs = 16000`，全链唯一；发现非 16 kHz 输入 → 报错，禁止隐式重采样 |
| 边界格式 | 采集/落盘边界：`int16` 小端交织（6 通道）；算法边界：`float32` planar，量纲 `[-1.0, 1.0]` |
| 满幅定义 | `0 dBFS = 32768 LSB`；`dBFS = 20·log10(rms/32768)` |
| 通道顺序 | 逻辑 C0–C3 = 原始麦（几何定义见 2.3），C4 = 回采，C5 = 固件处理音（仅监控） |
| 角度定义 | 方位 `az`：0° = +x，逆时针为正，范围 `[-180, 180)`；俯仰 `el`：0° = 水平面，向上为正，`[-90, 90]` |
| 坐标系 | 右手系，x 朝阵列正前方，y 朝左，z 朝上；单位 mm |
| 时间 | 逻辑时间 = `seq × hop / fs`（s）；`t_ns` 一律 int64、纳秒、`CLOCK_MONOTONIC` |
| 增益纪律 | 算法链内部**禁止隐式 AGC**；任何施加的增益必须写回 `gain_db` 字段 |
| 输出电平 | 处理后峰值 ≤ −1 dBFS；长时 RMS 目标 −26 ~ −20 dBFS（供 ASR 前端）|
| 定点纪律 | 若端侧走定点，误差判据见 5.4 |

### 4.2 音频帧契约 `AudioFrame v1`

| 字段 | 类型 | 单位/量纲 | 约束 | 说明 |
| --- | --- | --- | --- | --- |
| `contract_version` | string | — | `"1.0"` | 不匹配拒绝 |
| `stream_id` | string | — | `"micarray0"` | 多设备预留 |
| `seq` | uint64 | 帧计数 | 从 0 单调 +1，允许空洞 | 空洞 = 丢帧 |
| `t_start_ns` | int64 | ns | `CLOCK_MONOTONIC`，抖动 ≤ 2 ms | 帧首采样采集时刻 |
| `fs` | uint32 | Hz | 必须 16000 | |
| `n_ch` | uint16 | 通道 | 4 或 6 | 算法入口固定 4 |
| `n_frames` | uint32 | 采样点/帧 | 512（可 256/1024）| 与 `hop` 共同决定延迟 |
| `hop` | uint32 | 采样点 | 160（可 128/256）| |
| `sample_format` | enum | — | `s16le` / `f32le` | 边界 `s16le` |
| `layout` | enum | — | `interleaved` / `planar` | 边界 `interleaved` |
| `channel_map` | string[6] | — | 见 2.3 | 例如 `["C0","C1","C2","C3","C4","C5"]` |
| `gain_db` | float32 | dB | −24 ~ +24 | 本帧已施加的增益 |
| `calib_id` | string | — | 非空 | 关联 `calib.json` |
| `crc32` | uint32 | — | — | 载荷校验 |

**帧参数推荐**

| 参数 | 推荐 | 可选范围 | 理由 |
| --- | --- | --- | --- |
| 帧长 N | 512（32 ms）| 256 / 512 / 1024 | 31.25 Hz/bin；DOA 需 ≥ 512 才有足够频点；1024 增加延迟且违背准静态假设 [假设] |
| 帧移 H | 160（10 ms）| 128 / 160 / 256 | 10 ms 输出粒度，兼顾延迟与平滑 |
| 窗函数 | 分析/合成 sqrt-Hann（等价 Hann 的 WOLA）| Hann / Hamming | 满足 COLA |
| 补零 | 0 | 0–512 | DOA 可用 1024 补零提升峰定位精度 |
| 帧对齐 | 全局 hop 网格，`seq*H` | — | 保证离线/实时可复现 |

### 4.3 DOA / 空间信息契约 `DoaResult v1`

| 字段 | 类型 | 单位 | 约束 | 说明 |
| --- | --- | --- | --- | --- |
| `seq` | uint64 | — | 与 `AudioFrame.seq` 对齐 | 帧级同步 |
| `t_ns` | int64 | ns | — | 结果生效时刻 |
| `az_deg` | float32 | deg | `[-180, 180)` | 0° = +x，逆时针 |
| `el_deg` | float32 | deg | `[-90, 90]`，共面阵固定 0 | |
| `conf` | float32 | 无量纲 [0,1] | — | 定义须算法侧给出（如峰值/次峰比归一） **[待确认]** |
| `valid` | bool | — | `conf < 阈值` 时 false | false 时下游回退单通道 |
| `method` | enum | — | `srp_phat` / `music` / `gcc_phat` / `fusion` | |
| `grid_step_deg` | float32 | deg | 5（建议）| 搜索网格步长 |
| `latency_ms` | float32 | ms | ≤ 32 | 该次估计的算法延迟 |

### 4.4 校准文件契约 `calib.json v1`

```json
{
  "contract_version": "1.0",
  "calib_id": "SN20261218-0001",
  "device": {"model": "respeaker-usb-4mic", "fw": "6ch", "vid": "0x2886", "pid": "0x0018"},
  "fs": 16000,
  "geometry": {
    "type": "uca",
    "unit": "mm",
    "mics": [[-32,0,0],[0,-32,0],[32,0,0],[0,32,0]],
    "axis": {"x": "front", "y": "left", "z": "up"}
  },
  "channels": [
    {"ch": "C0", "gain_db": 0.00, "delay_samples": 0.000,
     "eq_bands": [{"f_hz": 125, "gain_db": 0.0}, {"f_hz": 1000, "gain_db": 0.0}]},
    {"ch": "C1", "gain_db": -0.42, "delay_samples": 0.021, "eq_bands": []},
    {"ch": "C2", "gain_db": 0.18, "delay_samples": -0.011, "eq_bands": []},
    {"ch": "C3", "gain_db": 0.55, "delay_samples": 0.007, "eq_bands": []}
  ],
  "env": {"temp_c": 23.5, "rh_pct": 45},
  "valid": {"from": "2026-12-18T10:00:00+08:00", "until": "2027-12-18T10:00:00+08:00"}
}
```

约束：`|gain_db| ≤ 12`、`|delay_samples| ≤ 0.5`（超出判为硬件异常）、`eq_bands` 覆盖 100 Hz–7.5 kHz 且 ≤ 1/3 倍频程密度；`calib_id` 必须与 `AudioFrame.calib_id` 一致，否则拒绝处理。

### 4.5 处理管线分段与职责边界

| 段 | 输入 → 输出 | 系统侧职责 | 算法侧职责 |
| --- | --- | --- | --- |
| S1 采集 | 6ch int16 → `AudioFrame` | 通道映射、时间戳、丢帧标记 | 无 |
| S2 校准 | `AudioFrame` → 已校准 4ch float32 | 施加 `gain_db`/`delay_samples`/`eq_bands` | 提供期望的校准语义与容差 |
| S3 前端 | 4ch → VAD/DOA/噪声统计 | DC、HPF、帧调度 | VAD 与 DOA 算法、置信度定义 |
| S4 空间滤波 | 4ch + DOA → 单通道 | 缓冲与延迟管理 | BF 算法（DAS/MVDR/GSC/后滤波） |
| S5 后处理 | 单通道 → 输出 | 电平归一、限幅、落盘/推送 | 单通道 NS/去混响 |
| S6 元数据 | 各段 → 事件总线 | 事件格式与持久化 | 关键中间量（`conf`、SNR 估计）|

### 4.6 一次处理的时序

```mermaid
sequenceDiagram
  participant ACQ as 采集 S1
  participant CAL as 校准 S2
  participant FE as 前端 S3
  participant BF as 空间滤波 S4
  participant PP as 后处理 S5
  ACQ->>ACQ: 读 512 采样点 x 6 通道 int16
  ACQ->>CAL: AudioFrame{seq, t_start_ns, gain_db, calib_id}
  CAL->>FE: 已校准 4ch float32
  FE->>BF: 4ch + DoaResult{az, el, conf, valid}
  BF->>PP: 单通道增强信号
  PP->>PP: 峰值归一至 -1 dBFS / RMS 目标
  PP-->>ACQ: 输出帧 + 元数据（同一 seq 回执）
  Note over ACQ,PP: 端到端预算：采集 20ms + 帧长 32ms + 算法 8ms + 输出 10ms ≈ 70ms
```

### 4.7 错误码与降级策略（必须实现，禁止静默失败）

| 码 | 触发条件 | 降级行为 |
| --- | --- | --- |
| `E_CONTRACT` | `contract_version` 主版本不符 | 拒绝启动 |
| `E_FS` | `fs != 16000` | 拒绝启动（不重采样）|
| `E_CHMAP` | `n_ch != 4/6` 或 `channel_map` 不匹配 `calib_id` | 降级单通道 + `NS` |
| `E_CALIB` | `calib.json` 缺失/过期/设备序列号不符 | 降级单通道 + 告警 |
| `W_TS_JITTER` | `t_start_ns` 抖动 > 2 ms | 继续，标记该帧时间戳不可信 |
| `W_DOA_LOWCONF` | `conf < 阈值` 或 `valid=false` | 保持上一 DOA（≤ 500 ms），超时后回退 DAS 正前方或单通道 |
| `E_OVERRUN` | `seq` 空洞 | 用 `seq` 重建时间轴，BF 权重复位（避免历史样本错位）|

---

## 5. 测试与评估环境，以及端侧部署形态约束

### 5.1 环境搭建清单

| 类别 | 条目 | 规格要求 | 用途 |
| --- | --- | --- | --- |
| 声学环境 | 低混响间/消声箱 | RT60 < 0.15 s，本底 < 30 dBA | 校准、单元测试、DOA 绝对精度 |
| 声学环境 | 会议室 / 客厅 | RT60 0.3–0.6 s，尺寸实测 | 主评估场景 |
| 声学环境 | 车载或小空间 | 1.4 × 1.2 × 1.2 m 级 | 近场与强反射鲁棒性 |
| 机械 | 转台 | 角度精度 ≤ 1°，步进 5°，承载阵列 | 方位扫描 |
| 机械 | 支架/云台 | 阵列高度 1.0–1.5 m 可调 | 与嘴高对齐 |
| 声源 | 扬声器 + 功放 | 100 Hz–8 kHz ±3 dB，THD < 1% | 扫频/粉噪/语音回放 |
| 声源 | 标准声源/声级计 | 94 dB SPL @ 1 kHz 校准 | 绝对声压级（SPL→dBFS 映射）|
| 量具 | 激光测距/卡尺 | ±0.5 mm | 几何与距离测量 |
| 采集 | 被测阵列（多台） | 同型号 ≥ 3 台，固件版本登记 | 批次一致性 |
| 采集 | 参考麦（全指向） | 校准过的测量麦 | 参考信号与 SNR 计算 |
| 环境监测 | 温湿度计 | ±0.5 ℃ / ±5% RH | 空气吸收与声速 |
| 主机 | Linux x86 | ALSA、Python 3.10+、numpy/scipy | 采集与仿真 |
| 软件 | pyroomacoustics | 本仓库版本 | 仿真、DOA 基线、指标 |
| 软件 | BeamformIt | cmake + libsndfile 编译 | 多通道基线（GCC-PHAT + filter&sum）|
| 软件 | MATLAB（可选）| — | Sound_Localization_Algorithms 为 `.m` 脚本，且其 SRP-PHAT / GCC-PHAT 目录**仅有 README、无实现代码** [已验证] |
| 软件 | 指标库 | `pystoi`、`pesq`、`si-sdr` 等外部包 | pyroomacoustics 仅内置 `snr`/`itakura_saito`/`pesq` 包装，无 STOI/SI-SDR [已验证] |

### 5.2 测试矩阵

| 维度 | 取值 | 规模（建议）|
| --- | --- | --- |
| 阵列 | UCA4 r=32（实物）、ULA4 d=40（仿真）、UCA6 r=40（可选）| 2–3 |
| 方位 | 0–360° 步进 15°（24 点）；精细档 5°（72 点，仅 DOA）| 24 / 72 |
| 距离 | 0.5 / 1 / 2 / 3 m | 4 |
| SNR | −5 / 0 / 5 / 10 / 20 dB | 5 |
| RT60 | 0.2 / 0.4 / 0.6 s | 3 |
| 干扰 | 无 / 同向 / 60° 偏离 / 对称双侧 | 4 |
| 失配 | 理想 / 位置 ±0.5 mm / 位置 ±2 mm + 增益 ±1 dB / 20 ppm 时钟 | 4 |
| 说话人 | ≥ 10 人（男女各半）、≥ 5 种语言口音 | 10 |

全组合约 3×24×4×5×3×4×4 ≈ 6.9 万条（不含说话人维度，叠加 10 位说话人约 69 万条），不可全跑。**分层策略**：基线层（每维取 3 个代表值，约 300 条）+ 全量层（仅对入围算法跑，按维度分组抽样 3000 条）+ 定向层（失败样例复现）。

### 5.3 指标与门槛（建议值，需算法侧确认）

| 指标 | 定义/量纲 | 工具 | 建议门槛（相对基线 DAS）| 标注 |
| --- | --- | --- | --- | --- |
| STOI / ESTOI | 无量纲 0–1 | `pystoi` | +0.03 绝对提升 | 建议 |
| PESQ-WB | −0.5–4.5（16 kHz WB）| `pesq` | +0.2 | 建议 |
| SI-SDR | dB | 外部实现 | +1.5 dB | 建议 |
| WER | %（接 ASR）| 现成 ASR | 相对下降 ≥ 10% | 建议 |
| DOA MAE | deg | 自研脚本 | ≤ 10°（SNR ≥ 5 dB，RT60 ≤ 0.4 s）| 建议 |
| DOA 命中率 | ±10° 内占比 | 同上 | ≥ 85% | 建议 |
| 白噪声增益 WNG | dB | 由权重向量算 | 记录，不设门槛 | 需实测 |
| 阵列增益 | dB（输出 SNR − 单通道 SNR）| 自研 | ≥ 4 dB（SNR 0 dB，RT60 0.4 s）| 建议 |
| 算法延迟 | ms | 打点 | ≤ 40 ms | 契约 |
| 端到端延迟 | ms | 打点 | ≤ 100 ms | 契约 |
| RTF | 处理时长/音频时长 | 打点 | ≤ 0.25（端侧目标机）| 建议 |

**四级评估流程**

```mermaid
flowchart TD
  L1["L1 纯仿真：RIR + 干声 + 噪声"] -->|"过门槛"| L2["L2 半实物：实测 RIR 卷积 + 实测噪声"]
  L2 -->|"过门槛"| L3["L3 实物回放：转台 + 扬声器，固定说话人"]
  L3 -->|"过门槛"| L4["L4 真人现场：多说话人、走动、真实背景"]
```

### 5.4 端侧部署形态与资源约束

| 形态 | 硬件假设 | 可承载算法 | 典型场景 | 约束要点 |
| --- | --- | --- | --- | --- |
| A：USB 阵列 + 主机 | x86/ARM 主机，算力充足 | 全套（SRP-PHAT + MVDR + DL 后滤波）| 一期可行性验证、PC 端产品 | 无算力压力，重点是延迟与 USB 缓冲 |
| B：嵌入式 SoC | 4×Cortex-A53/A55 @1.2–1.8 GHz，1–2 GB DDR，Linux | 4ch STFT + DAS/MVDR + 单通道 NS；轻量 DOA | 智能音箱、会议终端 | 单核占用、内存带宽、DVFS 一致性 |
| C：DSP/MCU | Cortex-M7 @480 MHz，512 KB–1 MB SRAM，定点 | 固定波束 + 单通道 NS，不做自适应 DOA | 低成本模组、耳机/车载麦 | 必须定点；禁动态分配内存 |
| D：硬件 BF + 端侧后处理 | XVF3000 类器件（固件 BF/NS/DOA）+ 轻量 MCU | 固件 BF 输出 + 端侧后滤波 | 最低成本形态 | 固件黑盒，需实测其 BF 特性与延迟 [假设] |

**资源预算（形态 B 为目标机，形态 C 为下限；均为 [估算]，需原型实测）**

| 资源 | 4ch / 16 kHz / N=512 / H=160 预算 | 说明 |
| --- | --- | --- |
| STFT/ISTFT | ≈ 4 MFLOP/s | 4 通道 × 100 帧/s × 512 点实数 FFT |
| SRP-PHAT DOA（72 方位）| ≈ 11 M 复乘/s | 6 个麦对 × 257 bin × 72 候选 × 100 帧/s；360 方位则为 55 M，故建议 72 + 抛物线细化 |
| MVDR 权重 | ≈ 2 M 复乘/s | 4×4 Hermitian 求逆/帧 + 权重施加 |
| 单通道后滤波 | ≈ 2 MFLOP/s | 谱增益 + 平滑 |
| **合计算力** | **≤ 30 MMAC/s**，A53 单核占用 ≤ 8%（@1.5 GHz）| 不含 DL；若引入 DL 后滤波，按模型 FLOPs 另加，建议 ≤ 200 MMAC/s |
| 内存 | 常驻 ≤ 8 MB（含 1 s 多通道环形缓冲 256 KB、谱缓存、校准表）；栈 ≤ 64 KB；DL 模型 ≤ 5 MB | 禁运行期 malloc；预分配池 |
| 功耗 | BF 部分 ≤ 80 mW（SoC 域内 [估算]）；整机目标 ≤ 2 W；形态 C ≤ 30 mW | 需实测 DVFS 下的实际值 |
| 算法延迟 | ≤ 40 ms（帧长 32 ms + 算法 ≤ 8 ms）| 不含采集缓冲 |
| 端到端延迟 | ≤ 100 ms（采集 20 + 帧 32 + 算法 8 + 输出 10 ≈ 70 ms，留 30 ms 余量）| 语音交互体验上限约 150 ms [假设] |
| 抖动/丢帧 | 抖动 ≤ 10 ms；丢帧率 < 0.1%（10 min）| ALSA period 与调度优先级需固定 |
| 定点化 | Q15/Q31；定点 vs 浮点 STOI 下降 ≤ 0.01、PESQ 下降 ≤ 0.1 | 形态 C 强制；形态 B 可选 |
| 采样率 | 固定 16000，端侧禁止重采样 | 与 4.1 一致 |

**部署形态边界（写进总体计划的产品决策）**

- 形态 D（固件 BF）虽成本最低，但固件 BF 为黑盒，**无法做算法可解释的消融**，因此只能作为"产品降本形态"，不能作为"算法验证形态"。
- 一期可行性验证必须落在形态 A（USB 阵列 + 主机），把算法结论与硬件解耦；二期内核移植到形态 B；形态 C/D 属于成本工程，不承担算法风险。

---

## 6. 需要算法侧配合的点

### 6.1 职责边界（先对齐，再谈排期）

- **音频系统侧负责**：采集与时间戳、通道映射、校准（增益/延迟/几何）、仿真与实采工具链、接口契约实现、评估平台、端侧集成与资源测量、授权与后台联动的接入点。
- **算法侧负责**：VAD、DOA、空间滤波（DAS/MVDR/GSC 及其自适应）、单通道后滤波、参数自适应策略、置信度定义、定点化方案。
- **共同负责**：指标口径与门槛、失败样例归因、降级策略。

### 6.2 待办清单（需算法团队逐项确认，含验收标准）

| 编号 | 事项 | 为什么必须现在定 | 交付物 | 验收标准 | 优先级 |
| --- | --- | --- | --- | --- | --- |
| A1 | 确认通道映射与阵列几何（2.3 表）| 决定 DOA 符号与所有空间滤波的正确性，错了全盘错 | 实机脉冲法报告（含波形与峰位）| 四个方向均与映射表一致，误差 ≤ 1 采样 | P0 |
| A2 | 确认帧长 512 / hop 160 / sqrt-Hann / 补零 0 | 影响延迟、频点、与离线一致性 | 书面确认 + 一份参数表 | 与第 4.2 节一致或给出替代方案与理由 | P0 |
| A3 | 确认 `DoaResult.conf` 的定义与阈值 | 下游降级完全依赖它 | 公式/伪代码 + 阈值 | 在 RT60 0.4 s、SNR 5 dB 下误触发率 ≤ 5% | P0 |
| A4 | 确认算法延迟预算拆分（DOA / BF / 后滤波）| 端到端 100 ms 是产品硬约束 | 延迟表（ms，逐模块）| 合计 ≤ 40 ms，且实测与声明偏差 ≤ 20% | P0 |
| A5 | 确认 `calib.json` 语义与容差（4.4）| 校准是仿真/实采对齐的前提 | 对 schema 的书面确认或修订 | 算法侧能直接消费该文件且无需额外转换 | P1 |
| A6 | 确认指标口径与门槛（5.3 全部"建议"项）| 否则评估结论无法被认可 | 指标清单 + 门槛 + 统计口径（均值/中位数/置信区间）| 双方签字 | P1 |
| A7 | 确认基线定义（DAS 单通道输出 vs BeamformIt vs 固件 BF）| 没有基线就没有"提升" | 基线实现与结果包 | 基线可一键复现（固定种子） | P1 |
| A8 | 提供仿真脚本与本底噪声建模方式 | 防止仿真过乐观（3.4）| 脚本 + RIR 缓存 + 本底谱 | 他人机器上可复现同一 STOI（±0.005） | P1 |
| A9 | 确认定点化方案与误差容忍 | 形态 C 的可行性与成本 | 定点设计说明 + 对比数据 | 定点 vs 浮点：STOI 降 ≤ 0.01、PESQ 降 ≤ 0.1，无溢出 | P2 |
| A10 | 确认降级与失败模式（4.7 全部）| 产品稳定性底线 | 状态机说明 | 每类错误码有对应可观测行为 | P1 |
| A11 | 确认低频策略（< 1 kHz 无空间选择性）| 决定"阵列增强"能做到什么 | 频段分工说明 | 给出 300–800 Hz 的预期收益（STOI 分段）| P1 |
| A12 | 确认算法包的交付形态与授权埋点（`.so` / AAR / ONNX / 源码）| 与云端注册授权、管理后台联动的前提 | 接口说明 + 埋点位置 | 授权校验不阻塞音频线程，离线宽限期行为明确 | P2 |

### 6.3 风险清单

| 风险 | 触发条件 | 影响 | 缓解 |
| --- | --- | --- | --- |
| 通道映射/物理朝向错误 | 2.3 的几何朝向与实机不一致 | DOA 全反、BF 抵消而非增强 | A1 先做；所有结果先过脉冲法自检 |
| 固件前处理未真正旁路 | 参数写入失败或固件忽略 | 改进不可归因、指标虚高 | 每次实验前回读参数并留痕；用"固件处理音 vs 自研输出"双路对比 |
| 仿真过乐观 | 失配注入不足 | 实采收益远低于报告 | 3.4 自检 + L2 半实物必过 |
| 低频预期落空 | 孔径 < λ/2 | 用户感知"没变好" | A11 频段分工 + 分段指标 |
| 端侧资源超预算 | 引入 DL 或 360 方位 DOA | 形态 B 跑不动 | 预算表 5.4 作为设计输入；DOA 用 72 方位 |
| 多设备/多阵列需求 | 产品要求分布式拾音 | 时钟无法共享 | 一期明确"单设备"，多设备单独立项 |
| 固件变体增益差异 | 6.02 dB / 12.04 dB 变体混用 | 绝对电平与仿真不一致 | 每台设备登记固件与增益变体，进 `calib.json` |

---

## 附录 A：已验证事实清单（便于架构师复核）

| # | 事实 | 位置 |
| --- | --- | --- |
| A1 | 4 麦、USB、内置 AEC/VAD/DOA/BF/NS、16000 Hz | [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L9-L14) |
| A2 | 1ch / 6ch 固件的通道含义 | [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L34-L38) |
| A3 | XVF3000 flash 代际与 DFU 兼容性 | [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L40-L50) |
| A4 | 可调参数全集（AGC/AEC/NS/HPF/VAD/DOA，含范围与默认值说明）| [tuning.py](file:///workspace/usb_4_mic_array-xzmxofgg/tuning.py#L19-L61) |
| A5 | USB 厂商控制口读写实现（含 float 尾数/指数编码）| [tuning.py](file:///workspace/usb_4_mic_array-xzmxofgg/tuning.py#L70-L132) |
| A6 | VID 0x2886 / PID 0x0018 | [tuning.py](file:///workspace/usb_4_mic_array-xzmxofgg/tuning.py#L140) |
| A7 | 采集示例：6ch / 16 kHz / paInt16 / 块大小 fs/100；原始麦取 0-based 索引 1–4 | [test/rms.py](file:///workspace/usb_4_mic_array-xzmxofgg/test/rms.py#L19-L50)、[test/rms.py](file:///workspace/usb_4_mic_array-xzmxofgg/test/rms.py#L68-L69) |
| A8 | 4 麦几何 ±0.032 m、mapping=(2,3,4,5)、fs=16000、hop=128 | [odas.cfg](file:///workspace/usb_4_mic_array-xzmxofgg/odas.cfg#L9-L92) |
| A9 | BeamformIt 为 filter&sum、GCC-PHAT 求 TDOA、对通道数/拓扑假设极少 | [README.md](file:///workspace/BeamformIt-tawrfxdn/README.md#L7-L9)、[tdoa.cc](file:///workspace/BeamformIt-tawrfxdn/src/tdoa.cc#L1451-L1462) |
| A10 | BeamformIt 关键默认值：window_size 500、scroll_size 250、delays_margin 30 ms、do_compute_skew 0 | [README.md](file:///workspace/BeamformIt-tawrfxdn/README.md#L92-L130) |
| A11 | BeamformIt 为文件级批处理（输入 wav/sph，输出 sph + `.del`/`.weat`/`.ovl` 等）| [README.md](file:///workspace/BeamformIt-tawrfxdn/README.md#L136-L164) |
| A12 | BeamformIt 上限 128 通道（`MAXNUMCH`）| [global.h](file:///workspace/BeamformIt-tawrfxdn/includes/global.h#L20) |
| A13 | pyroomacoustics `ShoeBox` 参数全集，默认 `fs=8000` | [room.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/room.py#L3043-L3113) |
| A14 | 材质库与 `make_materials()` | [parameters.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/parameters.py#L380-L408)、[parameters.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/parameters.py#L575-L640) |
| A15 | 空气吸收系数表（温湿度相关）| [parameters.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/parameters.py#L262-L350) |
| A16 | 分数延迟全局参数 | [parameters.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/parameters.py#L187-L202) |
| A17 | 阵列构造函数（linear/circular/square/poisson/spiral）| [beamforming.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/beamforming.py#L93-L205) |
| A18 | `Beamformer` 基类参数 | [beamforming.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/beamforming.py#L571-L623) |
| A19 | DOA 算法集合 | [doa/__init__.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/doa/__init__.py#L5-L31) |
| A20 | 指标仅有 `snr`/`itakura_saito`/`pesq` 包装/`sweeping_echo_measure` | [metrics.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/metrics.py#L146-L246) |
| A21 | `sync.tdoa` 存在，用于 GCC-PHAT 时延估计（无漂移注入）| [sync.py](file:///workspace/pyroomacoustics-e9ogka92/pyroomacoustics/sync.py#L13-L38) |
| A22 | Sound_Localization_Algorithms 覆盖 Beamforming/MUSIC/ESPRIT/MVDR/GCC-PHAT/SRP-PHAT，但 SRP-PHAT 与 GCC-PHAT 目录仅含 README | [README.md](file:///workspace/Sound_Localization_Algorithms-q3z5mrxx/README.md#L9-L15) |

## 附录 B：假设与验证方法

| # | 假设 | 若不成立的后果 | 验证方法 | 时机 |
| --- | --- | --- | --- | --- |
| B1 | 单设备 4 通道共用同一 ADC 时钟，通道间无漂移 | 需动态对齐，端侧复杂度上升 | 1 kHz 正弦长录 10 min，检查通道相位斜率 | 一期首周 |
| B2 | USB 异步传输导致主机侧时间戳抖动 10–50 ms | 分帧错位 | 采集 10 min，统计 `t_start_ns` 与 `seq*hop/fs` 偏差 | 一期首周 |
| B3 | 6ch 固件原始四路未施加额外增益（或变体可识别）| 仿真绝对电平与实采不符 | 标准声级计 94 dB SPL，比较两路 RMS | 一期首周 |
| B4 | 固件参数可全部可靠旁路 | 算法改进不可归因 | 写后回读 + 对比"AEC/NS 开/关"输出差异 | 一期首周 |
| B5 | 通道映射与 2.3 推断一致 | DOA 全反 | 脉冲法（见 A1） | P0，先做 |
| B6 | 远场假设在 0.5 m 以上成立 | 近场需球面波模型 | 0.3/0.5 m 对比 DAS 与近场模型差异 | 一期 |
| B7 | 20 ppm 时钟偏差为多设备典型值 | 多设备方案评估失真 | 晶振规格书 + 实测漂移 | 多设备立项时 |
| B8 | 端侧 A53 单核占用 ≤ 8% 可达 | 形态 B 需降规格或加 NPU | 原型实测 RTF 与 CPU 占用 | 二期 |
| B9 | 用户可接受端到端 ≤ 100 ms | 需改帧长/hop，牵动契约 | 主观听测 + 交互测试 | 二期 |

## 附录 C：待冻结的开放问题（提交总体计划）

1. 产品采样率是否确定 16 kHz？若坚持 48 kHz，需更换 UAC2 阵列，本文 2.3 的通道契约、5.4 的预算均需重做。
2. 是否需要多阵列/分布式拾音？若需要，时钟同步需单独立项（本文仅覆盖单设备）。
3. 是否引入深度学习后滤波？这直接决定形态 C 是否可行、授权埋点是否需要在线校验。
4. ASR 是否在同一端侧进程内？决定输出电平目标（−26 ~ −20 dBFS）与是否共享 VAD。
5. 云端注册授权与管理后台的校验点（启动一次 / 周期心跳 / 每次会话），需要与算法包交付形态（A12）一并确定。
