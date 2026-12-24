---
case_id: "FA-2026-007"
title: "卡读卡器压力测试出现 TLC Read Disturb 与 Table1 Over Program 两类 UECC（SM2754BB / BiCS5 4-Plane DDP 128GB）"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "SM2754BB"
hardware_version: "unknown"
firmware_version: "R54M-142474"
ufs_version: "unknown"
host_platform: "SM3350 Card Reader"
first_reported: "W0803（报告封面与文件名的周代号；PDF 元数据创建日期 2023-08-03）"
source_report: "SM2754_BIC5_UnionMem_CardReader_TLC(ReadDisturb)_Table1(OverProgram)_W0803.pdf"
---

# 问题定义

报告（周代号 W0803）记录 SM2754BB + BiCS5 4-Plane DDP 128GB 样品在 SM3350 卡读卡器压力测试流程中出现的两类失效：

1. **TLC Block UECC（Read Disturb）**：卡读卡器压力测试流程中，host 读取的 page 没有 read retry，但其他 page 会出现 UECC（Read Disturb）（p2、p4）。
2. **Table1 UECC（Over Program）**：在 G.C. Read Source Block UECC 流程中，FTL 调用 CTL QReadWrite Mode 时传入错误参数，导致 CTL 出现非预期行为，读操作被改成写操作，发生 T1 double program（p2、p5）。

报告给出根因与解决方案（p4、p5），但**未提供任何修复后的复测或验证记录**，因此本案例状态为 `root-cause-candidate`、根因状态为 `candidate`。

## 客户/测试反馈

- 报告未给出客户原文描述、投诉编号或客户栏位文字；问题以「模组厂A 卡读卡器压力测试 TLC Read Disturb 与 Table1 Over Program」形式立项（p1、p2）。
- 失效统计来自卡读卡器压力测试：Fail Rate 6/77（p2）。
- 报告页面带水印「原报告标注：客户机密（已脱敏）」。

## 影响范围

- 平台范围：SM3350 Card Reader（卡读卡器），压力测试流程（p2）。
- 样品范围：Bics5 4-Plane DDP 128GB（p2）。
- 失效数量：Fail Rate 6/77（p2）。
- 失效现象范围：两类——TLC Block UECC（Read Disturb）与 Table1 UECC（Over Program）（p2）。
- 报告未说明影响的出货批次、机型、Lot 号，也未说明两类失效是否出现在同一张卡或同一批样品上（`unknown`，样品级对应关系【待确认】）。

## 发生条件与复现率

报告给出的复现（Duplicate）流程（p2）：

| 步骤 | 条件 | 来源页 |
|---:|---|---|
| 1 | Burn in within 500hours on 85c（85°C 下 500 小时以内的 Burn-in） | p2 |
| 2 | Sequence Write All Card at room temperature（室温下顺序写满整卡） | p2 |
| 3 | Stress Read at room temperature（室温下压力读） | p2 |

失效统计与算术校验（p2）：

| 项目 | 报告原值 | 算术校验 | 来源页 |
|---|---|---|---|
| Fail Rate | 6/77 | 6 ÷ 77 ≈ 7.79%，计算一致 | p2 |
| 通过数 | 报告未直接给出 | 77 − 6 = 71（本案例推算值，非报告原文）【待确认】 | p2 |
| 复现次数/单卡复现率 | 报告未提供（`unknown`） | — | — |

失效现象分项（p2）：

| 现象 | 报告描述 | 来源页 |
|---|---|---|
| 现象一 | TLC Block UECC（Read Disturb） | p2、p4 |
| 现象二 | Table1 UECC（Over Program） | p2、p5 |

报告未给出两类现象各自的失效数量，无法判断 6/77 在两类现象间的分配（【待确认】）。

## 批次、样品与测试阶段

| 项目 | 报告给出的信息 | 来源页 |
|---|---|---|
| 测试阶段 | 85°C Burn-in（≤500 小时）→ 室温 Sequence Write All Card → 室温 Stress Read | p2 |
| 样品数量 | 受测 77 pcs、失效 6 pcs（由 Fail Rate 6/77 推得，报告未直接写出总数与失效数）【待确认】 | p2 |
| 样品规格 | Bics5 4-Plane DDP 128GB | p2 |
| 温度条件 | Burn-in 阶段 85°C；写/读阶段室温（room temperature，未给具体温度值） | p2 |
| Lot / wafer / die 坐标 | `unknown` | — |
| 失效样品编号 / 卡序列号 | `unknown` | — |

## 失效流程（Fail Condition Flow，p3）

p3 以文字条目给出失效条件流程（原文写「Below is Fail Condition Flow,」后接四条步骤），**页面上没有图形化流程图**（已实际查看 PNG 核对）：

| 步骤 | 报告原文 | 中文说明 | 来源页 |
|---:|---|---|---|
| Step1 | Trigger Read Reclaim | 触发 Read Reclaim | p3 |
| Step2 | Execute G.C. and Read Source Block UECC | 执行 G.C.（Garbage Collection）并读取 Source Block 出现 UECC | p3 |
| Step3 | Handle read command | 处理读命令 | p3 |
| Step4 | Table1 over program | Table1 发生 over program | p3 |

该流程把现象一（Read Disturb）与现象二（Table1 Over Program）串在同一条失效路径上（p3）。

## 根因与解决方案（报告主张）

### 现象一：TLC Read Disturb（p4）

| 项目 | 报告内容 | 来源页 |
|---|---|---|
| 触发前提 | 触发 Read Refresh 的前提是 read retry 与 read count 超过阈值（"The pre-condition of trigger Read Refresh is read retry and read count over threshold."） | p4 |
| 本案例观察 | 卡读卡器压力测试流程中，host 读取的 page 没有 read retry，但其他 page 会出现 UECC（Read Disturb） | p4 |
| 覆盖手段 | Background scan 可以覆盖该问题，但 host（卡读卡器）不进入 idle | p4 |
| 解决方案 | 若 FW 未执行 background scan，FW 应依赖 read count 触发 Read Refresh | p4 |

### 现象二：Table1 Over Program（p5）

| 项目 | 报告内容 | 来源页 |
|---|---|---|
| 根因 | 在 G.C. Read Source Block UECC 流程中，FTL 调用 CTL QReadWrite Mode 时传入错误参数（error argument），造成 CTL 出现非预期 FW 行为；随后读操作被改成写操作，发生 T1 double program | p5 |
| 解决方案 | Assign QReadWrite Mode as correct value（为 QReadWrite Mode 赋正确值） | p5 |

报告未给出 QReadWrite Mode 的错误值与正确值，也未给出 Read Refresh 的 read count 阈值数值（`unknown`）。

## 已知版本和环境

| 项目 | 报告给出的信息 | 来源页 |
|---|---|---|
| 主控 Device | SM2754BB | p2 |
| FW 版本 | FW R54M-142474 | p2 |
| 样品 | Bics5 4-Plane DDP 128GB | p2 |
| 平台 | SM3350 Card Reader | p2 |
| UFS 协议版本 | `unknown` | — |
| 硬件版本 | `unknown` | — |
| Host OS / 读卡器固件版本 | `unknown` | — |

## 当前缺失信息

- 两类失效现象各自的失效数量与样品级对应关系（同一张卡 / 同一批样品）（【待确认】）。
- 受测总数与通过数是否确为 77 / 71（报告仅给 6/77）（【待确认】）。
- Lot / wafer / die 坐标、失效卡序列号（`unknown`）。
- Read Refresh 的 read count 阈值数值、read retry 阈值（`unknown`）。
- QReadWrite Mode 的错误值与正确值（`unknown`）。
- UFS 协议版本、硬件版本、host OS 与读卡器固件版本（`unknown`）。
- 修复后（依赖 read count 触发 Read Refresh、QReadWrite Mode 赋值修正）的复测/验证记录（报告未提供）。
- 除报告主张的两条机制外的替代假设评估（如 NAND 介质退化、样品 bad block 分布）——报告未评估。