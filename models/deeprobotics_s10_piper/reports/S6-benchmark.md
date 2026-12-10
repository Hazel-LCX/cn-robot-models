# S6 基准报告 — deeprobotics_s10_piper（2026-12-10 14:18）

**场景**：固定 qpos0、纯重力、无控制器（复合体站立初始姿态，测引擎步进吞吐，不掺控制变量）；**R32/R41/R42 纪律：展幅异常先口径核对（连续 vs 重置）+对照实验，归因开放不作断言**；连续口径与十三模型序列同法。**基准对象**：models/ 入库件。

## 基准矩阵

| 指标 | 数值 |
|---|---|
| `mjcf:load-time` | 131.11 ms（5 次中位数；min 128.20 / max 225.71） |
| `mjcf:step-rate` | 73,825 steps/s（10,000 步 × 5 次、预热 100 丢弃；µs/step 中位 13.5；场景：固定 qpos0、纯重力、无控制器（复合体站立初始姿态，测引擎步进吞吐，不掺控制变量）；**R32/R41/R42 纪律：展幅异常先口径核对（连续 vs 重置）+对照实验，归因开放不作断言**；连续口径与十三模型序列同法） |
| `mjcf:stability` | steps/s 展幅 10,815（14.6%，验收 <20%） |
| `urdf:parse-time` | 4.24 ms（5 次中位数）——URDF 无物理引擎，只测加载，如实标注 |

## 机器与版本

platform: Windows 11 · processor: Intel64 Family 6 Model 197 Stepping 2, GenuineIntel · python: 3.14.6 · mujoco: 3.15.0 · yourdfpy: 0.0.60 · note: 数字仅在本机同口径内可比；跨机对比无意义

**一句话结论**：MuJoCo 步进 73,825 steps/s（13.5 µs/step），加载 131.1 ms；URDF 解析 4.2 ms
