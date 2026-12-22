# FA-2026-005 报告地图

来源文件：`downloads/SM2754BB1_H8_leakage_current_increase_20240730v1.pdf`（共 18 页）

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面：SM2754BB1 H8 Leakage Current Increase（2024.07.30） | 无分析内容 | 报告本身 | 报告日期 2024.07.30 | 无分析内容 |
| 2 | Spec | 背景/规格 | SM2754BB1 H8 | LV2 正常 300~350uA、SPEC < 650uA；LV3 正常约 150uA、SPEC < 525uA；建议放宽为 LV2 < 850uA、LV3 < 650uA；依据 60u/3000 次 LV3.1 最大偏移 150uA 与 Magnum V 偏移可达 500uA | case.md、evidence-index.md（E001） |
| 3 | Q & A | 假设/阶段结论 | FW patch 可行性、UFS2.2 影响 | LV2/LV3 能否由 FW 修补；UFS3.1 与 UFS2.2 进 H8 唯一差异为 MPHY 用 1.8V 而非 1.2V；TFW 更新：关闭 APHY 时钟仍是 fail | case.md、evidence-index.md（E002）、analysis/hypotheses.md |
| 4 | TFW结果: LV3.1 FAIL 分析 | 测试数据（波形） | 失效样机 | Patch 关闭 APHY 时钟仍 fail；fail 当次 GO LV3 后 FW 正常操作将 MPHY 降压至 0.712V；GO LV3 时间点落在平均值附近 | evidence/images/page-004-waveform.png、evidence-index.md（E003） |
| 5 | TFW结果 | 阶段结论 | 失效样机 | 关闭 APHY 时钟仍 fail 可能代表 fail 非原先预期点（原 FW 已正确关闭 APHY clock）；TFW2：GO LV3.1 不调整 0.712V 仍是 fail，非电压切换问题 | evidence-index.md（E004）、analysis/hypotheses.md |
| 6 | 分析 | 假设 | MPHY 关闭控制电路 | 所有 MPHY 均被关闭（甚至强制关闭）但电流仍小量增加；同步 latch/de-glitch、竞争条件、时钟域交叉（CDC）、亚稳态四类可能原因；TX 内部参考电流模块为 CDC 控制，仿真未关闭时电流增加 322uA | evidence-index.md（E005）、analysis/hypotheses.md |
| 7 | 風險評估 | 风险评估 | good die | Leakage 非永久性增加、非 damage die；每颗 good die 50 次可复制 1 次；额外 140uA（280-140uA）对应 0.168mW；3000mAh 电池待机一周 168h 减为 166.5h | case.md、conclusion.md（E006） |
| 8 | VCCQ2静态功耗增加问题 | 测试数据 | UFS2.2 产品 | 静态功耗测试中 VCCQ2 飘高：正常 450~780uA、异常接近 1mA；复测可回到正常范围；判断为模块未关闭 | case.md、evidence-index.md（E007） |
| 9 | VCCQ2静态功耗随机增加風險評估 | 风险评估 | UFS2.2 产品 | 差异约 120~550uA；worst case 额外 550uA（1mA-450uA）对应 0.66mW；168h→163h、48h→47.58h；建议维持 spec 不额外卡严 | conclusion.md、evidence-index.md（E008） |
| 10 | CDC 电路示意图 | 电性分析（电路/时序） | 关闭控制电路 | 开关控制仅实践 1 级 de-glitch latch，无 2 级 latch 跨时钟（CDC）兼容设计；可能出现 bq1_dat 相同 metastable 现象 | evidence/images/page-010-circuit.png、evidence-index.md（E009） |
| 11 | TX参考电流电路对应 FAIL | 电性分析（电路/仿真） | TX 参考电流模块 | 未正常关闭（pu=1）：nbias floating、iout 322uA；正常关闭（pu=0）：nbias=0、iout 0.14uA | evidence/images/page-011-circuit.png、evidence-index.md（E010） |
| 12 | 高温TX参考电流电路仿真 | 仿真 | TX 参考电流模块 | 25c 322uA、85c 仅增至 338.5uA（+16.5uA）；曲线标注 25, 322.23022 与 85, 338.54404 | evidence/images/page-012-simulation.png、evidence-index.md（E011） |
| 13 | 高温条件風險評估 | 风险评估 | 客户提供 30 pcs LV2/LV3.1 | 测量温度 -25~90°C；85°C 平均漏电约为 25°C 的 3.2 倍（整芯片，含逻辑与 SRAM）；TX 偏置电流电路无大量逻辑器件，仿真仅 +16.5uA；判断温度增加无额外风险 | evidence-index.md（E012） |
| 14 | 结论 | 阶段结论 | 全部 | CDC 为硬件问题，一般只能通过电路修改解决，无法 patch；建议调整 Spec 避免 overkill | conclusion.md、evidence-index.md（E013） |
| 15 | Appendix | 无分析内容 | — | 仅 Appendix 分隔页 | 无分析内容 |
| 16 | Appendix 图表：不同低温, Deepsleep VS Hibernate 下 VCCQ2 电流值 | 测试数据（图表） | 客户 30 pcs | 箱线图：横轴温度 -25~90°C、纵轴 0~1,500,000；Hibernate（蓝）与 DeepSleep（红）两模式电流随温度上升 | evidence/images/page-016-curve.png、evidence-index.md（E014） |
| 17 | Appendix 图表：同上（叠加趋势线与 25°C/85°C 参考竖线） | 测试数据（图表） | 客户 30 pcs | 与 p16 同一图表，另叠加趋势虚线与 25°C、85°C 参考竖线 | evidence/images/page-017-curve.png、evidence-index.md（E015） |
| 18 | Thank You | 无分析内容 | — | 版权与商标声明 | 无分析内容 |