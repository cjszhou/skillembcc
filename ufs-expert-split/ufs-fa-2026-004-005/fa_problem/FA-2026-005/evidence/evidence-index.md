# FA-2026-005 证据索引

来源文件：`downloads/SM2754BB1_H8_leakage_current_increase_20240730v1.pdf`（共 18 页）

状态取值：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`。

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF p2 | 文字 | SM2754BB1 H8 | 规格对比 | LV2 正常 300~350uA、SPEC < 650uA；LV3 正常约 150uA、SPEC < 525uA；建议放宽为 LV2 < 850uA、LV3 < 650uA。依据：60u、3000 次 LV3.1 试验最大偏移 150uA；基于 Magnum V 数据偏移可达 500uA | 建议调整为原中心点加上 offset；物理性永久漏电仍可被 LV3 筛出，非随机静态功耗异常仍可被 LV2 筛出（Slow/Fast LV2 皆 > 850uA） | 【分析推断】 |
| E002 | PDF p3 | 文字 | 失效样机 / FW | 假设验证（TFW） | TFW 结果更新：关闭 APHY 时钟仍是 fail。LV2 或 LV3 可否由 FW 修补尚未定论；UFS3.1 与 UFS2.2 进 H8 唯一区别是 MPHY 使用 1.8V 而非 1.2V | 若 APHY 时钟强制关闭的 TFW patch 能正常工作，则预期 LV3 可由 FW 修补且副作用小（LV3 退出从 HW Reset 开始）；LV2 较难修补；UFS2.2 若遇同样 corner case 也会出现 | 【实测现象】 |
| E003 | PDF p4 | 图像+文字 | 失效样机 | 示波器波形（TFW） | 波形标注 `STOP CLK PATCH`、`GO_LV3.1`、`LV3.1`；CH1 1.00V/div、CH2 0.0V、CH3 20.0mV/div；时间轴 2.00s/div，捕获时间 6/17/2024 | Patch 关闭 APHY 时钟仍是 fail；fail 当次 GO LV3 后 FW 正常操作对 MPHY 降压至 0.712V；fail 当次 GO LV3 时间点也落在平均值附近，没有异常堕后或提前 | 【实测现象】 |
| E004 | PDF p5 | 文字 | 失效样机 | TFW2 验证 | TFW2：GO LV3.1 不调整 0.712V 仍是 fail | 并非电压切换问题；关闭 APHY 时钟仍 fail 的可能解释是 fail 非原先预期点，原本 FW 已正确关闭 APHY clock，Test FW 多下 patch 没有产生影响 | 【实测现象】 |
| E005 | PDF p6 | 文字 | MPHY 关闭控制电路 | 时序分析（CDC / 亚稳态） | 所有 MPHY 都被关闭（甚至被强制关闭），但实际上电流增加了小部分。列出的四类可能机制：同步 latch/de-glitch 设计、竞争条件、时钟域交叉（CDC）、亚稳态。MPHY 关闭控制信号均以 de-glitch 设计，TX 内部有一个参考电流模块为 CDC 控制。仿真显示未关闭参考电流模块，电流会增加 322uA；未关闭控制的 net 为 floating + leak，一般漏电流变异较大 | 可能原因是部分关闭控制信号未正确传递到 MPHY 内部电路：CDC 控制可能打中亚稳态而使关闭传递延迟（慢于 PLL 时钟负边沿），导致未关闭 | 【分析推断】 |
| E006 | PDF p7 | 文字 | good die | 风险评估 | 假设每颗 good die 50 次可复制 1 次 H8 current 增加，且非每次连续出现；假设 1.2V 领域由 4.2V battery 经 LDO 提供，额外 140uA（280uA − 140uA）将消耗额外 0.168mW（140uA × 1.2V）；3000mAh 电池待机一周 168h 减为 166.5h，约损失 1.5 小时 | Leakage 非永久性增加，代表非 damage die、device 功能未受影响；即使测试当下打中 H8 电流增加仍认为是 good die；观察到 random H8 leakage 增加的风险相对较低 | 【分析推断】 |
| E007 | PDF p8 | 文字 | UFS2.2 产品 | 静态功耗测试（VCCQ2） | 测试 UFS2.2 产品静态功耗测试项时发现有芯片的 VCCQ2 功耗飘高，与正常测试值比较大约一倍；正常值 450~780uA，异常值接近 1mA；复测后功耗可回到正常测试值范围 | 电流非永久增加；判断电流增加原因为模块未关闭 | 【实测现象】 |
| E008 | PDF p9 | 文字 | UFS2.2 产品 | 风险评估 | 非永久性增加，差异约 120uA-550uA；worst case 额外 550uA（1mA − 450uA）消耗额外 0.66mW（550uA × 1.2V）；168h 减为 163h（损失约 5 小时）；48h 减为 47.58h（损失约 25 分钟）；概率 2% 时损失约 0.5 分钟可忽略 | 随机静态待机电流增加对整体功耗影响不大，风险较低；建议维持 spec 不额外卡严，仅需考虑筛除静态待机电流永久增加的不良 | 【分析推断】 |
| E009 | PDF p10 | 图像 | 关闭控制电路 | 电路图 + 时序图 | 电路示出 dat→adat→（bq1_dat、bq2_dat 两级 latch）→输出，时钟 aclk / bclk 分离，波形中标示 `adat changing`、`bq1_dat`、`bq2_dat`，并标注「Clock signal is initially metastable but is sampled "high" on the next active clock edge」「bq2_dat is synchronized and valid」 | 开关控制仅实践 1 级 de-glitch latch，无 2 级 latch 跨时钟（CDC）兼容设计；可能出现 bq1_dat 相同 metastable 现象 | 【分析推断】 |
| E010 | PDF p11 | 图像 | TX 参考电流模块 | 电路图（仿真条件） | 未正常关闭状态：`pu = 1`，`tx_20u_v2` 的 nbias 为 `floating`，`drv_is_tune` 输出 `iout = 322 uA`；正常关闭状态：`pu = 0`，nbias = 0，`iout = 0`，标注 `0.14 uA` | 对应 FAIL 的两种状态（未正常关闭 / 正常关闭） | 【分析推断】 |
| E011 | PDF p12 | 图像+文字 | TX 参考电流模块 | 温度仿真（Sim vpp_tx_leakage_current） | 曲线纵轴 uA（315~345）、横轴温度（-30~110°C），标注点「25, 322.23022」与「85, 338.54404」；曲线在 25~85°C 之间单调上升 | TX 参考电流模块未关闭；25c 322uA；85c 仅增加至 338.5uA（+16.5uA） | 【分析推断】 |
| E012 | PDF p13 | 文字 | 客户提供 30 pcs LV2/LV3.1 | 高低温电流测量（引用 APPENDIX） | 客户提供 30 pcs LV2、LV3.1 电流测量值，测量温度范围为 -25 至 90c；85c 时的平均漏电流约是 25c 时的 3.2 倍（参阅 APPENDIX），3.2 倍结果是基于整个芯片，其中包含逻辑电路和 SRAM | MPHY TX 偏置电流电路中没有大量逻辑器件，漏电流不会倍数增加，85c 仿真结果仅增加 16.5uA；在高达 85c 时 TX 内部参考电流模块漏电流占比减少；因此判断温度增加无额外风险 | 【分析推断】 |
| E013 | PDF p14 | 文字 | 全部 | 阶段结论 | MPHY TX 内部参考电流模块关闭控制信号为 CDC，可能机率性产生亚稳态而关闭信号延迟，慢于 PLL 时钟负边沿，导致模块未关闭；仿真显示模块未关闭时电流仅增加约 322uA，但漏电流变异较大；仿真显示 25c 至 85c 仅增加 16.5uA 为 338.5uA；未关闭随机事件符合测试结果 | CDC 为硬件问题，一般只能通过电路修改解决，无法 patch；建议调整 Spec 避免 overkill | 【分析推断】 |
| E014 | PDF p16 | 图像 | 客户 30 pcs | 箱线图（温度 vs VCCQ2 电流） | 标题「不同低温, Deepsleep VS Hibernate 下VCCQ2电流值」；图例区分 Hibernate（蓝）与 DeepSleep（红）；横轴 温度(℃) -25~90，纵轴 电流(uA) 0~1,500,000；两模式中位数均随温度单调上升，箱体与须状范围随温度扩大 | 正文 p13 引用 APPENDIX（本页）说明 85°C 平均漏电流约为 25°C 的 3.2 倍 | 【待确认】 |
| E015 | PDF p17 | 图像 | 客户 30 pcs | 箱线图（同上，叠加趋势线） | 与 p16 同一图表与数据点，另叠加虚线趋势线与 25°C、85°C 参考竖线（参考竖线位置与 p16 中蓝色辅助曲线一致） | 同上（正文引用 APPENDIX 支撑 3.2 倍结论） | 【待确认】 |

## 保留图片明细

| 图片文件 | 来源页 | 对象/样品 | 检测方法 | 图中标注/文字 | 可直接观察到的现象 | 报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| `evidence/images/page-004-waveform.png` | PDF p4 | 失效样机（未给编号） | 示波器波形（TFW） | 标题「TFW结果: LV3.1 FAIL 分析」；示波器窗口标注 `STOP CLK PATCH`（指向约 9.94s 处）、`GO_LV3.1`、`LV3.1`（指向约 10.3s 处）；CH1 1.00V、CH3 20.0mV；时间轴 2.00s/div；捕获时间 6/17/2024 3:04:23 PM | 波形在 GO LV3 后进入 LV3.1 区间，电平下移；STOP CLK PATCH 位置落在 fail 区间内 | Patch 关闭 APHY 时钟仍是 fail；fail 当次 GO LV3 时间点落在平均值附近 | 是（已实际查看 PNG） |
| `evidence/images/page-010-circuit.png` | PDF p10 | 关闭控制电路 | 电路图 + 时序图 | 「开关控制仅实践1级 de-glitch latch，无2级latch跨时钟(CDC)兼容设计」「可能出现bq1_dat相同metastable现象」；图中 dat/adat、bq1_dat/bq2_dat、aclk/bclk、Sync clock、`adat changing`、`bq2_dat is synchronized and valid` | 两级 latch 串联于不同时钟域；时序图中 bq1_dat 在 aclk 负边沿附近出现不确定区间（红框） | 仅 1 级 de-glitch latch、无 2 级 latch CDC 兼容设计，可能产生 metastable | 是（已实际查看 PNG） |
| `evidence/images/page-011-circuit.png` | PDF p11 | TX 参考电流模块 | 电路图（两种状态） | 「未正常关闭状态」`pu = 1`、`nbias` = `floating`、`iout` = `322 uA`；「正常关闭状态」`pu = 0`、`nbias` = `0`、`iout` = `0`、`0.14 uA`；模块名 `tx_20u_v2`、`drv_is_tune` | 未关闭时 nbias 悬空并输出 322uA；正常关闭时输出 0.14uA | 对应 FAIL 的未正常关闭与正常关闭两种状态 | 是（已实际查看 PNG） |
| `evidence/images/page-012-simulation.png` | PDF p12 | TX 参考电流模块 | 温度仿真曲线 | 标题「高温TX参考电流电路仿真」；「TX 参考电流模块未关闭」「25c 322uA」「85c 仅增加至338.5uA (+16.5uA)」；曲线纵轴 Sim vpp_tx_leakage_current (uA) 315~345，横轴 TEMPERATURE (degC) -30~110；数据标签「25, 322.23022」「85, 338.54404」 | 曲线在 25°C 附近约 322uA，在 85°C 约 338.5uA，全区间波动约 317~340uA | 85c 仅增加 16.5uA，温度增加无额外风险 | 是（已实际查看 PNG） |
| `evidence/images/page-016-curve.png` | PDF p16 | 客户 30 pcs | 箱线图（Appendix） | 标题「不同低温, Deepsleep VS Hibernate 下VCCQ2电流值」；图例 Hibernate（蓝）、DeepSleep（红）及中位数序列；图例文字含 `POWER_STATIC_HSG48_FAST_SLEEP_HIBERNATE_VCCQ_MAX(nA)`、`...DEEPSLEEP_HIBERNATE_VCCQ_MAX(uA)`；纵轴 电流(uA) 0~1,500,000；横轴 温度(℃) -25~90 | 两组箱线图中位数随温度上升；25°C 附近 Hibernate 中位数明显高于 DeepSleep；85~90°C 两者均升至最高 | 正文引用本页支撑「85°C 平均漏电约为 25°C 的 3.2 倍」 | 是（已实际查看 PNG）；纵轴单位标注【待确认】 |
| `evidence/images/page-017-curve.png` | PDF p17 | 客户 30 pcs | 箱线图 + 趋势线（Appendix） | 与 p16 相同标题与图例；额外叠加虚线趋势线与 25°C、85°C 位置的参考竖线 | 与 p16 同一数据分布，趋势线显示两模式电流随温度近似单调上升 | 同上 | 是（已实际查看 PNG）；纵轴单位标注【待确认】 |

## 覆盖范围说明

- p1 封面、p15 Appendix 分隔页、p18 Thank You 无分析内容，未列为证据。
- 本案例所有「未发现异常」类结论均限定在报告的检测方法与样品范围内；本报告未提供 X-ray/SAT/Decap 等破坏性分析证据。
- E014/E015 的纵轴单位与正文量级不一致，相关结论（3.2 倍）保持为报告解释，不作为本案例的独立实测结论。