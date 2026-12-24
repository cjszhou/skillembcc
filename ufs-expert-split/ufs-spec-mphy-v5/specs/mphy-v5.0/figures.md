# M-PHY — 图表结构化描述（分片 1/1：ufs-spec-mphy-v5）

> 拆分说明：本文件仅包含本分片所含图片对应的图表描述（72/72 张）；其他图表位于同规范的其他分片 Skill。

本文件把 PDF 中的图（矢量图/位图）转成可检索的结构化文本。图片本身对文本检索不可见，
状态机、时序图、流程图里的知识只有落到这里才进入语料。

**生成方式**：每条描述由「图题 + 图框内的印刷文字（PDF 文本层按阅读顺序提取）+ 所属章节」
程序化合成。图内文字是逐字转录、无损的；但**箭头方向、分支条件、时序先后无法从文本层
取得**，因此每条都标注 `未校对`，其转换/流向语义在 `ufs-support-expert` 中只会作为
【推断】/【待确认】输出，除非正文有对应的状态转换表或时序表印证（有表以表为准）。


## Figure 1 — M-PHY Lane Example

- 图号: Figure 1
- 类型: 结构图
- 所属章节: 4.1-4.2
- 图片: images/fig-1.png
- PDF 页: 29
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | LINK |
| 2 | SUB-LINK |
| 3 | M-PORT |
| 4 | LANE |
| 5 | PINs |
| 6 | LINE |
| 7 | TXDP |
| 8 | RXDP |
| 9 | M-TX |
| 10 | M-RX |
| 11 | M-TX PIF |
| 12 | M-RX PIF |
| 13 | TXDN |
| 14 | RXDN |
| 15 | PINs |
| 16 | LANE MANAGEMENT |
| 17 | PINs |
| 18 | LINE |
| 19 | TXDP |
| 20 | RXDP |
| 21 | M-TX |
| 22 | M-RX |
| 23 | M-TX PIF |
| 24 | M-RX PIF |
| 25 | TXDN |
| 26 | RXDN |
| 27 | PINs |
| 28 | PINs |
| 29 | LINE |
| 30 | RXDP |
| 31 | TXDP |
| 32 | M-RX |
| 33 | M-TX |
| 34 | M-RX PIF |
| 35 | M-TX PIF |
| 36 | RXDN |
| 37 | TXDN |
| 38 | PINs |
| 39 | LANE |
| 40 | M-PORT |
| 41 | SUB-LINK |
| 42 | LINK |



## Figure 2 — Example I/O Termination

- 图号: Figure 2
- 类型: 结构图
- 所属章节: 4.2.1-4.2.2
- 图片: images/fig-2.png
- PDF 页: 31
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RSE_TX |
| 2 | Amplifier |
| 3 | Line |
| 4 | VLD |
| 5 | RSE_TX |
| 6 | Detector |
| 7 | RDIFF_RX/2 |
| 8 | RHOLD |



## Figure 3 — PWM Bit Waveforms and Bit Stream Example

- 图号: Figure 3
- 类型: 波形图
- 所属章节: 4.3.1-4.3.2
- 图片: images/fig-3.png
- PDF 页: 32
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TPWM_MINOR |
| 2 | TPWM_MAJOR |
| 3 | (DIF-N) |
| 4 | (DIF-P) |
| 5 | PWM-b1 |
| 6 | TDIF-P > TDIF-N |
| 7 | PWM-b0 |
| 8 | TDIF-P < TDIF-N |
| 9 | TPWM_MAJOR |
| 10 | TPWM_MINOR |
| 11 | (DIF-N) |
| 12 | (DIF-P) |



## Figure 4 — Functional Options for MODULEs in Type I and Type II M PORTs

- 图号: Figure 4
- 类型: 结构图
- 所属章节: 4.4-4.5
- 图片: images/fig-4.png
- PDF 页: 34
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | HS-5a/b (RT) |
| 2 | HS-4a/b (RT) |
| 3 | HS-3a/b (RT) |
| 4 | NT |
| 5 | HS-3a/b (RT) |
| 6 | HS-2a/b (RT) |
| 7 | NT |
| 8 | HS-2a/b (RT) |
| 9 | HS-1a/b (RT) |
| 10 | NT |
| 11 | HS-1a/b (RT) |
| 12 | RT |
| 13 | SYS (NT) |
| 14 | Type-I |
| 15 | Type-II |
| 16 | Baseline |
| 17 | Baseline |
| 18 | MODULE |
| 19 | MODULE |
| 20 | (NT) |
| 21 | (NT) |
| 22 | PWM-1 (NT) |
| 23 | RT |
| 24 | NT = Not Terminated |
| 25 | RT = Resistively Terminated |



## Figure 5 — Running Disparity (RD) State Diagram

- 图号: Figure 5
- 类型: 状态机
- 所属章节: 4.5.3-4.5.4
- 图片: images/fig-5.png
- PDF 页: 39
- 人工校对: 已校对（Trae 依正文 §4.5.3 交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `RD = ?`, `RD = +1`, `RD = -1`

转换关系（已依正文校正，2026-09-24）: 见下表。本图无对应转换表，依据 §4.5.3 的 RD 编码规则校正。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | RD = ? | RD = +1 | D = +2 | 图 5；§4.5.3.1（起始 RD 可为 +1 或 -1） |
| 2 | RD = ? | RD = -1 | D = -2 | 图 5；§4.5.3.1 |
| 3 | RD = ? | RD = ? | D = 0 | 图 5 |
| 4 | RD = +1 | RD = -1 | D = -2（选用与 RD 极性相反的子块表示） | 图 5；§4.5.3.1 |
| 5 | RD = -1 | RD = +1 | D = +2（同上） | 图 5；§4.5.3.1 |
| 6 | RD = +1 | RD = +1 | D = 0 | 图 5 |
| 7 | RD = -1 | RD = -1 | D = 0 | 图 5 |
| 8 | RD = +1 | RD = +1 | D >= +2（error）：子块极性与 RD 相同，\|RD\| 将 >1，立即钳位回 +1 | 图 5；§4.5.3.2 |
| 9 | RD = -1 | RD = -1 | D <= -2（error）：同上，立即钳位回 -1 | 图 5；§4.5.3.2 |

备注:
- D 为子块 disparity（Sub-Symbol Disparity），合法取值仅 0、-2、+2（§4.5.3.1）；因此 #8/#9 的 error 分支即「子块极性与当前 RD 相同」。
- 图 5 另标有 `D > +2 (error)` 与 `D < -2 (error)` 两条越界子块标注，正文未定义 D 超出 {0,±2} 的行为，此两条标【待确认】。
- 在无传输错误时 RD 始终落在 -3..+3，且在 6b/4b 子块边界处恒为 +1 或 -1（§4.5.3.1）。
- M-RX 在每个子块边界观测到 \|RD\|>1 时按符号向协议层报告；HEAD-OF-BURST 期间不报告，收到 MARKER0 后重新开始 RD 跟踪（§4.5.3.2）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | D >= +2 (error) |
| 2 | D = 0 |
| 3 | D > +2 (error) |
| 4 | D = +2 |
| 5 | RD = ? |
| 6 | RD = +1 |
| 7 | D = +2 |
| 8 | D = -2 |
| 9 | D < -2 (error) |
| 10 | D = -2 |
| 11 | RD = -1 |
| 12 | RD = Running Disparity |
| 13 | D = 0 |
| 14 | D = Sub-Symbol Disparity |
| 15 | D <= -2 (error) |



## Figure 6 — State Diagram for Type I M-TX

- 图号: Figure 6
- 类型: 状态机
- 所属章节: 4.6.1-4.6.3
- 图片: images/fig-6.png
- PDF 页: 42
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `STALL`, `SLEEP`, `HIBERN8`, `RESET`, `DISABLED`, `UNPOWERED`, `POWERED`, `ACTIVATED`

转换关系（已依正文校正，2026-09-24）: 见下表。有正文转换表者以表为准（Table 9 为 BURST 收尾转换）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | STALL | HS-BURST | LINE 转 DIF-P，持续 T_HS-PREPARE | §4.7.1.1、§4.7.2.1 |
| 2 | HS-BURST | STALL | DIF-N for 20 UI_HS | Table 9（HS / M-TX） |
| 3 | SLEEP | PWM-BURST | LINE 转 DIF-P，持续 T_PWM_PREPARE | §4.7.1.2、§4.7.2.1 |
| 4 | PWM-BURST | SLEEP | (9 + 10*N) PWM-b0 + PWM-b1 | Table 9（PWM / M-TX） |
| 5 | HIBERN8 | SLEEP | 退出 HIBERN8：M-TX 驱动 DIF-N 持续 T_ACTIVATE，回到配置模式（LS-MODE）的 SAVE 态 | §4.7.1.3 |
| 6 | HIBERN8 | STALL | 同 #5，配置模式为 HS-MODE | §4.7.1.3 |
| 7 | STALL / SLEEP | HIBERN8 | RCT + 配置控制；进入前 LINE 为 DIF-N，进入后 M-TX 高阻、M-RX 保持 DIF-Z | §4.7.1.3、§4.7.4.2 |
| 8 | LINE-RESET | STALL | LINE 由 DIF-P 转 DIF-N（DIF-P 持续 T_LINE-RESET-HS） | §4.7.4.1 |
| 9 | LINE-RESET | SLEEP | LINE 由 DIF-P 转 DIF-N（DIF-P 持续 T_LINE-RESET-LS） | §4.7.4.1 |
| 10 | DISABLED | HIBERN8 | RESET 撤销（Power-on Reset 之后） | §4.7.1.5.1 |
| 11 | UNPOWERED | DISABLED | 上电（Power Supply On）并断言 RESET | §4.7.1.5 |
| 12 | DISABLED | UNPOWERED | 断电（Power Supply Off） | §4.7.1.4、§4.7.1.5 |
| 13 | LINE-RESET | DISABLED | RESET 断言（图内 RESET 路径） | §4.7.1.4 |

备注:
- 图内 LINE 条件标注（DIF-N / DIF-P / DIF-Z、T_HS-PREPARE、T_PWM_PREPARE、T_ACTIVATE、T_LINE-RESET-HS/LS、(9+10*N) PWM-b0 + PWM-b1）与上表逐条对应，箭头方向已视读确认。
- RCT（Re-Configuration Trigger）在图中为虚线箭头，是 SLEEP/STALL 期间更新 INLINE 配置的同步事件（§4.7.4.2），不单独构成状态。
- POWERED / ACTIVATED 为全局状态别名，不是独立状态（§4.6.3）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | HS-MODE |
| 2 | DIF-N |
| 3 | DIF-P for |
| 4 | THS-PREPARE |
| 5 | STALL |
| 6 | HS-BURST |
| 7 | RCT |
| 8 | DIF-N for 20 UIHS |
| 9 | RCT |
| 10 | DIF-N |
| 11 | DIF-N for |
| 12 | DIF-P for |
| 13 | TACTIVATE |
| 14 | TPWM_PREPARE |
| 15 | SLEEP |
| 16 | PWM-BURST |
| 17 | (9 +10*N) PWM-b0 + PWM-b1 |
| 18 | RCT |
| 19 | LS-MODE |
| 20 | DIF-P |
| 21 | = State |
| 22 | DIF-P |
| 23 | Update of INLINE configuration |
| 24 | to DIF-N |
| 25 | = State with sub-FSM |
| 26 | to DIF-N |
| 27 | HIBERN8 |
| 28 | settings during SLEEP or STALL |
| 29 | Transition |
| 30 | Transition |
| 31 | = Global State |
| 32 | after Re-Configuration Trigger (RCT) |
| 33 | after |
| 34 | after |
| 35 | = Power Saving (SAVE) State |
| 36 | TLINE-RESET-HS |
| 37 | DIF-Z |
| 38 | TLINE-RESET-LS |
| 39 | = HS-MODE State |
| 40 | = LS-MODE State (PWM) |
| 41 | RESET |
| 42 | A |
| 43 | = Special State |
| 44 | Completion |
| 45 | = NRZ-LINE Condition |
| 46 | LINE-RESET |
| 47 | DISABLED |
| 48 | = PWM-LINE Condition |
| 49 | = CONFIG Condition |
| 50 | DIF-P |
| 51 | RESET |
| 52 | SAP |
| 53 | Power |
| 54 | = Extra CONFIG Option |
| 55 | Remote RESET |
| 56 | Supply |
| 57 | Power |
| 58 | Command |
| 59 | On |
| 60 | Supply |
| 61 | Off |
| 62 | UNPOWERED |
| 63 | POWERED |
| 64 | ACTIVATED |



## Figure 7 — State Diagram for Type I M-RX

- 图号: Figure 7
- 类型: 状态机
- 所属章节: 4.6.1-4.6.3
- 图片: images/fig-7.png
- PDF 页: 43
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `STALL`, `SLEEP`, `HIBERN8`, `RESET`, `DISABLED`, `UNPOWERED`, `POWERED`, `ACTIVATED`

转换关系（已依正文校正，2026-09-24）: 见下表。有正文转换表者以表为准（Table 9 为 BURST 收尾转换）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | STALL | HS-BURST | LINE 由 DIF-N 转 DIF-P（M-RX 侧检测） | §4.7.1.1、§4.7.2.1 |
| 2 | HS-BURST | STALL | DIF-N for 9 to 20 UI_HS | Table 9（HS / M-RX） |
| 3 | SLEEP | PWM-BURST | LINE 由 DIF-N 转 DIF-P（M-RX 侧检测） | §4.7.1.2、§4.7.2.1 |
| 4 | PWM-BURST | SLEEP | (≥ 9 PWM-b0) + PWM-b1 | Table 9（PWM / M-RX） |
| 5 | HIBERN8 | SLEEP | 退出 HIBERN8：M-RX 检测 LINE 由 DIF-Z 转 DIF-N（离开 squelch） | §4.7.1.3 |
| 6 | HIBERN8 | STALL | 同 #5，配置模式为 HS-MODE | §4.7.1.3 |
| 7 | STALL / SLEEP | HIBERN8 | RCT + 配置控制；进入后 M-RX 保持 LINE 于 DIF-Z | §4.7.1.3、§4.7.4.2 |
| 8 | LINE-RESET | STALL | M-RX 检测 DIF-P 持续 T_LINE-RESET-DETECT-HS 后，LINE 转 DIF-N | §4.7.4.1 |
| 9 | LINE-RESET | SLEEP | M-RX 检测 DIF-P 持续 T_LINE-RESET-DETECT-LS 后，LINE 转 DIF-N | §4.7.4.1 |
| 10 | DISABLED | HIBERN8 | RESET 撤销（Power-on Reset 之后） | §4.7.1.5.1 |
| 11 | UNPOWERED | DISABLED | 上电（Power Supply On）并断言 RESET | §4.7.1.5 |
| 12 | DISABLED | UNPOWERED | 断电（Power Supply Off） | §4.7.1.4、§4.7.1.5 |
| 13 | LINE-RESET | DISABLED | RESET 断言（图内 RESET 路径） | §4.7.1.4 |

备注:
- 与 Figure 6 的差别在 M-RX 视角：BURST 入口不区分 PREPARE 时长，只标注 LINE 由 DIF-N 转 DIF-P；BURST 收尾的 DIF-N 长度区间与 M-TX 不同（Table 9 分列 M-TX / M-RX）。
- HIBERN8 退出条件为 M-RX 检测 DIF-Z→DIF-N；LINE-RESET 由 M-RX 以 T_LINE-RESET-DETECT 检测 DIF-P（§4.7.1.3、§4.7.4.1）。
- RCT（Re-Configuration Trigger）为虚线箭头，是 SLEEP/STALL 期间更新 INLINE 配置的同步事件（§4.7.4.2），不单独构成状态。
- POWERED / ACTIVATED 为全局状态别名，不是独立状态（§4.6.3）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | HS-MODE |
| 2 | DIF-N |
| 3 | DIF-N to DIF-P |
| 4 | Transition |
| 5 | STALL |
| 6 | HS-BURST |
| 7 | RCT |
| 8 | DIF-N for 9 to 20 UIHS |
| 9 | RCT |
| 10 | DIF-Z |
| 11 | DIF-N |
| 12 | to DIF-N |
| 13 | DIF-N to DIF-P |
| 14 | Transition |
| 15 | Transition |
| 16 | SLEEP |
| 17 | PWM-BURST |
| 18 | (> 9 PWM-b0) + PWM-b1 |
| 19 | RCT |
| 20 | LS-MODE |
| 21 | = State |
| 22 | Update of INLINE configuration |
| 23 | = State with sub-FSM |
| 24 | HIBERN8 |
| 25 | settings during SLEEP or STALL |
| 26 | = Global State |
| 27 | DIF-P to DIF-N |
| 28 | after Re-Configuration Trigger (RCT) |
| 29 | Transition |
| 30 | = Power Saving (SAVE) State |
| 31 | DIF-Z |
| 32 | = HS-MODE State |
| 33 | = LS-MODE State (PWM) |
| 34 | RESET |
| 35 | A |
| 36 | = Special State |
| 37 | Completion |
| 38 | = NRZ-LINE Condition |
| 39 | LINE-RESET |
| 40 | DISABLED |
| 41 | = PWM-LINE Condition |
| 42 | = CONFIG Condition |
| 43 | DIF-P |
| 44 | RESET |
| 45 | Power |
| 46 | = Extra CONFIG Option |
| 47 | Supply |
| 48 | Power |
| 49 | On |
| 50 | DIF-P for TLINE-RESET-DETECT |
| 51 | Supply |
| 52 | Off |
| 53 | UNPOWERED |
| 54 | POWERED |
| 55 | ACTIVATED |



## Figure 8 — State Diagram for Type II M-TX

- 图号: Figure 8
- 类型: 状态机
- 所属章节: 4.6.1-4.6.3
- 图片: images/fig-8.png
- PDF 页: 44
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `STALL`, `SLEEP`, `HIBERN8`, `DISABLED`, `UNPOWERED`, `POWERED`, `ACTIVATED`

转换关系（已依正文校正，2026-09-24）: 见下表。有正文转换表者以表为准（Table 9 为 BURST 收尾转换）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | STALL | HS-BURST | LINE 转 DIF-P，持续 T_HS-PREPARE | §4.7.1.1、§4.7.2.1 |
| 2 | HS-BURST | STALL | DIF-N for 20 UI_HS | Table 9（HS / M-TX） |
| 3 | SLEEP | SYS-BURST | LINE 转 DIF-P，持续 T_SYS-PREPARE | §4.7.1.2、§4.7.2.1 |
| 4 | SYS-BURST | SLEEP | DIF-N for ≥ 10 UI_SYS | Table 9（SYS / M-TX） |
| 5 | HIBERN8 | SLEEP | 退出 HIBERN8：M-TX 驱动 DIF-N 持续 T_ACTIVATE，或经 AUX 辅助信号 | §4.7.1.3 |
| 6 | HIBERN8 | STALL | 同 #5，配置模式为 HS-MODE | §4.7.1.3 |
| 7 | STALL / SLEEP | HIBERN8 | RCT + 配置控制；进入前 LINE 为 DIF-N，进入后 M-TX 高阻 | §4.7.1.3、§4.7.4.2 |
| 8 | LINE-RESET | STALL | LINE 由 DIF-P 转 DIF-N（DIF-P 持续 T_LINE-RESET-HS） | §4.7.4.1 |
| 9 | LINE-RESET | SLEEP | LINE 由 DIF-P 转 DIF-N（DIF-P 持续 T_LINE-RESET-LS） | §4.7.4.1 |
| 10 | DISABLED | HIBERN8 | 本地 RESET 撤销（Local RESET De-assertion） | §4.7.1.4、§4.7.1.5.1 |
| 11 | 任意状态 | DISABLED | 本地 RESET 断言（Local RESET Assertion，POR 或经协议接口） | §4.7.1.4 |
| 12 | UNPOWERED | DISABLED | 上电（Power Supply On）并断言 RESET | §4.7.1.5 |
| 13 | DISABLED | UNPOWERED | 断电（Power Supply Off） | §4.7.1.4、§4.7.1.5 |

备注:
- Type-II 与 Type-I（Figure 6）的差别：LS-MODE 的 BURST 态为 SYS-BURST（SYS 信令）而非 PWM-BURST；HIBERN8 退出除嵌入式 DIF-N 外还可经 AUX 辅助控制信号；DISABLED 的进入/退出由本地 RESET 断言/撤销控制（§4.7.1.4、§4.7.1.3）。
- 图例中「= LINE Condition」「= CONFIG / PIF Condition」区分 LINE 事件与配置/协议接口事件（§4.6.3）。
- RCT（Re-Configuration Trigger）为虚线箭头，是 SLEEP/STALL 期间更新 INLINE 配置的同步事件（§4.7.4.2），不单独构成状态。
- POWERED / ACTIVATED 为全局状态别名，不是独立状态（§4.6.3）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | HS-MODE |
| 2 | DIF-N |
| 3 | DIF-P for |
| 4 | RCT |
| 5 | THS_PREPARE |
| 6 | STALL |
| 7 | HS-BURST |
| 8 | DIF-N for 20 UIHS |
| 9 | DIF-N for TACTIVATE |
| 10 | RCT |
| 11 | (or) AUX |
| 12 | LS-MODE |
| 13 | DIF-N |
| 14 | DIF-P for |
| 15 | TSYS_PREPARE |
| 16 | SLEEP |
| 17 | SYS-BURST |
| 18 | RCT |
| 19 | DIF-N for > 10 UISYS |
| 20 | DIF-P to DIF-N |
| 21 | Transition |
| 22 | = State |
| 23 | after |
| 24 | Update of INLINE configuration |
| 25 | = State with sub-FSM |
| 26 | HIBERN8 |
| 27 | settings during SLEEP or STALL |
| 28 | TLINE-RESET-HS |
| 29 | DIF-P to DIF-N |
| 30 | = Global State |
| 31 | after Re-Configuration Trigger (RCT) |
| 32 | Transition |
| 33 | = Power Saving (SAVE) State |
| 34 | after |
| 35 | = HS-MODE State |
| 36 | TLINE-RESET-LS |
| 37 | = LS-MODE State (SYS) |
| 38 | Local RESET |
| 39 | A |
| 40 | = Special State |
| 41 | De-assertion |
| 42 | = LINE Condition |
| 43 | LINE-RESET |
| 44 | DISABLED |
| 45 | = CONFIG / PIF Condition |
| 46 | DIF-P |
| 47 | Local RESET Assertion |
| 48 | SAP |
| 49 | Power |
| 50 | Remote RESET |
| 51 | Supply |
| 52 | Power |
| 53 | Command |
| 54 | On |
| 55 | Supply |
| 56 | Off |
| 57 | UNPOWERED |
| 58 | POWERED |
| 59 | ACTIVATED |



## Figure 9 — State Diagram for Type II M-RX

- 图号: Figure 9
- 类型: 状态机
- 所属章节: 4.6.1-4.6.3
- 图片: images/fig-9.png
- PDF 页: 45
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `STALL`, `SLEEP`, `HIBERN8`, `DISABLED`, `UNPOWERED`, `POWERED`, `ACTIVATED`

转换关系（已依正文校正，2026-09-24）: 见下表。有正文转换表者以表为准（Table 9 为 BURST 收尾转换）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | STALL | HS-BURST | LINE 由 DIF-N 转 DIF-P（M-RX 侧检测） | §4.7.1.1、§4.7.2.1 |
| 2 | HS-BURST | STALL | DIF-N for 9 to 20 UI_HS | Table 9（HS / M-RX） |
| 3 | SLEEP | SYS-BURST | LINE 由 DIF-N 转 DIF-P（M-RX 侧检测） | §4.7.1.2、§4.7.2.1 |
| 4 | SYS-BURST | SLEEP | DIF-N for 10 UI_SYS | Table 9（SYS / M-RX） |
| 5 | HIBERN8 | SLEEP | 退出 HIBERN8：M-RX 检测 LINE 由 DIF-Z 转 DIF-N，或经 AUX 辅助信号 | §4.7.1.3 |
| 6 | HIBERN8 | STALL | 同 #5，配置模式为 HS-MODE | §4.7.1.3 |
| 7 | STALL / SLEEP | HIBERN8 | RCT + 配置控制；进入后 M-RX 保持 LINE 于 DIF-Z | §4.7.1.3、§4.7.4.2 |
| 8 | LINE-RESET | STALL | M-RX 检测 DIF-P 持续 T_LINE-RESET-DETECT-HS 后，LINE 转 DIF-N | §4.7.4.1 |
| 9 | LINE-RESET | SLEEP | M-RX 检测 DIF-P 持续 T_LINE-RESET-DETECT-LS 后，LINE 转 DIF-N | §4.7.4.1 |
| 10 | DISABLED | HIBERN8 | 本地 RESET 撤销（Local RESET De-assertion） | §4.7.1.4、§4.7.1.5.1 |
| 11 | 任意状态 | DISABLED | 本地 RESET 断言（Local RESET Assertion，POR 或经协议接口） | §4.7.1.4 |
| 12 | UNPOWERED | DISABLED | 上电（Power Supply On）并断言 RESET | §4.7.1.5 |
| 13 | DISABLED | UNPOWERED | 断电（Power Supply Off） | §4.7.1.4、§4.7.1.5 |

备注:
- Type-II M-RX 的 BURST 收尾与 M-TX 不同：SYS-BURST 出口为 DIF-N for 10 UI_SYS（Table 9 分列 M-TX / M-RX）。
- HIBERN8 退出为 M-RX 检测 DIF-Z→DIF-N（离开 squelch），Type-II 亦可经 AUX 辅助控制（§4.7.1.3）。
- 图例中「= LINE Condition」「= CONFIG / PIF Condition」区分 LINE 事件与配置/协议接口事件（§4.6.3）。
- RCT（Re-Configuration Trigger）为虚线箭头，是 SLEEP/STALL 期间更新 INLINE 配置的同步事件（§4.7.4.2），不单独构成状态。
- POWERED / ACTIVATED 为全局状态别名，不是独立状态（§4.6.3）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | HS-MODE |
| 2 | DIF-N |
| 3 | DIF-N to DIF-P |
| 4 | RCT |
| 5 | Transition |
| 6 | STALL |
| 7 | HS-BURST |
| 8 | DIF-N for 9 to 20 UIHS |
| 9 | RCT |
| 10 | DIF-Z to DIF-N |
| 11 | Transition (or) AUX |
| 12 | LS-MODE |
| 13 | DIF-N |
| 14 | DIF-N to DIF-P |
| 15 | Transition |
| 16 | SLEEP |
| 17 | SYS-BURST |
| 18 | RCT |
| 19 | DIF-N for 10 UISYS |
| 20 | = State |
| 21 | Update of INLINE configuration |
| 22 | = State with sub-FSM |
| 23 | HIBERN8 |
| 24 | settings during SLEEP or STALL |
| 25 | = Global State |
| 26 | DIF-P to DIF-N |
| 27 | after Re-Configuration Trigger (RCT) |
| 28 | Transition |
| 29 | = Power Saving (SAVE) State |
| 30 | = HS-MODE State |
| 31 | = LS-MODE State (SYS) |
| 32 | Local RESET |
| 33 | A |
| 34 | = Special State |
| 35 | De-assertion |
| 36 | = LINE Condition |
| 37 | LINE-RESET |
| 38 | DISABLED |
| 39 | = CONFIG / PIF Condition |
| 40 | DIF-P |
| 41 | Local RESET Assertion |
| 42 | Power |
| 43 | Supply |
| 44 | Power |
| 45 | DIF-P for TLINE-RESET-DETECT |
| 46 | On |
| 47 | Supply |
| 48 | Off |
| 49 | UNPOWERED |
| 50 | POWERED |
| 51 | ACTIVATED |



## Figure 10 — Entry and Exit of HIBERN8

- 图号: Figure 10
- 类型: 时序图
- 所属章节: 4.7.1
- 图片: images/fig-10.png
- PDF 页: 48
- 人工校对: 已校对（Trae 依正文 §4.7.1.3 交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `BURST`, `SLEEP`, `DISABLED`, `HIBERN8`, `STALL`

转换关系（已依正文校正，2026-09-24）: 本图为时序图（类型字段已由「状态机」更正为「时序图」），其阶段关系如下。无对应转换表，依据 §4.7.1.3 与 Table 5 校正。

| # | 阶段 | LINE | FSM State | 时长 / 条件 | 依据 |
|---|---|---|---|---|---|
| 1 | HIBERN8 进入前 | DIF-N | DISABLED / SLEEP / STALL | 进入 HIBERN8 只能来自 STALL、SLEEP、DISABLED | §4.7.1.3 |
| 2 | HIBERN8 中 | DIF-Z | HIBERN8 | 至少 T_HIBERN8 = max(本地 TX_Hibern8Time_Capability, 远端 RX_Hibern8Time_Capability) | §4.7.1.3、Table 5 |
| 3 | HIBERN8 退出（激活期） | DIF-N（M-TX 驱动，de-emphasis 关闭） | HIBERN8 → 配置模式的 SAVE 态 | T_ACTIVATE | §4.7.1.3、Table 5 |
| 4 | T_ACTIVATE 结束后 | Ready for BURST | SLEEP（LS-MODE）或 STALL（HS-MODE） | MODULE 变为 ACTIVATED，并在 T_ACTIVATE 内就绪 | §4.7.1.3 |

备注:
- 本图是时序图而非状态机，原「类型: 状态机」为程序化误判，已更正。
- 进入 HIBERN8 时 LINE 由 DIF-N 变 DIF-Z（M-TX 高阻、M-RX 保持 DIF-Z）；SLEEP/STALL→HIBERN8 转换前观测到的 LINE 状态不得被解释为 HIBERN8 退出条件（§4.7.1.3）。
- 若由 RCT 紧接 BURST→SAVE 之后进入 HIBERN8，另有附加时序：M-TX 在 TOB 后驱动 DIF-N 持续 T_HIBERN8_ENTER_TX，M-RX 检测到 TOB 后在 T_HIBERN8_ENTER_RX 内驱动 DIF-Z（§4.7.1.3、Table 12）。
- 从 DISABLED 进入 HIBERN8 时，同一 LANE 的 M-TX 与 M-RX 通常不同步，因两侧 RESET 时序独立（§4.7.1.3）。
- 上电后的 M-RX 不适用最小 T_HIBERN8（§4.7.1.5.1）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | THIBERN8 |
| 2 | TACTIVATE |
| 3 | LINE |
| 4 | DIF-Z |
| 5 | Ready for |
| 6 | BURST |
| 7 | DIF-N |
| 8 | SLEEP |
| 9 | SLEEP or LS-BURST |
| 10 | DISABLED |
| 11 | FSM |
| 12 | HIBERN8 |
| 13 | State |
| 14 | SLEEP |
| 15 | STALL |
| 16 | STALL or HS-BURST |
| 17 | STALL |



## Figure 11 — Lane Power Up

- 图号: Figure 11
- 类型: 状态机
- 所属章节: 4.7.1
- 图片: images/fig-11.png
- PDF 页: 51
- 人工校对: 已校对（Trae 依图片核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `UNPOWERED`, `DISABLED`, `HIBERN8`, `SLEEP/STALL`

转换关系（已依正文校正，2026-09-24）: 本图为 Type I MODULE 上电后退出 HIBERN8 的时序波形图，共 5 条波形（M-TX 1 条 + M-RX case I–IV 各 1 条）。正文无状态转换表，依据 §4.7.1.5.1 与图内波形校正。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | UNPOWERED | DISABLED | 电源上电，RESET 信号（通常派生自系统 POR）被断言，将 MODULE 驱入 DISABLED | §4.7.1.5.1 |
| 2 | DISABLED | HIBERN8 | RESET 去断言（power-up 之后），MODULE 进入 HIBERN8 | §4.7.1.5.1 |
| 3 | HIBERN8 | SLEEP/STALL（M-TX 侧） | 协议将 TX_HIBERN8_Control 置为 "EXIT" 并发出 M-CTRL-CFGREADY.request 验证新值后，M-TX 退出 HIBERN8 并驱动 DIF-N；M-TX 持续驱动 DIF-N，直到同一 M-PORT 的 M-RX 检测到 DIF-N | §4.7.1.5.1 |
| 4 | HIBERN8 | SLEEP/STALL（M-RX 侧） | M-RX 检测到 DIF-N（非 squelch 状态）即退出 HIBERN8；远端 HIBERN8 退出由远端协议层决定，但由远端 M-RX 检测到 HIBERN8 退出触发 | §4.7.1.5.1 |
| 5 | DISABLED | HIBERN8（前置条件约束） | 远端 M-RX 不得在本端 RESET 去断言、且其自身已由 DISABLED 转入 HIBERN8 之前退出 HIBERN8 | §4.7.1.5.1 |

备注:
- 本图为时序波形图而非状态机；原「类型: 状态机」为程序化误判，仅在此说明，不修改类型字段。
- 各阶段 LINE 行为：UNPOWERED 时 M-TX 与 M-RX 均高阻（DIF-Q），LINE 电平未定义（仅不得超出 V_PIN 安全窗口）；DISABLED 时 M-TX 高阻（DIF-Q）、M-RX 将 LINE 拉至 DIF-Z；HIBERN8 时 M-TX 高阻、M-RX 保持 DIF-Z（处于 squelch）；SLEEP/STALL 时 M-TX 驱动 DIF-N（§4.7.1.5、§4.7.1.5.1）。
- 图中 M-RX 的 case I–IV 差异在于「Local Power-on-Reset period（即 DISABLED 期）」相对 HIBERN8 / SLEEP/STALL 的先后：case I 的 DISABLED 期紧随 UNPOWERED 之后（最早）；case II 稍晚；case III 更晚，DISABLED 期跨入 HIBERN8 区段；case IV 最晚，DISABLED 期跨入 SLEEP/STALL 区段。case III、case IV 中 M-RX 在 DISABLED 期「Ignore any input signal」，并在 DISABLED 期结束后「… and immediately detect DIF-N」，即 DIF-N 检测被推迟至 RESET 去断言之后。
- M-TX 波形（第 1 条）在 Local Power-on-Reset period 内为 DIF-Q（High impedance output），RESET 去断言后进入 HIBERN8，退出 HIBERN8 后 Drive DIF-N。
- 上电后 M-RX 不适用最小 T_HIBERN8（§4.7.1.5.1）。
- 上电期间至 RESET 断言后不久，M-TX 可暂时呈现较低阻抗；但 Type-I M-TX 在驱动 DIF-N 以表示 HIBERN8 退出之前，不得产生超过 squelch 阈值的差分电平（§4.7.1.5.1）。
- 本地 M-RX 检测到 DIF-N 表明 LINK 两端均已工作且均已退出 HIBERN8（§4.7.1.5.1）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | UNPOWERED |
| 2 | DISABLED |
| 3 | HIBERN8 |
| 4 | SLEEP/STALL |
| 5 | M-TX |
| 6 | Local Power-on-Reset period |
| 7 | DIF-Q: High impedance output |
| 8 | Drive DIF-N |
| 9 | UNPOWERED |
| 10 | DISABLED |
| 11 | HIBERN8 |
| 12 | SLEEP/STALL |
| 13 | M-RX: |
| 14 | case I |
| 15 | DIF-Q |
| 16 | Local Power-on-Reset period |
| 17 | Drive DIF-Z, sense for DIF-N |
| 18 | Detect DIF-N |
| 19 | Ignore any input signal |
| 20 | UNPOWERED |
| 21 | DISABLED |
| 22 | HIBERN8 |
| 23 | SLEEP/STALL |
| 24 | M-RX: |
| 25 | case II |
| 26 | Drive DIF-Z, |
| 27 | DIF-Q |
| 28 | Local Power-on-Reset period |
| 29 | Detect DIF-N |
| 30 | sense for DIF-N |
| 31 | Ignore any input signal |
| 32 | UNPOWERED |
| 33 | DISABLED |
| 34 | HIBERN8 |
| 35 | SLEEP/STALL |
| 36 | M-RX: |
| 37 | case III |
| 38 | … and |
| 39 | Ignore any input signal |
| 40 | immediately |
| 41 | detect DIF-N |
| 42 | Local Power-on-Reset period |
| 43 | Drive DIF-Z |
| 44 | sense for DIF-N |
| 45 | UNPOWERED |
| 46 | DISABLED |
| 47 | HIBERN8 |
| 48 | SLEEP/STALL |
| 49 | M-RX: |
| 50 | case IV |
| 51 | … and |
| 52 | Ignore any input signal |
| 53 | immediately |
| 54 | detect DIF-N |
| 55 | Local Power-on-Reset period |
| 56 | Drive DIF-Z |
| 57 | sense for DIF-N |



## Figure 12 — Link Power Up

- 图号: Figure 12
- 类型: 状态机
- 所属章节: 4.7.1
- 图片: images/fig-12.png
- PDF 页: 52
- 人工校对: 已校对（Trae 依图片核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `UNPOWERED`, `DISABLED`, `HIBERN8`, `SLEEP/STALL`

转换关系（已依正文校正，2026-09-24）: 本图为 LINK 级上电时序波形图，含 4 条波形，按 LANE 分组：LANE-A = M-TX1 → M-RX2，LANE-B = M-TX2 → M-RX1（图中右上角小图给出 LANE-A / LANE-B 的收发方向）。正文无状态转换表，依据 §4.7.1.5.1 与图内波形校正。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | UNPOWERED | DISABLED | 电源上电，RESET（通常派生自系统 POR）被断言；LANE-A、LANE-B 各 MODULE 的 RESET 时序相互独立 | §4.7.1.5.1 |
| 2 | DISABLED | HIBERN8 | RESET 去断言（power-up 之后）；M-TX1 / M-TX2 / M-RX1 / M-RX2 各自进入 HIBERN8 | §4.7.1.5.1 |
| 3 | HIBERN8 | SLEEP/STALL（M-TX 侧） | M-TX1（LANE-A）与 M-TX2（LANE-B）在协议将 TX_HIBERN8_Control 置 "EXIT" 并经 M-CTRL-CFGREADY.request 验证后退出 HIBERN8，驱动 DIF-N | §4.7.1.5.1 |
| 4 | HIBERN8 | SLEEP/STALL（M-RX 侧） | M-RX2（LANE-A，接收 M-TX1）与 M-RX1（LANE-B，接收 M-TX2）检测到 DIF-N 后退出 HIBERN8；检测到 DIF-N 表明 LINK 两端均已退出 HIBERN8 | §4.7.1.5.1 |
| 5 | DISABLED | HIBERN8（前置条件约束） | 远端 M-RX 不得在本端 RESET 去断言、且其自身已由 DISABLED 转入 HIBERN8 之前退出 HIBERN8；故图中各 MODULE 的 DISABLED（Local Power-on-Reset period）位置互不相同 | §4.7.1.5.1 |

备注:
- 本图为时序波形图而非状态机；原「类型: 状态机」为程序化误判，仅在此说明，不修改类型字段。
- 参与方与方向：LANE-A 由 M-TX1 发送、M-RX2 接收；LANE-B 由 M-TX2 发送、M-RX1 接收（与图内小图一致，箭头方向为 M-TX → 远端 M-RX）。
- 本图是 Figure 11 的 LINK 级（双 LANE）版本：Figure 11 只画单 LANE 的 M-TX 与 M-RX case I–IV，本图画出 LINK 两端共 4 个 MODULE，用于说明各 MODULE 的 DISABLED 期与 HIBERN8 退出时机互不相同、需靠 DIF-N 检测对齐。
- 各阶段 LINE 行为同 Figure 11：DISABLED 期 M-TX 高阻（DIF-Q，High impedance output）、M-RX 拉至 DIF-Z；HIBERN8 期 M-TX 高阻、M-RX 保持 DIF-Z；SLEEP/STALL 期 M-TX 驱动 DIF-N（§4.7.1.5.1）。
- M-RX2 波形中 DISABLED 期晚于 M-TX1，且其 DISABLED 期结束后「… and immediately detect DIF-N」，即 DIF-N 检测被推迟至 RESET 去断言之后（对应 Figure 11 的 case III / case IV 情形）。
- 上电后 M-RX 不适用最小 T_HIBERN8（§4.7.1.5.1）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | UNPOWERED |
| 2 | DISABLED |
| 3 | HIBERN8 |
| 4 | SLEEP/STALL |
| 5 | LANE-A |
| 6 | M-TX1 |
| 7 | M-RX2 |
| 8 | M-TX1 |
| 9 | Local Power-on-Reset period |
| 10 | M-RX1 |
| 11 | M-TX2 |
| 12 | DIF-Q |
| 13 | High impedance output |
| 14 | Drive DIF-N |
| 15 | LANE-B |
| 16 | LANE-A |
| 17 | UNPOWERED |
| 18 | DISABLED |
| 19 | HIBERN8 |
| 20 | SLEEP/STALL |
| 21 | M-RX2 |
| 22 | … and |
| 23 | Ignore any input signal |
| 24 | immediately |
| 25 | detect DIF-N |
| 26 | Local Power-on-Reset period |
| 27 | Drive DIF-Z |
| 28 | sense for DIF-N |
| 29 | UNPOWERED |
| 30 | DISABLED |
| 31 | HIBERN8 |
| 32 | SLEEP/STALL |
| 33 | Local Power-on-Reset period |
| 34 | M-TX2 |
| 35 | DIF-Q |
| 36 | High impedance output |
| 37 | Drive DIF-N |
| 38 | LANE-B |
| 39 | UNPOWERED |
| 40 | DISABLED |
| 41 | HIBERN8 |
| 42 | SLEEP/STALL |
| 43 | M-RX1 |
| 44 | DIF-Q |
| 45 | Local Power-on-Reset period |
| 46 | Drive DIF-Z, sense for DIF-N |
| 47 | Detect DIF-N |
| 48 | Ignore any input signal |



## Figure 13 — BURST SAVE: Detailed Sub FSM

- 图号: Figure 13
- 类型: 状态机
- 所属章节: 4.7.2
- 图片: images/fig-13.png
- PDF 页: 54
- 人工校对: 已校对（Trae 依正文 §4.7.2 交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `ADAPT`, `STALL`, `PREPARE`, `SYNC`, `SLEEP`

转换关系（已依正文校正，2026-09-24）: 见下表。本图无对应转换表，依据 §4.7.2（BURST 子状态机）校正。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | SAVE 态（STALL / SLEEP） | PREPARE | BURST 起始：LINE 由 DIF-N 转 DIF-P，持续一个 PREPARE 周期 | §4.7.2、§4.7.2.1 |
| 2 | PREPARE | ADAPT | HS-G4/G5 且已配置 ADAPT 时，PREPARE 后进入 ADAPT 而非 SYNC（图中虚线 = Optional State Transition） | §4.7.2.3 |
| 3 | PREPARE | SYNC | HS-MODE 未启用 ADAPT 时，PREPARE 后接 SYNC | §4.7.2.2 |
| 4 | PREPARE | PAYLOAD（MK0） | LS-MODE（PWM-BURST / SYS-BURST）无 SYNC 与 ADAPT，PREPARE 后直接进入 PAYLOAD | §4.7.2.2 |
| 5 | ADAPT | TAIL-OF-BURST | ADAPT 子态以 TAIL-OF-BURST 结束，随后 M-TX 与 M-RX 返回 STALL | §4.7.2.3 |
| 6 | SYNC | PAYLOAD（MK0） | HS-BURST 中 SYNC 后为 PAYLOAD，以 MARKER0 开始；MK0 未及时请求则 SYNC 延长 | §4.7.2.2、§4.7.2.4 |
| 7 | PAYLOAD 内部符号 | PAYLOAD 内部符号 | MK0 / DATA / MKn 之间由协议请求驱动，可任意顺序；协议未及时供符号时 M-TX 插入 FLR | §4.7.2.4 |
| 8 | PAYLOAD | TAIL-OF-BURST | BURST 结束：发送 TAIL-OF-BURST（违反 8b10b 规则的恒定比特序列） | §4.7.2、§4.7.2.5 |
| 9 | TAIL-OF-BURST | SAVE 态（STALL / SLEEP） | 回到当前工作模式的 SAVE 态；具体 LINE 条件见 Table 9 | §4.7.2.5、Table 9 |

备注:
- 图中虚线箭头（PREPARE → ADAPT）为 Optional State Transition：仅 HS-G4/HS-G5 且 RX_ADAPT_Control 已配置时启用（§4.7.2.3）。
- 图内绿色框标出 8b10b 编码区（SYNC → MK0 → PAYLOAD 符号）；SAVE 态 LINE 为 DIF-N，PREPARE 期间为 DIF-P。
- PWM-BURST / SYS-BURST 不含 SYNC 与 ADAPT，PREPARE 后直接进入 PAYLOAD（§4.7.2.2）。
- 图内 FLR / DATA / MK0 / MKn 为符号级标注而非状态，按颜色区分来源（M-RX / 协议）（§4.7.2.4）。
- ADAPT 时长 TADAPT 与 PREPARE 时长 T_HS_PREPARE / T_PWM_PREPARE / T_SYS_PREPARE 见 Table 8。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | ADAPT |
| 2 | Function: HS-RX equalizer |
| 3 | adaptation and clock/bit |
| 4 | synchronization |
| 5 | Duration: 650*(n+1) or 650*2n bits |
| 6 | HS-BURST |
| 7 | ADAPT |
| 8 | STALL |
| 9 | PREPARE |
| 10 | SYNC |
| 11 | MK0 |
| 12 | FLR |
| 13 | DIF-N |
| 14 | DIF-P |
| 15 | 8b10b Encoded |
| 16 | DATA |
| 17 | MK0 |
| 18 | TAIL-OF-BURST |
| 19 | PWM/SYS-BURST |
| 20 | MKn |
| 21 | SLEEP |
| 22 | PREPARE |
| 23 | DIF-N |
| 24 | DIF-P |
| 25 | xxx |
| 26 | = SAVE State |
| 27 | = 8b10b Encoded Symbol |
| 28 | = BURST (sub-)State |
| 29 | xxx |
| 30 | = Symbol for M-RX |
| 31 | xxx |
| 32 | = Optional State Transition |
| 33 | = Symbol for M-RX |
| 34 | xxx |
| 35 | = Symbol for Protocol |
| 36 | xxx |
| 37 | = Symbol for M-RX |



## Figure 14 — ADAPT Operation

- 图号: Figure 14
- 类型: 状态机
- 所属章节: 4.7.2
- 图片: images/fig-14.png
- PDF 页: 60
- 人工校对: 已校对（Trae 依图片核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `STALL`, `HS-PREPARE`, `ADAPT`

转换关系（已依正文校正，2026-09-24）: 本图为 ADAPT 操作的时序波形图，参与方为 TX-FSM 与 RX-FSM，各含一条 LINE 波形（LINE at M-TX PINs / LINE at M-RX PINs）。正文无状态转换表，依据 §4.7.2.3、Table 8 与图内波形校正。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | STALL | HS-PREPARE | BURST 起始：LINE 由 DIF-N 转 DIF-P；PREPARE 期间 LINE 为 DIF-P，终结（termination）在此期启用 | §4.7.2、§4.7.2.1 |
| 2 | HS-PREPARE | ADAPT | HS-G4 / HS-G5 且 RX_ADAPT_Control 已配置时，M-TX 由 PREPARE 转入 ADAPT 子态而非 SYNC，并开始发送 ADAPT 序列；M-RX 同理由 PREPARE 进入 ADAPT 做均衡器训练 | §4.7.2.3 |
| 3 | ADAPT（TX-FSM） | ADAPT（内部） | ADAPT 序列以 MK0 开始，后接 8b10b 编码的 PRBS9 pattern，并以一个 b0 bit 补全编码；序列每 650 bit 重复一次；T_ADAPT 自第一个 MK0 起算至 TOB 开始 | §4.7.2.3、Table 8 |
| 4 | ADAPT | STALL（TX-FSM） | ADAPT 子态以发送 TAIL-OF-BURST（TOB）结束，M-TX 返回 STALL | §4.7.2.3、Table 8 |
| 5 | ADAPT | STALL（RX-FSM） | M-RX 检测到 TOB 即结束 ADAPT 并返回 STALL；M-RX 必须能检测 TOB，但不得将 ADAPT 序列的任何部分解释为 TOB | §4.7.2.3 |
| 6 | ADAPT | STALL（退出后可选） | 由 ADAPT 退出到 STALL 时，TOB 之后可跟一个 RCT | §4.7.2.3 |

备注:
- 本图为时序波形图（TX-FSM 与 RX-FSM 两条波形），非状态机；原「类型: 状态机」为程序化误判，仅在此说明，不修改类型字段。
- M-TX 与远端 M-RX 的 ADAPT 子态起点可以不对齐；两端 FSM 通过 TOB 检测在 STALL 入口对齐（§4.7.2.3）。
- 图中 M-RX 侧 ADAPT 区段以灰色块表示：M-RX 不解析 ADAPT 序列内容，仅用于均衡器训练；M-RX 可跟踪 RD，但在 ADAPT 期间不得传播错误（§4.7.2.3）。
- 图中波形顺序为：STALL（DIF-N）→ HS-PREPARE（DIF-P）→ ADAPT（MK0 + PRBS9 sequence + b0 bit 重复）→ TOB → STALL（DIF-N）。
- 图中 T_LINE 为通过 interconnect 的 flight time，故 M-RX PINs 波形相对 M-TX PINs 波形整体偏移 T_LINE。
- ADAPT 序列只能由 M-TX 生成，不能由协议提供；执行 ADAPT 期间（M-LANE-AdaptStart 到 M-LANE-AdaptComplete）协议不得发出 M-LANE-PREPARE.request（§4.7.2.3）。
- T_ADAPT 配置：Initial ADAPT 需 TX_HS_ADAPT_Length ≥ RX_HS_Gx_ADAPT_INITIAL_Capability；Refresh ADAPT 需 TX_HS_ADAPT_Length ≥ RX_HS_Gx_ADAPT_REFRESH_Capability（§4.7.2.3、Table 8）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TLINE is the flight time |
| 2 | TADAPT |
| 3 | through the interconnect |
| 4 | DIF-P |
| 5 | M |
| 6 | PRBS9 sequence |
| 7 | LINE at M-TX PINs |
| 8 | K |
| 9 | TOB |
| 10 | + b0 bit |
| 11 | DIF-N |
| 12 | TX-FSM |
| 13 | STALL |
| 14 | HS-PREPARE |
| 15 | ADAPT |
| 16 | STALL |
| 17 | State |
| 18 | TLINE |
| 19 | DIF-P |
| 20 | LINE at M-RX PINs |
| 21 | TOB |
| 22 | DIF-N |
| 23 | RX-FSM |
| 24 | STALL |
| 25 | HS-PREPARE |
| 26 | ADAPT |
| 27 | STALL |
| 28 | State |



## Figure 15 — HS BURST Operation

- 图号: Figure 15
- 类型: 状态机
- 所属章节: 4.7.2
- 图片: images/fig-15.png
- PDF 页: 63
- 人工校对: 已校对（Trae 依图片核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `STALL`, `HS-PREPARE`, `SYNC`, `PAYLOAD`（图中标注为 8b10b SYMBOLs）

转换关系（已依正文校正，2026-09-24）: 本图为 HS-BURST 操作的时序波形图（§4.7.2.6 的示例），参与方为 TX-FSM 与 RX-FSM，各含一条 LINE 波形（LINE at M-TX PINs / LINE at M-RX PINs）。正文无状态转换表，依据 §4.7.2.1–§4.7.2.6、Table 8、Table 9 与图内波形校正。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | STALL | HS-PREPARE | BURST 起始：LINE 由 DIF-N 转 DIF-P；PREPARE 持续 Configured PREPARE Period（T_HS_PREPARE），若 M-RX 配置为 BURST 期间终结 LINE，则终结在 PREPARE 期间启用 | §4.7.2、§4.7.2.1、Table 8 |
| 2 | HS-PREPARE | SYNC | HS-MODE 下 PREPARE 之后为 SYNC 序列，持续 Configured SYNC Length（T_SYNC）；SYNC 用于 M-RX 对嵌入式时钟做位同步 | §4.7.2.2、Table 8 |
| 3 | SYNC | PAYLOAD | SYNC 之后 PAYLOAD 以 MARKER0（MK0）开始；若 MK0 未在配置的 SYNC 长度内被协议请求且 8b10b 已启用，则 SYNC 延长至协议请求 MK0 | §4.7.2.2、§4.7.2.4 |
| 4 | PAYLOAD（内部） | PAYLOAD（内部） | DATA0–DATA255 与 MARKER 符号可由协议以任意顺序请求；若协议未及时给出下一个符号请求，M-TX 插入 FILLER（FLR） | §4.7.2.4 |
| 5 | PAYLOAD | TAIL-OF-BURST | BURST 结束：发送 TAIL-OF-BURST（恒定比特序列，违反 8b10b 编码规则） | §4.7.2、§4.7.2.5 |
| 6 | TAIL-OF-BURST | STALL | HS-MODE：M-TX 驱动 DIF-N 持续 20 UI_HS 后回 STALL；M-RX 检测到 DIF-N 持续 9 至 20 UI_HS 后回 STALL（图中标注 Exit to STALL） | §4.7.2.5.1、Table 9 |

备注:
- 本图为时序波形图（TX-FSM 与 RX-FSM 各一条波形），非状态机；原「类型: 状态机」为程序化误判，仅在此说明，不修改类型字段。
- 图中 TX-FSM 状态序为 STALL → HS-PREPARE → 8b10b SYMBOLs → STALL；RX-FSM 状态序为 STALL → HS-PREPARE → 8b10b SYMBOLs → Exit to STALL → STALL。其中 8b10b SYMBOLs 区段在 TX 侧对应 SYNC + MK0 + PAYLOAD，在 RX 侧对应 SYNC + MK0 + Data/MKn。
- 本示例中 M-RX 默认配置为在 HS-BURST 期间提供 LINE 终结，故 PREPARE 与退出到 STALL 期间可见信号电平变化，对应图中 T_TERM_ON_HS_RX 与 T_TERM_OFF_HS_RX（§4.7.2.6）。
- T_LINE 为通过 interconnect 的 flight time，故 M-RX PINs 波形相对 M-TX PINs 波形整体偏移 T_LINE。
- 图内左右两侧的 "BURST Loop" 标注表示 BURST 循环（SAVE 态 → BURST → SAVE 态）。
- SYNC 默认由 M-TX 内部生成（TX_SYNC_Source = INTERNAL_SYNC），默认序列为 D10.5 与 D26.5 交替，可选用协议提供（EXTERNAL_SYNC）（§4.7.2.2）。
- PWM-BURST 与 SYS-BURST 不含 SYNC；其 BURST 结束条件（回 SLEEP）见 Table 9（§4.7.2.2、§4.7.2.5.1）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Configured PREPARE Period |
| 2 | Configured SYNC Length |
| 3 | PAYLOAD |
| 4 | TLINE is the flight time |
| 5 | BURST |
| 6 | through the interconnect |
| 7 | DIF-P |
| 8 | Loop |
| 9 | M |
| 10 | LINE at M-TX PINs |
| 11 | SYNC |
| 12 | K |
| 13 | Data, MKn |
| 14 | DIF-N |
| 15 | DIF-N |
| 16 | TX-FSM |
| 17 | STALL |
| 18 | HS-PREPARE |
| 19 | 8b10b SYMBOLs |
| 20 | STALL |
| 21 | State |
| 22 | TLINE |
| 23 | TTERM_ON_HS_RX |
| 24 | TLINE |
| 25 | TTERM_OFF_HS_RX |
| 26 | TLINE |
| 27 | BURST |
| 28 | DIF-P |
| 29 | Loop |
| 30 | M |
| 31 | LINE at M-RX PINs |
| 32 | SYNC |
| 33 | K |
| 34 | Data, MKn |
| 35 | DIF-N |
| 36 | RX-FSM |
| 37 | STALL |
| 38 | HS-PREPARE |
| 39 | 8b10b SYMBOLs |
| 40 | Exit to STALL |
| 41 | STALL |
| 42 | State |



## Figure 16 — Bidirectional SYS BURST Clocking Example

- 图号: Figure 16
- 类型: 结构图
- 所属章节: 4.7.3
- 图片: images/fig-16.png
- PDF 页: 66
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | M-TX |
| 2 | M-RX |
| 3 | SysClk |
| 4 | Buffer |
| 5 | M-RX |
| 6 | M-TX |



## Figure 17 — LINE-RESET Timing

- 图号: Figure 17
- 类型: 时序图
- 所属章节: 4.7.4
- 图片: images/fig-17.png
- PDF 页: 67
- 人工校对: 已校对（Trae 依正文 §4.7.4.1 交叉核对 2026-09-24）

### 内容

时序关系（已依正文校正，2026-09-24）: 本图为时序图，无对应转换表，依据 §4.7.4.1 与 Table 12 校正。

| # | 阶段 | LINE | 时长 | 依据 |
|---|---|---|---|---|
| 1 | 进入前 | DIF-P / DIF-Z / DIF-N（任意 ACTIVATED 态） | — | §4.7.4.1 |
| 2 | 激活期 | DIF-N | T_ACTIVATE | §4.7.4.1、Table 5 |
| 3 | LINE-RESET 条件 | DIF-P | T_LINE-RESET（LS_MODE 用 T_LINE-RESET-LS，HS_MODE 用 T_LINE-RESET-HS） | §4.7.4.1、Table 12 |
| 4 | 退出 | DIF-N | —（LINE-RESET 在转 DIF-N 时退出到 SLEEP 或 STALL） | §4.7.4.1 |

备注:
- 顺序为 DIF-N(T_ACTIVATE) → DIF-P(T_LINE-RESET) → DIF-N；T_ACTIVATE 的作用是确保可能仍处于 HIBERN8 的 M-RX 先被激活（§4.7.4.1）。
- TActivateControl = ProtocolControlled 时，协议层先发 M-LANE-BurstEnd.request，并在 M-TX 给出 M-LANE-SaveState.indication 后等待 T_ACTIVATE；= PhyControlled 时由 M-TX 自行先驱动 DIF-N 持续 T_ACTIVATE（§4.7.4.1）。
- M-RX 侧：在 LINE 上观测到 DIF-P 持续 T_LINE-RESET-DETECT-LS/-HS 即被复位，检测窗口随 ResetMode 变化（§4.7.4.1、Table 12）。
- LINE-RESET 会把全部配置设置复位为默认值（§4.7.4.1）。
- 数值：T_LINE-RESET-LS ≥ 3.1 ms、T_LINE-RESET-HS ≥ 0.31 ms、T_LINE-RESET-DETECT-LS 1–3 ms、T_LINE-RESET-DETECT-HS 0.1–0.3 ms（Table 12）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TACTIVATE |
| 2 | TLINE-RESET |
| 3 | DIF-P, |
| 4 | LINE |
| 5 | DIF-Z or |
| 6 | DIF-N |
| 7 | DIF-P |
| 8 | DIF-N |
| 9 | DIF-N |



## Figure 18 — Configuration Steps for LANE

- 图号: Figure 18
- 类型: 流程图
- 所属章节: 4.8.1-4.8.2
- 图片: images/fig-18.png
- PDF 页: 70
- 人工校对: 已校对（Trae 依正文 §4.8.1 编号步骤核对 2026-09-24）

### 内容

步骤序列（已依正文校正，2026-09-24）: 依据 §4.8.1 的三个编号步骤与 §4.8.1.1 对 Figure 18 的说明校正。图中三个步骤以自上而下的块箭头（Configuration Process 列）串成流程，右侧 Information Flow 列给出每步的信息流与涉及的 registry。

| # | 步骤 | LANE 前置条件 | 参与方 / registry | 动作 | 依据 |
|---|---|---|---|---|---|
| 1 | DISCOVERY | LANEs in BURST-MODE | Local Protocol、Remote Protocol、M-TX / M-RX（LINK 两侧）、CAPABILITY registry | 本地协议请求并读取 LINK 两侧 MODULE 的 capabilities，并仲裁出对该 MODULE 最优的配置设置集合 | §4.8.1、§4.8.1.1 |
| 2 | PHY CONFIG | LANEs in BURST-MODE | Local Protocol、Remote Protocol、M-TX / M-RX（LINK 两侧）、INLINE-CR registry、OFFLINE-SET registry | 协议将新仲裁出的设置写入 INLINE-CR 与 OFFLINE-SET registries | §4.8.1、§4.8.1.1 |
| 3 | EFFECTUATE | All LANEs to SAVE state | MODULE、INLINE-CR registry、INLINE-SET（= STATUS）registry | 一旦 MODULE 进入 SAVE state，MODULE 即由 INLINE-CR registry 更新 INLINE-SET registry | §4.8.1、§4.8.1.1 |

流程方向（依图内块箭头）: 步骤 1 → 步骤 2 → 步骤 3（自上而下）。

备注:
- 图中四个 registry 的语义：CAPABILITY 存 capability 信息；INLINE-SET（亦称 STATUS）存已生效的 INLINE 配置，由 MODULE 在 RCT 时从 INLINE-CR 更新；INLINE-CR 是 INLINE-SET 的影子 registry，记录 INLINE 参数的变更请求；OFFLINE-SET 存不直接影响 signaling 的配置，随 M-CTRL-CFGREADY.request 立即生效、无需 RCT（§4.8.1）。
- 图中红色箭头 = Information Flow（图例）；粗灰箭头表示 LANE 上经 M-TX → 远端 M-RX 的信息流；每步的信息流图同时画出本地侧（Local Protocol / M-TX / M-RX）与远端侧（M-RX / M-TX / Remote Protocol）的镜像 registry。
- 步骤 1 行各 MODULE 带 CAPABILITY registry；步骤 2 行带 INLINE-CR 与 OFFLINE-SET registry；步骤 3 行带 INLINE-CR 与 INLINE-SET registry。
- 图内说明文字「All LANEs to SAVE state」对应步骤 3 的前置条件，即配置生效（EFFECTUATE）要求所有 LANE 处于 SAVE state（§4.8.1）。
- OFFLINE 设置可直接更改；INLINE 设置只能通过变更请求（change request）更改（§4.8.1）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Configuration Process |
| 2 | Information Flow |
| 3 | LANEs in BURST-MODE |
| 4 | DISCOVERY |
| 5 | CAPABILITY |
| 6 | M-TX |
| 7 | M-RX |
| 8 | The local protocol requests and reads |
| 9 | Local |
| 10 | Remote |
| 11 | capabilities of MODULES on both sides of the |
| 12 | Protocol |
| 13 | LINK and arbitrates the best set of |
| 14 | configuration settings for the MODULE. |
| 15 | CAPABILITY |
| 16 | M-RX |
| 17 | M-TX |
| 18 | INLINE-CR |
| 19 | PHY CONFIG |
| 20 | LANEs in BURST-MODE |
| 21 | OFFLINE-SET |
| 22 | M-TX |
| 23 | M-RX |
| 24 | Local |
| 25 | Remote |
| 26 | The protocol writes the newly arbitrated |
| 27 | Protocol |
| 28 | INLINE-CR |
| 29 | settings to the INLINE-CR and OFFLINE-SET |
| 30 | registries. |
| 31 | OFFLINE-SET |
| 32 | M-RX |
| 33 | M-TX |
| 34 | INLINE-CR |
| 35 | INLINE-SET |
| 36 | INLINE-CR |
| 37 | EFFECTUATE |
| 38 | All LANEs to SAVE state |
| 39 | M-TX |
| 40 | M-RX |
| 41 | Local |
| 42 | Remote |
| 43 | Once the MODULE enters a SAVE state; the |
| 44 | Protocol |
| 45 | INLINE-CR |
| 46 | INLINE-SET |
| 47 | INLINE-CR |
| 48 | MODULE updates the INLINE-SET from the |
| 49 | INLINE-CR registry. |
| 50 | M-RX |
| 51 | M-TX |
| 52 | = Information Flow |



## Figure 19 — LOOPBACK Configuration

- 图号: Figure 19
- 类型: 框图
- 所属章节: 4.10.1
- 图片: images/fig-19.png
- PDF 页: 73
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Protocol Interface in |
| 2 | normal operation |
| 3 | Mode- Control & Protocol |
| 4 | Interface Logic |
| 5 | decoded |
| 6 | raw output |
| 7 | input |
| 8 | data & ctrl |
| 9 | data & ctrl |
| 10 | 8b10b decoder |
| 11 | 8b10b encoder |
| 12 | encoded |
| 13 | Protocol Level Switch |
| 14 | MUX |
| 15 | data & ctrl |
| 16 | recovered |
| 17 | encoded bits |
| 18 | Receiver |
| 19 | Transmitter |
| 20 | Shared reference clock |
| 21 | Front-End |
| 22 | LINE Interface |



## Figure 20 — M TX PIN Voltages, PIN Currents, and Reference Loads

- 图号: Figure 20
- 类型: 波形图
- 所属章节: 5.1.1
- 图片: images/fig-20.png
- PDF 页: 76
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | ITXDP(t) |
| 2 | TXDP |
| 3 | + |
| 4 | 0/1 |
| 5 | VDIF_TX(t) |
| 6 | M-TX |
| 7 | ZREF |
| 8 | RREF |
| 9 | - |
| 10 | TXDN |
| 11 | ITXDN(t) |
| 12 | VTXDN(t) |
| 13 | VTXDP(t) |
| 14 | CPAR |



## Figure 21 — HS-G3, HS-G4, and HS-G5 Reference Channel Insertion Loss SDDIL_REF_CH

- 图号: Figure 21
- 类型: 结构图
- 所属章节: 5.1.1
- 图片: images/fig-21.png
- PDF 页: 77
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | - 1.7dB ±0.4dB |
| 2 | - 2 |
| 3 | CH1 |
| 4 | - 4 |
| 5 | - 4.2dB |
| 6 | Magnitude [dB] |
| 7 | - 5.6dB ±0.6dB |
| 8 | ±0.5dB |
| 9 | - 6 |
| 10 | CH2 |
| 11 | - 8 |
| 12 | -10 |
| 13 | -10.55dB ± 0.75dB |
| 14 | -12 |
| 15 | -13.55dB ± 0.75dB |
| 16 | -14 |
| 17 | fHS-G3/2 |
| 18 | 2*fHS-G3 |
| 19 | 2*fHS-G4 |
| 20 | Linear f [Hz] |
| 21 | fHS-G4 |
| 22 | fHS-G4/4 |
| 23 | fHS-G5 |



## Figure 22 — Template for Reference Return Loss

- 图号: Figure 22
- 类型: 结构图
- 所属章节: 5.1.1
- 图片: images/fig-22.png
- PDF 页: 78
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | log f |
| 2 | 1 kHz |
| 3 | fHS_MAX |
| 4 | See Table |
| 5 | Below |
| 6 | SRLREF |
| 7 | [dB] |
| 8 | Frequency |
| 9 | fHS_MAX |
| 10 | 1 kHz |
| 11 | SRLREF for Gears 1, 2, and 3 (dB) |
| 12 | -40 |
| 13 | -20 |
| 14 | -40 |
| 15 | -17 |
| 16 | SRLREF for Gear 4 (dB) |
| 17 | -40 dB |
| 18 | SRLREF for Gear 5 (dB) |
| 19 | -40 |
| 20 | -14 |



## Figure 23 — M-TX Signal Levels

- 图号: Figure 23
- 类型: 波形图
- 所属章节: 5.1.1
- 图片: images/fig-23.png
- PDF 页: 79
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | VDIF_LA_NT_TX |
| 2 | VCM_LA_TX |
| 3 | VDIF_LA_RT_TX |
| 4 | VDIF_SA_RT_TX |
| 5 | VDIF_SA_NT_TX |
| 6 | VCM_SA_TX |
| 7 | GND |
| 8 | Small Amplitude |
| 9 | Large Amplitude |



## Figure 24 — Ideal Single-ended and Differential Signals

- 图号: Figure 24
- 类型: 框图
- 所属章节: 5.1.1
- 图片: images/fig-24.png
- PDF 页: 82
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Ideal Single-ended Signals |
| 2 | VTXDP(t) |
| 3 | VCM_TX (t) = (VTXDP(t) + VTXDN(t))/2 |
| 4 | +VDIF_TX |
| 5 | -VDIF_TX |
| 6 | VTXDN(t) |
| 7 | VDIF_TX (t) = VTXDP(t) – VTXDN(t) |
| 8 | +VDIF_TX |
| 9 | 0 V (differential) |
| 10 | -VDIF_TX |



## Figure 25 — Measurement Setup for Single ended Output Resistance

- 图号: Figure 25
- 类型: 结构图
- 所属章节: 5.1.1
- 图片: images/fig-25.png
- PDF 页: 83
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RREF_RT/2 |
| 2 | TXDP |
| 3 | + |
| 4 | 0/1 |
| 5 | M-TX |
| 6 | IREF |
| 7 | - |
| 8 | TXDN |
| 9 | RREF_RT/2 |
| 10 | VCM_TX |
| 11 | VTXDP |
| 12 | VTXDN |



## Figure 26 — Measurement Setup for M-TX Return Loss

- 图号: Figure 26
- 类型: 结构图
- 所属章节: 5.1.1
- 图片: images/fig-26.png
- PDF 页: 85
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RREF_RT/2 |
| 2 | M-TX |
| 3 | RREF_RT/2 |
| 4 | VC – VD/2 |
| 5 | VC + VD/2 |



## Figure 27 — Template for Differential Transmitter Return Loss SDDTX

- 图号: Figure 27
- 类型: 结构图
- 所属章节: 5.1.1
- 图片: images/fig-27.png
- PDF 页: 85
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | log f |
| 2 | fHS_MIN |
| 3 | fHS |
| 4 | fHS_MAX |
| 5 | SDDTX |
| 6 | [dB] |
| 7 | Frequency |
| 8 | fHS_MIN |
| 9 | fHS |
| 10 | fHS_MAX |
| 11 | HS-G1 |
| 12 | -17 |
| 13 | -10 |
| 14 | -7 |
| 15 | HS-G2 |
| 16 | -17 |
| 17 | -4.8 |
| 18 | -3 |
| 19 | HS-G3 |
| 20 | -13 |
| 21 | -3.8 |
| 22 | -2 |
| 23 | HS-G4 |
| 24 | -11 |
| 25 | -2.2 |
| 26 | -1 |
| 27 | HS-G5 |
| 28 | -7.2 |
| 29 | -2.2 |
| 30 | -1 |



## Figure 28 — Impact of Signal Skew on Common Mode

- 图号: Figure 28
- 类型: 波形图
- 所属章节: 5.1.2
- 图片: images/fig-28.png
- PDF 页: 90
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Real Single-Ended Signals |
| 2 | Ideal Single-Ended Signals |
| 3 | VTXDP(t) |
| 4 | VCM_TX(t) |
| 5 | +VDIF_TX |
| 6 | -VDIF_TX |
| 7 | VTXDN(t) |
| 8 | TINTRA_SKEW_TX |



## Figure 29 — Impact of Output Signal Mismatch on Common Mode Voltage

- 图号: Figure 29
- 类型: 波形图
- 所属章节: 5.1.2
- 图片: images/fig-29.png
- PDF 页: 91
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | VTXDP(t) |
| 2 | VCM_TX(t) |
| 3 | +VDIF_TX |
| 4 | -VDIF_TX |
| 5 | VTXDN(t) |



## Figure 30 — Clock and Data Recovery Transfer Function and Jitter Transfer Function

- 图号: Figure 30
- 类型: 波形图
- 所属章节: 5.1.2
- 图片: images/fig-30.png
- PDF 页: 93
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-30.png` 后补写。



## Figure 31 — Example Transmit Waveform with De-emphasis

- 图号: Figure 31
- 类型: 波形图
- 所属章节: 5.1.2
- 图片: images/fig-31.png
- PDF 页: 94
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 0.25 |
| 2 | 0.2 |
| 3 | 0.15 |
| 4 | 0.1 |
| 5 | 0.05 |
| 6 | -0.05 |
| 7 | -0.1 |
| 8 | -0.15 |
| 9 | -0.2 |
| 10 | -0.25 |



## Figure 32 — HS-G1 and HS-G2 Differential Transmit Eye Diagram

- 图号: Figure 32
- 类型: 波形图
- 所属章节: 5.1.2
- 图片: images/fig-32.png
- PDF 页: 96
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | VDIF_AC_TX |
| 2 | Maximum |
| 3 | VDIF_AC_TX |
| 4 | Minimum |
| 5 | 0V |
| 6 | VDIF_AC_TX |
| 7 | Shaded areas |
| 8 | Minimum |
| 9 | are keep-out |
| 10 | VDIF_AC_TX |
| 11 | Maximum |
| 12 | TJTX/2 |
| 13 | TEYE_TX |
| 14 | TJTX/2 |
| 15 | UIHS |



## Figure 33 — HS-G3 , HS-G4, and HS-G5 Differential Transmitter Eye Diagram

- 图号: Figure 33
- 类型: 波形图
- 所属章节: 5.1.2
- 图片: images/fig-33.png
- PDF 页: 96
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TEYE_G3/G4/G5_TX/2 |
| 2 | 0.5UIHS |
| 3 | VDIF_AC_TX |
| 4 | Maximum |
| 5 | VDIF_AC_HS_G3/G4/G5_TX |
| 6 | 0V |
| 7 | VDIF_AC_HS_G3/G4/G5_TX |
| 8 | VDIF_AC_TX |
| 9 | Maximum |
| 10 | TEYE_HS_G3/G4/G5_TX |
| 11 | UIHS |
| 12 | See Errata 01, Item 4 |



## Figure 34 — Common-Mode Power Spectral Magnitude Limit

- 图号: Figure 34
- 类型: 波形图
- 所属章节: 5.1.2
- 图片: images/fig-34.png
- PDF 页: 98
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-34.png` 后补写。



## Figure 35 — TX Minor and Major Duration in a PWM Signal

- 图号: Figure 35
- 类型: 波形图
- 所属章节: 5.1.3-5.1.4
- 图片: images/fig-35.png
- PDF 页: 102
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TPWM_MINOR_TX |
| 2 | TPWM_MAJOR_TX |
| 3 | TPWM_MAJOR_TX |
| 4 | TPWM_MINOR_TX |
| 5 | TPWM_TX |



## Figure 36 — PIN Voltages and PIN Currents of an M-RX

- 图号: Figure 36
- 类型: 波形图
- 所属章节: 5.2.1
- 图片: images/fig-36.png
- PDF 页: 107
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | IRXDP |
| 2 | RXDP |
| 3 | + |
| 4 | M-RX |
| 5 | VDIF_RX |
| 6 | RDIF_RX |
| 7 | IRXPN |
| 8 | - |
| 9 | VRXDP |
| 10 | RXDN |
| 11 | IRXDN |
| 12 | VRXDN |



## Figure 37 — M-RX Implementation Example

- 图号: Figure 37
- 类型: 结构图
- 所属章节: 5.2.1
- 图片: images/fig-37.png
- PDF 页: 108
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RXDP |
| 2 | RDIF_RX/2 |
| 3 | Termination |
| 4 | Enable |
| 5 | RDIF_RX/2 |
| 6 | RXDN |



## Figure 38 — Examples of CTLE Frequency Responses

- 图号: Figure 38
- 类型: 框图
- 所属章节: 5.2.1
- 图片: images/fig-38.png
- PDF 页: 108
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | -2 |
| 2 | -4 |
| 3 | -6 |



## Figure 39 — Reference DFE Diagram

- 图号: Figure 39
- 类型: 框图
- 所属章节: 5.2.1
- 图片: images/fig-39.png
- PDF 页: 109
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 1st order |
| 2 | CTLE |
| 3 | xk |
| 4 | yk |
| 5 | sgn(yk-1) |
| 6 | Z-1 |
| 7 | Σ |
| 8 | VDFE_RX |
| 9 | X |



## Figure 40 — Measurement Setup for M-RX Return Loss

- 图号: Figure 40
- 类型: 结构图
- 所属章节: 5.2.1
- 图片: images/fig-40.png
- PDF 页: 113
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RREF_RT/2 |
| 2 | M-RX |
| 3 | RREF_RT/2 |
| 4 | VC + VD/2 |
| 5 | VC – VD/2 |



## Figure 41 — Template for Differential Receiver Return Loss SDDRX

- 图号: Figure 41
- 类型: 结构图
- 所属章节: 5.2.1
- 图片: images/fig-41.png
- PDF 页: 113
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | differential receiver return loss of an M-RX should conform with the specification limits of SDDRX. |
| 2 | log f |
| 3 | fHS_MIN |
| 4 | fHS |
| 5 | fHS_MAX |
| 6 | SDDRX |
| 7 | [dB] |
| 8 | Frequency |
| 9 | fHS_MIN |
| 10 | fHS |
| 11 | fHS_MAX |
| 12 | HS-G1 |
| 13 | -17 |
| 14 | -10 |
| 15 | -7 |
| 16 | HS-G2 |
| 17 | -17 |
| 18 | -4.8 |
| 19 | -3 |
| 20 | HS-G3 |
| 21 | -13 |
| 22 | -3.8 |
| 23 | -2 |
| 24 | HS-G4 |
| 25 | -11 |
| 26 | -2.2 |
| 27 | -1 |
| 28 | HS-G5 |
| 29 | -7.2 |
| 30 | -2.2 |
| 31 | -1 |



## Figure 42 — Sinusoidal Jitter Tolerance Mask

- 图号: Figure 42
- 类型: 波形图
- 所属章节: 5.2.2
- 图片: images/fig-42.png
- PDF 页: 116
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | SJ(UIHS) |
| 2 | SJRX(f) = 0.15 UIHS*(fC_HS_RX/f) |
| 3 | 1.50 |
| 4 | SJRX(f) = 0.15 UIHS |
| 5 | 0.20 |
| 6 | 0.15 |
| 7 | 0.10 |
| 8 | f(MHz) |
| 9 | fSJ0_RX |
| 10 | fC_HS_RX |
| 11 | fSJ2_RX |
| 12 | fSJ4_RX |
| 13 | fU_RX |



## Figure 43 — HS-G1 and HS-G2 Differential Receiver Eye Diagram

- 图号: Figure 43
- 类型: 波形图
- 所属章节: 5.2.2
- 图片: images/fig-43.png
- PDF 页: 118
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | VDIF_RX |
| 2 | Maximum |
| 3 | VDIF_ACC_RX |
| 4 | Minimum |
| 5 | 0V |
| 6 | VDIF_ACC_RX |
| 7 | Minimum |
| 8 | VDIF_RX |
| 9 | Maximum |
| 10 | TJRX/2 |
| 11 | TEYE_RX |
| 12 | (UIHS -TEYE_RX)/2 |
| 13 | UIHS |



## Figure 44 — HS-G3, HS-G4, HS-G5 Differential Receiver Eye Diagram

- 图号: Figure 44
- 类型: 波形图
- 所属章节: 5.2.2
- 图片: images/fig-44.png
- PDF 页: 118
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 0.5UIHS |
| 2 | VDIF_RX |
| 3 | Maximum |
| 4 | VDIF_ACC_HS_G3/G4/G5_RX |
| 5 | 0V |
| 6 | VDIF_ACC_HS_G3/G4/G5_RX |
| 7 | VDIF_RX |
| 8 | Maximum |
| 9 | TEYE_HS_G3/G4/G5_RX |
| 10 | TJRX/2 |
| 11 | UIHS |
| 12 | See Errata 01, Item 11 |



## Figure 45 — Receiver Pulse Width

- 图号: Figure 45
- 类型: 波形图
- 所属章节: 5.2.2
- 图片: images/fig-45.png
- PDF 页: 119
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | VDIF_RX |
| 2 | TPULSE_RX |
| 3 | UIHS |



## Figure 46 — Eye Monitor Offset Range

- 图号: Figure 46
- 类型: 波形图
- 所属章节: 5.2.2
- 图片: images/fig-46.png
- PDF 页: 120
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | VMAX_OFFSET |
| 2 | Maximum |
| 3 | Data |
| 4 | VMAX_OFFSET |
| 5 | sampling |
| 6 | VOFFSET |
| 7 | point |
| 8 | VMAX_OFFSET |
| 9 | (upper) |
| 10 | Minimum |
| 11 | VMAX_OFFSET |
| 12 | VOFFSET |
| 13 | Minimum |
| 14 | (lower) |
| 15 | TOFFSET (right) |
| 16 | TOFFSET (left) |
| 17 | TMAX_OFFSET |
| 18 | VMAX_OFFSET |
| 19 | Maximum |
| 20 | TMAX_OFFSET |
| 21 | Maximum |
| 22 | Minimum |
| 23 | Maximum |



## Figure 47 — RX Minor and Major Duration in a PWM Signal

- 图号: Figure 47
- 类型: 波形图
- 所属章节: 5.2.3-5.2.4
- 图片: images/fig-47.png
- PDF 页: 126
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TPWM_MINOR_RX |
| 2 | TPWM_MAJOR_RX |
| 3 | TPWM_MAJOR_RX |
| 4 | TPWM_MINOR_RX |
| 5 | TPWM_RX |



## Figure 48 — Pulse Rejection and Non squelch State Detection

- 图号: Figure 48
- 类型: 框图
- 所属章节: 5.2.5
- 图片: images/fig-48.png
- PDF 页: 131
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TSPACE_SQ |
| 2 | DIF-Z |
| 3 | -VSQ, MAX |
| 4 | TPULSE_SQ |



## Figure 49 — Point-to-Point Interconnect

- 图号: Figure 49
- 类型: 框图
- 所属章节: 6
- 图片: images/fig-49.png
- PDF 页: 135
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | M-TX |
| 2 | M-RX |
| 3 | LINE |



## Figure 50 — Single LANE Simulation Environment

- 图号: Figure 50
- 类型: 结构图
- 所属章节: 6.3.1-6.3.2
- 图片: images/fig-50.png
- PDF 页: 137
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | LINE |
| 2 | Input Port |
| 3 | Output Port |
| 4 | M-TX |
| 5 | S-Parameter |
| 6 | M-RX |
| 7 | Test Pattern |
| 8 | Model |
| 9 | LINE Model |
| 10 | Model |



## Figure 51 — Multiple LANE Simulation Environment

- 图号: Figure 51
- 类型: 结构图
- 所属章节: 6.3.1-6.3.2
- 图片: images/fig-51.png
- PDF 页: 137
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | LINE |
| 2 | Input Port |
| 3 | Output Port |
| 4 | M-TX |
| 5 | S-Parameter |
| 6 | M-RX |
| 7 | Test Pattern 1 |
| 8 | Model |
| 9 | LINE Model |
| 10 | Model |
| 11 | Noise Source |
| 12 | LINE |
| 13 | Input Port |
| 14 | Output Port |
| 15 | M-TX |
| 16 | S-Parameter |
| 17 | M-RX |
| 18 | Test Pattern 2 |
| 19 | Model |
| 20 | LINE Model |
| 21 | Model |
| 22 | Noise Target |
| 23 | LINE |
| 24 | Input Port |
| 25 | Output Port |
| 26 | M-TX |
| 27 | S-Parameter |
| 28 | M-RX |
| 29 | Test Pattern 3 |
| 30 | Model |
| 31 | LINE Model |
| 32 | Model |
| 33 | Noise Source |



## Figure 52 — M-PORT Protocol Interface

- 图号: Figure 52
- 类型: 结构图
- 所属章节: 7
- 图片: images/fig-52.png
- PDF 页: 139
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Protocol Layer |
| 2 | LANE MANAGEMENT |
| 3 | M-TX- |
| 4 | M-RX- |
| 5 | M-TX-CTRL |
| 6 | M-RX-CTRL |
| 7 | DATA |
| 8 | SAP |
| 9 | SAP |
| 10 | Control Entity |
| 11 | Data Entity |
| 12 | Control Entity |
| 13 | Data Entity |
| 14 | M-TX |
| 15 | M-RX |
| 16 | MIB |
| 17 | Control Plane |
| 18 | Data Plane |
| 19 | M-TX |
| 20 | M-RX |
| 21 | M-PORT |



## Figure 53 — Sequence of Primitives at M-TX-DATA SAP and M-RX-DATA SAP

- 图号: Figure 53
- 类型: 时序图
- 所属章节: 7.2.17-7.2.18
- 图片: images/fig-53.png
- PDF 页: 155
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | subsequent primitives. |
| 2 | Service |
| 3 | Service User |
| 4 | Provider |
| 5 | (Protocol Layer) |
| 6 | (PHY) |
| 7 | M-LANE-SYMBOL.request |
| 8 | M-LANE-SYMBOL.confirm |
| 9 | M-LANE-SYMBOL.indication |
| 10 | M-LANE-PREPARE.request |
| 11 | M-LANE-PREPARE.confirm |
| 12 | M-LANE-PREPARE.indication |
| 13 | M-LANE-SYNC.request |
| 14 | M-LANE-SYNC.confirm |
| 15 | M-LANE-BurstEnd.request |
| 16 | M-LANE-BurstEnd.confirm |
| 17 | M-LANE-BurstEnd.indication |
| 18 | M-LANE-HIBERN8Exit.indication |
| 19 | M-LANE-SaveState.indication |
| 20 | M-LANE-AdaptStart.request |
| 21 | M-LANE-AdaptStart.confirm |
| 22 | M-LANE-AdaptComplete.indication |
| 23 | M-LANE-MRXSaveState.indication |



## Figure 54 — Sequence of Service Primitives at M-TX-CTRL SAP and M-RX-CTRL SAP

- 图号: Figure 54
- 类型: 时序图
- 所属章节: 7.3.9-7.3.12
- 图片: images/fig-54.png
- PDF 页: 164
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Service |
| 2 | Service User |
| 3 | Provider |
| 4 | (Protocol Layer) |
| 5 | (PHY) |
| 6 | M-CTRL-CFGGET.request |
| 7 | M-CTRL-CFGSET.request |
| 8 | M-CTRL-CFGGET.confirm |
| 9 | M-CTRL-CFGSET.confirm |
| 10 | Service |
| 11 | Service User |
| 12 | Provider |
| 13 | (Protocol Layer) |
| 14 | (PHY) |
| 15 | M-CTRL- |
| 16 | CFGREADY.request |
| 17 | LINERESET.request |
| 18 | M-CTRL- |
| 19 | M-CTRL- |
| 20 | CFGREADY.confirm |
| 21 | LINERESET.confirm |
| 22 | LINERESET.indication |
| 23 | Service |
| 24 | Service User |
| 25 | Provider |
| 26 | (Protocol Layer) |
| 27 | (PHY) |
| 28 | M-CTRL- |
| 29 | RESET.request |
| 30 | M-CTRL- |
| 31 | RESET.confirm |



## Figure 55 — M-RX Signal Interfaces Diagram

- 图号: Figure 55
- 类型: 结构图
- 所属章节: A.1-A.2
- 图片: images/fig-55.png
- PDF 页: 190
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Control Interface |
| 2 | Test Extensions |
| 3 | RX_CfgRdyN |
| 4 | SLEEP/STALL/HIBERN8? |
| 5 | TST_RTObserve |
| 6 | RX_Hibern8Exit_Type-I |
| 7 | TST_RTControl |
| 8 | RX_AttrRdVal |
| 9 | RX_AttrRdCnf |
| 10 | Effective Config |
| 11 | RX_AttrID |
| 12 | RX_RefClk |
| 13 | 8b10b |
| 14 | INLINE/ |
| 15 | RX_AttrWRn |
| 16 | OFFLINE |
| 17 | RX_SymbolClk |
| 18 | detection and |
| 19 | RX_AttrWrVal |
| 20 | Write Control/ |
| 21 | 1/2/4/8 |
| 22 | Update Logic |
| 23 | RX_PhyDORDY |
| 24 | RX_InLnCfg* |
| 25 | Shadow Bank |
| 26 | 1/2/4/8 |
| 27 | RX_DataNCtrl |
| 28 | RX_ResetMode |
| 29 | S2P |
| 30 | 10/20/40/80 |
| 31 | RX_Symbol |
| 32 | RX_CfgUpdt |
| 33 | 1/2/4/8 |
| 34 | RX_SymbolErr |
| 35 | RX_CfgEnbl |
| 36 | ENBL |
| 37 | RX_CfgClk |
| 38 | RX_Burst |
| 39 | RX_Reset |
| 40 | RCV |
| 41 | RX_LineReset |
| 42 | LINE-RESET? |
| 43 | RXDP |
| 44 | RXDN |
| 45 | Data Interface |



## Figure 56 — M-TX Signal Interfaces Diagram

- 图号: Figure 56
- 类型: 结构图
- 所属章节: A.3
- 图片: images/fig-56.png
- PDF 页: 198
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Control Interface |
| 2 | Test Extensions |
| 3 | TX_CfgRdyN |
| 4 | SLEEP/STALL/HIBERN8? |
| 5 | TST_RTObserve |
| 6 | TX_AttrRdVal |
| 7 | TST_RTControl |
| 8 | TX_AttrRdCnf |
| 9 | Effective Config |
| 10 | TX_AttrID |
| 11 | INLINE/ |
| 12 | OFFLINE |
| 13 | TX_AttrWRn |
| 14 | TX_SaveState_status_N |
| 15 | 8b10b |
| 16 | detection and |
| 17 | TX_AttrWrVal |
| 18 | Write Control/ |
| 19 | TX_BitClk |
| 20 | Update Logic |
| 21 | TX_InLnCfg* |
| 22 | TX_SymbolClk |
| 23 | Shadow Bank |
| 24 | TX_ResetMode |
| 25 | TX_PhyDIRDY |
| 26 | 1/2/4/8 |
| 27 | TX_ProtDORDY |
| 28 | S2P |
| 29 | TX_CfgUpdt |
| 30 | 1/2/4/8 |
| 31 | TX_DataNCtrl |
| 32 | TX_CfgEnbl |
| 33 | ENBL |
| 34 | 10/20/40/80 |
| 35 | TX_CfgClk |
| 36 | TX_Symbol |
| 37 | TX_Reset |
| 38 | DRV |
| 39 | TX_LineReset |
| 40 | TX_Burst |
| 41 | TX_DIFNDrive |
| 42 | TX_Controlled_ActTimer |
| 43 | TXDP |
| 44 | TXDN |
| 45 | Data Interface |



## Figure 57 — Interface Behavior for Attribute Read Operations

- 图号: Figure 57
- 类型: 结构图
- 所属章节: A.4.1
- 图片: images/fig-57.png
- PDF 页: 205
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | configuration bank being read regardless of RX_CfgRdyN value. |
| 2 | T1 |
| 3 | T2 |
| 4 | T3 |
| 5 | T4 |
| 6 | RX_LineReset |
| 7 | RX_CfgRdyN |
| 8 | RX_CfgUpdt |
| 9 | Don’t Care |
| 10 | Valid |
| 11 | Don’t Care |
| 12 | Valid |
| 13 | Don’t Care |
| 14 | RX_AttrWRn |
| 15 | RX_AttrRdVal |
| 16 | Previous Value |
| 17 | EFFECTIVE CONFIG VALUE |
| 18 | RX_AttrRdCnf |
| 19 | RX_AttrWrVal |
| 20 | Don’t Care |



## Figure 58 — Interface Behavior for Attribute Write Operations

- 图号: Figure 58
- 类型: 结构图
- 所属章节: A.4.2
- 图片: images/fig-58.png
- PDF 页: 206
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | when RX_CfgRdyN is “0”. |
| 2 | T1 |
| 3 | T2 |
| 4 | T3 |
| 5 | T4 |
| 6 | T5 |
| 7 | RX_LineReset |
| 8 | RX_CfgRdyN |
| 9 | RX_CfgUpdt |
| 10 | Don’t Care |
| 11 | Valid |
| 12 | Don’t Care |
| 13 | Valid |
| 14 | Don’t Care |
| 15 | RX_AttrWRn |
| 16 | RX_AttrRdVal |
| 17 | Don’t Care |
| 18 | RX_AttrWrVal |
| 19 | Don’t Care |
| 20 | Valid |
| 21 | Don’t Care |
| 22 | Valid |
| 23 | Don’t Care |



## Figure 59 — Interface Behavior for RX_CfgUpdt and RX_Reset

- 图号: Figure 59
- 类型: 结构图
- 所属章节: A.4.3
- 图片: images/fig-59.png
- PDF 页: 207
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | T1 |
| 2 | T2 |
| 3 | T3 |
| 4 | T4 |
| 5 | T5 |
| 6 | T6 |
| 7 | RX_LineReset |
| 8 | RX_CfgRdyN |
| 9 | RX_CfgUpdt |
| 10 | Don’t Care |
| 11 | RX_AttrWRn |
| 12 | RX_AttrRdVal |
| 13 | Don’t Care |
| 14 | RX_AttrWrVal |
| 15 | Don’t Care |
| 16 | Internal M-RX |
| 17 | Previous Settings |
| 18 | Shadow Memory Contents |
| 19 | Default Settings |
| 20 | Configuration |



## Figure 60 — Interface Behavior for LINE-RESET

- 图号: Figure 60
- 类型: 结构图
- 所属章节: A.4.4
- 图片: images/fig-60.png
- PDF 页: 208
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | T1 |
| 2 | T2 |
| 3 | T3 |
| 4 | T4 |
| 5 | T5 |
| 6 | Don’t Care |
| 7 | DIF-N |
| 8 | LINE-RESET (DIF-P) |
| 9 | SLEEP/STALL |
| 10 | Don’t Care |
| 11 | Don’t Care |
| 12 | Don’t Care |
| 13 | Previous Settings |
| 14 | Default Settings |



## Figure 61 — Example 20 bit Interface Behavior for HS Data Reception

- 图号: Figure 61
- 类型: 结构图
- 所属章节: A.4.5
- 图片: images/fig-61.png
- PDF 页: 209
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | the end of the transmission. |
| 2 | T1 |
| 3 | T2 |
| 4 | T3 |
| 5 | T4 |
| 6 | T5 |
| 7 | T6 |
| 8 | T7 |
| 9 | T8 |
| 10 | Data |
| 11 | D.E. |
| 12 | PREPARE |
| 13 | SYNC |
| 14 | TOB |
| 15 | MK0 |
| 16 | A5 |
| 17 | B3 |
| 18 | 7F |
| 19 | C4 |
| 20 | FLR |
| 21 | A9 |
| 22 | E4 |
| 23 | RX_PhyDORDY[1:0] |
| 24 | A5 |
| 25 | 7F |
| 26 | B3 |
| 27 | C4 |
| 28 | A9 |
| 29 | E4 |
| 30 | RX_SymbolErr[1:0] |



## Figure 62 — Interface Behavior for a TX_LineReset Command

- 图号: Figure 62
- 类型: 结构图
- 所属章节: A.4.6
- 图片: images/fig-62.png
- PDF 页: 211
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | initialize the M-TX and M-RX attached to the LINE. |
| 2 | T0 |
| 3 | T1 |
| 4 | T2 |
| 5 | T3 |
| 6 | T4 |
| 7 | TACTIVATE |
| 8 | DIF-P |
| 9 | TXDP/TXDN |
| 10 | Don’t Care |
| 11 | DIF-N |
| 12 | SLEEP/STALL |
| 13 | TLINE-RESET |
| 14 | TX_DIFNDrive |
| 15 | TX_LineReset |
| 16 | TX_CfgRdyN |
| 17 | Don’t Care |
| 18 | TX_AttrWRn |
| 19 | TX_AttrRdVal |
| 20 | Don’t Care |
| 21 | TX_AttrWrVal |
| 22 | Don’t Care |
| 23 | Internal M-TX |
| 24 | Previous Settings |
| 25 | Default Settings |
| 26 | Configuration |



## Figure 63 — Interface Behavior for HS Transmission with Protocol Layer Throttling Data

- 图号: Figure 63
- 类型: 结构图
- 所属章节: A.4.7
- 图片: images/fig-63.png
- PDF 页: 212
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | new data to send. |
| 2 | T1 |
| 3 | T2 |
| 4 | T3 |
| 5 | T4 |
| 6 | T5 |
| 7 | T6 |
| 8 | T7 |
| 9 | T8 |
| 10 | T9 |
| 11 | Data |
| 12 | PREPARE |
| 13 | SYNC |
| 14 | TOB |
| 15 | DIF-N |
| 16 | MK0 |
| 17 | A5 |
| 18 | B3 |
| 19 | 7F |
| 20 | FLR FLR |
| 21 | A9 |
| 22 | MK2 FLR |
| 23 | xx |
| 24 | x1 |
| 25 | A5 |
| 26 | 7F |
| 27 | xx |
| 28 | B3 |
| 29 | xx |
| 30 | A9 |
| 31 | TX_SaveState_Status_N |
| 32 | to STALL |



## Figure 64 — Interface Behavior for HS Transmission with M-TX Throttling Data

- 图号: Figure 64
- 类型: 结构图
- 所属章节: A.4.8
- 图片: images/fig-64.png
- PDF 页: 214
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | value on TX_PhyDIRDY. |
| 2 | T1 |
| 3 | T2 |
| 4 | T3 |
| 5 | T4 |
| 6 | T5 |
| 7 | T6 |
| 8 | T7 |
| 9 | T8 |
| 10 | T9 |
| 11 | Data |
| 12 | PREPARE |
| 13 | SYNC |
| 14 | TOB |
| 15 | DIF-N |
| 16 | MK0 |
| 17 | A5 |
| 18 | B3 |
| 19 | 7F |
| 20 | A9 |
| 21 | E4 |
| 22 | MK2 |
| 23 | A5 |
| 24 | 7F |
| 25 | B3 |
| 26 | A9 |
| 27 | E4 |
| 28 | TX_SaveState_Status_N |
| 29 | to STALL |



## Figure 65 — Transmitter Test Setup

- 图号: Figure 65
- 类型: 结构图
- 所属章节: B.1.1-B.1.4
- 图片: images/fig-65.png
- PDF 页: 216
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Real-Time Oscilloscope |
| 2 | Active Differential Probes |
| 3 | (two per lane) |
| 4 | DUT mounted |
| 5 | on TVB |
| 6 | RTB |
| 7 | SMA Connectors |



## Figure 66 — Dithering Circuit Example

- 图号: Figure 66
- 类型: 结构图
- 所属章节: C.1
- 图片: images/fig-66.png
- PDF 页: 223
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | dither_enable |
| 2 | random_delay_value |
| 3 | fixed_default_value |
| 4 | SI Rate |
| 5 | D |
| 6 | SET |
| 7 | /10 |
| 8 | State |
| 9 | Q |
| 10 | Machine |
| 11 | SI_CLOCK |
| 12 | drv_enbl |
| 13 | frames_to_send |
| 14 | D |
| 15 | SET |
| 16 | D |
| 17 | SET |
| 18 | Q |
| 19 | tx_symbols |
| 20 | CLR |
| 21 | n-bit S/R |
| 22 | D |
| 23 | SET |
| 24 | tx_data_out |
| 25 | Q |
| 26 | Clock |
| 27 | Q |
| 28 | CLR |
| 29 | Gate |
| 30 | UI_CLOCK |
| 31 | Q |
| 32 | CLR |
| 33 | ui_rate_pll_clk |
| 34 | 10-bit Tx S/R |



## Figure 67 — Measurement Points

- 图号: Figure 67
- 类型: 结构图
- 所属章节: Annex E
- 图片: images/fig-67.png
- PDF 页: 230
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | M-TX HS Skew |
| 2 | LINE HS Skew |
| 3 | M-RX HS Skew |
| 4 | M-TX PWM Skew |
| 5 | LINE PWM Skew |
| 6 | M-RX PWM Skew |
| 7 | SUB-LINK |
| 8 | M-PORT |
| 9 | LANE |
| 10 | LINE |
| 11 | TXDP |
| 12 | RXDP |
| 13 | M-TX |
| 14 | M-RX |
| 15 | M-TX RMMI |
| 16 | M-RX RMMI |
| 17 | TXDN |
| 18 | RXDN |
| 19 | LANE MANAGEMENT |
| 20 | LANE |
| 21 | LINE |
| 22 | TXDP |
| 23 | RXDP |
| 24 | M-TX |
| 25 | M-RX |
| 26 | M-TX RMMI |
| 27 | M-RX RMMI |
| 28 | TXDN |
| 29 | RXDN |
| 30 | LANE |
| 31 | LINE |
| 32 | TXDP |
| 33 | RXDP |
| 34 | M-TX |
| 35 | M-RX |
| 36 | M-TX RMMI |
| 37 | M-RX RMMI |
| 38 | TXDN |
| 39 | RXDN |
| 40 | TL2L_SKEW_HS_TX |
| 41 | TL2L_SKEW_HS_RX |
| 42 | TL2L_SKEW_TX_RMMI |
| 43 | TL2L_SKEW_RX_RMMI |
| 44 | TL2L_SKEW_PWM_TX |
| 45 | TL2L_SKEW_PWM_RX |



## Figure 68 — One ADAPT Sequence Before 8b10b Encoding

- 图号: Figure 68
- 类型: 时序图
- 所属章节: F.1-F.4
- 图片: images/fig-68.png
- PDF 页: 234
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-68.png` 后补写。



## Figure 69 — Symbol Encoding Within ADAPT Sequence (Before Enc. -> Data Byte)

- 图号: Figure 69
- 类型: 时序图
- 所属章节: F.1-F.4
- 图片: images/fig-69.png
- PDF 页: 234
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-69.png` 后补写。



## Figure 70 — Start and End of Serialized 8b10b Encoded ADAPT Sequence

- 图号: Figure 70
- 类型: 时序图
- 所属章节: F.1-F.4
- 图片: images/fig-70.png
- PDF 页: 234
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-70.png` 后补写。



## Figure 71 — Eye Monitor Operation

- 图号: Figure 71
- 类型: 波形图
- 所属章节: Annex G
- 图片: images/fig-71.png
- PDF 页: 235
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Other State |
| 2 | STALL |
| 3 | BURST |
| 4 | STALL |
| 5 | RCT |
| 6 | Certain values for test |
| 7 | RX_EYEMON_Timing/Voltage_Steps |
| 8 | Certain value for test |
| 9 | RX_EYEMON_Target_Test_Count |
| 10 | Cleared to zero |
| 11 | Count Active |
| 12 | Hold Count |
| 13 | Cleared to zero |
| 14 | Count Active |
| 15 | Hold Count |
| 16 | Read Attribute |



## Figure 72 — Eye Monitor Continuous Operation

- 图号: Figure 72
- 类型: 波形图
- 所属章节: Annex G
- 图片: images/fig-72.png
- PDF 页: 236
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Tsave_config_time |
| 2 | STALL |
| 3 | HS-Burst |
| 4 | STALL |
| 5 | HS-Burst |
| 6 | RCT |
| 7 | H (Enable) |
| 8 | Certain value for test |
| 9 | Certain values for test |
| 10 | RX_EYEMON_Error_Count |
| 11 | Count Active |
| 12 | Stop |
| 13 | Clear to zero |
| 14 | Stop |
| 15 | Clear to zero |
| 16 | Count Active |
| 17 | RX_EYEMON_Tested_Count |
| 18 | Stop |
| 19 | Count Active |
| 20 | Stop |
| 21 | Clear to zero |
| 22 | Count Active |
| 23 | Read Attribute |


---

## 说明

- 「图内印刷文字」来自 PDF 文本层中落在该图框内的文字行，按 (y, x) 阅读顺序排列，
  未做任何改写；重复出现且位置极近的标注只保留一次。
- 「类型」由图题关键词与图内标注形态推断，可能把结构图判成框图一类的近邻类别，
  仅作检索过滤用，不作为内容依据。
- 本文件在重新转换时**保留已有条目原文**，只追加新图；人工校对结果不会被覆盖。

---

## 说明

- 「图内印刷文字」来自 PDF 文本层中落在该图框内的文字行，按 (y, x) 阅读顺序排列，
  未做任何改写；重复出现且位置极近的标注只保留一次。
- 「类型」由图题关键词与图内标注形态推断，可能把结构图判成框图一类的近邻类别，
  仅作检索过滤用，不作为内容依据。
- 本文件在重新转换时**保留已有条目原文**，只追加新图；人工校对结果不会被覆盖。
