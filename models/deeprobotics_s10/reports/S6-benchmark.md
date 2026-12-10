# S6 基准报告 — deeprobotics_s10（2026-12-10 16:57）

**场景**：固定 qpos0、纯重力、无控制器（轮足平台站立初始姿态，测引擎步进吞吐，不掺控制变量）；**R32/R41/R42 纪律：展幅异常先口径核对（连续 vs 重置）+对照实验，归因开放不作断言**；连续口径与十五模型序列同法。**基准对象**：models/ 入库件。

## 基准矩阵

| 指标 | 数值 |
|---|---|
| `mjcf:load-time` | 81.44 ms（5 次中位数；min 80.65 / max 194.86） |
| `mjcf:step-rate` | 44,866 steps/s（10,000 步 × 5 次、预热 100 丢弃；µs/step 中位 22.3；场景：固定 qpos0、纯重力、无控制器（轮足平台站立初始姿态，测引擎步进吞吐，不掺控制变量）；**R32/R41/R42 纪律：展幅异常先口径核对（连续 vs 重置）+对照实验，归因开放不作断言**；连续口径与十五模型序列同法） |
| `mjcf:stability` | steps/s 展幅 9,116（20.3%，验收 <20%） |
| `urdf:parse-time` | 2.74 ms（5 次中位数）——URDF 无物理引擎，只测加载，如实标注 |

## 机器与版本

platform: Windows 11 · processor: Intel64 Family 6 Model 197 Stepping 2, GenuineIntel · python: 3.14.6 · mujoco: 3.15.0 · yourdfpy: 0.0.60 · note: 数字仅在本机同口径内可比；跨机对比无意义

**一句话结论**：MuJoCo 步进 44,866 steps/s（22.3 µs/step），加载 81.4 ms；URDF 解析 2.7 ms
