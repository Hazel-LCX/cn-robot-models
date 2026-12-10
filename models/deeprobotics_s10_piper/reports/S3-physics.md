# S3 物理体检报告 — deeprobotics_s10_piper（2026-12-10 14:34）

**质量口径声明（修正 2，置顶）**：**复合体无官方专属口径（R51 裁定 4 (i)）**：官网 S10 详情页（deeprobotics.cn/products/detail/2.html，原件 evidence/official-s10-spec-page.html 146,256 B=R29 范式脱敏后字节，原 146,257 B−1 B 令牌）写「整机重量21kg以内（含电池）」——**平台上限口径，且两页 Piper 零提及（R51 实证）**；仅作量级参照，不作验收断言 official=None 不虚构（M20_Piper 先例）；披露三点必写（R51 裁定 4）：① 21kg 是**上限口径非标称值**；② 平台 URDF 实测 18.9874 kg；③ 复合体 URDF 23.6574 kg，差值 4.67 kg 为臂段。**预记（R51）：S10 平台日后入库时该官方数是单侧上限（≤21kg），不可按 ± 容差做双侧验收**

## 体检矩阵

| 检查项 | 结果 | 明细 |
|---|---|---|
| `urdf:mass-positive` | WARN | 显式质量≤0：[]；无 <inertial>：['imu_link', 'front_lidar_link', 'back_lidar_link']——以上全为 fixed 传感器/转子座（各引擎普遍合并 fixed link），规则精化：活动关节零质量才 FAIL |
| `urdf:mass-total` | WARN | 官方整机质量基准未取证（复合体无官方专属口径：平台 S10 页有「整机重量 21kg 以内（含电池）」上限口径，非本复合体基准（R51 裁定 4(i)））——总量对比跳过，实测总量 23.657 kg 仅作记录非判据（官方基准缺失不得虚构，R17 检查点同源） |
| `urdf:inertia-pd` | PASS | 27 个有质量 link 惯量张量全正定 |
| `urdf:inertia-triangle` | PASS | 27 个 link 三角不等式全成立 |
| `urdf:inertia-sanity` | PASS | 逐轴垂距法（修正 1）0 link × 3 轴，比值 I_i/(m·d⊥i²) ∈ [0.005, 0.5]；无网格/零质量跳过 30 个；全部落区间 |
| `urdf:collision-inventory` | WARN | 27/30 link 有 <collision>（{'cylinder': 18, 'box': 9, 'mesh': 10}）；无 collision：['imu_link', 'front_lidar_link', 'back_lidar_link']（标记不自动补，A1；S10_Piper/ 无图片资产（S1 实测：62 件 = urdf 1 + xml 1 + STL 54 + usd 6，无 png）——S3 C1 模板 png 提示不适用） |
| `urdf:joint-limits` | PASS | 18 个 revolute lower<upper 且 effort/velocity>0；注：复合体无官方 DoF 逐值口径；结构断言以 S2 解析器实测为准（30L/29J=18R+4C+2P+5F）；关节级扭矩/限位官网 S10 页未见逐值——纯体检；effort 10~100 N·m 纯记录 |
| `mjcf:mass-total` | WARN | 官方整机质量基准未取证（复合体无官方专属口径：平台 S10 页有「整机重量 21kg 以内（含电池）」上限口径，非本复合体基准（R51 裁定 4(i)））——总量对比跳过，实测总量 23.657 kg 仅作记录非判据（官方基准缺失不得虚构，R17 检查点同源） |
| `mjcf:body-geom` | WARN | 30 个 body 共 64 geom；无 geom 的 body：['imu_link', 'front_lidar_link', 'back_lidar_link']（实测为自闭合空 body：零质量/零 geom/零 site，foot 触地几何挂于 calf 的 foot class geom——建模约定，标记不自动补；R4-E2 措辞更正） |
| `cross:joint-names` | PASS | URDF 22 单自由度活动关节（revolute+continuous）↔ MJCF 22 hinge；名称集合一致 |
| `cross:joint-axes` | PASS | 22 对同名关节轴逐分量最大差 0.00e+00（最差 —，容差 1e-06）；URDF 轴在关节系、MJCF 轴在 body 系——两模型约定一致时可数值直比 |
| `cross:mass-per-body` | PASS | 逐 body 对账：完全一致 27 个（hip/thigh/base 等）；约定差异 [] |
| `cross:com-per-body` | PASS | 逐 body COM 对账（记录级）：对账 27 个，最大逐分量差 4.77e-09（最差 link2，容差 1e-06）；全部一致 |

## C1 碰撞体清点表

- URDF 侧：见 `urdf:collision-inventory` 行（逐 link 有无 + 几何类型）
- MJCF 侧：见 `mjcf:body-geom` 行（逐 body geom 数，无 geom body 列表化）
- S10_Piper/ 无图片资产（S1 实测：62 件 = urdf 1 + xml 1 + STL 54 + usd 6，无 png）——S3 C1 模板 png 提示不适用

## 汇总

PASS 8 / WARN 5 / FAIL 0 / SKIP 0

**方法论披露（R4-E5）**：URDF 侧惯量正定/三角不等式为本管道的独立数学检查；MJCF 侧无对应独立检查——依赖 MuJoCo 编译器拒绝非法惯量（编译通过=引擎背书）。两侧方法不对称，如实披露。

**结论：无 FAIL；WARN 全部有处置记录（M0 只体检不修复），可送专项审**
