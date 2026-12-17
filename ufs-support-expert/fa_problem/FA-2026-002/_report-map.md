# FA-2026-002 报告地图

来源文件：`downloads/Google_AVL_Performance_Drop_issue.pdf`（共 9 页，PDF 1.5，由 PowerPoint 导出）
原报告标注：客户机密（已脱敏）；正文以「品牌商B」指代原报告中的平台品牌商名

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面（品牌商B AVL Seq. Read Performance Drop issue） | 无分析内容 | — | 仅标题与客户机密水印 | — |
| 2 | Summary(1/2) | 背景 | 样机 | 设备信息：Controller SM2754BB1、Spec UFS 2.2、FW X0524/SVN/R54M-160174、Sample Kioxia BiCS5 4-Plane DDP (128GB)、Platform Raptor Lake Chromebook、客户为模组厂A | case.md、evidence-index.md（E001） |
| 3 | Summary(2/2) | 测试数据 | 1GB 数据范围 | Seq. Read 性能低于品牌商B AVL 目标 250 MB/s；列出 8 步 AVL 测试序列（同一 1GB 数据范围），其中 seq read (chunksize=512KB) 当前 115 MB/s | case.md、evidence-index.md（E002） |
| 4 | Failure Analysis | 背景 | 1GB 数据范围 | "1GB Data before [品牌商B] AVL test"、"Continues physical address"：LBA 0x0–0xF 映射到连续 PBA 轴，作为对照 | evidence/images/page-004-diagram.png、evidence-index.md（E003） |
| 5 | Failure Analysis | 测试数据/失效分布 | 1GB 数据范围 | 同一 1GB 范围先执行 16k write / 4k write / 4k write qd4，再执行 seq read (512KB, 当前 115 MB/s)；"Discontinues physical address"：LBA 连续但 PBA 分散 | evidence/images/page-005-diagram.png、evidence-index.md（E004） |
| 6 | Failure Analysis | 假设 | NAND plane 分布 | 两种 Read mode：Sequential mode（为 seq read 优化，期望分布为 Plane0–3 各 4K 组成 Multiplane Read 64K）；4K random mode（为 4K random read 优化，期望分布为单 plane 16K 单元） | evidence/images/page-006-diagram.png、evidence-index.md（E005） |
| 7 | Failure Analysis | 假设/阶段结论 | FW read mode 判定 | "LBAs are continues but PBAs are not continues"；FW 依 LBA 连续性决定 read mode，本案例选用 sequential mode 并期望 PBA 连续，但因 PBA 不连续只能执行 4K read | evidence/images/page-007-diagram.png、evidence-index.md（E006） |
| 8 | Solution | 纠正措施/测试数据 | 前序读命令 PBA 分布 | 建议检查前序读命令 PBA 分布并计算不连续比例；示例 Start LBA=0x0、Length=0x10、不连续计数 12 → 75%（12/16=0.75）；判据为不连续比例与 65% 比较 | evidence/images/page-008-table.png、evidence-index.md（E007、E008、E009） |
| 9 | Thank You | 无分析内容 | — | 版权与商标声明、结束页 | — |

## 来源与日志说明

- 本案例无独立日志文件（`logs/` 仅保留 `.gitkeep` 占位）。
- 原报告 9 页中未出现 PA/RMA log 页、性能测试原始 log 或 LBA→PBA 原始映射表；日志类证据在本案例中缺失，已记入 `_meta.yaml` 的 `known_issues`。