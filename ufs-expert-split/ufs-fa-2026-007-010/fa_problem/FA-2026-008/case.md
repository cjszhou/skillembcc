---
case_id: "FA-2026-008"
title: "工厂流程 FT3 Get BIN Level Fail（VU Command 0x40C3 只向 Host 传输 4KB 数据）"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "SM2754BB"
hardware_version: "unknown"
firmware_version: "R54M-138597"
ufs_version: "unknown"
host_platform: "SM3350 + MP Tool（Factory Flow）"
first_reported: "W0413（报告封面周代号；源文件名 W0414；PDF 元数据创建日期 2023-04-14）【待确认】"
source_report: "SM2754_BIC5_UnionMem_FactoryFlow_FT3GetBINLevelFail_W0414.pdf"
---

# 问题定义

报告（封面周代号 W0413）记录 SM2754BB + BiC5 4-Plane DDP 128GB 样品在工厂流程（Factory Flow）中，使用 SM3350 + MP Tool 平台执行 FT3 阶段时出现的 get BIN level fail 问题：

- **失效现象**：MP tool feedback get BIN level fail（MP Tool 反馈获取 BIN level 失败）（p2）。
- **失效条件**：bad block 过多时会在 get BIN level 流程 fail（p3）。
- **报告主张的根因**：VU Command `0x40C3`（Get Bad Block Detail Information）只向 Host 传输 4KB 数据，样品 bad block 过多时会让 MP Tool 检查 BIN level fail（p3）。
- **报告给出的解决方案**：该 VU 改为按 4KB 对齐，Host 决定传输长度时只需按 4KB 对齐（p3）。

报告只给出根因与解决方案，**未提供任何修复后的复测或验证记录**，因此本案例状态为 `root-cause-candidate`、根因状态为 `candidate`。

## 客户/测试反馈

- 失效现象由 MP Tool 侧反馈，报告原文为「MP tool feedback get BIN level fail」（p2）；报告未给出客户原文描述、投诉编号或客户栏位文字。
- 报告页面带水印「原报告标注：客户机密（已脱敏）」。
- 报告未提供 MP Tool 的报错码、报错文本或日志片段（`unknown`）。

## 影响范围

- 阶段范围：工厂流程 FT3（报告标题「FT3 Get BIN Level Fail」、平台「SM3350 + MP Tool (Factory Flow)」）（p1、p2）。
- 样品范围：Bic5 4-Plane DDP 128GB（p2）。
- 触发范围：bad block 过多的样品（原文 "If there are too many bad block"），报告未给出 bad block 数量阈值（`unknown`）（p3）。
- 失效数量/比例：报告未提供（`unknown`）；报告未给出受测数量、失效数量或 Bin 分布。
- 报告未说明影响的出货批次、机型或 Lot 号（`unknown`）。

## 发生条件与复现率

- 触发条件（报告原文，p3）：`If there are too many bad block, it would be fail on get BIN level flow.`
- 报告未给出 bad block 数量的判定阈值，也未给出触发失效所需的最小 bad block 数量（`unknown`）。
- 复现率、复现次数、是否可稳定复现：报告未提供（`unknown`）。
- 报告未提供失效样品清单或样品编号（`unknown`）。

## 测试统计（报告未提供数据表）

| 项目 | 报告给出的信息 | 算术校验 | 来源页 |
|---|---|---|---|
| 测试阶段 | FT3（工厂流程，SM3350 + MP Tool） | 不适用 | p1、p2 |
| 受测数量（in） | 报告未提供（`unknown`） | 无法校验 | — |
| 失效数量 | 报告未提供（`unknown`） | 无法校验 | — |
| 良率 / Fail Rate | 报告未提供（`unknown`） | 无法校验 | — |
| 各 Bin 数量 | 报告未提供（`unknown`） | 无法校验 | — |
| bad block 数量 | 报告仅定性写「too many bad block」，未给数值 | 无法校验 | p3 |

说明：本报告为定性分析页（Summary + Fail Description），**不含任何测试数据表、Bin 分布或良率数字**，因此无可执行的算术校验项；上表如实登记为 `unknown`，未用经验值填补。

## 批次、样品与测试阶段

| 项目 | 报告给出的信息 | 来源页 |
|---|---|---|
| 测试阶段 | FT3（工厂流程 Factory Flow，SM3350 + MP Tool） | p1、p2 |
| 样品规格 | Bic5 4-Plane DDP 128GB | p2 |
| 样品数量 / 编号 | `unknown` | — |
| bad block 数量 | 仅定性描述「too many bad block」，无数值 | p3 |
| Lot / wafer / die 坐标 | `unknown` | — |
| 温度条件 | 报告未提供（`unknown`） | — |

## 根因与解决方案（报告主张，p3）

| 项目 | 报告原文（要点） | 中文说明 | 来源页 |
|---|---|---|---|
| Fail Condition | If there are too many bad block, it would be fail on get BIN level flow. | bad block 过多时会在 get BIN level 流程 fail | p3 |
| Root cause | The VU Command 0x40C3 (Get Bad Block Detail Information) only transfer 4KB data to Host, it would let MP Tool check BIN level fail if the sample has too many bad block. | VU Command `0x40C3`（Get Bad Block Detail Information）只向 Host 传输 4KB 数据；样品 bad block 过多时，会让 MP Tool 检查 BIN level 失败 | p3 |
| 引用文档 | The document of SM2754 VU Command 规格文件（内部文档，名称已脱敏）, it would explain VU Command 0x40C3 format.（版本信息 v0.2_W0321） | 该内部规格文件说明 VU Command `0x40C3` 的格式（原文件名含客户简称，已脱敏） | p3 |
| Solution | This VU would modify as align 4KB, It means the host could decide the transfer data length only need to align 4KB. | 该 VU 改为按 4KB 对齐；即 Host 决定传输数据长度时只需按 4KB 对齐 | p3 |

报告未给出：VU `0x40C3` 的完整命令格式、实际传输数据量与 BIN level 数据所需长度的对应关系、bad block 信息条目大小与 4KB 对齐后的长度关系（`unknown`）。

## 已知版本和环境

| 项目 | 报告给出的信息 | 来源页 |
|---|---|---|
| 主控 Device | SM2754BB | p2 |
| FW 版本 | FW R54M-138597 | p2 |
| 样品 | Bic5 4-Plane DDP 128GB | p2 |
| 平台 | SM3350 + MP Tool（Factory Flow） | p2 |
| MP Tool 版本 | `unknown` | — |
| UFS 协议版本 | `unknown` | — |
| 硬件版本 | `unknown` | — |
| 引用文档版本 | SM2754 VU Command 规格文件（内部文档，名称已脱敏）v0.2_W0321 | p3 |

## 当前缺失信息

- 失效样品数量、失效比例与受测数量（`unknown`）。
- bad block 数量分布、bad block 规格阈值，以及触发失效的最小 bad block 数量（`unknown`）。
- VU Command `0x40C3` 的完整格式与实际传输数据量（报告仅说明「只传输 4KB」，未给实际观测值）（`unknown`）。
- MP Tool 侧报错码、报错文本与日志片段（`unknown`）。
- BIN level 数据结构与所需传输长度、4KB 对齐后的长度关系（`unknown`）。
- Lot / wafer / die 坐标、样品编号、UFS 协议版本、硬件版本、MP Tool 版本（`unknown`）。
- 修复后（VU 改为 4KB 对齐）的 MP Tool 复测/验证记录（报告未提供）。
- 报告日期口径：封面 W0413 与文件名 W0414 不一致（【待确认】）。
- 替代假设（如样品 BIN level 信息本身缺失、MP Tool 检查逻辑缺陷、bad block 数量超出筛选规格）的评估——报告未评估。