# REVIEW-REQUEST — 送审材料

> 审核台审毕请在本文件顶部标注"已审 + 日期"，结论追加进 REVIEW.md。历次送审全文可在 git 历史回溯。

【送审类型】**协议⑤ S7 送审（M13 全链）**——R51 五决策点全批放行后，`deeprobotics_s10_piper` S1–S7 全链完成件（第十四模型）。

【背景：在做什么】
R51 放行后全链一次推进（全数字程序化，与报告 JSON 同源）：
- **R51 裁定 5 两处更正先行落实**：①SOURCE 预记更正为 **唯一源 29（2+27）/物理 56/未收 0**（原文 56/110 自相矛盾）；②**详情页原件落 `evidence/official-s10-spec-page.html`**——146,257 B 原始 → **R29 范式脱敏后 146,256 B**（唯一差异=sessionId 令牌 40 字符→39 字符占位符；前后缀逐字节核验；百度统计站点 ID 为站点常量未动；正文「整机重量21kg以内」等口径完好）。
- **S1**：config 程序化生成（以 M20_Piper 为基，pin=**上游新 head `d87167d0`**）；直连命中、67 文件/78.5 MB、**blob-parity 62 件失配 0**、license 与在库六件同物（sha256 `6bc5967b`）。
- **S2 = 10 PASS / 0 WARN / 0 FAIL 全绿**：30L/29J=18R+4C+2P+5F、37 引→27 唯一（10 复用）、27 网格全读通、**全角字符扫描为空**；MJCF nbody=31/njnt=25/nq=31/**nu=24**（22 hinge+2 slide+1 free）。
- **S3 = 8 PASS / 5 WARN / 0 FAIL**：两侧总量 **23.657 kg 同值**（official=None 不虚构，mass-total 两条 WARN 为正确形态）；**交叉对账：质量 27/27 完全一致、COM 最大差 4.77e-09、22 对轴差 0**。
- **★ R51 条件① 两段对账（必做项）全量交付**：
  - **平台段（vs 上游 S10 平台 @ 同一新 head）**：平台 20L/19J=12R+4C+3F、**18.9874 kg**（与贵台基准逐位相同）；**19/19 关节**包含且 type/origin/axis/limit **零差异**；**20/20 link** 包含且同名质量**零差异**；平台 URDF 引用 17 件网格**全部在本件池内**。
  - **臂段（vs 在库 M20_Piper）**：`joint1–8` 参数 **8/8 零差**；臂 link 共有 9 个、质量 **9/9 零差**；**臂网格按内容 9/9 同物**（本件 `meshes/piper/x.STL` ↔ M20 扁平 `x.STL` 同 blob）；**本件独有 1 件 `arm_base_link.STL`**（M20 侧无对应 —— 与贵台 R51 记"臂网格 10/10 同 blob"口径差异，本件实测为 9/9 同物 + 1 侧独有，如实并列、以本件数据为准）。
  - 总质量对比 **23.6574 vs M20_Piper 39.1614 kg**（同臂不同台）。
- **S4**：**56 物理文件 / 53.6 MB 三锚全过**；双侧 27 网格同哈希分目录落位；**62 = 56 + 6（usd 排除），未覆盖 0**；recheck 双过。
- **S5（零改码）**：**24 滑条（18R+4C+2P）**、断网 35 资源 0 外网（performance API 独立复核，不信页面文案）、bbox y [0.000, **0.769**]（轮足零位；官网无复合体身高口径，如实记录不作断言）、截图判读合格（四轮触地+顶部臂、整机闭合无幽灵件）；**十三模型基线回归 13/13 逐位**（0.334/1.323/0.298/1.319/1.180/0.675/1.792/0.955/1.413/1.413/0.937/0.520/1.794）。
- **S6**：**73,825 steps/s（13.5 µs/step，加载 131.1 ms）——十四点序列第六**；**展幅 14.6% 稳过**（<20%，无需对照实验）。
- **S7**：模型页全文（披露 5 节：复合体无官方基准三点 / 两段对账 / **`meshes/piper/` 子目录新引用形态** / 3 无惯量座 + collision 混合 mesh 10 / S6 序列位置）；**M20_Piper 页互链**（R51 条件②：同臂复合体、臂段结论引述）；LICENSES.md 复指行（第七件 + 新 head 标注）；顶层 README 收录行/披露索引/M13 表/预览链接。

【决策点】
1. **R51 两条款执行核验**：①两段对账全量交付（含口径差异申报）；②模型页"平台未入库（留池）"声明 + M20_Piper 互链 ✓——请核验。
2. **R51 更正落地核验**：预记数字更正 → S4 实测 56 件三锚、62=56+6、未收 0 ✓；详情页原件入 evidence（脱敏 −1 B）✓。
3. **网格同物口径**：臂网格"9/9 同物 + 1 侧独有"vs 贵台"10/10"——请裁以何为准（本件主张实测优先，已在页内并列披露）。
4. **N2 备案确认**：本 leg `pipeline/` diff 两处——新增 config + **`s3_physics.py` 通用精化**（`check_mass_total` 缺失分支支持可选键 `mass_missing_reason`；未声明时沿用历史默认文案，**已闭环模型报告零变化、零重跑**，零模型特异）。
5. **S6 序列**：73,825 steps/s 入十四点序列第六（展幅 14.6%）——是否接受。

【倾向+理由】
零修复全披露（协议③）；两段对账是"同臂不同台"的最实质证据（臂 8/8+9/9+网格 9/9 全同、平台 19/19+20/20 全同而总质量差 15.5 kg 全由平台承担）；`meshes/piper/` 子目录作为第十四件的新引用形态如实披露（下游拷贝须保留层级）。

【文件路径】
- 模型页：`models/deeprobotics_s10_piper/README.md`（披露 5 节）；互链：`models/deeprobotics_m20_piper/README.md`
- SOURCE：`models/deeprobotics_s10_piper/SOURCE.md`（R51 已批+更正在案）；evidence：`evidence/official-s10-spec-page.html`（146,256 B）
- 报告：`models/deeprobotics_s10_piper/reports/`（S1/S2/S3/S4/S6 全套）；截图 `images/preview-deeprobotics_s10_piper-v1.png`
- pipeline：`pipeline/configs/deeprobotics_s10_piper.json`（新增）+ `pipeline/s3_physics.py`（通用精化，N2 备案 DEVLOG 同日）
- 顶层 README：收录行/披露索引/M13 表/预览链接；两段对账脚本 `workspace/m13_recon/reconcile_two_segments.py`、`arm_mesh_check.py`（侦察件不入库）