# MAD v1.2 变更意见（delta review）

> 评审对象：算法侧 v1.2 对 array descriptor 的修改（对方称 **MAD**，我方现行文档称 **ASD v1**）。
> 基准文档：[audio-system-plan.md](./audio-system-plan.md)（v0.2）、[revision-note.md](./revision-note.md)（v0.1→v0.2）。
> 本文只给**增量意见**，不重写全文；结论分"采纳 / 有条件采纳 / 不采纳"三档，逐项给理由。

## 0. 一句话结论

| 新增字段类 | 建议 | 归属 | 一句话理由 |
| --- | --- | --- | --- |
| `directivity` | **采纳**（schema 进 MAD，数值进 `calib`）| MAD 核心 + 标定 | 指向性是器件物理属性，决定导向矢量的幅度项，必须显式声明；但具体数值是单元级测量值 |
| `near_field` | **有条件采纳**（只收"模型枚举 + 标称使用距离"）| MAD 核心（场景声明）| 使用距离是产品场景，属输入；但距离搜索网格是算法实现细节 |
| `beam.backend` | **不采纳进 MAD** | 算法私有配置 | 后端选择是算法策略，写进 MAD 会让 descriptor 变成"算法配置单"，破坏"输入阵列参数 → 输出算法模块"的分层 |
| `doa.estimator` | **不采纳进 MAD**（仅保留由几何派生的频带上界约束）| 算法私有配置 + MAD 派生量 | 同上；估计器对应"算法模块"，而它可用的频带由 `f_alias` 决定，该约束已经由 MAD 提供 |

**两个必须先解决的不可行点**（详见第 7 节）：
1. 现行文档**没有 D01–D16 派生量清单**，也没有"8 个 profile"基线（只有 1 个 `R1`）。算法侧引用的编号体系与我方文档不对齐，必须先建对照表。
2. 对 L ≤ 0.1 m 的小孔径器件，`near_field` 在 16 kHz 下几乎无效（切换距离 < 0.2 m），4 个"近场 profile"可能只是名义近场，会把验证矩阵的覆盖面算错。

---

## 1. 四类字段的字段级定义（建议稿）

### 1.1 `directivity`（阵元指向性）

| 字段 | 类型 | 单位 | 枚举域 / 取值范围 | 必填 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `directivity.element` | enum | — | `omni` / `subcardioid` / `cardioid` / `supercardioid` / `hypercardioid` / `custom` / `per_mic` | 是 | `per_mic` 表示逐麦不同（器件混装）|
| `directivity.orientation_deg` | float32 | deg | 0–360，0 = +x | 条件 | `element ≠ omni` 时必填，与 `geometry.axis` 同坐标系 |
| `directivity.per_mic_orientation_deg` | float32[M] | deg | 同上 | 条件 | `element = per_mic` 时必填 |
| `directivity.onaxis_gain_db` | float32 | dB | −20 ~ +6 | 否 | 相对全向灵敏度，默认 0 |
| `directivity.per_mic_gain_db` | float32[M] | dB | −20 ~ +6 | 否 | 与 `calib.channels[].gain_db` 的**职责区分见 4.1** |
| `directivity.rear_rejection_db` | float32 | dB | 0–40，派生 | 否 | 由 element 类型查表得出，仅作校验用 |
| `directivity.f_max_hz` | float32 | Hz | 20 ~ 0.95·fs/2 | 否 | 指向性有效的频率上限（超出按全向处理）|
| `directivity.table` | object | dB | `{f_hz[], az_deg[], gain_db[][]}`，f 单调、1/3 倍频程密度 ≥ | 条件 | `custom` 时必填；控制 3 维器件 |
| `directivity.measured` | bool | — | true / false | 是 | false 时按理想模型，须在报告中标注 |

### 1.2 `near_field`（近场建模）

| 字段 | 类型 | 单位 | 枚举域 / 取值范围 | 必填 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `near_field.model` | enum | — | `far_field` / `spherical` / `exact` | 是 | `spherical` = 球面波前 + 1/r 幅度；`exact` = 逐阵元精确距离 |
| `near_field.nominal_range_m` | float32 | m | 0.1–10 | 条件 | `model ≠ far_field` 时必填（产品标称使用距离）|
| `near_field.range_sweep_m` | float32[] | m | 0.1–10，长度 1–8 | 否 | 该值属**算法私有**（见第 6 节）|
| `near_field.switch_distance_m` | float32 | m | 派生：`2L²·f/c` | 否 | 近远场分界（Fraunhofer），随 f 变；MAD 只给 `f_use_max` 处的值 |
| `near_field.fresnel_bands` | uint8 | 个 | 1–4 | 否 | 相位误差容限，默认 1 |
| `near_field.parallax_correction` | bool | — | true / false | 否 | 是否对逐阵元距离做幅度补偿 |

### 1.3 `beam.backend`（建议**不进** MAD，仅列定义供讨论）

| 字段 | 类型 | 单位 | 枚举域 / 取值范围 | 归属建议 |
| --- | --- | --- | --- | --- |
| `beam.backend` | enum | — | `fixed_das` / `mvdr` / `gsc` / `max_sir` / `rake` / `dl_mask` / `none` | 算法私有 |
| `beam.weights_source` | enum | — | `analytic` / `estimated` / `learned_file` | 算法私有 |
| `beam.diagonal_loading` | float32 | 相对值 | 1e−4 ~ 1e−1（相对 `trace(Φ)/M`）| 算法私有 |
| `beam.update_rate_hz` | float32 | Hz | 1 ~ `doa_rate` | 算法私有（受 MAD 的 `doa_rate` 约束）|
| `beam.null_constraints` | uint8 | 个 | 0 ~ M−2 | 算法私有 |
| `beam.model_ref` | string | — | 模型/权重文件标识 | 算法私有 |

### 1.4 `doa.estimator`（建议**不进** MAD，仅列定义供讨论）

| 字段 | 类型 | 单位 | 枚举域 / 取值范围 | 归属建议 |
| --- | --- | --- | --- | --- |
| `doa.estimator` | enum | — | `srp_phat` / `music` / `norm_music` / `cssm` / `tops` / `gcc_phat` / `frida` / `none` | 算法私有 |
| `doa.grid_step_deg` | float32 | deg | 0.5–30（建议 ≤ `Δθ` 的 1/3）| 算法私有（默认值由 MAD 派生量 D12 给出）|
| `doa.freq_band_hz` | float32[2] | Hz | ⊆ [`0.02·fs/2`, `min(0.9·fs/2, f_use_max)`] | 算法私有，**上界由 MAD 强制** |
| `doa.mode` | enum | — | `azimuth_only` / `azimuth_elevation` / `azimuth_range` | 算法私有（受 `geometry.plane` 约束）|
| `doa.max_sources` | uint8 | 个 | 1 ~ M−1 | 算法私有 |
| `doa.conf_metric` | enum | — | `peak_ratio` / `peak_to_sidelobe` / `entropy` | 算法私有 |
| `doa.conf_threshold` | float32 | 无量纲 | 0–1 | 算法私有 |

---

## 2. 加载期校验：新增 R11–R19 与既有规则修订

延续现行 R01–R10 编号（见主文档 1.2.2）。

### 2.1 新增规则

| 规则 | 内容 | 失败处理 | 关联字段 |
| --- | --- | --- | --- |
| **R11** | `directivity.element = omni` 时 `per_mic_*`/`table` 必须缺省或全 0；`custom` 时 `table` 必填且 `f_hz` 单调递增、覆盖 0.02–0.9·`fs/2` | 拒绝加载 | `directivity.*` |
| **R12** | `element ≠ omni` 时 `orientation_deg`（或 `per_mic_orientation_deg`）必填，且与 `geometry.axis` 同坐标系；`f_max_hz > 0.95·fs/2` 拒绝 | 拒绝加载 | `directivity`, `axis` |
| **R13** | `beam.backend ∈ {mvdr, gsc, max_sir}` 要求 `M ≥ 3`；`null_constraints ≤ M−2`；`diagonal_loading ∈ (0, 0.1]` | 拒绝（若 backend 在 MAD 内）| 算法私有，改由算法侧自检 |
| **R14** | `doa.freq_band_hz[1] ≤ min(0.9·fs/2, f_use_max)`，且 `freq_band_hz[0] < freq_band_hz[1]`；越界自动裁剪并告警 | 裁剪 + `W_BAND_CLIP` | `doa.freq_band_hz`, D07 |
| **R15** | `doa.mode = azimuth_elevation` 要求 `geometry.plane = non_coplanar` 且 `M ≥ 3`；否则拒绝 | 拒绝加载 | `doa.mode`, R05 |
| **R16** | `near_field.model ≠ far_field` 时 `nominal_range_m` 必填，且 `nominal_range_m ≤ switch_distance_m(f_use_max)` | 若超出则告警 `W_NF_NOMINAL` 并把 model 降级为 `far_field` | `near_field.*` |
| **R17** | `switch_distance_m(f_use_max) < 0.05 m` 时，禁止 `model = exact`（数值无意义），只允许 `far_field`/`spherical` | 拒绝 `exact` | 小孔径 profile |
| **R18** | `beam.backend = none` 且 `doa.estimator = none` 时，必须声明 `purpose = acquisition_only` | 拒绝加载 | `purpose` |
| **R19** | manifest 中 `profile_id` 唯一；每项必须声明 `purpose ∈ {verification, product, reference}`，且 `verification` 类至少 1 个 | 拒绝加载 | manifest |

### 2.2 需要修订的既有规则

| 规则 | 现行内容 | 修订后 | 原因 |
| --- | --- | --- | --- |
| **R02** | `num_mics == len(mics)`，`channel_map` 中每个 `micN` 恰出现一次 | 增加：`directivity.per_mic_*` 长度 == `num_mics`；manifest 中所有 profile 的 `channel_map` 均须通过本规则 | 新字段引入逐麦数组 |
| **R04** | `f_alias < 0.8·fs/2` 且未声明 `alias_accepted` → 告警 | 判定阈值改为 `f_use_max`（= min(0.9·fs/2, `f_alias`, `directivity.f_max_hz`)），混叠判定以 `f_use_max` 为准 | 指向性会把有效带宽截短，用 `fs/2` 判定会放过实际混叠 |
| **R05** | `coplanar` 时 z 相等，否则标 `non_coplanar` | 增加耦合：`coplanar` ⇒ 禁止 `doa.mode = azimuth_elevation`（并入 R15）| 原规则只影响"俯仰可辨性"的注释，现在要落成硬约束 |
| **R08** | `fs` 枚举、`frame_len` 2 的幂（或 1536）、`hop ≤ frame_len` | 增加：`beam.update_rate_hz ≤ fs/hop`；`frame_len/fs` ∈ [16, 64] ms | 新增 update_rate 与帧长的耦合 |
| **R09** | `f_low < f_alias` 否则告警"无有效空间频段" | `f_low` 在 `model ≠ far_field` 时改用近场等效值 `f_low_nf ≈ c·r/(2L²)` 的较小者参与比较；`f_low ≥ f_use_max` 时告警 | 近场聚焦可突破远场 `f_low`，原公式会误判 |
| **R10** | `aperture_mm` 与坐标一致（5%）、`spacing/radius` 一致 | 增加：`switch_distance_m` 必须由 `L` 与 `f_use_max` 复算一致（±10%）| 新派生量必须与几何自洽 |

---

## 3. 对派生量的影响（D01–D16）

> **重要前提**：现行文档**没有 D 编号体系**。下表是本意见**新建的对照基准**（把我方文档中实际已存在的派生量统一编号为 D01–D16）。算法侧的 D 编号需逐项映射到本表后才能讨论"影响"；在此之前，本节的结论只对本表成立。

| 编号 | 派生量 | 定义/来源 | 受新增字段影响 | 影响性质 |
| --- | --- | --- | --- | --- |
| **D01** | `d_min` 最小阵元间距 | `mics` | 否 | **不变** |
| **D02** | `d̄`、`σ_d` 间距统计（UCA 弦长）| `mics` | 否 | **不变** |
| **D03** | `L` 孔径 | `mics` | 否 | **不变**（指向性会改变"有效孔径"，但不改几何孔径）|
| **D04** | `λ_min = c / f_use_max` | `c`、D07 | 是（间接）| **需重算**：`f_use_max` 变了，`λ_min` 随之变 |
| **D05** | `f_alias = c/(2·d_min)` | D01 | 否 | **不变**（几何量），但**判定对象**改为 `f_use_max`（见 R04 修订）|
| **D06** | `f_low = c/(2L)` | D03 | 是 | **需扩展**：近场下追加 `f_low_nf ≈ c·r/(2L²)`，取更小者（R09 修订）|
| **D07** | `f_use_max = min(0.9·fs/2, f_alias, directivity.f_max_hz)` | 新增 | 是 | **新增派生量**；它成为所有频带裁剪的唯一上界 |
| **D08** | `doa_rate = fs/hop` | `frame` | 否 | **不变**，但成为 `beam.update_rate_hz` 的上界 |
| **D09** | 远场传播延时矩阵 `τ[M][A]` | `mics`, `c` | 否 | **不变**（远场模型不变）|
| **D10** | 远场导向矢量 `a[M][F]` | D09 | **是** | **需扩展**：由"纯相位"变为"相位 × 指向性幅度 `g_i(θ,f)`"；`omni` 时退化为原式 |
| **D11** | 近场延时与幅度 `τ[M][A][R]`、`1/r_i` | 新增 | 是 | **新增派生量**；维数增加距离轴 `R`，算力按 `|R|` 线性增长 |
| **D12** | DOA 网格步长 `Δθ = λ_min/(2L)` | D03、D04 | 是（间接）| **需重算**：随 D04 变；`azimuth_range` 模式还要加 `Δr` |
| **D13** | 近远场切换距离 `r_switch(f) = 2L²f/c` | D03 | 是 | **新增派生量**；`R17` 用它拦 `exact`，`R16` 用它判"名义近场" |
| **D14** | 时基与帧映射（`seq·H/fs`、延迟样本数）| `frame` | 否 | **不变**（好消息：四类新字段不动时基）|
| **D15** | 算力/内存预算 | 主文档 6.6.2 公式 | 是 | **需扩展**：SRP 增加 `|R|` 因子；MVDR/GSC 增加 backend 系数；DL 按模型 FLOPs |
| **D16** | 标定派生量（`gain_db`/`delay_samples`/`eq_bands` 与归一化阈值）| `calib` | 是 | **需扩展**：增加"逐麦指向性"测量项与 `rear_rejection_db` 校验；阈值不变 |

**结论**：四类字段中，`directivity` 实质改变的是 **D10**（导向矢量从纯相位变相位+幅度）与 **D07**（有效带宽上界）；`near_field` 实质改变的是 **D06/D11/D12/D13**；`beam.backend` 与 `doa.estimator` 若留在算法侧，则对派生量**零影响**，这正是建议它们不进 MAD 的核心理由之一。

---

## 4. 与现有字段、契约、能力矩阵的冲突

### 4.1 `directivity.per_mic_gain_db` 与 `calib.channels[].gain_db` 的职责冲突（必须二选一）

| 方案 | 含义 | 风险 |
| --- | --- | --- |
| A：两者并存 | MAD 描述"设计意图/器件规格"，`calib` 描述"本机实测偏差"，算法施加 `设计 + 实测` | 容易重复计量，若产线把实测值同时写进两处，增益翻倍 |
| **B（建议）** | **MAD 只描述指向性形状（相对量，含 `orientation`）**，所有绝对增益/频响偏差**只**放 `calib` | 需要一条校验：`sum(directivity.per_mic_gain_db) ≈ 0` 或显式声明为相对量 |

建议采纳 B，并在 R11 增加子规则：`per_mic_gain_db` 若出现，必须声明 `reference = "relative_to_array_mean"`。

### 4.2 契约冲突

| 对象 | 冲突 | 处理 |
| --- | --- | --- |
| `DoaResult v1`（主文档 5.3）| 只有 `az_deg`/`el_deg`，无距离；`near_field` 的 `azimuth_range` 模式无处输出 | `contract_version` 1.0 → **1.1**，新增**可选**字段 `range_m`（float32，m，0.1–10）与 `model`（enum）；可选字段保证向后兼容 |
| `AudioFrame v1`（5.2）| 无冲突 | 不变（指向性/近场都是静态配置，不进每帧头）|
| `calib.json v1`（5.4）| 无指向性段 | 增加可选段 `directivity: {measured, rear_rejection_db, table_ref}`；`calib_id` 不变 |
| 错误码（5.7）| 无 MAD 相关码 | 增加 `E_MAD`（schema 校验失败，替代原 `E_ASD` 别名）、`W_BAND_CLIP`、`W_NF_NOMINAL`、`W_DIRECTIVITY_IDEAL`（未实测）|

### 4.3 能力矩阵冲突（结构性，不是补丁）

现行 1.3.3 是"几何 × fs"二维表。加入指向性、近场、backend、estimator 后变成 5 维，**无法用一张表表达**。建议拆为三张：

1. **几何 × fs**（保留原表，回答"能不能做空间滤波"）；
2. **指向性 × fs**（新增，回答"`f_max_hz` 截短后还剩多少带宽"，与 D07 联动）；
3. **近场有效性 × 孔径**（新增，回答"该孔径在什么距离/频率上真的是近场"，即 D13 表）。

`beam.backend` / `doa.estimator` 的可用性**不进能力矩阵**，改由算法侧给"模块支持声明表"（因为它是算法能力，不是阵列能力）。这与第 6 节的归属建议一致。

### 4.4 ASD 与 MAD 的命名问题

| 问题 | 现状 | 建议 |
| --- | --- | --- |
| 名称冲突 | 我方 `ASD`（Array Specification Descriptor，`schema_version: "asd/1.0"`）；对方 `MAD` | **统一为 MAD**，`schema_version: "mad/1.2"`（字段集有新增，按 semver 应升 minor）。`ASD` 降级为"旧名别名"，读取端保留 6–12 个月兼容，文档中标注 `MAD（原 ASD）` |
| 版本号语义 | 我方 1.0（schema）；对方 1.2（descriptor 版本）| 二者不是同一条版本线，需明确区分：**schema 版本**（字段定义）与 **profile 版本**（某个产品的取值）。建议 `schema_version: "mad/1.2"` + 每个 profile 独立的 `profile_version: "1.0"` |
| "15 个 profile"无容器 | 我方只有单个 `R1` 文件，无 manifest | 新增 `mad.manifest`：`{schema_version, profiles: [{profile_id, purpose, array_descriptor: {...}}]}`；15 个 profile 作为 `profiles[]` 数组项，不是 15 个独立 schema 版本 |
| 文档引用 | 主文档 53 处引用、`revision-note` 多处 | 改名需一次性全文替换 + 保留一节"命名变更记录"，**且必须同步共享盘两份文件**，否则下游会拿到旧名 |

---

## 5. 15 个 profile 对验证矩阵的影响

### 5.1 先对齐计数（发现口径不一致）

我方文档现有 **1 个** profile（`R1`），没有"8 个"基线。对方表述"8 → 15，其中 4 个近场、3 个指向性"在算术上成立（8+4+3=15），但需确认：**4 个近场与 3 个指向性是否互斥**（若某 profile 既近场又指向性，则实际新增 < 7）。请算法侧给出 15 个 profile 的清单（`profile_id` + 几何 + `fs` + `M` + 族归属），否则矩阵覆盖面无法核算。**在此之前，下列新增组按"新增 ≤ 11 组"的上界估算。**

### 5.2 必须新增的验证组（V13–V23）

| 组号 | 新增维度 | 具体组合 | 目的 | 优先级 |
| --- | --- | --- | --- | --- |
| V13 | 近场（小孔径负对照）| UCA4 L=64 mm，r = 0.2/0.3/0.5 m @16k | 验证 `r_switch` 判定：预期"无近场增益"，作为负对照 | P0 |
| V14 | 近场（有近场区）| UCA6 L=200 mm，r = 0.3/0.5/1 m @16k | 近场聚焦是否有正收益 | P0 |
| V15 | 近场（大孔径/高 fs）| ULA8 L=400 mm，48k | 近场区最大、验证 D13 上界 | P1 |
| V16 | 距离未知 | 同 V14，但 `range_sweep` 3 点搜索 | 距离维搜索的精度与算力 | P1 |
| V17 | 指向性消融 | ULA4 d=40，`omni` vs `cardioid`（同几何同 fs）| 隔离指向性贡献 | P0 |
| V18 | 指向性 + 近场 | V14 几何，`cardioid` × `spherical` | 组合项（成对覆盖抽样）| P1 |
| V19 | 指向性 × fs | `f_max_hz = 4 kHz` 的器件 @16k/48k | 验证 D07 截短与 R04 修订 | P1 |
| V20 | backend 消融 | V02 几何：`fixed_das` / `mvdr` / `gsc` | 算法侧能力对比（不进 MAD）| P1 |
| V21 | backend 极端参数 | `diagonal_loading` 1e−4 vs 1e−2；`null_constraints` = M−2 | 数值稳定性与零陷深度 | P2 |
| V22 | estimator 一致性 | UCA4：`srp_phat` vs `music` vs `gcc_phat` | 估计器间一致性（同一 DOA 真值）| P1 |
| V23 | 非法组合族 | 见 5.4 的 N01–N08 | 校验拦截 | P0 |

### 5.3 组合爆炸控制（三层策略）

| 层 | 方法 | 规模 | 用途 |
| --- | --- | --- | --- |
| L1 目标族 | 把 15 个 profile 归为 5 族：`far-omni` / `far-directive` / `near-omni` / `near-directive` / `reference`；**每族选 1 个代表**跑全场景（约 23k 条/组）| 5 × 23k ≈ 115k 条 | 主结论 |
| L2 成对覆盖 | 对 6 个因子（几何 4 × fs 4 × 场模型 2 × 指向性 2 × backend 3 × estimator 3 = 768 全组合）做 **2-way 覆盖数组**，生成约 24–30 组 [估算，需用覆盖表工具生成] | 30 × 300 ≈ 9k 条 | 查交互缺陷 |
| L3 冒烟 | 其余 profile 各跑 300 条固定子集 | ≤ 10 × 300 = 3k 条 | 防"目前只有代表能跑" |

**硬规则**：跨族结果**不允许混算**（不同族的分母、基线、`f_use_max` 都不同）；每族必须有自己的 DAS 基线。

### 5.4 新增非法组合（用于验证拦截）

| 编号 | 组合 | 应触发 |
| --- | --- | --- |
| N01 | `coplanar` + `doa.mode = azimuth_elevation` | R15 拒绝 |
| N02 | `M = 2` + `backend = mvdr` | R13 拒绝 |
| N03 | `freq_band_hz[1] > f_alias` 且未声明 `alias_accepted` | R14 裁剪 + 告警（R04 联动）|
| N04 | `model = spherical` 且缺 `nominal_range_m` | R16 拒绝 |
| N05 | `switch_distance_m < 0.05 m` + `model = exact` | R17 拒绝 |
| N06 | `f_max_hz > 0.95·fs/2` | R12 拒绝 |
| N07 | `element = cardioid` 且缺 `orientation_deg` | R12 拒绝 |
| N08 | manifest 中 `profile_id` 重复 / `purpose` 缺失 | R19 拒绝 |

### 5.5 已完成部分的回归范围

| 已完成部分 | 是否受影响 | 回归动作 |
| --- | --- | --- |
| 主文档 1.2 `ASD` schema | **是** | 改名 MAD、升 `mad/1.2`、加 4 类字段、加 manifest、加 R11–R19、修订 R02/R04/R05/R08/R09/R10 |
| 1.3.3 能力矩阵 | **是（结构）** | 拆成 3 张表（几何×fs / 指向性×fs / 近场有效性×孔径）|
| 1.4 模块通用性表 | **是** | 导向矢量行改为"相位 × 指向性幅度"；延时行加近场版本；新增 D11/D13 派生量行 |
| 1.5 误差预算 | **是** | 新增"指向性失配"与"阵元朝向偏差"两项（dB / deg）|
| 第 2 章 `R1` | **是（小）** | 需显式补 `near_field.model = far_field`、`directivity.element = omni`（原文档隐含，未声明）|
| 3.3 时基与时间戳 | 否 | 无变更（D14 不受影响）|
| 第 4 章 仿真对齐 | 部分 | 4.4 参数化仿真需支持 `directivity`/`near_field` 注入；`pyroomacoustics` 本身按点源建模，指向性需在仿真侧加阵元响应，属新增工作量 |
| 5.1–5.2 全局约定/`AudioFrame` | 否 | 不变 |
| 5.3 `DoaResult` | **是** | 升 `contract_version` 1.1，加 `range_m`/`model` |
| 5.4 `calib` | **是** | 加 `directivity` 段 |
| 5.7 错误码 | **是** | 加 `E_MAD`/`W_BAND_CLIP`/`W_NF_NOMINAL`/`W_DIRECTIVITY_IDEAL` |
| 6.2 验证矩阵 V01–V12 | **是** | 新增 V13–V23，并补 N01–N08 非法组 |
| 6.3 通用层验收五判据 | **是** | 判据 A 改为"只换 MAD profile，算法代码零改动"；新增 F 判据"换 backend/estimator 不改 profile" |
| 6.6.2 资源公式 | **是** | SRP 加 `|R|` 因子；加 backend 复杂度系数（DAS 1.0 / MVDR ~1.6 / GSC ~2.2 / DL 按模型）|
| 7.2 待办 A1–A16 | **是** | 新增 A17–A20（见 5.6）|
| 附录 A 仓库事实 | 否 | 不变（事实与字段设计无关）|
| `revision-note.md` | **是** | 追加一节"v0.2 → v0.3 增量记录"，引用本文 |

### 5.6 新增待办

| 编号 | 事项 | 交付物 | 优先级 |
| --- | --- | --- | --- |
| A17 | 给出 15 个 profile 清单并确认"4 近场 / 3 指向性"是否互斥 | 清单表（`profile_id`/几何/`fs`/`M`/族）| P0 |
| A18 | 确认 `directivity` 与 `calib` 的增益职责划分（建议方案 B）| 一页说明 | P0 |
| A19 | 确认 `beam.backend`/`doa.estimator` 的归属（建议算法私有） | 决议 | P0 |
| A20 | 给出 `range_m` 的精度与更新率要求（支撑 `contract 1.1`） | 指标 + 理由 | P1 |

---

## 6. 逐项归属建议

| 字段/字段组 | 建议归属 | 理由 |
| --- | --- | --- |
| `directivity.element`、`orientation_deg`、`f_max_hz`、`per_mic_orientation_deg` | **MAD 核心** | 这是器件的物理属性，决定导向矢量的形状；跨产品比较必须同一语义 |
| `directivity.table`、`onaxis_gain_db`、`rear_rejection_db`、`measured` | **放 profile（再由 `calib` 引用）** | 具体数值是单元/批次级，属测量结果；MAD 只留字段与单位 |
| `directivity.per_mic_gain_db` | **放 `calib`（不重复进 MAD）** | 与现有 `calib.channels[].gain_db` 职责重叠，双写会翻倍（4.1）|
| `near_field.model` | **MAD 核心** | "该产品在什么距离使用"是产品场景定义，是算法的输入 |
| `near_field.nominal_range_m` | **放 profile** | 每个产品不同，且是需求而非实现 |
| `near_field.range_sweep_m`、`fresnel_bands`、`parallax_correction` | **算法私有配置** | 属实现策略（搜索网格、相位容限），换算法版本应可自由改，不应牵动 15 个 profile |
| `near_field.switch_distance_m` | **不落盘，仅派生** | 由 `L` 与 `f_use_max` 唯一确定，落盘会与几何不一致 |
| `beam.backend` 全组 | **算法私有配置** | 后端=算法选择；写进 MAD 会把 descriptor 变成"算法配置单"，且会让 profile 与算法版本强耦合（换算法要改 15 个 profile）|
| `doa.estimator` 全组 | **算法私有配置** | 同上 |
| `doa.freq_band_hz` 上界 | **MAD 派生（D07）约束，值放算法** | 上界由几何唯一确定，必须强制；具体频带是算法调参 |
| `doa.mode` | **算法私有**，但受 `geometry.plane` 硬约束（R15）| 模式是算法能力，合法性依赖几何 |
| 15 个 profile 本体 | **MAD manifest（`profiles[]`）** | 需要一个容器；每项引用一份 descriptor，且带 `purpose` 以区分验证/产品/参考 |
| `purpose` | **MAD 核心** | 直接决定该 profile 能否用于对外承诺与验收统计 |

**一条原则**：MAD 里只允许出现"**描述设备与使用场景**"的字段；凡是"**算法怎么做**"的字段一律外置。否则 15 个 profile 会随算法迭代而失效。

---

## 7. 规划不可行点与重校建议（团队要求：第一时间提出）

### 7.1 三个必须先解决的不可行 / 不一致点

| 编号 | 问题 | 为什么不可行 | 重校动作 |
| --- | --- | --- | --- |
| **X1** | **D01–D16 在现行文档中不存在** | 我方文档只有 R01–R10（校验规则）与少量内联派生量，没有 D 编号体系。算法侧按 D 编号提"逐项影响"时，双方无法对齐，评审结论无法验收 | 采纳本文第 3 节的 D01–D16 作为**临时基准**，由算法侧逐项确认/改名后冻结进主文档 1.2.1 附录；未冻结前，第 3 节的"影响"只对本表成立 |
| **X2** | **"8 个 profile"基线不在我方文档中** | 我方只有 `R1` 一个 profile。15 个 profile 的覆盖面、族归属、验证矩阵规模都无法核算 | A17：先给 15 个清单（含 `purpose` 与族），并说明原 8 个是否来自算法侧私有清单；确认后我方才更新 6.2 与 6.3 |
| **X3** | **小孔径器件的 `near_field` 可能名义无效** | `r_switch(f) = 2L²f/c`：L=64 mm 时 8 kHz 仅 **0.19 m**、1 kHz 仅 **0.024 m**。若 4 个近场 profile 的 L ≤ 0.1 m，则"近场"在 16 kHz 下没有可用区，`spherical/exact` 与 `far_field` 结果差异 < 0.5 dB，验收会被"无差异"卡住 | 逐 profile 计算 `r_switch(f_use_max)`；`< 0.05 m` 直接判 `far_field`（R17），`< 0.2 m` 标注"名义近场"，验证矩阵对应组降为负对照（V13）。若产品确需近场能力，须在几何/`fs` 上重选（L ≥ 0.2 m 或 48 kHz）|

### 7.2 结构性问题（不致命，但需要一次性重排）

| 编号 | 问题 | 重校动作 |
| --- | --- | --- |
| X4 | 能力矩阵从 2 维变 5 维 | 拆三张表（4.3），`backend`/`estimator` 移出能力矩阵 |
| X5 | `DoaResult` 无距离字段 | `contract_version` 1.0 → 1.1（加可选 `range_m`/`model`）|
| X6 | ASD/MAD 双名 | 统一 MAD，保留别名与"命名变更记录"，同步共享盘 |
| X7 | 15 个 profile 无容器 | 新增 `mad.manifest`，profile 作为 `profiles[]` |
| X8 | `directivity` 与 `calib` 增益重复 | 采纳方案 B（MAD 只给形状，`calib` 给绝对值），R11 加子规则 |

### 7.3 自上而下的回归检查清单（校正后按序执行）

| 顺序 | 检查对象 | 检查内容 | 通过标准 |
| --- | --- | --- | --- |
| 1 | 主文档 1.1–1.2 | 分层原则是否仍成立（"描述设备" vs "算法实现"）；schema 改名与 R11–R19 | 4 类字段全部有归属；无字段同时属于两层 |
| 2 | 1.3–1.5 | 能力矩阵拆分、D07/D11/D13 是否入表、误差预算新增两项 | 三张表可独立回答"能不能做/带宽多少/是否真近场" |
| 3 | 第 2 章 `R1` | 补 `far_field` 与 `omni` 显式声明；核对 `r_switch` 数值 | `R1` 的 `r_switch(8 kHz) ≈ 0.19 m`，与文档一致并被标为"名义近场" |
| 4 | 第 3 章 | 时基/标定模板是否受新字段影响 | 时基不变；标定模板新增指向性测量项 |
| 5 | 第 4 章 | 仿真是否支持指向性与近场注入 | 至少给出 `directivity` 注入方式（阵元响应乘性注入）|
| 6 | 第 5 章 | 契约三份 + 错误码 | `contract 1.1` 向后兼容；`E_MAD` 等新码有降级行为 |
| 7 | 第 6 章 | V01–V23、N01–N08、三层组合控制、6.6.2 系数 | 5 族代表 × 全场景 + 2-way 覆盖 + 冒烟，规模 ≤ 130k 条 |
| 8 | 第 7 章 | 待办 A1–A20 无重复、无矛盾 | A17–A20 已插入并与 A1/A5/A6 去重 |
| 9 | 附录 A/B/C | 事实不变；假设新增 B13（指向性可实测）、B14（近场有收益）| 假设均有验证方法与时点 |
| 10 | `revision-note.md` | 追加 v0.2→v0.3 增量记录 | 与主文档版本号一致 |
| 11 | 共享盘 | 两份文件同步并校验 | 行数/字节/MD5 一致 |

---

## 8. 采纳建议汇总

| 建议 | 冻结前提 |
| --- | --- |
| 采纳 `directivity`（schema 进 MAD，数值进 `calib`）| A18 确认增益职责划分 |
| 有条件采纳 `near_field`（只收 `model` + `nominal_range_m`）| X3 的逐 profile `r_switch` 核算完成 |
| 不采纳 `beam.backend`（算法私有）| A19 决议 |
| 不采纳 `doa.estimator`（算法私有，仅保留 D07 上界约束）| A19 决议 |
| 统一命名 MAD v1.2 + manifest | X6/X7 执行并同步共享盘 |
| 契约升 1.1、错误码扩展、能力矩阵拆三表 | X4/X5 |
| 验证矩阵扩到 V01–V23 + N01–N08 | A17 提供 15 个 profile 清单 |

**不接受的做法**：把 `beam.backend` / `doa.estimator` 直接写进 15 个 profile。这样 MAD 会退化成"算法配置单"，后续任何算法迭代都要批量改 profile，与 v0.2 确立的"通用层/实例层"分层目标直接冲突。
