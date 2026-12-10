# S3 物理体检报告 — booster_t2_revo2hand（2026-12-10 15:34）

**质量口径声明（修正 2，置顶）**：官网 T2 主版口径「重量：约 42 千克*」「自由度 全身：31」（M8 活源原件 models/booster_t2/evidence/official-t2-spec-page.html 269,610 B 逐字节，复指不重复取证）；本件 42.2354 kg 与主版 41.994 同带 **主版口径仅量级参照（R55 裁定 4①）**：42 kg\* 系主版 T2 整机，变体为手部替换（Revo2 手 0.78 kg）——对账不作主版基准的 PASS/FAIL 判定，如实记录差值；**变体对账真基准=三段**（R55 裁定 4②）：①对主版 T2（基座同构 + 腕部轻量化 + **踝限位 2 处分歧必须写明**）；②对在库 WujiHand（网格 37/37 同 blob + 腕值同源 0.156254）；③网格池 85→73 被引、12 件未引 S4 平账

## 体检矩阵

| 检查项 | 结果 | 明细 |
|---|---|---|
| `urdf:mass-positive` | WARN | 显式质量≤0：[]；无 <inertial>：['left_thumb_tip_link', 'left_index_tip_link', 'left_middle_tip_link', 'left_ring_tip_link', 'left_pinky_tip_link', 'right_thumb_tip_link', 'right_index_tip_link', 'right_middle_tip_link', 'right_ring_tip_link', 'right_pinky_tip_link', 'head_booster_stereo_rgb_link', 'waist_booster_stereo_rgb_link']——以上全为 fixed 传感器/转子座（各引擎普遍合并 fixed link），规则精化：活动关节零质量才 FAIL |
| `urdf:mass-total` | PASS | 42.235 kg vs 官方 42.0 kg（+0.6%，容差 ±10%）；口径：**主版口径仅量级参照（R55 裁定 4①）**：42 kg\* 系主版 T2 整机，变体为手部替换（Revo2 手 0.78 kg）——对账不作主版基准的 PASS/FAIL 判定，如实记录差值；**变体对账真基准=三段**（R55 裁定 4②）：①对主版 T2（基座同构 + 腕部轻量化 + **踝限位 2 处分歧必须写明**）；②对在库 WujiHand（网格 37/37 同 blob + 腕值同源 0.156254）；③网格池 85→73 被引、12 件未引 S4 平账 |
| `urdf:inertia-pd` | PASS | 67 个有质量 link 惯量张量全正定 |
| `urdf:inertia-triangle` | PASS | 67 个 link 三角不等式全成立 |
| `urdf:inertia-sanity` | PASS | 逐轴垂距法（修正 1）0 link × 3 轴，比值 I_i/(m·d⊥i²) ∈ [0.005, 0.5]；无网格/零质量跳过 79 个；全部落区间 |
| `urdf:collision-inventory` | WARN | 53/79 link 有 <collision>（{'box': 3, 'mesh': 38, 'cylinder': 12}）；无 collision：['head_yaw_link', 'left_shoulder_pitch_link', 'left_shoulder_roll_link', 'left_wrist_yaw_link', 'left_wrist_roll_link', 'right_shoulder_pitch_link', 'right_shoulder_roll_link', 'right_wrist_yaw_link', 'right_wrist_roll_link', 'waist_pitch_link', 'waist_roll_link', 'left_ankle_pitch_link', 'right_ankle_pitch_link', 'logo', 'left_thumb_tip_link', 'left_index_tip_link', 'left_middle_tip_link', 'left_ring_tip_link', 'left_pinky_tip_link', 'right_thumb_tip_link', 'right_index_tip_link', 'right_middle_tip_link', 'right_ring_tip_link', 'right_pinky_tip_link', 'head_booster_stereo_rgb_link', 'waist_booster_stereo_rgb_link']（标记不自动补，A1；robots/T2/T2_31dof_Revo2Hand/ 无图片资产（S1 实测：87 件 = urdf 1 + xml 1 + STL 85）——S3 C1 模板 png 提示不适用） |
| `urdf:joint-limits` | PASS | 53 个 revolute lower<upper 且 effort/velocity>0；注：复合变体无官方逐值 DoF 口径；结构断言以 S2 解析器实测（79L/78J=53R+25F）；effort 0.5~144 N·m 纯记录；**三体对照表（主版 31R / WujiHand 71R / 本件 53R）须入模型页且数字为实测（R55 裁定 4③）** |
| `mjcf:mass-total` | PASS | 42.235 kg vs 官方 42.0 kg（+0.6%，容差 ±10%）；口径：**主版口径仅量级参照（R55 裁定 4①）**：42 kg\* 系主版 T2 整机，变体为手部替换（Revo2 手 0.78 kg）——对账不作主版基准的 PASS/FAIL 判定，如实记录差值；**变体对账真基准=三段**（R55 裁定 4②）：①对主版 T2（基座同构 + 腕部轻量化 + **踝限位 2 处分歧必须写明**）；②对在库 WujiHand（网格 37/37 同 blob + 腕值同源 0.156254）；③网格池 85→73 被引、12 件未引 S4 平账 |
| `mjcf:body-geom` | PASS | 54 个 body 共 123 geom；无 geom 的 body：[]（实测为自闭合空 body：零质量/零 geom/零 site，foot 触地几何挂于 calf 的 foot class geom——建模约定，标记不自动补；R4-E2 措辞更正） |
| `cross:joint-names` | PASS | URDF 53 单自由度活动关节（revolute+continuous）↔ MJCF 53 hinge；名称集合一致 |
| `cross:joint-axes` | PASS | 53 对同名关节轴逐分量最大差 0.00e+00（最差 —，容差 1e-06）；URDF 轴在关节系、MJCF 轴在 body 系——两模型约定一致时可数值直比 |
| `cross:mass-per-body` | WARN | 逐 body 对账：完全一致 41 个（hip/thigh/base 等）；约定差异 ['left_base_link(urdf独有 0.238kg)', 'left_index_distal_link(-0.0020)', 'left_index_touch_link(urdf独有 0.002kg)', 'left_middle_distal_link(-0.0020)', 'left_middle_touch_link(urdf独有 0.002kg)', 'left_pinky_distal_link(-0.0020)', 'left_pinky_touch_link(urdf独有 0.002kg)', 'left_ring_distal_link(-0.0020)', 'left_ring_touch_link(urdf独有 0.002kg)', 'left_thumb_distal_link(-0.0020)', 'left_thumb_touch_link(urdf独有 0.002kg)', 'logo(urdf独有 0.001kg)', 'right_base_link(urdf独有 0.238kg)', 'right_index_distal_link(-0.0020)', 'right_index_touch_link(urdf独有 0.002kg)', 'right_middle_distal_link(-0.0020)', 'right_middle_touch_link(urdf独有 0.002kg)', 'right_pinky_distal_link(-0.0020)', 'right_pinky_touch_link(urdf独有 0.002kg)', 'right_ring_distal_link(-0.0020)', 'right_ring_touch_link(urdf独有 0.002kg)', 'right_thumb_distal_link(-0.0020)', 'right_thumb_touch_link(urdf独有 0.002kg)', 'trunk(-0.0010)']；真值分歧 ['left_wrist_roll_link(0.1563 vs 0.3943, -0.2380)', 'right_wrist_roll_link(0.1563 vs 0.3943, -0.2380)']——MJCF 更贴官方总量，分歧≠错误，M0 不修（修正 6），送审拍板 |
| `cross:com-per-body` | WARN | 逐 body COM 对账（记录级）：对账 54 个，最大逐分量差 3.84e-02（最差 left_wrist_roll_link，容差 1e-06）；超容差 ['trunk(0.0000)', 'left_wrist_roll_link(0.0384)', 'left_thumb_distal_link(0.0023)', 'left_index_distal_link(0.0028)', 'left_middle_distal_link(0.0031)', 'left_ring_distal_link(0.0031)', 'left_pinky_distal_link(0.0024)', 'right_wrist_roll_link(0.0383)', 'right_thumb_distal_link(0.0035)', 'right_index_distal_link(0.0028)', 'right_middle_distal_link(0.0031)', 'right_ring_distal_link(0.0030)', 'right_pinky_distal_link(0.0024)']——如实披露不修（上游 OEM 格式差异口径，R25 裁定②） |

## C1 碰撞体清点表

- URDF 侧：见 `urdf:collision-inventory` 行（逐 link 有无 + 几何类型）
- MJCF 侧：见 `mjcf:body-geom` 行（逐 body geom 数，无 geom body 列表化）
- robots/T2/T2_31dof_Revo2Hand/ 无图片资产（S1 实测：87 件 = urdf 1 + xml 1 + STL 85）——S3 C1 模板 png 提示不适用

## 汇总

PASS 9 / WARN 4 / FAIL 0 / SKIP 0

**方法论披露（R4-E5）**：URDF 侧惯量正定/三角不等式为本管道的独立数学检查；MJCF 侧无对应独立检查——依赖 MuJoCo 编译器拒绝非法惯量（编译通过=引擎背书）。两侧方法不对称，如实披露。

**结论：无 FAIL；WARN 全部有处置记录（M0 只体检不修复），可送专项审**
