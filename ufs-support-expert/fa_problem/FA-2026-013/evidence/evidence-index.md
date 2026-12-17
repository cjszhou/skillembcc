# FA-2026-013 证据索引

来源文件：`downloads/W0817_Ramaxel_RedMi10 PVL Test Fail.pdf`（10 页，以下简称 PDF pN）

说明：本案例无独立日志文件。报告内的 CTL task index / table SRAM / 寄存器相关信息仅以页级文字与流程图形式出现，来源页见下表各行。状态取值只用：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`。

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF p1 | 文字 | 报告本身 | 无 | 封面标题「品牌商C10 PVL Test Fail」（原品牌名已脱敏）；页脚机密标注已替换为「原报告标注：客户机密（已脱敏）」；页面无日期、无作者署名 | 无 | 【待确认】（报告页面无日期，first_reported 记为 unknown） |
| E002 | PDF p2 | 文字 | SM2754BB / Bics5 4-Plane DDP 128GB | 器件信息（Summary） | Device: SM2754BB；FW Version: R54M-145894；Sample: Bics5 4-Plane DDP 128GB；Platform: 品牌商C；Duplicate Flow: 品牌商C PVL Test；Fail Symptom: Read Stuck | 无 | 【客户反馈】（客户方反馈的失效信息，由控制器原厂汇总） |
| E003 | PDF p3 | 文字 | SM2754 FW 的 CTL 读操作 | 无（FW 架构说明） | SM2754 FW 架构有 2 种 CTL read operation：Normal CTL read operation（默认读操作，用于正常读取 data、table 或 ISP）与 Enhanced CTL read operation（特殊读操作，用于增强读性能）；原始规则（The original rule）：FW 不可以在 enhanced CTL read 之下使用 normal CTL read；若发生该情况，FW 会直接从 CTL function 返回 read fail | 说明 FW 架构中 CTL 读操作的两种用法与原始约束规则 | 【分析推断】（背景说明，非本次实测） |
| E004 | PDF p4 | 文字 | 先前解决方案（FW 规则修改） | 无（变更说明） | 报告写明「This is the side effect of solution」：Fix FTL call COM_R return FAIL during QR4K；Modify the FW rule of CTL read operation to increase the compatibility of FW usage。Fail Symptom：FW 会读到错误数据并更新到 table SRAM；由于 SRAM 上的 table 值异常，FW 发现地址越界（out of range）并进入 error protection | 本失效是先前解决方案的副作用 | 【分析推断】（报告作者对失效来源的归因） |
| E005 | PDF p5 | 文字 | 品牌商C10c 平台 / PVL test | 无（失效条件描述） | Fail time: 1~15 hours；Fail platform: OS platform 品牌商C10c；Fail script: PVL test；Fail condition: Suspend / Resume；host 在 resume 后下发 4KB read commands 且地址连续；host 在这两笔读命令之间下发 PMC（Power mode change） | 无（仅描述失效条件） | 【客户反馈】（失效现象与触发条件来自客户/测试侧反馈） |
| E006 | PDF p6 | 文字 | FW（CTL / FTL / L2P table） | 无（根因描述） | FW 在第 1 笔 4KB 读命令中启用 CTL「enhance read operation」载入 L2P table 信息并把数据读给 host；同时 device 收到 PMC change；随后 CTL 因 PMC change 需要等待该 4KB 读完成；报告标注 FW bug 为：CTL 在等待 4KB 读完成后没有复位 task index（CTL usage）就执行其他 FW 操作；SRAM 上的 L2P table 信息被 CTL 操作覆盖；FTL 使用异常 L2P 值读数据导致地址越界（out of range address） | 报告主张的根因（Root Case） | 【分析推断】（报告作者根因分析；报告未附寄存器/SRAM dump 实测证据） |
| E007 | PDF p7 | 图像+文字 | CTL 4K Enhanced CTL Flow | 流程图（设计层对照） | 失效流程流程图节点与分支：CTL Operation → 4K Enhanced CTL Flow → 菱形判断「Execute 4KB read」；Y 分支 → 「Do 4KB Read」（并有回流线回到判断节点，形成循环）；N 分支 → 「Wait 4K Read」（绿色虚线框「PMC Change」以箭头指向该节点）；「Wait 4K Read」→ 「Go to Other FW operation」（红色边框方框，并有回流线回到判断节点）；红色虚线注释框「L2P table is overwritten in this step」以箭头指向「Go to Other FW operation」。图中**没有**「Reset task index」节点 | 该流程图为失效路径，标注 L2P table 在「Go to Other FW operation」这一步被覆盖 | 【分析推断】（流程图，非实测波形/日志） |
| E008 | PDF p8 | 图像+文字 | CTL 4K Enhanced CTL Flow | 流程图（设计层对照） | 通过流程流程图节点与分支：与 p7 相同的节点与分支（CTL Operation → 4K Enhanced CTL Flow → 菱形「Execute 4KB read」；Y → 「Do 4KB Read」并回流；N → 「Wait 4K Read」；绿色虚线框「PMC Change」指向「Wait 4K Read」），差异是在「Wait 4K Read」与「Go to Other FW operation」之间新增黄色节点「Reset task index」，并有黄色虚线注释框「Reset task index to prevent data is overwritten by other FW operation」以箭头指向该节点；p8 的「Go to Other FW operation」为蓝色方框，且无「L2P table is overwritten」标注 | 该流程图为通过路径，差异点是增加了 Reset task index 步骤 | 【分析推断】（流程图，非实测波形/日志；报告未附该通过路径的复测记录） |
| E009 | PDF p9 | 文字 | FW（CTL） | 无（纠正措施） | Solution：Reset task index（CTL usage）after wait 4KB read done and before doing other FW operation | 复位 task index 可解决问题 | 【分析推断】（报告未提供修复后 FW 版本与复测/验证记录） |
| E010 | PDF p10 | 文字 | 报告本身 | 无 | 结束页「Thank You !」与版权/商标声明；无分析内容 | 无 | 【待确认】（无分析内容） |

## 保留图片清单（与 `evidence/images/` 一一对应）

| 文件名 | 来源页 | 对象/样品 | 检测方法 | 图中文字/箭头/框选/尺寸标注 | 可直接观察到的现象 | 原报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| page-007-flowchart-fail-case.png | PDF p7 | CTL 4K Enhanced CTL Flow | 流程图（整页渲染） | 节点文字：CTL Operation、4K Enhanced CTL Flow、菱形「Execute 4KB read」（含 Y/N 分支标签）、Do 4KB Read、Wait 4K Read、Go to Other FW operation（红框）；绿色虚线框「PMC Change」以箭头指向「Wait 4K Read」；红色虚线注释框「L2P table is overwritten in this step」以箭头指向「Go to Other FW operation」；存在两条回流线（Do 4KB Read → 判断节点；Go to Other FW operation → 判断节点） | 失效路径中「Wait 4K Read」之后直接进入「Go to Other FW operation」，无复位 task index 节点；被红框/红字标注的覆盖点位于「Go to Other FW operation」 | L2P table 在「Go to Other FW operation」这一步被 CTL 操作覆盖 | 是（已放大核对节点、连线走向与 Y/N 分支标签） |
| page-008-flowchart-pass-case.png | PDF p8 | CTL 4K Enhanced CTL Flow | 流程图（整页渲染） | 节点文字同 p7，另新增黄色节点「Reset task index」（位于 Wait 4K Read 与 Go to Other FW operation 之间）；黄色虚线注释框「Reset task index to prevent data is overwritten by other FW operation」以箭头指向该节点；「Go to Other FW operation」为蓝框；无「L2P table is overwritten」标注 | 通过路径在「Wait 4K Read」之后、执行其他 FW 操作之前增加「Reset task index」；其余节点与分支和 p7 一致 | 通过路径的差异点是增加了 Reset task index 步骤 | 是（已放大核对新增节点位置与注释箭头指向） |