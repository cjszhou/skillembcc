---
case_id: "FA-2026-009"
title: "MTK6893 平台随机写压测（极大主机延迟 + 随机地址频繁跨 2GB）导致 table block 数超阈值进入 FATAL error protection"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "SM2754BB"
hardware_version: "unknown（报告仅记载样品为 Bic5 4-Plane DDP 128GB，未给出硬件版本号）"
firmware_version: "R54M-138597"
ufs_version: "unknown（报告未标注 UFS 版本）"
host_platform: "MTK6893"
first_reported: "W0413（报告封面标注的日期代码；PDF 元数据 creationDate 为 2023-04-14、原始文件名为 W0414，与封面 W0413 不一致，标【待确认】）"
source_report: "SM2754_BIC5_UnionMem_MTK6893_RandWrite_Fail_Issue_W0414.pdf"
---

# 问题定义

## 客户/测试反馈

客户（原报告客户栏位，已脱敏为「模组厂A」）在 **MTK6893** 平台对 **SM2754BB / FW R54M-138597 / Bic5 4-Plane DDP 128GB** 样品执行 **Rand Write（随机写）3~4 小时**压测，出现失效：

- **Table Block number over threshold to enter FATAL error protection**（table block 数量超过阈值，进入 FATAL error protection）（来源：PDF p2）。

## 影响范围

- 报告未给出失效样品数量、样品编号、批次（Lot）或良品对照组。
- 报告未说明该现象是否影响其它平台、其它 FW 版本或其它 NAND 配置。
- 报告未给出压测的样本台数、复现次数或失败比例（复现率 unknown）。
- 报告未说明 FATAL error protection 触发后的设备状态与数据完整性影响。

## 发生条件与复现率

| 条件项 | 报告原文（PDF p3） | 结构化说明 |
|---|---|---|
| 主机侧速率/延迟 | "With huge host latency(about 16KB/s)" | 主机延迟极大，报告给出的数值为 16KB/s；该数值为速率单位而非时间单位，量名与单位不匹配【待确认】 |
| 地址特征 | "The rand address should always cross 2GB frequently." | 随机地址需频繁跨越 2GB 边界；报告未给出跨越频率或统计方法 |
| 复现过程约束 | "In the duplicate process, host should always rand write with huge host latency, if leave write flow, the fail symptom would be disappear. For example, host idle or send erase command." | 复现过程中 host 必须持续以极大延迟随机写；一旦离开写流程（例如 host idle 或发送 erase 命令），失效现象即消失 |
| 复现率 | 未给出 | unknown（报告只描述复现条件，未给出复现次数/比例） |

## 量化参数与算术校验

| 参数 | 报告值 | 来源页 | 校验 |
|---|---|---|---|
| 测试时长（Test Item） | Rand Write 3~4 hours | p2 | 区间值，无单点值，无法计算偏差 |
| host 延迟（原文 latency） | 约 16KB/s | p3 | 量名（latency）与单位（KB/s）不匹配，保留原值并标【待确认】 |
| 地址边界 | 2GB | p3 | 仅给边界值，未给跨越频率 |
| table block 阈值 | 未给出具体数值 | p2 | 原文只写 "over threshold"，阈值与实际计数值均未提供 |
| 失效判定 | 进入 FATAL error protection | p2 | 定性判定，无量化判据 |

- 本报告**不含 in/out/yield/Bin 类测试统计表**，无良率或 Bin 分布数据，因此无该类算术校验项。
- 报告亦未提供 table block 实际计数值与其阈值，无法复核「超过阈值」的量化幅度。

## 批次、样品与测试阶段

- 样品：Bic5 4-Plane DDP 128GB（1 个型号描述）；**报告未给出样品数量、编号、批次或 Lot**。
- 测试阶段：客户平台（MTK6893）随机写压力测试（Rand Write 3~4 小时），非 FT/CP 阶段。
- 报告未提供失效样品与良品对照组，也未说明压测前置状态（precondition）。

## 已知版本和环境

| 项目 | 值 | 来源页 |
|---|---|---|
| Device（主控） | SM2754BB | p2 |
| FW Version | FW R54M-138597 | p2 |
| Sample（样品） | Bic5 4-Plane DDP 128GB | p2 |
| Platform | MTK6893 | p2 |
| Test Item | Rand Write 3~4 hours | p2 |
| Fail Symptom | Table Block number over threshold to enter FATAL error protection | p2 |
| 客户 | 模组厂A（原报告客户栏位，已脱敏） | p1、p2 |
| UFS 版本 | unknown | — |

## 当前缺失信息

- FW log / UART log、table block 实际计数值与其阈值、FATAL error protection 的触发时刻记录。
- seal 与 G.C. 的执行次数、时序与交替情况统计（报告只给出「会持续执行 seal」的定性描述）。
- 复现环境细节：主机工具与脚本、队列深度、LBA 范围、2GB 跨越频率、16KB/s 的测量方式。
- 修改后 FW 版本号、修改内容（检查机制的具体判据）与改后复测记录。
- 失效样品数量、编号、批次与对照组。
- 报告封面日期代码 W0413 与文件名/元数据 W0414 不一致的原因【待确认】。