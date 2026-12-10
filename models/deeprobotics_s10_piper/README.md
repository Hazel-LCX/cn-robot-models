# deeprobotics_s10_piper — 云深处 山猫 S10 + Piper 臂复合体（M13 · 移动操作复合体第二例 · 新机型首入）

![S10_Piper 预览截图](images/preview-deeprobotics_s10_piper-v1.png)

> **谱系与定位**：云深处 S10 轮足平台 + Piper 臂 = **移动操作复合体第二例**（首例为
> [M20_Piper](../deeprobotics_m20_piper/README.md)，两件**同臂复合体**：臂段为同一套资产、仅平台不同——见披露 2）；
> **S10 平台本体已入库（M15）**：[deeprobotics_s10](../deeprobotics_s10/README.md)（20L/19J=12R+4C+3F、18.9874 kg）——
> 本件即其复合体（R51 裁定 3(a) 先入复合体、平台后补，R58 已闭合的双向互链；平台段对账见本页披露 2）；
> **上游新机型**（2026-11-25 提交新增 `S10_Piper/`），本库首个"上游新发布即加 config"的机型；
> **包围盒 y [0.000, 0.769]**（轮足零位、轮触地；官网无该复合体身高口径，如实记录不作对账断言）。
> **复合体无官方整机基准**（R51 裁定 4）：平台页「整机重量 21 kg 以内（含电池）」为**上限口径**、仅作量级参照。

## Provenance（来源与授权）

| 项 | 值 |
|---|---|
| 单仓双源 | DeepRoboticsLab/deep_robotics_model @ `d87167d022441480821c5b952781b51ff7521b4c`（**上游新 head**——R49 裁定 4"云深处线一律按新 head 侦察"；`S10_Piper/` 子目录自包含） |
| License | **BSD-3-Clause**（整仓单 license 同仓复指**第七件**：`LICENSE.txt` blob `cdc6c065…`，1,502 B，与 Lite3/M20/DR02/M20_Piper/X30/DR02_std 六件逐字节同物，零新定性）。原文快照随文件入库：`LICENSE-upstream-deep_robotics_model.txt`；版权行 `Copyright (c) 2024, DeepRoboticsLab` |
| 官方性验证 | **A4 同仓链条第七件继承** + **站点自身列页权威查**：`/products`（301 → `index/1.html`，65,676 B）站点链接 `detail/2.html` 且 `data-keys="山猫S10"`；详情页 146,257 B 原件落 `evidence/official-s10-spec-page.html`（**R29 范式脱敏后 146,256 B**，−1 B 为 sessionId 令牌替换；正文口径逐字节保留）。详见 [SOURCE.md](SOURCE.md) |
| 入库对账 | **56 物理文件 / 53.6 MB，三锚全过**；62 目录件 = 入库 56 + **usd 6 件排除**（R51 裁定 5）、未覆盖 0；**双侧 27 网格同哈希分目录落位**（S1 parity 62 件 0 失配）——[S4-package.md](reports/S4-package.md) |
| 配对 | `S10_Piper.urdf`（**30 link / 29 joint = 18R + 4C + 2P + 5F，无 floating**）↔ `S10_Piper.xml`（**nbody=31 / njnt=25 = 22 hinge + 2 slide + 1 free，nu=24 全驱动，nq=31**）——18R=腿 12+臂 joint1–6，4C=四轮，2P=joint7/8（Piper 夹爪升降） |
| 引用协议 | URDF relative `./meshes/`（37 引→27 唯一，10 处复用，scale 0）；MJCF meshdir `meshes/`；**新形态：`meshes/piper/` 网格子目录**（臂段 10 件独立子目录，本库首见，见披露 3） |

## 使用

**MuJoCo 查看**

```bash
python -m mujoco.viewer --mjcf=models/deeprobotics_s10_piper/mjcf/S10_Piper.xml
```

**Python 加载**

```python
import mujoco
model = mujoco.MjModel.from_xml_path("models/deeprobotics_s10_piper/mjcf/S10_Piper.xml")
data = mujoco.MjData(model)
mujoco.mj_step(model, data)
```

**在线预览**：仓库根目录跑 `python -m http.server 8130`，打开
`http://127.0.0.1:8130/pipeline/s5_preview/index.html?model=deeprobotics_s10_piper`——**24 关节滑条**可交互
（18R+4C+2P）；STL 27 件（物理文件）统一中性着色；断网可用（35 资源全本机外网 0）。

## 质检结论

| 项 | 结果 |
|---|---|
| 格式校验（S2） | **10 PASS / 0 WARN / 0 FAIL 全绿**：URDF 30 link/29 joint（根=base_link，无重名）、37 引→27 唯一 100% 解析、27 网格 trimesh 全读通；MJCF 编译 nbody=31/njnt=25/nq=31/**nu=24**（24 驱动=18R+4C+2P 逐一对应）——无 M9 式全角字符缺陷（全角扫描为空） |
| 物理体检（S3） | **8 PASS / 5 WARN / 0 FAIL**；两侧总量 **23.657 kg 同值**（复合体 official=None 不虚构，见披露 1）；**交叉对账 27/27 质量完全一致 + COM 最大差 4.77e-09 + 22 对轴差 0**（复合体内部完全同构）；collision 混合风格（cylinder 18/box 9/**mesh 10**）；**两段对账=R51 条件①（见披露 2）** |
| 基准（S6） | MuJoCo 步进 **73,825 steps/s**（13.5 µs/step）、加载 131.1 ms、展幅 14.6% 稳过——**十四点序列第六**（结构=31 body/64 geom/24 驱动；跨模型不可比 M2 定案） |
| 报告 | [reports/](reports/)——S1-fetch / S2-validation / S3-physics / S4-package / S6-benchmark |

## ⚠️ 已知分歧披露（质检的一部分，E1）

**本模型未做任何参数修改（零修复纯体检）**。以下如实披露：

### 1 · 复合体无官方整机基准（三点披露，R51 裁定 4 执行）

- **官网 S10 页写「整机重量 21 kg 以内（含电池）」，这是上限口径（≤）而非标称值**——不可与实测值做
  ± 容差的双侧验收；页面**全程未提及 Piper**（"复合体无官方专属口径"实证）；
- 平台 URDF 实测 **18.9874 kg**；本复合体 URDF 实测 **23.6574 kg**——差值 **4.67 kg = 臂段**（含夹爪）；
- **预记（R51）**：S10 平台日后入库时，该官方数仍是**单侧上限**，验收须按"≤21 kg"处理而非 ±10% 双侧；
- S3 报告 mass-total 两条 WARN 为"官方基准未取证"的正确形态（不虚构，M20_Piper/T1 先例）。

### 2 · 两段对账（R51 裁定 3① 必做项，本件交付）

- **平台段（vs 上游 S10 平台 @ 同一新 head；该平台已于 M15 入库为 [deeprobotics_s10](../deeprobotics_s10/README.md)）**：平台 20 link/19 joint=12R+4C+3F、总质量 **18.9874 kg**
  （与审核台基准逐位相同）；平台 **19/19 关节**包含于本件且 type/origin/axis/limit **零差异**；
  平台 **20/20 link** 包含且同名质量**零差异**；平台 URDF 引用 **17 件网格**全部在本件池内；
- **臂段（vs 在库 M20_Piper）**：`joint1–joint8` 参数 **8/8 相同**（type/axis/origin/limit/effort）；
  臂 link 共有 9 个（piper_base_link/link1–6/gripper_base/link7/link8），质量 **9/9 相同**；
  **臂网格按内容 10/10 同物**（本件 `meshes/piper/×.STL` ↔ M20 池内 `×.STL` 同 blob——含
  `arm_base_link.STL` 一件：**在库 M20_Piper 的 URDF（2 处引用，挂在 `arm_base_link` link）与
  MJCF（资产 1 处）均引用该件**，sha256 `fd4a3d6d0266` 与本件相同）；
- **总质量对比**：本件 23.6574 vs M20_Piper 39.1614 kg（平台差异主导；两件同臂不同台）；
- **[R52 更正] 本节首版写"网格 9/9 + 本件独有 arm_base_link 1 件"系错误**：**漏检原因（已自验）**—
  两代复合体的臂底座 link 命名不同（S10 为 `piper_base_link`、M20 为 `arm_base_link`），我按 S10 命名建立
  臂 link 名单去 M20 侧取集，`arm_base_link` 不在名单内，故漏计该件；**正确结论为 10/10 同物，R51 结论维持**。
  本页数据已更正，原"以本页数据为准"的并列作废。

### 3 · 新引用形态：`meshes/piper/` 网格子目录（本库首见）

- 本件网格池结构 = `meshes/` 平台 17 件 + **`meshes/piper/` 臂 10 件**（URDF 写 `./meshes/piper/x.STL`，
  MJCF 写 `piper/x.STL`）——此前十三件均为扁平池或分格式池，**子目录形态首次出现**；
- 入库保持官方目录结构不改一字节（S4 双侧 27 网格同哈希、yourdfpy/MuJoCo recheck 双过）；
  **下游提示**：自行拷贝本模型网格时须保留 `piper/` 子目录层级，否则 URDF/MJCF 引用断裂。

### 4 · S3 WARN 细节：3 个无惯量座 + collision 混合风格（mesh 10 处）

- **无惯量 3 link** = `imu_link` / `front_lidar_link` / `back_lidar_link`（fixed 传感器座，家族先例同款）；
  无 collision 同 3 件（标记不自动补）；
- **collision 混合**：cylinder 18 / box 9 / **mesh 10**（臂段用 mesh 碰撞）——DR02 pro 混合风格（2 处 mesh）的
  加强版；MJCF 空 body 3（IMU/双雷达同位，建模约定）。

### 5 · S6 序列位置与测量口径

- MuJoCo 步进 **73,825 steps/s**（13.5 µs/step）为**十四点序列第六**：结构对比——vs pro（110,257）njnt 25 vs 32、
  ngeom 64 vs 70；**vs M20_Piper（93,447）两者关节数/几何数相同（均 njnt 25 / ngeom 64 / nu 24，本件 nbody 31 vs 28）
  而步速差 21%——差异不能由关节数或几何数解释，按 R52 更正 2 改为归因开放、不作断言**；
  **跨模型数字不可比（M2 定案）**，序列仅同法同口径记录；展幅 **14.6% 稳过**（<20% 线，无需对照实验）；
- 包围盒 y [0.000, **0.769**] 为轮足零位（轮触地）；官网无该复合体身高口径——如实记录，不作对账断言；
- 预览页头"滑条 24（18R+4C+2P）"为 v11 分解标签；**十三模型基线回归 13/13 逐位命中**
  （0.334/1.323/0.298/1.319/1.180/0.675/1.792/0.955/1.413/1.413/0.937/0.520/1.794）。

## 口径与来源注记

- 官网 S10 参数原件：`evidence/official-s10-spec-page.html`（**146,256 B**；原始 146,257 B，R29 范式：
  二进制原件 + 唯一 sessionId 令牌替换为 39 字符占位符 → −1 B；正文「整机重量21kg以内」等口径逐字节保留；
  页面另含百度统计站点 ID 属站点常量，不脱敏）。
- 上游漂移监控：pin `d87167d0`（R49 入档漂移后的新 head；S1 对账零漂移）。
- **本 leg 自纠两处（R51 裁定 5 指认，如实记档）**：①送审"唯一源 56=2+54、物理落位 110"自相矛盾 →
  更正为唯一源 29（2+27 唯一网格）/物理 56（2+27×2）/未收 0（S4 实测：56 件三锚、62=56+6）；②送审称
  "原件与网页落 recon"实为内存解析未存盘 → 本件已把详情页原件落 `evidence/`（M6 先例）。
- **R52 更正件四项（审核台指认，本页已改）**：①臂网格同物数 **9/9 → 10/10**（漏检原因已自验：两代臂底座
  link 命名不同，`arm_base_link` 不在我按 S10 命名建的取集名单内；R51 结论维持）；②披露 5 结构对比改为**归因开放**
  （M20_Piper 实测 njnt 25/ngeom 64/nu 24，与本件相同，步速差 21% 不可由计数解释）；③年份笔误
  2025-11-25 → **2026-11-25**；④config `upstream_png` 沿用 M20_Piper 旧备注 → 改为本件（S3 报告已重跑，
  8/5/0 与全部数字不变）。**教训记档：跨模型文件级对账须按两库各自的实体命名取集（不能假定同名同构）**。
- 侦察件不入库：`workspace/m13_recon/`（新 head 树 JSON、S10 平台原件、两段对账脚本）。
- **S10 平台本体已于 M15 入库**：[deeprobotics_s10](../deeprobotics_s10/README.md)（20L/19J=12R+4C+3F、18.9874 kg、官方 21 kg 单侧上限判定）——R51 裁定 3(a)/4 的"平台后补"待办就此闭合；其余候选 T2 Revo2（已于 M14 入库）/YS/M20S(池尾) 维持留池。