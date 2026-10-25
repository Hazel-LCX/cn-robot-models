# S4 入库对账报告 — deeprobotics_dr02_std（2026-10-25 22:28）

**物理文件口径（终审 F1 修正）**：入库物理文件 46 = raw 溯源件 46（URDF 引用 22 处 → 网格物理文件 22，引用行 ≠ 文件数） + 质检自产件 0[]；**总 28.1 MB（raw 溯源件 28,071,926 B + 质检自产件 0 B，G1 口径注明）**（不含 reports/evidence/文档）。字节级复制，raw 未动。

**对账即事实（R7-H1 规则）**：凡变更 `models/` 下任何文件（含质检自产件），必重跑本脚本刷新对账——本报告必须始终等于当前磁盘事实。

## 分类汇总

asset 22 · mesh 22 · mjcf 1 · urdf 1

## 检查矩阵

| 检查项 | 结果 | 明细 |
|---|---|---|
| `s4:traceability` | PASS | 46 个 raw 源入库件三锚全过（SHA256 命中 manifest 同路径行 + hash-object 命中上游 ls-tree@pin blob id） |
| `s4:mesh-split-decision` | PASS | URDF 侧 22 处引用 → 22 个物理网格 vs MJCF 侧 22 个，两侧同哈希（同源同内容，STL 同格式）——分目录落位以保持各自引用协议结构（不改官方一字节，保持官方 meshdir/相对引用结构，记录在案） |
| `s4:dae-dir-parity` | SKIP | 本模型 urdf 无 dae/ 与 meshes/ 双目录结构（G1 为 meshes/ 单池），R3-D3 判定不适用 |
| `s4:coverage` | WARN | raw 全量 133（除 .git/manifest）= 根级及中间层 4 + 目标子目录 129；子目录 129 全覆盖 = 入库唯一源 46 + 排除 3（其中 meshes/ 冗余 0）（未覆盖：['deep_robotics_model/DR02/mjcf/pro/meshes/base_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/body.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/head_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_ankle_x_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_ankle_y_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_elbow_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_hand_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_hip_x_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_hip_y_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_hip_z_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_knee_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_shoulder_x_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_shoulder_y_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_shoulder_z_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_wrist_x_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_wrist_y_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/left_wrist_z_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/neck_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_ankle_x_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_ankle_y_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_elbow_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_hand_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_hip_x_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_hip_y_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_hip_z_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_knee_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_shoulder_x_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_shoulder_y_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_shoulder_z_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_wrist_x_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_wrist_y_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/right_wrist_z_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/waist_x_link.STL', 'deep_robotics_model/DR02/mjcf/pro/meshes/waist_z_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/base_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/body.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/head_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_ankle_x_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_ankle_y_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_elbow_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_hand_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_hip_x_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_hip_y_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_hip_z_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_knee_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_shoulder_x_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_shoulder_y_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_shoulder_z_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_wrist_x_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_wrist_x_link_simplified.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_wrist_y_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/left_wrist_z_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/neck_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_ankle_x_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_ankle_y_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_elbow_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_hand_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_hip_x_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_hip_y_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_hip_z_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_knee_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_shoulder_x_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_shoulder_y_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_shoulder_z_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_wrist_x_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_wrist_x_link_simplified.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_wrist_y_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/right_wrist_z_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/waist_x_link.STL', 'deep_robotics_model/DR02/urdf/pro/meshes/waist_z_link.STL', 'deep_robotics_model/DR02/usd/pro/DR02-pro.usd', 'deep_robotics_model/DR02/usd/pro/configuration/DR02-pro_base.usd', 'deep_robotics_model/DR02/usd/pro/configuration/DR02-pro_physics.usd', 'deep_robotics_model/DR02/usd/pro/configuration/DR02-pro_robot.usd', 'deep_robotics_model/DR02/usd/pro/configuration/DR02-pro_sensor.usd', 'deep_robotics_model/DR02/usd/standard/DR02-std.usd', 'deep_robotics_model/DR02/usd/standard/configuration/DR02-std_base.usd', 'deep_robotics_model/DR02/usd/standard/configuration/DR02-std_physics.usd', 'deep_robotics_model/DR02/usd/standard/configuration/DR02-std_robot.usd', 'deep_robotics_model/DR02/usd/standard/configuration/DR02-std_sensor.usd']）——算式按源件口径平账（F1 教训） |
| `s4:recheck-mjcf` | PASS | 入库后 mjcf/DR02_std.xml 编译通过：nbody=25 ngeom=52 nmesh=22（官方相对引用结构保持） |
| `s4:recheck-urdf` | PASS | 入库后 URDF yourdfpy 解析通过：24 links（relative（./ 前缀）——meshes/ 与 urdf 同目录（分目录形态）） |

## 逐文件对账（raw 溯源件 46）

| 入库位置 | 上游路径（raw 相对） | SHA256 | manifest 溯源 |
|---|---|---|---|
| mjcf/DR02_std.xml | deep_robotics_model/DR02/mjcf/standard/DR02_std.xml | `2c9c277806c3…` | ✓ |
| mjcf/meshes/base_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/base_link.STL | `2a2872dcc3e4…` | ✓ |
| mjcf/meshes/body.STL | deep_robotics_model/DR02/mjcf/standard/meshes/body.STL | `43eae3b0fbc6…` | ✓ |
| mjcf/meshes/left_ankle_x_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/left_ankle_x_link.STL | `7d90e58439e0…` | ✓ |
| mjcf/meshes/left_ankle_y_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/left_ankle_y_link.STL | `f3ca68e869ce…` | ✓ |
| mjcf/meshes/left_elbow_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/left_elbow_link.STL | `ea1e1b76f316…` | ✓ |
| mjcf/meshes/left_hip_x_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/left_hip_x_link.STL | `d94b24044830…` | ✓ |
| mjcf/meshes/left_hip_y_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/left_hip_y_link.STL | `431ab9845408…` | ✓ |
| mjcf/meshes/left_hip_z_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/left_hip_z_link.STL | `49355eb06023…` | ✓ |
| mjcf/meshes/left_knee_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/left_knee_link.STL | `cd43df5bfe3e…` | ✓ |
| mjcf/meshes/left_shoulder_x_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/left_shoulder_x_link.STL | `83452253efd6…` | ✓ |
| mjcf/meshes/left_shoulder_y_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/left_shoulder_y_link.STL | `6f666b3992e5…` | ✓ |
| mjcf/meshes/left_shoulder_z_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/left_shoulder_z_link.STL | `9f96bc9c9eb5…` | ✓ |
| mjcf/meshes/right_ankle_x_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/right_ankle_x_link.STL | `7c45692e99c3…` | ✓ |
| mjcf/meshes/right_ankle_y_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/right_ankle_y_link.STL | `bf85178c4685…` | ✓ |
| mjcf/meshes/right_elbow_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/right_elbow_link.STL | `8934da60ac93…` | ✓ |
| mjcf/meshes/right_hip_x_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/right_hip_x_link.STL | `afc7ee9044de…` | ✓ |
| mjcf/meshes/right_hip_y_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/right_hip_y_link.STL | `6ed1a60156c9…` | ✓ |
| mjcf/meshes/right_hip_z_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/right_hip_z_link.STL | `05f442c8787a…` | ✓ |
| mjcf/meshes/right_knee_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/right_knee_link.STL | `0f96e09dc84c…` | ✓ |
| mjcf/meshes/right_shoulder_x_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/right_shoulder_x_link.STL | `904305cdfd30…` | ✓ |
| mjcf/meshes/right_shoulder_y_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/right_shoulder_y_link.STL | `593ccc37be71…` | ✓ |
| mjcf/meshes/right_shoulder_z_link.STL | deep_robotics_model/DR02/mjcf/standard/meshes/right_shoulder_z_link.STL | `d4bd38248979…` | ✓ |
| urdf/DR02-std.urdf | deep_robotics_model/DR02/urdf/standard/DR02-std.urdf | `258f60f21c8f…` | ✓ |
| urdf/meshes/base_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/base_link.STL | `2a2872dcc3e4…` | ✓ |
| urdf/meshes/body.STL | deep_robotics_model/DR02/urdf/standard/meshes/body.STL | `43eae3b0fbc6…` | ✓ |
| urdf/meshes/left_ankle_x_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/left_ankle_x_link.STL | `7d90e58439e0…` | ✓ |
| urdf/meshes/left_ankle_y_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/left_ankle_y_link.STL | `f3ca68e869ce…` | ✓ |
| urdf/meshes/left_elbow_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/left_elbow_link.STL | `ea1e1b76f316…` | ✓ |
| urdf/meshes/left_hip_x_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/left_hip_x_link.STL | `d94b24044830…` | ✓ |
| urdf/meshes/left_hip_y_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/left_hip_y_link.STL | `431ab9845408…` | ✓ |
| urdf/meshes/left_hip_z_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/left_hip_z_link.STL | `49355eb06023…` | ✓ |
| urdf/meshes/left_knee_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/left_knee_link.STL | `cd43df5bfe3e…` | ✓ |
| urdf/meshes/left_shoulder_x_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/left_shoulder_x_link.STL | `83452253efd6…` | ✓ |
| urdf/meshes/left_shoulder_y_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/left_shoulder_y_link.STL | `6f666b3992e5…` | ✓ |
| urdf/meshes/left_shoulder_z_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/left_shoulder_z_link.STL | `9f96bc9c9eb5…` | ✓ |
| urdf/meshes/right_ankle_x_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/right_ankle_x_link.STL | `7c45692e99c3…` | ✓ |
| urdf/meshes/right_ankle_y_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/right_ankle_y_link.STL | `bf85178c4685…` | ✓ |
| urdf/meshes/right_elbow_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/right_elbow_link.STL | `8934da60ac93…` | ✓ |
| urdf/meshes/right_hip_x_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/right_hip_x_link.STL | `afc7ee9044de…` | ✓ |
| urdf/meshes/right_hip_y_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/right_hip_y_link.STL | `6ed1a60156c9…` | ✓ |
| urdf/meshes/right_hip_z_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/right_hip_z_link.STL | `05f442c8787a…` | ✓ |
| urdf/meshes/right_knee_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/right_knee_link.STL | `0f96e09dc84c…` | ✓ |
| urdf/meshes/right_shoulder_x_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/right_shoulder_x_link.STL | `904305cdfd30…` | ✓ |
| urdf/meshes/right_shoulder_y_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/right_shoulder_y_link.STL | `593ccc37be71…` | ✓ |
| urdf/meshes/right_shoulder_z_link.STL | deep_robotics_model/DR02/urdf/standard/meshes/right_shoulder_z_link.STL | `d4bd38248979…` | ✓ |

## 排除清单（config s4.excluded）

- `deep_robotics_model/DR02/urdf/pro/DR02-pro.urdf` — 在库 pro 主配对（models/deeprobotics_dr02）——R47 裁定④排除（M6 排 standard 的角色互换）
- `deep_robotics_model/DR02/urdf/pro/DR02-pro_fix_joints.urdf` — 锁死变体（M6 已裁不入库随组记录）——R47 裁定④同款
- `deep_robotics_model/DR02/mjcf/pro/DR02_pro.xml` — 在库 pro 主配对 MJCF 侧——R47 裁定④排除

**结论**：入库完成，可进 S5/S6（FAIL 0 / WARN 1）
