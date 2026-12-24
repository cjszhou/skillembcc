---
case_id: "FA-2026-016"
title: "S3 测试蓝屏/黑屏（UniPro Relink Flow 中 FTL FBL 流程触发 hang）"
status: "root-cause-verified"
sensitivity: "confidential"
product_id: "RM750 / RUGMGKH128DBB"
hardware_version: "RUGMGKH128DBB 128GB"
firmware_version: "G3（量产 FW）；调试用 TFW 系列 Y0213 ~ Y0228-V3"
ufs_version: "UFS3.1"
host_platform: "100W/300W Gen4（Intel Alder Lake-N100/N200），BIOS L3CN38WW；OS Win10 22H2 19045.2728 / Win11 24H2 26100.1150"
first_reported: "2025-01-27"
source_report: "[内部]RM750 UFS3.1 BSOD In S3 Test Analysis....pdf"
---

# 问题定义

## 客户/测试反馈

- 客户：代工厂B（重庆）、品牌商A（PDF p3）。
- 反馈日期：2025.1.27，代工厂B 反馈（PDF p3）。
- 反馈内容：使用模组厂A RM750 UFS3.1 `RUGMGKH128DBB` 在 100W/300W Gen4 平台上进行 PCR 导入测试时，遇见 S3 测试蓝屏和黑屏现象（PDF p3）。
- 客户补充（PDF p3 原文）：客户 QT 测试时遇到 2pcs fail（1pcs BSOD、1pcs blackscreen），RD 初步分析「随 UFS 走」（原文含人员称呼，已脱敏为责任人A），请双方 RD 节后一起 debug。
- 失效现象：S3 测试中平台有概率发生蓝屏和黑屏；蓝屏 Stop Code 为 `CRITICAL_PROCESS_DIED`；**交叉测试中 Fail 现象跟随 UFS 走**（PDF p5）。
- 测试工具：代工厂B 自研的 S3 测试 Tool「wililongRun test Tool」（窗口标题 wililongRun - 代工厂B Long Run Tool，版权行 Copyright © 代工厂B, 2017-2023）（PDF p4）。

## 影响范围

| 维度 | 报告给出的信息 | 来源 |
|---|---|---|
| 受影响平台 | 100W/300W Gen4 平台（Intel Alder Lake-N100 / N200，Chipset Adlerlake-N） | PDF p3、p7 |
| 受影响器件 | 模组厂A `RUGMGKH128DBB` 128GB、FW G3 | PDF p3 |
| 受影响 OS | Win10 22H2 19045.2728（高复现）；Win11 也出现过黑屏/蓝屏记录 | PDF p3、p6 |
| 失效形态 | 蓝屏（Stop Code `CRITICAL_PROCESS_DIED`）与黑屏 | PDF p3、p5 |
| 同平台友商对比 | #2 平台：模组厂A 蓝屏，竞品厂商A PASS、竞品厂商B PASS；#3 平台：模组厂A PASS，竞品厂商A NA、竞品厂商B NA | PDF p7 |
| 业务影响范围（整机出货量、Lot 范围） | unknown（报告未提供） | — |

## 发生条件与复现率

### 平台级失效率（PDF p3）

| 项目 | 数值 | 校验 |
|---|---:|---|
| 测试平台总数 | 12 | 分母 |
| Fail 平台数（2F） | 2 | 分子 |
| 未 Fail 平台数 | 10 | 2 + 10 = 12，与分母一致 |
| Fail Rate | 2F/12 ≈ 16.7%（平台级） | 2/12 = 16.67%，一致 |
| 蓝屏/黑屏分别概率 | 未作记录（原文：黑屏和蓝屏都有在 2 个平台上出现过，具体概率未作记录） | — |

### 复现条件与复现率（PDF p5、p6、p4）

| 条件 | 结果 | 来源 |
|---|---|---|
| Win10-22H2-2728 系统 | 更容易复现蓝屏和黑屏，**500 Cycle 内 100% 复现** | PDF p6 |
| Fail 平台 Lan Update 到 Win10-22H2-5487 | 无蓝屏和黑屏现象 | PDF p6 |
| Fail 平台切换到 Win11 24H2 1150 | 无蓝屏和黑屏现象 | PDF p6 |
| S3 测试 Flow（PDF p5） | 唤醒（3s ?）→ Delay 60s → Check Device States（8s ?）→ Delay 30s → Sleep 60s → 唤醒 | PDF p5 |
| 测试工具配置（PDF p4） | Sleep Time 60 (sec)；Delay Before Save Expected File / Delay Before Sleep / Delay After Resumed 均为 15 (sec)；Timeout of Check Device Status Test 300；Stop Conditions：MAX LOOPS=500、MAX TIME=86400、MAX FAILS=1、MAX ERRORS=1 | PDF p4 |
| 首次测试规模 | 首次测试 500 Cycles（PDF p7 说明 3） | PDF p7 |

### 交叉测试（现象跟随样品走，PDF p5）

| 步骤 | 动作 | 结果 |
|---:|---|---|
| 1 | #1 / #2 平台 S3 测试 Fail | Fail（蓝屏/黑屏） |
| 2 | 解焊植球 | — |
| 3 | 在 Fail 平台上更换 S3 测试 PASS 的 UFS（解焊 + 植球 + 焊接） | 测试 500 Cycle × 2 轮 PASS |
| 4 | 换回 #1 / #2 原 Fail UFS（植球 / 焊接） | 复测再次 Fail |

该流程是「Fail 现象跟随 UFS 样品走」的关键证据：同一平台、同一 OS/BIOS 条件下，更换 UFS 后 500 Cycle × 2 轮 PASS，换回原 Fail UFS 后复现 Fail。

### 同平台友商 UFS 交叉测试（PDF p7）

| 编号 | #2 | #3 |
|---|---|---|
| 平台信息 | 100W-Intel Alder Lake-N200 | 300W-Intel Alder Lake-N100 |
| OS 版本 | Win10 pro-22H1 19045.2728 | Win11 pro 24H2 26100.1150 |
| BIOS 版本 | 品牌商A L3CN 38WW 20250103 | 品牌商A L3CN 38WW 20241212 |
| UFS 厂商型号 | 模组厂A `RUGMGKH128DBB`；竞品厂商A `KLUDG4UHGC-B0E1`；竞品厂商B `SDINFDO41281001` | 模组厂A `RUGMGKH128DBB`；竞品厂商A `KLUDG4UHGC-B0E1`；竞品厂商B `SDINFDO41281001` |
| 模组厂A 现场 Debug 复测（50+ Cycles） | 模组厂A：蓝屏；竞品厂商A：PASS；竞品厂商B：PASS | 模组厂A：PASS；竞品厂商A：NA；竞品厂商B：NA |

说明（PDF p7 原文）：
1. 同平台友商对比测试使用带 Socket 座子的 #2、#3 平台进行测试；
2. 优先测试 Win10，系统通过 Recovery 的方式安装到友商 UFS 中，Win11 的测试等 Win10 结果出来之后再评估是否需要测试；
3. 首次测试 500 Cycles。

校验：#2 平台 3 个 UFS 中 1 Fail / 2 PASS；#3 平台 3 个 UFS 中 1 PASS / 2 NA；与表中单元格一致，报告未提供该组测试的 Cycle 级良率。

## 批次、样品与测试阶段

| 项目 | 报告给出的信息 | 来源 |
|---|---|---|
| 测试阶段 | 客户 PCR 导入测试（100W/300W Gen4 平台） | PDF p3 |
| 测试对象 | 整机平台 + UFS 样品（#1、#2 为 Fail 平台；#3、#4 在部分复测中作为 PASS 平台） | PDF p5、p6、p20、p24 |
| 样品编号 | #1 ~ #8（PDF p6 测试日报表头可见 #1~#8 编号列） | PDF p6 |
| 失效样品（原 Fail UFS） | #1、#2 平台上的原 Fail UFS（解焊植球后用于交叉测试与换回复测） | PDF p5 |
| 修复验证样品 | #1、#2、#3、#4 共 4pcs Fail 平台，各 500 Cycle Pass | PDF p24 |
| Lot / 批次号 | unknown（报告未提供） | — |
| 样品总数与失效比例（样品级） | unknown（报告仅给出平台级 2F/12） | — |

## 已知版本和环境

| 项目 | 值 | 来源 |
|---|---|---|
| 器件料号 / 容量 | `RUGMGKH128DBB` / 128GB | PDF p3 |
| 量产 FW | G3（测试日报表中记为 CSFW X0820，描述「量产 FW」，S3 测试结果 蓝屏/黑屏） | PDF p3、p20 |
| 调试 FW（TFW 系列） | Y0213、Y0219、Y0224-V1、Y0225-V2/V3/V4/V5、Y0226-V6/V7/V8、Y0227-V1/V2、Y0228-V1/V2/V3、Y02281-V3 | PDF p20 |
| 平台 / Chipset | 100W/300W Gen4；Intel Alder Lake-N100 / N200；Chipset Adlerlake-N | PDF p3、p7 |
| OS | Win10 pro 22H2 19045.2728（高复现）；Win10 pro 22H1 19045.2728；Win11 pro 24H2 26100.1150 | PDF p3、p6、p7 |
| BIOS | L3CN38WW；品牌商A L3CN 38WW 20250103 / 20241212 | PDF p3、p7 |
| 测试工具 | 代工厂B 自研「wililongRun test Tool」；后期使用客户 QT 标准 S3 测试 Tool「EzautoRun」 | PDF p4、p20 |
| 关键寄存器 | `UFSDC_UNIPRO_INTR_STATUS_BIT7_UIC_CommandComplete_Flag`、`UFSDC_UNIPRO_STATUS_UIC_CommandComplete_Flag`、`UFSDC_DEVICE_CONTROL_STATUS_UCRDY` | PDF p22、p23 |

### TFW 调试结果（Win10 22H2 2728 版本，PDF p20，完整转录）

| FW 版本 | 描述 | S3 测试结果 | 备注 |
|---|---|---|---|
| CSFW X0820 | 量产 FW | 蓝屏/黑屏 | |
| TFW-Y0213 | Support Uart | PASS | |
| TFW-Y0219 | Add a 10ms delay before SSU response. | 452 Cycle 蓝屏 | |
| TFW-Y0224-V1 | Support Uart | 开机卡顿, 无法正常运行 | |
| TFW-Y0225-V2 | Support Uart | PASS | |
| TFW-Y0225-V3 | Support Uart | PASS | |
| TFW-Y0225-V4 | Support Uart | 复现蓝屏 | |
| TFW-Y0225-V5 | Support Uart | 开机卡顿, 无法正常运行 | |
| TFW-Y0226-V6 | Support Uart | PASS | |
| TFW-Y0226-V7 | Support Uart | 复现蓝屏 | |
| TFW-Y0226-V8 | Support Uart | 复现蓝屏 | 当下 Link lost event 举起，FW 要做 relink，但是 relink 到一半卡在 UniPro Task done |
| TFW-Y0227-V1 | Support Uart | Uart 功能异常，无 Uart 印出，复现蓝屏 | 关闭了 H8 唤醒时打印 Uart 的功能 |
| TFW-Y0227-V2 | Support Uart | PASS | 打开了 H8 唤醒时打印 Uart 的功能 |
| TFW-Y0228-V1 | Support Uart | 蓝屏 | SMI RD 在此处发现怀疑点 |
| TFW-Y0228-V2 | Support Uart | 首轮 855+ Cycle PASS（#2 平台） | 修正了 V1 版本中的怀疑点，Uart 部分无变化 |
| TFW-Y0228-V3 | 在 TFW-Y0228-V2 基础上移除 Uart 功能 | 首轮 657+ Cycle PASS（#1 平台） | 在 V2 版本基础上移除 Uart |
| TFW-Y02281-V3 | 同上 | 将 #1,#2,#3,#4 均 FFU 到 TFW-Y0228-V3 后使用客户 QT 标准 S3 测试 Tool EzautoRun 自动测试 S3 --- 500 Cycle PASS | V2 和 V3 首轮测试均 PASS，使用移除 Uart 功能的 TFW 进行放测 |

校验说明：
- 表中 FW 版本、描述、S3 测试结果、备注四列与 PDF p20 原表逐行核对一致。
- 最后一行原文写作「TFW-Y02281-V3」（疑为 TFW-Y0228-V3 的笔误），按原文保留，【待确认】。
- 该表未给出每行的测试平台、Cycle 总数与样品数（除已注明的 #1/#2 平台与 452/855+/657+/500 Cycle 外），无法做良率算术校验。

## 附录数据：PACP_EPR_ind UPIU 行为统计（PDF p27）

### 表1：8 组抓包的时间戳与间隔（列头按原文）

| 行项目 | Win10-2728 PASS | Win10-2728 PASS | Win10-2728 PASS | Win10-2728 PASS | Win10-2728 黑屏 | Win10-2728 黑屏0213 | Win10-2728 BSOD | Win11-PASS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| t Line-Reset (s) | 95.37914689 | 61.65961652 | 49646.81356 | 2760.555694 | 7552.148113 | 49746.62004 | 2861.348758 | 48265.30507 |
| t PACP_EPR_ind (s) | 95.40148082 | 61.6819372 | 49646.8419 | 2760.584019 | 7552.170437 | 49746.64838 | 2861.377096 | 48265.33341 |
| t Line-Reset (s) | 95.40410184 | 61.6845596 | 49646.84452 | 2760.586639 | 7552.173057 | 49746.65101 | 2861.379716 | 48265.63608 |
| △t(line-reset-EPR) ms | 22.333938 | 22.320674 | 28.336478 | 28.324456 | 22.323856 | 28.340304 | 28.338454 | 28.338028 |
| △t(EPR-line-reset) ms | 2.621018 | 2.622408 | 2.620526 | 2.620676 | 2.620212 | 2.624615998 | 2.61954 | 302.67003【待确认】 |

算术校验（以第 n 列两个时间戳之差与表中 △t 比较）：

| 列 | t(EPR) − t(Line-Reset) 计算值 | 表中 △t(line-reset-EPR) | 一致 | t(Line-Reset) − t(EPR) 计算值 | 表中 △t(EPR-line-reset) | 一致 |
|---|---:|---:|---|---:|---:|---|
| 1 | 22.33393 ms | 22.333938 | 是 | 2.62102 ms | 2.621018 | 是 |
| 2 | 22.32068 ms | 22.320674 | 是 | 2.62240 ms | 2.622408 | 是 |
| 3 | 28.340 ms | 28.336478 | 是（显示精度差异） | 2.620 ms | 2.620526 | 是 |
| 4 | 28.325 ms | 28.324456 | 是 | 2.620 ms | 2.620676 | 是 |
| 5 | 22.324 ms | 22.323856 | 是 | 2.620 ms | 2.620212 | 是 |
| 6 | 28.340 ms | 28.340304 | 是 | 2.630 ms | 2.624615998 | 是 |
| 7 | 28.338 ms | 28.338454 | 是 | 2.620 ms | 2.61954 | 是（显示精度差异） |
| 8 | 28.338 ms | 28.338028 | 是 | **302.670 ms** | **302.67003** | 是 |

【待确认】：第 8 列（Win11-PASS）的 △t(EPR-line-reset) = 302.67003 ms，与同列其他列约 2.62 ms 的量级不一致。经算术校验，该值与第 8 列时间戳差值一致（48265.63608 − 48265.33341 = 0.30267 s = 302.67 ms），说明并非转录错误，而是该次抓包中第二个 Line-Reset 与 PACP_EPR_ind 的实际间隔确为约 302.67 ms；是否属异常点需回查原始抓包。

### 表2：平台 PACP_EPR_ind UPIU 统计（PDF p27）

| 项目 | CPU | 系统 | UFS | 有无 PACP_EPR_ind | 备注 |
|---|---|---|---|---|---|
| 代工厂B 900W Gen4 便携本 | Intel_Alder Lake-N100/N200 | Win10/Win11 | UFS3.1 | 有 | S3 测试 |
| Raptor Lake 便携本 | Intel Raptor Lake-Core5-120U | ChromeOS | UFS3.1 | 无 | Suspend 测试 |
| 平板机型A | Intel_Alder Lake-N100 | Win11-22H2 | UFS3.1 | 无 | S3 测试 |
| V 系列 Windows 便携本 | Intel_Alder Lake-N100 | Win11 22H2 | UFS2.2 | 无 | Modern Standby |

表末结论（PDF p27）：S3 测试每次唤醒时都会发送 Line-Reset → PACP_EPR_ind → Line-Reset UPIU，各种 PASS/Fail 场景下 PACP_EPR_ind UPIU 出现的时机无特殊规律（即单看该 UPIU 出现时机不能区分 PASS/Fail）。

## 当前缺失信息

- Lot / 批次号、UFS 样品序列号与样品总数：报告未提供。
- 蓝屏与黑屏各自的失败概率：报告明确「具体概率未作记录」。
- 平台侧电源方案（Power IC Enable 使用 SLP-S3）是否最终被客户修改：报告仅给出建议，未记录修改结果。
- 修复后 FW 的正式版本号（放测版本）与量产导入状态：报告仅写「使用移除 Uart 功能的 TFW 进行放测」，未给出正式版本号与量产时间点。
- 客户侧主机内存/软件环境的诊断结果：报告未提供（DMP 分析仅给出可能原因）。
- p6 测试日报表的完整数据：内嵌图片分辨率不足，多数单元格不可辨，【待确认】。