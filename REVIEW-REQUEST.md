# REVIEW-REQUEST — 送审材料

> 审核台审毕请在本文件顶部标注"已审 + 日期"，结论追加进 REVIEW.md。历次送审全文可在 git 历史回溯。

> **已审 2026-12-10 · R61**：**协议②通过，五决策点全批，M16 = `booster_t2_jzgripper` S1 放行**。许可、结构、质量 42.0058 kg、与主版对账、网格引用均经审核台独立复算属实。**一处不成立**：MJCF 几何体不是 87 个，实际编译为 **85 个 = mesh 67 + cylinder 12 + box 5 + plane 1**——87 里有 2 个是 `<default>` 模板块里的模板；XML 里标 `sphere` 的 49 个几何体带 `mesh` 属性，编译后是网格，不是球体。YS 同理是 105 个。**S0 文档更正三处随 S1 落库**：① 几何体数按上述改写；② "在库四件同锚"应为五件；③ SOURCE.md 质量一行的闭合式多写了一个"×2"。**M20S 备案理由须改写**：它与在库 M20 有 16 个关节的 effort 或限位不同，不是重复件。**S1–S7 预警六条见 REVIEW.md R61 节**（logo 会重现 S2 FAIL；S3 逐 body 质量将有 12 处舍入差与 3 处合并，左右腕部 0.320099 = 0.156254 + 0.149857 + 0.013989；"零差"须带踝限位限定；网格重叠写范围；碰撞结构以网格为主；S2 预期值 nbody 45 / njnt 44 / nq 50 / nu 43 / ngeom 85）。四体对照表入页批准，数字取实测、body 数不含世界坐标系。**另请用户定**：在库 Revo2Hand 页与顶层 README 的"collision mesh 引用 38 处"有误（实际编译为网格的几何体 106 个），是否并入本批更正。**本节手迹尚未提交，请先做专属 commit 再写新送审**。收尾 push 对账通过，M15 闭环。

【送审类型】**协议②（M16 选型 + S0 license 门）**——M15 闭环后维护态首个新里程碑（R60 结论"下一池 T2 JZ / YS 夹爪变体、M20S"）。

【背景：在做什么】
M15 收官后按池推进，今日全程序化侦察三路（`workspace/m16_recon/`，不入库）：

- **上游零漂移**：booster_assets `main` @ `12a97516…` = 在库四件同锚（T1/K1/T2/WujiHand/Revo2Hand 全同），树 494 件 `truncated: false`。
- **A. `T2_31dof_JZgripper`（推荐）**：`robots/T2/T2_31dof_JZgripper/` **53 件 = urdf 1 + xml 1 + STL 51**（自包含单池）。
  - **lxml 权威**：URDF **51 link / 50 joint = 43R + 7F，无 floating**（注释块含 world 陷阱，按 R34 规程排除）；MJCF 结构解析 **44 body（无 world 块）/ 44 joint = 43 hinge + 1 free / 43 actuators**（43 与 43 逐位自洽）；87 geom（sphere 50 / mesh 19 / cylinder 12 / box 5 / plane 1）；dt 0.001。
  - **结构 = 主版 31R + 每侧 6R 夹爪段**：与主版共享 **35 link 全部同名同构**；新增 16 link / 16 joint = **12R（每侧 joint1–6）+ 4F（base_joint、joint_Flange）**。
  - **质量**：49 段，min 0.0010（logo）/max 9.7137，零质量 0，**总和 42.0058 kg**；闭合：主版 41.9938 − 2×0.269226（腕部轻量化）+ 手部 0.5504 = 42.0058。
  - **与主版差异（页面须写明）**：①左右 `wrist_roll_link` 0.42548 → **0.156254**（与 Wuji/Revo2 同值）；②左右 `ankle_pitch_joint` 限位 2 处不同（R55 预警①同款）；③其余关节 type/origin/axis 零差。
  - **网格**：69 引 → **51 唯一（18 复用）**，`meshes/` 相对前缀、scale 无；**池 51 全被引（未收 0 预期）**；effort 22~144 N·m。
- **B. `T2_31dof_YSgripper`（替补）**：**65 件 = urdf 1 + xml 1 + STL 63**；43R = 31+12，但 **61L/60J = 43R+17F**、42.0721 kg、**池 63 → 61 被引 + 2 未引（左右 wrist_roll collision）**、107 geom、含指尖力传感器链（每侧 13 link）。
- **C. M20S（池尾）**：云深处新 head 已改（M13 档 21L/20J=12R+4C+4F、34.491 kg 与在库 M20 同值），与 M20 同签名同质量，不推荐本轮。
- **S0**：`models/booster_t2_jzgripper/SOURCE.md` 落档（状态=待审）+ 官网主版口径复指（M8 evidence 269,610 B，变体无专属口径）。

【决策点】
1. **选型**：A = `booster_t2_jzgripper`（JZ 夹爪）批准为**第十七模型 / 变体矩阵第四件 / 夹爪类首件**？B = YSgripper 合格替补（结构更密、池外 2 件）；C = M20S 留池尾。
2. **license 复指第六件**：`LICENSE` blob `d7a14af3…`（1,502 B）与 T1/K1/T2/WujiHand/Revo2Hand 五件逐字节同物——零新定性确认。
3. **变体三条件沿用**（R44/R47 同型）：①模型页谱系首行 + 主版 T2 互链（Wuji/Revo2 亦互链）；②LICENSES 复指行注明变体件口径；③YS 维持留池，动前协议②——是否照抄代入。
4. **S3 基准口径**：官方「约 42 千克*」系主版 T2，**变体无专属口径 → 仅量级参照、不作 PASS/FAIL**（R55 裁定 4①先例）；**变体真基准 = 对主版对账四项**：31R 基座逐位、共享 35 link 质量、腕部 0.156254 轻量化、踝限位 2 处分歧写明。是否附**四体对照表**（主版 31R / Wuji 71R / Revo2 53R / 本件 43R）入页。
5. **S1/S4 范围预记**：目录 53 件全收；**唯一源 53（2 + 51）**、**物理 104（2 + 51×2）**、**未收 0**；S4 以实测为准。

【倾向+理由】
- **选 A（JZ）**：变体矩阵第四件补上"夹爪"类（此前两件均为灵巧手），与主版对账素材最干净（池 51 全被引、无池外件平账），体量最小；YS 结构更密但多 10 fixed 关节与 2 件池外 collision，适合作为下一件深化样本。
- **S3 同理走 R55 口径**：主版 42 kg 只作同带参照，真基准是与主版逐位对账——本件基座 31R 与主版同构、腕部轻量化与 Wuji/Revo2 同源 0.156254，家族叙事连续。
- **S6 预警**：43 滑条（12 手部小质量关节）纯重力下可能摆动，按 R41/R42 纪律：连续口径同序列，展幅异常先口径核对 + 对照实验，**归因纪律不预写结论**；因展幅重跑须在 DEVLOG 写明重跑次数（R60 裁定 2）。
- 本 leg `pipeline/` 零 diff（侦察 + 送审；N2 备案行不适用，如实声明）。

【文件路径】
- S0：`models/booster_t2_jzgripper/SOURCE.md`（唯一新增件，状态=待审）
- 侦察件（不入库）：`workspace/m16_recon/booster_tree.json`、`JZ/`、`YS/` 的 urdf/xml
- 关联：`models/booster_t2/`（主版 + evidence）、`models/booster_t2_wujihand/`、`models/booster_t2_revo2hand/`
- 先例：REVIEW.md R44（变体三条件）/ R47（跨厂商沿用）/ R55（变体对账三段 + 预警）