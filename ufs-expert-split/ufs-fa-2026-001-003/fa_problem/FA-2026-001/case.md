---
case_id: "FA-2026-001"
title: "FFU 过程中断导致 system table 不匹配、F/W 进入 ROM code mode 而卡在 Android logo（平台 RM730 高通 SM6375）"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "SM2754AB"
hardware_version: "unknown（报告仅记载 NAND 为 BiCS5 SDP/DDP，未给出硬件版本号）"
firmware_version: "X0524 (R54M-160174)"
ufs_version: "unknown（报告只写 Product Market: UFS，未给出 UFS 协议版本）"
host_platform: "RM730（高通 SM6375），OS Android"
first_reported: "unknown（报告正文未给出失效发生日期；PDF 元数据 creationDate 为 2024-08-13）"
source_report: "FFU_issue_FA_report_X0813 1.pdf"
---

# 问题定义

## 客户/测试反馈

在平台 RM730（高通 SM6375）手机（OS Android）上执行 **FFU and Reboot Stress Test** 与 **FFU with IO Test** 两项测试时，出现卡在 Android logo 的问题（原文：卡在 Andriod logo）。反馈方为模组厂A（原报告客户栏位）。

## 影响范围

- 报告给出的失效比例为 **Fail Rate: 100% (4/4)**，即 4 台样机全部失效。
- 报告未说明 4 台样机的来源批次、是否为同一装机配置、是否存在非失效对照组。
- 报告未说明该问题是否影响其他平台或其它 FW 版本。

算术校验：4 / 4 = 100%，与报告给出的 100%(4/4) 一致，**无算术异常**。

## 发生条件与复现率

| 项目 | 报告原文 | 说明 |
|---|---|---|
| 触发测试项 1 | FFU and Reboot Stress Test | 卡在 Android logo |
| 触发测试项 2 | FFU with IO Test | 卡在 Android logo |
| 平台侧特殊时序 | 该平台分 4 次下发整包 FFU 数据，并在数据之间下发 WriteBooster state change 命令 | 报告第 3 页描述，未附 host 侧命令 trace |
| 复现率 | 100% (4/4) | 报告汇总值，无逐台记录 |

## 批次、样品与测试阶段

- 报告未给出 Lot、wafer/die 坐标、样品编号或测试阶段（原文 Production status: N/A）。
- 测试阶段为平台整机压力测试（FFU 相关），非 FT/CP 阶段。
- 样品与主控/NAND 的对应关系：报告只给出整机层面的 Controller 与 NAND 型号，**未提供任何逐台样品映射**。

## 已知版本和环境

| 项目 | 值 | 来源页 |
|---|---|---|
| Controller | SM2754AB | p2 |
| NAND | BiCS5 SDP/DDP | p2 |
| FW Version | X0524 (R54M-160174) | p2 |
| Platform | RM730 高通 SM6375 | p2 |
| Product Market | UFS | p2 |
| Production status | N/A | p2 |
| OS | Android | p2 |
| 客户 | 模组厂A（原报告客户栏位，已脱敏） | p2 |

## 当前缺失信息

- ROM code mode 进入的原始判定依据（log、PA trace、寄存器/状态 dump）。
- system table 不匹配的直接比对数据（预期值 vs 实际值）。
- 修复后 FW 的版本号与修复后复测记录（原报告第 4、5 页只给出方案描述与流程图）。
- 4 台失效样机的个体编号、失败时刻、失败时的 host 命令序列。
- UFS 协议版本、硬件版本号、平台端 FFU 工具版本。
- 报告未做任何硬件失效检测（无 X-ray / SAT / Decap / 电性分析），因此**硬件方向既未被证据支持、也未被排除**。