# FA-2026-002 证据索引

来源报告：`downloads/Google_AVL_Performance_Drop_issue.pdf`（9 页）
状态取值：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF p2 | 文字 | 样机 | 设备信息登记 | Controller: SM2754BB1；Spec: UFS 2.2；FW Version: X0524, SVN, R54M-160174；Sample: Kioxia BiCS5 4-Plane DDP (128GB)；Platform: Raptor Lake Chromebook；客户为模组厂A | 报告未给出额外解释 | 【客户反馈】 |
| E002 | PDF p3 | 文字 | 1GB 数据范围 | 品牌商B AVL 性能测试 | Seq. Read 性能低于品牌商B AVL 目标 250 MB/s；同一 1GB 数据范围的 AVL 测试序列为 16k read → 16k write → 4k read → 4k read qd4 → 4k write → 4k write qd4 → seq read (chunksize=512KB)（Current: 115 MB/s）→ seq write (chunksize=512KB) | 报告未在该页给出解释；仅给出当前值与目标值 | 【实测现象】 |
| E003 | PDF p4 | 图像+文字 | 1GB 数据范围 | LBA→PBA 映射示意（已人工查看 `evidence/images/page-004-diagram.png`） | 页面文字 "1GB Data before [品牌商B] AVL test"、"Continues physical address"；图中 LBA 0x0–0xF 经梯形映射到一条连续的 PBA 轴，轴上标注 PBA 0x0、0x1、…、0x40000、…、0xF0000、…、0x100000 | 报告解释：AVL 测试前写入的 1GB 数据物理地址连续，作为对照背景 | 【分析推断】 |
| E004 | PDF p5 | 图像+文字 | 1GB 数据范围 | LBA→PBA 映射示意（已人工查看 `evidence/images/page-005-diagram.png`） | 页面列出同一 1GB 数据范围的 4 步序列（16k write、4k write、4k write qd4、seq read (chunksize=512KB) Current: 115 MB/s）并标注 "Discontinues physical address"；图中 LBA 0x0–0xF 以交叉箭头指向分散的 PBA（PBA 0x0、0x1、…、0x40000、…、0xF0000、…、0x100000 所在轴） | 报告解释：先做小尺寸写后，LBA 仍连续但物理地址变为不连续 | 【分析推断】 |
| E005 | PDF p6 | 图像+文字 | 无（NAND plane 分布） | 读模式示意（已人工查看 `evidence/images/page-006-diagram.png`） | 两种 Read mode：1. Sequential mode（Optimized for seq. read；Expected data distribution 为 Plane 0–Plane 3 各含 4K 块、组合成 "Multiplane Read 64 K"）；2. 4K random mode（Optimized for 4K random read；Expected data distribution 为单 plane 上的 "16 K" 单元） | 报告解释：两种 read mode 面向不同的数据分布（sequential 期望跨 plane 的 64K 多平面读，4K random 为单 plane 16K 单元） | 【分析推断】 |
| E006 | PDF p7 | 图像+文字 | FW read mode 判定逻辑 | 失效机制分析（已人工查看 `evidence/images/page-007-diagram.png`） | 报告写明 "LBAs are continues but PBAs are not continues"；FW 会检查每个命令的 LBA 是否连续来决定 Read mode；本案例 FW 使用 "sequential mode" 并期望 PBA 连续以获得最佳性能；但因 PBA 不连续，FW 在 sequential mode 下只能执行 "4K read" | 报告解释：这是 seq read 仅 115 MB/s 的原因 | 【分析推断】 |
| E007 | PDF p8 | 图像+表格 | 无 | 判定算法与阈值（已人工查看 `evidence/images/page-008-table.png`） | Solution 页：在此类 seq read 场景下检查前序读命令的 PBA 分布及其不连续比例；示例 "Start LBA = 0x0, Length = 0x10. PBA discontinues counts = 12. The discontinue percentage will be 75%. (12/16 = 0.75)"；判据原文为 "FW will decide to use 'sequential mode' or '4K random mode' if the discontinue percentage of previous seq. read commands is larger than 65%" | 报告给出的解决方案：以 65% 为界在 sequential mode 与 4K random mode 之间决定使用哪种模式；原文未明确 >65% 时对应哪一种模式 | 【分析推断】 |
| E008 | PDF p8 | 表格 | 无 | 表格算术校验 | 表格列出 16 个 LBA（0x0–0xF）及对应 PBA：0x40、0x41、0x42、0x43、0x32、0x72、0xA2、0x38、0xDE、0x02、0x23、0x39、0xF2、0x95、0x62、0x3E；其中前 4 个（0x40–0x43）构成连续段，其余 12 个与前序不连续 | 报告未额外解释 | 【分析推断】 |
| E009 | PDF p8 | 文字 | 无 | 验证记录（缺失项） | 页面只给出判据与示例，未给出修改后 FW 版本号、改后 seq read 实测 MB/s、与 250 MB/s 目标的对比或复测日期 | 无 | 【待确认】 |
| E010 | PDF p4、p5、p7、p8 | 图像 | 无 | 原始数据与测试配置（缺失项） | 各页 LBA→PBA 映射均以 16 个 LBA 条目示意代表 1GB 范围，未附原始 LBA→PBA 映射表，PBA 数值未标注单位；报告亦未提供性能测试工具、队列深度、precondition 设置与原始测试 log | 无 | 【待确认】 |

## 算术校验记录

| 校验项 | 计算 | 结论 |
|---|---|---|
| p8 不连续比例 | 12 / 16 = 0.75 = 75% | 与页面文字 75% 一致，无异常 |
| p8 示例长度 | Length = 0x10 = 16，与表格 16 列一致 | 一致，无异常 |
| p3 达标比例 | 115 / 250 = 46% | 一致（报告未给百分比，仅给出未达标结论） |
| p3 差值 | 250 − 115 = 135 MB/s | 一致 |

## 保留图片清单

| 图片文件 | 来源页 | 对象别名 | 检测方法 | 图中文字/框选/箭头 | 可直接观察到的现象 | 原报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| `evidence/images/page-004-diagram.png` | PDF p4 | 1GB 数据范围 | 示意图（diagram） | 文字 "1GB Data before [品牌商B] AVL test"、"Continues physical address"；LBA 0x0–0xF 条块、梯形连接、连续 PBA 轴（PBA 0x0、0x1、…、0x40000、…、0xF0000、…、0x100000） | LBA 与 PBA 均为顺序排布，映射无交叉 | 测试前 1GB 数据物理地址连续 | 已人工查看（2026-09-24） |
| `evidence/images/page-005-diagram.png` | PDF p5 | 1GB 数据范围 | 示意图（diagram） | 文字 "[品牌商B] AVL performance test sequence (with the same 1GB data range)" 与 4 步序列（16k write / 4k write / 4k write qd4 / seq read (chunksize=512KB) Current: 115 MB/s）、"Discontinues physical address"；LBA 条块以多条交叉箭头指向分散 PBA | LBA 连续但箭头指向的 PBA 分散，映射出现交叉 | 小尺寸写后物理地址不连续 | 已人工查看（2026-09-24） |
| `evidence/images/page-006-diagram.png` | PDF p6 | NAND plane 分布 | 示意图（diagram） | 两段表格：上段为 Plane 0–Plane 3 全红块并标注 "4K"、"Multiplane Read 64 K"；下段为 Plane 0–3 灰块，仅 Plane 1 内含红色 16K 块并标注 "16 K" | Sequential mode 期望跨 4 个 plane 的 64K 多平面读；4K random mode 期望单 plane 的 16K 单元 | 两种 read mode 面向不同数据分布 | 已人工查看（2026-09-24） |
| `evidence/images/page-007-diagram.png` | PDF p7 | FW read mode 判定 | 示意图（diagram） | 文字 "LBAs are continues but PBAs are not continues"、"FW will check LBAs of each command is continues or not to decide 'Read mode.'"、红色标注的 "sequential mode" 与 "4K read"；LBA 条块 → 交叉箭头 → PBA 轴，下接 Plane 0–3 表格（Plane 1 内红色 16K 块） | 由 LBA 连续性选出的 sequential mode 与实际的分散 PBA 分布不匹配 | FW 因 PBA 不连续在 sequential mode 下只能执行 4K read | 已人工查看（2026-09-24） |
| `evidence/images/page-008-table.png` | PDF p8 | 前序读命令 PBA 分布 | 示例表格（table） | 文字 "Start LBA = 0x0, Length = 0x10. PBA discontinues counts = 12. The discontinue percentage will be 75%. (12/16 = 0.75)" 与 65% 判据句；表格两行：LBA 0x0–0xF，对应 PBA 0x40、0x41、0x42、0x43（前 4 个为黄色连续块）、0x32、0x72、0xA2、0x38、0xDE、0x02、0x23、0x39、0xF2、0x95、0x62、0x3E（后 12 个以不同颜色区分） | 16 个 LBA 中 4 个 PBA 连续、12 个不连续，比例 75% | 以不连续比例作为 read mode 切换判据，阈值 65% | 已人工查看（2026-09-24） |

## 说明

- 本案例报告未包含任何硬件检测页（无 X-ray、SAT、Decap、显微观察、电性分析），因此不存在硬件类排除证据。
- 报告未给出任何明确的「已排除」项。
- 原报告页面水印与客户栏位含客户名，已按登记表脱敏为「原报告标注：客户机密（已脱敏）」，此处不复现原文。