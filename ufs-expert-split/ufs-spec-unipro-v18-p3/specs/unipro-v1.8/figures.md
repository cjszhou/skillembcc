# UniPro — 图表结构化描述（分片 3/3：ufs-spec-unipro-v18-p3）

> 拆分说明：本文件仅包含本分片所含图片对应的图表描述（8/151 张）；其他图表位于同规范的其他分片 Skill。

本文件把 PDF 中的图（矢量图/位图）转成可检索的结构化文本。图片本身对文本检索不可见，
状态机、时序图、流程图里的知识只有落到这里才进入语料。

**生成方式**：每条描述由「图题 + 图框内的印刷文字（PDF 文本层按阅读顺序提取）+ 所属章节」
程序化合成。图内文字是逐字转录、无损的；但**箭头方向、分支条件、时序先后无法从文本层
取得**，因此每条都标注 `未校对`，其转换/流向语义在 `ufs-support-expert` 中只会作为
【推断】/【待确认】输出，除非正文有对应的状态转换表或时序表印证（有表以表为准）。


## Figure 144 — Transmitter Data Transfer Example for Multiplexed CPort Signal Interface

- 图号: Figure 144
- 类型: 结构图
- 所属章节: D.1.2
- 图片: images/fig-144.png
- PDF 页: 368
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_tx_valid |
| 3 | t_tx_accept |
| 4 | t_tx_cportid[C:0] |
| 5 | t_tx_data[31:24] |
| 6 | D0 |
| 7 | D4 |
| 8 | D8 |
| 9 | ... |
| 10 | Dn-6 |
| 11 | Dn-2 |
| 12 | D0 |
| 13 | D4 |
| 14 | D8 |
| 15 | t_tx_data[23:16] |
| 16 | D1 |
| 17 | D5 |
| 18 | D9 |
| 19 | ... |
| 20 | Dn-5 |
| 21 | Dn-1 |
| 22 | D1 |
| 23 | D5 |
| 24 | D9 |
| 25 | t_tx_data[15:8] |
| 26 | D2 |
| 27 | D6 |
| 28 | D10 |
| 29 | ... |
| 30 | Dn-4 |
| 31 | Dn |
| 32 | D2 |
| 33 | D6 |
| 34 | D10 |
| 35 | t_tx_data[7:0] |
| 36 | D3 |
| 37 | D7 |
| 38 | D11 |
| 39 | ... |
| 40 | Dn-3 |
| 41 | X |
| 42 | D3 |
| 43 | D7 |
| 44 | D11 |
| 45 | t_tx_byte_en[3:0] |
| 46 | 0b1111 |
| 47 | 0b1110 |
| 48 | 0b1111 |
| 49 | t_tx_result[2:0] |
| 50 | SUCCESS |
| 51 | t_tx_eof |
| 52 | t_tx_eom |
| 53 | Cycle |
| 54 | ... |
| 55 | Cycle 1 |
| 56 | Cycle 2 |
| 57 | Cycle 3 |
| 58 | N-1 |
| 59 | N |
| 60 | N+1 |
| 61 | N+2 |
| 62 | N+3 |
| 63 | N+4 |



## Figure 145 — Transmission of a Message as Multiple Fragments

- 图号: Figure 145
- 类型: 时序图
- 所属章节: D.1.2
- 图片: images/fig-145.png
- PDF 页: 369
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_tx_valid |
| 3 | t_tx_accept |
| 4 | t_tx_cportid[C:0] |
| 5 | t_tx_data[31:24] |
| 6 | D0 |
| 7 | D4 |
| 8 | D8 |
| 9 | ... |
| 10 | Dfn-7 |
| 11 | Dfn-3 |
| 12 | Dfn+D0 |
| 13 | Dfn+D4 |
| 14 | Dfn+D8 |
| 15 | ... |
| 16 | Dmn-6 |
| 17 | Dmn-2 |
| 18 | t_tx_data[23:16] |
| 19 | D1 |
| 20 | D5 |
| 21 | D9 |
| 22 | ... |
| 23 | Dfn-6 |
| 24 | Dfn-2 |
| 25 | Dfn+D1 |
| 26 | Dfn+D5 |
| 27 | Dfn+D9 |
| 28 | ... |
| 29 | Dmn-5 |
| 30 | Dmn-1 |
| 31 | t_tx_data[15:8] |
| 32 | D2 |
| 33 | D6 |
| 34 | D10 |
| 35 | ... |
| 36 | Dfn-5 |
| 37 | Dfn-1 |
| 38 | Dfn+D2 |
| 39 | Dfn+D6 |
| 40 | Dfn+D10 |
| 41 | ... |
| 42 | Dmn-4 |
| 43 | Dmn |
| 44 | t_tx_data[7:0] |
| 45 | D3 |
| 46 | D7 |
| 47 | D11 |
| 48 | ... |
| 49 | X |
| 50 | Dfn-4 |
| 51 | Dfn |
| 52 | Dfn+D3 |
| 53 | Dfn+D7 |
| 54 | Dfn+D11 |
| 55 | ... |
| 56 | Dmn-3 |
| 57 | t_tx_byte_en[3:0] |
| 58 | 0b1111 |
| 59 | 0b1110 |
| 60 | t_tx_result[2:0] |
| 61 | SUCCESS |
| 62 | t_tx_eof |
| 63 | t_tx_eom |
| 64 | Cycle |
| 65 | ... |
| 66 | Cycle 1 |
| 67 | Cycle 2 |
| 68 | Cycle 3 |
| 69 | f(last) |
| 70 | f(last+1) |
| 71 | m(last) |
| 72 | Message Fragment 1 |
| 73 | Message Fragment 2 |



## Figure 146 — Receiver Data Transfer Example

- 图号: Figure 146
- 类型: 结构图
- 所属章节: D.1.2
- 图片: images/fig-146.png
- PDF 页: 370
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_rx_valid |
| 3 | t_rx_accept |
| 4 | t_rx_cportid[C:0] |
| 5 | t_rx_data[31:24] |
| 6 | D0 |
| 7 | D4 |
| 8 | D8 |
| 9 | ... |
| 10 | Dn-5 |
| 11 | Dn-1 |
| 12 | D0 |
| 13 | D4 |
| 14 | ... |
| 15 | t_rx_data[23:16] |
| 16 | D1 |
| 17 | D5 |
| 18 | D9 |
| 19 | ... |
| 20 | Dn-4 |
| 21 | Dn |
| 22 | D1 |
| 23 | D5 |
| 24 | ... |
| 25 | t_rx_data[15:8] |
| 26 | D2 |
| 27 | D6 |
| 28 | D10 |
| 29 | ... |
| 30 | Dn-3 |
| 31 | X |
| 32 | D2 |
| 33 | D6 |
| 34 | ... |
| 35 | t_rx_data[7:0] |
| 36 | D3 |
| 37 | D7 |
| 38 | D11 |
| 39 | ... |
| 40 | Dn-2 |
| 41 | X |
| 42 | D3 |
| 43 | D7 |
| 44 | ... |
| 45 | t_rx_byte_en[3:0] |
| 46 | 0b1111 |
| 47 | 0b1100 |
| 48 | t_rx_fragment_status |
| 49 | FRAGMENT_CORRECT |
| 50 | FRAGMENT_CORRUPT |
| 51 | t_rx_eof |
| 52 | t_rx_eom |
| 53 | t_rx_som |
| 54 | Cycle |
| 55 | ... |
| 56 | Cycle 1 |
| 57 | Cycle 2 |
| 58 | Cycle 3 |
| 59 | Cycle 4 |
| 60 | N-1 |
| 61 | N |
| 62 | N+1 |
| 63 | N+2 |
| 64 | N+3 |



## Figure 147 — Flow Control Credit Transfer Example

- 图号: Figure 147
- 类型: 流程图
- 所属章节: D.1.2
- 图片: images/fig-147.png
- PDF 页: 371
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_fc_valid |
| 3 | t_fc_accept |
| 4 | t_fc_cportid[C:0] |
| 5 | X |
| 6 | t_fc_credits[F:0] |
| 7 | C0 |
| 8 | X |
| 9 | C1 |
| 10 | C2 |
| 11 | X |
| 12 | t_fc_credits_accepted[F:0] |
| 13 | X |
| 14 | C0 |
| 15 | X |
| 16 | C1 |
| 17 | C2 |
| 18 | X |
| 19 | t_fc_result |
| 20 | X |
| 21 | SUCCESS |
| 22 | SUCCESS SUCCESS |
| 23 | Cycle 1 |
| 24 | Cycle 2 |
| 25 | Cycle 3 |
| 26 | Cycle 4 |
| 27 | Cycle 5 |
| 28 | Cycle 6 Cycle 7 Cycle 8 |



## Figure 148 — Top Level Non-multiplexed CPort Signal Interface Diagram

- 图号: Figure 148
- 类型: 结构图
- 所属章节: D.2
- 图片: images/fig-148.png
- PDF 页: 372
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Application Layer |
| 2 | Application |
| 3 | Transport Layer (L4) |
| 4 | CPort Signal Interface |



## Figure 149 — Non-Multiplexed CPort Signal Interface Example

- 图号: Figure 149
- 类型: 结构图
- 所属章节: D.2.1
- 图片: images/fig-149.png
- PDF 页: 373
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | L4 |
| 2 | Global |
| 3 | t_clk |
| 4 | t_tx_valid |
| 5 | t_tx_accept |
| 6 | t_tx_data[(8*N-1):0] |
| 7 | T_CO_DATA.req |
| 8 | t_tx_byte_en[(N-1):0] |
| 9 | t_tx_result[2:0] |
| 10 | t_tx_eof |
| 11 | t_tx_eom |
| 12 | t_rx_valid |
| 13 | t_rx_accept |
| 14 | Application |
| 15 | t_rx_data[(8*N-1):0] |
| 16 | t_rx_byte_en[(N-1):0] |
| 17 | T_CO_DATA.ind |
| 18 | t_rx_fragment_status[2:0] |
| 19 | t_rx_som |
| 20 | t_rx_eom |
| 21 | t_rx_eof |
| 22 | t_fc_valid |
| 23 | t_fc_accept |
| 24 | T_CO_FLOWCONTROL.req |
| 25 | t_fc_credits[F:0] |
| 26 | t_fc_credits_accepted[F:0] |
| 27 | t_fc_req_result[2:0] |



## Figure 150 — Example of Data Transmitted Simultaneously From Two CPorts

- 图号: Figure 150
- 类型: 结构图
- 所属章节: D.2.2
- 图片: images/fig-150.png
- PDF 页: 378
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_tx_valid(1) |
| 3 | t_tx_accept(1) |
| 4 | t_tx_data[31:24](1) |
| 5 | A0 |
| 6 | A4 |
| 7 | A8 |
| 8 | A12 |
| 9 | A16 |
| 10 | A20 |
| 11 | A24 |
| 12 | t_tx_data[7:0](1) |
| 13 | A3 |
| 14 | A7 |
| 15 | A11 |
| 16 | A15 |
| 17 | A19 |
| 18 | A23 |
| 19 | A27 |
| 20 | t_tx_result[2:0](1) |
| 21 | SUCCESS |
| 22 | t_tx_eof(1) |
| 23 | t_tx_valid(2) |
| 24 | t_tx_accept(2) |
| 25 | t_tx_data[31:24](2) |
| 26 | B0 |
| 27 | B4 |
| 28 | B8 |
| 29 | B12 |
| 30 | B3 |
| 31 | B7 |
| 32 | B11 |
| 33 | B15 |
| 34 | t_tx_data[7:0](2) |
| 35 | t_tx_result[2:0](2) |
| 36 | SUCCESS |
| 37 | t_tx_eof(2) |



## Figure 151 — Example of Data Transmitted from One CPort at a Time

- 图号: Figure 151
- 类型: 结构图
- 所属章节: D.2.2
- 图片: images/fig-151.png
- PDF 页: 379
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_tx_valid(1) |
| 3 | t_tx_accept(1) |
| 4 | t_tx_data[31:24](1) |
| 5 | A0 |
| 6 | A4 |
| 7 | A8 |
| 8 | A12 |
| 9 | t_tx_data[7:0](1) |
| 10 | A3 |
| 11 | A7 |
| 12 | A11 |
| 13 | A15 |
| 14 | t_tx_result[2:0](1) |
| 15 | SUCCESS |
| 16 | t_tx_eof(1) |
| 17 | t_tx_valid(2) |
| 18 | t_tx_accept(2) |
| 19 | t_tx_data[31:24](2) |
| 20 | B0 |
| 21 | B4 |
| 22 | B8 |
| 23 | B12 |
| 24 | t_tx_data[7:0](2) |
| 25 | B3 |
| 26 | B7 |
| 27 | B11 |
| 28 | B15 |
| 29 | t_tx_result[2:0](2) |
| 30 | SUCCESS |
| 31 | t_tx_eof(2) |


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
