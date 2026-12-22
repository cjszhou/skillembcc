---
case_id: "FA-2026-002"
title: "品牌商B AVL 顺序读性能低于 250 MB/s 目标（LBA 连续但 PBA 不连续时 FW 仍选 sequential mode，只能执行 4K read）"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "SM2754BB1"
hardware_version: "unknown（报告仅记载样品为 Kioxia BiCS5 4-Plane DDP 128GB，未给出硬件版本号）"
firmware_version: "X0524, SVN, R54M-160174"
ufs_version: "UFS 2.2"
host_platform: "Raptor Lake Chromebook"
first_reported: "unknown（报告正文未给出失效发生日期；PDF 元数据 creationDate 为 2024-09-20）"
source_report: "Google_AVL_Performance_Drop_issue.pdf"
---

# 问题定义

## 客户/测试反馈

品牌商B（原报告客户为平台品牌商，已脱敏）AVL 性能测试中，**顺序读（seq. read, chunksize = 512KB）性能低于品牌商B AVL 目标 250 MB/s**，当前值 **115 MB/s**。反馈方为模组厂A（原报告客户栏位）。

## 影响范围

- 报告只给出单一测试项（seq read, chunksize=512KB）的当前值与目标值，未说明其他 7 个 AVL 测试项是否达标。
- 报告未给出失效样品数量、样机编号或批次信息（仅记载样品型号 Kioxia BiCS5 4-Plane DDP 128GB）。
- 报告未说明该现象是否影响其它平台或其它 FW 版本。

## 性能数据与算术校验

| 测试项 | chunksize | 报告当前值 | 目标值 | 差值 | 达标比例 | 校验 |
|---|---|---|---|---|---|---|
| seq read | 512KB | 115 MB/s | 250 MB/s（品牌商B AVL 目标） | 250 − 115 = 135 MB/s | 115 / 250 = 46% | 算术一致，无异常 |

其余 AVL 测试项（16k read、16k write、4k read、4k read qd4、4k write、4k write qd4、seq write）报告**未提供数值**，记 unknown。

## 发生条件与复现率

| 项目 | 报告原文 | 说明 |
|---|---|---|
| 测试范围 | 同一 1GB 数据范围（with the same 1GB data range） | p3、p5 |
| 测试序列（p3，8 步） | 16k read → 16k write → 4k read → 4k read qd4 → 4k write → 4k write qd4 → seq read (512KB, 当前 115 MB/s) → seq write (512KB) | 报告未给出各步数值 |
| 测试序列（p5，4 步） | 16k write → 4k write → 4k write qd4 → seq read (512KB, 当前 115 MB/s) | 与 p3 的 8 步序列不一致，报告未说明原因【待确认】 |
| 复现率 | unknown | 报告未给出复现次数或失败比例 |

## 批次、样品与测试阶段

- 样品：Kioxia BiCS5 4-Plane DDP (128GB)，1 个型号描述；**报告未给出样品数量、编号、批次或 Lot**。
- 测试阶段：品牌商B AVL 平台性能测试（Raptor Lake Chromebook），非 FT/CP 阶段。
- 报告未提供失效样品与良品的对照组。

## 已知版本和环境

| 项目 | 值 | 来源页 |
|---|---|---|
| Controller | SM2754BB1 | p2 |
| Spec | UFS 2.2 | p2 |
| FW Version | X0524, SVN, R54M-160174 | p2 |
| Sample | Kioxia BiCS5 4-Plane DDP (128GB) | p2 |
| Platform | Raptor Lake Chromebook | p2 |
| 客户 | 模组厂A（原报告客户栏位，已脱敏） | p2 |

## 当前缺失信息

- 原始 LBA→PBA 映射表（报告仅以 16 个 LBA 条目示意代表 1GB 范围，PBA 数值未标注单位）。
- 性能测试的原始 log、测试工具、队列深度与 precondition 细节。
- 修改后 FW 的版本号与改后 seq read 实测 MB/s（原报告只给出判据与示例）。
- 65% 阈值的推导依据（仿真、实测或经验值）。
- 250 MB/s 目标所对应的完整测试配置。
- 失效样品的数量、编号与批次。