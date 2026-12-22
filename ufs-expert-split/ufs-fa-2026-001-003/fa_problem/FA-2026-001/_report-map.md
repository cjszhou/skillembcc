# FA-2026-001 报告地图

来源文件：`downloads/FFU_issue_FA_report_X0813 1.pdf`（共 6 页，PDF 1.7，由 PowerPoint 导出）
原报告标注：客户机密（已脱敏）

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面（FAR -- FFU Fail） | 无分析内容 | — | 仅标题与厂商 logo，含客户机密水印 | — |
| 2 | Summary | 背景 | 平台 RM730 高通 SM6375、4 台样机 | 设备信息登记：Controller SM2754AB、NAND BiCS5 SDP/DDP、FW X0524 (R54M-160174)、平台 RM730 高通 SM6375、OS Android、Fail Rate 100%(4/4)；Fail Description 为 FFU and Reboot Stress Test 与 FFU with IO Test 卡在 Android logo | case.md、evidence-index.md（E001、E002） |
| 3 | Fail analysis | 假设/阶段结论 | FW 的 SRAM buffer、system table | FFU 数据经 SRAM buffer 接收并处理；该平台分 4 次下发整包 FFU 数据并在数据之间下发 WriteBooster state change 命令；报告称收到 WB state change 时未 reload table 到 buffer、未同步最新状态，并以红色文字标注 "This is the root cause of table mismatch"；报告称 F/W 因此进入 ROM code mode | case.md、evidence-index.md（E003、E004、E005） |
| 4 | Solution | 纠正措施 | FW | FFU 未完成即中断时，F/W 重新加载 system table 到 SRAM buffer 并同步状态 | conclusion.md、evidence-index.md（E006） |
| 5 | Solution（流程图） | 纠正措施/流程图 | FW FFU_Handler | 左为 Original flow、右为 Solution flow：原流程在 "Received DONE && No error = no" 分支直接 response result to host；新流程在该分支增加红色框 "reload table/data to the buffer" | evidence/images/page-005-flowchart.png、evidence-index.md（E007、E008） |
| 6 | Thank You | 无分析内容 | — | 版权与商标声明、结束页 | — |

## 来源与日志说明

- 本案例无独立日志文件（`logs/` 仅保留 `.gitkeep` 占位）。
- 原报告 6 页中亦未出现 PA/RMA log 页、trace 截图或寄存器 dump，日志类证据在本案例中缺失，已记入 `_meta.yaml` 的 `known_issues`。