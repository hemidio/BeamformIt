# 麦克风校准工具 与 模拟设备 profile VD-1 · 设计（总纲 v2.9 输入）**v2.3（定稿）**

> 版本：**v2.3（定稿）** ｜ O-8 按总纲闭合（自噪声只记录 + `WARN`）+ 补 `CAL-AC-28`（总纲 `AC-14` L2 波束改善）｜ 门禁仍为总纲 `AC-01…AC-18` ｜ 版本记录见 §8

> 定位：**设计文档，不含实现代码**；作为总纲 v2.9 的输入，供系统架构师汇总。
> 契约基线：`audio-system-plan.md` **v0.7** 的 `AudioFrame v1` / `DoaResult v1.1` / `calib.json v1`，以及总纲 `MAD v1` 现状。
> **纪律**：本文**不定义任何生效 schema**。凡需新增 `calib` 或 `MAD` 字段，一律以 **[CR-xx] 变更请求** 形式提交总纲/CT-6，标注"受理前不生效 + 不采纳时的降级方案"。

---

## 0. 一页结论

| 项 | 结论 |
| --- | --- |
| 校准工具形态 | 单个 CLI `mical`，六阶段流水线：`place → measure → fit → write → verify → report`；`fit` 可从已录音频重跑（可复现、可复核）|
| 场景 | `none`（恒等基线）/ `quick`（2 测点，约 3 min）/ `full`（4 测点 + 静音段，约 12 min）|
| `none` 语义 | **"不做校准、保留基线"**，**不是"跳过处理"**：仍写恒等 `calib`（gain 0 / delay 0 / eq 空）、仍过全部契约校验、仍跑完整处理链。理由见 2.3 |
| 拟合内容 | 增益、相位（分数延迟）、1/3 或 1/1 倍频程频响、自噪声（仅报告 + 校核 MAD #31）|
| 验收 | 校准"前后"必须成对报告（`none` 臂 vs 校准臂，同 seed/同测点），改善阈值见 2.9，硬失败线不通过即不出 `calib` |
| VD-1 | 本机模拟输出作为被测设备，`device_class=simulated`，走与真机**同一契约**；**本期范围**=契约/链路/拟合算术/校准工具就绪（模拟）。时钟漂移、自噪声、麦克风失配**不在本期范围，由硬件阶段单独排期**（3.5 是移交清单，不是否决项）|
| 验收口径（两级）| **一级「工具就绪（模拟验收通过）」= 总纲 §4.8.5 的 `AC-01…AC-18` 在 `VD-1` 全过**；**二级 = 总纲 `AC-19`（真机），随硬件排期**。本文用例编号为 `CAL-AC-01…27`，映射见 §4.3，**不叠加**（§4.0、§4.2）|
| 阶段验收 | 本期只签一级（`device_class=simulated`）；原 CAL-AC-14（≡ 总纲 `AC-19`）仍在 `H-BL1`，**不构成本期否决项，也不代表二级已验收** |
| 参数化 | L0 分箱/配对、L1 流程、L2 门限全部可配（§2.16 参数表：31 项 + 策略文件 + 需求基线关系 + 覆盖链 `CLI > 策略 > profile > 需求基线默认`）|
| VD-1 → 真机 | 同 profile / 同配置 / 同数据集 / 同种子，**只换 `device_class`**，按 3.7 的 C1–C10 比对与容差判定，`portable` 标记可沿用性 |
| 三层体系 | **L0 器件筛选**（不是校准：分箱/判死/配对）+ **L1 单通道电学校准**（耦合腔/活塞发声器）+ **L2 成阵声学校准**（= 原 `full`，补拒绝门限）。L0 与 `none/quick/full` **正交**：它是入口门禁，L0=reject 则三者全部不可执行 |
| `calib` 分段 | v2.0 目标结构分 `device`（L0+L1，随器件）/ `array`（L2，随装配）两段；**属 schema 变更**，走 [CR-07]–[CR-10]，受理前生效结构仍是 v1（工具支持双格式输出）|
| L2 拒绝门限 | 修正量超限即**退板**：`\|gain\| > 3.0 dB`、`\|delay\| > 0.25 采样`、任一 1/3 oct `\|eq\| > 6 dB`、`WNG 下降 > 3 dB`；**禁止用校准掩盖器件缺陷** |
| 新增 schema | 10 条 [CR]，全部为可选字段或命名收敛；不采纳时均可降级为"报告字段/命名约定"，**不阻塞本期** |

---

## 1. 与 v0.7 契约的基线（本文不改动这些）

| 契约 | 本文依赖的约束（全部沿用，不改） |
| --- | --- |
| `AudioFrame v1` | `contract_version="1.0"`、`seq` 单调（允许空洞）、`t_start_ns` 抖动 ≤ 2 ms、`fs = MAD.sampling.fs`、`n_ch` = `channel_map` 中 `mic*` 数、`n_frames/hop` = `MAD.frame.*`、`channel_map` 逐项一致、`calib_id` 必须匹配、边界 `s16le` 交织 |
| `DoaResult v1.1` | `az_deg/el_deg/conf/valid/method/grid_step_deg/range_m/model` + `candidates[]?`（可选，本方案不消费但透传/留空）、`latency_ms ≤ 32` |
| `calib.json v1` | `calib_id`、`mad_ref`（见 [CR-06]）、`device{model,fw,vid,pid}`、`fs`、`mapping_verified`、`mapping[]`、`directivity{measured,table_ref,rear_rejection_db}`、`geometry{type,unit,mics,axis}`、`channels[{ch,gain_db,delay_samples,eq_bands[{f_hz,gain_db}]}]`、`env{temp_c,rh_pct}`、`valid{from,until}`；约束 `\|gain_db\| ≤ 12`、`\|delay_samples\| ≤ 0.5`、`eq_bands` 覆盖 0.02–0.9·`fs/2` |
| 频段量 | `f_dir`(#43) / `f_gate`(#44) / `f_usable_hi`(#45) = `min(0.9·f_alias, 0.45·fs, f_max)`；`R1` 的 `f_usable_hi = 3.41 kHz` |
| 电平 | 全文 **dBov**；峰值 ≤ −1 dBov，RMS −29 ~ −23 dBov（算法侧 AGC 目标 −23 dBov）|
| 近场 | `R1` 的 `R_far(8 kHz) = 0.19 m` ⇒ **距离 ≥ 0.3 m 即远场**；校准不使用近场模型 |
| 错误码 | `E_CONTRACT/E_MAD/E_FS/E_CHMAP/E_CALIB/W_TS_JITTER/W_DOA_LOWCONF/E_OVERRUN`（工具复用同一套，新增工具内码见 2.10）|

---

## 2. 独立麦克风校准工具 `mical`

### 2.1 形态与命令集

单二进制 CLI（Linux 优先，Python/Go 皆可，本文不指定），无 GUI；**所有动作可用一条命令完成，也可分阶段执行**（便于复现与复核）。

| 子命令 | 作用 | 是否写 `calib` |
| --- | --- | --- |
| `mical doctor` | 设备/环境自检：能否打开、通道数、fs、固件版本、回读前处理旁路状态、本底噪声粗测 | 否 |
| `mical measure` | 只采集：按场景播激励并落盘（WAV + sidecar JSON）| 否 |
| `mical fit` | 只拟合：从已有 WAV 计算增益/延迟/频响/自噪声 | 否 |
| `mical calibrate` | `measure + fit + write + report` 一条龙 | **是**（原子写）|
| `mical verify` | 独立验证：用**另一批**录音检查已写 `calib` 的效果 | 否 |
| `mical report` | 由已有测量 + `calib` 重出报告（JSON/Markdown）| 否 |

**CLI 示例**

```bash
# 0) 自检（不落盘、不写 calib）
mical doctor --profile r1 --json

# 1) none：写恒等 calib（基线臂），仍过全部契约校验
mical calibrate --profile r1 --scenario none \
  --calib-out calib/r1-none-20261218.json \
  --report-out reports/r1-none-20261218.json

# 2) quick：2 测点 × 3 s 扫频 + 5 s 粉噪（约 3 min）
mical calibrate --profile r1 --scenario quick \
  --source az=0,180 el=0 dist=1.0 --level-dbspl 72 \
  --calib-out calib/r1-quick-20261218.json \
  --report-out reports/r1-quick-20261218.json

# 3) full：4 测点 + 静音段（自噪声）+ 3 次重复（约 12 min）
mical calibrate --profile r1 --scenario full \
  --source az=0,90,180,270 el=0 dist=1.0 --repeats 3 \
  --quiet-sec 30 --eq-resolution third-octave \
  --calib-out calib/r1-full-20261218.json \
  --report-out reports/r1-full-20261218.json

# 4) 独立验证（换一批录音，不覆盖 calib）
mical verify --profile r1 --calib calib/r1-full-20261218.json \
  --input measurements/verify-20261219/ --report-out reports/r1-verify.md

# 5) 分阶段（复核用）：重跑拟合，结果必须一致
mical fit --profile r1 --input measurements/r1-full-20261218/ \
  --calib-out /tmp/refit.json --compare calib/r1-full-20261218.json

# 6) 模拟设备 VD-1（注入已知失配）
mical calibrate --profile vd1-r1mirror --scenario full \
  --inject inject/vd1-mismatch.json \
  --calib-out calib/vd1-inject.json --report-out reports/vd1-inject.json
```

### 2.2 三种场景

| 项 | `none` | `quick` | `full` |
| --- | --- | --- | --- |
| 是否采集激励 | 否 | 是 | 是 |
| 测点（方位） | — | 0°、180°（±2°）| 0°、90°、180°、270°（±1.5°）|
| 距离 / 高度 | — | 1.0 m ±2 cm；高 = 阵列高 ±3 cm | 1.0 m ±1 cm；高 ±2 cm |
| 激励 | — | 对数扫频 100 Hz–0.9·`fs/2`（`R1`：7.2 kHz）3 s ×2 次 + 粉噪 5 s | 同左，3 s ×3 次 + 粉噪 10 s + 静音 30 s |
| 拟合内容 | 无（恒等）| 增益、延迟、1/1 倍频程频响 | 增益、延迟、1/3 倍频程频响、自噪声、朝向/映射校验 |
| 时长（`R1`）| ~10 s（仅自检）| 约 3 min | 约 12 min |
| 产物 | 恒等 `calib` + 报告 | `calib`（`env`+`channels`）+ 报告 | 同左 + 自噪声实测 + 4 方位映射证据 |
| 适用 | 基线臂、回归对齐、VD-1 契约测试 | **仅抽检**、日常复核（**不得出厂放行**；架构师定稿）| **出厂必须**、换装/维修后、算法验收前置（架构师定稿：出厂仍必须 `full`）|

### 2.2.1 三层分工与 `none`/`quick`/`full` 的映射

| 层 | 名称 | 是否属于"校准" | 何时执行 | 与三类场景的关系 | 产物落点 |
| --- | --- | --- | --- | --- | --- |
| **L0** | 器件筛选 | **不是校准**（筛选 / 分箱 / 判死 / 相位配对）| 来料或产线首站，**在任何 scenario 之前** | **正交**：不属于 `none/quick/full` 任何一个；三者都以其为前提；**L0 = reject ⇒ 三类场景全部不可执行** | `calib.device`（[CR-07]）+ 筛选报告 |
| **L1** | 单通道电学校准 | 是（电学计量）| 产线 / 维修后；可缓存复用 | `none`：**不执行**（恒等）；`quick` / `full`：**必做**，缺失即拒绝加载 | `calib.device` |
| **L2** | 成阵声学校准 | 是（声学）| 装成整机后 | `none`：不执行；`quick`：2 测点；`full`：4 测点 + 静音 + 映射/朝向 | `calib.array` |

**结论（必须记住的三句）**
1. **L0 是筛选，不是校准**：它不产生任何修正量，只产生 `pass/weak/reject` 与分箱结论；把它叫"校准"会让人误以为"L0 通过就能用"。
2. **场景枚举不变**：`none/quick/full` 仍是三个值，不新增枚举（避免 `calib`/`AudioFrame` 契约外溢）；L0/L1 是**阶段**，由 CLI 的 `--layer l0|l1|l2` 显式指定。
3. **`mical calibrate --scenario full` 隐含 L1 + L2**，可用 `--reuse-l1` 复用已缓存的 L1 结果；`--scenario none` **不触发 L1/L2**，但仍要求 L0 已 `pass`（否则拒绝签发恒等 `calib`）。

### 2.3 `none` 的严格定义（**关键**）

**定义**：`none` = **"不做校准、保留基线"**，即：
1. **不采集**校准激励，不估计任何通道参数；
2. **仍然写出一份恒等 `calib`**：`gain_db = 0.00`、`delay_samples = 0.000`、`eq_bands = []`、`mapping` 必须来自**已核实的映射**、`calib_id` 正常签发；
3. **仍然跑完整处理链**（VAD/DOA/BF/后滤波），**不跳过任何阶段**；
4. 报告 `scenario = none`，并在 `verdict` 中标注"基线臂，禁止用于出厂"。

**为什么不是"跳过处理"**：
- 若跳过处理，验收就变成"有处理 vs 无处理"，混淆了**校准收益**与**算法收益**，无法归因（这与 v0.7 对固件前处理的立场一致：必须可归因）；
- `E_CALIB` 规定缺 `calib` 即降级/拒跑，跳过后链路不成立，契约自相矛盾；
- 后端授权、指标统计、`AudioFrame.calib_id` 都要求每帧有合法 `calib_id`。

**对 VD-1 的影响**：VD-1 的 `none` 臂是**恒等直通**，因此它与"不做任何处理"逐样本相同（差 ≤ 1 LSB）。这意味着 **VD-1 上 `none` 与 `full` 的差异只能由"注入的已知失配"产生**；无注入时两臂必须字节级一致（这是一条验收断言，见 CAL-AC-05）。

**对验收的影响**：
- 所有改善指标必须写成 **Δ(校准臂 − none 臂)**，两臂同 seed、同测点、同 SNR；
- `none` 臂也是**回归基线**：算法版本变更时先比 `none`，确认处理链本身未漂移，再看 `full`；
- `none` 臂不得进入出厂报告与对客承诺（报告强制标注）。

### 2.4 所需输入数据

| 类别 | 输入 | 必需性 | 约束 / 来源 |
| --- | --- | --- | --- |
| 设备描述 | `MAD` 文件（`schema_version="mad/1.0"`）| 必需 | 由 profile 提供；工具**只读**，不回写 |
| 目标文件 | `calib` 输出路径与 `calib_id` | 必需 | `calib_id` 由工具生成：`<profile_id>-<YYYYMMDD>-<seq>` |
| 录音 | 每测点 × 每激励的 WAV（`s16le`、`n_ch`、`fs`）| quick/full 必需 | 边录边校验 `seq` 连续、抖动 ≤ 2 ms；同步写 sidecar |
| 几何 | `MAD.geometry.mics`（mm）| 必需 | 若与物理实测差 > 5% ⇒ `E_MAD`（R10/V09）|
| 映射 | `MAD.sampling.channel_map` | 必需 | 校准前先做脉冲校验，通过才置 `mapping_verified=true` |
| 参考麦 | 参考通道下标 | 必需 | 由 profile 指定（`R1`：`mic2`，0° 位）；工具按"阵列均值"归一（见 2.7）|
| 声源 | 类型、on-axis 标记、方位/距离/高度、声压级 | quick/full 必需 | 见 2.5 |
| 环境 | 温度、湿度、RT60（可用 `tuning` 的 `RT60` 读数或实测）| 必需 | RT60 门限见 2.5；写入 `calib.env` |
| 设备元数据 | 序列号、固件版本、增益变体 | 必需 | 写入 `calib.device`；固件变体（6.02/12.04 dB）必须显式记录 |
| 时钟 | 采样时刻锚点（首个扫频起点）| 必需 | 用于对齐播放与录音，误差 ≤ 1 ms |
| 复现 | `--seed`、`--repeats`、工具版本 | 必需 | 写入报告；同输入重跑须同输出 |

### 2.5 声源与环境要求

| 项 | quick | full | 不满足时 |
| --- | --- | --- | --- |
| 方位误差 | ±2° | ±1.5° | 超差告警；> ±5° 直接失败（`E_GEOMETRY`）|
| 俯仰 | 0° ±5° | 0° ±3° | 同左 |
| 距离 | 1.0 m ±2 cm | 1.0 m ±1 cm | 超差告警；< 0.3 m 直接失败（近场，`R_far` 不成立）|
| 声源高度 | 阵列高 ±3 cm | ±2 cm | 超差告警 |
| 声源指向 | 正对阵列（on-axis）| 同左 + 记录型号 | 未记录则报告标 `source_unknown` |
| 声压级 | 72 dB SPL @1 m | 72 dB SPL @1 m | 峰值 > −6 dBov（削波余量 < 6 dB）⇒ 失败 |
| 测量 SNR | ≥ 25 dB（200 Hz–7.2 kHz）| ≥ 30 dB | < 20 dB ⇒ 失败（`E_SNR`）|
| RT60 | < 0.25 s | < 0.15 s | 超限告警；> 0.4 s ⇒ 失败（`E_ROOM`）|
| 本底 | < 35 dB(A) | < 30 dB(A) | 超限则自噪声项标 `unreliable` |

> 距离下限的依据：`R1` 的 `R_far(8 kHz)=0.19 m`，`≥0.3 m` 已在远场，可只用平面波模型；上限 3 m 受 SNR 约束。

### 2.6 流程

```mermaid
flowchart TD
  L0["L0 器件筛选（非校准，入口门禁）<br/>1 kHz 灵敏度/极性/THD/自噪声 → bin A/B/C 或 reject"] --> A["place 布置<br/>测点/角度/距离/高度/环境登记"]
  A --> B["doctor 自检<br/>设备/旁路回读/本底"]
  L0 -- reject --> X0["拒绝入阵<br/>不出 calib、不进 L1/L2"]
  B --> L1["L1 单通道电学校准<br/>耦合腔/活塞发声器：增益/相位/自噪声"]
  L1 --> C["measure 测量<br/>逐测点播扫频+粉噪+静音<br/>WAV+sidecar"]
  C --> D["fit 拟合<br/>增益/延迟/频响/自噪声<br/>+ 异常剔除"]
  D --> E{"硬校验<br/>SNR/削波/映射/几何/RT60"}
  E -- 失败 --> X["不出 calib<br/>退出码 3/4"]
  E -- 通过 --> F["write 写 calib<br/>临时文件→fsync→原子改名"]
  F --> G["verify 独立验证<br/>另批录音，重测残余"]
  G --> H{"验收阈值<br/>见 2.9"}
  H -- 不达标 --> Y["保留旧 calib<br/>报告 verdict=FAIL"]
  H -- 达标 --> Z["report 出报告<br/>JSON+Markdown+artifacts sha256"]
```

职责：**L0 筛选**（入口门禁，不产生修正量）→ `place`（人工作业单）→ `doctor`（写前把关）→ **L1 电学校准**（器件级）→ `measure`（只采集，不判）→ `fit`（纯离线、可重跑）→ `write`（原子、失败不留半成品；`device`/`array` 两段可独立更新）→ `verify/report`（独立证据 + 可追溯）。L0 = reject 时整条链终止，`X0` 是唯一出口。

### 2.7 拟合内容与归一化约束

| 拟合量 | 方法 | 归一化/自由度 | 写入 `calib` |
| --- | --- | --- | --- |
| 增益 `gain_db` | 各通道在 200 Hz–`min(4 kHz, f_usable_hi)` 的 RMS（剔除静音段与瞬态）| **相对阵列均值**，约束 `Σgain_db ≈ 0`（±0.1 dB）；避免与 `MAD.directivity` 的绝对灵敏度重复计量（V18）| `channels[].gain_db` |
| 相位 / 延迟 `delay_samples` | GCC-PHAT 相位斜率（带内加权），抛物线插值到分数采样；参考 = 阵列均值 | 以采样点为单位（与 fs 无关）；`\|delay\| ≤ 0.05` 目标、`≤ 0.5` 硬限 | `channels[].delay_samples` |
| 频响 `eq_bands` | 扫频去卷积 → 传递函数 → 相对阵列均值 → 1/3（full）或 1/1（quick）倍频程平滑 | 频带范围 `0.02–0.9·fs/2`（`R1`：320 Hz–7.2 kHz）；每通道 ≤ 1/3 倍频程密度 | `channels[].eq_bands` |
| 自噪声 | 静音 30 s，逐通道 RMS → dBov（可选 A 计权）| 与 `MAD.self_noise_dbov`(#31) 比对 | **仅入报告**；如需落 `calib` 见 [CR-02] |
| 映射/朝向 | 4 方位脉冲（quick 用 2 方位）验证"期望阵元先到" | 误差 ≤ 1 采样、方位单调 | `mapping` + `mapping_verified` |
| 指向性（可选）| 仅在 `MAD.directivity.element ≠ omni` 时测后向抑制 | 后向/前向比 ≥ 声明值 − 3 dB | `calib.directivity.rear_rejection_db` |

**不拟合项（明确排除）**：房间校正、扬声器均衡、绝对灵敏度（属 `MAD`）、时钟偏差（属 3.5 的**移交项**，不在本期范围）。

### 2.8 写 `calib`：分段结构（`device` / `array`）与写入规则

**为什么分段**（v2.0 目标）：L0/L1 产出的是**器件级**事实（灵敏度、极性、THD、自噪声、1 kHz 相位），随器件走、与装配无关；L2 产出的是**成阵级**事实（相对增益/延迟/频响、映射、指向性），随装配走。混在一段会导致三个具体问题：换板要重做全部校准；器件筛选结论无法跨整机复用；审计无法区分"器件不合格"与"装配不合格"。

| 段 | 来源层 | 生命周期锚点 | 可独立更新 | 主要消费者 |
| --- | --- | --- | --- | --- |
| `device` | L0 + L1 | 器件序列号 | 是（同型号换批、维修换件）| 产线筛选、售后判责、`MAD #31` 校核 |
| `array` | L2 | `assembly_id` | 是（重装后只重做 L2）| 运行时处理链（增益/延迟/EQ）|
| `env` / `valid` | 全局 | 时间窗 | 随任一段重写 | 加载校验 |
| `contract_version` / `calib_id` / `mad_ref` | 全局 | — | 否 | 全部消费方 |

**`device` 段字段（[CR-07]）**

| 字段 | 类型/单位 | 说明 |
| --- | --- | --- |
| `device.serial` / `model` / `fw` / `vid` / `pid` | string | 与 `AudioFrame`/profile 注册表一致 |
| `device.measured_at` | ISO8601 | 最近一次 L0/L1 时间 |
| `device.method` | enum | `coupler_1khz` / `pistonphone_250hz` / `acoustic_room` / `electrical_ref` |
| `device.channels[].ch` | int | `mic0..micN-1` |
| `device.channels[].sensitivity_dbfs_94spl` | dBFS | 实测灵敏度（1 kHz，以 94 dB SPL 为参考）|
| `device.channels[].sensitivity_delta_db` | dB | 相对标称（或阵列中位数）的偏差 |
| `device.channels[].bin` | enum | `A` / `B` / `C` / `reject`（箱宽见 2.13）|
| `device.channels[].polarity` | enum | `normal` / `inverted` |
| `device.channels[].thd_pct` | % | 94 dB SPL、1 kHz 处 |
| `device.channels[].self_noise_dbov` | dBov | 静音 10 s 实测（**实测值**，区别于 `MAD #31` 的**声明值**）|
| `device.channels[].phase_deg_1khz` | ° | 相对参考通道，1 kHz 处 |
| `device.pairing[]` | array | `{pair:[i,j], dg_db, dphi_deg, null_depth_db}`（DMA 配对，见 2.13.3）|
| `device.screening` | object | `{verdict: pass/weak/reject, reject_reasons[]}` |

**`array` 段字段（[CR-08]）**

| 字段 | 类型/单位 | 说明 |
| --- | --- | --- |
| `array.assembly_id` | string | 装配体编号（结构指纹：外壳批次 + 装配日期 + 工位）|
| `array.mad_ref` | string | 必须等于顶层 `mad_ref` |
| `array.fs` | Hz | 必须等于 `MAD.sampling.fs` |
| `array.mapping` / `mapping_verified` | — | 沿用 v1 语义，迁移到本段 |
| `array.geometry` / `directivity` | — | **引用** `MAD`，不重新定义（逐字复制，冲突即报错）|
| `array.channels[].gain_db` | dB | 相对阵列均值，`Σ ≈ 0`（`R1` 亦如此；此处"相对"只表示归一口径，不是"只描述形状"）|
| `array.channels[].delay_samples` | 采样 | 分数延迟 |
| `array.channels[].eq_bands[]` | `{f_hz, gain_db}` | 1/3 或 1/1 倍频程 |
| `array.fit.scenario` | enum | `quick` / `full` |
| `array.fit.max_abs_gain_db` / `max_abs_delay_samples` / `max_abs_eq_db` | dB / 采样 / dB | 用于 2.9.1 拒绝门限判定与留痕 |
| `array.fit.rejection_threshold_hit` | bool | `true` ⇒ 本 `calib` **不得签发** |

**校验规则（新增 `CVA-01…CVA-08`，编号独立于 `V` 组，避免与总纲 `V01–V19` 撞号）**

| 编号 | 规则 | 处置 |
| --- | --- | --- |
| `CVA-01` | `device.serial` 非空且与 profile 注册表一致 | 拒绝 |
| `CVA-02` | `device.channels[].bin` 可由 `sensitivity_delta_db` 复算（容差 ±0.05 dB）| 拒绝（防止手改结论）|
| `CVA-03` | `device.screening.verdict = reject` ⇒ **禁止**存在 `array` 段、禁止实时加载 | 拒绝（硬门禁）|
| `CVA-04` | `array.mad_ref == mad_ref` 且 `array.fs == MAD.sampling.fs` | 拒绝 |
| `CVA-05` | `Σ array.channels[].gain_db ∈ [−0.1, +0.1]` | 拒绝 |
| `CVA-06` | `\|gain\| ≤ 3.0`、`\|delay\| ≤ 0.25`、任一 `\|eq\| ≤ 6.0`，**超限即拒绝，不得截断** | 拒绝（2.9.1）|
| `CVA-07` | `array.fit.rejection_threshold_hit = false` | 拒绝 |
| `CVA-08` | `valid.from ≤ now ≤ valid.until`（两段各自判定，`array` 可先失效）| 拒绝/降级 |

**与 `MAD` / `CT` 的关系**

| 关系 | 说明 |
| --- | --- |
| `MAD` 是**声明**，`calib` 是**实测** | `MAD.self_noise_dbov`(#31) 为器件声明值，`device.channels[].self_noise_dbov` 为实测值；二者可并存、允许偏差（校核阈值见 2.9），**不是重复计量**（V18 的约束针对"增益绝对值"）|
| 几何/映射不重定义 | `array.geometry`/`array.mapping` 只做**引用与逐字复制**，冲突即 `E_CHMAP`/`E_MAD` |
| 契约版本 | 顶层 `contract_version` 仍为 `"1.0"`；新增 `schema_version = "2.0"`（[CR-09]）。**受理前工具按 `--emit 1\|2` 双格式输出**：v1 扁平结构 + `device_*`/`array_*` 前缀（降级方案）|
| 运行时选择 | `AudioFrame.calib_id` 不变；加载器按 `schema_version` 分派，`1.x` 走旧解析、`2.0` 走分段解析 |

**写入规则**：同目录临时文件 → `fsync` → `rename` 原子替换；`device` 与 `array` 可**分段独立更新**（先读旧文件、替换对应段、整文件重写），任何硬校验失败都不产生新文件，旧文件 mtime 不变。***[CR-07]–[CR-10] 受理前，分段结构只是工具内部模型；对下游仍输出 v1 扁平 + 前缀命名。***

### 2.9 校准前后验收阈值

| 指标（`R1`，1 m，远场）| `none` 臂基线（典型）| `full` 后目标 | 硬失败线 |
| --- | --- | --- | --- |
| 通道增益散布 `max−min` | ≤ 3 dB | **≤ 0.5 dB** | > 1.0 dB |
| 残余延迟 `max\|delay_samples\|` | ≤ 0.5（器件）| **≤ 0.05** | > 0.1 |
| 频响偏差（0.32–3.41 kHz，1/3 oct，相对均值）| ≤ 4 dB | **≤ 1.5 dB** | > 2.5 dB |
| DOA MAE（0/90/180/270，SNR 20 dB）| ≤ 10° | **≤ 3° 且相对改善 ≥ 30%** | ≥ 6° 或无改善 |
| STOI（5 dB SNR babble）| 基线 `S0` | **Δ ≥ −0.005**（校准不得变差）| Δ < −0.01 |
| 自噪声实测 vs `MAD.self_noise_dbov` | — | 偏差 ≤ 3 dB | > 10 dB（触发 `W_NOISE_MISMATCH`）|
| 映射/朝向 | — | 4 方位峰位一致，误差 ≤ 1 采样 | 任一方向失败 ⇒ `E_CHMAP` |
| 削波 | — | 0 帧 | 任意削波 ⇒ 失败 |
| 拟合可复现 | — | 同输入重跑，`gain_db` 差 ≤ 0.02 dB、`delay` 差 ≤ 0.005 采样 | 超出 ⇒ 失败 |

#### 2.9.1 L2 拒绝门限（**校准不得掩盖器件缺陷**）

| 门限 | 建议值 | 依据 | 触发后果 |
| --- | --- | --- | --- |
| 绝对增益修正 `max\|gain_db\|` | **≤ 3.0 dB** | 数字 MEMS 品类灵敏度容差常见 ±1 dB [典型器件-假设]；3 dB = 3 倍容差，超出说明器件或焊装已超规格，而非"可修正偏差" | **退板**：不签发 `calib`，报告 `verdict=REJECT_BOARD` |
| 绝对延迟修正 `max\|delay_samples\|` | **≤ 0.25 采样**（`R1`：15.6 µs）| 装配路径差在 1 mm 内约 3 µs（≈0.05 采样），0.25 采样已 5 倍余量；超过即几何/装配缺陷 [物理] | 同上 |
| 单频带 EQ 修正 `max\|eq_bands.gain_db\|` | **≤ 6.0 dB** | 通道间频响差 > 6 dB 属"坏通道"量级（正常器件 1–3 dB [典型器件-假设]）；更大值用 EQ 拉平会同时抬高该通道噪声与失真 | 同上 |
| WNG 下降 | **≤ 3.0 dB**（校准前 vs 校准后）| EQ/增益修正会牺牲白噪声增益；> 3 dB 说明在用"阵列性能"换"通道一致性" [物理] | 同上 |
| 修正后残差 | 仍须满足 2.9 目标列 | 保证"修正有效"而非"修正掩盖" | 不达标按 2.9 处理 |

> **互锁规则**：任一通道 `device.bin = reject` ⇒ **L2 不执行**（连采集都拒绝）；L0 通过但 L2 修正超限 ⇒ **退板**，禁止"用 L2 的 EQ 把 L0 判弱的通道拉平后算通过"。
> **依据等级**：`[物理]` 为可推导；`[典型器件-假设]` 为品类经验值，**需以具体器件数据手册与产线实测替换**，替换后本表升版。

> **阈值已定稿（架构师 2026-12-18 决策）**：数值不改，改为**两阶段生效**——
> 1. **WARN 期**：P01 实采完成前，全部检查以 WARN 记录（`verdict` 可为 `PASS`/`WARN`，`enforcement=WARN`），**不阻断签发 `calib`**；
> 2. **ENFORCE 期**：P01 实采后由算法侧冻结阈值，转为硬失败线（`enforcement=ENFORCE`），触发即不出 `calib`。
> **生效条件**：报告必须显式标注 `enforcement` 状态；**WARN 期产物不得作为出厂依据、不得用于对客承诺**（与 §3.3 的 `simulated` 红标同级）。冻结时点与冻结值由 A21 跟踪。

### 2.10 失败判据与退出码

| 码 | 含义 | 行为 |
| --- | --- | --- |
| 0 | 通过 | 写 `calib` + 出报告 |
| 2 | 通过但告警（如 RT60 偏高、源高度超差）| 写 `calib`，报告 `verdict=WARN` |
| 3 | 验收不达标（阈值表硬失败线）| **不写** `calib`，报告 `verdict=FAIL` |
| 4 | 输入非法（MAD 校验失败、几何不符、缺 sidecar）| 不采集/不写，报 `E_MAD`/`E_GEOMETRY` |
| 5 | 设备错误（打不开、通道数不符、旁路回读失败）| 不写，报 `E_DEVICE` |
| 6 | 契约不匹配（`fs`/`channel_map`/`calib_id` 冲突）| 不写，报 `E_FS`/`E_CHMAP`/`E_CALIB` |
| 7 | 环境不合格（SNR < 20 dB、削波、RT60 > 0.4 s）| 不写，报 `E_SNR`/`E_ROOM` |
| **8** | **器件/装配拒收**（L0 `reject`，或 L2 修正超 2.9.1 门限）| 不写，报告 `verdict=REJECT_DEVICE` / `REJECT_BOARD` |

> `E_DEVICE`/`E_GEOMETRY`/`E_SNR`/`E_ROOM` 是**工具内码**，不进入运行时错误码表（运行时不关心校准环境），不加到 `AudioFrame` 契约。

### 2.11 校准报告字段清单

| 分组 | 字段 | 类型/单位 | 说明 |
| --- | --- | --- | --- |
| 标识 | `report_id` | string | `<calib_id>-<scenario>-<ts>` |
| | `scenario` | enum | `none` / `quick` / `full` |
| | `device_class` | enum | **`hardware` / `simulated`**（VD-1 必为后者）|
| | `profile_id` / `array_id` | string | 与 `MAD` 一致 |
| | `calib_id` / `mad_ref` | string | 被签发的 `calib` 与所用 `MAD` |
| | `tool_version` / `contract_baseline` | string | 如 `mical 0.1.0` / `audio-plan v0.7` |
| 时间 | `started_at` / `ended_at` / `duration_s` | ISO8601 / s | 时区 Asia/Shanghai |
| 环境 | `env.temp_c` / `env.rh_pct` / `env.rt60_s` / `env.noise_floor_dba` | ℃ / % / s / dB(A) | 与 `calib.env` 一致 |
| 声源 | `source.type` / `source.model` / `source.on_axis` / `source.az_deg[]` / `source.el_deg` / `source.dist_m` / `source.level_dbspl` | — | 逐测点 |
| 采集 | `acq.fs` / `acq.n_ch` / `acq.frames` / `acq.seq_gaps` / `acq.ts_jitter_ms_p95` / `acq.clip_frames` | Hz / 个 / 帧 / 个 / ms / 帧 | 抖动与丢帧证据 |
| 测量 | `meas.snr_db[]` / `meas.coherence[]` / `meas.repeats` / `meas.outliers_rejected` | dB / [0,1] / 次 / 个 | 逐通道/逐测点 |
| 拟合 | `fit.channels[]`（`gain_db`/`delay_samples`/`eq_bands`）| dB / 采样 / dB | 与 `calib.channels` 同值 |
| | `fit.reference` | enum | `array_mean`（本设计固定）|
| | `fit.residual_gain_db` / `fit.residual_delay_samples` | dB / 采样 | 拟合残差 |
| 筛选（L0）| `screening.verdict` / `screening.bins[]` / `screening.pairing[]` / `screening.reject_reasons[]` | enum / — / — / string[] | **筛选结论，不是校准**（2.13）|
| L1 | `l1.method` / `l1.repeat[3]` / `l1.repeatability_db` / `l1.repeatability_deg` | enum / — / dB / ° | 电学精度与重复性证据（2.14）|
| 分段 | `calib_schema`（`1.x`/`2.0`）/ `segments[]` | — | 本次签发采用的结构；降级模式记 `1.x` |
| 自噪声 | `self_noise.measured_dbov[]` / `self_noise.declared_dbov` / `self_noise.delta_db` | dBov / dBov / dB | 与 `MAD` #31 比对 |
| 验收 | `checks[]`（`rule`/`expected`/`actual`/`pass`）| — | 逐条对应 2.9 表 |
| | `verdict` | enum | `PASS` / `WARN` / `FAIL` |
| | `enforcement` | enum | **`WARN` / `ENFORCE`**（决策落地所需的最小标注：P01 实采前一律 `WARN`，WARN 期不得用于出厂放行）|
| 证据 | `artifacts[]`（`path`/`sha256`/`bytes`）| — | WAV、sidecar、`calib` 自身 |
| 遗留 | `residual_risks[]` | string[] | VD-1 必含 3.5 的三项 |
| 变更 | `change_requests[]` | string[] | 引用的 [CR] 编号 |
| 备注 | `operator` / `notes` | string | 人工作业留痕 |

### 2.12 报告片段（结构示意）

```json
{
  "report_id": "r1-full-20261218-001-full-20261218T1042",
  "scenario": "full",
  "device_class": "hardware",
  "profile_id": "r1", "array_id": "r1-4mic",
  "calib_id": "r1-20261218-001", "mad_ref": "r1-4mic/mad/1.0",
  "tool_version": "mical 0.1.0", "contract_baseline": "audio-plan v0.7",
  "env": {"temp_c": 23.5, "rh_pct": 45, "rt60_s": 0.12, "noise_floor_dba": 28},
  "acq": {"fs": 16000, "n_ch": 6, "seq_gaps": 0, "ts_jitter_ms_p95": 0.7, "clip_frames": 0},
  "fit": {"reference": "array_mean", "residual_gain_db": 0.03, "residual_delay_samples": 0.008},
  "checks": [
    {"rule": "gain_spread_db<=0.5", "expected": 0.5, "actual": 0.41, "pass": true},
    {"rule": "delay_max_samples<=0.05", "expected": 0.05, "actual": 0.021, "pass": true},
    {"rule": "doa_mae_deg<=3", "expected": 3.0, "actual": 2.2, "pass": true}
  ],
  "verdict": "PASS",
  "artifacts": [{"path": "measurements/r1-full-20261218/az0_sweep.wav", "sha256": "…", "bytes": 384044}],
  "residual_risks": [],
  "change_requests": ["CR-01", "CR-06"]
}
```

---

### 2.13 L0 器件筛选（**不是校准**）

L0 只做三件事：**判死、分箱、配对**。它不产生任何修正量，因此不能写进 `array` 段、也不能替代 L1/L2。

#### 2.13.1 测量项与判定档

| 项 | 条件 | 通过 | 判弱 | 判死 | 依据 |
| --- | --- | --- | --- | --- | --- |
| 1 kHz 灵敏度 | 94 dB SPL、1 kHz 单音，消声箱或耦合腔，SNR ≥ 40 dB，3 次取中位 | `\|Δ\| ≤ 1.0 dB` | `1.0 < \|Δ\| ≤ 3.0 dB` | `\|Δ\| > 3.0 dB` | 数字 MEMS 品类灵敏度容差常见 ±1 dB [典型器件-假设]；3 dB = 3 倍容差，属超规格 |
| 极性 | 正压脉冲或 100 Hz 低频正弦，看首个半周符号 | 正压 → 正样本 | — | 反相 | [物理] 反相无法用增益/延迟修正，只能换件 |
| THD | 94 dB SPL、1 kHz，THD+N | ≤ 0.5% | 0.5%–1.0% | > 1.0% | 语音增强对 THD 不敏感，但 >1% 常伴随器件损伤或焊接虚接 [假设] |
| 自噪声 | 静音 10 s，dBov（A 计权可选）| ≤ 阵列中位数 + 3 dB | **> +3 dB 记 `WARN`**（不降档、不拒收）| **本期不判死**：`reject` 门限 `> +6 dB` 留硬件阶段 | 用**同批中位数**作参考；门限口径与总纲 S6/AC-13 一致（**只记录 + `WARN`**）[假设] |
| 频响抽检（可选）| 1 kHz vs 4 kHz 灵敏度差 | ≤ 3 dB | 3–6 dB | > 6 dB | 与 2.9.1 的 EQ 上限 6 dB 对齐，保证"L0 放过的通道 L2 也修得回来" |

#### 2.13.2 灵敏度分箱

| 箱 | 偏差范围 | 允许用途 |
| --- | --- | --- |
| **A** | `\|Δ\| ≤ 1.0 dB` | 任意几何，含 DMA / 近场 |
| **B** | `1.0 < \|Δ\| ≤ 2.0 dB` | 非 DMA；DMA 需成对同箱（见 2.13.3）|
| **C** | `2.0 < \|Δ\| ≤ 3.0 dB` | 仅非空间角色（如参考通道、单通道后处理）|
| **reject** | `\|Δ\| > 3.0 dB` | 不可入阵 |

**箱宽 1 dB 的依据**：① 与品类灵敏度容差（±1 dB）同宽，"同箱"≈"同规格" [典型器件-假设]；② L0 的测量不确定度约 0.3 dB（2.14），1 dB ≈ 3× 不确定度，保证**分箱可复现**；箱宽 ≤ 0.5 dB 会被不确定度吞掉，同一器件两次筛选可能落不同箱。

#### 2.13.3 相位配对规则（仅 DMA 与强匹配类几何需要）

| 判据 | 阈值 | 依据 |
| --- | --- | --- |
| 增益差 `\|Δg\|` | ≤ 0.30 dB | [物理] 一阶差分的理论零陷深度 ≈ `20·log10(1/\|1 − g·e^{jφ}\|)`；`Δg = 0.3 dB` ⇒ ≈ 29 dB，`Δg = 1 dB` ⇒ ≈ 18 dB |
| 相位差 `\|Δφ\| @1 kHz` | ≤ 2.0°（`R1` 折算 ≈ 0.089 采样）| 同上；`Δφ = 2°` ⇒ ≈ 29 dB；与 0.3 dB 叠加的最坏组合 ≈ 26 dB |
| 组合门槛 | 理论零陷 ≥ **25 dB** | 取组合最坏 26 dB 再留 1 dB 余量；`device.pairing[].null_depth_db` 必须由实测 `Δg/Δφ` **复算**并写入，不填理论值 |
| 不满足时 | 该对**禁止用于 DMA**；若 profile 只允许 DMA，则整个器件 `reject` | 差分指向性完全依赖匹配，失配后无法用 L2 补救（2.9.1 的 gain 门限只管单通道绝对值）|

#### 2.13.4 输出与结论

筛选报告必含：`screening_id`、`device.serial`/批次、`n_channels`、逐通道 `{sensitivity, delta_db, bin, polarity, thd_pct, self_noise_dbov}`、`bin_histogram`、`pairing[]`、`reject_reasons[]`、`method`、`env`、`verdict`。

| `verdict` | 定义 |
| --- | --- |
| `pass` | 无 reject 理由；全部通道 ∈ {A, B}；若几何为 DMA，配对全部达标 |
| `weak` | 无 reject 理由，但存在 C 箱或 weak 项；仅允许非空间配置，报告须标注 `restricted_use=true` |
| `reject` | 任一通道触发判死；或 DMA 几何下配对不达标 |

### 2.14 L1 单通道电学校准

| 项 | 要求 |
| --- | --- |
| 激励 | **主**：耦合腔（coupler）+ 1 kHz 94 dB SPL 单音；**辅**：活塞发声器 250 Hz 124 dB，仅用于锚定绝对灵敏度（[典型器件-假设]：常见活塞发声器为 250 Hz/124 dB，具体以本机铭牌为准）|
| 测量量 | 逐通道**增益**（dBFS@94 dB SPL）、**相位**（1 kHz，相对参考通道）、**自噪声**（静音 10 s，dBov）|
| 环境 | 20–26 ℃、30–70% RH、本底 < 25 dB(A)、每次重夹紧、每通道 3 次重复 |
| 精度（目标，k=2）| 增益 ±0.15 dB；相位 ±0.5°；自噪声 ±0.5 dB |
| 可重复性（3 次极差）| 增益 ≤ 0.10 dB；相位 ≤ 0.3°；自噪声 ≤ 0.4 dB |
| 不确定度链 | 声校准器允差 Class 1 ≈ ±0.3 dB / Class 2 ≈ ±0.5 dB（[标准 IEC 60942]，**现行版允差需复核 [待核]**）+ 耦合腔耦合损失 ±0.2 dB [假设] + 重复性 0.1 dB ⇒ 合成 ≈ 0.4 dB（覆盖 2.13 的 0.3 dB 假设，方向自洽）|
| 输出 | `device` 段（`method=coupler_1khz` / `pistonphone_250hz`）；`l1.repeat[3]` 与重复性写入报告 |
| 与 L0 的关系 | L1 是 L0 的**精确复核**（绝对量、声学耦合）；但**L1 不做二次裁定**：判死只看 L0 阈值，避免"L1 测得更好就放行" |

### 2.15 L2 成阵声学校准（= `full`）的执行前置与拒绝策略

| 环节 | 规则 |
| --- | --- |
| 前置 | L0 `verdict ≠ reject`（硬门禁）；L1 已完成且 `fs` 一致；通道映射已脉冲校验；环境达标（2.5）|
| 测量 | 即 2.2 的 `full`：4 测点（0/90/180/270°）+ 静音 30 s + 3 次重复 |
| 拒绝 | 2.9.1 的四条门限；`array.fit.rejection_threshold_hit = true` ⇒ **退板**（`REJECT_BOARD`），**不写 `calib`** |
| 退板后 | 更换可疑通道（L0 C/reject 箱）→ 重装 → 重做 L1 + L2；**禁止**加大 EQ、放宽阈值、手工删通道后"算通过" |
| 与 `quick` | `quick` 同样受 2.9.1 约束（门限一致），差别只是 2 测点、无自噪声段；`quick` 的修正量若超限，同样退板 |

### 2.16 参数化：参数表、策略文件与需求基线的关系

#### 2.16.1 参数表（L0 / L1 / L2 全量可配；默认值 = v2.0 采用的建议值）

| 参数 | 单位 | 默认 | 允许范围 | 依据等级 | 配置位置 | 优先级 |
| --- | --- | --- | --- | --- | --- | --- |
| L0 `bin_width_db` | dB | 1.0 | 0.5–2.0 | [物理]+[典型器件] | `strategy.l0.bin_width_db` | 2 |
| L0 `bin_a_max_db` | dB | 1.0 | 0.3–1.5 | [典型器件] | `strategy.l0.bin_a_max_db` | 2 |
| L0 `bin_b_max_db` | dB | 2.0 | 1.0–2.5 | [典型器件] | `strategy.l0.bin_b_max_db` | 2 |
| L0 `reject_gain_db` | dB | 3.0 | 2.0–6.0（须 > `bin_b_max_db`）| [典型器件] | `strategy.l0.reject_gain_db` | 2 |
| L0 `thd_pass_pct` | % | 0.5 | 0.1–1.0 | [假设] | `strategy.l0.thd_pass_pct` | 2 |
| L0 `thd_reject_pct` | % | 1.0 | 0.5–3.0（须 > pass）| [假设] | `strategy.l0.thd_reject_pct` | 2 |
| L0 `selfnoise_warn_db` | dB | 3.0 | 1.0–6.0（相对同批中位）| 总纲 S6 / AC-13 | `strategy.l0.selfnoise_warn_db` | 2 |
| L0 `selfnoise_reject_db` | dB | 6.0（**本期不生效**）| 3.0–12.0 | 硬件阶段（S6 判死）| `strategy.l0.selfnoise_reject_db` | 2 |
| L0 `fr_weak_db` | dB | 3.0 | 1.0–4.0（1 kHz vs 4 kHz）| [假设] | `strategy.l0.fr_weak_db` | 2 |
| L0 `fr_reject_db` | dB | 6.0 | 4.0–10.0（与 L2 EQ 上限对齐）| [假设]+[物理] | `strategy.l0.fr_reject_db` | 2 |
| L0 `pair_dg_db` | dB | 0.30 | 0.10–0.60 | **[物理]** 零陷公式 | `strategy.l0.pair_dg_db` | 2 |
| L0 `pair_dphi_deg` | ° | 2.0 | 1.0–5.0 | **[物理]** | `strategy.l0.pair_dphi_deg` | 2 |
| L0 `pair_null_min_db` | dB | 25.0 | 15–35 | **[物理]** + 1 dB 余量 | `strategy.l0.pair_null_min_db` | 2 |
| L0 `sens_ref_mode` | enum | `batch_median` | `batch_median` / `nominal` | [假设] | `strategy.l0.sens_ref_mode` | 2 |
| L1 `stimulus` | enum | `coupler_1khz` | `coupler_1khz` / `pistonphone_250hz` / `electrical_ref` | [典型器件] | `strategy.l1.stimulus` | 2 |
| L1 `level_dbspl` | dB SPL | 94 | 84–114 | [标准] | `strategy.l1.level_dbspl` | 2 |
| L1 `repeats` | 次 | 3 | 2–5 | 重复性统计 | `strategy.l1.repeats` | 2 |
| L1 `gain_unc_db` | dB (k=2) | 0.15 | 0.10–0.30 | [标准-待核] | `strategy.l1.gain_unc_db` | 2 |
| L1 `phase_unc_deg` | ° | 0.5 | 0.2–1.0 | **[物理]** | `strategy.l1.phase_unc_deg` | 2 |
| L1 `repeat_gain_db` | dB | 0.10 | 0.05–0.20 | [假设] | `strategy.l1.repeat_gain_db` | 2 |
| L1 `repeat_phase_deg` | ° | 0.3 | 0.1–0.5 | **[物理]** | `strategy.l1.repeat_phase_deg` | 2 |
| L1 `temp_c` | ℃ | 20–26 | 15–30 | [标准-待核] | `strategy.l1.temp_c` | 2 |
| L1 `rh_pct` | % | 30–70 | 20–80 | [假设] | `strategy.l1.rh_pct` | 2 |
| L1 `noise_floor_dba` | dB(A) | 25 | 20–35 | [假设] | `strategy.l1.noise_floor_dba` | 2 |
| L2 `max_gain_db` | dB | 3.0 | 2.0–6.0 | [典型器件] | `strategy.l2.max_gain_db` | 2 |
| L2 `max_delay_samples` | 采样 | 0.25 | 0.10–0.50 | **[物理]** | `strategy.l2.max_delay_samples` | 2 |
| L2 `max_eq_db` | dB | 6.0 | 3.0–12.0 | [典型器件]+[物理] | `strategy.l2.max_eq_db` | 2 |
| L2 `wng_drop_db` | dB | 3.0 | 1.0–6.0 | **[物理]** | `strategy.l2.wng_drop_db` | 2 |
| L2 `eq_resolution` | enum | `third_octave` | `third_octave` / `one_octave` | — | `strategy.l2.eq_resolution` | 2 |
| L2 `positions` | 个 | 4 | 2–8 | 2.5 声源要求 | `strategy.l2.positions` | 2 |
| L2 `enforcement` | enum | `WARN` | `WARN` / `ENFORCE` | 2.9 决策 | `strategy.enforcement` | 2 |

**优先级取值**：1 = CLI 显式参数（仅本次运行）；2 = 策略文件；3 = profile（`MAD.meta` 内可承载少量默认）；4 = 本文档默认值（需求基线）。

#### 2.16.2 策略文件结构

```json
{
  "strategy_version": "1.0",
  "profile_id": "r1",
  "baseline_ref": "需求基线-2026-12/r1",
  "effective_from": "2026-12-18",
  "approved_by": "系统架构师",
  "params": { "l0.bin_width_db": 1.0, "l2.max_gain_db": 3.0 },
  "overrides": [
    { "path": "l2.max_eq_db", "value": 8.0, "reason": "产线实测频响差偏大", "approved_by": "…" }
  ]
}
```

**加载规则**：① 只接受参数表内的键，未知键 ⇒ 拒绝（工具内码 `E_STRATEGY`）；② 值必须落在"允许范围"，**越界即拒绝、不得 clamp**；③ 单调性校验 `bin_a ≤ bin_b < reject`、`thd_pass < thd_reject`、`selfnoise_weak < reject`，违反即拒绝；④ `overrides` 必带 `reason` 与 `approved_by`，并逐条出现在报告 `params_used` 中。

#### 2.16.3 与需求基线（CRT，`[待总纲定义]`）的关系

| 层 | 管什么 | 谁维护 | 可变性 |
| --- | --- | --- | --- |
| **需求基线**（CRT，`[待总纲定义]`）| 参数的**允许范围**、依据等级、验收口径、默认值基线 | 总纲 / 架构师 | 变更需评审 |
| **策略文件** | 某 profile 的**取值实例**（默认值的具体落地） | 产线 / 项目 | 可在允许范围内调整 |
| **CLI** | 单次运行的临时覆盖 | 操作者 | 仅本进程 |

**一句话**：**需求基线定"能不能"，策略文件定"取多少"，CLI 只管这一次**；策略文件越界即拒绝，不靠 clamp 静默降级；**冲突时需求基线优先**。

> **[待总纲定义]** 正文不再把 CRT 当既定术语使用：文中一律称"**需求基线**"，仅在首次出现处括注 "（CRT）"。该术语的权威定义以总纲为准；**在其定义前，本节所有"允许范围/依据等级/冲突优先"规则只约束本文工具的实现，不外推到其他产物**。
> **留痕**：生效值写入报告 `params_used`（报告字段，**不入** `calib`/`MAD` schema，故无需 CR）。

## 3. 模拟设备 profile `VD-1`

### 3.1 定义

`VD-1`：**本机模拟输出作为被测设备**——由本地仿真器（或回放器）生成多通道音频，按与真机**完全相同的契约**进入处理链；它是一份 profile + 一个运行模式，不是新契约。

| 字段 | `VD-1` 取值 | 说明 |
| --- | --- | --- |
| `profile_id` | `vd1-r1mirror`（默认）/ `vd1-48k`（可选变体）| 报告与 `AudioFrame.profile_id` 均用它 |
| `device_class` | **`simulated`** | 报告必填；真机为 `hardware` |
| 几何 | 与 `R1` 相同：UCA4、`r=32 mm`、`L=64 mm`、`spacing=45.25 mm` | 保证与真机逐字段可比 |
| `M` / `fs` | 4 / 16000（变体 8 / 48000）| 变体用于通用层参数化回归 |
| 通道 | `n_ch=6`，`channel_map=["processed","mic0","mic1","mic2","mic3","ref"]` | 与 `R1` 相同 |
| 帧参数 | 512 / 160 / `sqrt_hann` | 与 `R1` 相同 |
| `calib` 档 | **同一套**：`none` / `quick` / `full` 均可 | `none` = 恒等；`full` 需配合 `--inject` |
| 激励 | 可由仿真器直接生成声源（含 RIR），也可回放真实录音 | 两模式都要打标 `simulated` |

### 3.2 如何做到"与真机同契约"

| 契约面 | `VD-1` 做法 | 一致性证据 |
| --- | --- | --- |
| 帧 | 按 `MAD.frame` 切 512/160，`s16le` 交织 | 与真机同一 `AudioFrame` 校验器，`E_CONTRACT` 共用 |
| 时间戳 | `t_start_ns = t0 + round(seq·hop/fs·1e9)`（合成）| 通过抖动 ≤ 2 ms 校验；**抖动为 0，属理想化** |
| `seq` | 从 0 单调，可按配置注入空洞（测 `E_OVERRUN`）| 与真机同码路径 |
| 通道映射 | 用 `MAD.channel_map` 驱动；可配置注入错映射（测 `E_CHMAP`）| 同校验器 |
| `calib` | 同一 `calib.json v1`，同一 `calib_id` 语义，同一 `E_CALIB` 规则 | 同加载器 |
| 电平 | `dBov` 统一；峰值 ≤ −1 dBov | 同电平检查 |
| 产物 | 同一评估脚本、同一指标库 | 报告可直接并列 |

### 3.3 `device_class` 的标注方式（不新增 `AudioFrame` 字段）

- **报告层强制**：`report.device_class` 必填，`simulated` 时报告首页加红标："**模拟设备结果，不得作为产品指标或对客承诺**"；
- **profile 注册表**：`profile_id → device_class` 的映射由 profile 管理侧维护，运行时不感知（避免给 `AudioFrame` 加字段，也就不需要 CT-5 变更）；
- **产物命名**：`calib_id`/`report_id` 以 `vd1-` 前缀，防止与真机产物混用；
- 若总纲希望运行时也能区分，则走 **[CR-04]**（`meta.device_class`），不采纳时用命名约定替代。

### 3.4 能力矩阵（按"本期范围 / 硬件阶段"划分，非否决表）

| 能力 / 风险 | 本期（`VD-1`）| 硬件阶段（真机）| 本期判定 · 归属 |
| --- | --- | --- | --- |
| 契约字段完整性（`AudioFrame`）| **覆盖** | 覆盖 | CAL-AC-01 · 本期 |
| `seq`/丢帧/时间戳容错 | **覆盖（可注入）** | 覆盖 | CAL-AC-09 · 本期 |
| 通道映射正确性与错映射拦截 | **覆盖（可注入）** | 覆盖 | CAL-AC-11 · 本期 |
| `calib` 加载/应用/过期/不匹配 | **覆盖** | 覆盖 | CAL-AC-10、CAL-AC-11 · 本期 |
| 增益/延迟/频响的**算术正确性** | **覆盖（注入已知值）** | 覆盖 | CAL-AC-03、CAL-AC-04 · 本期 |
| 拟合算法本身（`fit` 的估计精度）| **覆盖（注入后可算真值）** | 覆盖 | CAL-AC-06 · 本期 |
| DOA/BF 链路连通与指标口径 | **覆盖** | 覆盖 | CAL-AC-01、CAL-AC-06 · 本期 |
| 延迟预算 `L_algo` | **部分**（无真实 I/O 与调度抖动）| 覆盖 | 本期以规范值核对，实测归 `H-BL1` |
| 算力/功耗/内存 | 范围外 | 覆盖 | 硬件阶段 `H-BL1` 实测 |
| 时钟漂移 / ppm 偏差 | 范围外 | 覆盖 | **移交 `H-BL2`**（本期不做、不据此否决）|
| 自噪声 / 本底 | 范围外 | 覆盖 | **移交 `H-BL3`** |
| 麦克风失配的真实分布 | 范围外 | 覆盖 | **移交 `H-BL4`**（本期只验"可收敛到注入值"）|
| 器件前处理（AEC/NS/AGC）旁路真实性 | 范围外 | 覆盖 | **移交 `H-BL5`** |
| 削波/ADC 非线性/THD | 范围外 | 覆盖 | **移交 `H-BL5`** |
| 声学环境（混响、散射体、近场）| 部分（仿真 RIR）| 覆盖 | 差异由 3.7 的 C7 容差吸收；超差归因见 3.7 |
| 批次一致性 / 产线波动 | 范围外 | 覆盖 | **移交 `H-BL4`**（多台统计）|

> 读法：**"范围外"= 不在本期验收范围、由硬件阶段单独排期**，不是"`VD-1` 有缺陷"。本期只对"本期"列判通过与否。

### 3.5 移交硬件阶段的风险清单（本期范围外，**非否决项**）

下列三项及以上风险**不在本期范围**，由硬件阶段单独排期；本期只登记归属与移交条件，**不据此否决 `VD-1` 或校准工具**。

| # | 风险 | 为什么本期不做 | 移交归属 | 移交前置条件 |
| --- | --- | --- | --- | --- |
| 1 | **时钟漂移 / ppm 偏差** | `VD-1` 时间戳由样本序号合成，抖动恒为 0，无法暴露晶振 ppm、USB 异步重采样、长时累积漂移（真机 100 s 约 2 ms）| `H-BL2` | 真机 ≥100 s 长录 + 抖动统计脚本 |
| 2 | **自噪声 / 本底** | 模拟本底由生成器决定，与 MEMS 器件无关；`self_noise_dbov` 在 `VD-1` 上只有算术意义 | `H-BL3` | 静音房（<30 dB(A)）+ 30 s 静音录音 |
| 3 | **麦克风失配的真实分布** | `VD-1` 的失配是**注入**的（已知、可控、可复现）；真实器件失配未知、非高斯、随批次 | `H-BL4` | ≥3 台同型号 + 产线抽样 |
| 4 | 器件前处理旁路真实性、削波/ADC 非线性/THD、机械公差与装配应力、温度漂移、批次一致性、产线良率 | 同上：需要物理器件与产线条件 | `H-BL5` / `H-BL4` | 固件回读权限 + 多台样机 |

> **定性**：本期通过的准确含义是"**校准工具与契约链路在本期范围内可用**"；真机性能结论由硬件阶段的 H 组给出（比对方法见 3.7）。**不把本期结论外推为产品指标**这一点仍然成立——但这是"结论外推限制"，**不是**"本期验收不成立"。

### 3.6 `VD-1` 与 `none` / `full` 的关系（关键约束）

| 组合 | 预期 | 断言 |
| --- | --- | --- |
| `VD-1 + none` | 恒等直通 | 与输入逐样本差 ≤ 1 LSB（CAL-AC-02）|
| `VD-1 + full`，**无注入** | 拟合结果应为零 | `\|gain_db\| ≤ 0.01`、`\|delay\| ≤ 0.005`；与 `none` 臂输出字节一致（CAL-AC-05）|
| `VD-1 + full`，**注入已知失配** | 拟合应回到注入值 | 残余达 2.9 阈值（CAL-AC-06）|
| `VD-1 + none`，注入失配 | **不补偿** | 残余 = 注入值 ±10%；用于证明"none 不是隐藏校准"（CAL-AC-06b）|

### 3.7 `VD-1` → 真机 的基线对比方法（只换 `device_class` 一个变量）

**保持不变的量**：`profile_id` 与几何（`MAD` 逐字节相同）、`frame`/`hop`/`channel_map`、`calib` 场景与 `calib_id` 规则、数据集与随机种子（同 WAV/RIR/文本、同 `--seed`）、`tool_version` 与 `contract_baseline`。
**唯一变量**：`device_class`（`simulated` ↔ `hardware`）及其带来的真实录音。**任何其他差异都必须先在配置侧消除，否则比对结论不计。**

| # | 比对项 | 单位 | 容差（真机 − `VD-1`）| 判定方式 |
| --- | --- | --- | --- | --- |
| C1 | 契约字段一致率 | % | 100%，且 `E_*` 计数为 0 | 一致即通过；任一 `E_*` ⇒ 归因"配置不一致" |
| C2 | 时间戳抖动 p95 | ms | **不比数值**，只核对真机 ≤ 2 ms | 合规即通过（`VD-1` 恒为 0，只作对照）|
| C3 | 4 方位通道映射判定 | — | 完全相同 | 任一方位不同 ⇒ 归因"映射/装配" |
| C4 | `gain_db`（逐通道）| dB | ±0.20 | 超差 ⇒ 归因"器件失配分布" |
| C5 | `delay_samples`（逐通道）| 采样 | ±0.02 | 同上 |
| C6 | `eq_bands` 偏差（1/3 oct）| dB | ±0.50 | 同上 |
| C7 | DOA MAE（4 方位，SNR 20 dB）| ° | ±2.0° 或 ±20%（取宽者）| 超差 ⇒ 归因"仿真缺项（混响/散射）"或"算法实现分歧" |
| C8 | STOI（5 dB babble）| — | ±0.010 | 同上 |
| C9 | `calib` 结构与值域 | — | 100% 通过 `calib v1` 校验 | 失败 ⇒ 归因"实现分歧" |
| C10 | `L_algo` / 算力 / 功耗 | ms / MMAC/s / mW | **不比对**（`VD-1` 无真实 I/O、调度与功耗）| 由 `H-BL1` 单测 |

**判定规则**
1. C1–C9 全部在容差内 ⇒ `compare` 报告标 `portable=true`，**`VD-1` 的结论可沿用到真机**；
2. 任一超差 ⇒ `portable=false`，按三类归因登记：**① 仿真缺项**（混响/散射/器件非线性）→ 移交 H 组；**② 配置不一致**（`MAD`/`calib`/数据集/种子不同）→ 本组修正后重跑，**不计失败**；**③ 算法实现分歧** → 提算法侧；
3. 归因未闭合前，**不得用 `VD-1` 数字替代真机数字**（与 §3.3 红标一致）。

---

### 3.8 在 `VD-1` 上验证筛选 / 分箱 / 拒绝（合成失配注入）

注入向量以 `inject/*.json` 描述（逐通道 `gain_db` / `delay_samples` / `polarity` / `thd_pct` / `self_noise_dbov` / `eq_tilt_db`），由仿真器在**声源侧**施加，使 L0/L1/L2 看到的是"器件行为"而非"校准结果"。

| 向量 | 注入 | 期望 L0 | 期望 L2 | 期望 `calib` / 退出码 | 判据 |
| --- | --- | --- | --- | --- | --- |
| TV-01 | 无 | 全 A，`verdict=pass` | 修正 ≈ 0（≤0.01 dB / ≤0.005 采样）| 签发；0 | 与 CAL-AC-05 一致 |
| TV-02 | `mic1 gain=+0.8 dB` | `bin=B`，pass | 修正 0.8 dB | 签发；0（WARN）| `bin` 复算一致（CVA-02）|
| TV-03 | `mic1 gain=+2.5 dB` | `bin=C`，`verdict=weak` | 修正 2.5 dB | 签发但 `restricted_use=true`；2 | 非 DMA profile 才允许 |
| TV-04 | `mic1 gain=+3.5 dB` | `bin=reject` | **不执行** | 不签发；**8** | `REJECT_DEVICE`；L1/L2 均不得启动 |
| TV-05 | `mic2 polarity=inverted` | `reject`（极性）| 不执行 | 不签发；8 | 报 `polarity_inverted` |
| TV-06 | `mic1 thd=1.5%` | `reject`（THD）| 不执行 | 不签发；8 | 报 `thd_exceeded` |
| TV-07 | `mic3 self_noise=+8 dB` | **`WARN`**（本期不判死，O-8 裁定）| 执行 | **签发**；2 | `reject` 门限留硬件阶段；不得因自噪声拒收 |
| TV-08 | 配对两通道 `Δφ=30°@1 kHz` | `pass`（bin 不变）但 **pairing fail** | 不执行（DMA profile）| 不签发；8 | 报 `pairing_failed`；非 DMA 时降为 `weak` |
| TV-09 | `mic0 delay=0.4 采样`（装配误差，L0 全 A）| **pass** | 修正 0.4 > 0.25 ⇒ **退板** | 不签发；8 | `REJECT_BOARD`；证明"L0 通过 ≠ L2 可修" |
| TV-10 | `mic1 4 kHz 衰减 8 dB` | `reject`（频响抽检 >6 dB）| 不执行 | 不签发；8 | 报 `fr_out_of_range` |
| TV-11 | 两通道 `+2.5 dB`、其余 0 | `weak`；DMA profile ⇒ `reject` | 视上一条 | weak：签发 restricted（2）；DMA：8 | 混合档位的裁决顺序：**reject 优先于 weak** |
| TV-12 | `mic1 gain=+3.0 dB`（恰在门限）| `bin=C`（≤3.0 不判死）| 修正 3.0 = 门限 ⇒ 允许但 WARN | 签发；2 | 明确边界语义：门限一律取 **≤** |

**向量组判据**：① 每个向量单次运行内完成，`screening.verdict`/`bin`/`pairing` 与上表逐格一致；② 同一向量重跑 20 次结论完全一致（阈值无抖动）；③ TV-09 与 TV-04 必须分别命中"L2 退板"与"L0 拒收"两条不同路径，**不得合并为一个错误码**；④ 所有拒收向量的产物目录中**不存在**新 `calib` 文件。

---

### 3.9 三类样本覆盖矩阵（正常 / 临界 / 该退板）

**分类定义**：**正常** = L0 全 A/B 且 L2 修正 ≤ 50% 门限；**临界** = 落在判据 ±10% 内、或触发 weak 档、或修正量达门限 80–100%；**该退板** = 任一判死条件或 L2 修正超门限。

| 类 | 向量 | 注入 | L0 结论 | L1 行为 | L2 行为 | 写 `calib` | 退板 | 判据 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 正常 | TV-01 | 无 | pass / 全 A | 执行 | 修正 ≈ 0 | 是 | 否 | 与 `none` 臂字节一致 |
| 正常 | TV-02 | `+0.8 dB` | pass / B | 执行 | 0.8 dB（≤50% 门限）| 是（WARN）| 否 | `bin` 复算一致 |
| 正常 | TV-13 | 自噪声 `+4 dB` | **weak**（自噪声档）| 执行 | ≤1 dB | 是（`restricted_use`）| 否 | weak 不阻断签发 |
| 临界 | TV-03 | `+2.5 dB` | weak / C | 执行 | 2.5 dB（83% 门限）| 是（`restricted_use`）| 否 | 仅非 DMA |
| 临界 | TV-12 | `+3.0 dB` | C（**恰等于**判死线）| 执行 | 3.0 dB（= 门限，取 `≤`）| 是（WARN）| 否 | 边界语义固定 |
| 临界 | TV-14 | THD `0.7%` | **weak**（0.5–1.0%）| 执行 | 正常 | 是（`restricted_use`）| 否 | weak 档可签发 |
| 临界 | TV-15 | 单通道 `4 kHz` 倾斜 `5 dB` | pass（≤6 dB 抽检线）| 执行 | 5 dB（83% EQ 门限）| 是（WARN）| 否 | 不得截断 |
| 临界 | TV-07 | 自噪声 `+8 dB` | **WARN**（不判死）| 执行 | 正常 | **是** | 否 | 按 O-8：只记录 + `WARN`，`reject` 留硬件阶段 |
| 临界 | TV-08 | 配对 `Δφ=30°` | pass（bin 不变）但 **pairing fail** | 执行 | **不执行**（DMA profile）| 否 | **是**（REJECT_DEVICE）| 非 DMA 降为 weak |
| 该退板 | TV-04 | `+3.5 dB` | reject | 不执行 | 不执行 | 否 | 是（REJECT_DEVICE）| 退出码 8 |
| 该退板 | TV-05 | 极性反相 | reject | 不执行 | 不执行 | 否 | 是（REJECT_DEVICE）| `polarity_inverted` |
| 该退板 | TV-06 | THD `1.5%` | reject | 不执行 | 不执行 | 否 | 是（REJECT_DEVICE）| `thd_exceeded` |
| 该退板 | TV-10 | `4 kHz` 衰减 `8 dB` | reject（>6 dB）| 不执行 | 不执行 | 否 | 是（REJECT_DEVICE）| `fr_out_of_range` |
| 该退板 | TV-09 | 延迟 `0.4 采样` | **pass** | 执行 | 0.4 > 0.25 ⇒ 退板 | 否 | 是（**REJECT_BOARD**）| 证明 L0 通过 ≠ L2 可修 |
| 该退板 | TV-11 | 两通道 `+2.5 dB` | DMA ⇒ reject / 非 DMA ⇒ weak | 执行 | 视上 | DMA 否 / 非 DMA 是 | DMA 是 | 裁决顺序 reject > weak |
| 该退板 | TV-16 | `WNG` 下降 `4 dB` | pass | 执行 | 4 > 3 ⇒ 退板 | 否 | 是（**REJECT_BOARD**）| 防"用性能换一致性" |

**覆盖判据**：① 三类各 ≥3 个向量；② 正常类必须含"零注入"；③ 临界类必须含"恰好等于门限"（TV-12）与"配对失败但单通道合格"（TV-08）；④ 退板类必须同时覆盖 **`REJECT_DEVICE` 与 `REJECT_BOARD` 两条不同路径**（TV-04 vs TV-09/TV-16）；⑤ 每类至少 1 个向量同时影响多通道（TV-11、TV-16）。

## 4. 第一阶段可执行验收用例

### 4.0 验收口径：两级状态（**不得混称**）

| 级别 | 名称 | 判定内容 | 证据来源 | 当前状态 | 签发方 |
| --- | --- | --- | --- | --- | --- |
| **一级** | **工具就绪（模拟验收通过）** | **总纲 §4.8.5 的 `AC-01…AC-18`** 在 `VD-1`（`device_class=simulated`）全部通过（执行用例 = 本文 `CAL-AC` 映射，见 §4.3）| 校准报告 + `verification_record{level=1}` | **本期可达成** | 系统架构师 |
| **二级** | **校准能力验收** | **总纲 `AC-19`**（真机 `none` vs `full`）+ 硬件验收表；本文 `CAL-AC` 中随硬件项见 §4.3 的 `[无对应]`/移交标注 | `device_class=hardware` 的报告 | **随硬件排期，尚未启动** | 架构师 + 硬件负责人 |

> **编号口径（v2.2 定稿，不取并集）**
> 权威是**总纲 §4.8.5 的 `AC-01…AC-19`**。本文早期版本自用的 `AC-xx` 与总纲**同前缀不同义**，已全部改名为 **`CAL-AC-01…CAL-AC-27`**（含 `CAL-AC-06b`），映射见 §4.3。
> **一级判定 = 总纲 `AC-01…AC-18` 全过**（`VD-1`）；`CAL-AC` 只是把每条总纲 AC 落到可执行用例的**执行层编号**，**不另立验收集合、不做两套相加**。总纲 `AC-19` = 二级（硬件阶段）。
> 本文 `CAL-AC` 中 **4 条 `[无对应]`**（01 契约字段、10 过期 `calib`、11 错映射加载、23 `--emit 1/2` 等值）**不并入一级**，归属见 §4.3。`CAL-AC-17` 已按 **O-8 裁定**闭合：THD 拦截 → AC-04（S7）；**自噪声只记录 + `WARN`** → AC-13，`reject` 留硬件阶段。
> **总纲 AC 中本文暂无执行用例的 5 条**（AC-02/03 六步跑通、AC-10 公共延迟、AC-12 映射验证、AC-13 自噪声记录、AC-18 文档 30 分钟）**由总纲指定执行方，本文不重复**；**AC-14 波束改善已在本文补执行用例（`CAL-AC-28`，§4.4）**。

| 编号 | 前置 | 步骤 | 通过判据 | 失败判据 |
| --- | --- | --- | --- | --- |
| **CAL-AC-01** | `VD-1 + none` | 跑 60 s，逐帧过 `AudioFrame v1` 校验器 | 0 个 `E_*`；字段齐全；`calib_id` 匹配 | 任一 `E_CONTRACT/E_MAD/E_FS/E_CHMAP/E_CALIB` |
| **CAL-AC-02** | `VD-1 + none` | 输入与输出逐样本比对 | 最大差 ≤ 1 LSB；RMS 差 ≤ 0.01 dB | 差 > 1 LSB 或 RMS 差 > 0.01 dB |
| **CAL-AC-03** | `VD-1 + full`，`calib` 注入 `mic1 gain_db=+3.0` | 测 `mic1` 通道幅度变化 | 3.00 dB ± 0.10 dB | 偏差 > 0.15 dB |
| **CAL-AC-04** | 注入 `mic2 delay_samples=+0.4` | 拟合残余 | 残余 ≤ 0.05 采样 | > 0.10 采样 |
| **CAL-AC-05** | `VD-1 + full`，无注入 | 与 `none` 臂比对 | `\|gain\| ≤ 0.01 dB`、`\|delay\| ≤ 0.005`；两臂输出哈希相同 | 任一超出，或哈希不同 |
| **CAL-AC-06** | `VD-1 + full`，注入 `+3 dB / 0.4 采样 / ±2 dB 倾斜` | 拟合 + 残余评估 | 残余满足 2.9 全部目标列 | 触发任一"硬失败线" |
| **CAL-AC-06b** | `VD-1 + none`，同注入 | 残余评估 | 残余 ≈ 注入值（±10%），证明 none 不补偿 | 残余显著小于注入值（说明 none 偷偷校准了）|
| **CAL-AC-07** | 任一 `VD-1` 运行 | 查报告 | `device_class=simulated`、`profile_id=vd1-*`、首页红标存在 | 缺失、或写成 `hardware` |
| **CAL-AC-08** | 任一校准 | 查报告 | `calib_id`/`mad_ref`/`tool_version`/`artifacts[].sha256` 齐全且与实际文件一致 | 缺失或 hash 不匹配 |
| **CAL-AC-09** | 故意把 SNR 降到 10 dB（或制造削波）| 跑 `calibrate` | 退出码 7；**不产生新 `calib`**；旧文件 mtime 不变 | 退出码 0/2，或写出半成品 |
| **CAL-AC-10** | 用过期 `calib`（`valid.until` 已过）| 跑实时链路 | 拒绝/降级单通道 + 报 `E_CALIB` | 静默继续 |
| **CAL-AC-11** | `calib.mapping` 与 `MAD.channel_map` 不一致 | 加载 | 报 `E_CHMAP`，不进入实时 | 加载成功 |
| **CAL-AC-12** | `VD-1` 报告 | 检查结论措辞 | `residual_risks` 含 3.5 移交清单的三项（时钟漂移/自噪声/失配）并各带 H 编号；无"产品可达 X"类断言 | 缺项或出现产品性能断言 |
| **CAL-AC-13** | `mical fit` 重跑同一批 WAV | 与已写 `calib` 比对 | `gain` 差 ≤ 0.02 dB、`delay` 差 ≤ 0.005 采样 | 超出（说明拟合不可复现）|
| **CAL-AC-15** | `VD-1` L0，注入 TV-01/02/03/12 | 查筛选报告 | `bin` 与 2.13.2 逐格一致；`bin` 可由 `delta_db` 复算（CVA-02）| 落错箱或无法复算 |
| **CAL-AC-16** | TV-05（反相） | 跑 L0 | `verdict=reject`，`reject_reasons` 含 `polarity_inverted`；不签发 | 放行或只告警 |
| **CAL-AC-17** | TV-06（THD 1.5%）/ TV-07（自噪声 +8 dB）| 跑 L0 | THD：报 `thd_exceeded`、退出码 8、不签发；**自噪声：只记 `WARN`、仍签发（退出码 2）**，`screening.verdict` 不因自噪声降为 `reject` | THD 放行；或**自噪声导致拒收** |
| **CAL-AC-18** | `VD-1` L1，3 次重复 | 查 `l1.repeatability_*` | 极差 ≤ 0.10 dB / 0.3°；不确定度 ≤ 0.15 dB（k=2）| 超限（说明流程不可重复）|
| **CAL-AC-19** | 同一 `VD-1` 先 L0 后 L1 | 比对同通道灵敏度 | `\|L0 − L1\| ≤ 0.30 dB`（L1 更准，差异应落在 L0 不确定度内）| > 0.5 dB（说明某一层实现有误）|
| **CAL-AC-20** | TV-09（延迟 0.4 采样，L0 全 A）| 跑 L2 | 退板：`rejection_threshold_hit=true`、`verdict=REJECT_BOARD`、退出码 8、**不写 `calib`** | 写入或自动截断到 0.25 |
| **CAL-AC-21** | TV-04（+3.5 dB）| 跑 `--layer l2` | 前置门禁拒绝，L1/L2 均未启动（日志无 measure 阶段）| 启动采集 |
| **CAL-AC-22** | TV-01…TV-12 全组 | 批量跑 | 12 个向量结论与 3.8 表逐格一致；重跑 20 次一致 | 任一格不符或抖动 |
| **CAL-AC-23** | 同时输出 `--emit 1` 与 `--emit 2` | 校验两版 | `2.0` 通过 `CVA-01…08`；`1.x` 扁平结构可通过旧解析且字段值等值映射 | 任一版校验失败或值不等 |
| **CAL-AC-24** | 边界值 3.0 dB / 0.25 采样 / 6.0 dB | 跑 L0→L2 | 取 `≤` 语义：恰好等于门限时**允许**并标 WARN；超 0.01 即退板 | 边界判定翻转 |
| **CAL-AC-25** | 策略文件 `l2.max_gain_db = 7.0`（越界）| 加载策略 | 拒绝加载，`E_STRATEGY`，退出码 4；**不 clamp、不静默降级** | 加载成功或取值被夹到 6.0 |
| **CAL-AC-26** | 同一参数在 CLI / 策略文件 / profile 三层给不同值 | 跑一次校准 | `params_used` 显示 CLI 值生效；去掉 CLI 后策略值生效；再删策略后回落到需求基线默认 | 生效值与覆盖链不符 |
| **CAL-AC-27** | 报告与验收记录 | 措辞检查 | 只出现 §4.2 允许措辞；`verification_record` 含 `level=1` 与 `device_class=simulated` | 出现任一禁止措辞 |
| **CAL-AC-28** | 注入 `inject/wng-p01.json`，DS 波束器、oracle DOA、后滤波关闭 | 跑 `none` 臂与 `full` 臂，按 §4.4.4 算 WNG | `ΔWNG ≥ 1.0 dB` 且 `loss ≤ 0.5 dB`；4 方位均 ≥0.5 dB；三次重跑差 ≤0.10 dB | `ΔWNG < 1.0 dB`、`loss > 0.5 dB`、任一 Principal 方位为负、或重跑差 >0.10 dB |

**门禁（v2.2 定稿）**：**一级「工具就绪（模拟验收通过）」= 总纲 `AC-01…AC-18` 在 `VD-1` 上全部通过**（`CAL-AC` 为其执行映射，不叠加），结论措辞固定为"**工具就绪（模拟验收通过）**"。**二级「校准能力验收」不因一级通过而成立**，须**总纲 `AC-19`**（真机 `none` vs `full`）+ `H-BL1`/`H-BL3`。原 CAL-AC-14（≡ 总纲 `AC-19`）**已移出本阶段**，转入 §4.1 的 `H-BL1`——**不作为本期验收项，也不作为否决项**。措辞约束（见 4.2）：在 `H-BL1` 完成前**不得声称"校准能力已验收/真机验收通过"**，只能声称"**工具就绪（模拟验收通过）**"，并附 `device_class=simulated` 与 `level=1`。

**验收记录（必填留痕）**

| 项 | 取值 |
| --- | --- |
| `verification_record.device_class` | **`simulated`**（不得因通过而省略或改写为 `hardware`）|
| `verification_record.level` | **`1`**（`1`=工具就绪/模拟；`2`=校准能力/硬件）|
| `verification_record.scope` | **`AC-01..AC-18（总纲 §4.8.5）`**；执行用例见 `CAL-AC` 映射 §4.3 |
| `verification_record.tool_version` / `contract_baseline` | 如 `mical 0.1.0` / `audio-plan v0.7` |
| `verification_record.date` | ISO8601 |
| `verification_record.verdict_text` | 固定措辞"**模拟设备验证通过（校准工具与契约链路）**；真机性能待硬件阶段" |

### 4.1 硬件阶段 backlog（本期不执行、不参与验收）

| 编号 | 内容 | 归属 | 前置条件 |
| --- | --- | --- | --- |
| `H-BL1` | 真机 `none` vs `full` 两臂对比（**原 CAL-AC-14，≡ 总纲 `AC-19`**），含延迟/算力/功耗实测 | 硬件阶段 H 组 | ≥1 台真机 + 静音环境 + 2.9 阈值转 `ENFORCE` |
| `H-BL2` | 时钟漂移与长录稳定性 | H 组（`H1`）| 真机 ≥100 s 长录 |
| `H-BL3` | 自噪声实测与 `MAD #31` 校核 | H 组（`H2`）| 静音房 |
| `H-BL4` | 多台失配分布与批次一致性 | H 组（`H3`）| ≥3 台同型号 |
| `H-BL5` | 器件前处理旁路真实性、削波/THD | H 组（`H1`）| 固件回读权限 |

---

### 4.2 措辞对照表（**允许 / 禁止**）

| 场景 | ✅ 允许 | ❌ 禁止 | 为什么 |
| --- | --- | --- | --- |
| 本期结论 | "工具就绪（模拟验收通过）"、"模拟设备验证通过（校准工具与契约链路）" | "校准工具已验收"、"校准能力已验收" | 一级只证明契约与算术链路，不含真机能力 |
| 真机能力 | "校准能力验收待硬件阶段（`H-BL1`/`H-BL3`）" | "真机验收通过"、"校准精度已达 ±0.15 dB" | 二级未启动，任何真机数字不存在 |
| 器件结论 | "该批次 L0 全部 pass，A 箱占 x%" | "器件灵敏度 ±0.15 dB"（把 L1 不确定度当器件规格）| 不确定度 ≠ 器件指标 |
| 产品结论 | "模拟链路下 STOI 改善 x"（须标 `simulated`）| "产品可达 STOI x"、"上线后可提升 x dB" | 模拟结果不得外推为产品指标 |
| 退板 | "TV-09 触发 `REJECT_BOARD`，该板退检" | "校准后已修正 0.4 采样偏差"（把退板说成修正）| 掩盖缺陷违反 2.9.1 |
| 验收级别 | "一级通过，二级未启动" | "验收通过"（不写级别）| 两级必须显式标注 |

**落地方式**：`verification_record` 增加 `level=1|2`（报告字段，不入 schema）；CAL-AC-27 对报告做措辞扫描；对外文档引用本文结论时必须原样携带级别与 `device_class`。

### 4.3 `CAL-AC` → 总纲 `AC` 映射（权威：总纲 §4.8.5）

> 读法：**总纲 `AC` 是验收判定单位**；`CAL-AC` 是本文的执行用例编号。一个总纲 AC 可对应多条 `CAL-AC`（更细），反之不成立。

| `CAL-AC` | 本文内容 | 总纲 `AC` | 说明 |
| --- | --- | --- | --- |
| CAL-AC-01 | 契约字段完整性（60 s，0 个 `E_*`）| **[无对应]** | 属 CT-5 契约验收，不在 §4.8 校准 AC 范围；保留为本文前置门禁，**不进一级判定** |
| CAL-AC-02 | 恒等直通（差 ≤1 LSB）| AC-01 | 总纲看两段 flat + `applied=false`，本文看输出恒等，互为证据 |
| CAL-AC-03 | 增益算术（+3 dB → 3.00±0.10）| AC-07 | 总纲看残差 std；本文看单点算术正确性 |
| CAL-AC-04 | 延迟补偿（残余 ≤0.05 采样）| AC-11 | 总纲门限更宽（full ≤0.5 采样），本文更严 |
| CAL-AC-05 | 无注入归零 | AC-05 | 判定可复算、同输入同哈希 |
| CAL-AC-06 | 注入闭环 | AC-08 | 总纲看改善 ≥50% 或 ≥1.0 dB |
| CAL-AC-06b | `none` 不补偿 | AC-01 | `none` 档诚实 |
| CAL-AC-07 | `device_class=simulated` 标注 | AC-15 | 报告完整性含 `device_class` |
| CAL-AC-08 | 可追溯（hash/版本）| AC-17 | `calib_id` 反查 `run_id`、`geometry_hash` |
| CAL-AC-09 | 失败不写盘（原子性）| AC-16 | 同属不变量类；总纲未逐字写原子写 |
| CAL-AC-10 | 过期 `calib` 拒绝 | **[无对应]** | 运行时 `E_CALIB` 语义，归 §5.4 契约，**不进一级** |
| CAL-AC-11 | 错映射加载拒绝 | **[无对应]** | 运行时 `E_CHMAP`；**映射写入正确性由 AC-12 覆盖**（负向：镜像/反相）|
| CAL-AC-12 | 报告措辞 | AC-15 | 报告完整性 |
| CAL-AC-13 | 拟合可复现 | AC-05 / AC-17 | 双重覆盖 |
| CAL-AC-15 | L0 分箱正确 | AC-04 | 三类样本：正常 / 临界 / 退板 |
| CAL-AC-16 | 极性拦截 | AC-09 | 总纲明确不许用 `polarity=-1` 掩盖 |
| CAL-AC-17 | THD 拦截（S7）+ 自噪声仅记录 `WARN` | AC-04 / AC-13 | O-8 裁定：自噪声**不判死**，与总纲 S6 一致 |
| CAL-AC-18 | L1 重复性 | AC-07 | 残差一致性 |
| CAL-AC-19 | L0↔L1 一致（≤0.30 dB）| AC-05 | 可复算 |
| CAL-AC-20 | L2 退板（0.4 采样 >0.25）| AC-04 | 总纲例：S4 EQ 8 dB >6 ⇒ `reject` |
| CAL-AC-21 | L0 `reject` 阻断 L1/L2 | AC-06 | 硬隔离 `E_SCREEN` |
| CAL-AC-22 | TV-01…16 全组一致 | AC-04 | 三类样本判定 |
| CAL-AC-23 | `--emit 1\|2` 等值 | **[无对应]** | 本文过渡方案（兼容 `calib/1.x`）；总纲只认 `calib/2.0`，随 [CR-07]–[CR-10] 收敛后废止 |
| CAL-AC-24 | 门限边界（`≤` 语义）| AC-04 | 临界类 `W_MARGIN` |
| CAL-AC-25 | 策略越界拒绝（不 clamp）| AC-16 | 参数化：改门限只改 `calib_thresholds.yaml` |
| CAL-AC-26 | 覆盖链生效顺序 | AC-16 | 同上 |
| CAL-AC-27 | 措辞审计 | AC-15 + §4.8.7 | 报告完整性 + 不得含糊写校准完成 |
| **CAL-AC-28** | **L2 波束改善（WNG Δ ≥1.0 dB）** | **AC-14** | 新增执行用例，设计见 §4.4 |

**总纲 AC 中本文暂无执行用例的 5 条**（由总纲指定执行方，本文不重复；不得因本文未写而视为免检）：

| 总纲 AC | 内容 | 本文状态 |
| --- | --- | --- |
| AC-02 / AC-03 | `quick` / `full` 六步跑通 | 本文 2.6 有流程、无端到端用例 → 待补 |
| AC-10 | 公共延迟 ±1 采样（L1）| 本文 L1 只算增益/相位/自噪声 → 待补 |
| AC-12 | 通道映射验证（DOA ±3°，映射错必现镜像/反相）| 本文 `CAL-AC-11` 只测加载拒绝 → 写入正确性待补 |
| AC-13 | 自噪声记录（不判门限）| 本文 `CAL-AC-17` 方向相反（拦截）→ 需改为仅记录 |
| AC-18 | 陌生用户 30 分钟完成 `quick` | 依赖两份交付文档 → 待补 |

### 4.4 `CAL-AC-28`（总纲 `AC-14`）：L2 波束改善执行设计

**为什么必须有这条**：L2 此前只验映射（`CAL-AC-11`）与阵元间延迟残差（`CAL-AC-04`），二者都是**中间量**。中间量正常不代表结果正确——增益参考取错、延迟符号反、EQ 与延迟耦合错，都可能"残差达标但波束散"。WNG 是校准对空间处理的**直接结果量**，总纲 `AC-14` 因此把它列为 L2 的验收项。

#### 4.4.1 数据集与注入条件

| 项 | 取值 | 理由 |
| --- | --- | --- |
| profile | ⟨P01⟩：4 ch / 16 kHz / UCA `r=32 mm` / `L=64 mm` / `f_dir` 2.68 kHz / `f_usable_hi` 3.41 kHz | 与真机可比的最小闭环 |
| 房间 | 2.8 × 2.1 × 2.4 m，**RT60 = 0.30 s ±0.05**（pyroomacoustics 生成 RIR，`seed` 固定）| 半实物混响，不引入干信号理想化 |
| 声源 | 4 方位（0/90/180/270°）× 1.0 m，仰角 0° | 与 L2 `full` 的测点一致 |
| 语音 | 4 条 10 s 干净语音（男女各 2），16 kHz | 只用于 STOI 旁证，WNG 本身与内容无关 |
| 噪声 | **4 通道空间不相关白噪**（WNG 的定义场）+ 可选 −5 dB 固定方向干扰（查零点）| 白噪场是 WNG 的成立前提 |
| SNR | 20 dB（相对麦克风信号）| 与 V 组一致 |
| 注入失配（`none`/`full` 同注入）| `gain_db = [+1.0, −0.8, +0.6, −1.2]`（极差 2.2 dB）；`delay_samples = [0, +0.18, −0.12, +0.09]`（`\|max\|` 0.18）| **刻意落在 2.9.1 门限内**（3.0 dB / 0.25 采样）：超限会退板，就测不出"能修多少" |
| 文件 | `inject/wng-p01.json`；数据集 `dataset/p01-wng/`（`manifest.json` 记逐文件 sha256）| 可复现 |

#### 4.4.2 波束器配置（隔离变量，只测校准）

| 项 | 设置 | 理由 |
| --- | --- | --- |
| 波束器 | **DS（延时求和）** + `sqrt_hann` 窗 | WNG 的参照基准就是 DS；用 MVDR 会把自适应增益混入 |
| 帧 | 512 / hop 160 | 与 profile 一致 |
| DOA | **oracle**（真实方位）| 隔离 DOA 误差，只让校准成为变量 |
| 后滤波 | **关闭** | 只测波束，不测后处理 |
| 频带 | `[max(f_dir, 200 Hz), f_usable_hi]` = **2.68–3.41 kHz** | 低于 `f_dir` 无空间选择性，WNG 无意义 |
| 参考实现 | 可选 MVDR（`σ² = 1e-3·tr(R)/M`）作旁证 | 不进判据 |

#### 4.4.3 WNG 计算口径（写死，否则不可复现）

- **定义**：`WNG(f) = |w(f)^H · d(f, θ)|² / (w(f)^H · w(f))`；`d` 由 `MAD.geometry` + 声速 343 m/s 计算的**远场**导向矢量，`w` 为当前 `calib` 生效后的权重（`none` 臂即 flat）。
- **噪声假设**：`R_n = I`（空间不相关、等功率）。**不得用实测 `R_n` 代替**——那是 SINR 改善，不是白噪增益。
- **频带内聚合**：2.68–3.41 kHz 内取 **16 个等对数间隔频点**（约 1/12 oct），**线性域等权平均后再取 dB**：`WNG_dB = 10·log10( mean_f WNG(f) )`。不用语音加权（避免内容依赖）。
- **三个量**：`wng_before_db`（`none` 臂）、`wng_after_db`（`full` 臂校准后）、`wng_ideal_db`（无注入 + 理想几何 + 同波束器）。
- **判据量**：`ΔWNG = after − before`；`loss = ideal − after`。

#### 4.4.4 判据与失败判据

| 项 | 通过判据 | 失败判据 |
| --- | --- | --- |
| 改善（总纲 `AC-14`）| `ΔWNG ≥ 1.0 dB` | `< 1.0 dB` |
| 相对理想损失 | `loss ≤ 0.5 dB` | `> 0.5 dB` |
| 方向正确性 | `ΔWNG > 0`（不得越校越差）| `≤ 0`（说明增益参考或延迟符号错）|
| 方位一致性 | 4 方位各自 `ΔWNG ≥ 0.5 dB`，均值 ≥1.0 dB | 任一方位为负 |
| 统计稳健 | `ΔWNG` 的 bootstrap 95% CI 下界 > 0（1000 次重采样，按帧块）| CI 跨 0 |
| 不退化旁证 | STOI（20 dB）Δ ≥ −0.005 | Δ < −0.01 |

> `ΔWNG` 与 `loss` 必须**同时**满足：只满足前者可能是"校准把失配修成了另一种失配"（例如过度 EQ 拉平），`loss` 卡住这种"以牺牲理想性能换一致性"的做法（与 2.9.1 的 WNG 门限同源）。

#### 4.4.5 `VD-1` 上的可复现要求

| 项 | 要求 |
| --- | --- |
| 重跑一致 | 同 `inject` + 同 RIR `seed` + 同策略文件 → `wng_*` 三次运行差 ≤ **0.10 dB** |
| 零失配自证 | TV-01（无注入）时 `\|ΔWNG\| ≤ 0.10 dB`（无失配可修，改善应为零）|
| 报告字段 | `wng_before_db` / `wng_after_db` / `wng_ideal_db` / `delta_db` / `loss_db` / `band_hz` / `aggregation` / `doa_mode=oracle` / `postfilter=off` / `inject_ref` / `dataset_sha256` |
| 标注 | 报告 `device_class=simulated`；**结论不得外推为真机 WNG**（见 4.2）|
| 与二级的关系 | 真机 WNG 对比随 `H-BL1`；本期只判"校准对 WNG 的改善方向与量级" |
| 门禁 | 该用例属总纲 `AC-14`，**已含在一级 `AC-01…AC-18` 内**，不新增门禁项 |

## 5. 对 `CT-6` / `MAD` 的变更请求（受理前不生效）

| 编号 | 请求 | 理由 | 不采纳时的降级方案 | 影响面 |
| --- | --- | --- | --- | --- |
| **CR-01** | `calib.applied_mode`：enum `none`/`quick`/`full`（可选）| 消费方需区分"恒等 calib"与"真校准 calib"，否则 `none` 臂可能被误当出厂配置 | 用 `calib_id` 命名约定（`-none-`/`-full-`）+ 报告标注 | `calib` 可选字段，向后兼容 |
| **CR-02** | `calib.self_noise_measured_dbov[]`（可选，逐通道）| 校准实测值需留痕并与 `MAD #31` 比对；当前只能进报告 | 只写报告 `self_noise.*`，不入 `calib` | `calib` 可选字段 |
| **CR-03** | `calib.report_ref`（可选，string）| 从 `calib` 反查校准报告与 artifacts，便于审计 | 报告侧记录 `calib_id`，反查靠文件名 | `calib` 可选字段 |
| **CR-04** | `MAD.meta.device_class`：enum `hardware`/`simulated`（可选）| 运行时可拒绝"用模拟结果做产线放行"| 报告必填 + profile 注册表映射 + `vd1-` 前缀 | `MAD` 可选字段 |
| **CR-05** | `calib.mapping_method`：enum `pulse`/`assumed`（可选）| `mapping_verified=true` 目前不区分"实测"与"推断"，`VD-1` 只能 assumed | 报告 `checks[]` 记录方法 | `calib` 可选字段 |
| **CR-06** | `calib.asd_ref` → `calib.mad_ref`（命名收敛）| D-01 后生效 schema 已是 `MAD`，旧名残留会造成第二次漂移 | 保留 `asd_ref` 作为历史名，读取端兼容 | 字段改名，需 CT-6 一次性处理 |

| **CR-07** | 新增 `calib.device` 段（object；`schema_version="2.0"` 时必填）| L0/L1 结论随器件走、与装配无关，必须能独立更新与复用 | 降级：v1 扁平 + `device_*` 前缀字段；筛选结论只进报告 | **结构变更**（不向后兼容）|
| **CR-08** | 新增 `calib.array` 段，承载 v1 的 `channels[]`/`mapping`/`geometry`/`directivity` | 成阵级事实随装配走；换板/重装只重做 L2 | 降级：v1 扁平 + `array_*` 前缀 | **结构变更** |
| **CR-09** | 新增顶层 `calib.schema_version`（`"2.0"`），读取端按版本分派 | 双格式共存必须有可判别的版本号，否则只能靠命名约定 | 降级：`calib_id` 命名约定（`-v2-`），脆弱但可过渡 | 顶层字段新增 |
| **CR-10** | `calib.array.fit{max_abs_gain_db, max_abs_delay_samples, max_abs_eq_db, rejection_threshold_hit}`（退板留痕）| 审计需证明"该板是否曾触发 2.9.1 门限"，只写报告不足以随 `calib` 流转 | 降级：只写报告，`calib` 不承载 | `calib` 可选子对象 |

> **十条的关系**：CR-01…06 为**可选字段/命名收敛**，不改变 `AudioFrame`/`DoaResult`，不改变现有校验规则编号，任何一条被拒都不阻塞落地（各有降级方案）。**CR-07…10 不同**：它们改变 `calib` 的**结构**（分段），属于不向后兼容的变更，需总纲优先裁定；**受理前生效结构仍是 v1**，工具以 `--emit 1|2` 双格式输出，`1|` 为真值、`2` 为前瞻。

---

## 6. 风险与开放问题

| # | 风险 / 问题 | 影响 | 建议 |
| --- | --- | --- | --- |
| 1 | `none` 臂被误用为出厂配置 | 出厂设备无校准，性能不达标却"验证通过" | CR-01 + 报告红标 + `none` 禁止进产线（工具在 `--factory` 模式拒绝 `none`）|
| 2 | `VD-1` 结果被引用为产品指标 | 对外承诺失真 | CAL-AC-07/CAL-AC-12 门禁 + 报告红标 |
| 3 | `quick` 只测 2 方位，无法覆盖 90°/270° 的映射错误 | 映射错误漏检 | `quick` 报告强制标 `mapping_coverage=50%`；**已定稿**：`quick` 仅抽检、出厂必须 `full`，**当前无产线节拍约束，G3 引入产线输入前不重开门禁** |
| 4 | 自噪声需静音环境，产线难满足 | 自噪声项常缺失 | `unreliable` 标注 + 允许跳过但不得填猜测值 |
| 5 | `eq_bands` 到 7.2 kHz，但空间验证只到 3.41 kHz | 易把"高频 EQ 好"误当"空间性能好" | 报告分列"EQ 带宽"与"空间验证带宽" |
| 6 | 阈值（2.9）数值未经真机确认 | 冻结值可能过严/过松 | **已定稿**：先以 `WARN` 跑两轮不阻断签发，P01 实采后冻结为 `ENFORCE`；WARN 期不得出厂（见 2.9）|
| 7 | 拆装后 `calib` 失效判定依赖"结构指纹" | 指纹定义未定 | v2.0 用 `array.assembly_id`（外壳批次 + 装配日期 + 工位）承接；字段未受理前用命名约定 |
| 8 | L0 分箱依赖测量不确定度（≈0.3 dB）| 同一器件两次筛选落不同箱 | 箱宽取 1 dB ≈ 3× 不确定度；同批用**中位数**作参考；L0 环境要求与 L1 同级 |
| 9 | L1 耦合腔腔体不一致（多工位/多腔体）| 器件间增益不可比，分箱失效 | 固定腔体型号并记录 `coupler_id`；每班用同一校准器锚定；`method` 必填 |
| 10 | `calib` 分段未受理（[CR-07]–[CR-10] 待裁）| 工具内部模型与生效 schema 不一致 | 双格式输出 `--emit 1\|2` + CAL-AC-23 等值映射测试；受理前以 v1 为准 |
| 11 | L2 拒绝门限过严导致产线退板率偏高 | 误退好板 | 门限先随 `enforcement=WARN` 观测（2.9），P01 实采后与产线共同冻结 |

---

## 7. 与主文档的关系

| 主文档（v0.7）章节 | 本文关系 |
| --- | --- |
| §3.4 标定流程（通用模板 + `R1` 实例）| 本文是其**工程化落地**：测点/频带/判据一致，新增"场景化 + 报告 + 原子写 + 验收阈值" |
| §5.4 `calib.json v1` | 本文**只消费**，不修改；新增需求转 [CR-01/02/03/05/06]，**分段结构（`device`/`array`）转 [CR-07]–[CR-10]**。受理前主文档 v0.7 不需改动，但 CT-6 修订时需按 2.8 的目标结构同步 |
| §5.2 / §5.3 契约 | 完全沿用；`VD-1` 走同一校验器，不新增字段（`device_class` 走报告 + [CR-04]）|
| §6.2 验证矩阵（V01–V12d）| 本文的 AC 用例是**校准/模拟设备**专用补充，不改动 V 组编号（V 号碰撞问题见 M-03，待总纲统一）|
| §6.6.2 端侧预算 | 不受影响（校准工具在主机侧运行，不进入端侧）|
| 第 7 章待办 | A21 阈值冻结（**已定方向**：WARN 两轮 → P01 实采后冻结为 `ENFORCE`，执行项）、A22 `VD-1` 纳入 CI、A23 自噪声实测方法（是否进 `calib`，走 CR-02）|

---

## 8. 版本记录

| 版本 | 变更 | 依据 |
| --- | --- | --- |
| **v2.3（定稿）** | ① **O-8 闭合**：L0 自噪声改为**只记录 + `WARN`**，`reject` 门限留硬件阶段（总纲 S6/AC-13）；同步改 2.13.1 判定档、参数表（`selfnoise_warn_db` 改名 + `selfnoise_reject_db` 标"本期不生效"）、TV-07（退板→WARN）、`CAL-AC-17` 判据与 4.3 映射；② **补 `CAL-AC-28`**（总纲 `AC-14`）：§4.4 给数据集与注入、DS/oracle DOA/后滤波关闭的隔离配置、`R_n=I` 的 WNG 口径（2.68–3.41 kHz、16 点、线性域等权）、`ΔWNG ≥1.0 dB` 与 `loss ≤0.5 dB` 双判据、VD-1 三次重跑 ≤0.10 dB；③ 反向缺口由 6 条降为 5 条（AC-02/03/10/12/13/18 由总纲指定执行方，不再要求本文重复）| 系统架构师 2026-12-18 两条裁定：O-8 按总纲；AC-14 在 L2 范围内须补用例 |
| **v2.2（定稿）** | ① **`AC-xx` 全部改名 `CAL-AC-01…CAL-AC-27`**（与总纲 §4.8.5 同前缀不同义，必须隔离），新增 §4.3 映射表（27 行，含 4 条 `[无对应]` 与 1 条部分覆盖）与『总纲 AC 中暂无执行用例的 6 条』清单；② 一级判定改为 **总纲 `AC-01…AC-18` 在 `VD-1` 全过**，取消并集；二级 = 总纲 `AC-19`；③ CRT 不再作为既定术语，正文统一『需求基线』，定义缺位处标 `[待总纲定义]`；④ 门禁与 §0 口径同步改写 | 系统架构师 2026-12-18 两条回复：CRT 定义前不作术语、AC 编号不得取并集、以总纲 §4.8 为权威 |
| **v2.1** | ① 验收两级化：一级「工具就绪（模拟验收通过）」= CAL-AC-01…13 + CAL-AC-15…27 在 `VD-1` 全过，二级「校准能力验收」= 真机 CAL-AC-14 + `H-BL1`/`H-BL3`，随硬件排期；② 新增 2.16 参数表（31 项，含单位/默认/允许范围/依据等级/配置位置/优先级）+ 策略文件结构 + CRT 关系（需求基线定范围、策略定取值、冲突时基线优先）；③ 新增 3.9 三类样本覆盖矩阵（正常/临界/该退板，TV-01…TV-16）；④ 新增 4.0 两级口径与 4.2 措辞对照表，CAL-AC-25…27（策略越界、覆盖链、措辞审计）| 用户 2026-12-18 验收口径；**CAL-AC 改名以总纲 §4.8 为权威** |
| **v2.0** | 三层体系落地：① 新增 **L0 器件筛选**（2.13：1 kHz 灵敏度/极性/THD/自噪声、1 dB 分箱 A/B/C/reject、DMA 配对 0.3 dB·2°，每条给依据与依据等级）；② 新增 **L1 单通道电学校准**（2.14：耦合腔/活塞发声器、精度 ±0.15 dB/±0.5°、重复性 ≤0.10 dB/0.3°、不确定度链）；③ **L2 = full** 补 4 条拒绝门限（2.9.1：3.0 dB / 0.25 采样 / 6 dB / WNG 3 dB，超限退板、禁止用校准掩盖缺陷）；④ `calib` 分 `device`/`array` 两段 + `CVA-01…08` 校验（2.8），按治理列为 [CR-07]–[CR-10] 变更请求（含降级方案）；⑤ `VD-1` 合成失配注入 TV-01…TV-12 验证筛选/分箱/拒绝（3.8）；⑥ AC 扩至 CAL-AC-15…CAL-AC-24，门禁改为 CAL-AC-01…13 + CAL-AC-15…24 | 用户 2026-12-18：三层都做；阈值/箱宽/配对须给依据；`calib` 分段按 CR 治理、受理前不生效且有降级 |
| **v1.1** | 范围边界定稿：① 时钟漂移/自噪声/失配由"`VD-1` 的局限"改写为"**不在本期范围，硬件阶段单独排期**"（3.4 矩阵与 3.5 清单改为范围声明 + 移交，非否决）；② 原 CAL-AC-14 移出本阶段、列入 `H-BL1`，本期验收 = CAL-AC-01…CAL-AC-13 全在 `VD-1` 上完成（§4 门禁重写）；③ 新增 3.7 `VD-1`→真机基线对比方法（只换 `device_class`，C1–C10 容差与 `portable` 判定）；④ 保留 `device_class=simulated` 标注与"模拟设备验证通过"记录 | 用户 2026-12-18 明确边界：硬件风险不在本期范围、真机对比列入 backlog；其余判定项保留 |
| **v1.0** | 首版编号即定稿：§2.9 阈值改为"WARN 两轮 → P01 冻结 ENFORCE"，§2.11 增 `enforcement` 标注，§2.2/风险 3 明确"`quick` 仅抽检、出厂必须 `full`、G3 前不重开门禁"，§4 保留 CAL-AC-14 门禁 | 系统架构师 2026-12-18 定稿两条：① 阈值先 WARN 跑两轮、P01 实采后冻结，报告须标 WARN/ENFORCE，WARN 期不得出厂；② 出厂仍必须 `full`，`quick` 只抽检，当前无产线节拍约束，G3 前不重开门禁；CAL-AC-14 未过不得声称验收 |

**历史行注**：v1.0–v2.1 各版本记录中的 `AC-xx` 已按 v2.2 规则统一改写为 `CAL-AC-xx`，仅表示本文当时的用例编号，**与总纲 AC 不同义**。

**编号规则说明**：本文此前为未编号草案（标题无版本号），两条决策定稿后进入"可提交总纲 v2.9"的状态，故**首版编号取 `v1.0` 而非 `v0.1`**——`v0.x` 在本项目约定中代表"仍有待裁定项"，本文自 v1.0 起无此类项。本次范围边界变更按规则升 `1.1`；后续（含阈值冻结、CR 受理后的字段调整）继续递增；若阈值冻结导致验收口径变化，升 `1.1` 并在本表登记。
