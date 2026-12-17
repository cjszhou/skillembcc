# FA-2026-008 阶段结论

来源：`downloads/SM2754_BIC5_UnionMem_FactoryFlow_FT3GetBINLevelFail_W0414.pdf`（4 页，封面周代号 W0413）

本案例状态：`root-cause-candidate`；根因状态：`candidate`（报告给出根因与解决方案，但**未提供任何修复后的复测或验证记录**）。

## 已确认事实

1. 设备与环境：Device SM2754BB；FW R54M-138597；Sample Bic5 4-Plane DDP 128GB；Platform SM3350 + MP Tool（Factory Flow）（E001，p2）。
2. 失效现象：MP tool feedback get BIN level fail（E002，p2）。
3. 失效条件：bad block 过多时会在 get BIN level 流程 fail（原文 "If there are too many bad block, it would be fail on get BIN level flow."）（E003，p3）。
4. 报告主张的根因：VU Command `0x40C3`（Get Bad Block Detail Information）只向 Host 传输 4KB 数据，样品 bad block 过多时会让 MP Tool 检查 BIN level fail（E004，p3）。
5. 报告引用的支撑文档：内部规格文件「SM2754 VU Command 规格文件（内部文档，名称已脱敏）」，版本 v0.2_W0321，用于说明 VU Command `0x40C3` 格式（E005，p3）。
6. 报告给出的解决方案：该 VU 改为按 4KB 对齐；Host 决定传输数据长度时只需按 4KB 对齐（E006，p3）。
7. 报告日期口径不一致：封面标注 W0413，源文件名标注 W0414，PDF 元数据创建日期为 2023-04-14（E007，p1）【待确认】。

## 已排除项及其适用范围

| 排除项 | 依据 | 适用范围（不得外推） |
|---|---|---|
| 无 | 报告全文未出现「排除 / ruled out」类表述，也未提供任何检测数据支持排除；报告不含 MP Tool log、VU 传输数据、寄存器信息或样品级检测证据 | 本案例不作任何排除性结论 |

说明：本报告只有 4 页（封面 / Summary / Fail Description / Thank You），**未执行也未记录**任何排除性检测或对照实验，因此不存在可登记的排除项。

## 根因候选

| 候选 | 描述 | 证据 | 状态 |
|---|---|---|---|
| H01 | VU Command `0x40C3` 只向 Host 传输 4KB 数据，样品 bad block 过多时 MP Tool 因数据不足而检查 BIN level 失败 | E004、E003、E005 | 候选（报告未提供修复后验证记录） |
| H02 | 将 VU `0x40C3` 改为按 4KB 对齐（Host 按 4KB 对齐决定传输长度）可解决该失效 | E006 | 候选（修复方向，未验证） |
| H04 | MP Tool（host 侧）决定传输数据长度的逻辑需同步调整 | E006（解决方案文字指向 Host 行为变更） | 弱支持 |

## 已验证根因

无（原报告未提供满足验证条件的证据）。

## 缺失证据

- 修复后（VU 改为 4KB 对齐）的 MP Tool 复测结果与改前/改后对比（报告完全未提供）。
- VU Command `0x40C3` 的完整命令格式、实际传输数据量与 BIN level 数据所需长度的对应关系（`unknown`）。
- MP Tool 侧报错码、报错文本与日志片段（`unknown`）。
- 样品 bad block 数量分布与 bad block 规格阈值（报告仅定性写「too many bad block」）（`unknown`）。
- 失效样品数量、失效比例、受测数量与 Bin 分布（`unknown`）。
- Lot / wafer / die 坐标、样品编号、UFS 协议版本、硬件版本、MP Tool 版本（`unknown`）。
- 替代假设（样品 BIN level 信息本身缺失、MP Tool 检查逻辑缺陷、bad block 超筛选规格）的评估（报告未做）。
- 报告日期口径（封面 W0413 vs 文件名 W0414）的确认（【待确认】）。

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果 | 预期反证结果 | 负责人/状态 |
|---|---|---|---|---|
| H01（VU 0x40C3 传输长度） | 在 bad block 偏多的样品上抓取 VU `0x40C3` 的实际传输数据量与 Host 侧收到的数据长度，与 BIN level 数据结构所需长度对照 | 实际传输长度不足以承载全部 bad block 信息，且长度与 bad block 数量相关 | 传输长度足够或与失效无相关性，H01 被否证 | 待分配 |
| H02（4KB 对齐修复） | 使用 VU 改为按 4KB 对齐的版本，在相同样品与相同 FT3/MP Tool 流程上复测 get BIN level | 复测 PASS，get BIN level fail 消失 | 复测仍 fail，H02 被否证 | 待分配 |
| bad block 数量与失效关系 | 按 bad block 数量分档统计 get BIN level 的 pass/fail 结果 | 存在明确的 bad block 数量阈值 | 各档均 fail 或均 pass，触发条件描述需修正 | 待分配 |
| H04（MP Tool 侧行为） | 核对 MP Tool 的传输长度决策逻辑与 4KB 对齐要求，记录修改前后行为 | MP Tool 侧确需按 4KB 对齐决定长度 | MP Tool 侧无需修改，H04 被否证 | 待分配 |
| H03（bad block 规格判定） | 对照 bad block 规格阈值与实际 bad block 数量，确认样品是否超规格 | 样品未超规格，支持 H01（属工具/传输问题） | 样品确实超规格，H03 权重上升 | 待分配 |

## 临时措施

- 报告未提供任何临时措施（`unknown`）。
- 报告中可作为处置方向的仅有 VU 4KB 对齐这一条纠正方向（p3），属永久纠正措施方向，见下节。

## 永久纠正措施及验证

- 报告给出的纠正方向：将 VU Command `0x40C3` 改为按 4KB 对齐；Host 决定传输数据长度时只需按 4KB 对齐（E006，p3）。
- **报告未提供修复后验证记录**：没有改后 VU 版本号、没有改前/改后的 get BIN level 对比数据、没有复测样品数与复测结论。因此该措施为**未验证的纠正方向**，本案例的永久纠正措施**未闭环**。
- 状态纪律：在补齐修复后验证记录之前，本案例不得升级为 `corrective-action-verified` 或 `closed`。