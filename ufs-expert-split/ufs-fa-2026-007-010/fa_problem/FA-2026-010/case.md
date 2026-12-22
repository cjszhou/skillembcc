---
case_id: "FA-2026-010"
title: "M5 平台 Shmoo 电压测试 ROS：IR drop 频繁导致 VDET 反复 release 与 program"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "SM2754BB"
hardware_version: "unknown（报告仅记载样品为 Bics5 4-Plane DDP 128GB，未给出硬件版本号）"
firmware_version: "R54M-138597"
ufs_version: "unknown（报告未标注 UFS 版本）"
host_platform: "M5"
first_reported: "W0817（原始文件名日期代码；报告封面与正文均未标注日期，PDF 元数据 creationDate 为 2023-08-17，与 W0817 一致）"
source_report: "SM2754_BICS5_UnionMem_M5ShmooVCC_ROS_W0817.pdf"
---

# 问题定义

## 客户/测试反馈

在 **M5** 平台对 **SM2754BB / FW R54M-138597 / Bics5 4-Plane DDP 128GB** 样品执行 **Shmoo Voltage Test（电压 Shmoo 测试）** 时出现失效：

- **Fail Symptom: ROS (run out of spare)**（来源：PDF p2）。

客户归属：**模组厂A / 模组厂B（原文标注不一致）**——报告标题与正文所属客户为「模组厂A」，而封面水印标注的客户为「模组厂B」，报告未说明该差异，标【待确认】。

## 影响范围

- 报告未给出失效样品数量、样品编号、批次（Lot）或良品对照组。
- 报告未说明该现象是否影响其它平台、其它 FW 版本或其它 NAND 配置。
- 报告未给出 Shmoo 压测的样本台数、复现次数或失败比例（复现率 unknown）。
- 报告未说明 ROS 发生后设备的最终状态（是否可恢复、是否影响数据完整性）。

## 发生条件与复现率

| 条件项 | 报告原文 | 来源页 | 结构化说明 |
|---|---|---|---|
| 复现流程 | "Duplicate Flow : Shmoo Voltage Test" | p2 | 通过 Shmoo 电压扫描测试复现 |
| 触发条件 | "If IR drop very often, \"VDET release and program\" occurs frequently then causing FW enters ROS(run out of spare)." | p4 | IR drop 非常频繁时，VDET release 与 program 频繁发生 |
| 报告定性 | "This is the failed scenario of [模组厂A] stress test case"（引文中客户名以 [ ] 替换，原文拼写为模组厂A 名称的变体，疑为笔误） | p4 | 报告将该现象定位为模组厂A 压力测试用例的失效场景 |
| Shmoo 扫描参数 | 未给出 | — | 电压扫描范围、步进、每档驻留时间均 unknown |
| 复现率 | 未给出 | — | unknown（报告只描述机制，未给出复现次数/比例） |

## VDET 策略对照与数值校验

| 项目 | 原始策略（p3） | 修改后策略（p5、p6） | 校验 |
|---|---|---|---|
| VRR（rising reference voltage，上升参考电压） | 2.2V（= VFR） | 2.3V | 修改后 VRR 高于 VFR |
| VFR（falling reference voltage，下降参考电压） | 2.2V | 2.2V（保持不变） | 与 p5 文字 "VFR (2.2V)" 一致 |
| VRR − VFR（迟滞量） | 0V | 0.1V（2.3 − 2.2） | 原始策略无迟滞；算术一致 |
| VDET Detecting time（检测时间） | 1.08us | 1.08us | p3 与 p5 一致，未变更 |
| VCC Good → not Good | VCC < VFR（原文写作 "VCC < VRF"）持续 1.08us | 条件文字与 p3 相同 | 原文 VRF/VFR 混用，未定义 VRF【待确认】 |
| VCC not Good → Good | VCC ≥ VRR 持续 1.08us | 条件文字与 p3 相同，但 VRR 提升至 2.3V | 算术一致 |
| IR drop 时是否 release VDET | 会 release 并 program（p4） | FW 不会 release VDET（p6） | 行为改变，与 VRR 提升一致 |

- 报告**不含 in/out/yield/Bin 类测试统计表**，无良率或 Bin 分布数据，因此无该类算术校验项。
- 报告未给出 ROS 计数、IR drop 频率、VDET release 次数或 VCC 跌落幅度，无法做定量校验。

## 批次、样品与测试阶段

- 样品：Bics5 4-Plane DDP 128GB（1 个型号描述）；**报告未给出样品数量、编号、批次或 Lot**。
- 测试阶段：M5 平台 Shmoo Voltage Test 压力测试，非 FT/CP 阶段。
- 报告未提供失效样品与良品的对照组，也未说明测试前置状态（precondition）。

## 已知版本和环境

| 项目 | 值 | 来源页 |
|---|---|---|
| Device（主控） | SM2754BB | p2 |
| FW Version | FW R54M-138597 | p2 |
| Sample（样品） | Bics5 4-Plane DDP 128GB | p2 |
| Platform | M5 | p2 |
| Duplicate Flow | Shmoo Voltage Test | p2 |
| Fail Symptom | ROS (run out of spare) | p2 |
| 客户 | 模组厂A / 模组厂B（原文标注不一致，见 p1 水印与标题） | p1、p4 |
| UFS 版本 | unknown | — |

## 当前缺失信息

- 修改后 FW 版本号、修改内容清单（VRR 阈值与「不 release VDET」逻辑的实现位置）与改后重跑 Shmoo 压测的通过记录。
- VCC 原始波形（示波器/PA）数据；p3–p6 的时序图未标注是否为实测波形。
- ROS 计数、IR drop 频率与幅度、VDET release 次数等定量数据。
- Shmoo 电压扫描范围、步进、每档驻留时间与测试轮次。
- 失效样品数量、编号、批次与对照组。
- IR drop 的物理来源（平台供电、负载瞬态或测试夹具）。
- 客户归属不一致（标题所属客户为模组厂A vs 封面水印客户为模组厂B）的原因【待确认】；原文 VRF/VFR 混用的定义【待确认】。