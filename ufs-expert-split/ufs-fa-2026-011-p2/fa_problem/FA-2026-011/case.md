---
case_id: "FA-2026-011"
title: "UFS 128G FT1 Bin8 失效封装分析（Lot T23K313 / Assy lot A23K179 / PN 1123-80007）"
status: "analyzing"
sensitivity: "confidential"
product_id: "unknown（报告未提供主控型号）"
hardware_version: "unknown"
firmware_version: "unknown"
ufs_version: "unknown（报告仅标注 Device 为 UFS、容量 128G，未给出 UFS 协议版本）"
host_platform: "unknown"
first_reported: "2023-11-28（报告日期；FT1/FT2 结束时间均为 11月25日，原文未标注年份）"
source_report: "UFS Test Bin8 fail analysis report---A23K179.pdf"
---

# 问题定义

## 客户/测试反馈

- 本报告为封装端（模组厂B，Prepare：IC封装研发部）出具的失效分析报告，标题「UFS Test Bin8 fail analysis report for Lot T23K313」，日期 2023/11/28（PDF p1）。
- UFS 128G 测试 LOT：T23K313（Assy lot：A23K179），FT1 测试有 6ea BIN8 fail（PDF p2）。
- 报告未记录客户名称、客户反馈单号与提出时间；报告正文未提供主控型号。

## 影响范围

- 影响对象：Lot T23K313 / Assy lot A23K179 的 UFS 128G 产品，PN 1123-80007。
- FT1：in 448、out 442、yield 98.66%，其中 bin8 = 6ea；FT2：in 442、out 442、yield 100%，bin8 = 0。
- 本报告的范围仅限封装端检测（X-ray、T/C-SAM、Decap、3D X-ray），未涉及测试程序、NAND 与主控电性分析。

## 发生条件与复现率

- 发生阶段：FT1（第一次最终测试）。FT2 阶段同批 442 pcs 全部通过，未再现 BIN8 fail（PDF p2）。
- 报告未给出复现条件与复现率；失效产品分布在不同片上，control die 没有连贯性（PDF p3、p11）。

## 批次、样品与测试阶段

- LOT：T23K313；Assy lot：A23K179；PN：1123-80007；Device：UFS 128G。
- FT1 的 6 粒 BIN8 失效品在 strip map 上的位置/编号：I11、I54、I64、I82（红色标注）、M8（黄色标注）、E68（粉色标注）（PDF p3）。
- 各检测方法覆盖的样品范围：
  - X-ray：1#~6#，共 6 pcs（PDF p4~p6）；
  - T-SAM / C-SAM：该 lot 中所有 BIN8 不良品（PDF p7）；
  - Decap：I11、I82 两粒（PDF p8、PDF p10）；
  - 3D X-ray：I82 一粒（PDF p9）。
- 报告未说明 FT2 是否包含 FT1 的 6 粒 BIN8 不良品（FT2 的 in = 442 与 FT1 的 bin1 = 442 相同），不做推断，【待确认】。

## 已知版本和环境

- 报告未提供主控型号、FW 版本、UFS 协议版本、测试平台（host）与测试程序版本。
- 报告未提供 FT1/FT2 的测试温度条件、测试设备与判 bin 规则。

## 测试数据（PDF p2 原文转录）

UFS 128G 测试 LOT:T23K313（Assy lot:A23K179）FT1 测试有 6ea BIN8 fail，具体数据表格如下：

| Device | 封装号 | LOT 号 | PN | 阶段 | in | out | yield | bin1 | bin2 | bin3 | bin4 | bin5 | bin6 | bin7 | bin8 | 结束时间 |
|---|---|---|---|---|---|---|---:|---:|---|---:|---|---|---|---|---|---|---|---|
| UFS | A23K179 | T23K313 | 1123-80007 | FT1 | 448 | 442 | 98.66% | 442 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 11月25日 |
| UFS | A23K179 | T23K313 | 1123-80007 | FT2 | 442 | 442 | 100% | 442 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 11月25日 |

### 算术校验

| 校验项 | 计算 | 结果 |
|---|---|---|
| FT1：out + bin8 是否等于 in | 442 + 6 = 448 | 与 in = 448 一致 ✓ |
| FT1：yield 是否等于 out / in | 442 / 448 = 98.6607% | 与报告 98.66% 一致 ✓ |
| FT1：bin1 + bin8 是否等于 in | 442 + 6 = 448 | 一致 ✓ |
| FT1：bin2~bin7 | 均为 0 | 与 bin1 + bin8 = 448 自洽 ✓ |
| FT2：yield 是否等于 out / in | 442 / 442 = 100% | 与报告 100% 一致 ✓ |
| FT2：bin1 是否等于 out | 442 = 442 | 一致 ✓ |
| FT2：bin2~bin8 | 均为 0 | 一致 ✓ |

- FT1 与 FT2 是不同测试阶段，未合并统计；本案例全部统计均按阶段分列。
- 校验未发现算术不一致项。

## 当前缺失信息

- 主控型号、FW 版本、UFS 协议版本、测试平台（host）与测试程序版本。
- BIN8 的测试项定义与电性失效数据（SIM 分析显示存在 sram fail 与 rom fail 两类，但报告未附原始记录）。
- I82 flash die 外物成分分析、对照样品与复现实验。
- 除 I11、I82 外其余 4 粒 BIN8 失效品（I54、I64、M8、E68）的破坏性分析结果。
- 与测试部门联合分析的结果（报告结论要求继续分析，PDF p11）。