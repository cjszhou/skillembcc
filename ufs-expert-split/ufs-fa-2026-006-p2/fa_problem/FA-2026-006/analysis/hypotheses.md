# FA-2026-006 假设与排除项

状态取值：`未评估`、`弱支持`、`候选`、`已排除`、`已验证`。报告中「疑似」「可能」「怀疑」「分析认为」只落到 `候选` 或 `弱支持`。

| Hypothesis ID | 假设 | 支持证据 | 反证/排除证据 | 未完成验证 | 当前状态 |
|---|---|---|---|---|---|
| H01 | 封装过程（研磨、die 减薄、MC compound 应力）造成 OSC 频率偏移 | E018（封装后量测 23.7MHz 与 CP 阶段 24.45~24.97MHz 有明显落差）、E017（CP 阶段 efuse 数据符合 criteria）、E029（报告怀疑封装过程并给出 3 条封装建议） | 无直接反证；但 E011/E029 的 decap 后 OSC 仍异常（23.00MHz）与该假设的可逆应力解释存在张力，报告未解释 | 封装研磨参数（研磨轮压力/速度）实测；die 减薄厚度与 PKG stress 的相关性；MC compound modulus/CTE 搭配；应力-频偏仿真或对照实验；改封装参数后的复测 | 候选 |
| H02 | Wafer / CP 阶段的 OSC trim 异常是根因 | 无 | E012（OSC_TRIM(CP) 与 OSC_TRIM(EFUSE) 一致，fail 与 pass 的 OSC 无大差异）、E017（2 颗 fail sample 的 CP1/CP2 OSC 均符合 criteria）、E015（CP data is similar to pass sample） | Wafer Data Comparison 未完成（E013 仅有 on-going 说明） | 已排除（适用范围限 P41W88_03 上 4 颗样品的 CP 数据与 efuse OSC 数据） |
| H03 | 封装结构存在 X-ray / SAT 可见的异常（分层、空洞、焊线或 bump 偏移） | 无 | E006~E010、E020~E024：X-ray（flash 区、主控区、X 轴与 Y 轴剖视图）与 SAT（Focus on die、Through scan）对 Sample #1 均「No obvious abnormality was found」 | 检测样品范围仅为 Sample #1；未做更多样品的 X-ray/SAT 抽样 | 已排除（适用范围限 Sample #1 的 X-ray 与 SAT 检测） |
| H04 | 封装后 die 内部 M6 层 / OSC IP 存在物理损伤或 CD 尺寸异常 | 无 | E027：de-layer 后 M6 层 OM 未见明显异常；E028：M6 层 5 站点 SEM 量测 55.6~69.5nm，报告判定 M6 layer is normal | 报告未给出 M6 线宽的目标值/规格上下限，无法判定 55.6nm 与 69.5nm 的偏差是否在规格内；未对 OSC IP 本身做电性定位（仅给出坐标 727.21, 3015.0） | 已排除（适用范围限 1 粒样品的 M6 层 OM/SEM 观察） |
| H05 | Bandgap（BG）基准电压异常导致 OSC 偏慢 | 无 | E025：PKK995#18 在 CP2 的 BG_INT_ANA 121（p-value = 0.2426）与 BG_Vdet 3（p-value = 0.3921）Normal Quantile Plot 中，RMA 样品点落在正常分布范围内，报告判定 BG is normal | 报告未说明 RMA 样品与 fail sample 的对应关系（【待确认】）；仅覆盖 CP2 阶段 | 弱支持（反证方向明确，但样品对应关系未明） |
| H06 | 晶圆制程参数漂移（WAT 异常）导致 OSC 偏低 | 无 | E026：SM2754BB1U 全片 WAT（ISAT_N4、ISAT_P3）均在 FF/SS 界限内，报告判定 All wafer WAT are normal | 报告未给出 WAT 的抽样范围与样本数 | 已排除（适用范围限 X0909 p12 所列 6 个 wafer 的 ISAT_N4 / ISAT_P3 参数） |
| H07 | 量测/换算方法（1-bit UART 宽度换算）造成 OSC 读值偏低 | 无 | E003/E004/E018：换算过程与数值自洽（109.89us→23.70MHz、113.33us→22.98MHz、103.3us→25.21MHz、113.22us→23.00MHz），且 Pass 样品用同一方法得到 25.2MHz，落在规格范围内 | 未提供独立的 OSC 频率直接量测（如时钟输出/专用测试点）交叉验证 | 弱支持（同一方法下 fail 与 pass 结果分离，不支持方法误差为主要原因） |
| H08 | FT-Trim 流程（把 OSC TRIM offset 存入 efuse 或 NAND 并在 FW 实现）可解决 OSC 偏低 | E014：报告列出 FT-Trim 的 4 步流程与 Q1~Q3 | 无（方案未实施，无验证数据） | Q1（量测 1-bit UART 宽度还是收发 UART 数据）、Q2（offset 是否放 efuse）、Q3（是否在 MP flow 请求 FT-Trim）均未定案；E015 记 FT-Trim Flow is under discussion | 未评估 |
| H09 | OSC 频率偏移会随时间/温度进一步恶化或影响功能 | 无 | 无 | 报告未提供温度循环、老化或长期频偏数据；未评估对 UFS 接口时序与功能的影响 | 未评估 |

## 说明

- H01 为 X0909 报告的主张方向（p4、p15），报告以「懷疑可能封裝過程造成影響」表述，且证据为两阶段数据落差的对比（CP 符合 criteria、封装后偏移），未做封装参数实测或对照实验，因此只能落到 `候选`。
- H02、H03、H04、H06 的「已排除」均带明确适用范围（样品数量、检测方法、参数种类），不得外推为「整个 Lot 或全部封装批次正常」。
- X0718 报告未给出封装方向的结论，其 Summary 保留两项未完成事项（Wafer Data Comparison on-going、FT-Trim Flow under discussion），对应 H02 的未完成验证与 H08 的未评估状态。
- 两份报告的 Fail Sample 编号存在互换可能（见 `_meta.yaml` known_issues），样品级对应关系未确认，不影响上表的方向性结论。