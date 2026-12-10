# booster_t2_jzgripper — 加速进化 T2 的 JZ 夹爪变体（M16 · 变体矩阵第四件 · 夹爪类首件）

![JZ 夹爪变体预览截图](images/preview-booster_t2_jzgripper-v1.png)

> **谱系与定位（R61 裁定 3）**：本模型 = **T2 主版（31R）的 JZ 夹爪变体**——每侧在 `wrist_roll_link` 之后
> 增加 6R 夹爪段（`JZ_base_link` + `link1–6` + `link_Flange`），**43R = 31 + 12**。
> 与 [主版 T2](../booster_t2/README.md)、[WujiHand](../booster_t2_wujihand/README.md)、[Revo2Hand](../booster_t2_revo2hand/README.md)
> **双向互链**（R44 三条件）；变体矩阵四件齐全（31R / 43R / 53R / 71R），本件为**夹爪类首件**。
> **官方「约 42 千克* / 全身 31」系主版口径，仅作量级参照、不作 PASS/FAIL**（R61 裁定 4）——本件 **42.0058 kg** 与主版 41.9938 kg 同带。
> **包围盒 y [0.000, 1.413]**（与主版、Wuji、Revo2 逐位同值）。

## Provenance（来源与授权）

| 项 | 值 |
|---|---|
| 单仓多机型 | BoosterRobotics/booster_assets @ `12a97516f57469078707afb587a5f84c1cb110d1`（**head = 在库五件同锚**：T1/K1/T2/WujiHand/Revo2Hand；树 494 件零漂移） |
| License | **BSD-3-Clause**（整仓单 license 同仓复指**第六件**：`LICENSE` blob `d7a14af3…`，1,502 B，与在库五件逐字节同物，零新定性——R61 裁定 2）。快照随文件入库：`LICENSE-upstream-booster_assets.txt` |
| 官方性验证 | **A4 同仓链条第六件继承** + **官网主版口径复指**：T2 规格原件已由 M8 落 `../booster_t2/evidence/official-t2-spec-page.html`（269,610 B），本件不重复取证 |
| 入库对账 | **104 物理文件 / 112.8 MB 三锚全过**；`58`（raw 全量，除 .git/manifest）= 根级及中间层 5 + 目标子目录 53；**53 = 2 + 51 STL 全覆盖，未覆盖 0、排除 0**——[S4-package.md](reports/S4-package.md) |
| 配对 | `T2_31dof_JZgripper.urdf`（**51 link / 50 joint = 43 revolute + 7 fixed，无 floating**）↔ `T2_31dof_JZgripper.xml`（**44 body（不含 world）/ 44 joint = 43 hinge + 1 free / 43 actuators**，nq=50、nv=49、ngeom=85、nmesh=51、dt 0.001） |
| 引用协议 | URDF `meshes/` 相对前缀（69 引→51 唯一，18 复用，scale 无）；MJCF meshdir `meshes/`；两种格式网格各 51 件、同名同 blob |

## 使用

**MuJoCo 查看**

```bash
python -m mujoco.viewer --mjcf=models/booster_t2_jzgripper/mjcf/T2_31dof_JZgripper.xml
```

**Python 加载**

```python
import mujoco
model = mujoco.MjModel.from_xml_path("models/booster_t2_jzgripper/mjcf/T2_31dof_JZgripper.xml")
data = mujoco.MjData(model)
mujoco.mj_step(model, data)
```

**在线预览**：仓库根目录跑 `python -m http.server 8130`，打开
`http://127.0.0.1:8130/pipeline/s5_preview/index.html?model=booster_t2_jzgripper`——**43 关节滑条**（43R）可交互；
STL 49 件（visual 引用集）统一中性着色；断网可用（57 资源全本机，外网 0）。

## 质检结论

| 项 | 结果 |
|---|---|
| 格式校验（S2） | **9 PASS / 0 WARN / 1 FAIL**：URDF 51 link/50 joint（根=trunk，无环）、69 引→51 唯一 100% 解析；MJCF 编译 **nbody=45 njnt=44 ngeom=85 nmesh=51 nu=43 nq=50**；**FAIL = `logo` link 与 joint 重名**（变体家族第四件，零修复披露，见披露 3） |
| 物理体检（S3） | **8 PASS / 4 WARN / 1 FAIL**：**42.0058 kg 与主版 41.9938 同带**（官方主版口径仅量级参照）；与主版 **35 同名 link / 34 同名关节**对账（33 质量同 + 腕部轻量化 ×2，踝限位 2 处分歧）；**FAIL = 左右 `joint5` velocity=0**（上游文件声明、原因未查明，只记录不推断，见披露 3）；逐 body 质量 29 完全一致 + 15 项约定/合并差（见披露 2） |
| 双格式入库（S4） | **104 物理文件 / 112.8 MB 三锚全过**；`58 = 5 + 53`、子目录 53 全覆盖、未覆盖 0；两侧 51 网格同哈希；recheck 双过（MJCF 编译 nbody=45/ngeom=85/nmesh=51） |
| 3D 预览（S5） | **43 滑条（43R）**、bbox y [0.000, **1.413**]（与主版逐位同值）；断网 **57 资源全本机、外网 0**；**S5 零改码**；**十六模型基线逐位回归 16/16** |
| 基准（S6） | **12,878 steps/s（77.6 µs/step）——十七点序列第 15**；**展幅 9.7% 一次过**（<20%，重跑 0 次）；加载 269.7 ms；URDF 解析 6.6 ms |
| 报告 | [reports/](reports/)——S1-fetch / S2-validation / S3-physics / S4-package / S6-benchmark |

## ⚠️ 已知分歧披露（质检的一部分，E1）

**本模型未做任何参数修改（零修复纯体检）**。以下如实披露：

### 1 · 官方基准采用"主版量级参照"口径（变体件，R61 裁定 4 / R55 先例）

- 官网「**约 42 千克\***」「全身 **31**」是**主版 T2 整机口径**——变体为手部替换，**无官方专属规格**；
- 本页与报告**不以主版 42 kg 作 PASS/FAIL 判定**，只记录：本件 **42.0058 kg** vs 主版 41.9938 kg（+0.0120 kg）；
- **质量闭合**：主版 41.9938 − 2×0.269226（腕部轻量化）+ 手部 0.5504 = **42.0058 kg**（逐位可复核）。

### 2 · 与主版对账 + 四体对照（变体真基准）

- **基座 31R 同构**：34 个同名关节中 **type / origin / axis 全同**；**限位同 32 个**——左右 `ankle_pitch_joint`
  2 处不同（主版 −0.6458/+0.3316 vs 本件 **−0.8378/+0.5760**），**不得写成"零差"**（R61 预警③）；
- **共享 35 link**：33 件质量相同；**左右 `wrist_roll_link` 0.42548 → 0.156254**（与 Wuji/Revo2 同值的家族轻量化腕）；
- **新增 16 link / 16 joint**（每侧 `JZ_base_link`+`link1–6`+`link_Flange`；12R + 4F），手部合计 **0.5504 kg**；
- **四体对照（R61 裁定 4，全部实测；body 数不含世界坐标系，几何体按编译口径）**：

| 变体 | 关节 | link | 质量 kg | body | ngeom（其中 mesh） | nmesh | S6 步速 |
|---|---|---|---|---|---|---|---|
| 主版 T2 | 31R | 35 | 41.9938 | 32 | 55（37） | 37 | 27,583 |
| **本件 JZ** | **43R（31+12）** | **51** | **42.0058** | **44** | **85（67）** | **51** | **12,878** |
| Revo2Hand | 53R（31+22） | 79 | 42.2354 | 54 | 124（106） | 73 | 9,710 |
| WujiHand | 71R（31+40） | 87 | 42.4915 | 72 | 157（139） | 87 | 4,997 |

- **逐 body 质量对账 15 项差异**：12 项为 MJCF 6 位小数舍入（差 <1e-7 kg）；3 项为合并——躯干并入 `logo`
  （9.7137→9.7147）、左右 `wrist_roll` 在 MJCF 为 **0.320099 = 0.156254 + 0.149857（JZ_base_link） + 0.013989（Flange）**；
  **质量合并能精确解释，但质心不一致**：`wrist_roll` 两格式质心不同——本机实测**左 9.2 cm、右 13.4 cm**
  （MuJoCo 加载 URDF 按 fixed 合并后 vs MJCF 逐 body；MJCF 侧左右互不对称）。**属上游文件自身差异，原因未查明，只记录**
  （R62 必改件 2：原"同源合并"表述作废）。

### 3 · 两个 FAIL 级发现（零修复披露，E1；下游须知）

- **① `logo` 重名（S2 FAIL）**：`logo` 既是 link 名也是 joint 名（0.001 kg 装饰件），变体家族第四件同款遗传
  （M11 先例）；**不修、如实披露**——部分工具链按名称索引时 link/joint 命名空间混用会报歧义。
- **② 左右 `joint5` velocity=0（S3 FAIL，本件新发现）**：URDF 43 个 revolute 中，`left_joint5` / `right_joint5`
  的 `<limit velocity="0">`，其余 10 个手部转动关节为 1——**上游文件如此声明，原因未查明，按"只记录、不推断"处理**
  （R62 小更正 3）；MJCF 中该关节驱动器控制范围 ±100、正常。
  **下游提示**：按 URDF velocity 限幅做速度控制时，joint5 将被禁止运动；MJCF 无 velocity 限位字段，编译与仿真不受影响。
- **碰撞以网格为主**：URDF 35/51 link 有 collision（box 3 / mesh 20 / cylinder 12）；MJCF 编译 **ngeom 85 = mesh 67** + cylinder 12 + box 5 + plane 1
  ——**页面与报告不得写成"以球体为主"**（R61 预警⑤；XML 中 49 个标 `sphere` 的 geom 带 `mesh` 属性，编译后为网格）。

### 4 · 两格式手部耦合声明不同（动作空间取决于工具链是否执行 mimic）

- **URDF 侧 10 个 mimic 关节**：每手 `joint2/3/4/5/6` 全部 `mimic` 到 `joint1`/`joint2`（multiplier ±1）——
  **在执行 mimic 的工具链里，每手仅 1 个自主自由度，有效控制维度 33（31 基座 + 2 手）**；
- **MJCF 侧无 `<equality>` 约束**：**43 个执行器全部独立**，每手 6 DoF；
- **mimic 是 URDF 的可选声明，不少加载器不执行它**（本库预览页即按 **43 个独立滑条**显示）——此时两侧同为 43 维；
- 两侧关节**限位与轴向逐个一致**，差异只在**耦合声明**——**是否"动作空间不可互换"取决于下游工具链是否执行 mimic，
  使用前须确认**（G1「文件名与自由度不符」同族教训；R62 小更正 2 限定）。

### 5 · 网格池与重叠（写明比较范围，R61 预警④）

- **池 51 件全部被引用**（未收 0、池外引用 0）；51 件文件 = **43 个唯一内容 + 8 对左右镜像同哈希**；
- **按内容与在库池比较**：与主版 T2 池相同 **33 件**、与 WujiHand **35 件**、与 Revo2Hand **35 件**；本件独有 **18 件**（每对镜像计 2）。

### 6 · S6 序列位置

- **12,878 steps/s 入十七点序列第 15**（主版 27,583 → 本件 → Revo2 9,710）；夹爪段网格碰撞（67/85）是步速低于主版的主因候选，
  **结构事实记录，不作计数归因**（R52 教训）；展幅 9.7% 一次过、无重跑；跨模型数字仍不可比（M2 定案）。

## 口径与来源注记

- 官网 T2 参数原件**复指**：`../booster_t2/evidence/official-t2-spec-page.html`（269,610 B；本件不重复取证）。
- 上游漂移监控：pin `12a97516`（booster main；S1 对账零漂移，blob-parity 53 件失配 0）。
- **本 leg 管道改动（N2）**：仅新增 `pipeline/configs/booster_t2_jzgripper.json`（`pipeline/` 代码零改动）。
- 侦察件不入库：`workspace/m16_recon/`（booster 树 + JZ/YS 原件）。
- 池：T2 YSgripper（43R，61L/60J，42.0721 kg）、M20S（与在库 M20 有 16 处 effort/限位差异，非重复件，须按变体对账）——每件动前协议②。