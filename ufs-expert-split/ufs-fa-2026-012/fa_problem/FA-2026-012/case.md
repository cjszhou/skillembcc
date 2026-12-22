---
case_id: "FA-2026-012"
title: "UUHMGKH64GSBB 在 500e Gen5 MT8189 平台掉盘（大量 discard/unmap 打断 table GC 进 ROM code）"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "UUHMGKH64GSBB"
hardware_version: "unknown"
firmware_version: "H1（内部版本：Y0423）；复现测试使用 Y0423ES FW"
ufs_version: "unknown（PDF p3 器件表标题为「eMMC Info」，未给出协议版本；单体/系统复现使用 UFS2.2 64G&128G 样品）"
host_platform: "客户平台 500e Gen5 MT8189（Chipset MT8189）；单体复现平台 MTK6893；系统复现平台 MTK8189"
first_reported: "2025-11-11（报告署名日期；文件名日期为 1209，不一致，【待确认】）"
source_report: "UUHMGKH64GSBB with 500e Gen5 MT8189 掉盘问题1209.pdf"
---

# 问题定义

## 客户/测试反馈

- 客户/代工厂反馈（PDF p3）：代工厂A 上报 500e Gen5 MT8189 平台问题。问题流程：开 PSA 烧录 → SMT → 经过产线 Runin 测试 → PA stress 测试流程（S3 / Warmboot / Coldboot 各 500 cycle → 播放 video 1h 左右不开机；video 拷贝到本地，总共约 800M，总时长 12h）。
- Fail 概率：1/168；失效表现为无法进系统。
- 涉及方：品牌商A、代工厂A（原文公司名已按脱敏规则替换为别名）。

## 影响范围

- 器件：UUHMGKH64GSBB，Density 64G，FW Version H1（内部版本 Y0423）。
- 平台：500e Gen5 MT8189（Chipset MT8189）。
- 报告未提供受影响批次、出货时间范围与受影响机器数量。

## 发生条件与复现率

- 客户侧：PA stress 流程中 Fail 概率 1/168，表现为无法进系统（PDF p3）。
- 使用代工厂A 原始 FAIL 机器复现：开机卡在 BIOS 界面，无法进系统（PDF p4）。
- 单体复现（MTK6893，UFS2.2 64G&128G 各 3pcs + Y0423ES FW）：队列深度 ≥ 2 时，无论是否开启 PSA，大量压力 discard 均可复现（3pcs 全部 fail）；队列深度 = 1 时，不开 PSA 通过，打开 PSA 且加速（host latency 较短）时可打到 unmap issue（PDF p7）。
- 系统复现（MTK8189，UFS2.2 64G 1pcs + Y0423ES FW）：打开 PSA 连续擦除约 40min 打到掉盘；关闭 PSA 测试 6 轮，5 轮 pass、1 轮 fail（unmap 结束后 reboot 表现为掉盘）（PDF p8）。
- 关闭 PSA 下模拟大文件→小文件填充删除流程 60 轮，60 轮 pass（PDF p9）。
- 按客户 PA stress 流程（video / S3 500cycle / reboot 500cycle）及模拟客户测试流程，在开/不开 PSA 下均 PASS（PDF p10、p11）。

## 批次、样品与测试阶段

| 测试类别 | 平台 | 样品 | 变量 | 关键结果 |
|---|---|---|---|---|
| 客户现场 | 500e Gen5 MT8189 | UUHMGKH64GSBB 64G / FW H1（Y0423） | 客户 PA stress 流程 | Fail 概率 1/168，无法进系统（PDF p3） |
| 复现验证 | 代工厂A 原始 FAIL 机器 | 客户测试芯片 | 无 | 卡在 BIOS 界面；PA 见两次初始化，第二次初始化完成，read descriptor 分区异常（PDF p4） |
| PA / 示波器分析 | 同上 | fail sample | 无 | UFS 层卡 read flag / read descriptor；UniPro 层切速失败、持续 line reset；host RX 未见 HS-G3 切速成功（PDF p5、p6） |
| 单体复现 | MTK6893 | UFS2.2 64G&128G 各 3pcs + Y0423ES FW | PSA 开/关、Queue depth 1/2/8 | 用例组 1~8（PDF p7） |
| 系统复现 | MTK8189 | UFS2.2 64G 1pcs + Y0423ES FW | PSA 开/关、线程数 | 用例组 1~3 与 60 轮测试（PDF p8、p9） |
| 客户场景模拟 | MTK8189 | UFS2.2 64G 1pcs + Y0423ES FW | PSA 开/关 | PA stress 场景与模拟客户流程均 PASS（PDF p10、p11） |

## 已知版本和环境

- FW：H1（内部版本 Y0423）；复现测试使用 Y0423ES FW。
- 平台：客户 500e Gen5 MT8189（Chipset MT8189）；复现使用 MTK6893、MTK8189。
- 报告未提供 host 驱动版本、BIOS/Chrome Image 版本（PDF p4 中 BIOS Version/Chrome Image 列为「/」）。

## 测试数据表 1：单体复现（PDF p7，MTK6893，UFS2.2 64G&128G 各 3pcs + Y0423ES FW）

测试变量维度：PSA 开启/关闭；Queue depth（1/2/8）。单体测试 flow：1、顺序写一次全卡；2、全卡 4KB discard。

| 用例组号 | 容量 | 样品数量 | 是否开启 PSA | Queue depth | 测试结果 |
|---|---|---|---:|---|---|
| 用例组1 | 64G | 3pcs | 打开PSA，不加速（host latency 300~500us） | 1 | Pass |
| 用例组1 | 64G | 3pcs | 不开PSA，不加速 | 1 | Pass |
| 用例组1 | 64G | 3pcs | 打开PSA，加速 | 1 | Fail，#1 fail笔数为108159，fail时间为221s；#2 fail笔数为95968，fail时间为215s；#3 fail笔数为96048，fail时间为215s |
| 用例组2 | 64G | 3pcs | 不开PSA，加速 | 1 | Pass |
| 用例组3 | 128G | 3pcs | 打开PSA，加速 | 1 | Fail，#1 fail笔数为196095，fail时间为208s；#2 fail笔数为207206，fail时间为215s；#3 fail笔数为196143，fail时间为210s |
| 用例组4 | 128G | 3pcs | 不开PSA，加速 | 1 | Pass |
| 用例组5 | 64G | 3pcs | 打开PSA，不加速 | 8 | Fail，3pcs均为280笔unmap命令触发fail，fail时间约为5s |
| 用例组6 | 64G | 3pcs | 不开PSA，不加速 | 8 | Fail，单体未打开psa，qd8情况下，3pcs均为309笔unmap命令触发fail，fail时间约为5s |
| 用例组7 | 64G | 3pcs | 打开PSA，不加速 | 2 | Fail，3pcs均为255笔unmap命令触发fail，fail时间约为5s |
| 用例组8 | 64G | 3pcs | 不开PSA，不加速 | 2 | Fail，3pcs均为303笔unmap命令触发fail，fail时间约为5s |

- 报告总结（PDF p7）：1、当队列深度大于等于 2 时，无论是否开启 PSA，大量压力 discard 测试，芯片都会进入 rom code；2、当队列深度等于 1 时，不打开 PSA pass，打开 PSA 可以打到 unmap issue。原因是队列深度为 1 时 host 命令下发速度相对较慢，不开启 PSA 时 device 有机会做 auto BKOPS 和最后一笔 unmap 命令的 table GC。
- 算术/一致性校验：该表为用例结果表，无 in/out/yield 结构。可核对项：用例组5~8 每组 3pcs 的触发笔数报告写为「均为」同一数值（280 / 309 / 255 / 303），未给出单颗明细，无法逐颗核对；用例组1/3 的 fail 笔数按 #1/#2/#3 分列，报告未提供单颗时间戳明细。未发现内部数值矛盾，亦无法完成算术校验，【待确认】限于单颗明细缺失。

## 测试数据表 2：系统复现（PDF p8，MTK8189，UFS2.2 64G 1pcs + Y0423ES FW）

系统测试 flow：1、小文件填盘 95%（小文件随机大小 4KB~4MB）；2、全盘擦除这些小文件，idle 10min；录制 PA 观察擦除及 idle 流程。

| 用例组号 | 容量 | 样品数量 | 前置条件 | 线程数 | Unmap 总笔数 | 最大队列深度 | 测试结果 |
|---|---|---|---:|---|---:|---:|---|
| 用例组1 | 64G | 1pcs | 打开PSA | 1 | 110055 | 27 | Fail，表现为掉盘 |
| 用例组2 | 64G | 1pcs | 不开PSA | 1 | 45625 | 17 | Pass |
| 用例组2 | 64G | 1pcs | 不开PSA | 1 | 37990 | 20 | Pass |
| 用例组2 | 64G | 1pcs | 不开PSA | 1 | 113669 | 24 | Fail，unmap结束后reboot表现为掉盘 |
| 用例组3 | 64G | 1pcs | 不开PSA | 8 | 24882 | 30 | Fail |
| 用例组2 | 64G | 1pcs | 不开PSA | 1 | / | / | Pass |
| 用例组2 | 64G | 1pcs | 不开PSA | 1 | / | / | Pass |
| 用例组2 | 64G | 1pcs | 不开PSA | 1 | / | / | Pass |

- 报告总结（PDF p8）：1、打开 PSA，连续擦除 40min 左右，打到掉盘问题。线程=1 时关闭 PSA，测试 6 轮，5 轮 pass。不开 PSA 仍有几率出现掉盘现象，持续新进入的 unmap 命令打断 table GC，造成 system block 不足，UFS 进入 rom code。
- 表格按原文行序转录（用例组3 出现在用例组2 的剩余行之前）。用例组2 共 6 行，与正文「测试 6 轮，5 轮 pass」一致（5 行 Pass、1 行 Fail）。
- 算术校验：该表为用例结果表，无 in/out/yield 结构；可核对项为「用例组2 行数 = 6 轮」与「Pass/Fail 计数 = 5/1」，与正文一致 ✓。用例组2 后 3 行 unmap 笔数与队列深度原文记为「/」，无数据可校验。

## 测试数据表 3：系统复现（续）（PDF p9，MTK8189，UFS2.2 64G 1pcs + Y0423ES FW）

系统测试 flow：1、随机产生 4KB~10MB 的文件，每次填充固定 1G + 随机文件×100，多线程写入，填盘到容量剩余 10.5G；2、多线程删除所有小文件，确保每次清理后目录容量逐步增加；3、reboot。

| 用例组号 | 容量 | 样品数量 | 前置条件 | 线程数 | Unmap 总笔数 | 最大队列深度 | 测试结果 |
|---|---|---|---:|---|---:|---:|---|
| 用例组1 | 64G | 1pcs | 不开PSA | 8 | 715 | 24 | 60 cycle PASS |
| 用例组2 | 64G | 1pcs | 开启PSA | 8 | / | / | 60 cycle PASS |
| 用例组2 | 64G | 1pcs | 开启PSA | 8 | / | / | 60 cycle PASS |
| 用例组2 | 64G | 1pcs | 开启PSA | 8 | / | / | 60 cycle PASS |

- 报告总结（PDF p9）：关闭 PSA 场景下，模拟用户从大文件 1G 到填充各种小文件然后删除的操作，测试 60 轮，60 轮 pass。
- 算术校验：无 in/out/yield 结构；可核对项为「用例组1 + 用例组2 行数 = 4 行」与正文「测试 60 轮，60 轮 pass」的对应关系——正文所述 60 轮为同一 flow 的重复轮次，表格仅列出用例组行，轮次与表格行数不可直接对应，【待确认】（报告未说明 60 轮如何分配到用例组）。

## 测试数据表 4：客户系统行为分析（PDF p10，MTK8189，UFS2.2 64G 1pcs + Y0423ES FW）

系统测试场景：1、播放 video；2、S3 500cycle；3、reboot 500cycle。

| 测试场景 | 容量 | 样品数量 | 前置条件 | Unmap 总笔数 | 最大队列深度 | 测试结果 |
|---|---|---|---:|---|---:|---|---|
| 播放152M 大小video | 64G | 1pcs | 不开PSA | 43 | 1 | Pass |
| S3 500cycle | 64G | 1pcs | 不开PSA | 0 | 1 | Pass |
| reboot 500cycle | 64G | 1pcs | 不开PSA | 286 | 8，分布见右图 | Pass |
| 播放152M 大小video | 64G | 1pcs | 开启PSA | / | / | Pass |
| S3 500cycle | 64G | 1pcs | 开启PSA | / | / | Pass |
| reboot 500cycle | 64G | 1pcs | 开启PSA | / | / | Pass |

- 报告总结（PDF p10）：不开 PSA 和开启 PSA 情况下，follow 客户 PA stress 测试流程测试结果均 PASS，怀疑客户非 PA stress 打到问题，而是其他异常的测试场景下发大量 unmap 命令，如磁盘整理、人为手动删除资料等（属分析推断）。
- 算术校验：无 in/out/yield 结构；同场景开/不开 PSA 各 1 行，共 6 行，与「均 PASS」一致 ✓。

## 测试数据表 5：模拟客户测试流程（PDF p11，MTK8189，UFS2.2 64G 1pcs + Y0423ES FW）

系统测试场景：1、烧录 image；2、后台下命令删除 test image（`futility gbb --set --flash --flags=0gooftool wipe_in_place`）；3、从 U 盘启动烧录 recovery image，进入开发者模式；4、500cycle S3；5、500cycle reboot；6、进入系统播放 video 1H；7、删除 video。

| 测试场景 | 容量 | 样品数量 | 前置条件 | Unmap 总笔数（删除 test image） | 最大队列深度 | 测试结果 |
|---|---|---|---:|---|---:|---|---|
| 模拟客户测试场景 | 64G | 1pcs | 不开PSA | 48 | 1 | Pass |
| 模拟客户测试场景 | 64G | 1pcs | 开启PSA | / | / | Pass |

- 报告总结（PDF p11）：不开 PSA 与开启 PSA 情况下，模拟客户测试流程结果 PASS。
- 算术校验：无 in/out/yield 结构；2 行均 Pass，与结论一致 ✓。

## 当前缺失信息

- 升级后 FW 的版本号与升级后复测记录（报告仅称「升级 FW 可以解决问题」）。
- 器件标签矛盾的解释：PDF p3 表头为「eMMC Info」，但分析在 UFS/UniPro 层进行（【待确认】）。
- 「table block 不足」的量化数据（system block spare 计数、table GC 触发次数与时间线）。
- host 下发超过 7168 笔 unmap 命令的原始统计记录（PDF p6 为结论性描述，未附统计表）。
- 客户现场实际触发场景的 PA 抓包与 RMA log（报告对现场触发场景为「怀疑」，PDF p10）。
- 报告日期（2025/11/11）与文件名日期（1209）不一致的原因。