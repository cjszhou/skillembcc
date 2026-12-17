---
case_id: "FA-2026-003"
title: "品牌商A S390 Raptor Lake Win11 平台大文件拷贝性能波动（UFS 混合读写下 FW 读优先策略）"
status: "root-cause-verified"
sensitivity: "confidential"
product_id: "RUGMGKH128DBB"
hardware_version: "128GB UFS"
firmware_version: "G1（验证用 TFW 版本号未提供）"
ufs_version: "unknown"
host_platform: "品牌商A S390 / Intel Raptor Lake / Core™ i3-1315U / Win11-22H2 22621.2215（另含内部 S380 Alder Lake、S380 Raptor Lake）"
first_reported: "2023-09-14"
source_report: "LCFC拷贝大文件掉速问题整理.pdf（8 页，Updated 2023/9/26）；S390-RPL-Win11_unstable performance when copying large files 20231018---升级CS5.pdf（12 页，2023/10/18）"
---

# 问题定义

## 客户/测试反馈

- 客户：品牌商A（终端品牌）与其代工厂A（代工厂A，合肥），主控/模组侧为模组厂A。
- 2023/9/14 代工厂A 反馈（src2 p3）：代工厂A 在品牌商A S390-RPL Win11 平台 EVT 阶段，使用模组厂A 128GB UFS（料号 `RUGMGKH128DBB`）把桌面大文件拷贝到 C 盘时，性能不稳定、存在波动；报告记载 **Fail Rate：100%**。
- 代工厂A 内部整理报告（src1 p2）补充：在剩余容量 49.1G 时，
  - `copy3G`：平缓的高处约 2.4GB/s，陡然降到几十 MB/s，且保持在几十 MB/s 范围内；
  - `copy20G`：在 150MB/s 到 40MB/s 左右上下振荡。
- 品牌商A 的产品测试规范（src1 p2）：1) 要求不能有明显波动，报告标注「模组厂A 不符」；2) 模组厂A copy 20G 耗时约 120s，其他家约 100s，比竞品慢，但品牌商A 无此要求。
- 客户侧对照（src1 p3）：竞品厂商A 拷贝性能稳定，COPY 3G 稳定在 190MB/s，COPY 20G 无明显波动。
- 原厂（SMI）分析结论（src2 p5）：这是 **UFS FW 读写策略选择，不是 FW BUG**。

## 影响范围

- 报告明确的失效范围：品牌商A S390-RPL Win11 平台 EVT 阶段的 `RUGMGKH128DBB` 128GB / FW G1 样品，反馈失效比例 100%（src2 p3）。
- 内部复现范围（src1 p4、src1 p5）：内部共有 S380 Alder Lake 2 台、Raptor Lake 4 台，另取得 1 台客户 S390 Raptor Lake（客户当前 EVT 版本，系统 2215）。**Alder Lake 平台拷贝大文件较为平稳，未复现波动；Raptor Lake 平台可复现波动问题**，且同平台竞品厂商A 波动较模组厂A 好一些。
- 报告未提供出货批次、Lot、受影响整机数量与不同容量档位的分布，**影响范围仅限上述已测试样品与平台，不得外推**。

## 发生条件与复现率

- 发生条件：开机后，将电脑桌面上的大文件拷贝到 C 盘目录下（即同一 UFS 内部的文件复制，Windows 先读入 DRAM 缓存再写回 UFS，属于读写混合/交叉负载）。
- 测试前置条件：可用空间剩余 49.1G；OS 版本 22H2 22621.2215。
- 复现率：客户侧反馈 Fail Rate 100%（src2 p3）；内部在 Raptor Lake 平台可复现，在 Alder Lake 平台未复现（src1 p4、src1 p5）。
- 波动幅度：客户反馈为 200MB/s 到 70MB/s 左右（src2 p4）；代工厂A 内部测得 copy20G 在 150MB/s~40MB/s 振荡（src1 p2）。

## 批次、样品与测试阶段

| 项目 | 内容 | 来源 |
|---|---|---|
| 测试阶段 | 客户平台 EVT 阶段（S390 为品牌商A 当前 EVT 版本） | src2 p3、src1 p4 |
| 料号 / 容量 | `RUGMGKH128DBB` / 128GB | src2 p3 |
| FW 版本 | G1（对比测试的 TFW 版本号未提供） | src2 p3、src2 p6 |
| 样品数量 | 客户侧 1 台 S390 Raptor Lake；内部 S380 Alder Lake 2 台、S380 Raptor Lake 4 台 | src1 p4 |
| Lot / 批次 | 报告未提供 → `unknown` | — |

## 已知版本和环境

| 维度 | 内容 | 来源 |
|---|---|---|
| Platform | S390 | src2 p3 |
| Chipset | Intel Raptor Lake | src2 p3 |
| CPU | Core™ i3-1315U | src2 p3 |
| OS | Win11-22H2 22621.2215 | src2 p3、src1 p2 |
| BIOS / Others | 「/」（报告未填写） | src2 p3 |
| Device | `RUGMGKH128DBB` | src2 p3 |
| Density | 128GB | src2 p3 |
| FW | G1 | src2 p3 |
| 对比平台 | S380 Alder Lake（内部）、S380 Raptor Lake（内部） | src1 p4、src1 p5 |

### 平台/芯片信息表（原样转录，src2 p3）

| 字段 | 值 |
|---|---|
| Customer / 客户 | 品牌商A & 代工厂A（原文为客户全名，已脱敏） |
| Description 描述 | 2023/9/14 合肥代工厂A 反馈：代工厂A S390-RPL Win11 平台 EVT 阶段使用模组厂A 128GB UFS（`RUGMGKH128DBB`）将桌面大文件拷贝到 C 盘时，性能不稳定，存在波动。Fail Rate：100% |
| Platform | S390 |
| Chipset | Intel Raptor Lake |
| CPU | Core™ i3-1315U |
| OS | Win11-22H2 22621.2215 |
| BIOS | / |
| Others | / |
| Device | `RUGMGKH128DBB` |
| Density | 128GB |
| FW | G1 |

> 算术校验：该表为信息登记表，不含 in/out/良率类计数，无算术校验项。CPU 字段在文字层被换行拆分为「Core™ i3-」与「1315U」，经整页渲染图核对实际值为 **Core™ i3-1315U**（已按图片值记录）。

### CDM 单独读写性能测试（G1 FW vs 调整后 TFW，src2 p6 / src2 p10）

测试工具与条件（两页一致）：CrystalDiskMark 8.0.4 x64、1GiB、C: 49% (58/119GiB)、单位 MB/s。

| 测试项 | G1 FW Read | G1 FW Write | TFW Read | TFW Write | Read 变化 | Write 变化 |
|---|---:|---:|---:|---:|---|---|
| SEQ1M Q8T1 | 1088.37 | 277.88 | 1085.92 | 278.06 | −0.22% | +0.06% |
| SEQ1M Q1T1 | 878.06 | 278.10 | 889.02 | 278.49 | +1.25% | +0.14% |
| RND4K Q32T1 | 280.94 | 115.36 | 281.81 | 114.60 | +0.31% | −0.66% |
| RND4K Q1T1 | 18.73 | 24.64 | 17.77 | 24.28 | −5.13% | −1.46% |

> 算术校验：本表为性能测试值，不含 in/out 计数与良率，无 yield 校验项。变化率由本表数值直接计算，全部落在 ±5.2% 以内，与 src2 p10「Read/Write 性能无变化」的表述一致。
> 与文字层核对：src2 p6 文字称「sequence Read 性能约 1088MB/s，sequence Write 性能约 277MB/S」，与 SEQ1M Q8T1 的 1088.37 / 277.88 一致；src2 p10 文字未给出具体数值，数值取自整页渲染图。

### 拷贝性能对照（各来源实测/截图，瞬时值）

| 对象 | 平台 | 文件 | 报告/截图数值 | 波形特征 | 来源 |
|---|---|---|---:|---|---|
| 模组厂A UFS | S390 RPL Win11（客户） | copy3G | 约 2.4GB/s → 几十 MB/s；截图 75.8 MB/s | 高处平缓后陡降并保持在低位 | src1 p2 |
| 模组厂A UFS | S390 RPL Win11（客户） | copy20G | 150MB/s ~ 40MB/s 振荡 | 上下振荡 | src1 p2 |
| 竞品厂商A | 客户平台 | COPY 3G | 文字 190MB/s；截图 191 MB/秒【待确认】 | 稳定 | src1 p3 |
| 竞品厂商A | 客户平台 | COPY 20G | 截图 204 MB/秒 | 无明显波动 | src1 p3 |
| 模组厂A UFS | S380 Alder Lake（内部） | 10G_file.txt | 132 MB/s | 较平稳 | src1 p4 |
| 竞品厂商B | S380 Alder Lake（内部） | 10G_file.txt | 159 MB/s | 较平稳 | src1 p4 |
| 竞品厂商A | S380 Raptor Lake（内部） | 10G_file.txt | 218 MB/s | 有波动但较模组厂A 好 | src1 p5 |
| 模组厂A UFS | S390 Raptor Lake（客户，内部复测） | 10G_file.txt | 瞬时 0.97 MB/s | 明显波动 | src1 p5 |
| 模组厂A UFS | 客户平台（调整读写平衡 TFW 后） | copy20G | 瞬时 216 MB/s | 波动明显改善 | src1 p6 |
| 模组厂A UFS | 客户平台（G1 FW，问题现象） | 20GB 文件 | 95% 时 Speed 97.2 MB/s | 周期性锯齿下陷 | src2 p4 |
| 模组厂A UFS | 客户平台（调整 FW 后） | 20GB 文件 | 98% 时 Speed 171 MB/s | 基本平直 | src2 p9 |

> 算术校验与说明：
> 1. 【待确认】src1 p2 同时记载「copy20G：150MB/S 到 40MB/S 左右上下振荡」与「模组厂A copy 20G 耗时约 120s」。按 20GB / 120s 计算平均速度约 167MB/s，高于所述振荡区间上限 150MB/s，两者不能同时成立（可能因前期高速阶段未被计入振荡区间）。**保留原值并标【待确认】**，不做静默修正。
> 2. 交叉校验通过：竞品 COPY 20G 截图 204 MB/秒 与「其他家约 100s」对应（20GB / 100s ≈ 200MB/s），两者一致。
> 3. 【待确认】src1 p3 文字为「COPY 3G 稳定在 190MB/S」，同页截图显示 191 MB/秒，差异 1MB/s，按四舍五入处理但仍保留两处原值。
> 4. 上表数值为不同完成度（95%/96%/98%）下的瞬时速度，**不是平均速度**，跨行不可直接比较；问题现象与修复效果的判定依据是波形形态（锯齿 vs 平直）而非单个瞬时值。

## 当前缺失信息

- 主控型号（报告未提及）→ `unknown`。
- UFS 协议版本（UFS2.2 / UFS3.1 等）→ `unknown`。
- 量产 FW 版本号与 TFW 版本号、TFW 与量产 FW 的差异说明 → `unknown`（src2 p10 仅标注「with TFW」）。
- 失效样品的 Lot / 批次 / 出货数量 → `unknown`。
- 品牌商A 侧 BIOS / 其他平台配置（src2 p3 均为「/」）→ `unknown`。
- 读写平衡策略的具体 FW 参数（队列深度、读/写配比、阈值）→ `unknown`；报告仅描述机制变化（16 笔 Read → 32 笔 Write，见 src2 p7/p8）。
- 调整 FW 后的长期稳定性/耐久性验证数据 → `unknown`。
- 竞品厂商A、竞品厂商B 的具体型号与 FW 版本 → `unknown`（报告未提供）。