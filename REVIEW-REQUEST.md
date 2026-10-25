# REVIEW-REQUEST — 送审材料

> 审核台审毕请在本文件顶部标注"已审 + 日期"，结论追加进 REVIEW.md。历次送审全文可在 git 历史回溯。

【送审类型】**协议②选型送审（M12 启动门）**——M11 闭环（R46）后维护态首个新里程碑，R46 裁定②"M12+ 候选动前先协议②"之执行件。

【背景：在做什么】
M12 候选池四路侦察完毕（M11 recon 两仓树 + 今日 DR02 Standard 原件 base64 拉取 lxml 权威计数，侦察件 `workspace/m11_recon/` 不入库）：
- **A. DR02 Standard 平替**（`DeepRoboticsLab/deep_robotics_model@530e01a5`，树 422 件今日实测同数）：M6 留档"平替整组留后续"+官网 68 kg/21R 口径 M6 双配置对比已取证；`DR02/urdf/standard/DR02-std.urdf`（26,125 B）+ `DR02/mjcf/standard/DR02_std.xml`（21,705 B）双格式全、变体子目录自包含；**lxml 权威 24 link / 23 joint = 21R + 2F 无 floating**（21=腰 1+臂 4×2+腿 6×2，与 M6 官网"21R"逐位复现；pro=31R 同构对照）；mass 22 段 min 0.697/max 21.337 kg 零质量 0；mesh 22 引→22 唯一全 `./meshes/` 显式前缀（与 pro 同款风格）池 22 件=22 唯一**全收零未收预期**；MJCF 24 body/21 joint=21 hinge 全驱动。
- **B. T2 Revo2Hand**（booster_assets@12a97516）：M8 在档 53R（基座 31+22），变体矩阵第二件候选。
- **C. M20S**（deep_robotics_model）：urdf+xml 双格式全；轮足四足，与在库 M20 同拓扑族。
- **D. S10**（同仓）：urdf+xml 双格式全（usd 仓级件排除先例）；轮足四足小机型，同拓扑族。

【决策点】
1. **M12 选型**：推荐 **A = DR02 Standard 平替**；备选 B（T2 Revo2Hand，变体矩阵第二件）；C/D 不推本轮（拓扑与 M20 重复，列池留档）。
2. **license 口径**：**同仓复指** deep_robotics_model——BSD-3-Clause（M2 先例；blob `cdc6c065…` 与 Lite3/M20/DR02/M20_Piper/X30 五件逐字节同物，R40 五重同物线延续为第六件）。无新定性，请确认复指适用。
3. **变体件口径（请裁，不自动套用）**：本件为**云深处线首个变体件**——是否沿用 R44 WujiHand 三条件同款（①模型页谱系首行+pro 页互链；②LICENSES 复指行注明变体件口径；③后续变体留池每件走协议②）？**我方倾向适用**（方法论一致性：M11"变体对账新形态"跨厂商迁移首例——基座/共享 link 与 pro 逐位对账+差异全量披露，正是 R46 总账指明的方向）；命名拟 `deeprobotics_dr02_std`（对齐上游 standard 命名）。
4. **S1 范围预记**：standard 双子目录整组自包含（预期 urdf 侧 22 池全收零未收）；excluded 预期=usd 等仓级件（Lite3/M20/S10 先例同款）；S3 官方基准=官网 68 kg/21R（M6 取证在档复用，不重复取证）。

【倾向+理由】
倾向 **A（DR02 Standard）**：①**变体对账新形态跨厂商迁移**——M11 在 booster 线建立的"基座逐位+共享 link 全量+池外件身份"对账法迁移到云深处线，证明方法论可泛化（R46 总账"两件真发现=变体≠复制品"的自然延伸）；②**证据成本最低**：M6 留档官网口径+双配置对比在档、M11 侦察+今日 lxml 实测双格式全，license 零新定性；③**pro/standard 成对入库**让云深处线也具备变体谱系叙事，四厂商线各有过硬质检形态；④21R 结构直证（lxml↔官网逐位）。若审核台倾向变体矩阵续作，B（Revo2Hand 53R）为合格替补。

【文件路径】
- SOURCE：`models/deeprobotics_dr02_std/SOURCE.md`（S0 产物，状态=待审核台确认）
- 侦察件（不入库）：`workspace/m11_recon/`（dr_tree.json、dr02_std.urdf/.xml 原件、解析脚本）
- 上游：`DeepRoboticsLab/deep_robotics_model@530e01a5`（pro 对照=在库 `models/deeprobotics_dr02/`）
- 规程参照：PIPELINE.md §8 协议②；R44 变体三条件先例（待裁是否沿用）；R46 裁定②
