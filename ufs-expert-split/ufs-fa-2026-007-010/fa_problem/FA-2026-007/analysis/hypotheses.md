# FA-2026-007 假设与排除项

状态取值：`未评估`、`弱支持`、`候选`、`已排除`、`已验证`。报告中「疑似」「可能」「怀疑」「分析认为」只落到 `候选` 或 `弱支持`。

| Hypothesis ID | 假设 | 支持证据 | 反证/排除证据 | 未完成验证 | 当前状态 |
|---|---|---|---|---|---|
| H01 | 现象一（TLC Block UECC / Read Disturb）：卡读卡器压力测试流程中 Read Refresh 未由 read retry 触发，其他 page 的读干扰累积，出现 UECC（Read Disturb） | E005（Read Refresh 前提为 read retry 与 read count 超阈值）、E006（host 读取 page 未 read retry，其他 page 出现 UECC）、E007（background scan 可覆盖但 host 不 idle）、E008（解决方向：依赖 read count 触发 Read Refresh） | 无直接反证；报告未提供修复前/后的 UECC 计数对比 | 修复后（依赖 read count 触发 Read Refresh）的复测数据；read count 阈值设定依据；其他 page 的 UECC 计数与读干扰量的对应关系 | 候选 |
| H02 | 现象二（Table1 UECC / Over Program）：G.C. Read Source Block UECC 流程中 FTL 调用 CTL QReadWrite Mode 传入错误参数，导致读操作被改成写操作，发生 T1 double program | E009（报告根因描述）、E004（失效流程中 Step2→Step4 的先后关系） | 无直接反证；报告未给出 CTL 侧行为记录或寄存器/日志 | QReadWrite Mode 的错误值与正确值；修复后的复测数据；T1 double program 的介质层证据（如 program 次数/阈值记录） | 候选 |
| H03 | Background scan 能够覆盖现象一，但因 host（卡读卡器）不进入 idle 而未能执行 | E007（原文 "Background scan could cover this issue, but the host(card reader) did not idle"） | 无直接反证；报告未提供 background scan 实际覆盖该问题的实测数据，原文用 could（可能性表述） | 在会进入 idle 的 host 上验证 background scan 是否消除 UECC（Read Disturb） | 弱支持 |
| H04 | 现象一由 host 对同一 page 反复 read retry 触发（即 read retry 触发路径） | 无 | E006：卡读卡器压力测试流程中 host 读取的 page 没有 read retry | 无（该方向已被本流程的观察否定） | 已排除（适用范围限卡读卡器压力测试流程） |
| H05 | 85°C Burn-in（≤500 小时）的环境/温度应力是 Read Disturb 的直接诱因 | 无（报告仅把 Burn-in 列为复现流程条件，未做因果论证） | 无 | 无 Burn-in 对照组实验；介质退化与温度相关性分析 | 未评估 |
| H06 | 失效由 NAND 介质退化或样品自身 bad block 分布异常引起，而非 FW 触发机制 | 无 | 无（报告未提供介质分析、对照样品或 bad block 分布数据） | 失效卡与正常卡的介质分析；bad block 分布与规格对照；同批次对照样品 | 未评估 |

## 说明

- H01、H02 为原报告主张的根因方向（p4、p5）。报告**未提供任何修复后的复测或验证记录**，因此只能落到 `候选`，不能升级为 `已验证`（不满足「修复、参数变更或对照实验使问题消失，并有验证记录」这一条件）。
- H04 为报告通过 p4 的流程观察可明确否定的机制，属报告已排除项；排除范围仅限本案例的卡读卡器压力测试流程，不得外推为「read retry 不会引发 Read Disturb」。
- H03 保持 `弱支持`：报告原文为 "could cover"，且未提供 background scan 覆盖该问题的实测数据。
- H05、H06 为报告未评估的替代假设，状态 `未评估`，**不代表已被排除**；报告全文没有出现「排除 / ruled out」类表述，除 H04 外本表不含其他 `已排除` 行。
- 报告未给出 Read Refresh 的 read count 阈值、read retry 阈值与 QReadWrite Mode 的取值，H01/H02 的机制细节在现有证据下无法复算。
- 现象一与现象二是否同源（是否都由同一批样品的同一应力条件触发）报告未建立关联，两者保持为独立候选。