# FA-2026-014 假设与排除项

说明：状态取值限定为 `未评估` / `弱支持` / `候选` / `已排除` / `已验证`。报告中的「疑似」「可能」「分析认为」一律落入 `候选` 或 `弱支持`。「已验证」需同时满足直接证据/可重复实验、解释主要失效现象、关键替代假设已排除、修复或对照实验使问题消失且有验证记录四条，本案例不满足第 4 条（报告未提供修复后复测记录）。

| Hypothesis ID | 假设 | 支持证据 | 反证/排除证据 | 未完成验证 | 当前状态 |
|---|---|---|---|---|---|
| H01 | （报告主张）FW 因 PSA protection mode 被触发而不进入 background operation；当 WB available size 用尽时，即使 hibernate mode 已开启也无法 flush，导致 WriteBooster 写性能掉速 | E003（PDF p3 根因第 1、2 条）、E002（fail 颗粒 `bAvailableWBBufSize` 最高只能到 0x01，说明 WB buffer 未被释放/刷新）、E004（PSA pre-soldering/loading complete 下 F/W 保留数据在 SLC 并跳过 background operation）、E007（write booster 启用时 device 会强制禁用 PSA，两机制冲突） | 无（报告未提出反证；亦未提供排除该链路的实验） | 修复后 FW 的复测/验证记录（报告未提供）；`bAvailableWBBufSize` 的原始寄存器 dump 与时间曲线；性能量化数据（掉速前后 MB/s） | 候选 |
| H02 | （报告主张）FW 用于判断 device 是否 POR 或 HW reset 的 global variable（A）在 LV2 resume 时被清除，使 A 为 False，从而 PSA state 在 H8 in/out 之后无法切换为 soldered | E006（PDF p6 完整描述 A/B 逻辑与 LV2 resume 清变量的行为）、E003（host 在 power cycle 后、首笔写命令前发送 enter hibernate，SMI FW 策略不会把 PSA state 改为 soldered） | 无（报告未提供 FW 变量实测或日志） | FW global variable 的实测/日志证据；H8 in/out 与 LV2 resume 时序记录；修改后 FW 的复测记录 | 候选 |
| H03 | 失效样品的 PSA state 停留在 soldered(0x3)，按 spec 定义该状态下不能更改任何属性，导致 host 无法清除 Temporary Disable 并复位 PSA 流程，PSA 与 WB 的冲突无法解除 | E005（PDF p5 明确写出失效样品 PSA state 为 soldered(0x3) 且该状态不能更改任何属性）、E004（Soldered(0x3) 的定义为 device 已完成 post-soldering 并清除 PSA state） | 无 | 失效样品 PSA state 的寄存器读取记录与读取方法（报告未附证据）；spec 条款出处（报告仅称「according by spec. definition」，未引用具体条款） | 候选 |
| H04 | PSA 与 WriteBooster 两个机制的冲突（PSA 未进入 soldered 时 WB flush 被跳过）是掉速的直接机制 | E003（WB available size 用尽后无法 flush）、E007（write booster 启用时强制禁用 PSA，因两机制冲突）、E008（Write booster flush 机制不应因 PSA 而被跳过） | 无 | WB flush 被跳过的 FW 路径实测证据；启用/禁用 WriteBooster 的对照实验 | 候选 |
| H05 | host 侧行为（新的 power cycle 后、首笔写命令之前发送 enter hibernate；或在 PSA 置为 loading complete 之后、soldering 之前执行其他操作）是触发本失效的必要条件 | E003（PDF p3 根因第 3 条描述 host 行为与 SMI FW 策略）、E006（H8 in/out → LV2 → 清除 global variable）、E008（Host 应避免在 loading complete 之后、soldering 之前执行其他操作） | 无 | host 侧 enter/exit H8 时序记录与 PSA 配置流程文档；不发送 enter hibernate 的对照测试 | 候选 |
| H06 | 失效可由 host 按正常流程「清除 Temporary Disable 并重新走 PSA 流程」解决 | 无 | E005：失效样品的 PSA state 处于 soldered(0x3)，按 spec 定义该状态下不能更改任何属性，因此 Temporary Disable 的正常清除路径对本次失效样品不适用 | 无（报告已说明该路径对失效样品不适用） | 已排除（仅限「PSA state 已处于 soldered(0x3)」的失效样品；不能外推为其他状态下的样品也不适用） |
| H07 | 硬件/物理因素（BiCS5 SDP/DDP 颗粒或 SM2754B 控制器本体缺陷导致 WB buffer 不可用） | 无 | 无（本报告未做 X-ray / SAM / Decap / 器件级电性分析，无相关证据） | 器件级物理分析与器件级复测；报告亦未提供器件级失效定位 | 未评估 |

## 备注

- H01~H05 是本案例的候选方向，均以报告作者的根因描述、PSA 状态定义表（p4）与 FW 逻辑说明（p6）为支持，但缺少修复后复测记录与寄存器级实测证据，因此不能升级为 `已验证`。
- H06 的「已排除」严格限定在「失效样品 PSA state 已为 soldered(0x3)」这一前提内，不能外推为「任何情况下 host 都无法清除 Temporary Disable」。
- H07 报告未涉及，属尚未验证的部分，不能因报告未提及而视为已排除。
- 报告 PDF p5「失效样品 PSA state 处于 soldered(0x3)」与 PDF p2「读取寄存器发现 `bAvailableWBBufSize` 最高只能到 0x01」均为文字陈述，报告未附原始寄存器 dump/截图，属【分析推断】而非可复现的实测记录。
- 本案例 `case_status` 为 `root-cause-candidate`，`root_cause_status` 为 `candidate`。