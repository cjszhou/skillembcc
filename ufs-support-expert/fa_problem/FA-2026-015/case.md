---
case_id: "FA-2026-015"
title: "QD30 写命令卡死（FW 无法触发第 30 笔 RTT，RTT SRAM SER event）"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "SM2754BB（报告 Summary 原文；原始文件名与页面水印写作 SM2754BB1）"
hardware_version: "unknown"
firmware_version: "R54M-160174"
ufs_version: "UFS 2.2"
host_platform: "unknown"
first_reported: "2024-08-27（PDF 创建日期与文件名后缀 X0827；报告正文未给出首次报告日期）"
source_report: "[FAR][模组厂A][SM2754BB1][BICS5] QD30 Write stuck isssue_X0827.pdf（原始文件名含客户简称，已脱敏；完整路径见 _meta.yaml）"
---

# 问题定义

## 客户/测试反馈

- 本报告为厂商（主控方）出具的 FAR（Failure Analysis Report），标题「QD30 Write Stuck issue」，客户为模组厂A（原报告标注：客户机密（已脱敏）），PDF 创建日期 2024-08-27（PDF p1、PDF 元数据）。
- 测试流程：`Init -> reportluns -> Write(QD=30) -> Check response`（PDF p2）。
- 失效现象：写命令过程中发生 stuck（PDF p2，原文「Happened stuck during write command」）。
- 报告未记录客户反馈单号、提出时间、失效样品数量与测试软件版本。

## 影响范围

- 测试项：QD30 Write data；Fail Rate：Fail sample 100%、Others 0%（PDF p3）。
- 报告未给出样品总数、母体数量与批次信息，影响范围无法量化。
- 报告的范围为主控侧分析（PA trace、RMA log、SRAM test tinycode、CP/Efuse 数据），未涉及封装与板级因素。

## 发生条件与复现率

| 项目 | 报告原文值 | 来源 |
|---|---|---|
| Test Item | QD30 Write data | PDF p3 |
| Fail sample 失败率 | 100% | PDF p3 |
| Others 失败率 | 0% | PDF p3 |
| Fail time | < 3 mins | PDF p3 |
| Fail condition 1 | FW cannot trigger 30th RTT and stuck | PDF p3 |
| Fail condition 2 | Relink fail | PDF p3 |
| Fail condition 3 | QD1~QD29 write data is normal | PDF p3 |

- 发生条件：队列深度达到 QD=30 时，FW 无法触发第 30 笔 RTT 并卡住；QD1~QD29 写数据正常（PDF p3）。
- Fail time 仅给出「<3 mins」上限，未给出实际时长与统计样本数。
- 报告未给出复现次数/复现率的分母，无法计算复现率。

## 批次、样品与测试阶段

- 器件：Device SM2754BB；NAND：Kioxa BICS5 DDP 128GB；FW：R54M-160174；UFS Version：2.2（PDF p2）。
- 样品标识：EFuse `0x00 0x6C 0xA4 0x18 0x20 0x08 0x18 0x10`；Fab ID 0；Lot ID `P41W88`；Wafer 3；Die Location X 41；Die Location Y 54（PDF p10）。
- 测试阶段：报告未明确失效发生在客户端哪个测试阶段（仅给出测试流程）；样品的 CP 阶段结果为通过（PDF p10）。
- 报告未给出失效样品数量（仅以「fail sample」表示）。

## 已知版本和环境

- FW 版本：R54M-160174；UFS 协议版本：2.2（PDF p2）。
- 硬件/封装版本：unknown（报告未提供）。
- Host 平台、测试程序版本、测试温度条件、协议分析仪型号：unknown（报告未提供）。
- RTT SRAM 设计数据（PDF p12，SM2754 内部模块）：

| Module | Depth(Bit) | Bus Width(Bit) | Size(KB) |
|---|---:|---:|---:|
| u_dp_rtt_ramx_0 | 128 | 72 | 1.125 |
| u_dp_rtt_ramx_1 | 128 | 72 | 1.125 |
| u_dp_rtt_ramx_2 | 128 | 36 | 0.5625 |

- 报告给出的派生结论：RTT SRAM Size = 2.8125KB，由 3 个 module 组成；Fail address = 0xEC0，bit[11:5] = rtt_addr[6:0] = 0x76，bit[4:0] = width position = 0x0，fail on `u_dp_rtt_ramx_0-bit[8:0]`；width position 映射：0x0~0x7 在 u_dp_rtt_ramx_0、0x8~0xF 在 u_dp_rtt_ramx_1、0x10~0x13 在 u_dp_rtt_ramx_2（PDF p12）。

## 测试数据与算术校验

### RTT SRAM 容量校验（PDF p12）

| 校验项 | 计算 | 结果 |
|---|---|---|
| 合计容量 | 1.125 + 1.125 + 0.5625 = 2.8125 KB | 与报告「RTT SRAM Size=2.8125KB」一致 ✓ |
| module 数量 | 3 个 module | 与报告「consist of 3 modules」一致 ✓ |
| u_dp_rtt_ramx_0 单模块容量 | 128 bit × 72 bit = 9216 bit = 1152 Byte = 1.125 KB | 与表格 1.125 一致 ✓ |
| u_dp_rtt_ramx_1 单模块容量 | 128 bit × 72 bit = 9216 bit = 1152 Byte = 1.125 KB | 与表格 1.125 一致 ✓ |
| u_dp_rtt_ramx_2 单模块容量 | 128 bit × 36 bit = 4608 bit = 576 Byte = 0.5625 KB | 与表格 0.5625 一致 ✓ |
| 位域解码 | 0xEC0 = 0b1110_1100_0000；bit[11:5] = 0b1110110 = 0x76 = 118（< depth 128 ✓）；bit[4:0] = 0x0（在 0x0~0x13 范围内 ✓） | 与报告「bit[11:5]=rtt_addr[6:0]=0x76、bit[4:0]=width position=0x0」一致 ✓ |
| width position 映射容量 | _0：0x0~0x7 共 8 个位置 × 9 bit = 72 bit（= bus width 72 ✓）；_1：0x8~0xF 共 8 个位置 × 9 bit = 72 bit ✓；_2：0x10~0x13 共 4 个位置 × 9 bit = 36 bit ✓ | 与报告「fail on u_dp_rtt_ramx_0-bit[8:0]」及表格 bus width 自洽 ✓ |
| Address Multi 按字节偏移解释 | 0xEC0 = 3776 Byte，大于 RTT SRAM 合计 2880 Byte（2.8125KB） | **不一致**：0xEC0 不能直接解释为 RTT SRAM 内的字节偏移；报告未明示该字段的计量单位与编码方式，【待确认】 |

### 结论

- RTT SRAM 容量、module 数量、位域解码与 width position 映射全部自洽，未发现算术矛盾。
- 唯一无法闭合的是 Address Multi `0xEC0` 的计量单位：按字节偏移解释时超出 RTT SRAM 总容量，按报告给出的位域（rtt_addr[6:0] + width position[4:0]）解码则自洽。原值 0xEC0 保留，并标【待确认】。

## 当前缺失信息

- 失效样品数量、测试阶段、测试软件与平台版本、测试温度条件、协议分析仪型号。
- RTT SRAM 的 PFA（物理失效分析）结果 —— 报告仅建议进行 PFA（PDF p7），未提供结果。
- Address Multi 字段的计量单位/编码定义（见上【待确认】）。
- RTT SRAM 与 UPIU Mem 的归属关系（PDF p9 仅列出 SRAM 类型的纠错能力，未说明 RTT SRAM 归属）。
- 失效地址对应 RTT SRAM 单元的功能影响范围（该地址承载哪些 buffer 地址/长度信息）。