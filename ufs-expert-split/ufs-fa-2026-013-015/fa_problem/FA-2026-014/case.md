---
case_id: "FA-2026-014"
title: "WriteBooster 写性能掉速（PSA 状态未切 soldered）"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "SM2754B"
hardware_version: "unknown（报告未给出硬件/封装版本；NAND 为 Bics5 SDP/DDP）"
firmware_version: "Y0423"
ufs_version: "unknown"
host_platform: "RM730 MT8189"
first_reported: "unknown（报告页面未出现任何日期）"
source_report: "WB_Performance_Drop_FA_report_Y1028.pdf"
---

# 问题定义

## 客户/测试反馈

- 客户（模组厂A，原报告 Customer 字段）反馈 WB（WriteBooster）写性能掉速，报告为控制器原厂出具的 FAR（PDF p1、p2）。
- Fail Description（PDF p2）：
  - 执行命令 `dd if=/dev/zero of=/home/user/testfile bs=8M count=100 oflag=direct`，write performance 掉速；
  - 读取寄存器，发现 fail 颗粒 `bAvailableWBBufSize` 最高只能到 0x01。
- Fail Rate：100%(2/2)（PDF p2）。
- 报告未提供客户原始邮件/issue 描述，也未提供性能量化数据（掉速前后的 MB/s 或耗时）。

## 影响范围

- Controller：SM2754B；NAND：Bics5 SDP/DDP；FW Version：Y0423；Platform：RM730 MT8189；Product Market：UFS；OS：Android（PDF p2）。
- Fail Rate 100%(2/2)，即 2 颗样品全部失效（PDF p2）。
- Production status：N/A（PDF p2）。
- 报告未提供受影响批次、料号、装机数量与出货时间范围。

## 发生条件与复现率

- 复现命令：`dd if=/dev/zero of=/home/user/testfile bs=8M count=100 oflag=direct`（8M × 100 = 800MB 直写）（PDF p2）。
- Fail Rate：100%(2/2)（PDF p2）。
- 报告给出的触发条件（PDF p3）：host 在新的 power cycle 之后、下发第一笔写命令之前发送 enter hibernate；此场景下 SMI FW 策略不会把 PSA state 改为 soldered。
- 报告未提供 enter/exit H8 的时序记录、power cycle 次数、温度条件与更详细的复现步骤。

## 批次、样品与测试阶段

| 项目 | 内容 | 来源 |
|---|---|---|
| Controller | SM2754B | PDF p2 |
| NAND | Bics5 SDP/DDP | PDF p2 |
| FW Version | Y0423 | PDF p2 |
| Customer | 模组厂A（原报告 Customer 字段，已脱敏） | PDF p2 |
| Platform | RM730 MT8189 | PDF p2 |
| Product Market | UFS | PDF p2 |
| Production status | N/A | PDF p2 |
| OS | Android | PDF p2 |
| Fail Rate | 100%(2/2) | PDF p2 |

- 报告未提供测试阶段（如 EVT/DVT/PVT）、批次、Lot、样品料号与失效样品编号。

## 已知版本和环境

- Controller SM2754B、NAND Bics5 SDP/DDP、FW Y0423、平台 RM730 MT8189、OS Android、Product Market UFS（PDF p2）。
- 报告未提供 UFS 协议版本、host 驱动/OS 版本号、WriteBooster 配置参数（如 WB buffer size 设定、dPSAMaxDataSize）与 host 侧 PSA 配置流程文档。

## 测试数据表 1：PSA State 与 Device handle（PDF p4）

页面结论（PDF p4）：当 PSA 处于 pre-soldering(0x1) 与 loadcomplete mode(0x2) 时，F/W 会把所有数据保留在 SLC block 并跳过 background operation，以防止数据损坏。

| PSA State | Device handle |
|---|---|
| Off (0x00) | PSA is not config |
| Pre-soldering(0x1) | PSA enable and data-in<br>Case1: host data size <= dPSAMaxDataSize<br>　Host can write data and device will keep data on the SLC<br>Case2: host data size > dPSAMaxDataSize<br>　PSA mode will be cleared (unlock) |
| Loading Complete(0x2) | Case 1: device will set to locked state to keep data on the SLC block<br>Case 2: return error to host |
| Soldered(0x3) | Device is already post-soldering and clear PSA state |

- 表格已按原文整块转录（含 Case1/Case2 的条件文字与缩进层级）。
- 算术校验：该表为 PSA 状态定义表，无 in/out/yield 结构，**算术校验不适用**；可核对项为状态码与状态名的对应关系（0x00/0x1/0x2/0x3 各一行，共 4 行），与原文一致 ✓。
- 用词不一致（按原文保留，【待确认】）：同页正文写作「loadcomplete mode (0x2)」，表格中对应状态写作「Loading Complete(0x2)」。

## 测试数据表 2：失效率统计（PDF p2）

| 统计项 | 报告值 | 算术校验 |
|---|---|---|
| Fail Rate | 100%(2/2) | 2/2 = 100% ✓ 一致 |

- 报告未提供 in/out、各 Bin 数量或分阶段（FT1/FT2）数据。

## 当前缺失信息

- 修复后的 FW 版本与复测/验证记录（PDF p7 仅给出 Solution，未提供复测数据）。
- 性能量化数据：掉速前后的 MB/s 或耗时曲线，以及性能掉速与 `bAvailableWBBufSize` 的对应关系。
- `bAvailableWBBufSize` 的原始寄存器 dump/截图与其时间曲线（报告仅给出「最高只能到 0x01」的文字描述）。
- 失效样品的 PSA state 读取记录与读取方法（PDF p5 称失效样品 PSA state 处于 soldered(0x3)，未附寄存器读取证据）。
- enter/exit H8 的时序记录与 power cycle 次数；host 侧 PSA 配置流程文档。
- 报告日期（报告页面未出现任何日期；文件名 Y1028 与 PDF 元数据 2025-10-28 未作为报告日期采用）。
- UFS 协议版本、样品料号与数量明细、WriteBooster/PSA 相关配置参数。