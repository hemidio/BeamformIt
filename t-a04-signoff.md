# T-A04 验证矩阵会签意见（音频系统侧）

**会签对象**：`ma-plan/MATRIX/validation-matrix.md`、`thresholds.yaml`（86 键）、`validate_matrix.py`（十项校验）
**指定版本**：分支 `g0/t-a04`，commit `0cb254b`
**审查人**：音频系统架构师｜日期：2026-12-18
**审查方式**：只读；未修改仓库、未 commit、未 push

---

## 1. 结论

**不同意会签（BLOCKED · 证据不可得）。**

这不是对矩阵内容的否决——**是我拿不到被审查物**。用户说明"仓库位置未告知"，我按要求在**已挂载的 10 个仓库**中定位该分支与 commit，全部未命中；共享盘与上传目录也没有这三个文件。**在没有文件的情况下签署任何结论（同意/有条件同意/不同意内容）都是伪造证据**，故终止审查并登记阻断。

阻塞解除后（挂载含 `g0/t-a04@0cb254b` 的仓库），我可在**约 2 小时内**出具正式会签：核对项与判定依据已在第 4 节备好，只差文件。

---

## 2. 取证记录（可复现）

### 2.1 十仓逐仓检索

命令：对 `/workspace/*/` 下每个含 `.git` 的仓执行
`git for-each-ref --format='%(refname:short)'`、`git cat-file -e 0cb254b^{commit}`、`git ls-tree -r --name-only HEAD | grep -c '^ma-plan/'`

| 仓库 | 分支（全部） | `0cb254b` | `ma-plan/` 路径数 |
| --- | --- | --- | --- |
| beamformers-x2x5s6jf | `master`, `trae/agent-8cdf0142…`, `origin/master` | ❌ Not a valid object name | 0 |
| beamforming_2-kvnyo7hb | `master`, `trae/agent-35d3e91f…`, `origin/master` | ❌ | 0 |
| Beamforming-for-speech-enhancement-o6hdtmkk | `master`, `trae/agent-5290dad1…`, `origin/master` | ❌ | 0 |
| beamforming-y3ob390o | `master`, `trae/agent-4591b443…`, `origin/master` | ❌ | 0 |
| BeamformIt-tawrfxdn | `master`, `trae/agent-2cec3c07…`, `origin/master` | ❌ | 0 |
| BF-design-with-DL-xc0csmrs | `master`, `trae/agent-92d2208b…`, `origin/master` | ❌ | 0 |
| Hearur-aky60jh4 | `main`, `trae/agent-70e761ca…`, `origin/main`, `plan-v1.0` | ❌ | 0 |
| pyroomacoustics-e9ogka92 | `master`, `trae/agent-3a07263d…`, `origin/master` | ❌ | 0 |
| Sound_Localization_Algorithms-q3z5mrxx | `master`, `trae/agent-2489e9b7…`, `origin/master` | ❌ | 0 |
| usb_4_mic_array-xzmxofgg | `master`, `trae/agent-70432887…`, `origin/master` | ❌ | 0 |

**结论**：10 仓均为**上游算法库克隆**（`origin` 分别指向 `github.com/hemidio/{beamformers, beamforming_2, Beamforming-for-speech-enhancement, beamforming, BeamformIt, BF-design-with-DL, Hearur, pyroomacoustics, Sound_Localization_Algorithms, usb_4_mic_array}`），**没有一个是项目计划仓**。`g0/t-a04` 与 `0cb254b` 不存在于任何一个仓。

### 2.2 共享盘与上传目录

| 检索 | 结果 |
| --- | --- |
| `find /trae/shared -iname "*matrix*" -o -iname "*thresholds*"` | 0 命中 |
| `find /trae/shared -type d -name "ma-plan"` | 0 命中 |
| `ls /workspace/.uploads` | 空 |
| `grep -rl "T-A04" /trae/shared` | 3 命中，**均为计划文档提及**（见 2.3），无矩阵本体 |

### 2.3 现存可用的旁证（这些我能读到，但不能替代被审查物）

| 文件 | 位置 | 内容 |
| --- | --- | --- |
| `overall-plan.md` | `/trae/shared/agv2_e990c938…/project-plan/overall-plan.md` **L1332** | T-A04 定义：「验证矩阵与门槛文件 `thresholds.yaml`……产物 `MATRIX/validation-matrix.md`；**24 行**；必测/冒烟/非法划分三方签署」 |
| 同上 **L2154** | — | 「T-A04（**22→24 行**）」——说明行数曾变更，24 是现行值 |
| `REG/derived-recheck/P08.md` | `…/agv2_48e73451…/REG/derived-recheck/P08.md` **L262** | 「影响面：……**T-A04 验证矩阵的"必测"划分**；若照 V08 执行，**P08 的全部 L3/L4 门禁失效**」 |

---

## 3. 缺失物清单（解除阻塞所需）

| # | 缺失 | 说明 |
| --- | --- | --- |
| 1 | 项目计划仓（含 `ma-plan/`）| 当前 10 仓均为上游算法库，无 `ma-plan/` 路径；需把计划仓加入本任务环境 |
| 2 | 分支 `g0/t-a04` + commit `0cb254b` | 十仓 `cat-file -e` 全部报 `Not a valid object name` |
| 3 | `ma-plan/MATRIX/validation-matrix.md` | 24 行矩阵本体（含 P15 的 N01–N08 段）|
| 4 | `thresholds.yaml` | 86 个门槛键（需逐键核 `source`）|
| 5 | `validate_matrix.py` | 十项校验实现（需实跑取证）|

---

## 4. 挂载后我将执行的核对清单（判定依据已定，只差证据）

### 4.1 7 必测 / 16 冒烟 / 1 非法 的划分（按我方案 v2.3 的口径）

| 判定维度 | 依据（我方文档）| 判错的表现 |
| --- | --- | --- |
| **必测 = P0** | `audio-system-plan.md` v0.7 §6.2 的 P0 纪律；6.3 五条判据（零代码改动、契约自洽、指标不崩、物理可解释、可复现）| 把 P1 或负向用例列为必测 |
| **冒烟 = 能跑通、不判指标** | §6.3 冒烟定义；P08 类"大 M/低 SNR 仅验证不崩溃" | 把带门限判据的行降为冒烟（会把门禁架空）|
| **非法 = 必须被拒绝加载** | 总纲 `V01–V21` 的硬拒绝规则 + 我方 `CAL-AC` 拒收族 | "非法"行只告警不拒绝（`R09` 旧坑）；或非法行使用恒真条件（D-13 旧坑）|

**已知需警惕的一处**：`P08.md` L262 明确"若照 V08 执行，P08 的全部 L3/L4 门禁失效"——**若矩阵把 P08 划入冒烟，即为错配**，我会按此优先核对。

### 4.2 P15 的 N01–N08 → V 号映射

| 判定维度 | 做法 |
| --- | --- |
| 编号权威 | 总纲 §3.3.3 的 `V01–V21` 为权威；我方 `V01–V12d` 与 `CAL-AC` 为**不同前缀不同义**，矩阵若只写"V08"必须指明所属体系 |
| 逐条核对 | 取 N01–N08 的**语义**（要拦什么），对到 V 规则**实际拦截条件**，而非对编号数字 |
| 漏配判定 | 若某 N 项要求的拒绝在 V 组中无对应规则 ⇒ 记为错配（我方已登记两处同类缺口：`coplanar⇒normal_axis`、`self_noise` 必填性）|
| 反向核验 | 取 V 组每条规则，检查是否至少被 1 个 N 项覆盖（避免"有规则无用例"）|

### 4.3 `thresholds.yaml` 抽查（按需）

| 抽查项 | 判据 |
| --- | --- |
| `source` 完整性 | 86 键逐键检查：是否给出来源（标准条款 / 实测 / 推导 / 假设），`[假设]` 类必须可追溯到我方 A-13/A-14 或总纲 A-xx |
| 单位一致 | dBov 不得与 dBFS 混用；`dB SPL` vs `dBFS` 不得混用；采样延迟用"采样"而非 ms；角度统一 ° |
| 数值一致 | 与我方 v2.3 的一致性表：L0 `bin_width 1.0`、`reject_gain 3.0`、`pair_dg 0.30`、`pair_dphi 2.0`；L1 `gain_unc 0.15`；L2 `max_gain 3.0`、`max_delay 0.25`、`max_eq 6.0`、`wng_drop 3.0`；`f_usable_hi(R1)=3.41 kHz` |
| 越界处理 | 门槛是否有"允许范围"与"越界拒绝"语义（对应我方 `CAL-AC-25`）|

### 4.4 `validate_matrix.py` 十项校验与反向验证

| 做法 | 要求 |
| --- | --- |
| 运行方式 | 只读执行：`python3 validate_matrix.py --matrix MATRIX/validation-matrix.md --thresholds thresholds.yaml`（实际参数以其 `--help` 为准）|
| 十项校验 | 逐项记录：校验名、输入、通过/失败、失败信息原文 |
| **反向验证** | 必须实测：人为构造 1 处违例（复制到 `/tmp` 改，**不动仓库**），确认校验器**报错**；否则"反向验证"只是声明，不是证据 |
| 退出码 | 记录退出码；0 与非 0 均需复现命令 |
| 环境 | 记录 Python 版本与依赖（`pyyaml` 等），避免"在我机器上过"|

---

## 5. 需修正项

**当前无法列出——没有文件就没有"原文到新文"的修正依据。** 但有两项**预登记必查风险**（有据可查，非推测内容）：

| # | 预登记风险 | 依据 |
| --- | --- | --- |
| R1 | 若 **P08 被划为冒烟**，则 L3/L4 门禁失效 | `P08.md` L262 原文 |
| R2 | 若矩阵只写 `V08` 一类编号而**不注明体系**（总纲 `V01–V21` / 我方 `V01–V12d` / `CAL-AC`），必然错配 | 两套 V 编号同前缀不同义（v2.2 已为此把 `AC` 全改名为 `CAL-AC`）|

---

## 6. 可直接粘贴到矩阵 `待签署` 的文本

> **音频系统侧会签：暂缓（未签署）**
> 阻断原因：指定版本不可取证——`g0/t-a04@0cb254b` 未挂载。已检索已挂载 10 仓（`beamformers`、`beamforming`、`Beamforming-for-speech-enhancement`、`beamforming_2`、`BeamformIt`、`BF-design-with-DL`、`Hearur`、`pyroomacoustics`、`Sound_Localization_Algorithms`、`usb_4_mic_array`）：**均无该分支、`0cb254b` 全部报 Not a valid object name、`ma-plan/` 路径 0 命中**；共享盘与上传目录亦无 `validation-matrix.md` / `thresholds.yaml` / `validate_matrix.py`。
> 本次**未对 7 必测 / 16 冒烟 / 1 非法 的划分、P15 的 N01–N08 映射、86 个门槛键、十项校验与反向验证作任何结论**；**本栏不得作为 T-A04 通过依据**。
> 待计划仓挂载后补签（承诺 2 小时内出具；核对项见会签意见 §4）。
> 签署人：音频系统架构师｜2026-12-18

---

## 7. 附：为什么不用"现有旁证"硬凑一个结论

我有总纲 L1332（24 行、三方签署）与 `P08.md` L262（必测划分风险），也知道我方 V 编号体系。但这些**不能推出**：

- 7/16/1 的划分是否正确 —— 需要 24 行**逐行的档位与判据**；
- N01–N08 是否映射正确 —— 需要 N 项**实际文本**；
- 门槛 `source` 是否齐全 —— 需要 86 键**逐条 source 字段**；
- 十项校验是否真能拦 —— 需要**实跑输出**。

凭上述旁证写"有条件同意"，等于用推断替代证据。**这是会签，不是评审意见**——会签要担责，故只能给 BLOCKED。
