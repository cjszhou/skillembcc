# FA-2026-013 报告地图

来源文件：`downloads/W0817_Ramaxel_RedMi10 PVL Test Fail.pdf`（共 10 页）

说明：本报告为 PPT 导出的失效分析报告，一页一个分析步骤。以下逐页登记；页码为 PDF 页序。

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面（品牌商C10 PVL Test Fail） | 无分析内容 | 报告本身 | 标题「品牌商C10 PVL Test Fail」（原品牌名已脱敏）；页脚机密标注（已替换为「原报告标注：客户机密（已脱敏）」）；无日期、无作者署名 | case.md、evidence-index.md（E001） |
| 2 | Summary | 背景、器件信息 | SM2754BB / BiCS5 4-Plane DDP 128GB | Device: SM2754BB；FW Version: R54M-145894；Sample: Bics5 4-Plane DDP 128GB；Platform: 品牌商C；Duplicate Flow: 品牌商C PVL Test；Fail Symptom: Read Stuck | case.md、evidence-index.md（E002） |
| 3 | CTL Operation Usage Description (1/2) | 背景（FW 架构说明） | SM2754 FW 的 CTL 读操作 | SM2754 FW 架构中有 2 种 CTL read operation：Normal CTL read（默认，用于正常读取 data/table/ISP）与 Enhanced CTL read（特殊，用于增强读性能）；原始规则：FW 不可以在 enhanced CTL read 之下使用 normal CTL read，若发生该情况 FW 会直接从 CTL function 返回 read fail | case.md、evidence-index.md（E003） |
| 4 | CTL Operation Usage Description (2/2) | 背景、假设 | 先前解决方案的副作用 | 报告明确写明本失效是先前解决方案的副作用：Fix FTL call COM_R return FAIL during QR4K；Modify the FW rule of CTL read operation to increase the compatibility of FW usage；Fail Symptom：FW 会读到错误数据并更新到 table SRAM，由于 SRAM 上 table 值异常，FW 发现地址越界并进入 error protection | case.md、analysis/hypotheses.md、evidence-index.md（E004） |
| 5 | Fail Description | 复现步骤、失效条件 | 品牌商C10c 平台 / PVL test | Fail time: 1~15 hours；Fail platform: OS platform 品牌商C10c；Fail script: PVL test；Fail condition: Suspend/Resume、host 在 resume 后下发地址连续的 4KB read commands、host 在这两笔读命令之间下发 PMC（Power mode change） | case.md、evidence-index.md（E005） |
| 6 | Root Case | 根因分析 | FW（CTL / FTL / L2P table） | FW 在第 1 笔 4KB 读命令中启用 CTL「enhance read operation」载入 L2P table 信息并把数据读给 host；同时 device 收到 PMC change，随后 CTL 因 PMC change 需等待该 4KB 读完成；FW bug 是 CTL 在等待 4KB 读完成后没有复位 task index（CTL usage）就执行其他 FW 操作；SRAM 上的 L2P table 信息被 CTL 操作覆盖；FTL 用异常 L2P 值读数据导致地址越界 | analysis/hypotheses.md、conclusion.md、evidence-index.md（E006） |
| 7 | The Flowchart in Fail Case | 假设、流程图 | CTL 4K Enhanced CTL Flow | 失效流程流程图：CTL Operation → 4K Enhanced CTL Flow → 判断「Execute 4KB read」；N 分支 → 「Wait 4K Read」（绿色虚线框「PMC Change」以箭头指向该节点）→ 「Go to Other FW operation」（红框）；Y 分支 → 「Do 4KB Read」并回流至判断节点；红色虚线注释框「L2P table is overwritten in this step」以箭头指向「Go to Other FW operation」；图中无「Reset task index」节点 | analysis/hypotheses.md、evidence-index.md（E007）、evidence/images/page-007-flowchart-fail-case.png |
| 8 | The Flowchart in Pass Case | 假设、流程图 | CTL 4K Enhanced CTL Flow | 通过流程流程图：节点与分支与 p7 相同，差异是在「Wait 4K Read」与「Go to Other FW operation」之间新增黄色节点「Reset task index」，并有黄色虚线注释框「Reset task index to prevent data is overwritten by other FW operation」以箭头指向该节点；p8 的「Go to Other FW operation」为蓝框，无「L2P table is overwritten」标注 | analysis/hypotheses.md、evidence-index.md（E008）、evidence/images/page-008-flowchart-pass-case.png |
| 9 | Solution | 纠正措施 | FW（CTL） | Solution：Reset task index（CTL usage）after wait 4KB read done and before doing other FW operation | conclusion.md、evidence-index.md（E009） |
| 10 | Thank You（致谢/版权页） | 无分析内容 | 报告本身 | 结束页，含版权与商标声明；无分析内容 | 无 |