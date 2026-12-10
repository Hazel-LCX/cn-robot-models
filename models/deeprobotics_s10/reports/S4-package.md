# S4 入库对账报告 — deeprobotics_s10（2026-12-10 16:56）

**物理文件口径（终审 F1 修正）**：入库物理文件 36 = raw 溯源件 36（URDF 引用 17 处 → 网格物理文件 17，引用行 ≠ 文件数） + 质检自产件 0[]；**总 35.2 MB（raw 溯源件 35,183,345 B + 质检自产件 0 B，G1 口径注明）**（不含 reports/evidence/文档）。字节级复制，raw 未动。

**对账即事实（R7-H1 规则）**：凡变更 `models/` 下任何文件（含质检自产件），必重跑本脚本刷新对账——本报告必须始终等于当前磁盘事实。

## 分类汇总

asset 17 · mesh 17 · mjcf 1 · urdf 1

## 检查矩阵

| 检查项 | 结果 | 明细 |
|---|---|---|
| `s4:traceability` | PASS | 36 个 raw 源入库件三锚全过（SHA256 命中 manifest 同路径行 + hash-object 命中上游 ls-tree@pin blob id） |
| `s4:mesh-split-decision` | PASS | URDF 侧 17 处引用 → 17 个物理网格 vs MJCF 侧 17 个，两侧同哈希（同源同内容，STL 同格式）——分目录落位以保持各自引用协议结构（不改官方一字节，保持官方 meshdir/相对引用结构，记录在案） |
| `s4:dae-dir-parity` | SKIP | 本模型 urdf 无 dae/ 与 meshes/ 双目录结构（G1 为 meshes/ 单池），R3-D3 判定不适用 |
| `s4:coverage` | PASS | raw 全量 46（除 .git/manifest）= 根级及中间层 5 + 目标子目录 41；子目录 41 全覆盖 = 入库唯一源 36 + 排除 5（其中 meshes/ 冗余 0）（未覆盖：无）——算式按源件口径平账（F1 教训） |
| `s4:recheck-mjcf` | PASS | 入库后 mjcf/S10.xml 编译通过：nbody=18 ngeom=45 nmesh=17（官方相对引用结构保持） |
| `s4:recheck-urdf` | PASS | 入库后 URDF yourdfpy 解析通过：20 links（relative（./ 前缀）——meshes/ 与 urdf 同目录） |

## 逐文件对账（raw 溯源件 36）

| 入库位置 | 上游路径（raw 相对） | SHA256 | manifest 溯源 |
|---|---|---|---|
| mjcf/S10.xml | deep_robotics_model/S10/mjcf/S10.xml | `863d5b24e3b4…` | ✓ |
| mjcf/meshes/base_link.STL | deep_robotics_model/S10/mjcf/meshes/base_link.STL | `394585c0badd…` | ✓ |
| mjcf/meshes/fl_hipx.STL | deep_robotics_model/S10/mjcf/meshes/fl_hipx.STL | `72d06cc25003…` | ✓ |
| mjcf/meshes/fl_hipy.STL | deep_robotics_model/S10/mjcf/meshes/fl_hipy.STL | `03f98411f2d7…` | ✓ |
| mjcf/meshes/fl_knee.STL | deep_robotics_model/S10/mjcf/meshes/fl_knee.STL | `47d0405e3eb4…` | ✓ |
| mjcf/meshes/fl_wheel.STL | deep_robotics_model/S10/mjcf/meshes/fl_wheel.STL | `ebef6a0bd850…` | ✓ |
| mjcf/meshes/fr_hipx.STL | deep_robotics_model/S10/mjcf/meshes/fr_hipx.STL | `ad314bb25f6d…` | ✓ |
| mjcf/meshes/fr_hipy.STL | deep_robotics_model/S10/mjcf/meshes/fr_hipy.STL | `aa844e64649f…` | ✓ |
| mjcf/meshes/fr_knee.STL | deep_robotics_model/S10/mjcf/meshes/fr_knee.STL | `eeb40a8b0209…` | ✓ |
| mjcf/meshes/fr_wheel.STL | deep_robotics_model/S10/mjcf/meshes/fr_wheel.STL | `3ba672f805fb…` | ✓ |
| mjcf/meshes/hl_hipx.STL | deep_robotics_model/S10/mjcf/meshes/hl_hipx.STL | `e4e0b5e2dbaa…` | ✓ |
| mjcf/meshes/hl_hipy.STL | deep_robotics_model/S10/mjcf/meshes/hl_hipy.STL | `d6649a94ca73…` | ✓ |
| mjcf/meshes/hl_knee.STL | deep_robotics_model/S10/mjcf/meshes/hl_knee.STL | `0d393cc959da…` | ✓ |
| mjcf/meshes/hl_wheel.STL | deep_robotics_model/S10/mjcf/meshes/hl_wheel.STL | `e57e1e80dd23…` | ✓ |
| mjcf/meshes/hr_hipx.STL | deep_robotics_model/S10/mjcf/meshes/hr_hipx.STL | `0258c9823026…` | ✓ |
| mjcf/meshes/hr_hipy.STL | deep_robotics_model/S10/mjcf/meshes/hr_hipy.STL | `312c0795118f…` | ✓ |
| mjcf/meshes/hr_knee.STL | deep_robotics_model/S10/mjcf/meshes/hr_knee.STL | `a27c78d38345…` | ✓ |
| mjcf/meshes/hr_wheel.STL | deep_robotics_model/S10/mjcf/meshes/hr_wheel.STL | `9e74e87e07e1…` | ✓ |
| urdf/S10.urdf | deep_robotics_model/S10/urdf/S10.urdf | `76b78a5192a4…` | ✓ |
| urdf/meshes/base_link.STL | deep_robotics_model/S10/urdf/meshes/base_link.STL | `394585c0badd…` | ✓ |
| urdf/meshes/fl_hipx.STL | deep_robotics_model/S10/urdf/meshes/fl_hipx.STL | `72d06cc25003…` | ✓ |
| urdf/meshes/fl_hipy.STL | deep_robotics_model/S10/urdf/meshes/fl_hipy.STL | `03f98411f2d7…` | ✓ |
| urdf/meshes/fl_knee.STL | deep_robotics_model/S10/urdf/meshes/fl_knee.STL | `47d0405e3eb4…` | ✓ |
| urdf/meshes/fl_wheel.STL | deep_robotics_model/S10/urdf/meshes/fl_wheel.STL | `ebef6a0bd850…` | ✓ |
| urdf/meshes/fr_hipx.STL | deep_robotics_model/S10/urdf/meshes/fr_hipx.STL | `ad314bb25f6d…` | ✓ |
| urdf/meshes/fr_hipy.STL | deep_robotics_model/S10/urdf/meshes/fr_hipy.STL | `aa844e64649f…` | ✓ |
| urdf/meshes/fr_knee.STL | deep_robotics_model/S10/urdf/meshes/fr_knee.STL | `eeb40a8b0209…` | ✓ |
| urdf/meshes/fr_wheel.STL | deep_robotics_model/S10/urdf/meshes/fr_wheel.STL | `3ba672f805fb…` | ✓ |
| urdf/meshes/hl_hipx.STL | deep_robotics_model/S10/urdf/meshes/hl_hipx.STL | `e4e0b5e2dbaa…` | ✓ |
| urdf/meshes/hl_hipy.STL | deep_robotics_model/S10/urdf/meshes/hl_hipy.STL | `d6649a94ca73…` | ✓ |
| urdf/meshes/hl_knee.STL | deep_robotics_model/S10/urdf/meshes/hl_knee.STL | `0d393cc959da…` | ✓ |
| urdf/meshes/hl_wheel.STL | deep_robotics_model/S10/urdf/meshes/hl_wheel.STL | `e57e1e80dd23…` | ✓ |
| urdf/meshes/hr_hipx.STL | deep_robotics_model/S10/urdf/meshes/hr_hipx.STL | `0258c9823026…` | ✓ |
| urdf/meshes/hr_hipy.STL | deep_robotics_model/S10/urdf/meshes/hr_hipy.STL | `312c0795118f…` | ✓ |
| urdf/meshes/hr_knee.STL | deep_robotics_model/S10/urdf/meshes/hr_knee.STL | `a27c78d38345…` | ✓ |
| urdf/meshes/hr_wheel.STL | deep_robotics_model/S10/urdf/meshes/hr_wheel.STL | `9e74e87e07e1…` | ✓ |

## 排除清单（config s4.excluded）

- `deep_robotics_model/S10/usd/S10.usd` — usd 仓级件（R58 裁定 5：usd 5 件 excluded，先例同款）
- `deep_robotics_model/S10/usd/configuration/S10_base.usd` — usd 仓级件（R58 裁定 5：usd 5 件 excluded）
- `deep_robotics_model/S10/usd/configuration/S10_physics.usd` — usd 仓级件（R58 裁定 5：usd 5 件 excluded）
- `deep_robotics_model/S10/usd/configuration/S10_robot.usd` — usd 仓级件（R58 裁定 5：usd 5 件 excluded）
- `deep_robotics_model/S10/usd/configuration/S10_sensor.usd` — usd 仓级件（R58 裁定 5：usd 5 件 excluded）

**结论**：入库完成，可进 S5/S6（FAIL 0 / WARN 0）
