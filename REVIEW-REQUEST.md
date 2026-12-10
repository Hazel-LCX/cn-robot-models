# REVIEW-REQUEST — 送审材料

> 审核台审毕请在本文件顶部标注"已审 + 日期"，结论追加进 REVIEW.md。历次送审全文可在 git 历史回溯。

【送审类型】**协议⑤ S7 送审（M14 全链）**——R55 五决策点全批放行后，`booster_t2_revo2hand` S1–S7 全链完成件（第十五模型）。

【背景：在做什么】
R55 放行后全链一次推进（数字与报告 JSON 同源），R55 四项预警逐项落地：
- **S1**：config 程序化生成（以 WujiHand 为基）；直连被 reset → **进程级 `GIT_CONFIG_COUNT/KEY_0/VALUE_0` 注入 `http.curloptResolve`**（不改配置文件、TLS 照常、无隧道）后命中 pin `12a97516`（六战零漂移）；92 文件/64.1 MB、**blob-parity 87 件失配 0**、license 同物 `056db8cc`。**同时修 s1_fetch.py 一处异常打印缺陷**（`exc.splitlines()` 对 RuntimeError 不可用，会中断网络兜底流程）——N2 通用修正。
- **配置自纠（如实记档）**：config 初版沿用 WujiHand 的 `package_root`，致 S2 mesh-refs 报 108 处越界；自查改为 `robots/T2/T2_31dof_Revo2Hand` 后正常。
- **S2 = 9 PASS / 1 FAIL**：79L/78J=53R+25F、108 引→73 唯一、全角字符 0；MJCF nbody=55/njnt=54/nq=60/**nu=53** 全驱动；**FAIL=`logo` 跨集重名（三变体家族遗传=R55 预警③ 命中，零修复披露）**。
- **S3 = 9 PASS / 4 WARN / 0 FAIL**：42.235 kg 双侧同值（主版 42 kg\* 仅量级参照）；53 对轴差 0。
  - **R55 预警② 查明**：wrist_roll URDF **0.156254** vs MJCF **0.394254**，差 **0.238** = URDF 独有 `left/right_base_link` 各 0.238 kg 在 MJCF 融合——**0.156254+0.238=0.394254 精确闭合**，**两格式总质量同值 42.235**；同类 tip/touch 融合（0.002×10）、logo/trunk 约定差如实记录。
  - **R55 预警① 落地**：vs 主版同名 34 关节 **type/origin/axis 全同**，但**限位仅 32/34**——左右 `ankle_pitch` 分歧（主版 −0.6458/+0.3316 vs 本件 −0.8378/+0.5760），与 R45 在 WujiHand 发现同款。
- **S4**：**148 物理文件 / 125.6 MB 三锚全过**；**87 = 75 入库 + 0 排除，未引 12 件逐件平账**（左 5 `left_*_tip_link.STL` + 右 5 `right_*_tip.STL`——**上游左右命名不一致，如实披露** + wrist_roll collision 2）；双侧 73 网格同哈希分目录落位。
- **S5（零改码）**：**53 滑条（53R）**、断网 78 资源 0 外网、bbox y [0.000, **1.413**]（与主版/WujiHand 逐位同值）、截图判读合格；**十四模型基线回归 14/14 逐位**。
- **S6**：**9,710 steps/s（103.0 µs/step，加载 311.5 ms）——十五点序列第 14**；**展幅 11.8% 稳过**；ngeom 124 / collision mesh 38 处为结构事实，**按 R52 教训不作计数归因**（三变体步速 27,583/4,997/9,710 与几何密度同向仅记录）。
- **S7**：模型页全文——**三体对照表 12 行全实测**（手部质量 Wuji **1.0361**（新增 52 link）/ Revo2 **0.7800**（新增 44 link））；披露 5 节（logo 家族 / 变体对账三段带预警①④限定 / wrist 融合闭合 / 12 件未引+命名不一致 / S6 归因开放+配置自纠记档）；**主版页与 WujiHand 页双向互链**；LICENSES 复指第五件行（**15 模型行逐行核验无缺失**，M9 教训）；顶层 README 收录行/披露索引/M14 表/预览链接。

【决策点】
1. **R55 四预警执行核验**：①"零差"已限定为 type/origin/axis 且写明限位 32/34 与踝分歧；②wrist 差已查明为 base_link 融合精确闭合+两格式总质量同值；③logo 零修复披露；④网格重叠写明比较范围（上游 37/37、在库 35/35）。
2. **三体对照表**（R55 裁定 4③）：12 行、数字全实测（含手部质量 1.0361/0.7800）——请核验。
3. **N2 备案确认**：本 leg `pipeline/` diff = 新增 config + `s1_fetch.py` 异常打印 4 行（通用鲁棒性，不涉模型特异）。
4. **S6 序列**：9,710 steps/s 入十五点序列第 14——是否接受。
5. **12 件未引件与上游命名不一致**：零修复+逐件披露+下游提示（拷贝时勿误拼左右命名）——请确认处置。

【倾向+理由】
零修复全披露；三体对照表把 M11/M12 建立的变体对账推到"同机型三件对照"层，结论（躯干池共享/手部各异/腕部轻量化共享）全部由 blob 与实测质量支撑；手部变体步速显著慢于主版仅作结构事实记录，不作归因。

【文件路径】
- 模型页：`models/booster_t2_revo2hand/README.md`（三体对照表+披露 5 节）；互链：`models/booster_t2/README.md`、`models/booster_t2_wujihand/README.md`
- SOURCE：`models/booster_t2_revo2hand/SOURCE.md`（R55 已批+四预警在案）；LICENSES.md 复指行
- 报告：`models/booster_t2_revo2hand/reports/`；截图 `images/preview-booster_t2_revo2hand-v1.png`
- pipeline：`pipeline/configs/booster_t2_revo2hand.json`（新增）+ `pipeline/s1_fetch.py`（异常打印 4 行，N2）
- 顶层 README：收录行/披露索引/M14 表/预览链接；侦察件 `workspace/m14_recon/`（不入库）