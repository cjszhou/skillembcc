# FA-2026-011 阶段结论

来源：`downloads/UFS Test Bin8 fail analysis report---A23K179.pdf`（12 页）+ `downloads/UFS Test Bin8 fail analysis report---for SMI.pdf`（1 页，仅封面）

## 已确认事实

1. Lot T23K313（Assy lot A23K179）UFS 128G（PN 1123-80007）FT1 测试 in 448、out 442、yield 98.66%，其中 bin8 = 6ea；FT2 in 442、out 442、yield 100%，bin8 = 0（PDF p2，E001）。
2. 6 粒 BIN8 失效品在 strip map 上的位置/编号为 I11、I54、I64、I82、M8、E68，分布在不同片上，control die 没有连贯性（PDF p3，E002/E003）。
3. 6 粒失效品的 SIM 分析结果分为两类：sram fail（M8）与 rom fail（E68）（PDF p3，E003）。
4. 对 1#~6# 六粒样品做 X-ray，未发现 wire 与 bump 位置偏移异常（PDF p4~p6，E004~E006）。
5. 对该 lot 中所有 BIN8 不良品做 T-SAM 与 C-SAM，未发现缺胶与分层异常（PDF p7，E007）。
6. Decap 后 I11 未发现线坏品与 die crack 异常；I82 未发现线坏品，但发现 flash die 有疑似外物导致的 die crack 异常，图中红色尺寸标注为 3.4um / -1.8um / 0um 并标注「疑似外物」（PDF p8，E008/E009）。
7. 对 I82 做 3D X-ray，未发现爬锡与 bump short 异常（PDF p9，E010）。
8. I11、I82 的 control die 在 A/B/C/D 四个位置均为 No chipping（PDF p10，E011）。
9. 报告结论：在失效坏品上未发现封装的异常，需要与测试部门一起作进一步分析失效（PDF p11，E012）。

## 已排除项及其适用范围

| 排除项 | 依据 | 适用范围（不得外推） |
|---|---|---|
| 封装 wire / 线坏品与 bump 位置偏移 | E004~E006、E008、E009 | 仅限 1#~6# 六粒抽样样品与 X-ray 可分辨范围；未覆盖 Lot 全部产品 |
| 缺胶与分层（C-SAM / T-SAM） | E007 | 仅限该 lot 全部 BIN8 不良品在 C-SAM/T-SAM 可分辨范围内 |
| 爬锡 / bump short | E010 | 仅限 I82 单粒样品 |
| control die 侧面 chipping | E011 | 仅限 I11、I82 两粒样品与每粒 A/B/C/D 四个观察位置；其余 4 粒失效品未观察 |

## 根因候选

- **H04（本报告内）**：I82 的 flash die crack 疑似由 DA 阶段 flash die 底部外物引起 —— 完成 WB 后做 MOLD 时造成暗裂，decap 腐蚀胶体后出现 die crack（PDF p8，E009）。
  - 依据强度：单粒样品的图像观察 + 红色尺寸标注 + 「疑似外物」标注；无外物成分分析、无对照样品、无复现实验。
  - 覆盖性：报告未建立该 flash die crack 与 BIN8 判定（含 sram fail / rom fail 两类）之间的因果关系，无法解释 6 粒失效品。
  - 状态：候选。
- **H05（跨案例）**：主控（control die）侧 chipping 导致 BIN8 SRAM fail —— 来自跨案例 FA-2026-017（`主控SM2754BB正崩问题初步分析.pdf`）对同一 Lot T23K313 的 IR 分析结论，属【分析推断】。
  - 本报告未做该分析；且本报告 PDF p10 明确记载 I11、I82 未发现 control die 侧面 chipping，构成反证。
  - 状态：候选（不构成本报告的直接观察，不得作为本案已验证结论）。

## 已验证根因

无（原报告未提供满足验证条件的证据）。

## 缺失证据

- 主控型号、FW 版本、UFS 协议版本、测试平台（host）与测试程序版本。
- BIN8 的测试项定义与电性失效数据（SIM 分析 sram fail / rom fail 的原始记录）。
- I82 flash die 外物成分分析、I82 与正常样品的对照实验、复现实验。
- 其余 4 粒 BIN8 失效品（I54、I64、M8、E68）的破坏性分析结果。
- 跨案例 FA-2026-017 中「die 侧面 Sidewall Chipping」与本案 BIN8 SRAM fail 的样品对应关系（是否同一批、同一失效单元）。
- 与测试部门联合分析的结果（报告结论要求继续分析）。

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果 | 预期反证结果 | 负责人/状态 |
|---|---|---|---|---|
| I82 及其余 BIN8 失效品 | 外物成分分析（EDS/OM）+ 正常样品对照 | 检出与 I82 同类底部外物，且正常样品无 → 支持 H04 | 未检出外物，或正常样品同样存在 → 否定 H04 | 待分配 |
| I54、I64、M8、E68 等失效品 | Decap + OM/SEM 观察 control die 侧面与 flash die | 检出侧面 chipping 或同类 die crack → 支持 H05 / H04 | 全部 No chipping 且无 die crack → 继续排除封装因素，转测试/NAND 方向 | 待分配 |
| 全部 6 粒失效品 | 与测试部门联合的测试项复现（BIN8 判据、SRAM/ROM 失效项定位） | 复现 BIN8 并定位失效机理 → 指向 H06 之外的方向 | 无法复现且测试项无异常 → 指向测试程序或判据问题 | 待分配 |
| 本 lot 与 FA-2026-017 涉及样品 | 样品对应关系核对（lot、wafer/die 坐标、失效单元编号） | 确认 chipping 与 BIN8 SRAM fail 的对应关系 → 支持 H05 | 样品不可对应 → 跨案例结论不适用于本案 | 待分配 |

## 临时措施

报告未提出临时措施或筛选方案（原文未给出）。

## 永久纠正措施及验证

报告未提出永久纠正措施。原报告结论为「在失效坏品上未发现封装的异常，需要与测试部门一起作进一步分析失效」（PDF p11），问题未闭环；`case_status` 保持 `analyzing`，`root_cause_status` 为 `not-verified`。