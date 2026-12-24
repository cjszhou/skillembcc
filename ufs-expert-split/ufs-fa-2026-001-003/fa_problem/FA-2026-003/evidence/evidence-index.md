# FA-2026-003 证据索引

- **src1** = `downloads/LCFC拷贝大文件掉速问题整理.pdf`（8 页，代工厂A 整理，Updated 2023/9/26）
- **src2** = `downloads/S390-RPL-Win11_unstable performance when copying large files 20231018---升级CS5.pdf`（12 页，2023/10/18）
- 状态取值仅用：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`。
- 「原始观察」只写数据/图像/日志直接显示的内容；「报告解释」写原报告作者的解释。

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | src1 p2 | 文字+图像 | 模组厂A UFS（`RUGMGKH128DBB`/G1） | 桌面大文件 copy 到 C 盘，Windows 资源管理器速度曲线 | 剩余 49.1G 容量时：copy3G 由平缓的高处约 2.4GB/s 陡然降到几十 MB/s 并保持在几十 MB/s；copy20G 在 150MB/s 到 40MB/s 左右上下振荡；截图 96% complete 时 Speed 75.8 MB/s | 客户反馈模组厂A UFS 在剩余 49.1G 容量、copy 3G/20G 文件时存在掉速问题 | 【客户反馈】 |
| E002 | src1 p2 | 文字 | 模组厂A UFS vs 竞品 | 客户测试规范比对 | 品牌商A 规范：1) 要求不能有明显波动（报告标注「模组厂A 不符」）；2) 模组厂A copy 20G 耗时约 120s，其他家约 100s，比竞品慢，但品牌商A 无此要求 | 报告据此提出规范符合性差异，但明确指出「比竞品慢」不是品牌商A 的要求项 | 【实测现象】 |
| E003 | src1 p3 | 文字+图像 | 竞品厂商A | 同平台 copy 测试截图 | 客户反馈竞品拷贝性能稳定：COPY 3G 稳定在 190MB/s（截图 191 MB/秒），COPY 20G 无明显波动（截图 204 MB/秒） | 作为对照，说明同客户平台上存在表现稳定的器件 | 【实测现象】 |
| E004 | src1 p4 | 文字+图像 | S380 Alder Lake 平台；模组厂A UFS vs 竞品厂商B | 内部平台 copy 10G 文件复现测试 | 内部有 S380 2 台 Alder Lake、4 台 Raptor Lake，另取得 1 台客户 S390 Raptor Lake（客户当前 EVT 版本，系统 2215）；ADL 平台截图：模组厂A 132 MB/s、竞品厂商B 159 MB/s，波形较平稳 | 报告结论「Alder Lake 平台拷贝大文件较为平稳」，即 ADL 平台未复现波动 | 【实测现象】 |
| E005 | src1 p5 | 文字+图像 | S380 Raptor Lake（竞品厂商A）vs S390 Raptor Lake（模组厂A） | 内部/客户平台 copy 10G 文件复现测试 | 截图 S380 RPL 竞品厂商A 218 MB/s（波形有起伏）、S390 RPL 模组厂A 瞬时 0.97 MB/s（波形明显波动） | 报告结论「Raptor Lake 平台能复现到波动问题，竞品厂商A 波动较我们好一些」 | 【实测现象】 |
| E006 | src1 p6 | 文字 | 模组厂A FW 读写策略 | 行为分析 | 1) desktop copy 到 C 盘行为是同时写同时读；2) copy 文件显示为读性能；3) 当前 FW 策略读优先，最开始性能非常好，当 host buffer 满了之后 FW 处理写命令、读不做处理，此时显示性能较差；4) 需要保证性能平稳需做读写平衡处理（read 几笔后再 write），read write 交替方式可能会增加开销 | 报告把波动归因于 FW 读优先策略在 host buffer 满后的读/写调度失衡 | 【分析推断】 |
| E007 | src1 p6 | 图像+文字 | 模组厂A UFS（调整 read/write 平衡 TFW） | 桌面 copy 20G 文件 + 资源监视器曲线 | 「调整 read write 平衡的 TFW copy 测试结果如下」；截图 96% complete 时速度 216 MB/秒，资源监视器磁盘曲线较平稳 | 报告结论「模组厂A copy 20G 文件波动明显改善」 | 【实测现象】 |
| E008 | src1 p7 | 文字 | SMI / 模组厂A | 计划项 | 「请 SMI 出 read write 平衡 TFW，内部优先验证性能」 | 明确下一步动作与责任方 | 【分析推断】 |
| E009 | src2 p3 | 文字+表格 | 品牌商A & 代工厂A；`RUGMGKH128DBB` | 客户问题登记表 | 2023/9/14 合肥代工厂A 反馈：S390-RPL Win11 平台 EVT 阶段使用模组厂A 128GB UFS（`RUGMGKH128DBB`）将桌面大文件拷贝到 C 盘时性能不稳定、存在波动；Fail Rate 100%；Platform S390、Chipset Intel Raptor Lake、CPU Core™ i3-1315U、OS Win11-22H2 22621.2215、BIOS 与 Others 为「/」；Device `RUGMGKH128DBB`、Density 128GB、FW G1 | 作为问题来源、平台与芯片信息登记 | 【客户反馈】 |
| E010 | src2 p4 | 图像+文字 | 模组厂A UFS | 测试 Flow（开机后桌面大文件拷到 C 盘） | 测试 Flow：开机后将电脑桌面上的大文件拷贝到 C 盘目录下，观察性能变化，存在明显波动，波动范围 200MB/s 到 70MB/s 左右；截图为 模组厂A 拷贝 20GB 文件，95% complete 时 Speed 97.2 MB/s，波形呈周期性锯齿下陷 | 报告据此定义失效现象与波动范围 | 【实测现象】 |
| E011 | src2 p5 | 文字 | 模组厂A FW | 行为分析/阶段结论 | a) 拷贝弹窗显示的曲线是「将 UFS 中的文件复制到 UFS 中」的行为，同时包含从 UFS 读取和写入（Windows 读取一部分数据到 DRAM 缓存，再从缓存写入 UFS）；b) 性能表现与 UFS 处理单独读或写任务的性能、以及 FW 处理混合读写任务的机制相关；c) 模组厂A UFS 处理单独读或写任务时性能表现正常（CDM 测试）；d) 混合读写时优先处理读任务是 SPEED 明显波动的原因，可通过 FW 调整读写策略解决。备注：该行为相当于 read/write 交叉，由 FW 策略读优先引起，不做读优先则读写混合性能会相对差一些（实际业务更多是读写混合），不影响单纯读性能或单纯写性能，属于正常情况，不是 FW bug | 报告结论：**这是 UFS FW 读写策略选择，不是 FW BUG** | 【分析推断】 |
| E012 | src2 p6 | 图像+表格 | `RUGMGKH128DBB` / G1 FW | CDM 8.0.4 x64（1GiB，C: 49% (58/119GiB)） | SEQ1M Q8T1 Read 1088.37 / Write 277.88；SEQ1M Q1T1 Read 878.06 / Write 278.10；RND4K Q32T1 Read 280.94 / Write 115.36；RND4K Q1T1 Read 18.73 / Write 24.64（单位 MB/s） | 报告结论「模组厂A UFS 单独读写性能测试（CDM 测试 with G1 FW）…性能表现正常」；文字层「sequence Read 约 1088MB/s、sequence Write 约 277MB/S」与 SEQ1M Q8T1 一致 | 【实测现象】 |
| E013 | src2 p7 | 图像（流程图） | 模组厂A FW 命令队列 | FW 读写流程分析 | Read Flow：Handle Read Command → 判断 Write Coming，为 True 时在 FW queue 中处理读命令并「最多从 Hardware queue 取 16 笔 Read Commands」；Write Flow：Handle Write Command → 判断 Read Coming，为 True 时仅在 FW queue 中处理写命令 | 报告说明模组厂A 当前处理混合读写任务时优先处理 Read Commands | 【分析推断】 |
| E014 | src2 p8 | 图像（流程图） | 模组厂A FW 命令队列（调整后） | FW 读写流程分析 | Read Flow：判断 Write Coming 为 True 时仅在 FW queue 中处理读命令；Write Flow：判断 Read Coming 为 True 时在 FW queue 中处理写命令并「最多从 Hardware queue 取 32 笔 Write Commands」 | 报告说明调整 FW 后模组厂A 处理混合读写任务时优先处理 Write Commands | 【分析推断】 |
| E015 | src2 p9 | 图像+文字 | 模组厂A UFS（调整 FW 后） | 桌面 copy 20GB 文件速度曲线 | 截图为 模组厂A 拷贝 20GB 文件，98% complete 时 Speed 171 MB/s，波形基本平直（对照 E010 的锯齿波形） | 报告结论「调整 FW 后，模组厂A UFS 在处理大文件拷贝时，性能表现稳定」 | 【实测现象】 |
| E016 | src2 p10 | 图像+表格 | 调整后 FW（标注 with TFW） | CDM 8.0.4 x64（1GiB，C: 49% (58/119GiB)） | SEQ1M Q8T1 1085.92 / 278.06；SEQ1M Q1T1 889.02 / 278.49；RND4K Q32T1 281.81 / 114.60；RND4K Q1T1 17.77 / 24.28（单位 MB/s） | 报告结论「调整 FW 后，模组厂A UFS 单独读写模式下，Read/Write 性能无变化」；本页标题明确测试对象为 TFW | 【实测现象】 |
| E017 | src2 p11 | 文字 | 模组厂A FW | 阶段结论 | a) COPY 大文件时 UFS FW 需要处理混合读写任务，UFS 默认的 FW 机制以 Read 任务优先，所以 COPY 时出现性能波动；b) 调整 FW 读写策略可以解决 COPY 大文件不稳定问题 | 报告总结与解决方案 | 【分析推断】 |
| E018 | src1 p2（图 `evidence/images/src1-page-002-curve.png`） | 图像（已保留） | 模组厂A UFS | 拷贝速度曲线截图 | 【已人工核对整页渲染图】左图 模组厂A COPY3G：96% complete、Speed 75.8 MB/s，曲线前段高平台后陡降；右图 模组厂A COPY20G：57% complete，绿色柱状曲线在高低之间周期振荡；页面无箭头/框选标注 | 报告以该截图支撑「陡降到几十 MB/s」与「上下振荡」的描述 | 【实测现象】 |
| E019 | src1 p3（图 `evidence/images/src1-page-003-curve.png`） | 图像（已保留） | 竞品厂商A | 拷贝速度曲线截图 | 【已人工核对整页渲染图】左图 竞品厂商A COPY3G：95% 完成、速度 191 MB/秒、文件 test3G、用时约 8 秒；右图 竞品厂商A COPY20G：速度 204 MB/秒、文件 test20G；两图均为播放器截图（含播放按钮） | 报告以该截图支撑「竞品拷贝性能稳定」的对照结论 | 【实测现象】 |
| E020 | src1 p4（图 `evidence/images/src1-page-004-curve.png`） | 图像（已保留） | S380 ADL：模组厂A vs 竞品厂商B | 拷贝速度曲线截图 | 【已人工核对整页渲染图】左图「S380 ADL 模组厂A」：已完成 96%、速度 132 MB/秒、文件 10G_file.txt、剩余项目 1 (714 MB)；右图「S380 ADL 竞品厂商B」：已完成 95%、速度 159 MB/秒、剩余项目 1 (949 MB)；两图曲线均较平稳 | 报告据此说明「AlderLake 平台拷贝大文件较为平稳」 | 【实测现象】 |
| E021 | src1 p5（图 `evidence/images/src1-page-005-curve.png`） | 图像（已保留） | S380 RPL（竞品厂商A）vs S390 RPL（模组厂A） | 拷贝速度曲线截图 | 【已人工核对整页渲染图】左图「S380 RPL 竞品厂商A」：已完成 96%、速度 218 MB/秒；右图「S390 RPL 模组厂A」：95% complete、Speed 0.97 MB/s、文件 10G_file.txt；两图均为播放器截图 | 报告据此说明 Raptor Lake 平台可复现波动，且竞品厂商A 波动较模组厂A 好一些 | 【实测现象】 |
| E022 | src1 p6（图 `evidence/images/src1-page-006-curve.png`） | 图像（已保留） | 模组厂A UFS（调整 read/write 平衡 TFW） | 拷贝速度曲线 + 资源监视器截图 | 【已人工核对整页渲染图】95% complete、速度 216 MB/秒、剩余项目 1 (292 MB)；同页资源监视器显示磁盘活动 99%、平均响应时间 7.4 ms，磁盘曲线 216 MB/s 后回落至 182 MB/s；页面右侧红字标注「模组厂A copy 20G文件波动明显改善」 | 报告以该截图作为读写平衡 TFW 改善波动的直接证据 | 【实测现象】 |
| E023 | src2 p3（图 `evidence/images/src2-page-003-table.png`） | 图像（已保留） | 品牌商A & 代工厂A、`RUGMGKH128DBB` | 客户/平台/芯片信息表 | 【已人工核对整页渲染图】表格分 Customer/客户、Description 描述、Failure Info（Platform Info：Platform/Chipset/CPU/OS/BIOS/Others；芯片信息：Device/Density/FW）三部分；CPU 单元格实际内容为「Core™ i3-1315U」（文字层被换行拆分）；BIOS、Others 单元格为「/」 | 报告用于登记问题来源与环境 | 【客户反馈】 |
| E024 | src2 p4（图 `evidence/images/src2-page-004-curve.png`） | 图像（已保留） | 模组厂A UFS | 拷贝速度曲线截图 | 【已人工核对整页渲染图】95% complete、Speed 97.2 MB/s、Name: test20G、Items remaining: 1 (866 MB)；曲线为等高锯齿状周期性下陷（绿色波谷交替），与文字「波动范围200MB/S到70MB/S左右」对应 | 报告据此定义失效现象 | 【实测现象】 |
| E025 | src2 p6（图 `evidence/images/src2-page-006-table.png`） | 图像（已保留） | `RUGMGKH128DBB` / G1 FW | CDM 数据表 | 【已人工核对整页渲染图】CrystalDiskMark 8.0.4 x64 [Admin]，下拉项 5、1GiB、C: 49% (58/119GiB)、MB/s；四行数据与 E012 一致（1088.37/277.88、878.06/278.10、280.94/115.36、18.73/24.64） | 报告据此判定单独读写性能正常 | 【实测现象】 |
| E026 | src2 p7（图 `evidence/images/src2-page-007-flowchart.png`） | 图像（已保留） | 模组厂A FW | 流程图 | 【已人工核对整页渲染图】并列 Read Flow / Write Flow 两个流程图；Read 侧分支框内红字强调「Fetch at most 16 Read Commands from Hardware queue」；分支判断节点标注 True/False | 报告用于说明原 FW 读优先机制 | 【分析推断】 |
| E027 | src2 p8（图 `evidence/images/src2-page-008-flowchart.png`） | 图像（已保留） | 模组厂A FW（调整后） | 流程图 | 【已人工核对整页渲染图】并列 Read Flow / Write Flow；Write 侧分支框内红字强调「Fetch at most 32 Write Commands from Hardware queue」；Read 侧分支框改为仅在 FW queue 中处理读命令（无取 16 笔描述） | 报告用于说明调整后 FW 写优先机制 | 【分析推断】 |
| E028 | src2 p9（图 `evidence/images/src2-page-009-curve.png`） | 图像（已保留） | 模组厂A UFS（调整 FW 后） | 拷贝速度曲线截图 | 【已人工核对整页渲染图】98% complete、Speed 171 MB/s、Name: test20G、Items remaining: 1 (272 MB)；曲线起始有一个短促高峰后即保持基本平直，无 E024 的周期性锯齿 | 报告据此判定调整 FW 后拷贝性能稳定 | 【实测现象】 |
| E029 | src2 p10（图 `evidence/images/src2-page-010-table.png`） | 图像（已保留） | 调整后 FW（with TFW） | CDM 数据表 | 【已人工核对整页渲染图】CrystalDiskMark 8.0.4 x64 [Admin]，条件与 E025 相同；四行数据与 E016 一致（1085.92/278.06、889.02/278.49、281.81/114.60、17.77/24.28） | 报告据此判定调整 FW 后单独读写性能无变化 | 【实测现象】 |

## 未发现异常的适用范围说明

- 「单独读写性能正常」（E012）的适用范围仅为：`RUGMGKH128DBB` / G1 FW 样品、CDM 8.0.4 x64、1GiB 测试档位、C 盘占用 49% 条件下的 SEQ/RND 四项测试；**不能推广为「该料号在所有容量占用与所有测试工具下单独读写均正常」**。
- 「Alder Lake 平台未复现波动」（E004）的适用范围仅为内部 S380 ADL 2 台样机、copy 10G 文件场景；**不能推广为「Alder Lake 平台不存在该问题」**。
- 「两粒/单台样品」级别的观察（客户侧仅 1 台 S390 复测）不足以推导平台级或批次级结论。

## 保留图片清单（与上表一一对应）

| 图片文件 | 对应 Evidence ID | 来源页 | 对象别名 | 检测方法 | 是否人工核对 |
|---|---|---|---|---|---|
| `evidence/images/src1-page-002-curve.png` | E018 | src1 p2 | 模组厂A UFS | curve（拷贝速度曲线截图） | 是 |
| `evidence/images/src1-page-003-curve.png` | E019 | src1 p3 | 竞品厂商A | curve（拷贝速度曲线截图） | 是 |
| `evidence/images/src1-page-004-curve.png` | E020 | src1 p4 | S380 ADL 平台 | curve（拷贝速度曲线截图） | 是 |
| `evidence/images/src1-page-005-curve.png` | E021 | src1 p5 | S380/S390 RPL 平台 | curve（拷贝速度曲线截图） | 是 |
| `evidence/images/src1-page-006-curve.png` | E022 | src1 p6 | 模组厂A UFS（TFW） | curve（拷贝速度曲线 + 资源监视器） | 是 |
| `evidence/images/src2-page-003-table.png` | E023 | src2 p3 | 品牌商A & 代工厂A | table（信息登记表） | 是 |
| `evidence/images/src2-page-004-curve.png` | E024 | src2 p4 | 模组厂A UFS（G1 FW） | curve（拷贝速度曲线截图） | 是 |
| `evidence/images/src2-page-006-table.png` | E025 | src2 p6 | G1 FW | table（CDM 数据） | 是 |
| `evidence/images/src2-page-007-flowchart.png` | E026 | src2 p7 | 模组厂A FW | flowchart（读写流程） | 是 |
| `evidence/images/src2-page-008-flowchart.png` | E027 | src2 p8 | 模组厂A FW（调整后） | flowchart（读写流程） | 是 |
| `evidence/images/src2-page-009-curve.png` | E028 | src2 p9 | 模组厂A UFS（调整 FW 后） | curve（拷贝速度曲线截图） | 是 |
| `evidence/images/src2-page-010-table.png` | E029 | src2 p10 | 调整后 FW（TFW） | table（CDM 数据） | 是 |

> 未保留页面说明：src1 p1（封面）、src1 p7（纯文字计划页）、src1 p8（End 页）、src2 p1（封面）、src2 p2（目录）、src2 p5（纯文字分析页）、src2 p11（纯文字结论页）、src2 p12（致谢页）均无独立图像证据，内容已完整转录至 `_report-map.md`、`case.md` 与 `conclusion.md`。