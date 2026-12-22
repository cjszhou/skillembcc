# UFS 规范语料总索引（拆分版）

> 本文件是 `ufs-support-expert`（拆分版入口）的规范语料路由总索引，也是当前可用规范清单的唯一可信源。**规范原文不在本入口 Skill 内**：为满足单 Skill <10MB，规范语料已按章节拆分到同级 `ufs-spec-*` Skill 的 `specs/<spec-dir>/` 中；本文件负责规范路由与分片定位。

## 拆分后的语料布局与定位

`ufs-support-expert` 为入口 Skill，假设安装于 `<skills-root>/ufs-support-expert/`：

```text
<skills-root>/
├── ufs-support-expert/          # 本入口：规则、索引、路由（无批量规范原文）
│   ├── specs/_index.md          # 本文件
│   ├── specs/_keyword-cheatsheet.md
│   └── fa_problem/_index.md
├── ufs-spec-jesd220g-p1/ ...    # 规范语料分片，各含 specs/jesd220g/
├── ufs-spec-jesd223f/
├── ufs-spec-mphy-v5/
├── ufs-spec-unipro-v18-p1/ ...
└── ufs-fa-*/                    # FA 案例分片（索引见 fa_problem/_index.md）
```

每份规范的语料目录结构（在对应分片 Skill 内）：

```text
<skills-root>/<ufs-spec-* skill>/specs/<spec-dir>/
  ├── _meta.yaml                  # 按本分片裁剪后的元数据
  ├── _document-map.md            # 全文目录（有拆分说明；实际文件以 _chunk-info.md 为准）
  ├── _chunk-info.md              # 本分片实际包含的章节/图片清单 + 其他分片
  ├── ch-<章节号>-<标题slug>.md   # 按章节边界切分的正文（表格整块保留）
  ├── images/                     # 本分片图片原件
  ├── figures.md                  # 本分片图表的结构化文本描述
  └── （分片 Skill 内另有 SKILL.md、references/、specs/_index.md、specs/_keyword-cheatsheet.md）
```

定位规则：
1. 先按本文件「规范分片 Skill 映射」找到目标规范对应分片 Skill 名；
2. 用绝对路径 `<skills-root>/<Skill>/specs/<语料子目录>/` 执行 Grep/Read（完整定位与回退规则见 `references/standards-qa.md` 第 1.0 节）；
3. 同一规范跨多个分片时，宽泛/跨章节问题必须检索所有相关分片；目标章节不在某分片时切到对应分片 Skill；
4. 实际章节文件以各分片 `specs/<spec-dir>/_chunk-info.md` 为准，不得把全文 `_document-map.md` 里的其他分片章节当成本地已有文件；
5. `ufs-spec-*` 与入口不在同一父目录时，用 Glob 匹配 `**/ufs-spec-*/specs/<spec-dir>/_chunk-info.md` 定位；找不到询问用户，不猜固定路径。

---

## 当前可用规范语料

| 序号 | 短名（路由用） | 语料子目录 | 规范文档 | 版本 | 适配 UFS 版本 | 协议栈层级 | 目录索引文件 | 状态 |
|------|---------------|---------|---------|------|--------------|-----------|-------------|------|
| 1 | `JESD220G` | `jesd220g/` | JEDEC UFS 器件协议（Universal Flash Storage） | JESD220G | UFS 4.1 | 器件协议层（UPIU、SCSI命令、Descriptor、电源管理、RPMB、WriteBooster） | `_document-map.md` | ✅ 已就绪（155 章节 / 100 图） |
| 2 | `JESD223F` | `jesd223f/` | JEDEC UFS Host Controller Interface（HCI） | JESD223F | UFS 4.1 | 主机控制器层（寄存器、UTRD/UTMRD、PRDT、MCQ、中断、Crypto） | `_document-map.md` | ✅ 已就绪（63 章节 / 31 图） |
| 3 | `UniPro` | `unipro-v1.8/` | MIPI UniPro 协议规范 | v1.8 | **UFS 3.1（版本不匹配，见下方警告）** | 链路层（L1.5 PA/L2 DL/L3 N/L4 T、DME、PACP、电源模式协商、LinkStartup） | `_document-map.md` | ✅ 已就绪（163 章节 / 151 图） |
| 4 | `M-PHY` | `mphy-v5.0/` | MIPI M-PHY 物理层规范 | v5.0 | UFS 4.1 | 物理层（HS/PWM Gear、LINE状态机、HIBERN8、8b10b编码、ADAPT均衡） | `_document-map.md` | ✅ 已就绪（85 章节 / 72 图） |

> **语料校验状态（2026-09-24）**：四份语料共 466 个章节文件全部带完整 YAML 头（`section` 字段齐备），英文原文保留、关键词可 Grep 命中，图描述覆盖率 100%（354/354）。已修复 `ch-6.3-6.4-power-supplies.md` 中导致该文件被 grep 判定为二进制的空字节。
>
> **图描述校对进度**：354 张图中 23 张已人工校对（其中状态机图 50 张 → 已校对 21 张）。**未校对的图描述只能作为【推断】/【待确认】依据**，详见「PDF 转换异常处理原则」中的图描述可靠性边界。待校对清单见 `outputs/figure-proofread-worklist.md`。

> ⚠️ **UniPro 版本不匹配（回答中必须声明）**：当前 UniPro 语料为 v1.8，对应 UFS 3.1；而本 skill 默认基于 UFS 4.1（JESD220G）回答，UFS 4.x 配套的链路层规范是 UniPro 2.0。涉及 LinkStartup、PACP 电源协商、DL 层重传等链路层行为时，**不得**把 v1.8 的行为当作 UFS 4.1 的行为陈述，必须标注【待确认】并说明语料版本限制。

> **状态为"待转换"的含义**：该规范的 PDF 尚未转换为章节化 MD 语料。此时**不得**回答该规范范围内的精确数值问题，应如实告知"该规范语料尚未就绪"。转换完成后把状态改为 ✅ 已就绪。

---

## 规范分片 Skill 映射（检索前必读）

| Skill | 规范 | 语料目录 | 分片 | 覆盖章节 | 章节数 |
|---|---|---|---|---|---|
| `ufs-spec-jesd220g-p1` | JESD220G（UFS 4.1） | `jesd220g/` | 1/3 | 1-3 – 12.4.7.2 | 101 |
| `ufs-spec-jesd220g-p2` | JESD220G（UFS 4.1） | `jesd220g/` | 2/3 | 12.4.7.3 – 12.5 | 3 |
| `ufs-spec-jesd220g-p3` | JESD220G（UFS 4.1） | `jesd220g/` | 3/3 | 13.1.1-13.1.3 – E.6.3 | 51 |
| `ufs-spec-jesd223f` | JESD223F（UFSHCI 4.1） | `jesd223f/` | 1/1 | 1-3 – Annex A | 63 |
| `ufs-spec-mphy-v5` | M-PHY（v5.0） | `mphy-v5.0/` | 1/1 | 1 – Annex G | 85 |
| `ufs-spec-unipro-v18-p1` | UniPro（v1.8） | `unipro-v1.8/` | 1/3 | 1 – 8.14.3 | 105 |
| `ufs-spec-unipro-v18-p2` | UniPro（v1.8） | `unipro-v1.8/` | 2/3 | 8.14.4 – D.1.1 | 38 |
| `ufs-spec-unipro-v18-p3` | UniPro（v1.8） | `unipro-v1.8/` | 3/3 | D.1.2 – Annex F-G | 20 |

> 版本警告与语料校验状态仍以下文「当前可用规范语料」下的说明为准（尤其 UniPro v1.8 与 UFS 4.1 不匹配的声明）。

## 按问题主题选择语料（路由规则）

> "首选/次选"列填的是上方表格中的**规范短名**；据此先按「规范分片 Skill 映射」找到对应 `ufs-spec-*` Skill，再在其 `specs/<语料子目录>/` 下执行 Grep（绝对路径按 `references/standards-qa.md` 第 1.0 节拼出，勿用相对路径）。

| 问题涉及主题 | 首选语料 | 次选/关联语料 | 典型英文检索关键词 |
|-------------|---------|--------------|-------------------|
| UPIU 格式与字段、Transaction Type、Task Tag | JESD220G | JESD223F（主机侧处理） | `UPIU`, `Transaction Type`, `Task Tag`, `COMMAND UPIU`, `RESPONSE UPIU`, `DATA IN`, `DATA OUT`, `RTT UPIU` |
| SCSI 命令（READ/WRITE/INQUIRY/READ CAPACITY/START STOP UNIT 等） | JESD220G | JESD223F（命令下发） | `SCSI Command`, `READ(10)`, `WRITE(16)`, `START STOP UNIT`, `INQUIRY`, `REQUEST SENSE`, `Sense Key`, `ASC`, `ASCQ` |
| Descriptor/Attribute/Flag 查询与配置 | JESD220G | JESD223F（UIC命令） | `Descriptor`, `Attribute`, `Flag`, `Query Request`, `IDN`, `bDeviceDescriptor`, `wManufacturerID`, `bCurrentPowerMode` |
| RPMB 安全分区操作 | JESD220G | - | `RPMB`, `Authenticated Data Write`, `Write Counter`, `MAC`, `RPMB Purge` |
| WriteBooster 写缓存 | JESD220G | - | `WriteBooster`, `fWriteBoosterEn`, `WriteBooster Buffer`, `Flush` |
| 电源模式（Active/Idle/Sleep/DeepSleep/PowerDown） | JESD220G | UniPro（链路电源）、M-PHY（物理状态） | `Power Mode`, `bCurrentPowerMode`, `START STOP UNIT`, `Sleep`, `DeepSleep`, `PowerDown` |
| Boot 启动流程 | JESD220G | JESD223F | `Boot`, `Boot LU`, `bBootLunEn`, `Well Known LU` |
| 主机控制器寄存器地图与配置 | JESD223F | - | `Register Map`, `CAP`, `HCE`, `IS`, `IE`, `HCS`, `UTRLBA`, `UTMRLBA` |
| UTRD/UTMRD 数据结构、PRDT 散列表 | JESD223F | JESD220G（UPIU） | `UTRD`, `UTP Transfer Request Descriptor`, `PRDT`, `Physical Region Description Table`, `OCS`, `Overall Command Status` |
| 门铃操作（Legacy 单队列模式） | JESD223F | - | `UTRLDBR`, `Doorbell`, `UTRLCLR`, `UTRLRSR`, `UTRLCNR` |
| MCQ 多循环队列（UFS 4.0+） | JESD223F | - | `MCQ`, `Multi-Circular Queue`, `Submission Queue`, `Completion Queue`, `SQHP`, `SQTP`, `CQHP`, `CQTP` |
| 中断处理与状态 | JESD223F | - | `IS`, `Interrupt Status`, `IE`, `Interrupt Enable`, `UTRL`, `UTMRL`, `UIC`, `DEVL`, `Crypto` |
| Inline Crypto 加密引擎 | JESD223F | - | `Crypto`, `CCAP`, `CRYPTOCFG`, `AES-XTS`, `PRDT Key` |
| UIC 命令（DME_GET/SET/LINKSTARTUP 等） | JESD223F | UniPro（属性定义） | `UICCMD`, `DME_GET`, `DME_SET`, `DME_LINKSTARTUP`, `DME_HIBERNATE_ENTER`, `DME_POWERMODE` |
| 主机控制器初始化流程 | JESD223F | UniPro、M-PHY | `Host Controller Initialization`, `HCE Enable`, `Set Base Address`, `Enable Interrupts` |
| UniPro 链路建立（LinkStartup） | UniPro | JESD223F（主机侧触发）、M-PHY | `DME_LINKSTARTUP`, `Link Startup`, `Phases`, `Capability Exchange` |
| UniPro 电源模式切换（PACP协商） | UniPro | JESD220G（器件电源模式）、M-PHY | `PACP_PWR_req`, `PACP_PWR_cnf`, `PA_PWRMode`, `Power Mode Change`, `Fast_Mode`, `Slow_Mode`, `Hibernate_Mode` |
| UniPro 各层属性（PA_/DL_/N_/T_/DME_） | UniPro | JESD223F（DME访问） | `PA_`, `DL_`, `N_`, `T_`, `DME_`, `Attribute`, `MIB` |
| UniPro 重传与流控（AFC/NAC） | UniPro | - | `AFC`, `NAC`, `Replay`, `Flow Control`, `Sequence Number`, `Ack`, `Timeout` |
| UniPro CPort 与 TC（Traffic Class） | UniPro | - | `CPort`, `TC0`, `TC1`, `T_PDU`, `Segment`, `Connection` |
| UniPro Hibernate 进出流程 | UniPro | M-PHY（HIBERN8状态） | `Hibernate`, `DME_HIBERNATE_ENTER`, `DME_HIBERNATE_EXIT`, `Pre-Hibernate` |
| UniPro EndPointReset/Reset | UniPro | JESD223F | `DME_RESET`, `DME_ENDPOINTRESET`, `Endpoint Reset`, `Cold Reset`, `Warm Reset` |
| M-PHY Gear 速率配置（HS-G/PWM-G） | M-PHY | UniPro（PACP协商） | `HS-Gear`, `PWM-Gear`, `Rate A`, `Rate B`, `HS-G1`, `HS-G5`, `PWM-G0`, `PWM-G7` |
| M-PHY LINE 状态机（STALL/SLEEP/HIBERN8/BURST） | M-PHY | UniPro | `LINE State`, `STALL`, `SLEEP`, `HIBERN8`, `BURST`, `DISABLED`, `UNPOWERED`, `SAVE`, `PREPARE`, `SYNC` |
| M-PHY BURST 时序（SYNC/PREPARE/PAYLOAD） | M-PHY | - | `PREPARE for BURST`, `SYNC`, `ADAPT`, `PAYLOAD`, `Burst Closure`, `Skip Symbol` |
| M-PHY ADAPT 均衡训练（HS-G4+） | M-PHY | UniPro | `ADAPT`, `Equalizer`, `TX Equalization`, `RX Adaptation` |
| M-PHY 8b10b 编码与控制符号 | M-PHY | - | `8b10b`, `Running Disparity`, `Control Symbol`, `Data Symbol`, `SYNC Pattern`, `DIF-N`, `DIF-Z` |
| M-PHY LCC（Line Control Command）配置 | M-PHY | - | `LCC`, `LINE-CFG`, `LINE-INIT`, `LINE-RESET`, `RCT` |
| 跨层问题（如"WRITE命令完整路径"） | 多语料组合：JESD223F→JESD220G→UniPro→M-PHY | - | 根据子问题选择关键词 |
| UFS 3.1 与 4.x 版本差异 | JESD220G（Annex E） | - | `Version Differences`, `Annex E`, `UFS 3.1`, `UFS 4.0`, `UFS 4.1`, `HPB` |

---

## 未纳入但计划支持的规范（预留扩展位）

| 规范名称 | 规范文档 | 版本 | 适配UFS版本 | 主要内容 | 状态 |
|---------|---------|------|------------|---------|------|
| JESD220-3A | HPB（Host Performance Booster）扩展规范 | JESD220-3A | UFS 3.1 | HPB读缓存机制 | ⏳ 未纳入 |
| JESD220F | JEDEC UFS 器件协议 | JESD220F | UFS 4.0 | UFS 4.0基准版本（MCQ/HS-G5配套） | ⏳ 未纳入 |
| JESD220E | JEDEC UFS 器件协议 | JESD220E | UFS 3.1 | UFS 3.1基准版本（WriteBooster/DeepSleep） | ⏳ 未纳入 |
| MIPI UniPro 2.0 | MIPI UniPro 协议规范 | v2.0 | **UFS 4.x** | UFS 4.x 配套链路层（当前 v1.8 语料的正确替代） | ⏳ 未纳入（优先级最高） |
| MIPI M-PHY v4.1 | MIPI M-PHY 物理层规范 | v4.1 | UFS 3.1 | UFS 3.1配套物理层 | ⏳ 未纳入 |

> 注意：对于尚未纳入的规范，如果用户问题明确涉及这些层面，应如实告知"该规范语料尚未纳入，当前仅能基于已就绪的语料回答"，不得凭模型记忆编造其中的具体寄存器字段、属性 ID 或时序参数数值。**HPB 相关问题尤其注意**：HPB 定义在独立扩展 JESD220-3A 中，当前语料完全不覆盖，任何 HPB 的 region/subregion 配置属性、取值范围都必须标注【待确认】。

---

## 检索关键词速查表索引

高频关键词与章节定位详见 `_keyword-cheatsheet.md`。
