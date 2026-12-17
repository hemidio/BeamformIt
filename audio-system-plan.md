# 麦克风阵列语音增强 —— 音频系统侧方案（v0.7：通用层 + 实例层）

> 本文只做方案，不含实现代码，未修改任何仓库内容（文件为新增的独立文档）。
> 读者：项目系统架构师（汇总进总体计划）、算法团队（确认第 7 节待办）、硬件/端侧团队。
> 覆盖范围：算法可行性验证 → 产品化（端侧运行 / 云端注册授权 / 管理后台）中，**属于"音频系统侧"的那一部分**。
> **v0.2 结构变更**：v0.1 把「ReSpeaker 4 麦 / 16 kHz / 64 mm 孔径」当成了全局基线，方向有偏差。v0.2 改为两层——**第 1 章通用层**（与具体硬件无关的阵列 schema、参数空间、模块参数化方式）与**第 2 章实例层**（该硬件降级为参考 profile `R1`，其 6 通道固件、16 kHz、64 mm 孔径等仅在 R1 内生效）。逐节"仍成立 / 降级为 profile 约束 / 推翻重做"的判定见同目录 [revision-note.md](./revision-note.md)。
> **v0.3 一致性修正**：按系统架构师一致性审计修 5 项（仓库范围表述、schema 补 4 类字段、能力矩阵三格与公式矛盾、V12 无效负向用例、版本号），详见同目录 [consistency-fix-note.md](./consistency-fix-note.md)。`ASD` schema 随之升版 `asd/1.0 → asd/1.1`（纯增量）。
> **v0.4 审计闭合**：按 `plan-drift-audit.md` 逐条回写 D-01/D-09/D-10/D-11/D-12/D-13/D-14/D-15/D-19/D-26/D-28/D-29/D-32/D-35。**最重要一条：`ASD v1` 已由总纲的 `MAD v1` 取代，本文不再维护生效 schema**（§1.2 降为历史溯源，规范性引用一律指向 MAD，映射表见 1.2.5）。逐条闭合状态见同目录 [audit-closure-note.md](./audit-closure-note.md)。
> **v0.5 二轮复审修正**：统一 `L_algo` = 32 ms（仅帧长，40 ms 降为上限门槛）；删除 3 处已失效的仓库接入状态表述（9 仓已全接入）；算力引用改为现行值（DS 5.28 / DOA 4.15 / `R1` 9.42 / GSC 8.98 / GSC+DOA 13.12 MMAC/s，与总纲 v2.8 一致）；V07/V08 与 1.3.1/1.3.3 的 DMA 按 C-04 统一为 **M=3、d=10 mm（`d_max`=20 mm）**。详见同目录 [second-review-fix-note.md](./second-review-fix-note.md)。
> **v0.6 三轮复审收口（只收口不加内容）**：① D-01 只认 `MAD v1` 为生效 schema：全文生效段落的旧 schema 前缀与旧错误码 `E_*` 已全部替换为 MAD 版，旧 schema 名只出现在 §1.2 历史溯源与 1.2.5 映射表；② D-02 频段量统一为 `limits.f_dir_hz`(#43)/`limits.f_gate_hz`(#44)/`limits.f_usable_hi_hz`(#45)，旧名对照只在 5.1 一行别名注；③ D-05 只认 `DoaResult v1.1`（增 `range_m`/`model`，v1.0 仅历史）；④ D-27 电平统一 dBov 并给换算式与来源；⑤ N-02 的 R14/R15 分别落到总纲 `V20`/`V21`；⑥ 3 处撞禁词表述改写。详见同目录 [third-review-fix-note.md](./third-review-fix-note.md)。
> **v0.7 二项裁决收口**：① `DoaResult v1.1` 字段表纳入 **`candidates[]?`（可选）**，语义为候选方位与分数，本方案不消费但须透传或留空，**不升 1.2**；② GSC 采纳总纲 v2.8 裁决——**13.54 作废**（`κ_beam` 重复计量），现行值为 GSC 8.98 / GSC+DOA 13.12。详见同目录 [pre-fourth-review-close-note.md](./pre-fourth-review-close-note.md)。

## 0. 标注约定、双层结构与一页结论

### 0.1 标注约定（全文强制）

| 标注 | 含义 |
| --- | --- |
| **[已验证]** | 项目**已接入的 9 个仓库**中，本文**直接核对过**的 4 个（usb_4_mic_array、pyroomacoustics、BeamformIt、Sound_Localization_Algorithms）内可直接查到，附文件路径与行号；其余 5 仓的结论引用 `00-repo-analysis.md` §7，不套用本标注 |
| **[假设]** | 基于声学/工程经验推断，仓库中无证据，必须实测或算法侧确认 |
| **[待确认]** | 需要算法团队或硬件团队书面确认后才能冻结的契约项 |
| **[估算]** | 由工程经验或近似公式推算的**数量级**，非精确、非实测 |
| **[派生]** | **纯几何/公式结果**，输入确定后可精确复算（如 `2r·sin(π/M)`、`c/(2L)`）；与 [估算] 的区别是前者可逐位核对 |
| **[R1]** | **仅**对参考 profile `R1`（ReSpeaker USB 4 Mic Array / XVF3000）成立，换硬件即失效，不得上升为通用结论 |

**仓库范围（D-09 收口）**：项目**已接入 9 个仓库**；本文**逐行取证**的是其中 4 个（`usb_4_mic_array`、`pyroomacoustics`、`BeamformIt`、`Sound_Localization_Algorithms`）。其余 5 仓（`beamformers`、`beamforming`、`beamforming_2`、`Beamforming-for-speech-enhancement`、`BF-design-with-DL`）的逐仓分析与许可结论以 `00-repo-analysis.md` §7 与 `overall-plan.md` §10.1.1 为准——**本文只引用其结论、不重复其分析过程**（分析过程见 `00-repo-analysis.md` §7），且本文不作任何"依赖与否"的范围承诺。其中 `beamformers`（MIT 许可，**MVDR 对标基线**）与 `beamforming_2`（**DMA 主线公式来源**）是通用层的对标与公式依据，1.3.1 的 DMA 参数空间与 1.4 的 MVDR 可用性判定须与二者一致。

### 0.2 双层结构（本文的组织原则）

| 层 | 放什么 | 换硬件时要改什么 | 本文位置 |
| --- | --- | --- | --- |
| **通用层** | 阵列描述 schema、几何/采样率参数空间、能力矩阵、模块参数化方式、接口契约、评估与验收方法 | **不改代码**，只换一份 profile | 第 1 章、第 5 章、第 6 章 |
| **实例层** | 一份产品 profile：几何取值、麦数、采样率、通道映射、固件行为、标定结果、物理上限 | 新增/替换 profile 文件 | 第 2 章（`R1`） |

**判据（写作与评审时强制执行）**：凡出现"因为本设备是 4 麦 / 16 kHz / 64 mm 孔径，所以……"的结论，必须写在 profile 内并标 [R1]；通用层只允许出现"给定 M、d 或 r、孔径 L、fs 时……"这类条件式结论。

### 0.3 一页结论（可直接进总体计划）

1. **通用层的边界由三个无量纲量决定**：归一化间距 `d/λ`（决定空间混叠上限 f_alias = c/(2d)）、归一化孔径 `L/λ`（决定指向性下限 f_dir ≈ c/(2L)）、每通道信噪比与失配量（决定 MVDR 类算法的可用性）。任何"某阵列能做/不能做"的判断都应落到这三个量上，而不是落到某个具体产品。
2. **参考 profile `R1` 是一组"已核实的硬件参数"**：4 麦环形、`r = 32 mm`、`fs = 16 kHz`、6 通道固件、需旁路固件前处理——这些**几何/通道/采样率**有仓库证据 [已验证]；但**算法链路在 `R1` 上尚无任何实采结果**（总纲 §10.1.3 明确当前仅有 ⟨P01⟩ 参数、仿真与离线基线），因此它是"参数已核实、可用性待 ⟨P01⟩ 实采确认"，不是"已验证可用"（D-29 收口）。
3. **硬约束分层**。通用层只有四条：① 单路音频流、单一采样率，链路内禁止二次重采样；② 时间以"采样点 + `CLOCK_MONOTONIC` 纳秒"双记；③ 帧对齐全局 hop 网格，离线与实时可复现；④ 通道映射与标定必须来自 profile/`calib`，不得写死在算法里。R1 特有的"6 通道固件 + 旁路 AGC/AEC/NS"属于 profile 约束（2.4）。
4. **低频能力是几何函数，不是产品缺陷**：孔径 L 决定 `f_dir ≈ c/(2L)`（按总纲 C-07 拆名，别名注见 5.1）。R1（L = 64 mm）约 2.68 kHz；4 麦 ULA `d = 46 mm`（L = 138 mm，按总纲 C-02 取 46 mm）约 1.24 kHz；48 kHz 大孔径阵列可低至数百 Hz。通用层的正确表述是"该几何在 `f < f_dir` 无可利用空间选择性，此频段由单通道方法承担"，而非"本方案低频不行" [派生]。
5. **通用层的可验证性**：换一组 `(几何, M, fs)` 参数后，无需改算法代码即可跑通全链路，并通过 6.3 的通用验收（同一套契约、同一套指标、性能变化落在几何预测范围内）。这是本期"通用能力"的验收定义。
6. 两个未闭环风险：**通道映射与物理朝向**（在 R1 内已由三处仓库证据定位到"哪几路是原始麦"，但朝向仍需脉冲法确认，见 2.3）、**多设备无法共享时钟**（通用层默认单流单时钟 [假设]，见 3.3）。

---

### 0.4 阵列描述符归属（D-01 收口：MAD 为唯一事实源）

| 项 | 结论 |
| --- | --- |
| 生效 schema | **`MAD v1`**（定义见 `overall-plan.md` §3.3，50 项：可写 45 + 只读派生 5；`schema_version = "mad/1.0"`）。**本文不再定义生效 schema** |
| 本文 §1.2 | 降为**历史溯源**：`ASD v1.1` 的字段表、校验规则 R01–R15、示例均**冻结不再修改**，仅用于解释字段语义与迁移追溯 |
| 规范性引用 | 校验规则 → 总纲 §3.3.3 的 `V01–V21`；契约 → 总纲 CT-5/CT-6；示例 → 总纲 MAD 字段表。本文的 R 编号与 V 编号映射见 1.2.6 |
| 字段缺口 | 本文若发现 MAD 缺口（如 `normal_axis` 与 `coplanar` 的耦合、`self_noise_dbov` 的 DMA 门限），**只上报总纲维护方，不在本文本地重定义** |
| 为什么不再并行维护 | 两处 schema 必然再次漂移（v1.2/v2.5 已发生一次：`geometry.field` 与 `near_field.mode` 并存）。总纲是唯一事实源，子方案只做"消费方" |

> 结论：任何实现方、codegen、校验器**只读 MAD**；本文 §1.2 的内容不出现在实现输入中。

---

## 1. 通用层：阵列描述 schema、参数空间与模块通用性

### 1.1 通用层固化什么、不固化什么

| 固化（通用层） | 不固化（交给 profile） |
| --- | --- |
| 坐标与角度约定、字段名、单位、量纲 | 具体 M、d/r、坐标数值 |
| 校验规则（R01–R15，见 1.2.2）| 采样率取值（只限定枚举）|
| 模块的参数化方式（几何上下文注入，见 1.4）| 通道映射取值、固件行为 |
| 接口契约（`MAD` / `AudioFrame` / `DoaResult` / `calib`，第 5 章）| 帧长/hop 的具体取值 |
| 评估指标与通用验收方法（第 6 章）| 性能门槛的具体数值（按产品定）|

### 1.2 阵列描述（历史溯源：`ASD v1.1`，**已被 MAD v1 取代**）

> **本节不生效**（D-01 收口）。总纲 `overall-plan.md` §3.3 的 `MAD v1` 是唯一阵列描述，本文 §1.2 的字段表、校验规则 R01–R15 与示例**冻结为历史终态**，只用于：① 解释字段语义；② 迁移追溯（1.2.5）；③ 规则编号追溯（1.2.6）。实现方、codegen、校验器读 MAD，不读本节。

`ASD` 曾承担"通用层唯一的几何/采样率事实来源"的角色；该角色现已移交 `MAD`（其合并原则见总纲 §3.3.1：以 ASD 字段命名与嵌套为骨架，整块吸收算法侧参数）。

#### 1.2.1 字段定义（`ASD v1.1` 历史终态，**不生效**）

| 字段 | 类型 | 单位 | 必填 | 约束 / 取值范围 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `schema_version` | string | — | 是 | `"asd/1.1"` | 主版本不匹配拒绝加载；1.0 → 1.1 为纯增量（新增 `normal_axis`/`field`/`directivity`/`self_noise_dbov`）|
| `array_id` | string | — | 是 | `^[a-z0-9_-]{1,32}$` | 阵列唯一标识 |
| `profile_id` | string | — | 是 | 同上 | 关联设备 profile（如 `r1`）|
| `geometry.type` | enum | — | 是 | `ula` / `uca` / `dma` / `planar_arbitrary` / `3d_arbitrary` | 前三类走专用校验，后两类走通用校验 |
| `geometry.num_mics` | uint16 | 个 | 是 | 2–32 | 必须等于 `mics` 长度 |
| `geometry.units` | enum | — | 是 | `mm`（唯一） | 禁止混用 cm/m |
| `geometry.mics` | float32[N][3] | mm | 是 | 每轴 \|x\|,\|y\|,\|z\| ≤ 2000 | 任意阵元坐标，来自 CAD/实测 |
| `geometry.origin` | enum | — | 是 | `array_center` / `mic0` | 坐标原点定义 |
| `geometry.axis` | object | — | 是 | `x=front, y=left, z=up`（右手系） | 朝向约定，不允许各产品自定 |
| `geometry.normal_axis` | enum | — | 是 | `+x` / `-x` / `+y` / `-y` / `+z` / `-z` | **阵列声学法向**（指向性与 0° 的参考轴）；`coplanar` 时必须为 `+z`/`-z`，见 R14 |
| `geometry.plane` | enum | — | 是 | `coplanar` / `non_coplanar` | 决定俯仰是否可辨 |
| `geometry.spacing_mm` | float32 | mm | 条件 | `ula`/`dma` 必填，5–200 | 相邻阵元间距 d |
| `geometry.radius_mm` | float32 | mm | 条件 | `uca` 必填，10–500 | 环半径 r |
| `geometry.aperture_mm` | float32 | mm | 是 | 20–2000，与 `mics` 计算值偏差 ≤ 5% | 最大阵元间距 L |
| `field.model` | enum | — | 是 | `far_field` / `spherical` / `exact` | **声场模型**：决定导向矢量是平面波（仅相位）还是球面波（相位 + `1/r_i` 幅度）|
| `field.nominal_range_m` | float32 | m | 条件 | 0.1–10；`model ≠ far_field` 必填 | 产品标称使用距离（场景声明，不是算法调参）|
| `field.switch_distance_m` | float32 | m | 派生 | `2L²·f_usable_hi/c` | 近远场分界（Fraunhofer）；`< 0.05 m` 时禁止 `exact`，见 R12 |
| `directivity.element` | enum | — | 是 | `omni` / `cardioid` / `custom` | **阵元指向性**；`omni` 时导向矢量退化为纯相位 |
| `directivity.orientation_deg` | float32 | deg | 条件 | 0–360；`element ≠ omni` 必填 | 相对 `geometry.normal_axis` 的 0° 朝向 |
| `directivity.f_max_hz` | float32 | Hz | 否 | 20 ~ 0.95·fs/2 | 指向性有效上限，超出按全向处理；参与 `f_usable_hi` 计算 |
| `directivity.table` | object | dB | 条件 | `{f_hz[], az_deg[], gain_db[][]}`，`f_hz` 单调 | `custom` 必填；增益为**相对量**（与 `calib.channels[].gain_db` 分工见 v0.3 变更说明）|
| `acoustics.self_noise_dbov` | float32 或 float32[M] | dBov | 是 | −140 ~ −40 | **阵元自噪声**（0 dBov = 过载点 RMS，满幅正弦为 −3.01 dBov；须注明计权与带宽）；用于 WNG 与 DMA 可行性判定，见 R15 |
| `sampling.fs` | uint32 | Hz | 是 | 8000 / 16000 / 32000 / 48000 | 全链唯一采样率 |
| `sampling.bit_depth` | uint8 | bit | 是 | 16 / 24 | 链路位深 |
| `sampling.channel_count` | uint8 | 通道 | 是 | ≥ `num_mics`，≤ 32 | 物理流通道数（可含回采/处理音）|
| `sampling.channel_map` | string[] | — | 是 | 长度 = `channel_count`，元素见 1.2.3 | 物理通道 → 逻辑角色 |
| `frame.frame_len` | uint32 | 采样点 | 是 | 2 的幂（128–2048），或 1536（48 kHz / 32 ms）| |
| `frame.hop` | uint32 | 采样点 | 是 | ≤ `frame_len`；按 10 ms 换算（@16k = 160）| 需整除 `fs` 的整数分之一 |
| `frame.window` | enum | — | 是 | `sqrt_hann` / `hann` / `hamming` | |
| `frame.zero_pad` | uint32 | 采样点 | 是 | 0–2048 | |
| `calib_ref` | string | — | 是 | 关联 `calib_id` | 缺失则拒绝处理 |
| `limits.f_alias_hz` | float32 | Hz | 派生 | `c/(2·d_min)` | 校验用，见 R04 |
| `limits.f_usable_hi_hz` | float32 | Hz | 派生 | `min(0.9·fs/2, f_alias, directivity.f_max_hz)` | **所有频带裁剪的唯一上界**；R04/R12/R13 均以它为准 |
| `limits.f_dir_hz` | float32 | Hz | 派生 | `c/(2·L)` | 校验用，见 R09 |
| `limits.doa_rate_hz` | float32 | Hz | 派生 | `fs/hop` | DOA 更新率上限 |

#### 1.2.2 校验规则（**历史编号**；生效编号为总纲 `V01–V21`，映射见 1.2.6）

| 规则 | 内容 | 失败处理 |
| --- | --- | --- |
| R01 | `schema_version` 主版本匹配，字段集合完整 | 拒绝加载 |
| R02 | `num_mics == len(mics)`，且 `channel_map` 中每个 `micN` 恰出现一次 | 拒绝加载 |
| R03 | 任意两阵元欧氏距离 ≥ 5 mm（避免互耦与近场失效） | 拒绝加载 |
| R04 | `f_alias = c/(2·d_min)`；若 `f_alias < fs/2 × 0.8` 必须显式声明 `alias_accepted=true` | 未声明则告警并要求确认 |
| R05 | `coplanar` 时所有 `z` 相等（±0.5 mm），否则必须标 `non_coplanar` | 自动纠正并告警 |
| R06 | 坐标去重：任意两点距离 ≥ 5 mm | 拒绝加载 |
| R07 | `channel_map` 长度 == `channel_count`；元素取值合法（见 1.2.3）| 拒绝加载 |
| R08 | `fs ∈ {8000,16000,32000,48000}`；`frame_len` 为 2 的幂（或 48 kHz 下的 1536）；`hop ≤ frame_len`；`fs/hop` 为整数 | 拒绝加载 |
| R09 | `f_dir < f_alias`，否则告警"该几何无有效空间频段"，仅允许跑单通道基线。**注（v0.3）**：对规则几何 `L ≥ d_min` 恒成立（仅 M=2 取等号），实际不可达，因此 R09 只作公式自检断言，不能作为负向用例的拦截依据 | 告警 + 限制能力 |
| R10 | `aperture_mm` 与 `mics` 计算值偏差 ≤ 5%；`spacing_mm`/`radius_mm` 与坐标几何一致（±0.5 mm）| 拒绝加载 |
| **R11** | `field.model ≠ far_field` 时 `field.nominal_range_m` 必填，且 `nominal_range_m ≤ field.switch_distance_m` | 超限则告警 `W_NF_NOMINAL` 并把 `model` 降级为 `far_field` |
| **R12** | `field.switch_distance_m < 0.05 m` 时禁止 `field.model = exact`（该距离下球面波与平面波数值上不可分）；只允许 `far_field`/`spherical` | 拒绝加载 |
| **R13** | `directivity.element = omni` 时 `orientation_deg`/`table` 必须缺省、`f_max_hz` 不得小于 `f_alias`；`= cardioid` 时 `orientation_deg` 必填；`= custom` 时 `table` 必填且 `f_hz` 单调递增、覆盖 0.02–0.9·`fs/2` | 拒绝加载 |
| **R14** | `geometry.plane = coplanar` ⇒ `normal_axis ∈ {+z, -z}`（必须垂直于阵元所在平面）；`non_coplanar` 时 `normal_axis` 与 `directivity.orientation_deg` 必须同坐标系 | 拒绝加载 |
| **R15** | `acoustics.self_noise_dbov` 必填；`geometry.type = dma` 或 `spacing_mm ≤ 20` 时要求 `self_noise_dbov ≤ −90 dBov`；与 `calib` 实测本底偏差 > 10 dB 时告警 | DMA 类：告警 `W_SELF_NOISE`；其余：告警 `W_NOISE_MISMATCH` |

#### 1.2.3 `channel_map` 语义

数组长度等于物理通道数，元素取值为：`"mic0"…"micN-1"`（原始麦，唯一）、`"ref"`（回采/参考，可选）、`"processed"`（设备自处理后音频，仅监控）、`"unused"`。算法入口只取 `mic*` 通道，**永不按物理通道号索引**。

#### 1.2.4 示例（`ASD v1.1` 历史示例，**不作为实现输入**）

> 生效示例与字段定义以总纲 §3.3.2 为准；下列两份示例只用于说明"近场/指向性怎么表达"这一语义，字段名与嵌套与 MAD 有差异（见 1.2.5）。

**示例 1：`R1`（全向阵元 + 远场）**

```json
{
  "schema_version": "asd/1.1",
  "array_id": "r1-4mic",
  "profile_id": "r1",
  "geometry": {
    "type": "uca", "num_mics": 4, "units": "mm",
    "mics": [[-32,0,0],[0,-32,0],[32,0,0],[0,32,0]],
    "origin": "array_center",
    "axis": {"x": "front", "y": "left", "z": "up"},
    "normal_axis": "+z",
    "plane": "coplanar",
    "radius_mm": 32, "aperture_mm": 64,
    "alias_accepted": true
  },
  "field": {"model": "far_field"},
  "directivity": {"element": "omni", "f_max_hz": 7600},
  "acoustics": {"self_noise_dbov": -92},
  "sampling": {
    "fs": 16000, "bit_depth": 16, "channel_count": 6,
    "channel_map": ["processed","mic0","mic1","mic2","mic3","ref"]
  },
  "frame": {"frame_len": 512, "hop": 160, "window": "sqrt_hann", "zero_pad": 0},
  "calib_ref": "R1-20261218-0001"
}
```

> `self_noise_dbov = −92` 为占位值，须按 2.1 表中的 `[待确认]` 项实测替换；`f_max_hz = 7600` 满足 R13 的 `f_max_hz ≥ f_alias` 要求（全向阵元不截短带宽）。

**示例 2：近场 + 指向性阵元（证明 schema 可配置，字段均为必填项）**

```json
{
  "schema_version": "asd/1.1",
  "array_id": "nf8-ula",
  "profile_id": "nf-mid",
  "geometry": {
    "type": "ula", "num_mics": 8, "units": "mm",
    "mics": [[-140,0,0],[-100,0,0],[-60,0,0],[-20,0,0],[20,0,0],[60,0,0],[100,0,0],[140,0,0]],
    "origin": "array_center",
    "axis": {"x": "front", "y": "left", "z": "up"},
    "normal_axis": "+z",
    "plane": "coplanar",
    "spacing_mm": 40, "aperture_mm": 280,
    "alias_accepted": true
  },
  "field": {"model": "spherical", "nominal_range_m": 0.3, "switch_distance_m": 3.66},
  "directivity": {"element": "cardioid", "orientation_deg": 0, "f_max_hz": 7600},
  "acoustics": {"self_noise_dbov": [-95,-95,-95,-95,-95,-95,-95,-95]},
  "sampling": {
    "fs": 16000, "bit_depth": 16, "channel_count": 8,
    "channel_map": ["mic0","mic1","mic2","mic3","mic4","mic5","mic6","mic7"]
  },
  "frame": {"frame_len": 512, "hop": 160, "window": "sqrt_hann", "zero_pad": 0},
  "calib_ref": "NF8-20261218-0001"
}
```

> 该例同时触发三条判据：`alias_accepted=true`（R04，`f_alias = 4.29 kHz < 0.8·fs/2`）、`switch_distance_m = 3.66 m ≥ nominal_range_m = 0.3 m`（R11 通过）、`coplanar` + `normal_axis = +z`（R14 通过）。它也是 6.2 中 V14 的配置来源。

#### 1.2.5 `ASD v1.1` → `MAD v1` 映射表（仅用于追溯，**不是第二套生效 schema**）

| `ASD v1.1`（历史） | `MAD v1`（生效，总纲 §3.3.2 编号） | 差异 / 迁移注意 | 状态 |
| --- | --- | --- | --- |
| `schema_version = "asd/1.1"` | #1 `schema_version = "mad/1.0"` | 主版本不匹配拒绝加载 | 已对齐 |
| `geometry.normal_axis`（enum `±x/±y/±z`）| #18 `geometry.normal_axis`（float[3] **单位向量**）| **类型不同**：MAD 用向量，本文用枚举，迁移需换算 | 已对齐（类型差异）|
| `field.model` | #51 `array.near_field.mode` | 总纲已**删除** `geometry.field`（D-07），近场只由 `mode` 表达 | 已对齐 |
| `field.nominal_range_m` | #52 `array.near_field.nominal_range_m` | MAD 另要求落在 `geometry.distance_range_m` 内 | 已对齐 |
| `field.switch_distance_m` | **不落盘**，改为派生量 D17 `R_far_m(f)` | V19：不落盘、复算偏差 ≤10% | 已对齐 |
| `directivity.element` / `orientation_deg` / `per_mic_orientation_deg` / `f_max_hz` | #47 / #48 / #49 / #50 | MAD 枚举多 `subcardioid`/`supercardioid`/`hypercardioid`/`per_mic` | 已对齐 |
| `directivity.table` / `onaxis_gain_db` / `rear_rejection_db` / `measured` | 不进 MAD → `calib.directivity.*` | MAD 不重复计量增益（V18）| 已对齐 |
| `acoustics.self_noise_dbov`（**必填**）| #31 `self_noise_dbov`（E 标定块顶层，**非必填**）| 层级与必填性不同；**DMA 类 ≤ −90 dBov 门限已由总纲 `V21` 覆盖**，本文与之一致 | **[待确认]** 仅剩"必填性"与"顶层 vs E 块"两项；验证方法：取 3 个 DMA profile 跑 V21，若总纲接受缺省 `null` 则本文降为非必填 |
| `limits.f_alias_hz` / `f_dir_hz` / `f_gate_hz` / `f_usable_hi_hz` / `doa_rate_hz` | #42 `f_alias_hz` / #43 `f_dir_hz` / #44 `f_gate_hz` / #45 `f_usable_hi_hz` / #46 `doa_rate_hz` | 一一对应（C-07 拆名后无别名）；`f_usable_hi = min(0.9·f_alias, 0.45·fs, f_max)` | 已对齐（D-02 收口）|
| `geometry.type…aperture_mm`、`sampling.*`、`frame.*`、`calib_ref` | #5–#15、#19–#22、#25–#28、#30 | MAD 另有 `status`(#4)、`clock_scope`(#23)、`frame.policy`(#24)、`pad_mode`(#29)、`calib_verified`(#32)、`meta.purpose`(#53)，本文无 | 已对齐（本文为其子集）|
| `calib.mapping_verified` | #32 `calib_verified` | 两个"是否已校验"字段的关系需由 CT-6 明确（本文只记映射校验，MAD 记整体标定校验）| **[待核]** |
| （本文无） | `algorithm.*`(#34/36/37/38)、`codegen.*`(#39–41) | 属算法侧参数，本文不复制 | 不适用 |
| （本文无） | #53 `meta.purpose` | 必填，与 `status` 联动（V17）| 待总纲定稿后引用 |

#### 1.2.6 校验规则编号映射（R → V / PL）

| 本文 R | 生效落点 | 内容差异 |
| --- | --- | --- |
| R01 | V01 | 一致 |
| R02 | V02 | 总纲增加"`per_mic_orientation_deg` 长度 == `num_mics`" |
| R03 / R06 | V03 | 合并为一条（阵元距离 ≥ 5 mm）|
| R04 | V04 | **判据改为 `f_usable_hi`**（`f_usable_hi < 0.8·fs/2` 时须 `alias_accepted`），未声明则**拒绝加载**（本文仅告警）|
| R05 | V05 | 总纲增加"`coplanar` ⇒ `doa.mode ≠ azimuth_elevation`"交叉约束 |
| R07 | V06 | 一致 |
| R08 | V07 | 总纲增加 `frame.policy` 与 `frame_len/fs ∈ [16,64] ms` |
| R09 | V08 | 判据改为 `f_dir < f_usable_hi`；处置从"告警+限制"升级为"**告警 + 能力封锁**（`status=smoke`）" |
| R10 | V09 | 一致 |
| R11 | V16② | 一致（另加"落在 `distance_range_m` 内"）|
| R12 | V16③ | 一致（`r_switch < 0.05 m` 禁 `exact`）|
| R13 | V15 | 合并 R11+R12 的指向性部分 |
| R14 | **V20** | 一致（总纲 V20 = 共面法向约束）|
| R15 | **V21** | 门限一致（总纲 V21 = 自噪声）；差异仅"必填性"与字段层级，见 1.2.5 注 |
| R18 | PL03 | 一致（`none`+`none` ⇒ `purpose=acquisition_only`）|
| R19 | V17 | 一致（并补 `acquisition_only` 枚举与 `status` 一致性）|

> **N-02 收口**：总纲 v2.6 起已新增 `V20`（共面法向）与 `V21`（自噪声），本文 R14/R15 与之一一对应，**不再存在"总纲侧缺该规则"的缺口**。仅剩一项 **[待确认]**：`self_noise_dbov` 的必填性与字段层级（本文 `acoustics.*` 必填 vs 总纲 #31 顶层非必填）；验证方法见 1.2.5 对应行——取 3 个 DMA profile 跑 V21，若总纲接受 `null`，本文随之降为非必填。

### 1.3 参数空间与能力矩阵

#### 1.3.1 几何形式（条件式结论，不含产品定位）

| 形式 | M | 关键参数 | 空间混叠上限 `f_alias = c/(2d)` | 指向性下限 `f_dir ≈ c/(2L)` | 固有机理限制 |
| --- | --- | --- | --- | --- | --- |
| ULA | 2–16 | d = 5–200 mm | d=20/40/60 mm → 8.58/4.29/2.86 kHz [估算] | L=(M−1)d | ±镜像模糊（1 维）、端射性能差 |
| UCA | 3–16 | r = 10–500 mm | d 取相邻弦长 `2r·sin(π/M)`；r=32/M=4 → 45.3 mm → 3.79 kHz [估算] | L=2r | 圆心处低频响应差 |
| DMA | 3（一阶/二阶由权重决定；总纲 C-04 收口）| d = 5–20 mm（代表值 **10 mm**）| d=10 mm → 17.15 kHz [派生] | **L = (M−1)·d = 20 mm**（= `d_max`，与 MAD `geometry.aperture_mm` 同义；按总纲 C-04/C-13 统一为 **M=3、d=10 mm**）| WNG 低、自噪声放大、需 ±0.5 dB 级匹配 |
| planar_arbitrary | 2–32 | 任意坐标 | 按 `d_min` 计 | 按 `L` 计 | 需实测坐标，分辨率随几何不均 |
| 3d_arbitrary | 4–32 | 任意坐标 | 按 `d_min` 计 | 按 `L` 计 | 可辨俯仰，标定成本最高 |

#### 1.3.2 采样率维度（32 ms 帧的换算）

| fs | 32 ms 帧长 N | 推荐 hop（10 ms）| 频率分辨率（N=32 ms）| Nyquist | 说明 |
| --- | --- | --- | --- | --- | --- |
| 8000 | 256 | 80 | 31.25 Hz | 4 kHz | 仅窄带/低成本；**`f_alias` 是几何量、不随 fs 变化**，8 kHz 的限制来自 Nyquist 降至 4 kHz（`f_usable_hi` 的 Nyquist 项），**不需要为 8 kHz 放大间距**（D-11 收口）|
| 16000 | 512 | 160 | 31.25 Hz | 8 kHz | 语音增强主流；R1 取值 [R1] |
| 32000 | 1024 | 320 | 31.25 Hz | 16 kHz | 与 16 kHz 共用 STFT 语义，算力 ×2 |
| 48000 | 1536 | 480 | 20.8 Hz | 24 kHz | 全带/回声场景；`frame_len` 可放宽为 1536（非 2 的幂，需允许 FFT 混合基或补零到 2048）|

> 通用层不限定 fs，但**一条链路只允许一个 fs**；48 kHz 的 `frame_len = 1536` 属允许集，需在 MAD 中显式声明并走补零路径 [假设]。

#### 1.3.3 能力矩阵（几何 × 采样率）

| 几何 \ fs | 8 kHz | 16 kHz | 32 kHz | 48 kHz |
| --- | --- | --- | --- | --- |
| ULA d ≥ 60 mm（M=4 → L=180 mm，`f_dir` 0.95 kHz）| **有条件**：`f_alias` 2.86 kHz < 4 kHz，仅 0–2.9 kHz 无混叠 | **有条件**：同上（0–2.9 kHz）| **有条件**：同上 | **有条件**：同上 |
| ULA d = 20–46 mm（M=4；d=46 → L=138 mm，按总纲 C-02 取 46 mm）| **有条件**：d=46 时 `f_alias` 3.73 kHz < 4 kHz；d=20 时 `f_dir` 2.86 kHz | **有条件**：0–3.7 kHz（d=46）/ 0–8.6 kHz（d=20）无混叠，但低频段无空间选择性 | **有条件** | **有条件** |
| UCA M=4, r=32 mm（L=64 mm）| **有条件**：`f_alias` 3.79 kHz < 4 kHz，且 `f_dir` 2.68 kHz | **有条件**：0–3.8 kHz 无混叠，`f_dir` 2.68 kHz [R1] | **有条件**：限带 ≤ 3.8 kHz | **有条件**：限带 ≤ 3.8 kHz |
| UCA M=6–8, r ≥ 40 mm | M=8 r=50：**可用**（`f_alias` 4.48 kHz ≥ 4 kHz，`f_dir` 1.72 kHz）；M=6 r=40：**有条件**（`f_dir` 2.14 kHz）| **有条件**：0–4.3 / 4.5 kHz 无混叠 | **有条件**：仅 ≤ 4.5 kHz | **有条件**：仅 ≤ 4.5 kHz |
| DMA M=3, d = 10 mm | **可用**（`f_alias` 17.15 kHz；受自噪声约束，见 R15）| **可用**（最优区间）| **有条件**（限带 ≤ 14.4 kHz）| **有条件**（建议仅用 ≤ 8 kHz 子带）|
| 3D 任意阵 | 按该阵的 `L` 与 `d_min` 查前四行，不单独判定 | 同左 | 同左 | 同左 |

判定口径（v0.4 修订，D-12 收口）：混叠用**物理量** `f_alias = c/(2·d_min)`，**与 fs 无关**；可用带宽上界 `f_usable_hi = min(0.9·f_alias, 0.45·fs, directivity.f_max_hz)`（总纲 D08）。**"可用" = `f_alias ≥ fs/2`（全带无混叠）且 `f_dir ≤ 2 kHz`**；**"有条件" = `f_alias ≥ 1 kHz` 但不满足上述任一条件**（需限带至 `f_usable_hi`，或低频无空间选择性）；**`f_alias < 1 kHz` 记"不建议"**。**例外**：DMA 的低频指向性来自差分而非延时求和，`f_dir` 不适用，改由 WNG 与自噪声（R15/V18 方向）判定。表中 `f_dir` 按 M=4（ULA）/ M=8（UCA 6–8）计算；M 更小时 `f_dir` 升高，需按 1.3.1 的 `L=(M−1)d` 重算。

#### 1.3.4 从需求反推参数（选型规则）

1. 先定要覆盖的最低空间频率 `f_min`（如 1 kHz）→ 孔径 `L ≥ c/(2 f_min) ≈ 172 mm`；若做不到，明确该几何只做中高频空间滤波。
2. 再定最高空间频率 `f_max` → 阵元间距 `d ≤ c/(2 f_max)`；做不到则限带或接受混叠（需 R04 显式声明）。
3. 由覆盖方位维数定几何（1 维 ULA / 2 维 UCA / 3 维任意阵）。
4. 由 `M` 与结构成本定零陷数上限（`M−1`，MVDR 类）。

### 1.4 模块通用性判定（哪些真正与几何 / 采样率无关）

| 模块 | 与几何相关 | 与 fs 相关 | 参数化方式（通用层要求） |
| --- | --- | --- | --- |
| 时基、分帧、重叠相加 | 否 | 是（仅换算）| 全部以采样点表达：`frame_len`、`hop`，不出现毫秒常量 |
| 导向矢量 `a(θ,f)` | **是** | 是（相位含 `2πf/f_s`）| 输入 `mics` 坐标 + `c` + 来波方向；远场/近场由 `source_range_m` 切换 |
| 传播延时 `τ_i(θ)` | **是** | 否（时间域）| 由坐标与 `c` 计算，输出以采样点（含小数）|
| 阵列流形矩阵 | **是** | 是（频点集合）| 由 `a(θ,f)` 在 `f_k = k·fs/N` 上派生 |
| 协方差估计 / 对角加载 | 否 | 否（只依赖 M、N）| 仅需 `M`、`nfft`、平滑参数 |
| DAS 权重 | **是** | 是（经 τ 换算）| 由 `τ_i` 派生，不含几何常量 |
| MVDR / MaxSIR / MaxSNR | **是** | 是 | 由 `a` 与协方差派生；需声明 `M ≥ 3` 才启用 |
| GSC / 阻塞矩阵 | **是** | 是 | 由 `a` 派生；阻塞矩阵维数随 M 变化 |
| 差分阵列权重（DMA）| **是（强）** | 是 | 除坐标外还依赖 `d` 与一阶/二阶假设，需 profile 单独校验 |
| DOA 搜索网格 | **是** | 否（角度域）| 方位步长由 `f_alias`、`M`、孔径共同决定；建议按 `Δθ ≈ λ_min/(2L)` 自适应 |
| 波束扫描 / 跟踪 | **是** | 是（更新率 = `fs/hop`）| 用 `doa_rate_hz` 而非固定 100 Hz |
| VAD | 否 | 是 | 判决窗、最短语音段以毫秒配置，内部换算为帧数 |
| 单通道 NS / 后滤波 | 否 | 是 | 频带边界按 `fs/2` 归一化（如 0.05–0.95 × Nyquist）|
| 增益/电平归一、限幅 | 否 | 否 | 纯 dBov 语义（N/A 于几何与 fs）|
| 标定（增益/延迟/EQ/位置）| **是** | 是 | 延迟以采样点、EQ 频点按 `fs/2` 归一化、位置以 mm |
| 混响/噪声统计、指标 | 否 | 是（PESQ 模式、STOI 频带）| 由 fs 选择工具配置 |

**总原则**：算法模块只允许接收一个 `GeometryContext = {mics, c, fs, frame_len, hop, nfft, f_alias, f_dir, doa_rate}`，不得读全局常量，也不得假设 `M=4`、`fs=16000`。凡"必须知道"的量若不在其中，视为接口缺失。

### 1.5 几何误差预算（通用，归一化表达）

| 误差项 | 归一化 | 未校准典型 | 校准后目标 | 影响 | 处理 |
| --- | --- | --- | --- | --- | --- |
| 阵元位置偏差 | `ε_pos / d_min` | 5%（例：2 mm / 46 mm）| **校准后 ≤ 1.5%；验收不劣于 2%**（D-26 收口：全文只用这两个归一化值）| 相位失配 → DOA 偏差、零陷偏移 | CAD + 脉冲法实测，写 `calib` |
| 阵列朝向偏差 | 角度 | ±5° | ±1° | DOA 系统性偏置（可整体校正）| 出厂朝向标定 |
| 通道增益失配 | dB | ±3 dB | ±0.5 dB | 破坏 MVDR/WNG | 逐通道增益 + EQ |
| 通道延迟失配 | 采样点 | ±0.5 | ≤ 0.05 | 高频波束偏斜 | 分数延迟校正 |
| 阵元间距不均（UCA）| `σ_d / d̄` | 3% | ≤ 1% | 圆阵旁瓣升高 | 实测坐标替换标称值 |
| 采样时钟偏差 | ppm | 20 | 单流内 0 | 多流场景累积漂移 | 单流免校准；多流见 3.3 |
| 温度影响 | `Δc/c` | 0.17% / K | — | 1 m 上约 1.7 mm 等效 | 可忽略，仿真按实测温度 |

判定口径：`ε_pos/d_min ≤ 2%` 可不校准；2%–5% 必须校准；> 5% 时 `f > f_alias/4` 的波束畸变显著 [假设]。

---

## 2. 实例层：参考 profile `R1`（ReSpeaker USB 4 Mic Array）

> **本章全部结论都标 [R1]，只在这份 profile 内生效。** 它证明通用层可以落地，但**不构成**对其他硬件、其他阵列、其他采样率的要求，也不得写进对外能力承诺。

### 2.1 `R1` 的 MAD 取值清单

| `MAD` 字段 | `R1` 取值 | 状态 / 来源 |
| --- | --- | --- |
| `geometry.type` | `uca`（4 点十字排布，等效 UCA4）| [已验证：odas.cfg 坐标] |
| `num_mics` | 4 | [已验证：README L10] |
| `mics` | (−32,0,0) (0,−32,0) (32,0,0) (0,32,0) mm | [已验证：[odas.cfg](file:///workspace/usb_4_mic_array-xzmxofgg/odas.cfg#L58-L92)]（仓库以 m 给出 ±0.032）|
| `radius_mm` / `aperture_mm` | 32 / 64 | 派生 |
| `spacing_mm`（相邻弦长）| 45.25 = 2·32·sin(45°) | [派生]：由已验证坐标算出，非估算（D-32 收口）|
| `geometry.normal_axis` | `+z`（阵元全在 xy 平面）| 由 `mics` 的 z 全为 0 推出；R14 要求 |
| `field.model` | `far_field` | 依据：`switch_distance_m(8 kHz) = 0.19 m`，而 `R1` 标称使用距离 ≥ 0.3 m，落在远场 [估算] |
| `field.switch_distance_m` | 0.19 m @ 8 kHz；0.024 m @ 1 kHz | [派生] `2L²f/c`，L = 64 mm |
| `directivity.element` | `omni`（MEMS 阵元近似全向）| [假设]，需按器件规格书确认 |
| `directivity.f_max_hz` | 7600（= 0.95 × 8 kHz，全向不截短带宽）| 派生 |
| `acoustics.self_noise_dbov` | 占位 −92，须实测替换 | [待确认]：静音房 10 min 本底测量 |
| `sampling.fs` | 16000（单值，无 48 kHz 选项）| [已验证：README L14] |
| `sampling.bit_depth` | 16 | [已验证：test/rms.py `paInt16`] |
| `sampling.channel_count` | 6 | [已验证：README L34-L38] |
| `sampling.channel_map` | `["processed","mic0","mic1","mic2","mic3","ref"]` | 三处证据一致，朝向待脉冲法确认 [待确认] |
| `frame.frame_len / hop / window` | 512 / 160 / `sqrt_hann`（32 ms / 10 ms）| 本方案建议值 [R1] |
| `limits.f_alias_hz` | 3790（c/2×45.25 mm）| [派生]（由已验证坐标与 c 计算，D-32 收口）|
| `limits.f_dir_hz`(#43) / `f_gate_hz`(#44) / `f_usable_hi_hz`(#45) | 2680 / 2680 / 3790 | [派生]：`f_dir = c/2L`、`f_gate` 取 `f_dir` 同值（本 profile 不做额外门限）、`f_usable_hi = min(0.9·f_alias, 0.45·fs, f_max)` |
| `limits.doa_rate_hz` | 100 | `fs/hop` |

### 2.2 硬件接入事实（[已验证]，仅 `R1`）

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

### 2.3 通道映射（在 `R1` 内是可配置项，不是全局契约）

通用层只要求两件事：① `channel_map` 必须显式声明；② 必须通过一次脉冲校验。`R1` 的取值如下，来源是三处仓库证据的交叉印证：

- 固件侧：ch0 处理音 / ch1–4 原始麦 / ch5 回采 [已验证]。
- 声卡侧：`nChannels = 6`，`mapping: (2, 3, 4, 5)` 取四路原始麦 [已验证：[odas.cfg](file:///workspace/usb_4_mic_array-xzmxofgg/odas.cfg#L26-L31)]。
- 采集示例侧：6 通道流中取 `channels_mask = [1, 2, 3, 4]`（0-based 交织索引）作为四路原始麦 [已验证：[test/rms.py](file:///workspace/usb_4_mic_array-xzmxofgg/test/rms.py#L68-L69) + [L96-L97](file:///workspace/usb_4_mic_array-xzmxofgg/test/rms.py#L96-L97)] —— 与 ODAS 的 `(2,3,4,5)`（1-based）等价，两处仓库证据互相印证。
- 声卡通道 → 几何（ODAS 配置给出的坐标，单位 m）：Mic2 = (−0.032, 0, 0)、Mic3 = (0, −0.032, 0)、Mic4 = (+0.032, 0, 0)、Mic5 = (0, +0.032, 0) [已验证：[odas.cfg](file:///workspace/usb_4_mic_array-xzmxofgg/odas.cfg#L58-L92)]。

| 固件通道 | 声卡通道（推断）| 几何位置 (mm) | 方位角（0°=+x，逆时针）| `channel_map` 角色 |
| --- | --- | --- | --- | --- |
| ch0 处理音 | 1 | — | — | `processed`（仅监控）|
| ch1 原始麦 | 2 | (−32, 0, 0) | 180° | `mic0` |
| ch2 原始麦 | 3 | (0, −32, 0) | 270° | `mic1` |
| ch3 原始麦 | 4 | (+32, 0, 0) | 0° | `mic2` |
| ch4 原始麦 | 5 | (0, +32, 0) | 90° | `mic3` |
| ch5 回采 | 6 | — | — | `ref` |

**[待确认]** "哪几路是原始麦"已被三处证据印证，但**物理朝向仍未闭环**：仓库没有说明哪个阵元对应产品正前方，`DOAANGLE` 也只是"方向取决于编译配置"[已验证：tuning.py L60 原文 "Orientation depends on build configuration"]。因此必须在实机上用脉冲法确认（见 3.4）。**配置化落法**：校验不通过时只改 `channel_map` 与 `mics` 坐标，**不改算法代码**；这正是通用层把映射外置的目的。

### 2.4 固件旁路与固件参数基线（仅 `R1` 生效）

1. **验证期固件参数基线**（每次实验前由配置器下发并回读确认）：`AGCONOFF=0`、`FREEZEONOFF=1`、`STATNOISEONOFF=0`、`NONSTATNOISEONOFF=0`、`ECHOONOFF=0`、`HPFONOFF=0` [已验证这些开关存在，默认值需逐台回读]。
2. 6ch 固件的原始四路是否带固件增益（README 提到的 6.02 dB / 12.04 dB 变体）**必须实测确认**，否则仿真与实采的绝对电平对不上 [待确认]。
3. 通用层对应要求（不针对具体型号）：**任何设备若含内置前处理，profile 必须声明"可否旁路"与"回读验证方式"；不可旁路的设备只能做产品形态，不能做算法验证形态**（见 6.6.1）。

### 2.5 `R1` 的物理上限与"不得外推"条款

| 上限 | 数值 | 来源 | 正确的通用表述 |
| --- | --- | --- | --- |
| 有效空间频段 | 约 2.7–3.8 kHz（f_dir 至 f_alias）[估算] | 64 mm 孔径 + 45.25 mm 弦长 | "该几何的有效空间频段由孔径与间距决定"，而非"本方案只在高频有用" |
| 低频空间选择性 | < 1 kHz 基本没有 | L=64 mm | 低频抑制由单通道方法承担，见 1.3.4 |
| 高频混叠 | > 3.8 kHz 出现 | 弦长 45.25 mm | 需限带或接受混叠（R04 显式声明）|
| 零陷能力 | M=4 → 最多 3 个 | M | 同频多干扰不可分，属阵列自由度限制 |
| 采样率 | 16 kHz 固定 | 硬件 | 48 kHz 场景需另立 profile（1.3.3 已给出规格）|
| 时钟 | 单设备单时钟 | USB 单流 | 多设备需软件对齐，见 3.3 |

**不得外推**：以上任一条都不得作为"产品需求文档"或"对客户能力承诺"的依据；它们只是 `R1` 这台设备的属性。

## 3. 采集与同步链路（通用层，含 profile 绑定）

### 3.1 通用链路图（设备无关）

图中所有斜体项都来自 `MAD` / profile，不是常量。

```mermaid
flowchart LR
  subgraph DEV["阵列设备（型号由 profile 决定）"]
    MIC["M 个阵元<br/>坐标来自 mics[]"] --> ADC["ADC / TDM"]
    ADC --> FW["设备内前处理<br/>（若可旁路则旁路）"]
    FW --> UAC["音频流<br/>channel_count / bit_depth / fs"]
    FW -.-> CTL["设备控制口（可选）"]
  end
  UAC --> ACQ["采集服务<br/>fs x channel_count"]
  ACQ --> MAP["通道映射<br/>按 channel_map 取 mic*"]
  MAP --> STAMP["帧封装 + 时间戳<br/>seq / CLOCK_MONOTONIC"]
  STAMP --> CAL["标定<br/>增益 / 分数延迟 / EQ"]
  CAL --> FE["前端<br/>DC / HPF / VAD / DOA"]
  FE --> BF["空间滤波 + 后处理"]
  BF --> OUT["输出<br/>单声道增强音 + 元数据"]
  CTL --> CFG["配置器<br/>前处理旁路 / 状态回读"]
  CFG --> DEV
  CAL --> REC["原始多通道落盘<br/>WAV + sidecar"]
```

### 3.2 Profile 绑定点（通用层规定 vs profile 提供）

| 环节 | 通用层规定（不变） | profile 提供（可变） | `R1` 取值 |
| --- | --- | --- | --- |
| 设备发现 | 必须可按 profile 声明的方式唯一定位 | 厂商/型号/序列号/设备节点模板 | VID `0x2886` / PID `0x0018` [R1] |
| 通道映射 | 显式 `channel_map` + 脉冲校验（3.4）| 映射表本身 | 2.3 表 [R1] |
| 采样率 | 来自 `MAD.sampling.fs`，链路内唯一 | 具体取值 | 16000 [R1] |
| 位深/字节序 | 边界 `int16` 小端交织（24 bit 需声明）| 16 / 24 | 16 [R1] |
| 前处理旁路 | 能旁路则必须旁路且**可回读验证**；否则只能做产品形态 | 具体控制通道与参数名 | 2.4 参数组 [R1] |
| 时间戳 | `seq` + `CLOCK_MONOTONIC`，规范见 3.3 | 无 | — |
| 标定 | 通用流程 + `calib` schema（5.4）| 数值与有效期 | 见 3.4 实例 [R1] |
| 帧参数 | 来自 `MAD.frame`，与离线一致 | 具体 N/H | 512 / 160 [R1] |

### 3.3 时钟、时间戳与同步（通用规范）

| 层级 | 事实/假设 | 影响 | 方案 |
| --- | --- | --- | --- |
| 单流内通道间 | 同一 ADC/TDM 时钟，无采样漂移 **[假设]**（拓扑支持，需实测）| 若成立：只需固定延迟标定，无需动态对齐 | 1 kHz 正弦长录 10 min，检查通道间相位是否线性漂移 |
| 设备 ↔ 主机 | 异步端点 + 主机侧重采样，帧到达时间抖动 **[假设]** | 时间戳抖动 → 分帧错位、DOA 抖动 | 以"帧序号 × hop / fs"为逻辑时间主轴，主机时钟仅做监控与丢帧检测 |
| 多流 / 多设备 | 无法共享时钟（独立晶振，典型 20 ppm）**[假设]** | 100 s 累积 2 ms（32 采样 @16k）| 通用层**不承诺**多流相干；若必须，需周期性 GCC-PHAT 校准 + 重采样纠偏，单独立项 |
| 启动偏移 | 首帧到达时刻不定，进程启动到首帧 10–50 ms **[假设]** | 录音与参考信号（播放）对不齐 | 采集与播放共用一个会话，先播 50 ms 对数扫频做对齐锚点 |

**时间戳规范（通用层写死，不允许实现方自定义）**

- `t_start_ns`：该帧第一个采样被采集的时刻，映射到主机 `CLOCK_MONOTONIC`，int64，纳秒。
- `seq`：从 0 开始、逐帧 +1；允许空洞（丢帧），空洞即 `seq` 跳变，消费方必须能处理。
- 逻辑采样时间 = `seq × hop / fs`（秒），作为算法内部唯一时间真值；`t_start_ns` 只用于延迟测量与丢帧诊断。
- 抖动门限：`|t_start_ns − 期望时刻| ≤ 2 ms`，超限打 `TS_JITTER` 告警；连续 10 帧超限视为时钟异常，降级为单通道。
- 与 fs 无关：以上阈值均以毫秒表述，内部按 `fs` 换算为采样点，不允许出现"固定 32 采样"这种硬编码。

### 3.4 标定流程（通用模板，`R1` 为实例化）

**通用模板（对任意几何/采样率成立）**

| 步骤 | 通用规定 | 参数化点 | `R1` 实例 |
| --- | --- | --- | --- |
| 环境 | 低混响（RT60 < 0.15 s）或消声箱 | RT60 阈值按产品定 | 消声箱 |
| 激励 | 对数扫频 + 粉噪，扫频上限 = 0.9 × fs/2 | 频带随 fs 变 | 100 Hz–7.2 kHz @16k |
| 测点 | 覆盖方位网格的关键点（≥ 4 点，含 0°/90°/180°/270°）| 点数随几何与目标精度变 | 0°/90°/180°/270°，1.0 m |
| 几何核定 | 逐点检查"期望阵元先到" | 期望值由 `mics` + `c` 计算 | 与 2.3 表比对 |
| 增益标定 | 逐通道 RMS 差 → `gain_db`（相对参考麦）| 参考麦由 profile 指定 | `mic2`（0° 位）|
| 延迟标定 | 互相关峰 → `delay_samples`（分数延迟）| 精度按采样点归一 | `\|delay\| ≤ 0.05` 采样 |
| 频响标定 | 1/3 倍频程差 → `eq_bands` | 频带按 fs/2 归一 | 100 Hz–7.2 kHz |
| 判据 | `\|gain_db\| ≤ 0.5`、`\|delay_samples\| ≤ 0.05`、位置误差 **≤ 2% `d_min`（验收上限；校准目标 1.5%）** | 全通用 | 同左 |
| 留痕 | `calib` 带设备序列号、固件版本、温湿度、时间戳；有效期 12 个月或拆装后作废 | — | 同左 |

**配置化要点**：标定结果只写进 `calib`（JSON），算法不感知具体数值来源；换阵列时**只重跑标定 + 替换 `MAD`/`calib` 两个文件**，代码零改动。

---

## 4. 仿真数据与真实采集如何对齐

> 本章的全部步骤与参数都由 `MAD` 或 profile 驱动；`R1` 只是其中一行实例，不是默认值。

### 4.1 仿真链路（通用）

```mermaid
flowchart LR
  ROOM["ShoeBox<br/>尺寸 / 材质 / 温湿度"] --> RIR["compute_rir()<br/>分数延迟 + 空气吸收"]
  SRC["声源<br/>方位/距离/高度 + 干声"] --> RIR
  ARR["阵列几何<br/>MAD.mics 直接注入"] --> RIR
  RIR --> CONV["多通道卷积<br/>room.simulate()"]
  NOISE["噪声库<br/>babble/music/vehicle"] --> MIX["按 SNR 混合"]
  CONV --> MIX
  MIX --> IMP["失配注入<br/>增益 / 延迟 / 位置 / ppm"]
  IMP --> SIM["仿真集 N ch WAV + 真值 JSON"]
  REAL["实采 N ch WAV"] --> SAME["同一评估脚本"]
  SIM --> SAME
  SAME --> METRIC["STOI / PESQ / SI-SDR / DOA MAE / WER"]
```

### 4.2 仿真能力边界（已验证）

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

### 4.3 对齐清单（通用维度 → 按 profile 实例化）

| 维度 | 仿真怎么设 | 真实怎么测 | 对齐判据 |
| --- | --- | --- | --- |
| 房间几何 | `ShoeBox` 尺寸取现场实测（长×宽×高，±5 cm）| 激光测距/卷尺 | 一阶反射到达时间误差 ≤ 1 ms |
| 混响 | `max_order` 8–17 + `materials` 使 RT60 命中目标；可用 `room_from_rt60.py` 反推 | 实采 Schroeder 积分 + 硬件 `RT60` 读数（0.25–0.9 s）交叉验证 [已验证 hardware 提供该只读项] | RT60 相对误差 ≤ 15%；EDT 与 T30 差值 ≤ 20% |
| 材质 | 玻璃/石膏板/地毯/木质/吸音板，取自 `materials.json` | 现场归类 + RT60 校核 | 中频（500 Hz–2 kHz）RT60 命中 |
| 声源 | `SoundSource(signal, fs, position)`，方位步长按 `Δθ ≈ λ_min/(2L)` 自适应（`R1` 取 5°）、距离 0.5/1/2/3 m、高 1.2 m | 转台 + 扬声器，同网格 | 方位角以阵列坐标系定义，与 profile 的 `mics`/`channel_map` 一致 |
| 声源指向性 | 点源（全向）| 真人/扬声器有指向性 | 高频（> 4 kHz）允许 2–3 dB 偏差 [假设] |
| 噪声 | 外部噪声库按 SNR 加性混合；也可在房间内放噪声源 | 现场录背景噪（空调/风扇/多人 babble）| 长时平均谱差 ≤ 3 dB/倍频程 |
| 时钟 | 按 ppm 逐通道重采样注入（如 20 ppm）| 长录相位漂移测量 | 漂移曲线斜率一致（±20%）|
| 增益 | 逐通道 ±1 dB 随机 + 全局电平归一 | 校准后 `calib.json` | 校准后 `\|gain_db\|` ≤ 0.5 dB |
| 位置 | 标称坐标 + 扰动 `σ = 1% / 5% × d_min` 两档 | CAD + 脉冲法实测 | `ε_pos/d_min ≤ 1.5%`（⟨R1⟩ 等价 0.68 mm，仅示例，**不写绝对 mm**）|
| 自噪声 | 加 `sigma2_awgn` 或录设备本底 | 静音房长录本底（dBov/Hz）| 本底谱差 ≤ 3 dB |

### 4.4 参数化仿真（任意几何 / 任意采样率）

| 仿真项 | 参数化方式 | 约束 |
| --- | --- | --- |
| 阵列坐标 | 把 `MAD.geometry.mics`（mm→m）直接传给 `MicrophoneArray` 或 `circular_2D_array` / `linear_2D_array` 等构造函数 | 不区分几何类型，任意坐标均可；坐标即真值，不做"标准几何"假设 |
| 采样率 | `ShoeBox(..., fs=MAD.sampling.fs)`；**默认 `fs=8000`，必须显式传** [已验证] | 48 kHz 时 RIR 长度按秒换算，内存按 fs 线性增长 |
| 声源网格 | 方位步长按 `Δθ ≈ λ_min/(2L)` 自适应 | 至少 24 点；DOA 精细评估 72 点 |
| 帧参数 | 与 `MAD.frame` 完全一致，仿真与实时共用同一 N/H/窗 | 不一致则离线与实时结论不可互认 |
| 失配 | 位置 σ 用 `d_min` 的百分比（1% / 5%）、增益 dB、时钟 ppm | 与 1.5 的归一化误差预算逐项对应 |
| 输出 | N 通道 WAV + 真值 JSON（az/el/距离/SNR/RT60/失配量）| 目录按 `array_id` 隔离 |
| 缓存 | RIR 缓存键 =（房间, `array_id`, 方位, fs）| RIR 是主要耗时项，必须缓存 |

### 4.5 仿真可信度自检（防止"仿真过乐观"）

- 在同一测试集上分别跑「真实采集」与「仿真」，用**同一**基线算法（如 DAS + 单通道 NS），比较增益量级：若仿真相对提升比真实高出 > 5 个百分点（STOI），说明失配注入不足，须加大增益/位置/混响失配 [假设，阈值待算法侧确认]。
- 固定随机种子与 RIR 缓存（RIR 计算是主要耗时项，缓存后按"房间 ID + 阵列 ID + 方位"索引）。
- 每个仿真条件同时产出「理想条件」与「失配条件」两套，报告必须成对给出。

---

## 5. 算法模块与系统之间的接口契约（可执行定义）

> 本节是算法团队与系统团队之间**唯一有约束力的部分**。字段名、单位、量纲、取值范围一经确认即冻结，变更走 `contract_version`。
> 契约内**不出现**具体几何或采样率数值——所有取值来自 `MAD` 与 `calib`（第 1 章、2 章）。

### 5.1 全局约定

| 约定项 | 定义 |
| --- | --- |
| 契约版本 | `contract_version = "1.0"`（semver）；主版本不一致直接拒绝启动 |
| 采样率 | `fs = MAD.sampling.fs`（8000/16000/32000/48000）；全链唯一，禁止隐式重采样 |
| 边界格式 | 采集/落盘边界：`int16` 小端交织（通道数 = `MAD.sampling.channel_count`）；算法边界：`float32` planar，量纲 `[-1.0, 1.0]` |
| 满幅定义与电平单位（D-27 收口）| **全文唯一单位：dBov**。`0 dBov = 过载点（满幅方波）RMS = 2^(bit_depth−1) LSB`；`L_dBov = 20·log10(rms / 2^(bit_depth−1))`。换算：`dBov = dBFS_RMS − 3.01`（对方以满幅正弦 RMS 为 0 dBFS 时，因正弦峰均比 3.01 dB）；`dBov = dBFS_peak − crest`（crest = 峰值因数，满幅正弦 3.01 dB，语音典型 12 dB [假设]）。来源：算法侧 `algorithm.agc.target_dbov` 与总纲 CT-6 均以 dBov 计 |
| 通道顺序 | 按 `MAD.sampling.channel_map`：`mic*` 进算法（顺序 = `mics[]` 下标），`ref`/`processed` 仅旁路使用 |
| 角度定义 | 方位 `az`：0° = +x，逆时针为正，范围 `[-180, 180)`；俯仰 `el`：0° = 水平面，向上为正，`[-90, 90]` |
| 坐标系 | 右手系，x 朝阵列正前方，y 朝左，z 朝上；单位 mm（与 `MAD` 一致） |
| 时间 | 逻辑时间 = `seq × hop / fs`（s）；`t_ns` 一律 int64、纳秒、`CLOCK_MONOTONIC` |
| 增益纪律 | 算法链内部**禁止隐式 AGC**；任何施加的增益必须写回 `gain_db` 字段 |
| 输出电平 | 处理后峰值 ≤ −1 dBov；长时 RMS 目标 **−29 ~ −23 dBov**（上限 −23 dBov 与算法侧 AGC 目标一致；按换算式等于旧记法 −26 ~ −20 dBFS_RMS，本文不再使用 dBFS 记法）|
| 定点纪律 | 若端侧走定点，误差判据见 6.6 |

**命名注（总纲 C-07 / D-02，全文唯一别名行）**：本文一次拆分后的三个频段量即 MAD 字段 `limits.f_dir_hz`（#43，**对外能力**：该几何具备指向性的最低频率，用于能力矩阵与预期管理）、`limits.f_gate_hz`（#44，**算法内部限幅下界**：低于它强制单通道输出）、`limits.f_usable_hi_hz`（#45，**唯一带宽上界**，`= min(0.9·f_alias, 0.45·fs, f_max)`）。**旧名对照（仅本行保留，正文不再使用）**：`f_low` → `f_dir`，`f_low_gate` → `f_gate`，`f_use_max` → `f_usable_hi`。三者不可混用：对客户承诺只能用 `f_dir`，实现里做门限只能用 `f_gate`，带宽裁剪只能用 `f_usable_hi`。

### 5.2 音频帧契约 `AudioFrame v1`

| 字段 | 类型 | 单位/量纲 | 约束 | 说明 |
| --- | --- | --- | --- | --- |
| `contract_version` | string | — | `"1.0"` | 不匹配拒绝 |
| `array_id` | string | — | 与 `MAD.array_id` 一致 | 多阵列区分 |
| `profile_id` | string | — | 与 `MAD.profile_id` 一致 | 设备型号区分 |
| `stream_id` | string | — | 由 profile 定义 | 多流预留 |
| `seq` | uint64 | 帧计数 | 从 0 单调 +1，允许空洞 | 空洞 = 丢帧 |
| `t_start_ns` | int64 | ns | `CLOCK_MONOTONIC`，抖动 ≤ 2 ms | 帧首采样采集时刻 |
| `fs` | uint32 | Hz | 必须等于 `MAD.sampling.fs` | 全链唯一 |
| `n_ch` | uint16 | 通道 | 等于 `channel_map` 中 `mic*` 个数（2–32）| 算法入口通道数 |
| `n_frames` | uint32 | 采样点/帧 | 等于 `MAD.frame.frame_len` | 与 `hop` 共同决定延迟 |
| `hop` | uint32 | 采样点 | 等于 `MAD.frame.hop` | |
| `sample_format` | enum | — | `s16le` / `f32le`（24 bit 需 `s24le` 扩展）| 边界 `s16le` |
| `layout` | enum | — | `interleaved` / `planar` | 边界 `interleaved` |
| `channel_map` | string[] | — | 与 `MAD.sampling.channel_map` 逐项一致 | 长度 = 物理通道数 |
| `gain_db` | float32 | dB | −24 ~ +24 | 本帧已施加的增益 |
| `calib_id` | string | — | 非空 | 关联 `calib.json` |
| `crc32` | uint32 | — | — | 载荷校验 |

**帧参数推荐**

| 参数 | 推荐 | 可选范围 | 理由 |
| --- | --- | --- | --- |
| 帧长 N | 32 ms 对应值（@16k = 512）| 256 / 512 / 1024 / 1536（按 fs）| 频率分辨率恒为 31.25 Hz（32 ms）；DOA 需 ≥ 512 点 @16k 才有足够频点；更长帧增加延迟且违背准静态假设 [假设] |
| 帧移 H | N/3.2（@16k = 160，即 10 ms）| 128 / 160 / 256（按 fs 换算）| 输出粒度以毫秒表达，内部换算采样点 |
| 窗函数 | 分析/合成 sqrt-Hann（等价 Hann 的 WOLA）| Hann / Hamming | 满足 COLA，与 fs 无关 |
| 补零 | 0 | 0–2048 | DOA 可用 2N 补零提升峰定位精度 |
| 帧对齐 | 全局 hop 网格，`seq*H` | — | 保证离线/实时可复现 |

### 5.3 DOA / 空间信息契约 `DoaResult v1.1`（唯一生效版本）

> 与总纲 CT-5 对齐。**`v1.0` 仅作历史记录**（其 9 字段版无 `range_m`/`model`，已停止使用），本文不再兼容 `v1.0` 的消费方。

| 字段 | 类型 | 单位 | 约束 | 说明 |
| --- | --- | --- | --- | --- |
| `seq` | uint64 | — | 与 `AudioFrame.seq` 对齐 | 帧级同步 |
| `t_ns` | int64 | ns | `CLOCK_MONOTONIC` | 结果生效时刻 |
| `az_deg` | float32 | deg | `[-180, 180)` | 0° = +x，逆时针 |
| `el_deg` | float32 | deg | `[-90, 90]`；`coplanar` 固定 0 | |
| `conf` | float32 | 无量纲 [0,1] | — | 定义须算法侧给出（如峰值/次峰比归一）**[待确认]** |
| `valid` | bool | — | `conf < 阈值` 时 false | false 时下游回退单通道 |
| `method` | enum | — | `srp_phat` / `music` / `gcc_phat` / `fusion` | |
| `grid_step_deg` | float32 | deg | 按 `Δθ ≈ λ_min/(2L)` 自适应（`R1` 取 5）| 搜索网格步长 |
| `range_m` | float32 | m | `0.1–10.0`；`model=far_field` 时为 `null` | 距离估计（近场必有值）|
| `model` | enum | — | `far_field` / `spherical` / `exact` | 估计所用传播模型，须与 `MAD.near_field.mode` 一致 |
| `candidates[]?` | array\<object\>（`{az_deg, el_deg, score}`）| deg / 无量纲 | **可选**；长度 0–5；`score` 按降序、`score ∈ [0,1]` | 候选方位与分数（顶层 `az_deg` 为其中最优者）；**本方案不消费，但必须原样透传或留空，不得丢弃、不得重排序**（第三方 DOA 后端可借此保真）|
| `latency_ms` | float32 | ms | ≤ 32 | 该次估计的算法延迟 |

**版本与字段权威**：字段名以总纲 CT-5 为唯一权威；本表为 1.1 的消费视图，**`candidates[]?` 已按 CT-5 纳入为可选字段**（不因可选而升版，仍为 1.1）。

**`v1.0` 历史差异（仅供追溯）**：`v1.0` 只有 `az_deg/el_deg/conf/valid/method/grid_step_deg/latency_ms` 与 `seq/t_ns`，**无 `range_m`、无 `model`、无 `candidates[]`**；`v1.1` 增前三项以支持近场 profile 与第三方后端透传。

### 5.4 校准文件契约 `calib.json v1`

```json
{
  "contract_version": "1.0",
  "calib_id": "R1-20261218-0001",
  "asd_ref": "r1-4mic/asd/1.1",
  "device": {"model": "respeaker-usb-4mic", "fw": "6ch", "vid": "0x2886", "pid": "0x0018"},
  "fs": 16000,
  "mapping_verified": true,
  "mapping": ["processed","mic0","mic1","mic2","mic3","ref"],
  "directivity": {"measured": false, "table_ref": null, "rear_rejection_db": null},
  "geometry": {
    "type": "uca",
    "unit": "mm",
    "mics": [[-32,0,0],[0,-32,0],[32,0,0],[0,32,0]],
    "axis": {"x": "front", "y": "left", "z": "up"}
  },
  "channels": [
    {"ch": "mic0", "gain_db": 0.00, "delay_samples": 0.000,
     "eq_bands": [{"f_hz": 125, "gain_db": 0.0}, {"f_hz": 1000, "gain_db": 0.0}]},
    {"ch": "mic1", "gain_db": -0.42, "delay_samples": 0.021, "eq_bands": []},
    {"ch": "mic2", "gain_db": 0.18, "delay_samples": -0.011, "eq_bands": []},
    {"ch": "mic3", "gain_db": 0.55, "delay_samples": 0.007, "eq_bands": []}
  ],
  "env": {"temp_c": 23.5, "rh_pct": 45},
  "valid": {"from": "2026-12-18T10:00:00+08:00", "until": "2027-12-18T10:00:00+08:00"}
}
```

约束：`|gain_db| ≤ 12`、`|delay_samples| ≤ 0.5`（超出判为硬件异常）、`eq_bands` 覆盖 0.02–0.9 × `fs/2` 且 ≤ 1/3 倍频程密度；`mapping` 必须与 `MAD.sampling.channel_map`（旧称以 `ASD` 为前缀，见 1.2.5）逐项一致；`mapping_verified=false` 时只允许离线分析，不允许进实时链路；`calib_id` 必须与 `AudioFrame.calib_id` 一致，否则拒绝处理。

**字段集权威与防漂移（D-28 收口）**

| 项 | 归属 | 依据 |
| --- | --- | --- |
| `calib.json` 字段全集 | **以总纲 CT-6 为准**，本文不另行定义 | 避免第三套字段集（`mapping`/`mapping_verified`/`eq_bands` 在算法侧 CT-6 中曾缺失，已上报补入）|
| `self_noise_dbov` | **MAD #31（设备属性）**，不进 `calib` | 它是器件固有噪声，不是本机偏差 |
| `per_mic_gain_db`、`onaxis_gain_db`、`rear_rejection_db`、`directivity.table`、`measured` | **只放 `calib.directivity`** | V18 禁止进 MAD：MAD 只描述指向性形状（相对量），绝对值属测量结果 |
| `eq_bands`、`mapping`、`mapping_verified` | `calib` 必含 | 本文 5.1/5.2 的增益与通道语义依赖它们；缺失则 `E_CALIB` |
| `calib_verified`（MAD #32）与 `mapping_verified`（本文） | **两级校验**：前者是 MAD 层的"整体标定已验"，后者是标定记录中的"通道映射已核" | **[待核]** 两者关系需 CT-6 明确；本文暂要求同时为 true 才进实时链路 |

### 5.5 处理管线分段与职责边界

| 段 | 输入 → 输出 | 系统侧职责 | 算法侧职责 |
| --- | --- | --- | --- |
| S1 采集 | N ch int16 → `AudioFrame` | 按 `channel_map` 取 `mic*`、时间戳、丢帧标记 | 无 |
| S2 校准 | `AudioFrame` → 已校准 M ch float32 | 施加 `gain_db`/`delay_samples`/`eq_bands` | 提供期望的校准语义与容差 |
| S3 前端 | M ch → VAD/DOA/噪声统计 | DC、HPF、帧调度 | VAD 与 DOA 算法、置信度定义 |
| S4 空间滤波 | M ch + DOA → 单通道 | 缓冲与延迟管理 | BF 算法（DAS/MVDR/GSC/后滤波） |
| S5 后处理 | 单通道 → 输出 | 电平归一、限幅、落盘/推送 | 单通道 NS/去混响 |
| S6 元数据 | 各段 → 事件总线 | 事件格式与持久化 | 关键中间量（`conf`、SNR 估计）|

### 5.6 一次处理的时序

```mermaid
sequenceDiagram
  participant ACQ as 采集 S1
  participant CAL as 校准 S2
  participant FE as 前端 S3
  participant BF as 空间滤波 S4
  participant PP as 后处理 S5
  ACQ->>ACQ: 读 N 采样点 x channel_count int16
  ACQ->>CAL: AudioFrame{seq, t_start_ns, gain_db, calib_id}
  CAL->>FE: 已校准 M ch float32
  FE->>BF: M ch + DoaResult{az, el, conf, valid}
  BF->>PP: 单通道增强信号
  PP->>PP: 峰值归一至 -1 dBov / RMS 目标
  PP-->>ACQ: 输出帧 + 元数据（同一 seq 回执）
  Note over ACQ,PP: 端到端预算：采集 20ms + 帧长 32ms + 算法 8ms + 输出 10ms ≈ 70ms
```

### 5.7 错误码与降级策略（必须实现，禁止静默失败）

| 码 | 触发条件 | 降级行为 |
| --- | --- | --- |
| `E_CONTRACT` | `contract_version` 主版本不符 | 拒绝启动 |
| `E_MAD` | `MAD` 校验失败（R01–R15）| 拒绝启动 |
| `E_FS` | `fs != MAD.sampling.fs` 或不在枚举内 | 拒绝启动（不重采样）|
| `E_CHMAP` | `channel_map` 与 `MAD`/`calib` 不一致，或 `mic*` 缺失 | 降级单通道 + `NS` |
| `E_CALIB` | `calib` 缺失/过期/序列号不符/`mapping_verified=false` | 降级单通道 + 告警 |
| `W_TS_JITTER` | `t_start_ns` 抖动 > 2 ms | 继续，标记该帧时间戳不可信 |
| `W_DOA_LOWCONF` | `conf < 阈值` 或 `valid=false` | 保持上一 DOA（≤ 500 ms），超时后回退 DAS 正前方或单通道 |
| `E_OVERRUN` | `seq` 空洞 | 用 `seq` 重建时间轴，BF 权重复位（避免历史样本错位）|

---

## 6. 测试与评估环境、验证矩阵与端侧部署

### 6.1 环境搭建清单

| 类别 | 条目 | 规格要求 | 用途 | 许可证 / 使用边界（D-10 收口）|
| --- | --- | --- | --- | --- |
| 声学环境 | 低混响间/消声箱 | RT60 < 0.15 s，本底 < 30 dBA | 校准、单元测试、DOA 绝对精度 | 不适用 |
| 声学环境 | 会议室 / 客厅 | RT60 0.3–0.6 s，尺寸实测 | 主评估场景 | 不适用 |
| 声学环境 | 车载或小空间 | 1.4 × 1.2 × 1.2 m 级 | 近场与强反射鲁棒性 | 不适用 |
| 机械 | 转台 | 角度精度 ≤ 1°，步进 5°，承载阵列 | 方位扫描 | 不适用 |
| 机械 | 支架/云台 | 阵列高度 1.0–1.5 m 可调 | 与嘴高对齐 | 不适用 |
| 声源 | 扬声器 + 功放 | 100 Hz–8 kHz ±3 dB，THD < 1% | 扫频/粉噪/语音回放 | 不适用 |
| 声源 | 标准声源/声级计 | 94 dB SPL @ 1 kHz 校准 | 绝对声压级（SPL→dBov 映射）| 不适用 |
| 量具 | 激光测距/卡尺 | ±0.5 mm | 几何与距离测量 | 不适用 |
| 采集 | 被测阵列（按 profile 准备） | 每个 profile ≥ 2 台，固件版本登记 | 批次一致性 | 固件许可状态见总纲 §8.4 待核项（`usb_4_mic` 固件是否受 Apache-2.0 覆盖）**[待确认]** |
| 采集 | 参考麦（全指向） | 校准过的测量麦 | 参考信号与 SNR 计算 | 不适用 |
| 环境监测 | 温湿度计 | ±0.5 ℃ / ±5% RH | 空气吸收与声速 | 不适用 |
| 主机 | Linux x86 | ALSA、Python 3.10+、numpy/scipy | 采集与仿真 | 不适用 |
| 软件 | pyroomacoustics | 本仓库版本 | 仿真、DOA 基线、指标 | **宽松许可（有 LICENSE 文件）** → 按总纲 §8.4 **用法①直连**：只放 `third_party/`，经 adapter 接入；产品构建不包含、不链接 |
| 软件 | BeamformIt | cmake + libsndfile 编译 | 多通道基线（GCC-PHAT + filter&sum）| **无 LICENSE（仓库内无许可文件，本地已核）** → 按 §8.4 **用法②外部进程**：仅命令行调用，入出仅 wav/config/文本；**不 import、不复制、不链接** |
| 软件 | Sound_Localization_Algorithms（`.m`）| Octave/MATLAB，可选 | **仅教学参考**；其 SRP-PHAT / GCC-PHAT 目录**仅有 README、无实现代码** [已验证] | **无 LICENSE（本地已核）** → 按 §8.4 **用法③仅思路**：**不作基线、不进环境依赖清单**；只允许提炼公开文献层面的公式（clean-room）|
| 软件 | 指标库 | `pystoi`、`pesq`、`si-sdr` 等外部包 | pyroomacoustics 仅内置 `snr`/`itakura_saito`/`pesq` 包装，无 STOI/SI-SDR [已验证] | 各包自身许可，研究期直连；进发布物前纳入 SBOM |

> **边界说明**：本表中"无许可"的两项（BeamformIt、Sound_Localization_Algorithms）**只能按用法②/③存在于研究期**；产品化前不得链接其代码或编译产物，公式引用须在文档标注出处（总纲 §8.4 复核关卡 G3 前完成三色清单）。

### 6.2 验证矩阵（阵列 × 采样率，通用层最低覆盖要求）

**最低覆盖要求（缺一不予验收）**：几何覆盖 `ULA / UCA / DMA / 3D` 各至少 1 组；`M` 覆盖 2 / 4 / 6 / 8；`fs` 覆盖 8 / 16 / 32 / 48 kHz 各至少 1 组；且必须包含 **4 组硬拒绝用例**（V12a–V12d，分别命中 R02 / R03 / R10 / R13）。**v0.3/v0.4 修订**：原"`f_dir > f_alias` 的非法组合"经复核**不可构造**（规则几何下 `L ≥ d_min` 恒成立，见 R09 注），已废弃；V12b 改用总纲 P15 的 `M=2 / d=4 mm`，既命中 R03 的硬拒绝，又覆盖"无有效空间频段"告警分支（D-13 收口）。

| 编号 | 几何 | M | 关键尺寸 | fs | 帧长/hop | 覆盖目的 | 优先级 | 数据来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | ULA | 2 | d = 20 mm | 16k | 512/160 | 最小可用、镜像模糊基线 | P0 | 仿真 |
| V02 | ULA | 4 | d = 46 mm（L = 138 mm，按总纲 C-02）| 16k | 512/160 | 经典消融基线（易解析）| P0 | 仿真 |
| V03 | UCA | 4 | r = 32 mm | 16k | 512/160 | `R1` 实物对齐 | P0 | 仿真 + 实物 |
| V04 | UCA | 6 | r = 40 mm | 16k | 512/160 | 麦数扩展（M 影响）| P1 | 仿真 |
| V05 | UCA | 8 | r = 50 mm | 48k | 1536/480 | 48 kHz + 大孔径 | P1 | 仿真 |
| V06 | ULA | 8 | d = 15 mm | 48k | 1536/480 | 48 kHz 高频无混叠上限 | P2 | 仿真 |
| V07 | DMA | 3 | d = 10 mm（`d_max` = 20 mm）| 16k | 512/160 | DMA 基线（总纲 C-04 口径）+ 自噪声 | P2 | 仿真 |
| V08 | DMA | 3 | d = 10 mm（与 V07 同一几何，仅权重阶数不同）| 16k | 512/160 | 二阶差分权重（同几何消融）| P3 | 仿真 |
| V09 | 3D 任意 | 6 | 非共面 | 16k | 512/160 | 俯仰可辨 + 标定成本 | P2 | 仿真 |
| V10 | UCA | 4 | r = 32 mm | 8k | 256/80 | 低采样率回退路径 | P2 | 仿真 |
| V11 | ULA | 4 | d = 60 mm | 32k | 1024/320 | 32 kHz 中间档 | P2 | 仿真 |
| V12a | 非法配置 | 4 | `channel_map` 重复引用 `mic1`、缺 `mic2` | 16k | 512/160 | R02 硬拒绝 | P0 | 构造（无需信号）|
| V12b | 非法配置（总纲 P15 口径）| 2 | `d = 4 mm`（L = 4 mm）| 16k | 512/160 | **R03 硬拒绝**（4 mm < 5 mm）；同时 R09/V08 应报"无有效空间频段"（M=2 时 `f_dir = f_alias` 取等号）| P0 | 构造 |
| V12c | 非法配置 | 4 | `aperture_mm` 声明 200、坐标实算 64 | 16k | 512/160 | R10 硬拒绝 | P0 | 构造 |
| V12d | 非法配置 | 4 | `directivity.element = cardioid` 且无 `orientation_deg` | 16k | 512/160 | R13 硬拒绝（v1.1 新增）| P0 | 构造 |

**矩阵执行策略**：V01–V03、V12a–V12d 每轮回归必跑（P0，7 组 × 300 条）；P1/P2 按里程碑跑；每组产出"该几何的 DAS 基线 + 目标算法"两行，用于比较"性能是否随几何按预期变化"。V12a–V12d 的通过标准是**加载被拒绝且错误码正确**，产出为空。

### 6.3 通用层验收：「换一组参数仍能工作」

这是本期"通用能力"的**定义性验收**，不是附加项。

| 判据 | 内容 | 通过标准 |
| --- | --- | --- |
| A 零代码改动 | 只替换 `MAD` + `calib`（必要时加 scenario 配置），算法仓库无 diff | `git diff --stat` 为空 |
| B 契约自洽 | `MAD` 校验 R01–R15 全过；`AudioFrame`/`DoaResult`/`calib` 三份契约校验通过 | 无 `E_*` 错误码 |
| C 指标不崩 | 相对**该几何自身的 DAS 基线**：STOI 不下降超过 0.01；DOA MAE ≤ 该几何理论分辨率 × 2 | 见 6.5 指标表 |
| D 物理可解释 | 性能随 `f_alias`/`f_dir` 的变化落在预测区间内（如 48k 限带后高频收益归零属预期，不算回归）| 提交"几何-性能"对照表 |
| E 可复现 | 同随机种子两次运行 STOI 差 ≤ 0.005；离线与实时（同 N/H）结果 STOI 差 ≤ 0.01 | 自动比对 |

**执行方式**：把 6.2 的每个 V 编号做成一个参数化 CI job，输入为（`MAD`, `calib`, scenario 集），输出为一行指标；跨 V 汇总成"几何-性能"矩阵。**P0 组必须全过；P1 组 ≥ 80%；P2/P3 允许"几何不适配"的显式记录，但不允许崩溃或契约错误。**

**失败归因四分类**（用于定位是通用层缺陷还是 profile 问题）：

| 类别 | 表现 | 归属 |
| --- | --- | --- |
| 契约类 | `E_MAD`/`E_CHMAP`/字段缺失 | 通用层缺陷（接口没抽象干净）|
| 几何类 | 某些 `M`/`d` 下 DOA 精度骤降但契约正常 | 算法参数化不足（网格/带宽未随几何自适应）|
| 数值类 | 定点溢出、大 `M` 时矩阵求逆退化 | 端侧实现缺陷 |
| 实现类 | 只在该 profile 上通过，换参数即崩 | 存在硬编码，需回溯到 profile |

### 6.4 场景测试矩阵

| 维度 | 取值 | 规模（建议）|
| --- | --- | --- |
| 阵列 | 按 6.2 的 V 编号逐组统计（每组独立出表，禁止混算）| 见 6.2 |
| 方位 | 0–360° 步进 15°（24 点）；精细档 5°（72 点，仅 DOA）| 24 / 72 |
| 距离 | 0.5 / 1 / 2 / 3 m | 4 |
| SNR | −5 / 0 / 5 / 10 / 20 dB | 5 |
| RT60 | 0.2 / 0.4 / 0.6 s | 3 |
| 干扰 | 无 / 同向 / 60° 偏离 / 对称双侧 | 4 |
| 失配 | 理想 / 位置 ±0.5 mm / 位置 ±2 mm + 增益 ±1 dB / 20 ppm 时钟 | 4 |
| 说话人 | ≥ 10 人（男女各半）、≥ 5 种语言口音 | 10 |

全组合约 24×4×5×3×4×4 ≈ 2.3 万条/组（不含说话人维度），再乘 6.2 的 V 组数，不可全跑。**分层策略**：基线层（每维取 3 个代表值，约 300 条/组）+ 全量层（仅对入围算法跑，按维度分组抽样 3000 条）+ 定向层（失败样例复现）。

### 6.5 指标与门槛（建议值，需算法侧确认）

| 指标 | 定义/量纲 | 工具 | 建议门槛（相对基线 DAS）| 标注 |
| --- | --- | --- | --- | --- |
| STOI / ESTOI | 无量纲 0–1 | `pystoi` | +0.03 绝对提升 | 建议 |
| PESQ | −0.5–4.5（8 kHz NB / 16 kHz WB）| `pesq` | +0.2 | 建议；48 kHz 需降采样到 16 kHz 计分，降采样仅用于打分、不进入处理链 |
| SI-SDR | dB | 外部实现 | +1.5 dB | 建议 |
| WER | %（接 ASR）| 现成 ASR | 相对下降 ≥ 10% | 建议 |
| DOA MAE | deg | 自研脚本 | ≤ 10°（SNR ≥ 5 dB，RT60 ≤ 0.4 s）| 建议 |
| DOA 命中率 | ±10° 内占比 | 同上 | ≥ 85% | 建议 |
| 白噪声增益 WNG | dB | 由权重向量算 | 记录，不设门槛 | 需实测 |
| 阵列增益 | dB（输出 SNR − 单通道 SNR）| 自研 | ≥ 4 dB（SNR 0 dB，RT60 0.4 s）| 建议 |
| 算法延迟 `L_algo` | ms | 打点 | **= 32 ms（仅 `L_frame`，与总纲/算法侧一致）**；**上限门槛 ≤ 40 ms**（含 `L_proc` 余量 8 ms）| 契约（总纲 C-10）|
| 端到端延迟 `L_e2e` | ms | 打点 | ≤ 100 ms（**含 hop 平滑的 50 ms 配置落在此预算内**）| 契约（总纲 C-10 拆分）|
| RTF | 处理时长/音频时长 | 打点 | ≤ 0.25（端侧目标机）| 建议 |

**四级评估流程**

```mermaid
flowchart TD
  L1["L1 纯仿真：RIR + 干声 + 噪声"] -->|"过门槛"| L2["L2 半实物：实测 RIR 卷积 + 实测噪声"]
  L2 -->|"过门槛"| L3["L3 实物回放：转台 + 扬声器，固定说话人"]
  L3 -->|"过门槛"| L4["L4 真人现场：多说话人、走动、真实背景"]
```

### 6.6 端侧部署形态与资源约束

#### 6.6.1 部署形态（与具体阵列无关）

| 形态 | 硬件假设 | 可承载算法 | 典型场景 | 约束要点 |
| --- | --- | --- | --- | --- |
| A：阵列 + 主机 | x86/ARM 主机，算力充足 | 全套（SRP-PHAT + MVDR + DL 后滤波）| 一期可行性验证、PC 端产品 | 无算力压力，重点是延迟与缓冲 |
| B：嵌入式 SoC | 4×Cortex-A53/A55 @1.2–1.8 GHz，1–2 GB DDR，Linux | STFT + DAS/MVDR + 单通道 NS；轻量 DOA，`M ≤ 8` | 智能音箱、会议终端 | 单核占用、内存带宽、DVFS 一致性 |
| C：DSP/MCU | Cortex-M7 @480 MHz，512 KB–1 MB SRAM，定点 | 固定波束 + 单通道 NS；不做自适应 DOA，`M ≤ 4` | 低成本模组、耳机/车载麦 | 必须定点；禁动态分配内存 |
| D：硬件 BF + 端侧后处理 | 器件内置 BF/NS/DOA（同类 XVF3000）+ 轻量 MCU | 器件 BF 输出 + 端侧后滤波 | 最低成本形态 | 固件黑盒，需实测其 BF 特性与延迟 [假设]；不可旁路则只能做产品形态 |

**形态选择规则（替代 v0.1 的"硬件基线"逻辑）**：先由 profile 声明 `M`、`fs`、可否旁路前处理，再按 6.6.2 的公式算算力/内存，最后对号入座。**不存在"默认形态"**。

#### 6.6.2 资源估算公式（任意几何/采样率可算）

| 资源 | 唯一算式（总纲 §3.4 `D14`/`D15`）| `R1` 复算（M=4, fs=16k, N=512, H=160, A=72, U=8, L=4）| 说明 |
| --- | --- | --- | --- |
| 帧率 / 频点 | `fr = fs/hop`；`K = N/2+1` | fr = 100 Hz；K = 257 | |
| FFT | `5·(N/2)·log2(N)·4` 实乘加/帧 | ≈ 4.61 MMAC/s | 与 M 线性 |
| Beam（复权）| `M·K·4` | ≈ 0.41 MMAC/s | 含分数延时 |
| Cov（协方差）| `M²·K·4` | ≈ 1.64 MMAC/s | 仅 MVDR/GSC（`κ_cov`）|
| Solve（求解）| `M³·K/U·4` | ≈ 0.82 MMAC/s | 仅 MVDR/GSC（`κ_solve`）|
| NLMS | `(M−1)·L·K·4` | ≈ 1.23 MMAC/s | 仅 GSC（`κ_nlms`）|
| Post（后滤波）| `10·K` | ≈ 0.26 MMAC/s | 与 M 无关 |
| DOA | `(fs/hop)·(A/24)·3·N·log2(N)` | ≈ 4.15 MMAC/s（再乘 `κ_doa`）| SRP `κ_doa`≈1.4；GCC 1.0 |
| **算力合计** | `fr·(FFT + κ_beam·Beam + κ_cov·Cov + κ_solve·Solve + κ_nlms·NLMS + Post)/1e6 + κ_doa·DOA/1e6` | **DS 5.28**（4.61+0.41+0.26）/ **DOA 4.15** / **`R1`（DS+DOA）9.42** / **GSC 8.98** / **GSC+DOA 13.12 MMAC/s**（**与总纲 v2.8 一致；13.54 已作废**——原因是 `κ_beam` 重复计量）| **单位统一 MMAC/s（1 MAC = 2 FLOP）**；分项必须显式入式，`κ` 只是同分项内的实现倍率（总纲 D-31 收口）|
| 内存 | 总纲 `D15` 三段式：状态 + 采样缓冲 + 系数表 | 常驻 ≤ 8 MB；1 s 多通道缓冲 = 256 KB；DL 模型 ≤ 5 MB | 禁运行期 malloc；预分配池 |
| 功耗 | `P_SoC × 利用率` | BF 部分 ≤ 80 mW [估算]；整机 ≤ 2 W；形态 C ≤ 30 mW | 必须实测 DVFS |
| 算法延迟 `L_algo` | `L_frame`（**只计帧长**）| **32 ms**；加 `L_proc` 8 ms 后 40 ms 作为**上限门槛**（非目标值）；含 hop 平滑的 50 ms 归入 `L_e2e` | 总纲 C-10 口径，见 6.5 |
| 端到端延迟 `L_e2e` | 采集缓冲 + `L_algo` + 输出缓冲 | ≈ 70 ms（上限 100 ms）| 语音交互体验上限约 150 ms [假设] |
| 抖动/丢帧 | — | 抖动 ≤ 10 ms；丢帧率 < 0.1%（10 min）| ALSA period 与调度优先级需固定 |
| 定点化 | — | 定点 vs 浮点 STOI 下降 ≤ 0.01、PESQ 下降 ≤ 0.1 | 形态 C 强制；形态 B 可选 |
| 采样率 | 固定为 `MAD.sampling.fs`（旧称前缀 `ASD`，仅历史溯源），端侧禁止重采样 | 16000 [R1] | 与 5.1 一致 |

> **旧值作废（D-14 收口）**：v0.3 及以前本文写的"**≤ 30 MMAC/s**"是 **360 方位档 + `MFLOP/s` 与 `M 复乘/s` 混算**的产物，与总纲 C-06 冻结口径不可比，**已作废，不再引用**。本文不再维护独立算力表，一律以上式（总纲 D14）复算；表内 `R1` 列逐项相加后与算法侧自洽：**DS 5.28 / DOA 4.15 / `R1`（DS+DOA）9.42 / GSC 8.98 / GSC+DOA 13.12 MMAC/s**；**GSC 8.98 / GSC+DOA 13.12 与总纲 v2.8 一致**，总纲旧值 13.54 因 `κ_beam` 在 GSC 路径上重复计量而作废，本文不再引用。（v0.4 曾引用"DS 9.0、GSC 18–23"，该组数值已作废。）

**部署形态边界（写进总体计划的产品决策）**

- 形态 D（器件内置 BF）虽成本最低，但 BF 为黑盒，**无法做算法可解释的消融**，因此只能作为"产品降本形态"，不能作为"算法验证形态"。
- 一期可行性验证落在形态 A（阵列 + 主机），把算法结论与硬件解耦；内核移植到形态 B/C 属于成本工程，不承担算法风险。
- **`M` 与 `fs` 的任何上调都要重算 6.6.2 的公式**，不允许沿用 `R1` 的预算数字（这是 v0.1 的主要遗留问题之一）。

---

## 7. 需要算法侧配合的点

### 7.1 职责边界（先对齐，再谈排期）

- **音频系统侧负责**：采集与时间戳、通道映射机制、标定（增益/延迟/几何）、`MAD`/profile 管理与校验、仿真与实采工具链、接口契约实现、评估平台、端侧集成与资源测量、授权与后台联动的接入点。
- **算法侧负责**：VAD、DOA、空间滤波（DAS/MVDR/GSC 及其自适应）、单通道后滤波、参数自适应策略、置信度定义、定点化方案；**并且必须只消费 `GeometryContext`，不得假设 `M=4` / `fs=16000`**。
- **共同负责**：指标口径与门槛、通用层验收（6.3）、失败样例归因、降级策略。

### 7.2 待办清单（需算法团队逐项确认，含验收标准）

| 编号 | 事项 | 为什么必须现在定 | 交付物 | 验收标准 | 优先级 |
| --- | --- | --- | --- | --- | --- |
| A1 | 确认 `R1` 的通道映射与物理朝向（2.3 表），并确认通用层的映射校验机制（1.2.3）可覆盖任意 `channel_map` | 决定 DOA 符号与所有空间滤波的正确性，错了全盘错 | 实机脉冲法报告（含波形与峰位）| 四个方向均与映射表一致，误差 ≤ 1 采样；换一份 `channel_map` 后无需改代码即可通过校验 | P0 |
| A2 | 确认帧参数策略：32 ms 帧 + 10 ms hop + sqrt-Hann，`R1` 取 512/160，其他 fs 按 1.3.2 换算 | 影响延迟、频点、与离线一致性 | 书面确认 + 换算表 | 与 5.2 一致，且 8/16/32/48 kHz 四种 fs 均能给出合法组合 | P0 |
| A3 | 确认 `DoaResult.conf` 的定义与阈值 | 下游降级完全依赖它 | 公式/伪代码 + 阈值 | 在 RT60 0.4 s、SNR 5 dB 下误触发率 ≤ 5% | P0 |
| A4 | 确认算法延迟预算拆分（DOA / BF / 后滤波），并说明随 `fs`、`M` 的变化趋势 | 端到端 100 ms 是产品硬约束 | 延迟表（ms，逐模块 + 换算公式）| `L_algo` = 32 ms（仅帧长），**上限门槛 ≤ 40 ms**；其他几何按公式外推 ±20% 内 | P0 |
| A5 | 确认 `calib.json` 语义与容差（5.4），含 `mapping_verified` 的判定口径 | 标定是仿真/实采对齐的前提 | 对 schema 的书面确认或修订 | 算法侧能直接消费且无需额外转换 | P1 |
| A6 | 确认指标口径与门槛（6.5 全部"建议"项）| 否则评估结论无法被认可 | 指标清单 + 门槛 + 统计口径（均值/中位数/置信区间）| 双方签字 | P1 |
| A7 | 确认基线定义（各几何自身的 DAS、BeamformIt、器件内置 BF 三选一或并列）| 没有基线就没有"提升" | 基线实现与结果包 | 基线可一键复现（固定种子），且随 `MAD` 参数自动生效 | P1 |
| A8 | 提供仿真脚本与本底噪声建模方式 | 防止仿真过乐观（4.5）| 脚本 + RIR 缓存 + 本底谱 | 他人机器上可复现同一 STOI（±0.005） | P1 |
| A9 | 确认定点化方案与误差容忍 | 形态 C 的可行性与成本 | 定点设计说明 + 对比数据 | 定点 vs 浮点：STOI 降 ≤ 0.01、PESQ 降 ≤ 0.1，无溢出 | P2 |
| A10 | 确认降级与失败模式（5.7 全部）| 产品稳定性底线 | 状态机说明 | 每类错误码有对应可观测行为 | P1 |
| A11 | 确认低频策略：`f < f_dir` 时空间滤波退出、单通道方法接手（1.3.4）| 决定"阵列增强"能做到什么 | 频段分工说明 | 给出 0.5 `f_dir` 以下频段的预期收益（STOI 分段）| P1 |
| A12 | 确认算法包的交付形态与授权埋点（`.so` / AAR / ONNX / 源码）| 与云端注册授权、管理后台联动的前提 | 接口说明 + 埋点位置 | 授权校验不阻塞音频线程，离线宽限期行为明确 | P2 |
| A13 | **通用化自检**：列出算法中所有"隐式假设"（`M=4`、`fs=16k`、共面、间距 32 mm 等）并逐条改为 `GeometryContext` 读取 | 这是"通用能力"能否成立的核心 | 假设清单 + 改造点列表 | 清单中的每一项都能在代码中定位到读取处；`grep` 无字面量 16000 / 4 | P0 |
| A14 | 确认 `M` 变化时的算法退化策略（`M=2` 只做 1 维、`M=8` 的 DOA 代价与网格、`M>4` 的 MVDR 稳定性）| 决定能力矩阵（1.3.3）里"有条件"格子的真实边界 | 各 `M` 的支持声明表 | 6.2 的 V01–V05 全部跑通且指标在 C 判据内 | P0 |
| A15 | 确认与 `fs` 相关的频带策略（限带边界、`f_alias` 以上如何处理、48 kHz 是否只跑 ≤ 8 kHz 子带）| 决定 48 kHz 是否可用 | 频带策略说明 | 6.2 的 V05/V06/V10/V11 均能给出明确行为 | P1 |
| A16 | 确认 DOA 网格自适应规则（步长随 `L`、`f_alias` 变化）与 `M` 增大时的算力上限 | 否则大 `M`/大孔径下要么精度不够要么跑不动 | 规则 + 复杂度表 | 72 方位 @M=4 的耗时 ≤ 3 ms；M=8 时不超预算 2 倍 | P2 |

### 7.3 风险清单

| 风险 | 触发条件 | 影响 | 缓解 |
| --- | --- | --- | --- |
| 通道映射/物理朝向错误（`R1`）| 2.3 的几何朝向与实机不一致 | DOA 全反、BF 抵消而非增强 | A1 先做；所有结果先过脉冲法自检 |
| **通用层被单产品反向绑架** | 为赶进度把 `M=4`/16 kHz/32 mm 写进算法内核 | "通用能力"退化为"单产品实现"，换硬件要重写 | A13 假设清单 + 6.3 验收（零代码改动）+ 失败归因四分类；代码评审禁止字面量 |
| 固件前处理未真正旁路（`R1`）| 参数写入失败或固件忽略 | 改进不可归因、指标虚高 | 每次实验前回读参数并留痕；用"固件处理音 vs 自研输出"双路对比 |
| 仿真过乐观 | 失配注入不足 | 实采收益远低于报告 | 4.5 自检 + L2 半实物必过 |
| 低频预期落空 | 孔径 < λ/2（取决于几何，不是 `R1` 独有）| 用户感知"没变好" | A11 频段分工 + 分段指标；对每个 profile 单独给出 f_dir |
| 端侧资源超预算 | 引入 DL、360 方位 DOA 或 `M ≥ 8` | 形态 B 跑不动 | 用 6.6.2 公式逐几何重算；DOA 用 72 方位 + 抛物线细化 |
| 多设备/多阵列需求 | 产品要求分布式拾音 | 时钟无法共享 | 通用层不承诺多流相干；多设备单独立项 |
| 固件变体增益差异（`R1`）| 6.02 dB / 12.04 dB 变体混用 | 绝对电平与仿真不一致 | 每台设备登记固件与增益变体，进 `calib` |

---

## 附录 A：已验证事实清单（`R1` profile 取证，便于架构师复核）

> 说明：项目**已接入 9 个仓库**，本文直接核对的是其中 4 个（usb_4_mic_array、pyroomacoustics、BeamformIt、Sound_Localization_Algorithms），**用于支撑 `R1` 这一份 profile 与通用层的仿真工具链**；它们不构成"通用层必须如此"的依据。其余 5 仓（含 `beamformers`、`beamforming_2` 等通用层参考实现）的结论以 `00-repo-analysis.md` §7 与算法侧逐仓分析为准；**本文只引用结论、不重复分析过程，全文不作任何范围承诺**。凡涉及具体几何/采样率/通道数的条目，一律按 `R1` 取值理解。

| # | 事实 | 位置 |
| --- | --- | --- |
| A1 | 4 麦、USB、内置 AEC/VAD/DOA/BF/NS、16000 Hz | [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L9-L14) |
| A2 | 1ch / 6ch 固件的通道含义 | [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L34-L38) |
| A3 | XVF3000 flash 代际与 DFU 兼容性 | [README.md](file:///workspace/usb_4_mic_array-xzmxofgg/README.md#L40-L50) |
| A4 | 可调参数全集（AGC/AEC/NS/HPF/VAD/DOA，含范围与默认值说明）| [tuning.py](file:///workspace/usb_4_mic_array-xzmxofgg/tuning.py#L19-L61) |
| A5 | USB 厂商控制口读写实现（含 float 尾数/指数编码）| [tuning.py](file:///workspace/usb_4_mic_array-xzmxofgg/tuning.py#L70-L132) |
| A6 | VID 0x2886 / PID 0x0018 | [tuning.py](file:///workspace/usb_4_mic_array-xzmxofgg/tuning.py#L140) |
| A7 | 采集示例：6ch / 16 kHz / paInt16 / 块大小 fs/100；原始麦取 0-based 索引 1–4 | [test/rms.py](file:///workspace/usb_4_mic_array-xzmxofgg/test/rms.py#L19-L50)、[test/rms.py](file:///workspace/usb_4_mic_array-xzmxofgg/test/rms.py#L68-L69) |
| A8 | `R1` 几何 ±0.032 m、mapping=(2,3,4,5)、fs=16000、hop=128 | [odas.cfg](file:///workspace/usb_4_mic_array-xzmxofgg/odas.cfg#L9-L92) |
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
| B1 | 单流内 M 个通道共用同一 ADC 时钟（`R1`：4 通道），无通道间漂移 | 需动态对齐，端侧复杂度上升 | 1 kHz 正弦长录 10 min，检查通道相位斜率 | 一期首周 |
| B2 | 异步传输导致主机侧时间戳抖动 10–50 ms | 分帧错位 | 采集 10 min，统计 `t_start_ns` 与 `seq*hop/fs` 偏差 | 一期首周 |
| B3 | `R1` 6ch 固件原始四路未施加额外增益（或变体可识别）| 仿真绝对电平与实采不符 | 标准声级计 94 dB SPL，比较两路 RMS | 一期首周 |
| B4 | 器件前处理可全部可靠旁路（通用层要求"能旁路则必须旁路"）| 算法改进不可归因 | 写后回读 + 对比"AEC/NS 开/关"输出差异 | 一期首周 |
| B5 | `R1` 通道映射与物理朝向符合 2.3 | DOA 全反 | 脉冲法（见 A1） | P0，先做 |
| B6 | 远场假设在 0.5 m 以上成立 | 近场需球面波模型 | 0.3/0.5 m 对比 DAS 与近场模型差异 | 一期 |
| B7 | 20 ppm 时钟偏差为多流典型值 | 多流方案评估失真 | 晶振规格书 + 实测漂移 | 多流立项时 |
| B8 | 端侧 A53 单核占用 ≤ 8% 可达（`R1` 规模）| 形态 B 需降规格或加 NPU | 原型实测 RTF 与 CPU 占用 | 二期 |
| B9 | 用户可接受端到端 ≤ 100 ms | 需改帧长/hop，牵动契约 | 主观听测 + 交互测试 | 二期 |
| B10 | 算法可仅依赖 `GeometryContext` 工作（无隐式 `M`/`fs` 假设）| 通用层退化为单产品实现 | 6.3 判据 A（换 `MAD` 零代码改动）| P0 |
| B11 | 48 kHz 下 `frame_len = 1536`（非 2 的幂）可走补零/混合基 | 需改 2048 帧，延迟 +10.7 ms | 原型验证 FFT 路径与延迟 | P1 |
| B12 | 任意 `M`（2–8）在 32 ms 帧内 MVDR 协方差估计可稳定（需对角加载）| 大 `M` 时自适应失效 | 仿真对比 M=2/4/8 的 WNG 与零陷深度 | P1 |

## 附录 C：待冻结的开放问题（提交总体计划）

1. 通用层的采样率集合是否需要扩到 96 kHz？（当前枚举 8/16/32/48 kHz；扩展只影响 1.3.2 的换算表与端侧预算）
2. 是否需要多阵列/分布式拾音？通用层**不承诺**多流相干；若需要，时钟同步需单独立项（3.3）。
3. 是否引入深度学习后滤波？这直接决定形态 C 是否可行、授权埋点是否需要在线校验。
4. ASR 是否在同一端侧进程内？决定输出电平目标（−29 ~ −23 dBov）与是否共享 VAD。
5. 云端注册授权与管理后台的校验点（启动一次 / 周期心跳 / 每次会话），需要与算法包交付形态（A12）一并确定。
6. 产品线规划：除 `R1` 外，车规/会议/耳机等形态是否各自新建 profile？`MAD` 与 `calib` 的版本维护责任人是谁。
7. 是否把 6.3 的"零代码改动"验收作为**每个新 profile 的准入条件**（建议：是，否则通用层会持续退化）。
