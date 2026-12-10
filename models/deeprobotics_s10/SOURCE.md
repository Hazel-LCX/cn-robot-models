# SOURCE — deeprobotics_s10 来源与 License 核对记录（S0 产物）

> **状态：R58 已批（2026-12-10，五决策点全批：选型 A 批准/license 第八件确认/**独立机型入库+双向互链（须改 S10_Piper "尚未入库"句）**/S3 单侧上限判定附三约束/S1 范围确认）——S0 license 门关闭，S1 启动。**
> 核对：写码工作台 · 2026-12-10 · 取证方式 = GitHub API 活源（新 head `d87167d0` 全树 498 件 + 平台 URDF/MJCF 原件今日取回落 recon）+ lxml 解析器权威口径（R34 规程）+ 与在库 `S10_Piper` 平台段对账（M13 已交付 19/19 关节+20/20 link 零差）+ 官网基准复指（M13 evidence 原件）；M15 选型背景见 REVIEW-REQUEST.md（git 追溯 `c4c38d4`），R58 结论见 REVIEW.md。
> **[R58 S3 三条约束]** ① 判定只有一条：**URDF 总质量 ≤ 21 kg**（单侧上限），**报告与模型页不得写成 ±10% 双侧容差通过**；② 管道若无上限口径支持，须以**通用方式**增加 config 声明项（已有模型默认行为不变，按 N2 申报），**不得靠双侧容差"碰巧通过"**；③ 官方原文"整机重量 21 kg 以内（含电池）"，实测 18.99 kg 低于上限约 2.01 kg，**差值原因只记录不作推断**。

## 1. 数据源（单仓多机型，deep_robotics_model 第八件——S10 平台本体，补 S10_Piper 的平台件）

| 项 | DeepRoboticsLab/deep_robotics_model（云深处模型仓） |
|---|---|
| 仓库 | https://github.com/DeepRoboticsLab/deep_robotics_model |
| 拉取锚点（2026-12-10 实测） | `main` @ `d87167d022441480821c5b952781b51ff7521b4c`（R49 漂移后的新 head；树 498 件 truncated=False） |
| 目标子目录 | `S10/`（**41 件 = urdf 1 + xml 1 + STL 34（urdf/mjcf 各 17）+ usd 5**） |
| 配对（待审） | `S10/urdf/S10.urdf`（23,134 B，**lxml 权威：20 link / 19 joint = 12 revolute + 4 continuous + 3 fixed，无 floating**）↔ `S10/mjcf/S10.xml`（15,555 B，**17 body / 17 joint（default 全 hinge）+ 16 actuators**，meshdir `./meshes/`）——19−3 fixed+1 free=17 自洽，16 actuated=12R+4C 逐位 |
| 结构语义 | **S10 轮足平台本体**（12R 腿 + 4C 四轮 + 3 fixed 传感器座）——**在库 `deeprobotics_s10_piper`（M13）的平台段**：M13 两段对账已实证平台 **19/19 关节零差、20/20 link 质量零差**、平台网格 17 件全在复合体内 |
| 质量 | URDF 17 mass 段，min **0.5880** / max 8.0231 kg，零质量 0，**总和 18.9874 kg**（与 M13 实测平台段逐位同值）；**vs 官网「整机重量 21 kg 以内（含电池）」= 单侧上限口径，18.9874 ≤ 21 合规**（非 ± 容差双侧验收，R51 预记） |
| 网格 | URDF 17 引 → 17 唯一（**无复用**），前缀 `.`（`./meshes/`）；MJCF 同集合 17；池 = urdf/meshes 17 + mjcf/meshes 17（**34 件全被引用，未收 0 预期**） |
| effort | 14.0 ~ 50.0 N·m（纯记录；官网 S10 页无关节扭矩逐值） |

## 2. 官方性验证（A4 同仓链条第八件 + 官网基准复指）

- 同 org 同仓同 README（M2/M5/M6/M9/M10/M12/M13 七件互证沿用）；
- **官网基准复指**：M13 已把 S10 详情页原件落 `models/deeprobotics_s10_piper/evidence/official-s10-spec-page.html`（146,257→146,256 B R29 脱敏）——「整机重量21kg以内（含电池）」「极限速度 >6.8 m/s」等口径**本件不重复取证**；
- **R51 预记执行**：官方 21 kg 是**单侧上限（≤）**，本平台 URDF 18.9874 kg 落在上限内；**不作 ±10% 双侧容差验收**。

## 3. License 核对结论

| 仓库 | License | 版权方 | 原文快照 |
|---|---|---|---|
| DeepRoboticsLab/deep_robotics_model（整仓单 license，M2 已定性） | **BSD-3-Clause**（M2 + R25/R28/R37/R40/R47/R51 多轮同物全验） | **Copyright (c) 2024, DeepRoboticsLab**（快照逐字，N1） | **同仓复指第八件**：新 head 下 `LICENSE.txt` blob `cdc6c065…`（1,502 B）与在库七件逐字节同物——零新定性；S1 落同物快照，LICENSES.md 于 S7 加复指行 |

## 4. 选型对比备案（M15 候选池）

| 候选 | 上游状态 | 关键数 | 本件倾向 |
|---|---|---|---|
| **A. S10 平台** | 新 head 下 `S10/` 零变动（urdf blob `b8fea15e` 与 M11 侦察同） | 20L/19J=12R+4C+3F；18.9874 kg；池 34→17 引 | **推荐**（补齐 M13 复合体的平台件，R51 条款"平台日后入库须互链"正面执行；官方基准单侧上限在档） |
| B. T2 JZgripper / YSgripper | booster 零漂移 | 各 43R（M8 在档） | 合格替补（变体矩阵第四/五件；M14 刚做完变体，多样性次之） |
| C. M20S | 云深处已改 | 21L/20J=12R+4C+4F；34.491 kg | 池尾（与 M20 同签名同质量） |

## 5. 快照与锚点

- pin（拟）：`d87167d022441480821c5b952781b51ff7521b4c`（R49 裁定 4 云深处线新 head）。
- 原件与树：`workspace/m13_recon/s10_platform.urdf/.xml`（今日取回）、`dr_tree_newhead.json`（498 件）——侦察件不入库。
- 关联：`models/deeprobotics_s10_piper/`（M13，复合体；本件为其平台段，须双向互链）；官网原件 `.../s10_piper/evidence/official-s10-spec-page.html`（复指）。