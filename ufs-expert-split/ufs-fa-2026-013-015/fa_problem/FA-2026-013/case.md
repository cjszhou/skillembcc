---
case_id: "FA-2026-013"
title: "品牌商C10 PVL 测试 Read Stuck（enhanced CTL read 等待 4KB 读完成后未复位 task index，L2P table 被 CTL 操作覆盖）"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "SM2754BB"
hardware_version: "unknown（报告未给出硬件/封装版本；样品为 Bics5 4-Plane DDP 128GB）"
firmware_version: "R54M-145894"
ufs_version: "unknown"
host_platform: "品牌商C 平台（原报告 Platform 字段）；失效 OS 平台 品牌商C10c"
first_reported: "unknown（报告页面未出现任何日期）"
source_report: "W0817_Ramaxel_RedMi10 PVL Test Fail.pdf"
---

# 问题定义

## 客户/测试反馈

- 报告为控制器原厂对模组厂B（原报告客户方）反馈的失效所做的分析；报告正文未转录客户原始反馈文本（PDF p1、p2）。
- 失效现象（Fail Symptom）：**Read Stuck**（PDF p2）。
- 复现流程（Duplicate Flow）：品牌商C PVL Test（PDF p2）。
- 报告未提供客户侧反馈的原始描述、失效机器数量与 Fail 概率。

## 影响范围

- 器件：Device SM2754BB（PDF p2）。
- 样品：Bics5 4-Plane DDP 128GB（PDF p2）。
- 平台：品牌商C（原报告 Platform 字段）；失效 OS 平台为 品牌商C10c（PDF p2、p5）。
- 报告未提供受影响批次、Lot、出货时间范围与装机数量。

## 发生条件与复现率

- Fail time：1~15 hours（PDF p5）。
- Fail script：PVL test（PDF p5）。
- Fail condition（PDF p5）：
  1. Suspend / Resume；
  2. host 在 resume 后下发 4KB read commands，且地址连续（address is sequential）；
  3. host 在这两笔读命令之间下发 PMC（Power mode change）。
- 报告未给出 Fail 概率/复现率数值（如 fail/total）与失效机器数量。

## 批次、样品与测试阶段

| 项目 | 内容 | 来源 |
|---|---|---|
| Device | SM2754BB | PDF p2 |
| FW Version | R54M-145894 | PDF p2 |
| Sample | Bics5 4-Plane DDP 128GB | PDF p2 |
| Platform | 品牌商C | PDF p2 |
| Duplicate Flow | 品牌商C PVL Test | PDF p2 |
| Fail Symptom | Read Stuck | PDF p2 |
| Fail time | 1~15 hours | PDF p5 |
| Fail platform | OS platform 品牌商C10c | PDF p5 |
| Fail script | PVL test | PDF p5 |

- 报告未提供测试阶段（如 EVT/DVT/PVT）、批次、Lot、样品数量与失效样品编号。

## 已知版本和环境

- Device：SM2754BB；FW：R54M-145894；样品：Bics5 4-Plane DDP 128GB（PDF p2）。
- 平台：品牌商C（原报告 Platform 字段）；失效 OS 平台 品牌商C10c（PDF p2、p5）。
- 复现流程：品牌商C PVL Test（PDF p2）。
- 报告未提供 host 驱动版本、OS 版本号、UFS 协议版本与 PVL 测试脚本版本（PDF 全篇未出现）。

## 测试数据表

- 本报告无测试统计表（无 in/out、yield、Bin 分布数据），`tables_extracted = 0`。
- 唯一的量化数据为区间描述「Fail time: 1~15 hours」（PDF p5），报告未给出单次失效的时间明细与失效笔数。
- 算术校验：不适用（无 in/out/yield 结构）；Fail 概率未提供，无法核对复现率。

## 当前缺失信息

- 修复后的 FW 版本与复测/验证记录（PDF p9 仅给出 Solution，未提供复测数据）。
- 失效时刻的 CTL task index（CTL usage）状态、table SRAM 内容或寄存器 dump 证据。
- Fail 概率/复现率数值、失效机器数量与失效样品编号。
- 报告日期（报告页面未出现任何日期；文件名 W0817 与 PDF 元数据 2023-08-17 未作为报告日期采用）。
- 失效条件中「地址连续」「PMC 下发时机」的 host 侧日志或 PA 抓包。
- 先前规则修改（Fix FTL call COM_R return FAIL during QR4K）的 FW 版本范围与引入时间点。
- UFS 协议版本、host 驱动/OS 版本、PVL 测试脚本版本。