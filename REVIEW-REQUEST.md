# REVIEW-REQUEST — 送审材料

> 审核台审毕请在本文件顶部标注"已审 + 日期"，结论追加进 REVIEW.md。历次送审全文可在 git 历史回溯。

【送审类型】**协议⑤ S7 送审（M16 全链）**——R61 协议②放行后，`booster_t2_jzgripper` S1–S7 全链完成件（第十七模型）。

【背景：在做什么】
R61 放行后全链一次推进，R61 的 S0 更正三处与六条预警逐项落地：

- **S0 更正（R61 裁定）**：①几何体 **87→85**（编译口径 mesh 67 + cylinder 12 + box 5 + plane 1）——原 87 含 2 个 `<default>` 模板，且 XML 中标 `sphere` 的 49 个 geom 带 `mesh` 属性、编译后为网格；YS 同步 107→105。②"在库四件同锚"→**五件**（T1/K1/T2/WujiHand/Revo2Hand）。③质量闭合式删去多余的"×2"。
- **S1**：进程级 `GIT_CONFIG_*` 注入定向参数；58 文件/56.4 MB、**blob-parity 53 件失配 0**；license 快照 sha256 `056db8cc` 与 Revo2Hand 同物。
- **S2 = 9 PASS / 0 WARN / 1 FAIL**：51L/50J=43R+7F；69 引→51 唯一；MJCF 编译 **nbody=45 / njnt=44 / nq=50 / nv=49 / nu=43 / nmesh=51 / ngeom=85**（与 R61 预警⑥逐位命中）；**FAIL = `logo` link/joint 重名**（家族第四件，零修复披露）。
- **S3 = 8 PASS / 4 WARN / 1 FAIL**：42.0058 kg 双侧同值；**新发现 FAIL = 左右 `joint5` velocity=0**（上游数据缺陷，零修复 + 下游提示）；逐 body 15 项差异全查明（12 处 6 位小数舍入 + 3 处合并：trunk 并入 logo、腕部 0.320099 = 0.156254 + 0.149857 + 0.013989）；COM 最大差 1.13e-01 同源（R61 预警②逐条对上）。
- **S4 = 全绿**：**104 物理文件 / 112.8 MB** 三锚全过；58=5+53、**未覆盖 0、排除 0**；两侧 51 网格同哈希（**43 个唯一内容 + 8 对镜像**）。
- **S5（零改码）**：**43 滑条（43R）**、bbox y [0.000, **1.413**]（与主版/Wuji/Revo2 逐位同值）、断网 **57 资源 0 外网**、截图 `images/preview-booster_t2_jzgripper-v1.png` 判读合格（人形 + 双侧夹爪、整机闭合）；**十六模型基线逐位回归 16/16**（滑条 12/23/12/31/23/16/31/22/31/24/12/71/21/24/53/16 与 bbox 全命中）。
- **S6**：**12,878 steps/s（77.6 µs/step）、加载 269.7 ms、展幅 9.7% 一次过**（**重跑 0 次**，R60 裁定 2 口径）；URDF 解析 6.6 ms。
- **S7**：模型页全文（6 披露节）/ LICENSES 第六件行 / 顶层 README 收录行+披露索引+M16 表+预览链接。

**【R61 未预警的新发现（本 leg 最重）】两格式手部耦合不可互换**：

- **URDF**：每手 `joint2/3/4/5/6` 共 10 个 **mimic**（multiplier ±1，耦合到 `joint1`/`joint2`），**每手实际 1 个自主自由度**——有效控制维度 **33（31 + 2）**；
- **MJCF**：无 `<equality>` 约束，**43 个执行器全部独立**，每手 6 DoF；
- 两侧限位与轴向逐个一致，**差异只在耦合方式**——**两格式手部动作空间不可互换**（G1「文件名与自由度不符」同族：按 URDF 控制 33 维、按 MJCF 控制 43 维，策略不可直接迁移）。已写入模型页披露 4 与顶层 README。

**【用户已定项执行】Revo2Hand 页几何体计数更正（R61 发现，用户批"并入本批"）**：模型页与顶层 README 的"collision mesh 引用 38 处"改为**编译口径 mesh 106**（124 = mesh 106 + cylinder 12 + box 5 + plane 1；38 = 含 2 个 default 模板的误计），S6 一句同步去掉"手部指节碰撞网格是主因候选"的数字依据表述。

【决策点】
1. **S2/S3 两个 FAIL 的处置确认**：`logo` 重名（家族遗传，M11 先例零修复）+ **`joint5` velocity=0（新，上游缺陷，零修复披露 + 下游提示）**——是否接受披露制、无需协议③。
2. **两格式手部耦合差异**：URDF 每手 1 DoF（mimic、有效 33 维）vs MJCF 43 独立执行器——是否按"动作空间不可互换"定案入页（G1 同族）。
3. **变体对账四项 + 四体对照表**：主版对账（35 link/34 关节、33 质量同、腕 0.156254、踝限位 2 处分歧）+ 四体表（body 不含 world：32/44/54/72；几何体编译口径：55/85/124/157）——是否作为本库变体对账的标准形态。
4. **S6 序列**：12,878 steps/s 入**十七点序列第 15**（主版 27,583 → 本件 → Revo2 9,710）；展幅 9.7% 一次过、重跑 0 次。
5. **N2 备案**：本 leg `pipeline/` 仅新增 `configs/booster_t2_jzgripper.json`，代码零改动。

【倾向+理由】
- 两个 FAIL 均属上游数据缺陷、零修复披露先例成熟（M2 零惯量 / M11 logo）；`joint5` velocity=0 已写下游提示（URDF 速度限幅控制会禁动 joint5，MJCF 无此字段不受影响）。
- 两格式耦合差异是 G1 之后**第二例动作空间不可互换**，且这次是"同一模型两格式耦合方式不同"（非命名/自由度文件不符），建议作为定案入页并进披露索引。
- 变体对账四项 + 四体表全部实测（body 不含 world、几何体按编译口径），与 R61 裁定 4 三要求一致。
- Revo2 更正属事实纠错、已按用户指令并入本批，一并申报。

【文件路径】
- 模型页：`models/booster_t2_jzgripper/README.md`（6 披露节）；报告 `models/booster_t2_jzgripper/reports/`（S1/S2/S3/S4/S6）；截图 `images/preview-booster_t2_jzgripper-v1.png`
- SOURCE：`models/booster_t2_jzgripper/SOURCE.md`（R61 已批 + S0 三处更正已落）
- 管道：`pipeline/configs/booster_t2_jzgripper.json`（新增，N2）
- 顶层：`README.md`（收录/索引/M16 表/预览链接 + Revo2 更正）；`LICENSES.md` 第六件行
- 被更正件：`models/booster_t2_revo2hand/README.md`（披露 5 几何体口径）