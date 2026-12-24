# FA-2026-006 阶段结论

来源：
- `downloads/SM2754BB1_UnionMem_OSC slow issue_X0718.pdf`（18 页，记为 PDF-X0718）
- `downloads/SM2754BB1_UnionMem_OSC slow issue_X0909.pdf`（16 页，记为 PDF-X0909，较新）

本案例状态：`root-cause-candidate`；根因状态：`candidate`。两份报告均未闭环。

## 已确认事实

1. CP SPEC（两份报告一致）：CP1(HT=90C) 24.5MHz ±2%（24.01~24.99MHz）；CP2(LT=-30C) 25MHz +3%~-4%（24.00~25.75MHz）；温度 variation 2%；全范围 Min. 24.00MHz、Max. 25.75MHz（E001、E002、E016、X0718 p17）。
2. CP 阶段数据正常：X0909 依 efuse information 调阅 2 颗 fail sample 的 CP OSC —— Fail Sample#1 CP1 24.44987869 / CP2 24.8756218，Fail Sample#2 CP1 24.53987694 / CP2 24.96878815，均符合 CP1/CP2 criteria（E017）。
3. CP 数据与 pass 样品无大差异：X0718 p14 中 4 颗样品（wafer P41W88_03）的 OSC@CP1 为 24.42~24.54MHz、OSC@CP2 为 24.54~24.97MHz；fail 样品的 OSC_TRIM(CP) 与 OSC_TRIM(EFUSE) 一致（0x40/0x3F）（E012）。
4. 封装后 OSC 明显偏低：Pass Sample#1 = 25.2MHz；Fail Sample#1 与 Fail Sample#2 均为 23.7MHz（1-bit UART 宽度 109.89us）（E018）。X0718 p6 另记 Fail #2 为 22.98MHz（113.33us）（E004）。
5. 两阶段落差：fail 样品封装后 23.7MHz 相对 CP 阶段 24.45~24.97MHz 下降约 0.75~1.27MHz（约 −3.1% ~ −5.1%）（本次结构化计算，基于 E017/E018）。
6. 去封装后 OSC 仍异常：Fail Sample#1 decap 后 UART 1 bit time 113.22us → OSC 23.00MHz（E011、E029）。
7. 非破坏性分析：X-ray（flash 区、主控区、X 轴与 Y 轴剖视图）与 SAT（Focus on die、Through scan）对 Sample #1 均为「No obvious abnormality was found」（E005~E010、E019~E024）。
8. X0909 补充分析：PKK995#18 在 CP2 的 BG 数据正常（BG_INT_ANA 121 p = 0.2426、BG_Vdet 3 p = 0.3921）（E025）；全片 WAT（ISAT_N4 / ISAT_P3）正常（E026）；de-layer 后 M6 层 OM 未见明显异常（E027）；M6 层 SEM 5 站点量测 59.5/59.5/55.6/55.6/69.5nm，判定 M6 layer is normal（E028）。
9. X0718 未完成事项（原报告 Summary 原文）：Wafer Data Comparison is on-going；FT-Trim Flow is under discussion（E015）。X0718 p15 仅记录「Just got wafer data, analysis is on-going.」，无比较数据（E013）。

## 已排除项及其适用范围

| 排除项 | 依据 | 适用范围（不得外推） |
|---|---|---|
| Wafer / CP 阶段 OSC trim 异常 | OSC_TRIM(CP) 与 OSC_TRIM(EFUSE) 一致、fail 与 pass 的 CP OSC 无大差异、efuse CP 数据符合 criteria（E012、E017、E015） | 限 P41W88_03 上 4 颗样品（2 fail + 2 pass）的 CP 数据；Wafer Data Comparison 未完成 |
| X-ray / SAT 可见的封装结构异常（分层、空洞、bump/焊线偏移） | Sample #1 的 X-ray 与 SAT 均「No obvious abnormality was found」（E006~E010、E020~E024） | 限 Sample #1 这一粒样品的 X-ray 与 SAT 检测范围 |
| M6 层 / OSC IP 的物理损伤或 CD 异常 | 1 粒样品 de-layer 后 M6 层 OM 未见明显异常、SEM 5 站点量测 55.6~69.5nm 判定 normal（E027、E028） | 限 1 粒样品的 M6 层 OM/SEM 观察；报告未给出 M6 线宽规格，无法判定量测值偏差是否在规格内 |
| 晶圆制程参数漂移 | 全片 WAT（ISAT_N4、ISAT_P3）在 FF/SS 界限内（E026） | 限 X0909 p12 所列 6 个 wafer 的这两项参数 |
| 量测/换算方法造成 OSC 读值偏低（弱支持） | 换算过程自洽，同一方法下 Pass 样品得 25.2MHz 落在规格内（E003、E004、E018） | 未提供独立直接量测交叉验证，不能完全排除方法学因素 |

## 根因候选

| 候选 | 描述 | 证据 | 状态 |
|---|---|---|---|
| H01 | 封装过程（研磨、die 减薄、MC compound 应力）造成 OSC 频率偏移 | E018、E017、E029 | 候选（报告以「怀疑」表述；无封装参数实测、无应力仿真、无改参数后的对照实验） |

## 已验证根因

无（原报告未提供满足验证条件的证据）。

## 缺失证据

- 封装厂研磨参数实测（研磨轮压力值/速度，报告建议由机台电流值确认）。
- Die 减薄厚度与 PKG stress 的相关性数据（报告建议「越厚的 die 将承受越大的 PKG stress」，未给实测）。
- MC compound 的 modulus / CTE 实际搭配与应力分担评估。
- 封装应力仿真或应力-频偏相关性分析。
- 改封装参数后的复测数据（对照实验）。
- X0718 p15 Wafer Data Comparison 的实际比较数据（该页仅有 on-going 说明）。
- 两份报告 Fail Sample 编号的对应关系（数值吻合但编号相反，【待确认】）。
- 独立于 1-bit UART 宽度换算的 OSC 直接量测（交叉验证）。
- 去封装后 OSC 仍异常（23.00MHz）的解释（与可逆机械应力预期存在张力，【待确认】）。
- RMA 样品与 fail sample 的对应关系（X0909 p11/p12，【待确认】）。

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果 | 预期反证结果 | 负责人/状态 |
|---|---|---|---|---|
| H01（封装应力） | 调阅并实测封装研磨参数（研磨轮压力值/速度），与机台电流值对照 | 研磨参数与 OSC 偏移量存在相关性，异常批次的参数偏离 | 研磨参数无异常或与频偏无相关性，H01 被削弱 | 待分配 |
| H01（die 减薄与 MC compound） | 对不同 die 减薄厚度、不同 MC compound modulus/CTE 搭配的样品做封装后 OSC 量测 | 减薄厚度或 MC 参数变化可复现 OSC 偏移差异 | 各组合 OSC 分布一致，H01 被削弱 | 待分配 |
| H01（应力-频偏） | 封装应力仿真或应力加载实验，量测 OSC IP 周边应力与频率变化 | 应力水平与 OSC 频偏呈单调相关 | 应力变化不引起频偏，H01 被否证 | 待分配 |
| 去封装后仍异常的现象 | 对 decap 样品与未 decap 样品做同一条件 OSC 量测并比对，排查量测条件差异 | 找到可解释 decap 后仍偏移的机制（如不可逆损伤或量测条件） | 无法解释，需重新评估 H01 | 待分配 |
| Wafer 数据比较（X0718 未完成项） | 完成 X0718 p15 的 Wafer Data Comparison，比较 fail 与 pass 所在 wafer 的 OSC/制程数据 | 确认 wafer 阶段无差异，进一步支持封装方向 | 发现 wafer 阶段差异，H02 需重新评估 | 待分配 |
| FT-Trim 流程（H08） | 定案 Q1~Q3（量测方式、offset 存放位置 efuse 或 NAND、是否在 MP flow 请求 FT-Trim）并小批量验证 | FT-Trim 后封装后 OSC 回到规格内 | FT-Trim 无法补偿或引入副作用 | 待分配 |
| 样品编号对应关系 | 由报告作者确认两份报告的 Fail Sample 编号映射，并补齐样品序列号级追溯 | 建立唯一映射，可做样品级两阶段对比 | 无法建立映射，两阶段对比只能按区间进行 | 待分配 |

## 临时措施

- 报告未给出量产层面的临时措施（无筛选条件变更、无出货限制说明）。
- X0718 记录的方向为 FT-Trim Flow（把 OSC TRIM offset 存入 efuse 或 NAND 并在 FW 实现），但该流程仍 under discussion，未定案（E014、E015）。

## 永久纠正措施及验证

- X0909 p15 给出 3 条面向封装的建议：
  1. 确认封装研磨参数（研磨轮压力值/速度），可由机台电流值确认；
  2. Die 减薄 → 越厚的 die 将承受越大的 PKG stress；
  3. MC compound → modulus / CTE 的选择搭配可以相对分担 die 的压力。
- 报告未提供上述建议的实施记录、参数变更前后对照数据或验证结果；永久纠正措施**未闭环**。
- X0718 的 Wafer Data Comparison 与 FT-Trim Flow 两项均保持未完成状态（E013、E015），本案例不得升级为 `root-cause-verified` 或 `closed`。