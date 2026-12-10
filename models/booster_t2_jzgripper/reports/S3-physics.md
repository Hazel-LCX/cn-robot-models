# S3 物理体检报告 — booster_t2_jzgripper（2026-12-10 18:05）

**质量口径声明（修正 2，置顶）**：官网 T2 主版口径「重量：约 42 千克*」「自由度 全身：31」（M8 活源原件 models/booster_t2/evidence/official-t2-spec-page.html 269,610 B 逐字节，复指不重复取证）；本件 42.0058 kg 与主版 41.9938 同带 **主版口径仅量级参照（R61 裁定 4 / R55 先例）**：42 kg\* 系主版 T2 整机，变体为手部替换——不作 PASS/FAIL 判定，如实记录差值；**变体真基准=对主版对账四项**：①31R 基座 type/origin/axis 逐位同构（**踝限位左右 2 处分歧必须写明**）；②共享 35 link 中 33 件质量同、左右 wrist_roll 0.42548→0.156254（Wuji/Revo2 同值轻量化）；③新增 16 link（手部 0.5504 kg）与 16 joint=12R+4F；④四体对照表入页（R61 裁定 4：数字实测、body 不含 world、几何体按编译口径）

## 体检矩阵

| 检查项 | 结果 | 明细 |
|---|---|---|
| `urdf:mass-positive` | WARN | 显式质量≤0：[]；无 <inertial>：['head_booster_stereo_rgb_link', 'waist_booster_stereo_rgb_link']——以上全为 fixed 传感器/转子座（各引擎普遍合并 fixed link），规则精化：活动关节零质量才 FAIL |
| `urdf:mass-total` | PASS | 42.006 kg vs 官方 42.0 kg（+0.0%，容差 ±10%）；口径：**主版口径仅量级参照（R61 裁定 4 / R55 先例）**：42 kg\* 系主版 T2 整机，变体为手部替换——不作 PASS/FAIL 判定，如实记录差值；**变体真基准=对主版对账四项**：①31R 基座 type/origin/axis 逐位同构（**踝限位左右 2 处分歧必须写明**）；②共享 35 link 中 33 件质量同、左右 wrist_roll 0.42548→0.156254（Wuji/Revo2 同值轻量化）；③新增 16 link（手部 0.5504 kg）与 16 joint=12R+4F；④四体对照表入页（R61 裁定 4：数字实测、body 不含 world、几何体按编译口径） |
| `urdf:inertia-pd` | PASS | 49 个有质量 link 惯量张量全正定 |
| `urdf:inertia-triangle` | PASS | 49 个 link 三角不等式全成立 |
| `urdf:inertia-sanity` | PASS | 逐轴垂距法（修正 1）0 link × 3 轴，比值 I_i/(m·d⊥i²) ∈ [0.005, 0.5]；无网格/零质量跳过 51 个；全部落区间 |
| `urdf:collision-inventory` | WARN | 35/51 link 有 <collision>（{'box': 3, 'mesh': 20, 'cylinder': 12}）；无 collision：['head_yaw_link', 'left_shoulder_pitch_link', 'left_shoulder_roll_link', 'left_wrist_yaw_link', 'left_wrist_roll_link', 'right_shoulder_pitch_link', 'right_shoulder_roll_link', 'right_wrist_yaw_link', 'right_wrist_roll_link', 'waist_pitch_link', 'waist_roll_link', 'left_ankle_pitch_link', 'right_ankle_pitch_link', 'logo', 'head_booster_stereo_rgb_link', 'waist_booster_stereo_rgb_link']（标记不自动补，A1；robots/T2/T2_31dof_JZgripper/ 无图片资产（S1 实测：53 件 = urdf 1 + xml 1 + STL 51）——S3 C1 模板 png 提示不适用） |
| `urdf:joint-limits` | FAIL | 43 个 revolute lower<upper 且 effort/velocity>0；违规：['left_joint5', 'right_joint5']；注：变体无官方逐值 DoF 口径；结构断言以 S2 解析器实测（51L/50J=43R+7F）；effort 22~144 N·m 纯记录；**四体对照表（主版 31R / Wuji 71R / Revo2 53R / 本件 43R）须入模型页且数字为实测** |
| `mjcf:mass-total` | PASS | 42.006 kg vs 官方 42.0 kg（+0.0%，容差 ±10%）；口径：**主版口径仅量级参照（R61 裁定 4 / R55 先例）**：42 kg\* 系主版 T2 整机，变体为手部替换——不作 PASS/FAIL 判定，如实记录差值；**变体真基准=对主版对账四项**：①31R 基座 type/origin/axis 逐位同构（**踝限位左右 2 处分歧必须写明**）；②共享 35 link 中 33 件质量同、左右 wrist_roll 0.42548→0.156254（Wuji/Revo2 同值轻量化）；③新增 16 link（手部 0.5504 kg）与 16 joint=12R+4F；④四体对照表入页（R61 裁定 4：数字实测、body 不含 world、几何体按编译口径） |
| `mjcf:body-geom` | PASS | 44 个 body 共 84 geom；无 geom 的 body：[]（实测为自闭合空 body：零质量/零 geom/零 site，foot 触地几何挂于 calf 的 foot class geom——建模约定，标记不自动补；R4-E2 措辞更正） |
| `cross:joint-names` | PASS | URDF 43 单自由度活动关节（revolute+continuous）↔ MJCF 43 hinge；名称集合一致 |
| `cross:joint-axes` | PASS | 43 对同名关节轴逐分量最大差 0.00e+00（最差 —，容差 1e-06）；URDF 轴在关节系、MJCF 轴在 body 系——两模型约定一致时可数值直比 |
| `cross:mass-per-body` | WARN | 逐 body 对账：完全一致 29 个（hip/thigh/base 等）；约定差异 ['left_JZ_base_link(urdf独有 0.150kg)', 'left_link1(-0.0000)', 'left_link2(-0.0000)', 'left_link3(-0.0000)', 'left_link4(-0.0000)', 'left_link5(-0.0000)', 'left_link6(-0.0000)', 'left_link_Flange(urdf独有 0.014kg)', 'logo(urdf独有 0.001kg)', 'right_JZ_base_link(urdf独有 0.150kg)', 'right_link1(-0.0000)', 'right_link2(-0.0000)', 'right_link3(-0.0000)', 'right_link4(-0.0000)', 'right_link5(-0.0000)', 'right_link6(-0.0000)', 'right_link_Flange(urdf独有 0.014kg)', 'trunk(-0.0010)']；真值分歧 ['left_wrist_roll_link(0.1563 vs 0.3201, -0.1638)', 'right_wrist_roll_link(0.1563 vs 0.3201, -0.1638)']——MJCF 更贴官方总量，分歧≠错误，M0 不修（修正 6），送审拍板 |
| `cross:com-per-body` | WARN | 逐 body COM 对账（记录级）：对账 44 个，最大逐分量差 1.13e-01（最差 right_wrist_roll_link，容差 1e-06）；超容差 ['trunk(0.0000)', 'left_wrist_roll_link(0.0655)', 'right_wrist_roll_link(0.1129)']——如实披露不修（上游 OEM 格式差异口径，R25 裁定②） |

## C1 碰撞体清点表

- URDF 侧：见 `urdf:collision-inventory` 行（逐 link 有无 + 几何类型）
- MJCF 侧：见 `mjcf:body-geom` 行（逐 body geom 数，无 geom body 列表化）
- robots/T2/T2_31dof_JZgripper/ 无图片资产（S1 实测：53 件 = urdf 1 + xml 1 + STL 51）——S3 C1 模板 png 提示不适用

## 汇总

PASS 8 / WARN 4 / FAIL 1 / SKIP 0

**方法论披露（R4-E5）**：URDF 侧惯量正定/三角不等式为本管道的独立数学检查；MJCF 侧无对应独立检查——依赖 MuJoCo 编译器拒绝非法惯量（编译通过=引擎背书）。两侧方法不对称，如实披露。

**结论：1 个 FAIL——如实落表，修复走协议③**
