# FA-2026-002 阶段结论

来源报告：`downloads/Google_AVL_Performance_Drop_issue.pdf`（9 页）
状态：`root-cause-candidate`（原报告未闭环）

## 已确认事实

1. 测试环境（PDF p2）：Controller SM2754BB1；Spec UFS 2.2；FW Version X0524, SVN, R54M-160174；Sample Kioxia BiCS5 4-Plane DDP (128GB)；Platform Raptor Lake Chromebook。
2. 失效现象（PDF p3）：同一 1GB 数据范围内，seq read（chunksize = 512KB）当前值为 **115 MB/s**，低于品牌商B AVL 目标 **250 MB/s**。
3. 算术校验：115 / 250 = 46%，差值 135 MB/s，计算一致，无异常。
4. 数据分布（PDF p4、p5，报告示意）：测试前 1GB 数据为「Continues physical address」；先执行小尺寸写（16k write / 4k write / 4k write qd4）后再做 seq read 时，变为「Discontinues physical address」——LBA 连续但 PBA 不连续。
5. read mode 定义（PDF p6）：Sequential mode 期望数据分布为 Plane 0–3 各 4K 组成 Multiplane Read 64K；4K random mode 期望分布为单 plane 16K 单元。
6. 报告主张（PDF p7）：FW 依据每个命令的 LBA 是否连续决定 read mode；本案例 FW 选用 sequential mode，但因 PBA 不连续只能执行 4K read，导致顺序读性能下降。
7. 报告给出的措施（PDF p8）：检查前序读命令的 PBA 分布并计算不连续比例，示例 Start LBA = 0x0、Length = 0x10、不连续计数 12 → 75%（12/16 = 0.75）；判据为不连续比例与 65% 比较后决定使用 sequential mode 或 4K random mode。

## 已排除项及其适用范围

- 原报告**未给出任何明确排除项**。
- 原报告未执行任何硬件失效检测（无 X-ray、SAT、Decap、电性分析），因此**不能**依据本报告排除 NAND 或主控的硬件方向；该方向状态为「未评估」，适用范围仅限「本报告未覆盖」。
- 报告未做主机侧（AVL 测试脚本、驱动、队列深度设置）的对照实验，因此不能排除主机侧因素。

## 根因候选

**候选**：在「LBA 连续但 PBA 不连续」的场景下，FW 依据 LBA 连续性选用了 sequential mode，但因 PBA 不连续只能执行 4K read，未能形成预期的 64K 多平面读，导致 seq read（chunksize=512KB）仅 115 MB/s，低于 250 MB/s 目标（来源：PDF p5、p6、p7；Evidence E004、E005、E006）。

- 报告对该机制的描述明确，但未附原始 LBA→PBA 映射表与改后实测数据（E009、E010）。
- 按登记表第 2 节，缺少「修复或对照实验使问题消失并有验证记录」这一条，故维持 `候选`，`root_cause_status: candidate`。

**候选（触发条件）**：测试前的小尺寸写命令（16k write / 4k write / 4k write qd4）造成 PBA 碎片化，是该失效的触发条件（来源：PDF p5；Evidence E004、E006）。

## 已验证根因

无（原报告未提供满足验证条件的证据）。

## 缺失证据

| 缺失项 | 说明 | 影响 |
|---|---|---|
| 原始 LBA→PBA 映射表 | 报告仅以 16 个 LBA 条目示意代表 1GB 范围，PBA 数值无单位 | 无法复核 PBA 不连续比例的实际值 |
| 修改后 FW 版本与改后实测 | PDF p8 只有判据与示例 | 无法判定措施是否使 seq read 达标 |
| 65% 阈值的推导依据 | 报告直接给出阈值，未说明来源 | 无法评估阈值的合理性 |
| 性能测试原始 log 与配置 | 无测试工具、队列深度、precondition、测试次数记录 | 无法复核 115 MB/s 的测量条件 |
| 250 MB/s 目标的完整测试配置 | 报告只给出目标值与 chunksize | 无法确认达标判定的口径 |
| 样品与失效数量 | 只有型号描述，无数量/编号/批次 | 无法判断影响范围 |
| 对照实验 | 无 4K random mode 下的对照实测、无其它写入模式的对照 | 无法排除替代假设 |

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果（支持 H01/H02） | 预期反证结果（证伪 H01/H02） | 负责人/状态 |
|---|---|---|---|---|
| 含新判据的 FW（按前序读命令 PBA 不连续比例 > 65% 切换 read mode） | 在 Raptor Lake Chromebook 平台重跑品牌商B AVL 测试的 seq read（chunksize=512KB），记录 FW 版本与复测轮次 | seq read 达到或超过 250 MB/s，且命令被判定为 4K random mode | seq read 仍显著低于 250 MB/s，或模式切换未发生 | 待分配 |
| 失效时的地址映射 | 抓取并导出实际 LBA→PBA 映射表，计算不连续比例 | 实际不连续比例高于 65%，与判据一致 | 实际比例低于 65%，说明模式选择另有原因 | 待分配 |
| 阈值 65% | 在 60% / 65% / 70% 等边界条件下做对照测试 | 阈值附近性能阶跃，验证阈值有效性 | 阈值附近无性能差异，判据无效 | 待分配 |
| 写入模式（触发条件） | 改变测试前写入序列（如全 512KB seq write）后重测 seq read | 写入序列改变后 PBA 连续、seq read 达标 | 写入序列改变后仍不达标，H04 被削弱 | 待分配 |
| 4K random mode 对照 | 强制使用 4K random mode 执行相同 seq read | 性能优于 sequential mode 下的 115 MB/s | 性能无改善，read mode 选择非唯一因素 | 待分配 |

## 临时措施

原报告未提供临时措施。

## 永久纠正措施及验证

| 措施 | 来源 | 验证状态 |
|---|---|---|
| 在此类 seq read 场景下检查前序读命令的 PBA 分布，按不连续比例与 65% 的比较结果决定使用 sequential mode 或 4K random mode | PDF p8（文字+示例表格） | **未验证**：原报告未提供修改后 FW 版本号、改后 seq read 实测 MB/s 或与 250 MB/s 目标的对比（E009），结论保持未闭环 |