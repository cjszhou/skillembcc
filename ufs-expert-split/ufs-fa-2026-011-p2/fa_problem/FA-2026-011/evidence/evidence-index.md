# FA-2026-011 证据索引

来源文件 1：`downloads/UFS Test Bin8 fail analysis report---A23K179.pdf`（12 页，以下简称 PDF pN）
来源文件 2：`downloads/UFS Test Bin8 fail analysis report---for SMI.pdf`（1 页，仅封面）

图片命名前缀说明：`src1-` = 来源文件 1（12 页版本）。来源文件 2 仅含封面页且无分析内容，未保留图片。

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF p2 | 文字+表格 | Lot T23K313 / Assy lot A23K179 / PN 1123-80007 | 无（测试数据） | UFS 128G FT1：in 448、out 442、yield 98.66%、bin1 442、bin2~bin7 均 0、bin8 6；FT2：in 442、out 442、yield 100%、bin1 442、bin2~bin8 均 0；两阶段结束时间均为 11月25日 | FT1 有 6ea BIN8 fail；FT2 未再现 BIN8 fail | 【实测现象】 |
| E002 | PDF p3 | 图像+文字 | 6 粒 BIN8 失效品：I11、I54、I64、I82、M8、E68 | Strip mapping | 5 行 × 90 单元的 strip map，红色高亮 I11（第1行）、I82（第2行）、I54 与 I64（第4行），黄色高亮 M8（第3行）、粉色高亮 E68（第3行），其余单元无标记；页面下方两幅照片分别标注 M8 与 E68 | Bin8 fail 产品分布在不同的一片上，失效产品的 control die 没有连贯性 | 【实测现象】 |
| E003 | PDF p3 | 图像+文字 | 单片 board 的贴片顺序 | Strip mapping 备注 | 备注「单board的control die贴片顺序如下」并配蛇形箭头示意（自左向右，换行后自右向左）；M8 照片下方红字「BIN8 fail,SIM分析sram fail」，E68 照片下方红字「BIN8 fail，SIM分析是rom fail」 | 用贴片顺序说明失效单元之间无连贯性；6 粒 BIN8 fail 的 SIM 分析结果分为 sram fail 与 rom fail 两类 | 【实测现象】（SIM 分析结论为报告转述，原始记录未附） |
| E004 | PDF p4 | 图像+文字 | 1#、2# 样品 | X-ray | item 表（Wire / Bump position）两行，图像显示打线区与 bump 阵列；Remark：未发现线与 bump 位置偏移异常 | 排除明显贴装/打线位置偏移（限本样品） | 【实测现象】 |
| E005 | PDF p5 | 图像+文字 | 3#、4# 样品 | X-ray | 同 p4 模板；Remark：未发现线与 bump 位置偏移异常 | 同上 | 【实测现象】 |
| E006 | PDF p6 | 图像+文字 | 5#、6# 样品 | X-ray | 同 p4 模板；Remark：未发现线与 bump 位置偏移异常 | 同上 | 【实测现象】 |
| E007 | PDF p7 | 图像+文字 | 该 lot 中所有 BIN8 不良品 | C-SAM、T-SAM | C-SAM 图像为两排封装顶部视图，样品表面丝印可见「模组厂A + 128G UFS 料号 + 日期码 2346-RB」（料号末位字符不清晰，【待确认】）；T-SAM 图像为一排封装；结果列标注「1.未发现 die crack / 缺胶异常」「1.未发现分层异常」；Remark：未发现缺胶与分层的异常 | 排除缺胶与分层异常（限该 lot 全部 BIN8 不良品在该检测方法可分辨范围内） | 【实测现象】（丝印内容【待确认】） |
| E008 | PDF p8 | 图像+文字 | I11 | Decap | I11 两幅 decap 后视图（含 flash die 与周边胶体），未见明显裂纹；Remark 1：I11 产品 decap 后未发现线坏品与 die crack 异常 | 该样品在 decap 后未见线坏品与 die crack | 【实测现象】 |
| E009 | PDF p8 | 图像+文字 | I82 | Decap + 显微放大 | I82 视图中红色虚线框标注关注区域并放大为两幅插图；插图中红色尺寸标注为 3.4um、-1.8um、0 um（数值本身【待确认】）；右侧截面/斜视图中红色箭头指向一处灰蓝色异常区域并标注「疑似外物」；Remark 2：I82 产品 decap 后未发现线坏品，但是发现 flash die 有疑似外物导致的 die crack 异常 | 分析：DA 时 flash die 底部有外物，在完成 WB 后做 MOLD 时造成暗裂，decap 腐蚀胶体后出现 die crack | 图像与「疑似外物」观察为【实测现象】；成因解释为【分析推断】 |
| E010 | PDF p9 | 图像+文字 | I82 | 3D X-ray | 左侧为金色表面视图，右侧为 4 幅 3D X-ray 视图（俯视、侧视、斜视）；Remark：未发现有爬锡与 bump short 异常 | 排除 I82 单粒样品的爬锡与 bump short（限该检测方法） | 【实测现象】 |
| E011 | PDF p10 | 图像+文字+表格 | I11、I82 的 control die | Decap + 显微观察 | Item A/B/C/D × I11/I82 共 8 个观察位置的照片，Result 列 4 行全部为 No chipping；右侧小图为 A/B/C/D 观察位置示意图；Remark 原文为「未control die侧面有chipping.」 | 未发现 control die 侧面 chipping（限两粒样品与 A/B/C/D 四个位置） | 【实测现象】；Remark 原文语义与表格结果矛盾，原文照录并标【待确认】 |
| E012 | PDF p11 | 文字 | 全部样品 | 无（阶段结论） | 原因分析总结 4 条：1. 失效的产品没有规律与连贯性；2. X-ray 未发现线坏品与 bump ball offset 异常；3. T/C-sam 未发现缺胶与分层异常；4. Decap 后未发现 control die 有侧面 chipping，I82 Flash die crack 疑似底部外物造成，3D X-ray 未发现 bump short 异常；结论「综上所述，在失效坏品上未发现封装的异常,需要与测试部门一起作进一步分析失效」 | 报告未给出根因，明确要求与测试部门继续分析 | 【分析推断】（阶段结论，问题未闭环） |
| E013 | 来源文件 2 PDF p1 | 文字 | 报告本身 | 无 | 页面内容与来源文件 1 的封面完全相同：标题「UFS Test Bin8 fail analysis report for Lot T23K313」、Prepare：IC封装研发部、Date：2023/11/28；无任何分析内容 | 无 | 【待确认】（两份文件为同一报告，`for SMI` 版本仅含封面页，未发现差异内容） |

## 保留图片清单（与 `evidence/images/` 一一对应）

| 文件名 | 来源页 | 对象/样品 | 检测方法 | 图中文字/箭头/框选/尺寸标注 | 可直接观察到的现象 | 原报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| src1-page-002-table.png | PDF p2 | Lot T23K313 / A23K179 | 无（测试数据表） | 表头 Device / 封装号 / LOT 号 / PN / 阶段 / in / out / yield / bin1~bin8 / 结束时间 | FT1 6ea BIN8 fail，FT2 全数 bin1 | FT1 有 6ea BIN8 fail | 是（已逐格核对数值） |
| src1-page-003-strip-map.png | PDF p3 | 6 粒 BIN8 失效品 | Strip mapping | 5×90 编号阵列；红/黄/粉色高亮单元 I11、I82、I54、I64、M8、E68；右侧蛇形箭头；下方 M8/E68 照片与 SIM 分析红字 | 失效单元分散在不同行/不同片，位置无连贯性 | Bin8 fail 分布在不同片上，control die 没有连贯性 | 是（已放大核对高亮单元编号与颜色） |
| src1-page-004-xray.png | PDF p4 | 1#、2# | X-ray | item 列 1#/2#；Wire、Bump position 两列图像；底部 Remark 红字 | 打线区与 bump 阵列成像正常，未见偏移 | 未发现线与 bump 位置偏移异常 | 是 |
| src1-page-005-xray.png | PDF p5 | 3#、4# | X-ray | 同上 | 同上 | 同上 | 是 |
| src1-page-006-xray.png | PDF p6 | 5#、6# | X-ray | 同上 | 同上 | 同上 | 是 |
| src1-page-007-sam.png | PDF p7 | 该 lot 全部 BIN8 不良品 | C-SAM、T-SAM | 左侧 C-SAM/T-SAM 标签与图像，右侧结果列文字；样品丝印文字 | C-SAM/T-SAM 图像未见裂纹/缺胶/分层特征 | 未发现缺胶与分层的异常 | 是（丝印文字已放大核对，末位字符不清晰） |
| src1-page-008-decap.png | PDF p8 | I11、I82 | Decap | 红色虚线框、红色箭头、放大插图、尺寸标注 3.4um / -1.8um / 0um、「疑似外物」红字 | I11 未见裂纹；I82 flash die 区域可见裂纹状异常与一处灰蓝色疑似外物 | DA 时 flash die 底部有外物，MOLD 造成暗裂，decap 后出现 die crack | 是（已放大核对尺寸标注与「疑似外物」标注） |
| src1-page-009-3d-xray.png | PDF p9 | I82 | 3D X-ray | 左侧金色表面视图、右侧 4 幅 3D 视图；底部 Remark | 未见爬锡与 bump short 特征 | 未发现有爬锡与 bump short 异常 | 是 |
| src1-page-010-decap.png | PDF p10 | I11、I82 的 control die | Decap + 显微观察 | Item/Result 表格；A、B、C、D 四行各含 I11 与 I82 照片；右侧 A/B/C/D 位置示意图 | 8 个位置照片中 control die 侧面均未见缺口 | 未发现 control die 侧面 chipping（Remark 原文表述有误） | 是 |

## 跨案例引用说明

跨案例 FA-2026-017（`downloads/主控SM2754BB正崩问题初步分析.pdf`）提出：同一 Lot T23K313 曾出现 BIN8 SRAM fail，IR 分析发现 die 侧面 Sidewall Chipping 导致。该信息**不是本报告的证据**，仅作为假设列入 `analysis/hypotheses.md`（H05），并标注【分析推断】与来源案例。本报告 PDF p10 明确记载 I11、I82 未发现 control die 侧面 chipping，构成反证。