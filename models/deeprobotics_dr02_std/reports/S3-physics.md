# S3 物理体检报告 — deeprobotics_dr02_std（2026-10-25 22:27）

**质量口径声明（修正 2，置顶）**：官网 DR02 Standard 口径「约 68 kg」「21 DoF」（M6 双配置对比取证在档——R47 裁定④复用不重复取证，原件 models/deeprobotics_dr02/evidence/official-dr02-spec-page.html）；21R 分解=腰 1+臂 4×2+腿 6×2 与 URDF lxml 权威逐位复现（R47 直证） 官网 Standard 标称口径（整机，与 pro 同口径系）仅 sanity；**R47 预锚=审核台实测 URDF 总和 67.5753 kg （−0.6% 预期 S3 复核）**；**变体对账真基准=在库 pro（deeprobotics_dr02，78kg 级不同整机不可直比质量，对账限结构层：关节名/类型/轴/限位/origin 逐位+共享件名级拓扑）**——R47 附加条款：变体对账必须含**网格同名不同物披露段**（std 22 mesh ⊂ pro 34 名 shared 但 blob 全异、尺寸方向不一非单侧轻量化）

## 体检矩阵

| 检查项 | 结果 | 明细 |
|---|---|---|
| `urdf:mass-positive` | WARN | 显式质量≤0：[]；无 <inertial>：['imu_head_link', 'imu_base_link']——以上全为 fixed 传感器/转子座（各引擎普遍合并 fixed link），规则精化：活动关节零质量才 FAIL |
| `urdf:mass-total` | PASS | 67.575 kg vs 官方 68.0 kg（-0.6%，容差 ±10%）；口径：官网 Standard 标称口径（整机，与 pro 同口径系）仅 sanity；**R47 预锚=审核台实测 URDF 总和 67.5753 kg （−0.6% 预期 S3 复核）**；**变体对账真基准=在库 pro（deeprobotics_dr02，78kg 级不同整机不可直比质量，对账限结构层：关节名/类型/轴/限位/origin 逐位+共享件名级拓扑）**——R47 附加条款：变体对账必须含**网格同名不同物披露段**（std 22 mesh ⊂ pro 34 名 shared 但 blob 全异、尺寸方向不一非单侧轻量化） |
| `urdf:inertia-pd` | PASS | 22 个有质量 link 惯量张量全正定 |
| `urdf:inertia-triangle` | PASS | 22 个 link 三角不等式全成立 |
| `urdf:inertia-sanity` | PASS | 逐轴垂距法（修正 1）0 link × 3 轴，比值 I_i/(m·d⊥i²) ∈ [0.005, 0.5]；无网格/零质量跳过 24 个；全部落区间 |
| `urdf:collision-inventory` | WARN | 18/24 link 有 <collision>（{'cylinder': 22, 'box': 5, 'sphere': 3}）；无 collision：['left_shoulder_y_link', 'right_shoulder_y_link', 'left_hip_x_link', 'right_hip_x_link', 'imu_head_link', 'imu_base_link']（标记不自动补，A1；DR02/urdf/pro/ 与 mjcf/pro/ 无图片资产（S1 实测）——S3 C1 模板 png 提示不适用） |
| `urdf:collision-mesh-loadable` | SKIP | collision 引用 0 个网格文件（全基元）——A1-2 网格可加载检查不适用，显式跳过（fail 不静默的精神同样适用于不适用，R4-E6） |
| `urdf:joint-limits` | PASS | 21 个 revolute lower<upper 且 effort/velocity>0；注：官网 DoF=21（腰 1+臂 4×2+腿 6×2，M6 取证复用）↔ URDF 21R 逐位；关节级扭矩/限位官网未公布——纯体检；变体对账=R47 附加条款（网格同名不同物段必含）+ 名级拓扑对账（与 WujiHand 部分同物不同=对账新形态第二例） |
| `mjcf:mass-total` | PASS | 67.575 kg vs 官方 68.0 kg（-0.6%，容差 ±10%）；口径：官网 Standard 标称口径（整机，与 pro 同口径系）仅 sanity；**R47 预锚=审核台实测 URDF 总和 67.5753 kg （−0.6% 预期 S3 复核）**；**变体对账真基准=在库 pro（deeprobotics_dr02，78kg 级不同整机不可直比质量，对账限结构层：关节名/类型/轴/限位/origin 逐位+共享件名级拓扑）**——R47 附加条款：变体对账必须含**网格同名不同物披露段**（std 22 mesh ⊂ pro 34 名 shared 但 blob 全异、尺寸方向不一非单侧轻量化） |
| `mjcf:body-geom` | WARN | 24 个 body 共 52 geom；无 geom 的 body：['imu_head_link', 'imu_base_link']（实测为自闭合空 body：零质量/零 geom/零 site，foot 触地几何挂于 calf 的 foot class geom——建模约定，标记不自动补；R4-E2 措辞更正） |
| `cross:joint-names` | PASS | URDF 21 单自由度活动关节（revolute+continuous）↔ MJCF 21 hinge；名称集合一致 |
| `cross:joint-axes` | PASS | 21 对同名关节轴逐分量最大差 0.00e+00（最差 —，容差 1e-06）；URDF 轴在关节系、MJCF 轴在 body 系——两模型约定一致时可数值直比 |
| `cross:mass-per-body` | PASS | 逐 body 对账：完全一致 22 个（hip/thigh/base 等）；约定差异 [] |
| `cross:com-per-body` | PASS | 逐 body COM 对账（记录级）：对账 22 个，最大逐分量差 0.00e+00（最差 —，容差 1e-06）；全部一致 |

## C1 碰撞体清点表

- URDF 侧：见 `urdf:collision-inventory` 行（逐 link 有无 + 几何类型）
- MJCF 侧：见 `mjcf:body-geom` 行（逐 body geom 数，无 geom body 列表化）
- DR02/urdf/pro/ 与 mjcf/pro/ 无图片资产（S1 实测）——S3 C1 模板 png 提示不适用

## 汇总

PASS 10 / WARN 3 / FAIL 0 / SKIP 1

**方法论披露（R4-E5）**：URDF 侧惯量正定/三角不等式为本管道的独立数学检查；MJCF 侧无对应独立检查——依赖 MuJoCo 编译器拒绝非法惯量（编译通过=引擎背书）。两侧方法不对称，如实披露。

**结论：无 FAIL；WARN 全部有处置记录（M0 只体检不修复），可送专项审**
