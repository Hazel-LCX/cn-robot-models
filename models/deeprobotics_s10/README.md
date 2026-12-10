# deeprobotics_s10 — 云深处 山猫 S10 平台本体（M15 · 平台件 · 官方单侧上限基准首例）

![S10 平台预览截图](images/preview-deeprobotics_s10-v1.png)

> **谱系与定位（R58 裁定 3）**：本模型 = **S10 轮足平台本体**（12R 腿 + 4C 四轮 + 3 fixed 传感器座），
> 在库 [deeprobotics_s10_piper](../deeprobotics_s10_piper/README.md)（M13 复合体）的**平台原件**——
> 两件构成**本库首对"平台 ↔ 复合体"**（M13 先入复合体、本件补平台，R51 裁定 3(a)/4 待办闭合；双向互链）。
> 按**独立机型**入库（不套变体三条件）。
> **官方基准 = 单侧上限口径（本库首例）**：官网「整机重量 21 kg 以内（含电池）」——**唯一判据 URDF 总质量 ≤ 21 kg**，
> 本件 **18.9874 kg ≤ 21（低 2.01 kg）**；**不是 ±10% 双侧容差通过**（详见披露 1）。
> **包围盒 y [0.000, 0.524]**（轮足零位、轮触地）。

## Provenance（来源与授权）

| 项 | 值 |
|---|---|
| 单仓双源 | DeepRoboticsLab/deep_robotics_model @ `d87167d022441480821c5b952781b51ff7521b4c`（**R49 漂移后新 head**，`S10/` 子目录零变动——urdf blob `b8fea15e` 与 M11 侦察同） |
| License | **BSD-3-Clause**（整仓单 license 同仓复指**第八件**：`LICENSE.txt` blob `cdc6c065…`，1,502 B，与在库七件逐字节同物，零新定性——R58 裁定 2）。原文快照随文件入库：`LICENSE-upstream-deep_robotics_model.txt`（sha256 `6bc5967b…` 同物）；版权行 `Copyright (c) 2024, DeepRoboticsLab` |
| 官方性验证 | **A4 同仓链条第八件继承** + **官网原件复指**：详情页 `evidence` 已由 M13 落于 `../deeprobotics_s10_piper/evidence/official-s10-spec-page.html`（146,256 B，R29 脱敏），本件不重复取证 |
| 入库对账 | **36 物理文件 / 35.2 MB 三锚全过**；**41 目录件 = 入库 36 + 排除 5（usd）**、**未覆盖 0**；两侧 17 网格同哈希分目录落位——[S4-package.md](reports/S4-package.md) |
| 配对 | `S10.urdf`（**20 link / 19 joint = 12R + 4C + 3F，无 floating**）↔ `S10.xml`（**18 body（含 world；不含为 17）/ 17 joint（default 全 hinge）+ 1 free，16 actuators 全驱动，nq=23**） |
| 引用协议 | URDF `./meshes/` 前缀（17 引→17 唯一，无复用，scale 0）；MJCF meshdir `./meshes/`；两种格式网格各 17 件、同名同 blob |

## 使用

**MuJoCo 查看**

```bash
python -m mujoco.viewer --mjcf=models/deeprobotics_s10/mjcf/S10.xml
```

**Python 加载**

```python
import mujoco
model = mujoco.MjModel.from_xml_path("models/deeprobotics_s10/mjcf/S10.xml")
data = mujoco.MjData(model)
mujoco.mj_step(model, data)
```

**在线预览**：仓库根目录跑 `python -m http.server 8130`，打开
`http://127.0.0.1:8130/pipeline/s5_preview/index.html?model=deeprobotics_s10`——**16 关节滑条**可交互
（12R+4C）；STL 17 件统一中性着色；断网可用（25 资源全本机外网 0）。

## 质检结论

| 项 | 结果 |
|---|---|
| 格式校验（S2） | **10 PASS / 0 WARN / 0 FAIL 全绿**：URDF 20 link/19 joint（根=base_link，无重名）、17 引→17 唯一 100% 解析；MJCF nbody=18/njnt=17/nq=23/**nu=16**（16 actuators 与 16 活动关节一一对应） |
| 物理体检（S3） | **11 PASS / 2 WARN / 0 FAIL / 1 SKIP**；两侧总量 **18.9874 kg 同值**，**≤ 官方上限 21 kg（单侧口径，低 2.01 kg）**；**与在库 S10_Piper 平台段对账：19/19 关节（类型/原点/轴向/限位）全同、20/20 link 质量与质心全同、17 件平台网格逐个同 blob**（R58 独立复现）；collision 全基元（cylinder 18/box 9，mesh 0） |
| 基准（S6） | **44,877 steps/s（22.3 µs/step）——落盘轮（展幅 18.8%，<20% 验收线），十六点序列第 9**；**六轮明细见披露 3**（含渲染循环对照 +2.8%）；加载 86.2 ms |
| 报告 | [reports/](reports/)——S1-fetch / S2-validation / S3-physics / S4-package / S6-benchmark |

## ⚠️ 已知分歧披露（质检的一部分，E1）

**本模型未做任何参数修改（零修复纯体检）**。以下如实披露：

### 1 · 官方基准采用单侧上限口径（本库首例，R58 裁定 4(i) 三约束执行）

- 官网原文「**整机重量21kg以内（含电池）**」是**上限口径（≤）**，不是标称值——**唯一判据：URDF 总质量 ≤ 21 kg**；
  本件 **18.9874 kg ≤ 21 kg，低 2.01 kg**；
- **本页与报告不作"±10% 双侧容差通过"表述**（R58 约束①）；管道以 config 声明（`official.mass_bound="upper"`）实现，
  **已有模型的默认双侧行为零变化**（R58 约束②，N2 备案在案）；
- **差值 2.01 kg 的原因只记录、不作推断**（R58 约束③）——官网未给出该机型的部件级重量分解。

### 2 · 与在库 S10_Piper 的平台段对账（平台 ↔ 复合体对子）

- **平台段全同**：19/19 关节（type/origin/axis/**limit**）零差异、20/20 link 质量与质心零差异、17 件平台网格逐个同 blob；
- **复合体只多不少**：S10_Piper 在本件基础上增加 Piper 臂段（joint1–8 + 手部 44 link、0.78 kg）与 `meshes/piper/` 子目录；
- 该结论与 M13 两段对账（R51 条件①）**互为独立复现**（M13 用本件上游原件对复合体，本件用入库件对复合体入库件）。

### 3 · S6 六轮明细：渲染循环对照 +2.8%，展幅来自连续口径下接触点累积（R59 实测定案）

| 条件 | 轮次 | steps/s | µs/step | 展幅 |
|---|---|---|---|---|
| 浏览器预览页开启（three.js 渲染循环） | 1 | 43,443 | 23.0 | **20.2%（超线）** |
| 同上 | 2 | 43,772 | 22.8 | 18.1% |
| 同上 | 3 | 43,573 | 22.9 | **20.3%（超线）** |
| **渲染循环停掉（对照）** | 4 | 44,686 | 22.4 | 19.5% |
| 同上 | 5 | 44,795 | 22.3 | 16.7% |
| 同上 | 6 | 44,866 | 22.3 | **20.3%（超线）** |

- **报告落盘轮（R59 更正①复跑）**：**44,877 steps/s、加载 86.2 ms、展幅 18.8%（<20% 验收线）**——页面基准数字随报告；
- **六轮明细保留**（上表）：干净轮（4–6）中位 44,795，与落盘轮同带（差约 0.2%）；**十六点序列第 9 位不受影响**；
- **负载源已识别**：渲染循环占用使速度约 **−2.8%**（43.6k → 44.8k，K1 先例同款；R59 审核台开关对照为 4–5%，同向同量级）；
- **展幅原因已查明（R59 审核台对照实验）**：每轮**第 5 段最慢**——连续轨迹上接触点由 **4 个累积到 14 个**，步速由约 **4.8 万降到约 3.9 万**；改为**每段前重置**则每段恒 **10 个接触点**、步速稳定在 **46,500~48,400**。
  **结论：展幅来自连续口径下接触点的累积，与渲染循环无关（渲染只影响速度 4–5%）**，与 R42 在 X30 上查明的机理同类；
- 口径核对先行：连续口径与十五个在库模型同法（R42 定案），非混合口径；**跨模型数字可比性仍不成立（M2 定案）**。

### 4 · S3 WARN 细节（3 传感器座无惯量 / 碰撞全基元）

- **无惯量 3 link** = `imu_link`/`front_lidar_link`/`back_lidar_link`（fixed 传感器座，家族先例同款，标记不自动补）；
- **collision 全基元**：17/20 link 有 collision（cylinder 18/box 9，**mesh 0**）；collision-mesh 可加载检查不适用（SKIP）；
- 逐 body 质量与 COM 对账**全同**（S3 报告原文：`cross:mass-per-body` 完全一致 17 个、约定差异 [];`cross:com-per-body` 对账 17 个、最大逐分量差 **0.00e+00**）——两侧格式在本件完全同构。

### 5 · 平台 ↔ 复合体的引用关系（拷贝提示）

- 本件为**纯平台件**（无臂），S10_Piper 为**复合体**（含 `meshes/piper/` 子目录与臂段）——**平台 17 件网格两件逐个相同；复合体另含 `meshes/piper/` 下的臂网格**；
- 若需臂形态请用 [deeprobotics_s10_piper](../deeprobotics_s10_piper/README.md)（其平台段与本件逐位同物，见披露 2）。

## 口径与来源注记

- 官网 S10 参数原件**复指**：`../deeprobotics_s10_piper/evidence/official-s10-spec-page.html`（146,256 B，R29 脱敏；本件不重复取证）。
- 上游漂移监控：pin `d87167d0`（R49 新 head；S1 对账零漂移）。
- **本 leg 管道改动（N2）**：`s3_physics.py` 新增**单侧上限口径**分支（config `official.mass_bound="upper"`）——
  未声明该键的模型完全走原分支，**已闭环模型报告与行为零变化**（R58 约束②）。
- 侦察件不入库：`workspace/m13_recon/s10_platform.urdf/.xml`、`dr_tree_newhead.json`。
- 池：T2 JZgripper/YSgripper（各 43R，booster 零漂移）、M20S（池尾）——留池，每件动前协议②。