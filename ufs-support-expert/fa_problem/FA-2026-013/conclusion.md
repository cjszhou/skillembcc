# FA-2026-013 阶段结论

来源：`downloads/W0817_Ramaxel_RedMi10 PVL Test Fail.pdf`（10 页）

## 已确认事实

1. 器件与环境（PDF p2，E002）：Device SM2754BB、FW Version R54M-145894、Sample Bics5 4-Plane DDP 128GB、Platform 品牌商C、Duplicate Flow 品牌商C PVL Test、Fail Symptom Read Stuck。
2. 失效条件（PDF p5，E005）：Fail time 1~15 hours；Fail platform OS platform 品牌商C10c；Fail script PVL test；Fail condition 为 Suspend/Resume 之后 host 下发地址连续的 4KB read commands，且 host 在这两笔读命令之间下发 PMC（Power mode change）。
3. FW 架构背景（PDF p3，E003）：SM2754 FW 有 Normal CTL read（默认，用于正常读取 data/table/ISP）与 Enhanced CTL read（特殊，用于增强读性能）两种 CTL 读操作；原始规则为 FW 不得在 enhanced CTL read 之下使用 normal CTL read，若发生则 FW 直接从 CTL function 返回 read fail。
4. 报告自述失效来源（PDF p4，E004）：本失效是先前解决方案的副作用 —— Fix FTL call COM_R return FAIL during QR4K；Modify the FW rule of CTL read operation to increase the compatibility of FW usage。失效表现为 FW 读到错误数据并更新到 table SRAM，因 SRAM 上 table 值异常，FW 发现地址越界并进入 error protection。
5. 报告主张的根因（PDF p6，E006）：FW 在第 1 笔 4KB 读命令中启用 CTL「enhance read operation」载入 L2P table 信息并把数据读给 host；同时 device 收到 PMC change，CTL 因 PMC change 需等待该 4KB 读完成；FW bug 是 CTL 在等待 4KB 读完成后未复位 task index（CTL usage）就执行其他 FW 操作，导致 SRAM 上的 L2P table 信息被 CTL 操作覆盖，FTL 使用异常 L2P 值读数据导致地址越界。
6. 流程图对照（PDF p7、p8，E007/E008）：失效路径在「Wait 4K Read」之后直接进入「Go to Other FW operation」，并被红字标注「L2P table is overwritten in this step」；通过路径在两者之间新增黄色节点「Reset task index」（注释为「Reset task index to prevent data is overwritten by other FW operation」）。两张流程图的其余节点与 Y/N 分支一致。
7. 纠正措施（PDF p9，E009）：Reset task index（CTL usage）after wait 4KB read done and before doing other FW operation。

## 已排除项及其适用范围

| 排除项 | 依据 | 适用范围（不得外推） |
|---|---|---|
| 失效由「原始 CTL read 规则的防护行为」引起（即 FW 在 enhanced CTL read 之下调用 normal CTL read 时直接返回 read fail） | E003 + E004：原规则下该情形会直接从 CTL function 返回 read fail，而 PDF p4 说明该规则已被修改，实际失效表现为读到错误数据并更新 table SRAM | 仅限「FW 规则已被修改」的版本前提；若某版本未经该修改，原规则行为仍适用 |
| 硬件/物理因素 | 报告未做任何物理分析，既未排除也未支持 | 不适用（报告未涉及，属未评估，不是已排除） |
| host 侧缺陷 | 报告未单独验证或排除 | 不适用（报告未涉及，属未评估，不是已排除） |

## 根因候选

- **H01（报告主张）**：CTL 在等待 4KB 读完成后未复位 task index（CTL usage）就执行其他 FW 操作 → SRAM 上的 L2P table 被 CTL 操作覆盖 → FTL 用异常 L2P 值读数据导致地址越界 → Read Stuck。报告依据：PDF p6 根因描述（E006）、PDF p7 流程图标注「L2P table is overwritten in this step」（E007）、PDF p4 失效表现描述（E004）、PDF p5 失效条件（E005）。限制：无失效时刻的 task index / table SRAM 实测证据，无修复后复测记录。状态：候选。
- **H02（报告主张）**：本失效是先前解决方案（Fix FTL call COM_R return FAIL during QR4K，并修改 CTL read operation 的 FW 规则）的副作用。报告依据：PDF p4「This is the side effect of solution」（E004）与 PDF p3 原始规则说明（E003）。限制：报告未给出该规则修改的 FW 版本范围与引入时间点，也无修改前后的对照实验。状态：候选。
- **H03（触发条件）**：PMC（Power mode change）在两笔连续 4KB 读之间下发是触发本失效的必要条件。报告依据：PDF p5 失效条件（E005）、PDF p6（E006）、PDF p7 流程图「PMC Change」分支（E007）。限制：无去掉 PMC 的对照测试记录。状态：候选。

## 已验证根因

无（原报告未提供满足验证条件的证据：PDF p9 仅给出 Solution，未提供修复后 FW 版本、复测条件与 Pass/Fail 统计；PDF p7/p8 为设计层流程图对照，不是实测复测记录）。

## 缺失证据

- 修复后 FW 的版本号与复测/验证记录（PVL 流程、Suspend/Resume + 4KB 连续读 + PMC 条件）。
- 失效时刻 CTL task index（CTL usage）状态与 table SRAM 内容的寄存器或 SRAM dump。
- Fail 概率/复现率数值（fail/total）、失效机器数量与失效样品编号。
- 触发条件中「地址连续」「PMC 下发时机」的 host 侧日志或 PA 抓包。
- 先前规则修改（Fix FTL call COM_R return FAIL during QR4K）对应的 FW 版本范围与引入时间点，以及修改前后的对照实验。
- 器件级物理分析（X-ray、SAM、Decap 等）与 fail sample 器件级复测。
- 报告日期（报告页面未出现任何日期）；UFS 协议版本、host 驱动/OS 版本与 PVL 测试脚本版本。

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果 | 预期反证结果 | 负责人/状态 |
|---|---|---|---|---|
| 修复后 FW（含 task index 复位） | 在品牌商C10c 平台按 Fail condition 复测：Suspend/Resume → 地址连续 4KB 读 → 两笔读之间下发 PMC；累计运行超过 Fail time 区间（1~15 hours） | 不再出现 Read Stuck、FW 不再进入 error protection → 支持 H01 | 仍可复现 → H01 不完整或存在其他机制 | 待分配 |
| 失效样品的 FW 内部状态 | 在失效时刻抓取 CTL task index（CTL usage）与 table SRAM 内容，比对 L2P table 是否被覆盖 | 观测到 task index 未复位且 L2P table 被 CTL 操作覆盖 → 支持 H01 | 未观测到覆盖 → 根因链路需修正 | 待分配 |
| FW 规则修改版本 | 对「修改 CTL read rule」前后的 FW 版本做对照实验（相同 PVL 流程与失效条件） | 修改后版本出现、修改前版本不出现 → 支持 H02 | 两版本均出现或不出现 → H02 不成立 | 待分配 |
| 触发条件 | 分别做「无 PMC」「PMC 不在两笔 4KB 读之间」的对照测试 | 无 PMC 时不复现 → 支持 H03 | 无 PMC 时仍复现 → PMC 非必要条件 | 待分配 |
| host 侧 | 抓取品牌商C10c 平台 host 日志/PA 抓包，复核 PVL 测试脚本版本与实现 | 未发现 host 侧异常 → 支持 FW 侧根因 | 发现 host 侧异常下发 → 支持 H06 | 待分配 |
| fail sample 器件 | 器件级物理分析与器件级复测 | 未发现物理缺陷 → 支持 FW 机制 | 发现物理缺陷 → 支持 H05 | 待分配 |

## 临时措施

报告未提出临时措施。仅 PDF p4 说明本失效源于先前解决方案的规则修改（Fix FTL call COM_R return FAIL during QR4K），可视为该修改的已知风险，但报告未给出回退或规避方案。

## 永久纠正措施及验证

报告给出的纠正措施（PDF p9，E009）：**Reset task index（CTL usage）after wait 4KB read done and before doing other FW operation。**

验证状态：**报告未提供修复后的验证记录**（无修复后 FW 版本号、无复测条件与数据、无 Pass/Fail 统计），纠正措施未被验证。因此 `case_status` 保持 `root-cause-candidate`，`root_cause_status` 为 `candidate`，不得升级为 `corrective-action-verified` 或 `closed`。