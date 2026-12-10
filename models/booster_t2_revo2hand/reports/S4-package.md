# S4 入库对账报告 — booster_t2_revo2hand（2026-12-10 15:18）

**物理文件口径（终审 F1 修正）**：入库物理文件 148 = raw 溯源件 148（URDF 引用 108 处 → 网格物理文件 73，引用行 ≠ 文件数） + 质检自产件 0[]；**总 125.6 MB（raw 溯源件 125,626,268 B + 质检自产件 0 B，G1 口径注明）**（不含 reports/evidence/文档）。字节级复制，raw 未动。

**对账即事实（R7-H1 规则）**：凡变更 `models/` 下任何文件（含质检自产件），必重跑本脚本刷新对账——本报告必须始终等于当前磁盘事实。

## 分类汇总

asset 73 · mesh 73 · mjcf 1 · urdf 1

## 检查矩阵

| 检查项 | 结果 | 明细 |
|---|---|---|
| `s4:traceability` | PASS | 148 个 raw 源入库件三锚全过（SHA256 命中 manifest 同路径行 + hash-object 命中上游 ls-tree@pin blob id） |
| `s4:mesh-split-decision` | PASS | URDF 侧 108 处引用 → 73 个物理网格 vs MJCF 侧 73 个，两侧同哈希（同源同内容，STL 同格式）——分目录落位以保持各自引用协议结构（不改官方一字节，保持官方 meshdir/相对引用结构，记录在案） |
| `s4:dae-dir-parity` | SKIP | 本模型 urdf 无 dae/ 与 meshes/ 双目录结构（G1 为 meshes/ 单池），R3-D3 判定不适用 |
| `s4:coverage` | WARN | raw 全量 92（除 .git/manifest）= 根级及中间层 5 + 目标子目录 87；子目录 87 全覆盖 = 入库唯一源 75；物理落位 148 件（73 件为双侧同源网格重复落位，同源同内容、两侧引用协议各自独立目录） + 排除 0（其中 meshes/ 冗余 0）（未覆盖：['booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_index_tip_link.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_middle_tip_link.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_pinky_tip_link.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ring_tip_link.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_tip_link.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_wrist_roll_link_collision.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_index_tip.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_middle_tip.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_pinky_tip.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ring_tip.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_tip.STL', 'booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_wrist_roll_link_collision.STL']）——算式按源件口径平账（F1 教训） |
| `s4:recheck-mjcf` | PASS | 入库后 mjcf/T2_31dof_Revo2Hand.xml 编译通过：nbody=55 ngeom=124 nmesh=73（官方相对引用结构保持） |
| `s4:recheck-urdf` | PASS | 入库后 URDF yourdfpy 解析通过：79 links（relative（meshes/ 前缀）——meshes/ 与 urdf 同目录） |

## 逐文件对账（raw 溯源件 148）

| 入库位置 | 上游路径（raw 相对） | SHA256 | manifest 溯源 |
|---|---|---|---|
| mjcf/T2_31dof_Revo2Hand.xml | booster_assets/robots/T2/T2_31dof_Revo2Hand/T2_31dof_Revo2Hand.xml | `7ccd2985ddc7…` | ✓ |
| mjcf/meshes/head_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/head_pitch_link.STL | `f1f59dab47d9…` | ✓ |
| mjcf/meshes/head_pitch_link_collision.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/head_pitch_link_collision.STL | `3ee342ea15b2…` | ✓ |
| mjcf/meshes/head_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/head_yaw_link.STL | `82837cb3b7d1…` | ✓ |
| mjcf/meshes/left_ankle_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ankle_pitch_link.STL | `68e0ea886e54…` | ✓ |
| mjcf/meshes/left_ankle_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ankle_roll_link.STL | `feeb92e5ff35…` | ✓ |
| mjcf/meshes/left_base_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_base_link.STL | `340401f796bb…` | ✓ |
| mjcf/meshes/left_base_visual_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_base_visual_link.STL | `d9d2558da836…` | ✓ |
| mjcf/meshes/left_elbow_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_elbow_pitch_link.STL | `7a629fe2ce05…` | ✓ |
| mjcf/meshes/left_elbow_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_elbow_yaw_link.STL | `35afa050a21f…` | ✓ |
| mjcf/meshes/left_hip_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_hip_pitch_link.STL | `75e86c93f4f3…` | ✓ |
| mjcf/meshes/left_hip_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_hip_roll_link.STL | `a712069ff473…` | ✓ |
| mjcf/meshes/left_hip_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_hip_yaw_link.STL | `1a48820e718a…` | ✓ |
| mjcf/meshes/left_index_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_index_distal_link.STL | `634d5c569628…` | ✓ |
| mjcf/meshes/left_index_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_index_proximal_link.STL | `1fed32c1a845…` | ✓ |
| mjcf/meshes/left_index_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_index_touch_link.STL | `821249c18a0c…` | ✓ |
| mjcf/meshes/left_knee_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_knee_pitch_link.STL | `ee66d048f415…` | ✓ |
| mjcf/meshes/left_middle_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_middle_distal_link.STL | `e0ff6f648bbb…` | ✓ |
| mjcf/meshes/left_middle_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_middle_proximal_link.STL | `50122ebf6e75…` | ✓ |
| mjcf/meshes/left_middle_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_middle_touch_link.STL | `c91b30341a81…` | ✓ |
| mjcf/meshes/left_pinky_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_pinky_distal_link.STL | `d52822897dcc…` | ✓ |
| mjcf/meshes/left_pinky_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_pinky_proximal_link.STL | `9f1408568638…` | ✓ |
| mjcf/meshes/left_pinky_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_pinky_touch_link.STL | `850ad4ad9daf…` | ✓ |
| mjcf/meshes/left_ring_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ring_distal_link.STL | `c59b62ef04c9…` | ✓ |
| mjcf/meshes/left_ring_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ring_proximal_link.STL | `77220c07d5bb…` | ✓ |
| mjcf/meshes/left_ring_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ring_touch_link.STL | `c2fb7d2c4fb0…` | ✓ |
| mjcf/meshes/left_shoulder_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_shoulder_pitch_link.STL | `37a19783477a…` | ✓ |
| mjcf/meshes/left_shoulder_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_shoulder_roll_link.STL | `d10c4f38c0fd…` | ✓ |
| mjcf/meshes/left_thumb_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_distal_link.STL | `99300669452d…` | ✓ |
| mjcf/meshes/left_thumb_metacarpal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_metacarpal_link.STL | `415a75193e77…` | ✓ |
| mjcf/meshes/left_thumb_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_proximal_link.STL | `ccffe779ed68…` | ✓ |
| mjcf/meshes/left_thumb_proximal_visual_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_proximal_visual_link.STL | `bcd5279fb8a4…` | ✓ |
| mjcf/meshes/left_thumb_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_touch_link.STL | `e31a6aa8faf2…` | ✓ |
| mjcf/meshes/left_wrist_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_wrist_pitch_link.STL | `85085ba79d4c…` | ✓ |
| mjcf/meshes/left_wrist_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_wrist_roll_link.STL | `ea4e1ad6f296…` | ✓ |
| mjcf/meshes/left_wrist_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_wrist_yaw_link.STL | `bfc1d2685458…` | ✓ |
| mjcf/meshes/logo.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/logo.STL | `58edab292a58…` | ✓ |
| mjcf/meshes/right_ankle_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ankle_pitch_link.STL | `c65638beb7e0…` | ✓ |
| mjcf/meshes/right_ankle_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ankle_roll_link.STL | `a61e8f7879fd…` | ✓ |
| mjcf/meshes/right_base_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_base_link.STL | `2754b59a9132…` | ✓ |
| mjcf/meshes/right_base_visual_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_base_visual_link.STL | `7357830cda11…` | ✓ |
| mjcf/meshes/right_elbow_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_elbow_pitch_link.STL | `1d8d06a76e0f…` | ✓ |
| mjcf/meshes/right_elbow_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_elbow_yaw_link.STL | `d6600efeefb0…` | ✓ |
| mjcf/meshes/right_hip_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_hip_pitch_link.STL | `9ba846267032…` | ✓ |
| mjcf/meshes/right_hip_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_hip_roll_link.STL | `1aacf29649c0…` | ✓ |
| mjcf/meshes/right_hip_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_hip_yaw_link.STL | `5bfda02be110…` | ✓ |
| mjcf/meshes/right_index_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_index_distal_link.STL | `44d4b12f55e8…` | ✓ |
| mjcf/meshes/right_index_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_index_proximal_link.STL | `94fdff414f1c…` | ✓ |
| mjcf/meshes/right_index_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_index_touch_link.STL | `a7f7b054539a…` | ✓ |
| mjcf/meshes/right_knee_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_knee_pitch_link.STL | `a04304cce3fe…` | ✓ |
| mjcf/meshes/right_middle_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_middle_distal_link.STL | `8f11ee9addab…` | ✓ |
| mjcf/meshes/right_middle_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_middle_proximal_link.STL | `56d9f019bad0…` | ✓ |
| mjcf/meshes/right_middle_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_middle_touch_link.STL | `1fdd83c56c7e…` | ✓ |
| mjcf/meshes/right_pinky_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_pinky_distal_link.STL | `14c25fb57059…` | ✓ |
| mjcf/meshes/right_pinky_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_pinky_proximal_link.STL | `1a4ba525880e…` | ✓ |
| mjcf/meshes/right_pinky_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_pinky_touch_link.STL | `96ed79604663…` | ✓ |
| mjcf/meshes/right_ring_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ring_distal_link.STL | `40acf67de96d…` | ✓ |
| mjcf/meshes/right_ring_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ring_proximal_link.STL | `89c64252e891…` | ✓ |
| mjcf/meshes/right_ring_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ring_touch_link.STL | `f9c0ac36994b…` | ✓ |
| mjcf/meshes/right_shoulder_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_shoulder_pitch_link.STL | `0e4ca045ba6d…` | ✓ |
| mjcf/meshes/right_shoulder_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_shoulder_roll_link.STL | `0c3b6f453e93…` | ✓ |
| mjcf/meshes/right_thumb_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_distal_link.STL | `f489da4e4793…` | ✓ |
| mjcf/meshes/right_thumb_metacarpal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_metacarpal_link.STL | `15464fa122dd…` | ✓ |
| mjcf/meshes/right_thumb_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_proximal_link.STL | `17d6f8575ffd…` | ✓ |
| mjcf/meshes/right_thumb_proximal_visual_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_proximal_visual_link.STL | `0c415499f0b2…` | ✓ |
| mjcf/meshes/right_thumb_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_touch_link.STL | `184c29c27b46…` | ✓ |
| mjcf/meshes/right_wrist_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_wrist_pitch_link.STL | `25538e72b962…` | ✓ |
| mjcf/meshes/right_wrist_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_wrist_roll_link.STL | `e48d25ea4be3…` | ✓ |
| mjcf/meshes/right_wrist_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_wrist_yaw_link.STL | `2b6ce1d4710e…` | ✓ |
| mjcf/meshes/trunk.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/trunk.STL | `52afacf37b33…` | ✓ |
| mjcf/meshes/waist_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/waist_pitch_link.STL | `ba2d7dd2d4c8…` | ✓ |
| mjcf/meshes/waist_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/waist_roll_link.STL | `2196475c282f…` | ✓ |
| mjcf/meshes/waist_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/waist_yaw_link.STL | `c0950ebf894f…` | ✓ |
| mjcf/meshes/waist_yaw_link_collision.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/waist_yaw_link_collision.STL | `3767612763d5…` | ✓ |
| urdf/T2_31dof_Revo2Hand.urdf | booster_assets/robots/T2/T2_31dof_Revo2Hand/T2_31dof_Revo2Hand.urdf | `efe23f9b4ddf…` | ✓ |
| urdf/meshes/head_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/head_pitch_link.STL | `f1f59dab47d9…` | ✓ |
| urdf/meshes/head_pitch_link_collision.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/head_pitch_link_collision.STL | `3ee342ea15b2…` | ✓ |
| urdf/meshes/head_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/head_yaw_link.STL | `82837cb3b7d1…` | ✓ |
| urdf/meshes/left_ankle_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ankle_pitch_link.STL | `68e0ea886e54…` | ✓ |
| urdf/meshes/left_ankle_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ankle_roll_link.STL | `feeb92e5ff35…` | ✓ |
| urdf/meshes/left_base_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_base_link.STL | `340401f796bb…` | ✓ |
| urdf/meshes/left_base_visual_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_base_visual_link.STL | `d9d2558da836…` | ✓ |
| urdf/meshes/left_elbow_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_elbow_pitch_link.STL | `7a629fe2ce05…` | ✓ |
| urdf/meshes/left_elbow_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_elbow_yaw_link.STL | `35afa050a21f…` | ✓ |
| urdf/meshes/left_hip_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_hip_pitch_link.STL | `75e86c93f4f3…` | ✓ |
| urdf/meshes/left_hip_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_hip_roll_link.STL | `a712069ff473…` | ✓ |
| urdf/meshes/left_hip_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_hip_yaw_link.STL | `1a48820e718a…` | ✓ |
| urdf/meshes/left_index_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_index_distal_link.STL | `634d5c569628…` | ✓ |
| urdf/meshes/left_index_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_index_proximal_link.STL | `1fed32c1a845…` | ✓ |
| urdf/meshes/left_index_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_index_touch_link.STL | `821249c18a0c…` | ✓ |
| urdf/meshes/left_knee_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_knee_pitch_link.STL | `ee66d048f415…` | ✓ |
| urdf/meshes/left_middle_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_middle_distal_link.STL | `e0ff6f648bbb…` | ✓ |
| urdf/meshes/left_middle_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_middle_proximal_link.STL | `50122ebf6e75…` | ✓ |
| urdf/meshes/left_middle_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_middle_touch_link.STL | `c91b30341a81…` | ✓ |
| urdf/meshes/left_pinky_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_pinky_distal_link.STL | `d52822897dcc…` | ✓ |
| urdf/meshes/left_pinky_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_pinky_proximal_link.STL | `9f1408568638…` | ✓ |
| urdf/meshes/left_pinky_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_pinky_touch_link.STL | `850ad4ad9daf…` | ✓ |
| urdf/meshes/left_ring_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ring_distal_link.STL | `c59b62ef04c9…` | ✓ |
| urdf/meshes/left_ring_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ring_proximal_link.STL | `77220c07d5bb…` | ✓ |
| urdf/meshes/left_ring_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_ring_touch_link.STL | `c2fb7d2c4fb0…` | ✓ |
| urdf/meshes/left_shoulder_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_shoulder_pitch_link.STL | `37a19783477a…` | ✓ |
| urdf/meshes/left_shoulder_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_shoulder_roll_link.STL | `d10c4f38c0fd…` | ✓ |
| urdf/meshes/left_thumb_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_distal_link.STL | `99300669452d…` | ✓ |
| urdf/meshes/left_thumb_metacarpal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_metacarpal_link.STL | `415a75193e77…` | ✓ |
| urdf/meshes/left_thumb_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_proximal_link.STL | `ccffe779ed68…` | ✓ |
| urdf/meshes/left_thumb_proximal_visual_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_proximal_visual_link.STL | `bcd5279fb8a4…` | ✓ |
| urdf/meshes/left_thumb_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_thumb_touch_link.STL | `e31a6aa8faf2…` | ✓ |
| urdf/meshes/left_wrist_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_wrist_pitch_link.STL | `85085ba79d4c…` | ✓ |
| urdf/meshes/left_wrist_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_wrist_roll_link.STL | `ea4e1ad6f296…` | ✓ |
| urdf/meshes/left_wrist_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/left_wrist_yaw_link.STL | `bfc1d2685458…` | ✓ |
| urdf/meshes/logo.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/logo.STL | `58edab292a58…` | ✓ |
| urdf/meshes/right_ankle_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ankle_pitch_link.STL | `c65638beb7e0…` | ✓ |
| urdf/meshes/right_ankle_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ankle_roll_link.STL | `a61e8f7879fd…` | ✓ |
| urdf/meshes/right_base_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_base_link.STL | `2754b59a9132…` | ✓ |
| urdf/meshes/right_base_visual_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_base_visual_link.STL | `7357830cda11…` | ✓ |
| urdf/meshes/right_elbow_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_elbow_pitch_link.STL | `1d8d06a76e0f…` | ✓ |
| urdf/meshes/right_elbow_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_elbow_yaw_link.STL | `d6600efeefb0…` | ✓ |
| urdf/meshes/right_hip_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_hip_pitch_link.STL | `9ba846267032…` | ✓ |
| urdf/meshes/right_hip_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_hip_roll_link.STL | `1aacf29649c0…` | ✓ |
| urdf/meshes/right_hip_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_hip_yaw_link.STL | `5bfda02be110…` | ✓ |
| urdf/meshes/right_index_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_index_distal_link.STL | `44d4b12f55e8…` | ✓ |
| urdf/meshes/right_index_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_index_proximal_link.STL | `94fdff414f1c…` | ✓ |
| urdf/meshes/right_index_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_index_touch_link.STL | `a7f7b054539a…` | ✓ |
| urdf/meshes/right_knee_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_knee_pitch_link.STL | `a04304cce3fe…` | ✓ |
| urdf/meshes/right_middle_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_middle_distal_link.STL | `8f11ee9addab…` | ✓ |
| urdf/meshes/right_middle_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_middle_proximal_link.STL | `56d9f019bad0…` | ✓ |
| urdf/meshes/right_middle_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_middle_touch_link.STL | `1fdd83c56c7e…` | ✓ |
| urdf/meshes/right_pinky_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_pinky_distal_link.STL | `14c25fb57059…` | ✓ |
| urdf/meshes/right_pinky_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_pinky_proximal_link.STL | `1a4ba525880e…` | ✓ |
| urdf/meshes/right_pinky_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_pinky_touch_link.STL | `96ed79604663…` | ✓ |
| urdf/meshes/right_ring_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ring_distal_link.STL | `40acf67de96d…` | ✓ |
| urdf/meshes/right_ring_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ring_proximal_link.STL | `89c64252e891…` | ✓ |
| urdf/meshes/right_ring_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_ring_touch_link.STL | `f9c0ac36994b…` | ✓ |
| urdf/meshes/right_shoulder_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_shoulder_pitch_link.STL | `0e4ca045ba6d…` | ✓ |
| urdf/meshes/right_shoulder_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_shoulder_roll_link.STL | `0c3b6f453e93…` | ✓ |
| urdf/meshes/right_thumb_distal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_distal_link.STL | `f489da4e4793…` | ✓ |
| urdf/meshes/right_thumb_metacarpal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_metacarpal_link.STL | `15464fa122dd…` | ✓ |
| urdf/meshes/right_thumb_proximal_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_proximal_link.STL | `17d6f8575ffd…` | ✓ |
| urdf/meshes/right_thumb_proximal_visual_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_proximal_visual_link.STL | `0c415499f0b2…` | ✓ |
| urdf/meshes/right_thumb_touch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_thumb_touch_link.STL | `184c29c27b46…` | ✓ |
| urdf/meshes/right_wrist_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_wrist_pitch_link.STL | `25538e72b962…` | ✓ |
| urdf/meshes/right_wrist_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_wrist_roll_link.STL | `e48d25ea4be3…` | ✓ |
| urdf/meshes/right_wrist_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/right_wrist_yaw_link.STL | `2b6ce1d4710e…` | ✓ |
| urdf/meshes/trunk.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/trunk.STL | `52afacf37b33…` | ✓ |
| urdf/meshes/waist_pitch_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/waist_pitch_link.STL | `ba2d7dd2d4c8…` | ✓ |
| urdf/meshes/waist_roll_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/waist_roll_link.STL | `2196475c282f…` | ✓ |
| urdf/meshes/waist_yaw_link.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/waist_yaw_link.STL | `c0950ebf894f…` | ✓ |
| urdf/meshes/waist_yaw_link_collision.STL | booster_assets/robots/T2/T2_31dof_Revo2Hand/meshes/waist_yaw_link_collision.STL | `3767612763d5…` | ✓ |

## 排除清单（config s4.excluded）



**结论**：入库完成，可进 S5/S6（FAIL 0 / WARN 1）
