# FA-2026-009 报告地图

来源文件：`downloads/SM2754_BIC5_UnionMem_MTK6893_RandWrite_Fail_Issue_W0414.pdf`（共 4 页，PDF 1.5，由 PowerPoint 导出）
原报告标注：客户机密（已脱敏）；正文以「模组厂A」指代原报告客户

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面（W0413 SM2754 Bic5 模组厂A MTK6893 Rand Write Fail Issue） | 无分析内容 | — | 仅标题、日期代码 W0413 与客户机密水印（已脱敏）；无技术内容 | — |
| 2 | Summary | 背景 | 样机 / 样品 | Device: SM2754BB；FW Version: FW R54M-138597；Sample: Bic5 4-Plane DDP 128GB；Platform: MTK6893；Test Item: Rand Write 3~4 hours；Fail Symptom: Table Block number over threshold to enter FATAL error protection | case.md、evidence-index.md（E001、E002） |
| 3 | Fail Description | 复现步骤 / 假设 / 纠正措施 | FW seal 与 G.C. 调度 | Fail Condition：huge host latency（about 16KB/s）、随机地址需频繁跨 2GB、复现过程中 host 必须持续随机写（host idle 或发送 erase 命令后现象消失）；Root cause：失效条件下命中 FW corner case，使 FW always execute seal，可能导致 table block 数超阈值；Solution：增加检查机制，确保 seal 与 G.C. 交替执行。该页无插图，为纯文字页 | evidence/images/page-003-fail-description.png、evidence-index.md（E003–E006）、analysis/hypotheses.md、conclusion.md |
| 4 | Thank You | 无分析内容 | — | 版权与商标声明、结束页 | — |

## 来源与日志说明

- 本案例无独立日志文件（`logs/` 仅保留 `.gitkeep` 占位）。
- 原报告 4 页中未出现 PA/RMA log、FW log 页或 table block 计数值/阈值记录；日志类证据在本案例中缺失，已记入 `_meta.yaml` 的 `known_issues`。
- 报告正文未提供修改后 FW 版本与复测记录，第 3 页 Root cause/Solution 之后直接进入结束页。