# SOURCE — deeprobotics_dr02_std 来源与 License 核对记录（S0 产物）

> **状态：R47 已批（2026-10-25，四决策点全批+变体三条件跨厂商沿用获裁+附加条款"网格同名不同物披露段"）——S0 license 门关闭，S1 启动。**
> 核对：写码工作台 · 2026-10-25 · 取证方式 = GitHub API 活源（M11 recon 两仓树 + Standard 两侧原件 base64 落 recon）+ lxml 解析器权威口径（R34 规程）；M12 选型背景与候选对比见 REVIEW-REQUEST.md（git 历史回溯 77b5b61），R47 结论见 REVIEW.md。R47 审核台独立实测增补：recon 原件 hash-object 与树内正本逐位同物（`bae97ce7`/`e7b41433`）；**URDF 质量总和 67.5753 kg vs 官网约 68 kg（S3 预锚）**；**网格同名不同物预警**（std 22 mesh ⊂ pro 34 名但 blob 全异，S1 禁复用 pro 网格）；**双格式网格同物交叉锚 `b644d524`**；MJCF nu=21 全驱动。

## 1. 数据源（单仓多机型，deep_robotics_model 第六件——DR02 双变体成对第二件）

| 项 | DeepRoboticsLab/deep_robotics_model（云深处模型仓） |
|---|---|
| 仓库 | https://github.com/DeepRoboticsLab/deep_robotics_model |
| 拉取锚点（2026-10-25 实测） | `main` @ `530e01a5d2ceb6007f8790f1a7e11ee7389fb981`（与 M5/M9/M10 同 HEAD；树 422 件 truncated=False 今日实测同数） |
| 目标子目录 | `DR02/urdf/standard/`（24 树内件：urdf 26,125 B + meshes 22）+ `DR02/mjcf/standard/`（xml 21,705 B + meshes）——变体自包含双格式 |
| 配对（待审） | `DR02-std.urdf`（**lxml 权威：24 link / 23 joint = 21 revolute + 2 fixed，无 floating**）↔ `DR02_std.xml`（**24 body / 21 joint = 21 hinge 全驱动**）；**21R = 腰 1 + 臂 4×2 + 腿 6×2，与 M6 留档官网口径"21R"逐位复现**（pro=31R：腰 3+臂 7×2+腿 6×2+头 2） |
| 质量 | URDF 22 mass 段，min 0.697 / max 21.337 kg，零质量段 0（总量 S3 实测 vs 官网 68 kg——M6 双配置对比取证在档） |
| 网格 | `urdf/standard/meshes/` 22 件（22 引→22 唯一**全收零未收预期**）；引用协议 `./meshes/` 显式前缀（与 pro 同款）；MJCF meshdir 相对（S1 实测细化） |
| 引用协议 | URDF relative `./meshes/`；MJCF meshdir 相对——与在库 pro 一致形态 |

## 2. 官方性验证（A4 同仓链条第六件继承）

- 同 org 同仓同 README（M2/M5/M6/M9/M10 五件互证沿用）；变体目录即官方发布形态（pro/standard 双配置并列发布）；
- 官方基准：M6 双配置程序化对比已在档——官网 Standard 口径 68 kg / 21 DoF（21R 与 lxml 权威逐位复现=结构直证）；
- 变体对账真基准=在库 pro（deeprobotics_dr02）逐位对账——**M11 变体对账新形态跨厂商迁移首例**（R46 预言的 M12+ 方向）。

## 3. License 核对结论

| 仓库 | License | 版权方 | 原文快照 |
|---|---|---|---|
| DeepRoboticsLab/deep_robotics_model（整仓单 license，M2 已定性） | **BSD-3-Clause**（M2 先例+R25/R28/R37/R40 多轮同物全验） | **Copyright (c) 2024, DeepRoboticsLab**（快照逐字，N1） | **同仓复指**：上游根级 LICENSE blob `cdc6c065…` 与 Lite3/M20/DR02/M20_Piper/X30 五件**逐字节同物**（R40 五重同物线延续，第六件零新定性）；本模型目录 S1 落同物快照，LICENSES.md 于 S7 加复指行（若 R44 三条件同款获裁，注明变体件口径） |

## 4. 选型对比备案（M12 候选池，M11 侦察+今日补测）

| 候选 | 格式 | 关键数 | 本件倾向 |
|---|---|---|---|
| **A. DR02 Standard** | urdf+xml 全（今日 lxml 实测） | 21R+2F / 官网 68kg / 池 22 全收 | **推荐**（变体对账跨厂商迁移+M6 留档最全） |
| B. T2 Revo2Hand | urdf+xml 全（M8 在档） | 53R（基座 31+22） | 合格替补（变体矩阵第二件） |
| C. M20S | urdf+xml 全 | 轮足四足 | 池尾（与 M20 拓扑重复） |
| D. S10 | urdf+xml 全（usd 排除先例） | 轮足四足 | 池尾（同上） |

## 5. 快照与锚点

- pin：`530e01a5d2ceb6007f8790f1a7e11ee7389fb981`（S1 时对账）；树快照与 Standard 原件：`workspace/m11_recon/`（dr_tree.json、dr02_std.urdf/.xml、解析脚本——侦察件不入库）。
- 关联：主版 `models/deeprobotics_dr02/`（M6 双配置对比+平替留档在档其 SOURCE/README）。
