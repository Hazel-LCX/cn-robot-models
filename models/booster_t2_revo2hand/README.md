# booster_t2_revo2hand — 加速进化 T2 · Revo2Hand 灵巧手变体（M14 · 变体矩阵第三件 · 三体对照首次齐全）

![Revo2Hand 变体预览截图](images/preview-booster_t2_revo2hand-v1.png)

> **变体谱系（R55 裁定 3）**：本模型 = T2 主版（31R）的 **Revo2 灵巧手变体**——变体矩阵**第三件**
> （主版 [booster_t2](../booster_t2/README.md) 31R / [WujiHand](../booster_t2_wujihand/README.md) 71R / **本件 53R**），
> 同一机型三件在本库**首次齐全**（三体对照表见下）。
> **53R = 基座 31（与主版**结构同构**——type/origin/axis 零差，**踝关节限位有 2 处不同**，见披露 2）+ Revo2 手 22**（每手 11 DoF：拇指 3 + 食/中/无名/小指各 2；手部 44 link、合计 **0.78 kg**）。
> **JZ 夹爪变体已入库（M16）**：[booster_t2_jzgripper](../booster_t2_jzgripper/README.md)（43R=31+12；四体对照表见其页）。
> **R62 补充披露**：本件同样存在**手部 mimic 耦合差异**（URDF 10 个 mimic、MJCF 无 equality）与**腕部件质心两格式不一致**（约 4.6 cm）——见披露 6。
> **包围盒 y [0.000, 1.413]**——与主版/WujiHand **逐位同值**（最高点为头部，手部差异不入顶点；身高对账随主版）。

## 三体对照表（R55 裁定 4③：同机型三件首次齐全，数字均为实测）

| 项 | 主版 T2（M8） | WujiHand（M11） | **Revo2Hand（本件）** |
|---|---|---|---|
| 结构 | 35L/34J=31R+3F | 87L/86J=71R+15F | **79L/78J=53R+25F** |
| 手部自由度 | —（无手） | +40（5 指×4 关节×2） | **+22（每手 11：拇指 3+四指各 2）** |
| MJCF（body 数**不含世界坐标系**） | 32 body / nu=31 | 72 body / nu=71 | **54 body / nu=53** |
| URDF 总质量 | 41.994 kg | 42.4915 kg | **42.2354 kg** |
| 手部质量合计 | —（无手） | **1.0361 kg（新增 52 link）** | **0.7800 kg（新增 44 link）** |
| wrist_roll 质量（URDF） | 0.42548 | **0.156254** | **0.156254** |
| 网格池 / 被引 | 37 / 37 | 89 / 87 | **85 / 73（12 未引）** |
| S6 步进 | 27,583 | 4,997 | **9,710** |
| 包围盒 maxY | 1.413 | 1.413 | **1.413** |
| 与主版网格同 blob（**范围：上游池 vs 在库主版目录**；库内对库内为 33 件——多出 2 件是未引用的腕部碰撞网格） | — | 35 件 | **35 件** |
| 与另一手部变体网格同 blob | — | 上游目录间 37/37 | **上游目录间 37/37** |

**三体结论（实测支撑）**：**躯干池共享**（手部变体与主版：上游池对在库目录 35 件同 blob、库内对库内 33 件；两手部变体之间上游目录 37/37 同 blob）、
**手部各异**（Wuji 40 指节 / 1.0361 kg vs Revo2 22 指节 / 0.7800 kg）、**腕部轻量化共享**（两手部变体 wrist_roll
同为 0.156254，主版 0.42548）。

## Provenance（来源与授权）

| 项 | 值 |
|---|---|
| 单仓双源 | BoosterRobotics/booster_assets @ `12a97516f57469078707afb587a5f84c1cb110d1`（`robots/T2/T2_31dof_Revo2Hand/`——与 M4/M7/M8/M11 **同 HEAD 六战零漂移**） |
| License | **BSD-3-Clause**（整仓单 license 同仓复指**第五件**：`LICENSE` blob `d7a14af3…`，1,502 B，与 T1/K1/T2/WujiHand 四件逐字节同物，零新定性——R55 裁定 2）。原文快照随文件入库：`LICENSE-upstream-booster_assets.txt`（sha256 `056db8cc…` 同物）；版权行 `Copyright (c) 2025, BoosterRobotics` |
| 官方性验证 | **A4 同仓链条第五件继承**；官网 T2"末端执行器：默认/夹爪/灵巧手"选项=变体官方背书（M8 活源原件复指，不重复取证）。详见 [SOURCE.md](SOURCE.md) |
| 入库对账 | **148 物理文件 / 125.6 MB，三锚全过**；**87 目录件 = 入库唯一源 75 + 排除 0**；**12 件池内未引**（平账逐件列名，见披露 4）；双侧 73 网格同哈希分目录落位——[S4-package.md](reports/S4-package.md) |
| 配对 | `T2_31dof_Revo2Hand.urdf`（79L/78J=**53R+25F**，无 floating）↔ `T2_31dof_Revo2Hand.xml`（**55 body（MuJoCo nbody，**含世界坐标系**；不含为 54，与三体对照表同口径）/ 54 joint = 1 free + 53 hinge，nu=53 全驱动，nq=60**） |
| 引用协议 | URDF `meshes/` 前缀（扁平池，**无子目录**，与 S10_Piper 的 `meshes/piper/` 不同）；MJCF meshdir `meshes/`；URDF `scale` 属性 0 |

## 使用

**MuJoCo 查看**

```bash
python -m mujoco.viewer --mjcf=models/booster_t2_revo2hand/mjcf/T2_31dof_Revo2Hand.xml
```

**Python 加载**

```python
import mujoco
model = mujoco.MjModel.from_xml_path("models/booster_t2_revo2hand/mjcf/T2_31dof_Revo2Hand.xml")
data = mujoco.MjData(model)
mujoco.mj_step(model, data)
```

**在线预览**：仓库根目录跑 `python -m http.server 8130`，打开
`http://127.0.0.1:8130/pipeline/s5_preview/index.html?model=booster_t2_revo2hand`——**53 关节滑条**可交互；
STL 70 件（visual 引用）统一中性着色；断网可用（78 资源全本机外网 0）。

## 质检结论

| 项 | 结果 |
|---|---|
| 格式校验（S2） | **9 PASS / 1 FAIL / 0 WARN**：URDF 79 link/78 joint（53R+25F；**names-unique FAIL=`logo` 跨集重名——三变体家族遗传，披露 1**）、108 引→73 唯一 100% 解析 + `scale` 0；MJCF 编译 nbody=55/njnt=54/nq=60/**nu=53**（53 hinge 全驱动）；**全角字符 0**（R55 实测） |
| 物理体检（S3） | **9 PASS / 4 WARN / 0 FAIL**；两侧总量 **42.235 kg 同值**（vs 官方 42 kg\* **主版口径仅量级参照**，R55 裁定 4①）；**53 对关节轴逐分量差 0**；逐 body 对账：完全一致 41 个 + 约定差异（手部 tip/touch 融合、logo、trunk）+ **真值分歧 wrist_roll ×2**（见披露 3）；COM 记录级超容差 13 处（同源融合 + trunk） |
| 基准（S6） | MuJoCo 步进 **9,710 steps/s**（103.0 µs/step）、加载 311.5 ms、展幅 11.8% 稳过——**十五点序列第 14**（手部变体几何最密档：ngeom 124；归因见披露 5，不作深断言） |
| 报告 | [reports/](reports/)——S1-fetch / S2-validation / S3-physics / S4-package / S6-benchmark |

## ⚠️ 已知分歧披露（质检的一部分，E1）

**本模型未做任何参数修改（零修复纯体检）**。以下如实披露：

### 1 · FAIL：link 与 joint 跨集重名 `logo`（R55 预警③，三变体家族遗传）

- 与主版 T2（M8 发现）、WujiHand（M11）**同款同位置**：trunk 挂载 0.001 kg 装饰牌，link 与 joint 跨集同名；
  三个变体都有 `logo.STL`——上游同模板生成；
- yourdfpy 与 MuJoCo 双引擎实测可加载（分名字空间容忍），**零修复如实披露**；
- **下游提示**：严格 URDF 校验器可能报错，以 joint 名索引动作空间/TF 即可避开（M8/M11 同款）。

### 2 · 变体对账三段（R55 裁定 4②，含预警①/④ 限定）

**① 对主版 T2**（"零差"必须带限定，R55 预警①）：
- 同名关节 **34 个**：**type / origin / axis 全同**；**限位只有 32 个相同**——
  **左右 `ankle_pitch` 分歧**：主版 **−0.6458 / +0.3316** vs 本件 **−0.8378 / +0.5760**
  （与 R45 在 WujiHand 发现的分歧同款；官网无限位逐值，无法裁定谁"正确"，零修复披露）；
- 同名 link 35 个：质量相同 33，**差异仅左右 `wrist_roll`**（0.42548 → 0.156254）；**主版独有 link 0**；
  本件独有 44 个全部在手部（合计 0.78 kg）。

**② 对在库 WujiHand**：共同关节 34 个、**限位全部相同**（踝关节限位与本件一致）；`wrist_roll` 质量同为 **0.156254**。

**③ 网格重叠（须写明比较范围，R55 预警④）**：**上游两个变体目录之间同名 37 件、全部同 blob**；
**对本库在库 WujiHand 目录为 35 件同 blob**（差 2 件是 WujiHand 中未被引用、未入库的件）。
三变体唯一 blob 合计 139；本件独有文件名 48 个。

### 3 · wrist_roll 两格式质量差 = fixed 融合精确闭合（R55 预警②，已查明）

- URDF `wrist_roll` **0.156254** vs MJCF 该 body **0.394254**，差 **0.238**——**恰好等于 URDF 独有
  `left_base_link` / `right_base_link` 各 0.238 kg**（手底座 fixed link 在 MJCF 被融合进 wrist_roll）：
  **0.156254 + 0.238 = 0.394254 精确闭合**；
- **两格式总质量同值 42.235 kg**（URDF 与 MJCF 一致）——分歧属 fused-link 口径差，非数据错误；
- 同类还有手部 `tip_link`/`touch_link` 成对融合（URDF 独有 0.002 kg ×10，对应 distal −0.0020 ×10），
  以及 `logo`（0.001）与 `trunk`（−0.0010）约定差——均如实记录，零修复（M0 口径）。

### 4 · 网格池：12 件未引用 + 上游命名不一致（S4 平账逐件）

- 池 85 件 → **73 件被引用**，**12 件未引用**（逐件）：
  `left_{index,middle,pinky,ring,thumb}_tip_link.STL` 5 件、`right_{index,middle,pinky,ring,thumb}_tip.STL` 5 件、
  `left/right_wrist_roll_link_collision.STL` 2 件；
- **上游命名不一致（如实记录）**：左手侧为 `left_*_tip_link.STL`（带 `_link`），**右手侧为 `right_*_tip.STL`（不带 `_link`）**；
  两侧指尖件均未被 URDF 引用（指尖几何随 `touch_link` 计），属备而未用的池内件；
- 本件为**首次出现 12 件量级未引件**的模型（此前最多 2 件，M11/M12），S4 coverage 已逐件列名平账；
  **零修复**（不改上游一字节）。

### 5 · S6 序列位置与碰撞体结构（归因开放）

- MuJoCo 步进 **9,710 steps/s**（103.0 µs/step）为**十五点序列第 14**：结构事实——ngeom **124 = mesh 106 + cylinder 12 + box 5 + plane 1**
  （主版 55 / WujiHand 157）；**原写"collision mesh 引用 38 处"系含 `<default>` 模板的误计（XML 78 处声明 → 实编译网格几何体 106 个），
  R61 审核台发现后更正**（同一口径下 WujiHand 为 mesh 139、主版本件为 37）；
  三变体步速对照（27,583 / 4,997 / **9,710**）与几何密度同向，但**按 R52 教训不作计数归因断言**——
  **跨模型数字不可比（M2 定案）**，序列仅同法同口径记录；展幅 **11.8% 稳过**（<20% 线，无需对照实验）；
- 包围盒 y [0.000, **1.413**] 与主版/WujiHand 逐位同值；预览页头"滑条 53（53R）"为 v11 分解标签；
  **十四模型基线回归 14/14 逐位命中**（0.334/1.323/0.298/1.319/1.180/0.675/1.792/0.955/1.413/1.413/0.937/0.520/1.794/0.769）。

### 6 · R62 补充披露：手部 mimic 耦合与腕部件质心（上游文件差异，只记录）

- **手部 mimic 耦合（与 JZ 夹爪同一类）**：本件 URDF 有 **10 个 mimic**（左右各 5：拇指远节仿近节系数 **1**，
  食/中/无名/小指远节仿近节系数 **1.155**）；MJCF 无 `<equality>`、53 个执行器各自独立。
  **在执行 mimic 的工具链里，手部自主自由度为 43（53 − 10）**；不执行 mimic 的加载器（含本库预览页，53 个独立滑条）则为 53。
  差异只在耦合声明、两侧限位与轴向一致——R62 审核台发现本页原先未载，现补。
- **腕部件质心两格式不一致**：`wrist_roll` 合并质量两格式同为 0.394254 kg，但质心不同——本机实测
  **左 4.63 cm / 右 4.62 cm**（MuJoCo 加载 URDF 按 fixed 合并后 vs MJCF 逐 body）；WujiHand 同类差 **2.27 / 3.17 cm**。
  合并能精确解释质量、解释不了质心：**属上游文件自身差异，原因未查明，只记录不推断**。

## 口径与来源注记

- 官网 T2 参数原件**复指主版页** `../booster_t2/evidence/official-t2-spec-page.html`（269,610 B，M8 活源逐字节）——
  变体不重复取证；"末端执行器：默认/夹爪/灵巧手"为本件官方语义背书。
- 上游漂移监控：pin `12a97516`（S1 对账六战零漂移）。
- 侦察件不入库：`workspace/m14_recon/`（Revo2Hand urdf/xml 原件、脚本）；网格 blob 直算复用 `workspace/m11_recon/booster_tree.json`。
- 配置自纠一处（如实记档）：config 初版沿用 WujiHand 的 `package_root`（误写 `robots/T2/T2_31dof_WujiHand`）
  致 S2 mesh-refs 报 108 处越界；自查修正为 `robots/T2/T2_31dof_Revo2Hand` 后 **9/1**（仅 logo FAIL）——
  **教训：以既有 config 为基生成新件时，凡与变体相关的键（rel/package_root/subdir/mjcf_assets）必须逐个改写并自检**。
- 变体进度（R62 更正）：**JZgripper 已入库（M16/R61）**；**YSgripper 43R 留池**，动前协议②（R55 裁定 3）。