# deeprobotics_dr02_std — 云深处 DR02 Standard（M12 · 双变体成对第二件 · 变体对账跨厂商迁移首例）

![DR02 Standard 预览截图](images/preview-deeprobotics_dr02_std-v1.png)

> **变体谱系（R47 条件①）**：本模型 = DR02 Pro 主版（31R，1.8 m 级）的 **Standard 平替变体**（21R，约 68 kg）——
> deep_robotics_model 线**首件变体**/变体矩阵第二件（M6 期"平替整组留后续"经 R47 协议②**正门批准**，
> R44 WujiHand 三条件**跨厂商沿用**：谱系标注+互链/LICENSES 变体件口径行/后续变体留池每件协议②）；
> 主版页见 [deeprobotics_dr02](../deeprobotics_dr02/README.md)（本件与其全量对账见披露 2，**对账新形态第二例**）。
> **21R = 腰 1 + 臂 4×2 + 腿 6×2**（无头/无双腕——与 pro 的头部+三自由度腕为最大结构差）；
> **包围盒 y [0.000, 1.794]**（与 pro 零位 1.792 同带；官网 Standard 身高无独立取证，如实记录不作对账断言）。

## Provenance（来源与授权）

| 项 | 值 |
|---|---|
| 单仓双源 | DeepRoboticsLab/deep_robotics_model @ `530e01a5d2ceb6007f8790f1a7e11ee7389fb981`（`DR02/` 子树整树拉取——与 M5/M6/M9/M10 同 HEAD，DR 仓第六次零漂移） |
| License | **BSD-3-Clause**（整仓单 license 同仓复指：blob `cdc6c065…` 与 Lite3/M20/DR02/M20_Piper/X30 五件**逐字节同物**，R47 三方坐实第六件零新定性）。原文快照随文件入库：`LICENSE-upstream-deep_robotics_model.txt`（与 pro 快照 sha256 逐位同物）；版权行 `Copyright (c) 2024, DeepRoboticsLab`。**变体件口径见 LICENSES.md（R47 条件②）** |
| 官方性验证 | **A4 同仓链条第六件继承**（M2/M5/M6/M9/M10 五件互证沿用）；官网 DR02 页 Standard 口径 68 kg/21 DoF（M6 双配置对比取证在档，R47 裁定④复用不重复取证）。详见 [SOURCE.md](SOURCE.md) |
| 入库对账 | **46 物理文件 / 28.1 MB，三锚全过**（models↔manifest↔上游 blob id）；std 侧 22 网格**双侧同哈希分目录落位**（R47 交叉锚 `b644d524` 实证：urdf/standard 与 mjcf/standard 子树字节同物）；excluded 3 = pro 侧整组（**M6 排 standard 的角色互换**，R47 裁定④）；pro 侧 70 网格+usd 10 件走未覆盖平账——[S4-package.md](reports/S4-package.md) |
| 配对 | `DR02-std.urdf`（**24 link / 23 joint = 21R + 2F，无 floating**——lxml 权威，R47 审核台 ElementTree 独立复现）↔ `DR02_std.xml`（nbody=25/njnt=22/nu=21/nq=28）；**21R 与官网"21"逐位**（腰 1+臂 4×2+腿 6×2） |
| 引用协议 | URDF **relative（`./meshes/` 显式前缀，22 引 → 22 唯一，池 22 件=22 唯一全收零未收，scale 双侧 0）**；MJCF **meshdir 相对引用**（分目录自有池，closure 零改动落位）；变体自包含（S1 整组收 std 侧，**禁复用 pro 网格=R47 预警遵守**） |

## 使用

**MuJoCo 查看**

```bash
python -m mujoco.viewer --mjcf=models/deeprobotics_dr02_std/mjcf/DR02_std.xml
```

**Python 加载**

```python
import mujoco
model = mujoco.MjModel.from_xml_path("models/deeprobotics_dr02_std/mjcf/DR02_std.xml")
data = mujoco.MjData(model)
mujoco.mj_step(model, data)
```

**在线预览**：仓库根目录跑 `python -m http.server 8130`，打开
`http://127.0.0.1:8130/pipeline/s5_preview/index.html?model=deeprobotics_dr02_std`——**21 关节滑条**可交互；
STL 22 件（物理文件）统一中性着色；断网可用（30 资源全本机外网 0）。

## 质检结论

| 项 | 结果 |
|---|---|
| 格式校验（S2） | **10 PASS / 0 WARN / 0 FAIL**：URDF 24 link/23 joint（根=base_link，无重名）、22 引→22 唯一 100% 解析、22 网格 trimesh 全读通；MJCF 编译 nbody=25/njnt=22/nq=28/**nu=21**（21 hinge 全驱动）——全绿无缺陷 |
| 物理体检（S3） | **10 PASS / 3 WARN / 0 FAIL / 1 SKIP**；两侧总量 **67.575 kg 同值 vs 官网 68 kg（−0.6%，R47 预锚逐位命中）**；**交叉对账史上最净：逐 body 质量 22/22 完全一致 + COM 22/22 差 0.00e+00**（变体内 URDF↔MJCF 完全同构）；21 对关节轴逐分量差 0；collision 全基元（cylinder 22/box 5/sphere 3，mesh 0）；**变体对账=披露 2（R47 附加条款披露 1 同步执行）** |
| 基准（S6） | MuJoCo 步进 **158,221 steps/s**（6.3 µs/step）、加载 73.3 ms、展幅 14.3% 稳过——**十三点序列新第一**（超越 pro 110,257 达 44%：njnt 22 vs 32、ngeom 52 vs 70 结构更轻，"几何简单度主导步速"叙事再证） |
| 报告 | [reports/](reports/)——S1-fetch / S2-validation / S3-physics / S4-package / S6-benchmark |

## ⚠️ 已知分歧披露（质检的一部分，E1）

**本模型未做任何参数修改（零修复纯体检）**。以下如实披露：

### 1 · 网格同名不同物（R47 附加条款核心——与主版 pro 的网格零同物）

- **std 22 个 mesh 文件名全部 ⊂ pro 34 唯一名（shared 22 / std-only 0 / pro-only 12），但 blob 全异——
  同名且同物 0 件**；尺寸方向不一（std 更大 4 件/更小 14 件，**非单侧轻量化**；例：base_link 862,134 B vs
  pro 1,745,634 B，body 2,140,734 B vs 6,611,584 B，left_shoulder_z 1,342,484 vs 1,015,884）；
- **双格式交叉锚**：上游 `urdf/standard/meshes` 与 `mjcf/standard/meshes` 子树 sha 同为 `b644d524`——std 两格式
  网格字节同物（22/22 实证），S1 免费交叉锚；S1 遵 R47 禁令整组收 std 侧、零复用 pro 网格；
- **下游影响提示**：pro 与 std 的网格文件**不可互换替换**（同名不同物）；引用几何时必须按变体取件。

### 2 · 变体对账第二例（跨厂商迁移首例）：名级全集子集 + 物理内容重做

- **名级全集子集**：std 关节 23/23、link 24/24、mesh 22/22 **全部为 pro 名集子集**（std 独有 0；
  pro 独有 16 关节 = 头 2+腰 pitch/roll+腕 3×2 共 10 活动关节+6 fixed 挂座，16 link 同源）；
- **物理内容大面积重做**：同名 link **mass 8 处重称**（body 21.337 vs pro 19.456、base_link 8.063 vs 8.079 等，
  方向不一）、**inertial origin 12 处重移**、**waist_z origin z 0.29 vs pro 0.176（11.4 cm 真差异**——standard 单
  自由度腰的轴位设计不同）、shoulder_y origin z 0.2349 vs 0.235（1e-4 舍入差如实记录）；其余同名关节
  type/axis/限位/effort 逐位同；
- 与 WujiHand 例（基座同构+末端 40 指节新增+mesh 部分同物）对照，构成本库变体对账第二形态：
  **同名不同物贯穿结构与网格两层**——"变体≠复制品"的云深处线实证。

### 3 · 官方基准口径（M6 取证复用）与记录项

- 官网 Standard 口径 **68 kg / 21 DoF**（M6 双配置对比取证在档，R47 裁定④复用）：67.575 vs 68 = −0.6%
  （两侧同值；DoF 21R 结构直证）；**官网 Standard 身高/扭矩无逐值基准**——bbox 1.794 与 pro 1.792 零位同带
  仅记录不作对账断言；effort 分布 50~363 N·m（hip/knee 上限 363、ankle 下限 50，纯记录口径）；
- 交叉对账零分歧：逐 body 质量 22/22 + COM 差 0——**变体内 URDF↔MJCF 完全同构**（比 pro 侧 34/34+0 同档）。

### 4 · S3 WARN 细节：IMU 座无惯量 + 全基元碰撞（与 pro 碰撞风格不同）

- **无惯量 2 link** = imu_head/imu_base（fixed IMU 座——传感器座家族先例同款，pro 为 6 座本件 2 座）；
  无 collision 6 link（双肩 y/双髋 x 相邻覆盖约定+IMU ×2）；
- **collision 全基元**（cylinder 22/box 5/sphere 3，mesh 引用 0）——**pro 是本库首个 collision-mesh 混合模型
  （2 处），std 回归全基元**：同仓双变体碰撞风格不同，上游建模演进如实披露；MJCF 空 body 2（IMU 同位，
  建模约定标记不自动补）。

### 5 · S6 序列新第一与跨模型口径

- MuJoCo 步进 **158,221 steps/s**（6.3 µs/step）为**十三点序列新第一**：结构事实 = njnt 22（pro 32）、
  ngeom 52（pro 70）、nbody 25（pro 41）——"几何简单度主导步速"（M6 pro 首提、M2 定案一脉）再证；
  **跨模型数字不可比（M2 定案），序列仅同法同口径记录**；展幅 14.3% 稳过（验收 <20%，无需对照实验）；
- 预览页头"滑条 21（21R）"为 v11 计数标签现成形态（R44 改码窗口产物，本件 S5 零改码）；
  **十二模型基线回归 12/12 逐位命中**（0.334/1.323/0.298/1.319/1.180/0.675/1.792/0.955/1.413/1.413/0.937/0.520
  ——WujiHand 1.413 首次入基线表）。

## 口径与来源注记

- 官网 DR02 参数表原件**复指主版页** `../deeprobotics_dr02/evidence/official-dr02-spec-page.html`
  （sessionId 已脱敏，M6 活源原件）——Standard 口径 68 kg/21 DoF 自该页，不重复取证。
- 上游漂移监控：pin `530e01a5`（DR 仓第六次 S1 对账零漂移）。
- 侦察件不入库：`workspace/m11_recon/`（dr_tree.json、dr02_std.urdf/.xml 原件、dr02_std_vs_pro.py 对账脚本）。
- 后续变体（Revo2Hand/YS/JZgripper/M20S/S10 等）**留池不自动跟进，每件仍走协议②**（R47 条件③）。
