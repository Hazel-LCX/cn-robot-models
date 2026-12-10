# S3 物理体检报告 — deeprobotics_s10（2026-12-10 16:56）

**质量口径声明（修正 2，置顶）**：官网原文「整机重量21kg以内（含电池）」「极限速度 >6.8 m/s」（deeprobotics.cn/products/detail/2.html，原件 models/deeprobotics_s10_piper/evidence/official-s10-spec-page.html 146,256 B——R29 脱敏后字节，M13 落档，复指不重复取证） **单侧上限口径（R58 裁定 4(i)+约束①）**：唯一判据 = URDF 总质量 ≤ 21 kg；**不得写成 ±10% 双侧容差通过**；**约束③**：实测 18.99 kg 低于上限约 2.01 kg，差值原因只记录不作推断

## 体检矩阵

| 检查项 | 结果 | 明细 |
|---|---|---|
| `urdf:mass-positive` | WARN | 显式质量≤0：[]；无 <inertial>：['imu_link', 'front_lidar_link', 'back_lidar_link']——以上全为 fixed 传感器/转子座（各引擎普遍合并 fixed link），规则精化：活动关节零质量才 FAIL |
| `urdf:mass-total` | PASS | 18.987 kg ≤ 官方上限 21.0 kg（**单侧上限口径，非 ± 容差双侧验收**；低于上限 2.01 kg）；口径：**单侧上限口径（R58 裁定 4(i)+约束①）**：唯一判据 = URDF 总质量 ≤ 21 kg；**不得写成 ±10% 双侧容差通过**；**约束③**：实测 18.99 kg 低于上限约 2.01 kg，差值原因只记录不作推断 |
| `urdf:inertia-pd` | PASS | 17 个有质量 link 惯量张量全正定 |
| `urdf:inertia-triangle` | PASS | 17 个 link 三角不等式全成立 |
| `urdf:inertia-sanity` | PASS | 逐轴垂距法（修正 1）0 link × 3 轴，比值 I_i/(m·d⊥i²) ∈ [0.005, 0.5]；无网格/零质量跳过 20 个；全部落区间 |
| `urdf:collision-inventory` | WARN | 17/20 link 有 <collision>（{'cylinder': 18, 'box': 9}）；无 collision：['imu_link', 'front_lidar_link', 'back_lidar_link']（标记不自动补，A1；S10/ 无图片资产（S1 实测：41 件 = urdf 1 + xml 1 + STL 34 + usd 5）——S3 C1 模板 png 提示不适用） |
| `urdf:collision-mesh-loadable` | SKIP | collision 引用 0 个网格文件（全基元）——A1-2 网格可加载检查不适用，显式跳过（fail 不静默的精神同样适用于不适用，R4-E6） |
| `urdf:joint-limits` | PASS | 12 个 revolute lower<upper 且 effort/velocity>0；注：官网 S10 页无 DoF 逐部位分解（与 T2 类不同）——结构断言以 S2 解析器实测为准（20L/19J=12R+4C+3F）；关节级扭矩/限位官网未公布逐值——纯体检；effort 14~50 N·m 纯记录 |
| `mjcf:mass-total` | PASS | 18.987 kg ≤ 官方上限 21.0 kg（**单侧上限口径，非 ± 容差双侧验收**；低于上限 2.01 kg）；口径：**单侧上限口径（R58 裁定 4(i)+约束①）**：唯一判据 = URDF 总质量 ≤ 21 kg；**不得写成 ±10% 双侧容差通过**；**约束③**：实测 18.99 kg 低于上限约 2.01 kg，差值原因只记录不作推断 |
| `mjcf:body-geom` | PASS | 17 个 body 共 44 geom；无 geom 的 body：[]（实测为自闭合空 body：零质量/零 geom/零 site，foot 触地几何挂于 calf 的 foot class geom——建模约定，标记不自动补；R4-E2 措辞更正） |
| `cross:joint-names` | PASS | URDF 16 单自由度活动关节（revolute+continuous）↔ MJCF 16 hinge；名称集合一致 |
| `cross:joint-axes` | PASS | 16 对同名关节轴逐分量最大差 0.00e+00（最差 —，容差 1e-06）；URDF 轴在关节系、MJCF 轴在 body 系——两模型约定一致时可数值直比 |
| `cross:mass-per-body` | PASS | 逐 body 对账：完全一致 17 个（hip/thigh/base 等）；约定差异 [] |
| `cross:com-per-body` | PASS | 逐 body COM 对账（记录级）：对账 17 个，最大逐分量差 0.00e+00（最差 —，容差 1e-06）；全部一致 |

## C1 碰撞体清点表

- URDF 侧：见 `urdf:collision-inventory` 行（逐 link 有无 + 几何类型）
- MJCF 侧：见 `mjcf:body-geom` 行（逐 body geom 数，无 geom body 列表化）
- S10/ 无图片资产（S1 实测：41 件 = urdf 1 + xml 1 + STL 34 + usd 5）——S3 C1 模板 png 提示不适用

## 汇总

PASS 11 / WARN 2 / FAIL 0 / SKIP 1

**方法论披露（R4-E5）**：URDF 侧惯量正定/三角不等式为本管道的独立数学检查；MJCF 侧无对应独立检查——依赖 MuJoCo 编译器拒绝非法惯量（编译通过=引擎背书）。两侧方法不对称，如实披露。

**结论：无 FAIL；WARN 全部有处置记录（M0 只体检不修复），可送专项审**
