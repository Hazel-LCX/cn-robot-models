# SOURCE — booster_t2_jzgripper 来源与 License 核对记录（S0 产物）

> **状态：待审核台确认（M16 协议②：选型 + S0 license 门 + S1 范围预记）。**
> 核对：写码工作台 · 2026-12-10 · 取证方式 = GitHub API 活源（head/pin 实测 + 全树 494 件 truncated=False + 变体 URDF/MJCF 原件今日取回落 `workspace/m16_recon/`，不入库）+ lxml 解析器权威口径（R34 规程）+ 与在库主版 `booster_t2` 逐项对账；M16 选型背景见 REVIEW-REQUEST.md，M8/M11/M14 变体先例见 REVIEW.md（R34/R44/R55）。

## 1. 数据源（单仓多机型，booster_assets 第六件——T2 主版的 JZ 夹爪变体）

| 项 | BoosterRobotics/booster_assets（加速进化资产仓） |
|---|---|
| 仓库 | https://github.com/BoosterRobotics/booster_assets |
| 拉取锚点（2026-12-10 实测） | `main` @ `12a97516f57469078707afb587a5f84c1cb110d1`（**head = 在库五件同锚（T1/K1/T2/WujiHand/Revo2Hand），零漂移**；树 494 件 truncated=False） |
| 目标子目录 | `robots/T2/T2_31dof_JZgripper/`（**53 件 = urdf 1 + xml 1 + STL 51**，自包含单池） |
| 配对 | `T2_31dof_JZgripper.urdf`（59,184 B，**lxml 权威：51 link / 50 joint = 43 revolute + 7 fixed，无 floating**）↔ `T2_31dof_JZgripper.xml`（38,979 B，**结构解析：44 body（无 world 块）/ 44 joint = 43 hinge + 1 free / 43 actuators**，meshdir `meshes/`，dt 0.001）——43R 与 43 actuators 逐位自洽 |
| 结构语义 | **T2 主版（31R）+ 每侧 6R 夹爪段**：与主版共享 35 个 link 全部同名同构；新增 16 link（每侧 `JZ_base_link` + `link1–6` + `link_Flange`）、16 joint（**12R（每侧 joint1–6）+ 4F（base_joint / joint_Flange）**）= 31 + 12 = **43R** |
| 质量 | URDF 49 mass 段（2 个无惯量 = 主版同款 `head/waist_booster_stereo_rgb_link` 传感器座），min **0.0010**（logo）/ max 9.7137，零质量 0，**总和 42.0058 kg**；对账闭合：主版 41.9938 − 2×0.269226（腕部轻量化）+ 手部 0.5504 = **42.0058** |
| 与主版差异 | ①`left/right_wrist_roll_link` 0.42548 → **0.156254**（与在库 WujiHand / Revo2Hand 同值，家族轻量化腕）；②左右 `ankle_pitch_joint` 限位与主版不同（R55 预警①同款 2 处，页面须写明）；③type/origin/axis 其余关节与主版零差 |
| 网格 | URDF 69 引 → **51 唯一（18 复用）**，前缀 `meshes/`（相对），scale 无；MJCF mesh 资产 51 同集；池 51 **全被引用（未收 0 预期）** |
| effort | 22.0 ~ 144.0 N·m（43 个 revolute；手部关节 100） |

## 2. 官方性验证（A4 同仓链条第六件 + 官网主版基准复指）

- 同 org 同仓同 README（T1/K1/T2/WujiHand/Revo2Hand 五件互证沿用，M3/M4/M7/M8/M11/M14）；
- **官网基准复指**：T2 主版口径原件已由 M8 落 `models/booster_t2/evidence/official-t2-spec-page.html`（269,610 B）——「约 42 千克*」「全身 31」；**夹爪变体无官方专属口径**，本件 42.0058 kg 与主版同带，**仅作量级参照、不作变体 PASS/FAIL 判定**（R55 裁定 4①先例）；
- **变体真基准 = 对主版对账**（基座 31R 逐位 + 共享 link 质量 + 腕部轻量化 + 踝限位 2 处分歧写明）。

## 3. License 核对结论

| 仓库 | License | 版权方 | 原文快照 |
|---|---|---|---|
| BoosterRobotics/booster_assets（整仓单 license，M3 已定性） | **BSD-3-Clause**（T1/K1/T2/WujiHand/Revo2Hand 多轮同物全验） | **Copyright (c) 2025, BoosterRobotics**（快照逐字，N1） | **同仓复指第六件**：`LICENSE` blob `d7a14af35ecb…`（1,502 B）与在库五件逐字节同物——零新定性；S1 落同物快照，LICENSES.md 于 S7 加复指行 |

## 4. 选型对比备案（M16 候选池）

| 候选 | 上游状态 | 关键数（今日实测） | 本件倾向 |
|---|---|---|---|
| **A. T2_31dof_JZgripper** | booster `12a97516` = head，**零漂移** | **43R = 31+12**；51L/50J；42.0058 kg；池 51 全被引；**85 geom（编译口径：mesh 67 / cylinder 12 / box 5 / plane 1）** | **推荐**（变体矩阵第四件、夹爪类首件；S4 未收 0、体量最小、与主版对账素材齐） |
| B. T2_31dof_YSgripper | 同上零漂移 | 43R = 31+12；**61L/60J = 43R+17F，42.0721 kg，池 63→61 被引 + 2 未引（左右 wrist_roll collision）**，**105 geom（编译口径）** | 合格替补（结构更密：含指尖力传感器链；池外 2 件须平账） |
| C. M20S | 云深处新 head 已改 | 21L/20J=12R+4C+4F；34.491 kg（与在库 M20 同值） | 池尾——**与在库 M20 仅关节名/类型/质量相同，16 个关节的 effort 或限位不同（腿部 76.4→140、轮 21.6→28.5 N·m 等），非重复件**；日后入库须按变体对账（R61 裁定 1 改写） |

## 5. 快照与锚点

- pin（拟）：`12a97516f57469078707afb587a5f84c1cb110d1`（booster_assets main，head 实测相同）。
- 原件与树：`workspace/m16_recon/booster_tree.json`（494 件）、`JZ/` 与 `YS/` 的 urdf/xml 原件——侦察件不入库。
- 关联：`models/booster_t2/`（主版，M8）、`models/booster_t2_wujihand/`（M11）、`models/booster_t2_revo2hand/`（M14）——本件入库须谱系首行 + 主版互链（R44 三条件）。