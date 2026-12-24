# FA-2026-007 阶段结论

来源：`downloads/SM2754_BIC5_UnionMem_CardReader_TLC(ReadDisturb)_Table1(OverProgram)_W0803.pdf`（6 页，封面周代号 W0803）

本案例状态：`root-cause-candidate`；根因状态：`candidate`（报告给出根因与解决方案，但**未提供任何修复后的复测或验证记录**）。

## 已确认事实

1. 设备与环境：Device SM2754BB；FW R54M-142474；Sample Bics5 4-Plane DDP 128GB；Platform SM3350 Card Reader（E001，p2）。
2. 测试统计：卡读卡器压力测试 Fail Rate 6/77（6 ÷ 77 ≈ 7.79%，算术一致）（E002，p2）。
3. 复现流程：85°C Burn-in（≤500 小时）→ 室温 Sequence Write All Card → 室温 Stress Read（E002，p2）。
4. 失效现象两项：TLC Block UECC（Read Disturb）与 Table1 UECC（Over Program）（E003，p2）。
5. 失效条件流程（p3，文字条目，无图形流程图）：Step1 Trigger Read Reclaim → Step2 Execute G.C. and Read Source Block UECC → Step3 Handle read command → Step4 Table1 over program（E004，p3）。
6. 现象一相关事实：触发 Read Refresh 的前提是 read retry 与 read count 超过阈值；卡读卡器压力测试流程中 host 读取的 page 没有 read retry，但其他 page 会出现 UECC（Read Disturb）；background scan 可以覆盖该问题，但 host（卡读卡器）不进入 idle（E005~E007，p4）。
7. 现象二相关事实：在 G.C. Read Source Block UECC 流程中，FTL 调用 CTL QReadWrite Mode 时传入错误参数，导致 CTL 出现非预期 FW 行为，读操作被改成写操作，发生 T1 double program（E009，p5）。

## 已排除项及其适用范围

| 排除项 | 依据 | 适用范围（不得外推） |
|---|---|---|
| 现象一由 host 对同一 page 反复 read retry 触发 | 卡读卡器压力测试流程中 host 读取的 page 没有 read retry（E006，p4） | 仅限本案例的卡读卡器压力测试流程；不表示 read retry 在其他流程下不会引发 Read Disturb |

除上表一项外，报告**没有**给出其他排除性结论，也没有出现「未发现异常」类表述；报告未提供 X-ray / SAT / Decap / 介质分析等可支持排除的检测证据。

## 根因候选

| 候选 | 描述 | 证据 | 状态 |
|---|---|---|---|
| H01 | 现象一（TLC Block UECC / Read Disturb）：卡读卡器流程未由 read retry 触发 Read Refresh，其他 page 读干扰累积出现 UECC；解决方向为 FW 未执行 background scan 时依赖 read count 触发 Read Refresh | E005、E006、E007、E008 | 候选（报告未提供修复后验证记录） |
| H02 | 现象二（Table1 UECC / Over Program）：FTL 调用 CTL QReadWrite Mode 传入错误参数，读操作被改成写操作，发生 T1 double program；解决方向为 Assign QReadWrite Mode as correct value | E009、E010、E004 | 候选（报告未提供错误值/正确值与修复后验证记录） |
| H03 | Background scan 能覆盖现象一，但因 host（卡读卡器）不进入 idle 而未能执行 | E007（原文 "could cover"，为可能性表述） | 弱支持 |

## 已验证根因

无（原报告未提供满足验证条件的证据）。

## 缺失证据

- 修复后（依赖 read count 触发 Read Refresh；QReadWrite Mode 赋值修正）的复测数据与前后对比（报告完全未提供）。
- 两类失效现象各自的失效数量与样品级对应关系（6/77 在两类现象间的分配）（【待确认】）。
- Read Refresh 的 read count 阈值与 read retry 阈值的具体数值（`unknown`）。
- QReadWrite Mode 的错误值与正确值，以及 CTL 非预期行为的日志/寄存器记录（`unknown`）。
- 受测总数与通过数的原始口径（报告仅给出 Fail Rate 6/77；「受测 77 pcs、通过 71 pcs」为推算）【待确认】。
- Lot / wafer / die 坐标、失效卡序列号、UFS 协议版本与硬件版本（`unknown`）。
- 介质层证据（UECC 计数、读干扰量、program 次数记录），用于独立支撑或反驳 H01/H02。
- 替代假设（NAND 介质退化、样品 bad block 分布、85°C Burn-in 应力）的评估与对照实验（报告未做）。

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果 | 预期反证结果 | 负责人/状态 |
|---|---|---|---|---|
| H01（Read Refresh 触发机制） | 在相同卡读卡器压力测试流程下，改用依赖 read count 触发 Read Refresh 的 FW，重跑 Burn-in → Sequence Write All Card → Stress Read | UECC（Read Disturb）消失或显著下降，其他 page 不再出现 UECC | 现象依旧，H01 被否证 | 待分配 |
| H01（read count 阈值） | 记录并扫描不同 read count 阈值下的 UECC 计数，确定阈值与失效的相关性 | 存在明确的阈值-失效关系 | 阈值变化对失效无影响，H01 需重新评估 | 待分配 |
| H02（QReadWrite Mode 参数） | 在 G.C. Read Source Block UECC 流程中记录 QReadWrite Mode 的实际取值与 CTL 行为日志，修正赋值后复测 Table1 UECC | 修正后 Table1 over program（T1 double program）消失 | 修正后现象仍存在，H02 被否证 | 待分配 |
| H03（background scan 覆盖） | 在会进入 idle 的 host 上重复相同压力测试，观察 background scan 是否执行及 UECC 是否消失 | 进入 idle 后 UECC 消失，支持 background scan 可覆盖该问题 | 进入 idle 后现象仍存在，H03 被否证 | 待分配 |
| H05 / H06（替代假设） | 增加无 Burn-in 对照组；对失效卡与正常卡做介质分析与 bad block 分布对照 | 对照组不复现，支持 Burn-in 应力或介质因素的作用 | 对照组同样复现，替代假设权重上升 | 待分配 |
| 失效现象分配（6/77） | 从测试记录中拆分两类失效各自的数量与样品编号 | 明确 6 个失效在两类现象间的分配 | 无法拆分，统计口径维持【待确认】 | 待分配 |

## 临时措施

- 报告未提供任何临时措施（`unknown`）。
- 报告中可作为处置方向的仅有两条纠正方向（p4、p5），均属永久纠正措施方向，见下节。

## 永久纠正措施及验证

- 现象一（TLC Read Disturb）报告给出的纠正方向：若 FW 未执行 background scan，FW 应依赖 read count 触发 Read Refresh（E008，p4）。
- 现象二（Table1 Over Program）报告给出的纠正方向：为 QReadWrite Mode 赋正确值（Assign QReadWrite Mode as correct value）（E010，p5）。
- **报告未提供修复后的复测/验证记录**：没有修改后 FW 版本号、没有改前/改后的失效对比数据、没有复测样本数或复测结论。因此上述两条措施均为**未验证的纠正方向**，本案例的永久纠正措施**未闭环**。
- 状态纪律：在补齐修复后验证记录之前，本案例不得升级为 `corrective-action-verified` 或 `closed`。