# FA-2026-008 证据索引

来源文件：`downloads/SM2754_BIC5_UnionMem_FactoryFlow_FT3GetBINLevelFail_W0414.pdf`（共 4 页）

状态取值：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`。

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF p2 | 文字 | 失效样品（工厂流程） | 配置登记（Summary） | Device SM2754BB；FW Version FW R54M-138597；Sample Bic5 4-Plane DDP 128GB；Platform SM3350 + MP Tool（Factory Flow） | 报告以此界定本案例的设备、版本、样品与平台范围 | 【客户反馈】 |
| E002 | PDF p2 | 文字 | MP Tool / 失效样品 | 失效现象登记（Summary） | Fail Symptom：MP tool feedback get BIN level fail | 报告把失效现象登记为 MP Tool 反馈获取 BIN level 失败；未给出报错码或日志 | 【客户反馈】 |
| E003 | PDF p3 | 文字 | 失效样品 | 失效条件说明 | Fail Condition：If there are too many bad block, it would be fail on get BIN level flow. | 报告认为 bad block 过多是该流程失效的触发条件；未给出 bad block 数量阈值 | 【分析推断】 |
| E004 | PDF p3 | 文字 | VU Command 0x40C3 / MP Tool | 根因说明 | Root cause：The VU Command 0x40C3 (Get Bad Block Detail Information) only transfer 4KB data to Host, it would let MP Tool check BIN level fail if the sample has too many bad block. | 报告把 get BIN level fail 归因于 VU 0x40C3 只向 Host 传输 4KB 数据，bad block 过多时数据不足以让 MP Tool 完成 BIN level 检查 | 【分析推断】 |
| E005 | PDF p3 | 文字 | 内部规格文档 | 引用文档 | The document of「SM2754 VU Command 规格文件（内部文档，名称已脱敏）」, it would explain VU Command 0x40C3 format；版本信息 v0.2_W0321 | 报告以该内部文档说明 VU Command 0x40C3 的格式（原文件名含客户简称，已按登记表脱敏） | 【分析推断】 |
| E006 | PDF p3 | 文字 | VU Command 0x40C3 / Host | 纠正措施（未验证） | Solution：This VU would modify as align 4KB, It means the host could decide the transfer data length only need to align 4KB. | 报告给出的修复方向为「该 VU 改为按 4KB 对齐，Host 按 4KB 对齐决定传输长度」；报告未提供修复后验证记录 | 【分析推断】 |
| E007 | PDF p1 | 文字 | 报告本身 | 报告日期核对（整页渲染核对） | 封面标注 W0413；源文件名标注 W0414；PDF 元数据创建日期为 2023-04-14（与文件名一致） | 报告未解释两处日期差异 | 【待确认】 |
| E008 | PDF p3 | 图像（整页渲染） | Fail Condition / Root cause / Solution | 页面渲染核对 | 保留图片 `page-003-rootcause.png`；页面为纯文字三级条目（Fail Condition / Root cause / Solution），无图表、箭头或框选 | 同 E003~E006 | 【分析推断】 |

## 保留图片明细

| 图片文件 | 来源页 | 对象/样品 | 检测方法 | 图中标注/文字 | 可直接观察到的现象 | 报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| `evidence/images/page-003-rootcause.png` | PDF p3 | Fail Condition / Root cause / Solution | 整页渲染（失效说明页） | 标题「Fail Description」；一级条目 Fail Condition / Root cause / Solution；二级条目含 `VU Command 0x40C3 (Get Bad Block Detail Information) only transfer 4KB data to Host`、内部文档名（已脱敏）、`v0.2_W0321`、`This VU would modify as align 4KB`；页码 3；水印「原报告标注：客户机密（已脱敏）」 | 页面为纯文字条目，无流程图、无 VU 命令格式表、无数据表；水印斜跨页面中部 | 报告以此页给出失效条件、根因与解决方案（本案例全部结论均出自本页） | 是（已实际查看 PNG，2026-09-24） |

## 覆盖范围说明

- p1 封面与 p4 Thank You 无分析内容，未列为证据；p2 Summary 为配置与现象登记，已在 case.md 转录（E001、E002）。
- 本报告共 4 页，全部页面均已实际查看 PNG（见 `_meta.yaml` 的 `visual_pages_reviewed`）；本报告为纯文字型 PPT 导出报告，除厂商 logo 与页面底图外无检测图像。
- 本报告**不含** MP Tool log、VU 传输数据、寄存器 dump、波形或任何检测图像；本案例不对上述方法做任何结论。
- 本报告未出现「未发现异常」类排除性表述，也未对任何替代假设给出排除证据。
- 报告未提供任何测试统计数据（受测数、失效数、Bin 分布、良率），故无算术校验项，相关字段在 case.md 中登记为 `unknown`。
- E007 的日期不一致已实际查看封面 PNG 核对，按登记表要求保留原值并标【待确认】。
- 原报告页面水印含客户名，已按登记表脱敏为「原报告标注：客户机密（已脱敏）」，此处不复现原文；p3 引用的内部文件名同样已脱敏，仅保留 VU 编号 `0x40C3` 与版本 `v0.2_W0321` 作为检索锚点。