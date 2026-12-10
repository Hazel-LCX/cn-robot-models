# SOURCE — booster_t2_revo2hand 来源与 License 核对记录（S0 产物）

> **状态：待审核台确认（协议②送审中，2026-12-10）——S0 license 门未关闭，S1 未启动。**
> 核对：写码工作台 · 2026-12-10 · 取证方式 = GitHub API 活源（booster_assets@pin 全树 494 件 + 变体 URDF/MJCF 原件下载落 recon）+ lxml 解析器权威口径（R34 规程）+ 树内 blob sha 直算跨变体网格重叠（未下载）+ 在库三件对照（T2 主版 / WujiHand）；M14 选型背景见 REVIEW-REQUEST.md（本次送审件）。

## 1. 数据源（单仓多机型，booster_assets 第五件——T2 变体矩阵第三件）

| 项 | BoosterRobotics/booster_assets（加速进化描述资产仓） |
|---|---|
| 仓库 | https://github.com/BoosterRobotics/booster_assets |
| 拉取锚点（2026-12-10 实测） | `main` @ `12a97516f57469078707afb587a5f84c1cb110d1`（与 M4/M7/M8/M11 **同 HEAD 六战零漂移**；树 494 件 truncated=False 今日复测同数） |
| 目标子目录 | `robots/T2/T2_31dof_Revo2Hand/`（**87 件 = urdf 1 + xml 1 + STL 85**；64.1 MB）——变体自包含 |
| 配对（待审） | `T2_31dof_Revo2Hand.urdf`（80,117 B，**lxml 权威：79 link / 78 joint = 53 revolute + 25 fixed，无 floating**）↔ `T2_31dof_Revo2Hand.xml`（53,187 B，**54 body / 54 joint = 1 free + 53 hinge**，**53 actuators 全驱动**，meshdir `meshes/`） |
| 结构语义 | **53R = 基座 31（与主版 T2 逐位同构）+ Revo2 手 22**（每手 11 DoF：拇指 3 + 食/中/无名/小指各 2；手部 44 link、质量合计 **0.7800 kg**）——M8 在档"Revo2 53R"今日逐位复现；**本件 = 变体矩阵第三件**（WujiHand 71R → Revo2Hand 53R） |
| 质量 | URDF 67 mass 段，min **0.0010** / max 9.7137 kg，零质量 0，**总和 42.235 kg**（vs 主版 41.994 / 官方 42 kg\* 主版口径） |
| 网格 | URDF 108 引 → **73 唯一**（35 复用），前缀 `meshes/`（扁平池，无子目录）；MJCF 引用 73 件同集合；池 85 件 → 73 被引用（**12 件未引用，S4 平账身份待实测**） |
| 引用协议 | URDF `meshes/` 前缀（主版/WujiHand 同款）；MJCF meshdir 相对 |
| effort | 0.5 ~ 144.0 N·m（上限 144=主版 waist_roll 同值，纯记录） |

## 2. 预采对账（S3 可用的基准，今日实测）

| 对照 | 结果 |
|---|---|
| vs 主版 T2（在库） | 同名关节 **34/34**，type/axis/origin **零差**；同名 link 33，质量差异 **仅 wrist_roll 左右 2 件**（0.42548 → **0.156254**）；主版独有 link 0；Revo2 独有 44（全手部） |
| vs WujiHand（在库） | **同名网格 37 / 同 blob 37**（躯干+腕座池共享）；腕滚转件**同值 0.156254**——**两个手部变体共享"轻量化腕滚转"设计**（M11 记录 Wuji 0.156 即此件，今日跨变体坐实） |
| 网格池 | 三变体唯一 blob 合计 139；Revo2 独有文件名 48 件（手部网格）；Revo2∩主版 35 同 blob |

## 3. License 核对结论

| 仓库 | License | 版权方 | 原文快照 |
|---|---|---|---|
| BoosterRobotics/booster_assets（整仓单 license，M4 已定性） | **BSD-3-Clause**（M4/R22/R31/R44 四轮先例） | **Copyright (c) 2025, BoosterRobotics**（M4/R22 快照逐字） | **同仓复指第五件**：`LICENSE` blob `d7a14af3…`（1,502 B）与 T1/K1/T2/WujiHand 四件逐字节同物（今日 API 实测）；S1 落同物快照，LICENSES.md 于 S7 加复指行（变体件口径续 R44/R47） |

## 4. 选型对比备案（M14 候选池）

| 候选 | 上游状态 | 关键数 | 本件倾向 |
|---|---|---|---|
| **A. T2 Revo2Hand** | booster 零漂移（head==pin） | 79L/78J=**53R**+25F；42.235 kg；池 85→73 引用 | **推荐**（变体矩阵第三件；证据成本最低：M8 在档+M14 今日复核双档；跨变体对账可证"躯干池共享、手部各异"） |
| B. S10 平台 | 云深处新 head | 20L/19J=12R+4C+3F；18.9874 kg | 合格替补（须与在库 S10_Piper 互链；官方 21kg 为单侧上限） |
| C. M20S | 云深处新 head 已改 | 21L/20J=12R+4C+4F；34.491 kg | 池尾（与在库 M20 同签名同质量） |

## 5. 快照与锚点

- pin：`12a97516f57469078707afb587a5f84c1cb110d1`（S1 时对账，六战零漂移预期）。
- 树快照与变体原件：`workspace/m14_recon/`（Revo2Hand urdf/xml 原件 + 脚本；M11 树 JSON 复用做 blob 直算——侦察件不入库）。
- 关联：主版 `models/booster_t2/`（M8）、变体 `models/booster_t2_wujihand/`（M11，跨变体对账对象）。