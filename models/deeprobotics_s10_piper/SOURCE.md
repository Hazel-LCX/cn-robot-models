# SOURCE — deeprobotics_s10_piper 来源与 License 核对记录（S0 产物）

> **状态：R51 已批（2026-12-10，五决策点全批：选型 A 批准/license 复指第七件确认/(a) 复合体先入附两条款/(i) official=None+21kg 量级参照/S1 范围确认但预记数字更正）——S0 license 门关闭，S1 启动。**
> 核对：写码工作台 · 2026-12-10 · 取证方式 = GitHub API 活源（新 head 全树 498 件 + 三候选 URDF/MJCF 原件 by API base64 **内存解析**）+ lxml 解析器权威口径（R34 规程）+ 官网站点自身产品列页/详情页（一次权威查，非 URL 猜测）；M13 选型背景见 REVIEW-REQUEST.md（git 历史回溯 `1caa6a9`），R51 结论见 REVIEW.md。**R51 审核台独立实测增补**：URDF 权威 30L/29J=18R+4C+2P+5F、MJCF 30 body/**24 真关节**（22 hinge+2 slide）+1 freejoint=25、motor 24 全驱动一一对应；**两段对账基准值**（平台段：S10@新 head 20L/19J=12R+4C+3F/18.9874 kg、关节 19/19 与 link 质量全同、平台网格 17 件同 blob；臂段：vs 在库 M20_Piper joint1–8 参数 8/8、臂 link 质量 9/9、臂网格 10/10 同 blob、总质量 M20_Piper 39.1614 vs 本件 23.6574 kg）；**全角字符扫描为空**（不会重现 M9 `0。611` FAIL）。
> **[R51 裁定 5 更正] 我送审两处不准确，如实更正**：① **唯一源/落位预记错误**——原文"唯一源 56=2+54、物理落位 110"自相矛盾；正确预期为 **唯一源 29（2+27 唯一网格）、物理文件 56（2+27×2 两侧分目录）、未收 0**（M12 两侧分目录落位先例；以 S4 实测为准），下文 §1/§4 同步更正；② **"原件 base64 落 recon"实为内存解析未存盘**——`workspace/m13_recon/` 实况仅两脚本+树 JSON；S1/S3 已把 S10 详情页原件存入 `evidence/`（M6 先例）。

## 1. 数据源（单仓多机型，deep_robotics_model 第七件——S10 平台复合体首入）

| 项 | DeepRoboticsLab/deep_robotics_model（云深处模型仓） |
|---|---|
| 仓库 | https://github.com/DeepRoboticsLab/deep_robotics_model |
| 拉取锚点（2026-12-10 实测 head） | `main` @ `d87167d022441480821c5b952781b51ff7521b4c`（M12 期 pin `530e01a5` 已漂移 24 提交，R49 入档；本件按新 head 锚定；树 498 件 truncated=False 实测） |
| 目标子目录 | `S10_Piper/`（62 件 = urdf 1 + xml 1 + **STL 54** + usd 6；78.5 MB）——自包含双格式 |
| 配对（待审） | `S10_Piper/urdf/S10_Piper.urdf`（28,963 B，**lxml 权威：30 link / 29 joint = 18 revolute + 4 continuous + 2 prismatic + 5 fixed，无 floating**）↔ `S10_Piper/mjcf/S10_Piper.xml`（24,938 B，**30 body / 25 joint = 22 hinge + 2 slide + 1 free**，nu≈24 全驱动）——**29−5 fixed+1 free=25 两侧自洽；24 actuated=18R+4C+2P 逐位** |
| 拓扑语义 | **移动操作复合体（第二次）：S10 轮足平台（4 轮 continuous）+ Piper 臂（prismatic 2 + revolute 肢干）**——与在库 `deeprobotics_m20_piper`（18R+4C+2P）**同拓扑签名、不同平台**（21 kg 级 vs M20 35 kg 级）；全部拓扑本库已覆盖，预期 **S5 零改码** |
| 质量 | URDF 27 mass 段，min **0.0070** / max 8.0231 kg，零质量 0，**总和 23.657 kg**（复合体含臂）vs 官网 S10 平台"整机重量 21 kg 以内"——差值预期=Piper 臂+夹爪，S3 口径待裁（见决策点 3） |
| 网格 | URDF 37 引 → 27 唯一（**10 处复用**），前缀 `.`（`./meshes/`）；MJCF meshdir `meshes/`；**池 54 件 = urdf 侧 27 + mjcf 侧 27（两侧同 blob，R51 实测 27/27）→ 唯一源 29（2 格式件 + 27 网格）、物理落位 56（2 + 27×2）、预期未收 0**（[R51 更正] 原文"池 54→唯一 27、未收 27 件"系把单侧池当成全池，已于此处及 §4 更正；以 S4 实测为准） |
| effort | URDF 分布 10.0 ~ 100.0 N·m（纯记录；官网 S10 页未见关节扭矩逐值，S3 前置再核） |

## 2. 官方性验证（A4 同仓链条第七件继承 + 站点自身列页权威）

- 同 org 同仓同 README（M2/M5/M6/M9/M10/M12 六件互证沿用）；
- **官网 S10 页存在性经站点自身产品列页确证**（`https://www.deeprobotics.cn/products` → 301 至 `/products/index/1.html`，65,676 B 列页；站点自身链接 `href=".../products/detail/2.html" data-keys="山猫S10"`）——非 URL 猜测；
- S10 详情页（`detail/2.html`，146,257 B 落 recon）含官方口径：**整机重量 21 kg 以内**、极限速度 >6.8 m/s、含电池重量、持续运行负载、空载/负载续航——**S10 平台基准可得**；S10_Piper 复合体无官方专属口径（同 M20_Piper 先例）。

## 3. License 核对结论

| 仓库 | License | 版权方 | 原文快照 |
|---|---|---|---|
| DeepRoboticsLab/deep_robotics_model（整仓单 license，M2 已定性） | **BSD-3-Clause**（M2 先例 + R25/R28/R37/R40/R47 多轮同物全验） | **Copyright (c) 2024, DeepRoboticsLab**（快照逐字，N1） | **同仓复指第七件**：新 head `d87167d0` 下 `LICENSE.txt` blob `cdc6c065…`（1,502 B）与 Lite3/M20/DR02/M20_Piper/X30/DR02_std 六件**逐字节同物**（R49 已核、本件今日 API 复核实测）——零新定性；本模型目录 S1 落同物快照，LICENSES.md 于 S7 加复指行 |

## 4. 选型对比备案（M13 候选池，按 R49 裁定 4 全部新 head 重侦察）

| 候选 | 上游状态 | 关键数（lxml 权威） | 本件倾向 |
|---|---|---|---|
| **A. S10_Piper** | **新机型号（11-25 新增）** | 30L/29J=18R+4C+2P+5F；23.657 kg；54 mesh/78.5 MB | **推荐**（新发布即加 config + 平台迁移叙事 + 拓扑全已覆盖预期零改码） |
| B. T2 Revo2Hand | booster 零漂移（head=pin `12a97516`） | 79L/78J=**53R**+25F；42.235 kg；73 mesh 唯一 | 合格替补（变体矩阵续作，M8 在档 53R 复现；M11/M12 连做两件变体后多样性次之） |
| C. M20S | **已被上游改**（urdf 23,053 B vs M11 侦察 23,032 B） | 21L/20J=12R+4C+4F；**34.491 kg** | 池尾（拓扑与 M20 完全同签名、**总质量与在库 M20 34.491 kg 同值**——边际价值最低） |
| D. S10（平台本体） | 零变动 | 41 件/60.5 MB | 留池（若裁决"先平台后复合体"则升为主候选，见决策点 3） |

## 5. 快照与锚点

- pin（拟）：`d87167d022441480821c5b952781b51ff7521b4c`（S1 时对账；R49 裁定 4 要求云深处线一律新 head）。
- 树快照与原件：`workspace/m13_recon/`（`dr_tree_newhead.json` 498 件、S10 详情页 HTML、解析脚本——侦察件不入库）。
- 关联：在库 `models/deeprobotics_m20_piper/`（M9 复合体先例：官方基准 None 不虚构）、`models/deeprobotics_m20/`（同仓平台件）。