# FA-2026-011 报告地图

本案例有两个来源文件，均为同一份封装端失效分析报告；内容集中在 12 页版本。

## 来源 1：`downloads/UFS Test Bin8 fail analysis report---A23K179.pdf`（共 12 页）

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面 | 无分析内容 | 报告本身 | 标题「UFS Test Bin8 fail analysis report for Lot T23K313」；Prepare：IC封装研发部；Date：2023/11/28 | case.md |
| 2 | 背景 | 测试数据 | Lot T23K313 / Assy lot A23K179 / PN 1123-80007 | UFS 128G FT1 有 6ea BIN8 fail；FT1/FT2 的 in/out/yield/bin1~bin8/结束时间 | case.md、evidence/images/src1-page-002-table.png |
| 3 | Strip mapping | 失效分布 | 6 粒 BIN8 失效品（I11、I54、I64、I82、M8、E68） | Bin8 fail 产品分布在不同片上、control die 无连贯性；单 board control die 贴片顺序（蛇形）；M8/E68 照片及 SIM 分析结论（sram fail / rom fail） | evidence/evidence-index.md、evidence/images/src1-page-003-strip-map.png |
| 4 | 原因分析----X-ray | X-ray | 1#、2# 样品 | item × Wire / Bump position 图像；未发现线与 bump 位置偏移异常 | evidence-index.md、evidence/images/src1-page-004-xray.png |
| 5 | 原因分析----X-ray | X-ray | 3#、4# 样品 | 同上模板 | evidence-index.md、evidence/images/src1-page-005-xray.png |
| 6 | 原因分析----X-ray | X-ray | 5#、6# 样品 | 同上模板 | evidence-index.md、evidence/images/src1-page-006-xray.png |
| 7 | 原因分析----T/C-sam | C-SAM、T-SAM | 该 lot 全部 BIN8 不良品 | C-SAM 未发现 die crack/缺胶异常；T-SAM 未发现分层异常；样品丝印可见（料号/日期码 2346-RB，【待确认】） | evidence-index.md、evidence/images/src1-page-007-sam.png |
| 8 | 原因分析-----Decap | Decap | I11、I82 | I11 未发现线坏品与 die crack；I82 未发现线坏品但 flash die 有疑似外物导致的 die crack；红色尺寸标注 3.4um / -1.8um / 0um 与「疑似外物」标注；报告分析：DA 时 flash die 底部有外物，MOLD 造成暗裂 | evidence-index.md、analysis/hypotheses.md、evidence/images/src1-page-008-decap.png |
| 9 | 原因分析-----3D X-ray | 3D X-ray | I82 | 未发现有爬锡与 bump short 异常 | evidence-index.md、evidence/images/src1-page-009-3d-xray.png |
| 10 | 原因分析-----Decap | Decap、显微观察 | I11、I82 的 control die | Item A/B/C/D × I11/I82 全部 No chipping；右侧为观察位置示意图 | evidence-index.md、evidence/images/src1-page-010-decap.png |
| 11 | 原因分析总结 | 阶段结论 | 全部样品 | 4 条结论（无规律与连贯性、X-ray 未见 wire/bump offset、T/C-SAM 未见缺胶与分层、Decap 未见 control die 侧面 chipping 且 I82 flash die crack 疑似底部外物、3D X-ray 未见 bump short）；结论「未发现封装的异常，需要与测试部门一起作进一步分析失效」 | conclusion.md |
| 12 | End of report | 无分析内容 | 报告本身 | 「End of report / Thanks for your time」 | 无 |

## 来源 2：`downloads/UFS Test Bin8 fail analysis report---for SMI.pdf`（共 1 页）

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面页，无分析内容 | 无分析内容 | 报告本身 | 内容与来源 1 的封面完全相同（同标题「UFS Test Bin8 fail analysis report for Lot T23K313」、同 Prepare 部门、同日期 2023/11/28），无任何分析内容 | evidence/evidence-index.md（E013） |

说明：来源 2 未提供额外证据，其封面图未保留到 `evidence/images/`。