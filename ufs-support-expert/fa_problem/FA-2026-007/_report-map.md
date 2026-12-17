# FA-2026-007 报告地图

来源文件：`downloads/SM2754_BIC5_UnionMem_CardReader_TLC(ReadDisturb)_Table1(OverProgram)_W0803.pdf`（共 6 页）

原报告标注：客户机密（已脱敏）；报告封面标题中的客户简称统一以「模组厂A」指代。

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面：W0803 SM2754 Bic5 模组厂A TLC Read Disturb and Table1 Over Program Issue | 无分析内容 | 报告本身 | 仅周代号 W0803、标题与厂商 logo；带客户机密水印 | 无分析内容 |
| 2 | Summary | 背景/测试数据 | 失效卡（77 pcs 受测，6 pcs 失效） | Device SM2754BB；FW R54M-142474；Sample Bics5 4-Plane DDP 128GB；Platform SM3350 Card Reader；Fail Rate 6/77；复现流程 85°C Burn-in 500h → 室温 Sequence Write All Card → 室温 Stress Read；失效现象 TLC Block UECC（Read Disturb）与 Table1 UECC（Over Program） | case.md、evidence-index.md（E001~E003） |
| 3 | Fail Description | 复现步骤 | 失效流程 | Fail Condition Flow 以文字条目给出：Step1 Trigger Read Reclaim → Step2 Execute G.C. and Read Source Block UECC → Step3 Handle read command → Step4 Table1 over program；页面上无图形化流程图 | evidence/images/page-003-flowchart.png、evidence-index.md（E004、E011） |
| 4 | TLC Read Disturb Root Cause & Solution | 假设/纠正措施 | FW Read Refresh 触发机制 | 触发 Read Refresh 的前提为 read retry 与 read count 超阈值；卡读卡器压力测试中 host 读取的 page 未做 read retry，但其他 page 出现 UECC（Read Disturb）；background scan 可覆盖该问题但 host（卡读卡器）不进入 idle；解决方案为 FW 未执行 background scan 时依赖 read count 触发 Read Refresh | evidence/images/page-004-rootcause.png、evidence-index.md（E005~E008、E012）、analysis/hypotheses.md |
| 5 | Table1 Over Program Root Cause & Solution | 假设/纠正措施 | FTL / CTL QReadWrite Mode | G.C. Read Source Block UECC 流程中 FTL 调用 CTL QReadWrite Mode 传入错误参数，导致 CTL 出现非预期行为，读操作被改成写操作，发生 T1 double program；解决方案为 Assign QReadWrite Mode as correct value | evidence/images/page-005-rootcause.png、evidence-index.md（E009、E010、E013）、analysis/hypotheses.md |
| 6 | Thank You | 无分析内容 | — | 版权与商标声明 | 无分析内容 |