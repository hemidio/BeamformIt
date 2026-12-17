# 麦克风校准工具 与 模拟设备 profile VD-1 · 设计（总纲 v2.9 输入）**v1.1**

> 版本：**v1.1** ｜ 范围边界已定稿（硬件风险不在本期范围；真机对比列 backlog）｜ 版本记录见 §8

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
| VD-1 | 本机模拟输出作为被测设备，`device_class=simulated`，走与真机**同一契约**；**本期范围**=契约/链路/拟合算术/校准工具验收。时钟漂移、自噪声、麦克风失配**不在本期范围，由硬件阶段单独排期**（3.5 是移交清单，不是否决项）|
| 阶段验收 | **AC-01…AC-13 在 `VD-1` 上全部通过**即本期校准工具验收通过；原 AC-14（真机 `none` vs `full`）移入硬件阶段 backlog `H-BL1`，不作本期否决项 |
| VD-1 → 真机 | 同 profile / 同配置 / 同数据集 / 同种子，**只换 `device_class`**，按 3.7 的 C1–C10 比对与容差判定，`portable` 标记可沿用性 |
| 新增 schema | 6 条 [CR]，全部为可选字段或命名收敛；不采纳时均可降级为"报告字段/命名约定"，**不阻塞本期** |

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

**对 VD-1 的影响**：VD-1 的 `none` 臂是**恒等直通**，因此它与"不做任何处理"逐样本相同（差 ≤ 1 LSB）。这意味着 **VD-1 上 `none` 与 `full` 的差异只能由"注入的已知失配"产生**；无注入时两臂必须字节级一致（这是一条验收断言，见 AC-05）。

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
  A["place 布置<br/>测点/角度/距离/高度/环境登记"] --> B["doctor 自检<br/>设备/旁路回读/本底"]
  B --> C["measure 测量<br/>逐测点播扫频+粉噪+静音<br/>WAV+sidecar"]
  C --> D["fit 拟合<br/>增益/延迟/频响/自噪声<br/>+ 异常剔除"]
  D --> E{"硬校验<br/>SNR/削波/映射/几何/RT60"}
  E -- 失败 --> X["不出 calib<br/>退出码 3/4"]
  E -- 通过 --> F["write 写 calib<br/>临时文件→fsync→原子改名"]
  F --> G["verify 独立验证<br/>另批录音，重测残余"]
  G --> H{"验收阈值<br/>见 2.9"}
  H -- 不达标 --> Y["保留旧 calib<br/>报告 verdict=FAIL"]
  H -- 达标 --> Z["report 出报告<br/>JSON+Markdown+artifacts sha256"]
```

六阶段职责：`place`（人工作业单）→ `doctor`（写前把关）→ `measure`（只采集，不判）→ `fit`（纯离线、可重跑）→ `write`（原子、失败不留半成品）→ `verify/report`（独立证据 + 可追溯）。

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

### 2.8 写 `calib`：字段映射与写入规则

| `calib` 字段 | 来源 | 规则 |
| --- | --- | --- |
| `contract_version` | 常量 `"1.0"` | 与 `AudioFrame.contract_version` 同源 |
| `calib_id` | 工具生成 | 与 `AudioFrame.calib_id` 必须一致；不一致 → `E_CALIB` |
| `mad_ref` | 输入 `MAD` | 记录 `array_id` + `mad/1.0`；**[CR-06]**：现主文档示例写作 `asd_ref`（历史名），待 CT-6 受理后统一 |
| `device` | `doctor` + profile | 含 `model/fw/vid/pid` 与固件增益变体 |
| `fs` | `MAD.sampling.fs` | 必须相等，否则 `E_FS` |
| `mapping` / `mapping_verified` | 脉冲校验 | `false` ⇒ 只允许离线分析（沿用现有约束）|
| `directivity` | 可选测量 | `measured=false` 时字段为 `null`，不得填猜测值 |
| `geometry` | `MAD.geometry` | 逐字复制（含 `mics`/`axis`），不重新推导 |
| `channels[]` | `fit` 输出 | 通道名用 `mic0..micN-1`；`eq_bands` 空数组表示"仅增益/延迟" |
| `env` | 人工输入 + 传感器 | `temp_c`/`rh_pct` 必填 |
| `valid` | 工具策略 | 默认 12 个月；**拆装/换固件/换声学结构后自动作废**（工具在 `doctor` 里比对 `device.fw` 与结构指纹）|

**写入规则**：同目录临时文件 → `fsync` → `rename` 原子替换；**任何硬校验失败都不产生新文件**，旧文件 mtime 不变（便于审计判断"是否被覆盖"）。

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
| 契约字段完整性（`AudioFrame`）| **覆盖** | 覆盖 | AC-01 · 本期 |
| `seq`/丢帧/时间戳容错 | **覆盖（可注入）** | 覆盖 | AC-09 · 本期 |
| 通道映射正确性与错映射拦截 | **覆盖（可注入）** | 覆盖 | AC-11 · 本期 |
| `calib` 加载/应用/过期/不匹配 | **覆盖** | 覆盖 | AC-10、AC-11 · 本期 |
| 增益/延迟/频响的**算术正确性** | **覆盖（注入已知值）** | 覆盖 | AC-03、AC-04 · 本期 |
| 拟合算法本身（`fit` 的估计精度）| **覆盖（注入后可算真值）** | 覆盖 | AC-06 · 本期 |
| DOA/BF 链路连通与指标口径 | **覆盖** | 覆盖 | AC-01、AC-06 · 本期 |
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
| `VD-1 + none` | 恒等直通 | 与输入逐样本差 ≤ 1 LSB（AC-02）|
| `VD-1 + full`，**无注入** | 拟合结果应为零 | `\|gain_db\| ≤ 0.01`、`\|delay\| ≤ 0.005`；与 `none` 臂输出字节一致（AC-05）|
| `VD-1 + full`，**注入已知失配** | 拟合应回到注入值 | 残余达 2.9 阈值（AC-06）|
| `VD-1 + none`，注入失配 | **不补偿** | 残余 = 注入值 ±10%；用于证明"none 不是隐藏校准"（AC-06b）|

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

## 4. 第一阶段可执行验收用例

| 编号 | 前置 | 步骤 | 通过判据 | 失败判据 |
| --- | --- | --- | --- | --- |
| **AC-01** | `VD-1 + none` | 跑 60 s，逐帧过 `AudioFrame v1` 校验器 | 0 个 `E_*`；字段齐全；`calib_id` 匹配 | 任一 `E_CONTRACT/E_MAD/E_FS/E_CHMAP/E_CALIB` |
| **AC-02** | `VD-1 + none` | 输入与输出逐样本比对 | 最大差 ≤ 1 LSB；RMS 差 ≤ 0.01 dB | 差 > 1 LSB 或 RMS 差 > 0.01 dB |
| **AC-03** | `VD-1 + full`，`calib` 注入 `mic1 gain_db=+3.0` | 测 `mic1` 通道幅度变化 | 3.00 dB ± 0.10 dB | 偏差 > 0.15 dB |
| **AC-04** | 注入 `mic2 delay_samples=+0.4` | 拟合残余 | 残余 ≤ 0.05 采样 | > 0.10 采样 |
| **AC-05** | `VD-1 + full`，无注入 | 与 `none` 臂比对 | `\|gain\| ≤ 0.01 dB`、`\|delay\| ≤ 0.005`；两臂输出哈希相同 | 任一超出，或哈希不同 |
| **AC-06** | `VD-1 + full`，注入 `+3 dB / 0.4 采样 / ±2 dB 倾斜` | 拟合 + 残余评估 | 残余满足 2.9 全部目标列 | 触发任一"硬失败线" |
| **AC-06b** | `VD-1 + none`，同注入 | 残余评估 | 残余 ≈ 注入值（±10%），证明 none 不补偿 | 残余显著小于注入值（说明 none 偷偷校准了）|
| **AC-07** | 任一 `VD-1` 运行 | 查报告 | `device_class=simulated`、`profile_id=vd1-*`、首页红标存在 | 缺失、或写成 `hardware` |
| **AC-08** | 任一校准 | 查报告 | `calib_id`/`mad_ref`/`tool_version`/`artifacts[].sha256` 齐全且与实际文件一致 | 缺失或 hash 不匹配 |
| **AC-09** | 故意把 SNR 降到 10 dB（或制造削波）| 跑 `calibrate` | 退出码 7；**不产生新 `calib`**；旧文件 mtime 不变 | 退出码 0/2，或写出半成品 |
| **AC-10** | 用过期 `calib`（`valid.until` 已过）| 跑实时链路 | 拒绝/降级单通道 + 报 `E_CALIB` | 静默继续 |
| **AC-11** | `calib.mapping` 与 `MAD.channel_map` 不一致 | 加载 | 报 `E_CHMAP`，不进入实时 | 加载成功 |
| **AC-12** | `VD-1` 报告 | 检查结论措辞 | `residual_risks` 含 3.5 移交清单的三项（时钟漂移/自噪声/失配）并各带 H 编号；无"产品可达 X"类断言 | 缺项或出现产品性能断言 |
| **AC-13** | `mical fit` 重跑同一批 WAV | 与已写 `calib` 比对 | `gain` 差 ≤ 0.02 dB、`delay` 差 ≤ 0.005 采样 | 超出（说明拟合不可复现）|

**门禁（v1.1 重写）**：本期校准工具验收 = **AC-01…AC-13 在 `VD-1` 上全部通过**，结论为"**模拟设备验证通过（校准工具与契约链路）**"。原 AC-14（真机 `none` vs `full`）**已移出本阶段**，转入 §4.1 的 `H-BL1`——**不作为本期验收项，也不作为否决项**。唯一的措辞约束：在 `H-BL1` 完成前**不得对外声称"校准工具已通过真机验收"**，只能声称"模拟设备验证通过"，并附 `device_class=simulated`。

**验收记录（必填留痕）**

| 项 | 取值 |
| --- | --- |
| `verification_record.device_class` | **`simulated`**（不得因通过而省略或改写为 `hardware`）|
| `verification_record.scope` | `AC-01..AC-13` |
| `verification_record.tool_version` / `contract_baseline` | 如 `mical 0.1.0` / `audio-plan v0.7` |
| `verification_record.date` | ISO8601 |
| `verification_record.verdict_text` | 固定措辞"**模拟设备验证通过（校准工具与契约链路）**；真机性能待硬件阶段" |

### 4.1 硬件阶段 backlog（本期不执行、不参与验收）

| 编号 | 内容 | 归属 | 前置条件 |
| --- | --- | --- | --- |
| `H-BL1` | 真机 `none` vs `full` 两臂对比（**原 AC-14**），含延迟/算力/功耗实测 | 硬件阶段 H 组 | ≥1 台真机 + 静音环境 + 2.9 阈值转 `ENFORCE` |
| `H-BL2` | 时钟漂移与长录稳定性 | H 组（`H1`）| 真机 ≥100 s 长录 |
| `H-BL3` | 自噪声实测与 `MAD #31` 校核 | H 组（`H2`）| 静音房 |
| `H-BL4` | 多台失配分布与批次一致性 | H 组（`H3`）| ≥3 台同型号 |
| `H-BL5` | 器件前处理旁路真实性、削波/THD | H 组（`H1`）| 固件回读权限 |

---

## 5. 对 `CT-6` / `MAD` 的变更请求（受理前不生效）

| 编号 | 请求 | 理由 | 不采纳时的降级方案 | 影响面 |
| --- | --- | --- | --- | --- |
| **CR-01** | `calib.applied_mode`：enum `none`/`quick`/`full`（可选）| 消费方需区分"恒等 calib"与"真校准 calib"，否则 `none` 臂可能被误当出厂配置 | 用 `calib_id` 命名约定（`-none-`/`-full-`）+ 报告标注 | `calib` 可选字段，向后兼容 |
| **CR-02** | `calib.self_noise_measured_dbov[]`（可选，逐通道）| 校准实测值需留痕并与 `MAD #31` 比对；当前只能进报告 | 只写报告 `self_noise.*`，不入 `calib` | `calib` 可选字段 |
| **CR-03** | `calib.report_ref`（可选，string）| 从 `calib` 反查校准报告与 artifacts，便于审计 | 报告侧记录 `calib_id`，反查靠文件名 | `calib` 可选字段 |
| **CR-04** | `MAD.meta.device_class`：enum `hardware`/`simulated`（可选）| 运行时可拒绝"用模拟结果做产线放行"| 报告必填 + profile 注册表映射 + `vd1-` 前缀 | `MAD` 可选字段 |
| **CR-05** | `calib.mapping_method`：enum `pulse`/`assumed`（可选）| `mapping_verified=true` 目前不区分"实测"与"推断"，`VD-1` 只能 assumed | 报告 `checks[]` 记录方法 | `calib` 可选字段 |
| **CR-06** | `calib.asd_ref` → `calib.mad_ref`（命名收敛）| D-01 后生效 schema 已是 `MAD`，旧名残留会造成第二次漂移 | 保留 `asd_ref` 作为历史名，读取端兼容 | 字段改名，需 CT-6 一次性处理 |

> 六条均为**可选字段或命名收敛**，不改变 `AudioFrame`/`DoaResult`，不改变现有校验规则编号；任何一条被拒都不会阻塞本设计的落地（各有降级方案）。

---

## 6. 风险与开放问题

| # | 风险 / 问题 | 影响 | 建议 |
| --- | --- | --- | --- |
| 1 | `none` 臂被误用为出厂配置 | 出厂设备无校准，性能不达标却"验证通过" | CR-01 + 报告红标 + `none` 禁止进产线（工具在 `--factory` 模式拒绝 `none`）|
| 2 | `VD-1` 结果被引用为产品指标 | 对外承诺失真 | AC-07/AC-12 门禁 + 报告红标 |
| 3 | `quick` 只测 2 方位，无法覆盖 90°/270° 的映射错误 | 映射错误漏检 | `quick` 报告强制标 `mapping_coverage=50%`；**已定稿**：`quick` 仅抽检、出厂必须 `full`，**当前无产线节拍约束，G3 引入产线输入前不重开门禁** |
| 4 | 自噪声需静音环境，产线难满足 | 自噪声项常缺失 | `unreliable` 标注 + 允许跳过但不得填猜测值 |
| 5 | `eq_bands` 到 7.2 kHz，但空间验证只到 3.41 kHz | 易把"高频 EQ 好"误当"空间性能好" | 报告分列"EQ 带宽"与"空间验证带宽" |
| 6 | 阈值（2.9）数值未经真机确认 | 冻结值可能过严/过松 | **已定稿**：先以 `WARN` 跑两轮不阻断签发，P01 实采后冻结为 `ENFORCE`；WARN 期不得出厂（见 2.9）|
| 7 | 拆装后 `calib` 失效判定依赖"结构指纹" | 指纹定义未定 | 先用固件版本 + 序列号 + 人工确认三方判定 |

---

## 7. 与主文档的关系

| 主文档（v0.7）章节 | 本文关系 |
| --- | --- |
| §3.4 标定流程（通用模板 + `R1` 实例）| 本文是其**工程化落地**：测点/频带/判据一致，新增"场景化 + 报告 + 原子写 + 验收阈值" |
| §5.4 `calib.json v1` | 本文**只消费**，不修改；新增需求全部转 [CR-01/02/03/05/06] |
| §5.2 / §5.3 契约 | 完全沿用；`VD-1` 走同一校验器，不新增字段（`device_class` 走报告 + [CR-04]）|
| §6.2 验证矩阵（V01–V12d）| 本文的 AC 用例是**校准/模拟设备**专用补充，不改动 V 组编号（V 号碰撞问题见 M-03，待总纲统一）|
| §6.6.2 端侧预算 | 不受影响（校准工具在主机侧运行，不进入端侧）|
| 第 7 章待办 | A21 阈值冻结（**已定方向**：WARN 两轮 → P01 实采后冻结为 `ENFORCE`，执行项）、A22 `VD-1` 纳入 CI、A23 自噪声实测方法（是否进 `calib`，走 CR-02）|

---

## 8. 版本记录

| 版本 | 变更 | 依据 |
| --- | --- | --- |
| **v1.1** | 范围边界定稿：① 时钟漂移/自噪声/失配由"`VD-1` 的局限"改写为"**不在本期范围，硬件阶段单独排期**"（3.4 矩阵与 3.5 清单改为范围声明 + 移交，非否决）；② 原 AC-14 移出本阶段、列入 `H-BL1`，本期验收 = AC-01…AC-13 全在 `VD-1` 上完成（§4 门禁重写）；③ 新增 3.7 `VD-1`→真机基线对比方法（只换 `device_class`，C1–C10 容差与 `portable` 判定）；④ 保留 `device_class=simulated` 标注与"模拟设备验证通过"记录 | 用户 2026-12-18 明确边界：硬件风险不在本期范围、真机对比列入 backlog；其余判定项保留 |
| **v1.0** | 首版编号即定稿：§2.9 阈值改为"WARN 两轮 → P01 冻结 ENFORCE"，§2.11 增 `enforcement` 标注，§2.2/风险 3 明确"`quick` 仅抽检、出厂必须 `full`、G3 前不重开门禁"，§4 保留 AC-14 门禁 | 系统架构师 2026-12-18 定稿两条：① 阈值先 WARN 跑两轮、P01 实采后冻结，报告须标 WARN/ENFORCE，WARN 期不得出厂；② 出厂仍必须 `full`，`quick` 只抽检，当前无产线节拍约束，G3 前不重开门禁；AC-14 未过不得声称验收 |

**编号规则说明**：本文此前为未编号草案（标题无版本号），两条决策定稿后进入"可提交总纲 v2.9"的状态，故**首版编号取 `v1.0` 而非 `v0.1`**——`v0.x` 在本项目约定中代表"仍有待裁定项"，本文自 v1.0 起无此类项。本次范围边界变更按规则升 `1.1`；后续（含阈值冻结、CR 受理后的字段调整）继续递增；若阈值冻结导致验收口径变化，升 `1.1` 并在本表登记。
