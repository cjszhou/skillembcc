# FA-2026-013 假设与排除项

说明：状态取值限定为 `未评估` / `弱支持` / `候选` / `已排除` / `已验证`。报告中的「疑似」「可能」「分析认为」一律落入 `候选` 或 `弱支持`。「已验证」需同时满足直接证据/可重复实验、解释主要失效现象、关键替代假设已排除、修复或对照实验使问题消失且有验证记录四条，本案例不满足第 4 条（报告未提供修复后复测记录）。

| Hypothesis ID | 假设 | 支持证据 | 反证/排除证据 | 未完成验证 | 当前状态 |
|---|---|---|---|---|---|
| H01 | （报告主张）CTL 在等待 4KB 读完成后未复位 task index（CTL usage）就执行其他 FW 操作，导致 SRAM 上的 L2P table 信息被 CTL 操作覆盖，FTL 用异常 L2P 值读数据造成地址越界，表现为 Read Stuck | E006（PDF p6 明确写出 FW bug 与覆盖链路）、E007（PDF p7 失效流程图在「Go to Other FW operation」处标注「L2P table is overwritten in this step」）、E004（PDF p4 失效表现为读到错误数据并更新 table SRAM，FW 发现地址越界进 error protection）、E005（失效条件与 CTL 等待 4KB 读的时序一致） | 无（报告未提出反证；亦未提供任何排除该链路的实验） | 修复后 FW 的复测/验证记录（报告未提供）；失效时刻 task index（CTL usage）状态与 table SRAM 内容的寄存器/SRAM dump 实测证据；Fail 概率与复现率 | 候选 |
| H02 | （报告主张）本失效是先前解决方案的副作用：为修复「FTL call COM_R return FAIL during QR4K」而修改了 CTL read operation 的 FW 规则以提升 FW 用法兼容性，该规则修改引入了本失效路径 | E004（PDF p4 明确写「This is the side effect of solution」并列出两项修改内容）、E003（PDF p3 给出原始规则：FW 不得在 enhanced CTL read 之下使用 normal CTL read，否则直接从 CTL function 返回 read fail） | 无（报告未提供规则修改前后的对照实验，也未提供引入该修改的 FW 版本范围） | 规则修改对应的 FW 版本引入时间点与受影响版本范围；修改前后的对照实验（相同 PVL 流程）；原始规则下该场景的行为实测 | 候选 |
| H03 | PMC（Power mode change）在两笔连续 4KB 读之间下发，是触发本失效的必要条件（无 PMC 则不复现） | E005（失效条件明确包含 host 在两笔读命令之间下发 PMC）、E006（CTL 因 PMC change 需要等待 4KB 读完成）、E007（流程图中「PMC Change」以箭头指向「Wait 4K Read」节点） | 无 | 去掉 PMC 的对照测试记录；PMC 下发时机（相对 4KB 读）的精确时序与 PA 抓包 | 候选 |
| H04 | 失效由「原始 CTL read 规则的防护行为」引起，即 FW 在 enhanced CTL read 之下调用 normal CTL read 时直接返回 read fail | 无 | E003 + E004：原规则下该情形会直接从 CTL function 返回 read fail，而 PDF p4 说明该规则已被修改（Modify the FW rule of CTL read operation），且实际失效表现为「读到错误数据并更新 table SRAM」而非直接 read fail | 无（报告已说明规则被修改，该分支不再适用） | 已排除（仅限报告所述「规则已被修改」这一前提；若版本未经该修改，则原规则行为仍适用） |
| H05 | 硬件/物理因素（BiCS5 4-Plane DDP 128GB 颗粒、封装、SRAM 或主控物理缺陷）导致读回数据错误与 Read Stuck | 无 | 无（本报告未做 X-ray / SAM / Decap / 器件级电性分析，无相关证据） | 器件级物理分析（X-ray、SAM、Decap）与 fail sample 器件级复测；报告亦未提供器件级失效定位 | 未评估 |
| H06 | host 侧（品牌商C10c 平台 OS/驱动）或 PVL 测试脚本自身缺陷导致 Read Stuck | 无（报告将 host 行为列为失效触发条件，而非缺陷） | 无（报告未单独验证或排除 host 侧因素） | host 侧日志/PA 抓包；同一样品在其他平台或脚本下的对照测试；PVL 测试脚本版本与实现复核 | 未评估 |

## 备注

- H01 与 H02 是本案例的候选方向，二者均以报告作者的根因描述与设计层流程图（p7/p8 对照）为支持，但缺少修复后复测记录，且缺少失效时刻的 task index / table SRAM 实测证据，因此不能升级为 `已验证`。
- H04 的「已排除」严格限定在「报告所述 FW 规则已被修改」这一前提内；不能外推为「任何版本都不会出现直接 read fail」。
- H05、H06 报告未涉及，属尚未验证的部分，不能因报告未提及而视为已排除。
- 报告 PDF p7/p8 为设计层流程图对照，不是实测波形或日志；其证明力限于「失效路径与通过路径的设计差异」。
- 本案例 `case_status` 为 `root-cause-candidate`，`root_cause_status` 为 `candidate`。