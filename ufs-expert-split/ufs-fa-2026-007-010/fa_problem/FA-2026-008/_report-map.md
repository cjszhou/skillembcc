# FA-2026-008 报告地图

来源文件：`downloads/SM2754_BIC5_UnionMem_FactoryFlow_FT3GetBINLevelFail_W0414.pdf`（共 4 页）

原报告标注：客户机密（已脱敏）；报告封面标题中的客户简称统一以「模组厂A」指代。

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面：W0413 SM2754 Bic5 模组厂A FT3 Get BIN Level Fail Issue | 无分析内容 | 报告本身 | 仅周代号 W0413、标题与厂商 logo；带客户机密水印。注：封面为 W0413，源文件名为 W0414，两者不一致【待确认】 | 无分析内容（日期不一致记录于 _meta.yaml 的 known_issues 与 evidence-index.md E007） |
| 2 | Summary | 背景 | 失效样品（工厂流程） | Device SM2754BB；FW R54M-138597；Sample Bic5 4-Plane DDP 128GB；Platform SM3350 + MP Tool（Factory Flow）；Fail Symptom：MP tool feedback get BIN level fail | case.md、evidence-index.md（E001、E002） |
| 3 | Fail Description | 假设/纠正措施 | VU Command 0x40C3 / MP Tool | Fail Condition：bad block 过多时会在 get BIN level 流程 fail；Root cause：VU Command 0x40C3（Get Bad Block Detail Information）只向 Host 传输 4KB 数据，样品 bad block 过多时会让 MP Tool 检查 BIN level fail；引用内部文档「SM2754 VU Command 规格文件（内部文档，名称已脱敏）」v0.2_W0321 说明 0x40C3 格式；Solution：该 VU 改为按 4KB 对齐，Host 决定传输长度时只需按 4KB 对齐 | evidence/images/page-003-rootcause.png、evidence-index.md（E003~E006、E008）、analysis/hypotheses.md、conclusion.md |
| 4 | Thank You | 无分析内容 | — | 版权与商标声明 | 无分析内容 |