# FA-2026-009 阶段结论

来源报告：`downloads/SM2754_BIC5_UnionMem_MTK6893_RandWrite_Fail_Issue_W0414.pdf`（4 页）
状态：`root-cause-candidate`（原报告未闭环：给出 Root cause 与 Solution，但无修复后验证记录）

## 已确认事实

1. 测试环境（PDF p2）：Device SM2754BB；FW Version FW R54M-138597；Sample Bic5 4-Plane DDP 128GB；Platform MTK6893；Test Item Rand Write 3~4 hours。
2. 失效现象（PDF p2）：**Table Block number over threshold to enter FATAL error protection**（table block 数超过阈值进入 FATAL error protection）。
3. 触发条件（PDF p3）：主机延迟极大（原文 about 16KB/s）；随机地址需频繁跨越 2GB；复现过程中 host 必须持续以极大延迟随机写。
4. 现象消失条件（PDF p3）：一旦离开写流程，失效现象即消失——例如 host idle 或发送 erase 命令。
5. 报告主张的根因（PDF p3）：在失效条件下会命中 FW corner case，使 FW 持续执行 seal，可能导致 table block 数超过阈值。
6. 报告给出的解决方案（PDF p3）：增加检查机制，确保 seal 与 G.C. 交替执行。
7. 校验记录：本报告无 in/out/Bin/yield 类测试统计表；封面日期代码 W0413 与文件名/元数据 W0414 不一致【待确认】；"about 16KB/s" 与 "latency" 量名/单位不匹配【待确认】。

## 已排除项及其适用范围

- 原报告**未给出任何明确排除项**。
- 原报告未执行任何硬件失效检测（无 X-ray、SAT/C-SAM、Decap、显微观察、电性分析），因此**不能**依据本报告排除 NAND 或主控硬件方向；该方向状态为「未评估」，适用范围仅限「本报告未覆盖」。
- 报告未做主机侧（工具、脚本、队列深度、平台）的对照实验，因此不能排除主机侧因素。
- 「离开写流程后现象消失」（PDF p3）仅是报告给出的对照性观察，可用于支持触发条件假设，但**不构成**对硬件方向的排除结论。

## 根因候选

**候选（机制）**：在「极大主机延迟（约 16KB/s）+ 随机地址频繁跨 2GB + 持续随机写」条件下命中 FW corner case，使 FW 持续执行 seal，导致 table block 数超过阈值并进入 FATAL error protection（来源：PDF p2、p3；Evidence E002、E003、E005）。

- 报告对该机制的表述为 "it would hit FW corner case, let FW always execute seal, it may cause the table block over threshold"；原文使用 "may cause"，且未附 FW log、seal 执行统计或 table block 计数值（E007）。
- 按登记表第 2 节，缺少「修复或对照实验使问题消失并有验证记录」这一条，故维持 `候选`，`root_cause_status: candidate`。

**候选（触发条件）**：主机侧「极大延迟 + 频繁跨 2GB 随机地址」的持续随机写流程是该失效的必要条件，离开写流程（host idle / erase 命令）后现象消失（来源：PDF p3；Evidence E003、E004）。

**候选（纠正措施）**：增加检查机制、确保 seal 与 G.C. 交替执行，可避免 table block 数累积超阈值（来源：PDF p3；Evidence E006）。该措施为报告主张，尚无实施与验证记录。

## 已验证根因

无（原报告未提供满足验证条件的证据）。

## 缺失证据

| 缺失项 | 说明 | 影响 |
|---|---|---|
| table block 计数值与阈值 | 报告只写 "over threshold"，两个数值均未给出 | 无法复核超阈值的量化幅度与判定边界 |
| FW log / UART log | 全 4 页未附任何 log 页 | 无法复核 seal 持续执行与 FATAL 触发时序 |
| seal / G.C. 执行次数与交替时序 | 报告仅定性描述 "FW always execute seal" | 无法验证 H01 的机制与 H02 的措施效果 |
| 修改后 FW 版本与复测记录 | 给出 Solution 后直接进入结束页（p4） | 无法判定措施是否使问题消失 |
| 复现环境细节 | 无 host 工具、脚本、队列深度、LBA 范围、2GB 跨越频率、16KB/s 测量方式 | 无法独立复现与量化触发条件 |
| 样品与失效数量 | 只有型号描述，无数量/编号/批次/对照组 | 无法判断影响范围 |
| 日期与单位一致性 | 封面 W0413 vs 文件名/元数据 W0414；latency 与 16KB/s 单位不匹配 | 报告自身信息一致性存疑【待确认】 |

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果（支持 H01/H02） | 预期反证结果（证伪 H01/H02） | 负责人/状态 |
|---|---|---|---|---|
| 失效复现时的 FW 行为 | 在 MTK6893 平台按 p3 条件（约 16KB/s 主机延迟 + 随机地址频繁跨 2GB + 持续随机写 3~4 小时）复现，同时抓取 FW log 与 seal / G.C. 执行统计 | 复现出 FATAL，且 log 显示 seal 持续执行、G.C. 未交替进行，table block 数单调上升 | 复现出 FATAL 但 seal 与 G.C. 正常交替，或 table block 数上升与 seal 无关 | 待分配 |
| table block 阈值判定 | 记录 table block 实际计数值与阈值，统计超阈值时间点 | 计数值确实超过阈值，且与 seal 次数正相关 | 计数值未超阈值即报 FATAL，说明判定另有原因 | 待分配 |
| 含「seal 与 G.C. 交替检查机制」的 FW | 使用修改后 FW 在相同条件下重跑 Rand Write 3~4 小时，记录 FW 版本与复测轮次 | 不再进入 FATAL error protection，table block 数稳定 | 仍进入 FATAL，H02 被削弱 | 待分配 |
| 触发条件（H03） | 正交对照：分别改变主机延迟（含非 16KB/s 档位）、地址范围（是否跨 2GB）、写流程连续性（周期性 host idle / 插入 erase） | 仅在「极大延迟 + 跨 2GB + 持续写」组合下复现；中断写流程后不复现 | 改变任一条件仍可复现，说明条件描述不充分 | 待分配 |
| 硬件方向（H04） | 对失效样品做 NAND/block 级物理定位（读回、block 状态检查、必要的 Decap 或电性分析） | 发现固定物理缺陷，支持硬件方向 | 未发现固定物理缺陷，且现象随写流程中断而消失，削弱 H04 | 待分配 |
| 主机侧因素（H05） | 更换压测工具/脚本、队列深度与平台做对照 | 更换后仍复现，说明与主机实现无关 | 更换后不复现，指向主机侧因素 | 待分配 |

## 临时措施

原报告未提供临时措施。
（报告 p3 提到的「离开写流程现象即消失」为复现条件的观察，不是临时规避措施，故不列为临时措施。）

## 永久纠正措施及验证

| 措施 | 来源 | 验证状态 |
|---|---|---|
| 增加检查机制，确保 seal 与 G.C. 交替执行 | PDF p3（Solution） | **未验证**：原报告未提供修改后 FW 版本号、修改内容清单或改后复测记录（E008），结论保持未闭环 |