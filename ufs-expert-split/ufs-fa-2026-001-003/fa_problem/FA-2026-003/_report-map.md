# FA-2026-003 报告地图

本案例有两个来源文件，均为 WPS 演示导出的 PPT 型 PDF，关键数据（拷贝速度曲线、CDM 数据表、FW 流程）全部内嵌为图片，文字层仅覆盖标题与说明文字。

> 原始 PDF 文件名按 `CASE_REGISTRY.md` 第 3 节模板要求保留，仅用于回查定位；正文中的公司与人员均已替换为角色别名（模组厂A / 品牌商A / 代工厂A / 竞品厂商A / 竞品厂商B）。

- **src1** = `downloads/LCFC拷贝大文件掉速问题整理.pdf`（共 8 页，代工厂A 整理，Updated 2023/9/26）
- **src2** = `downloads/S390-RPL-Win11_unstable performance when copying large files 20231018---升级CS5.pdf`（共 12 页，2023/10/18）

---

## 来源一：`LCFC拷贝大文件掉速问题整理.pdf`（共 8 页）

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 拷贝大文件问题测试报告（封面） | 无分析内容 | — | 标题页；Updated Date: 2023/9/26，嵌入式开发部 | — |
| 2 | 背景 | 背景 / 复现步骤 / 测试数据 | 模组厂A UFS、品牌商A | 剩余 49.1G 容量时 copy3G 由约 2.4GB/s 陡降至几十 MB/s 并保持；copy20G 在 150MB/s~40MB/s 振荡；品牌商A 规范「要求不能有明显波动」；模组厂A copy 20G 耗时约 120s、其他家约 100s；测试步骤为可用空间剩 49.1G 时从桌面 copy 大文件到 C 盘，OS 22H2 22621.2215；截图显示 copy3G 瞬时 75.8 MB/s | case.md、evidence-index.md（E001/E002/E018） |
| 3 | 背景（竞品对照） | 测试数据 | 竞品厂商A | 客户反馈竞品拷贝性能稳定：COPY 3G 稳定在 190MB/s、COPY 20G 无明显波动；截图分别为 191 MB/秒 与 204 MB/秒 | evidence-index.md（E003/E019） |
| 4 | 内部复现（Alder Lake） | 测试数据 | S380 ADL / 模组厂A / 竞品厂商B | 内部有 S380 2 台 Alder Lake、4 台 Raptor Lake，另取得 1 台客户 S390 Raptor Lake（客户当前 EVT 版本，系统 2215）；ADL 平台拷贝 10G 文件较平稳，模组厂A 132 MB/s、竞品厂商B 159 MB/s | evidence-index.md（E004/E020） |
| 5 | 内部复现（Raptor Lake） | 测试数据 | S380 RPL 竞品厂商A / S390 RPL 模组厂A | Raptor Lake 平台可复现波动问题，竞品厂商A 波动较模组厂A 好一些；截图 S380 RPL 竞品厂商A 218 MB/s、S390 RPL 模组厂A 瞬时 0.97 MB/s | evidence-index.md（E005/E021） |
| 6 | 初步原因分析 | 假设 / 验证结果 | 模组厂A FW 读写策略 | desktop copy 到 C 盘为同时写同时读；copy 弹窗显示的是读性能；当前 FW 读优先，host buffer 满后 FW 处理写命令而不处理读，此时性能较差；需做读写平衡（read 几笔后再 write，交替可能增加开销）；调整 read/write 平衡的 TFW 测试结果显示 模组厂A copy 20G 波动明显改善（瞬时 216 MB/s） | case.md、analysis/hypotheses.md、conclusion.md、evidence-index.md（E006/E007/E022） |
| 7 | 下一步计划 | 纠正措施 | SMI | 请 SMI 出 read write 平衡 TFW，内部优先验证性能 | conclusion.md、evidence-index.md（E008） |
| 8 | End / Thank you | 无分析内容 | — | 结束页 | — |

> 说明：src1 每页页脚为「N/12」，而 PDF 仅 8 页，原演示文稿第 8-11 页未包含在本次导出中，是否存在其他分析页【待确认】。

---

## 来源二：`S390-RPL-Win11_unstable performance when copying large files 20231018---升级CS5.pdf`（共 12 页）

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | S390-RPL Win11 unstable performance when copying large files（封面） | 无分析内容 | — | 标题页 | — |
| 2 | 目录 | 无分析内容 | — | 1. 问题描述 2. 问题分析 3. 总结&解决方案 | — |
| 3 | 问题描述（客户 / 平台 / 芯片信息） | 背景 | 品牌商A & 代工厂A、RUGMGKH128DBB | 2023/9/14 代工厂A 反馈：S390-RPL Win11 平台 EVT 阶段使用 模组厂A 128GB UFS（RUGMGKH128DBB）将桌面大文件拷贝到 C 盘时性能不稳定、存在波动；Fail Rate 100%；Platform S390 / Chipset Intel Raptor Lake / CPU Core™ i3-1315U / OS Win11-22H2 22621.2215 / BIOS、Others 为「/」；Device RUGMGKH128DBB、Density 128GB、FW G1 | case.md、evidence-index.md（E009/E023） |
| 4 | 问题描述（测试 Flow） | 复现步骤 | 模组厂A UFS | 测试 Flow：开机后将电脑桌面上的大文件拷贝到 C 盘目录下，观察性能变化，存在明显波动，波动范围 200MB/s 到 70MB/s 左右；截图为 模组厂A 拷贝 20GB 文件，95% complete 时 Speed 97.2 MB/s，波形呈周期性锯齿下陷 | evidence-index.md（E010/E024） |
| 5 | 问题分析（FW 读写策略选择，非 FW BUG） | 阶段结论 | 模组厂A FW | 拷贝弹窗显示的曲线是「UFS 中的文件复制到 UFS 中」的行为，同时包含从 UFS 读取和写入（Windows 先读一部分到 DRAM 缓存再写入 UFS）；性能表现与 UFS 处理单独读/写任务的性能及 FW 处理混合读写任务的机制相关；模组厂A UFS 单独读或写任务性能正常（CDM 测试）；混合读写时优先处理读任务是 SPEED 明显波动的原因，可通过 FW 调整读写策略解决；备注：该行为相当于 read/write 交叉，由 FW 读优先引起，不做读优先则读写混合性能相对差一些（实际业务更多为读写混合），不影响单纯读性能或单纯写性能，属于正常情况，不是 FW bug | case.md、conclusion.md、evidence-index.md（E011） |
| 6 | 问题分析（CDM 测试 with G1 FW） | 测试数据 | G1 FW | CDM 8.0.4 x64、1GiB、C: 49% (58/119GiB)：SEQ1M Q8T1 Read 1088.37 / Write 277.88 MB/s；SEQ1M Q1T1 Read 878.06 / Write 278.10 MB/s；RND4K Q32T1 Read 280.94 / Write 115.36 MB/s；RND4K Q1T1 Read 18.73 / Write 24.64 MB/s；原报告结论「性能表现正常」 | evidence-index.md（E012/E025） |
| 7 | 问题分析（原混合读写机制） | 流程图 | FW 命令队列 | 原机制优先处理 Read Commands：Read Flow 中 Handle Read Command 后判断 Write Coming，为 True 时在 FW queue 中处理读命令并「最多从 Hardware queue 取 16 笔 Read Commands」；Write Flow 判断 Read Coming 为 True 时仅在 FW queue 中处理写命令 | analysis/hypotheses.md、evidence-index.md（E013/E026） |
| 8 | 问题分析（调整后混合读写机制） | 流程图 | FW 命令队列 | 调整 FW 后优先处理 Write Commands：Read Flow 判断 Write Coming 为 True 时仅在 FW queue 中处理读命令；Write Flow 判断 Read Coming 为 True 时在 FW queue 中处理写命令并「最多从 Hardware queue 取 32 笔 Write Commands」 | analysis/hypotheses.md、evidence-index.md（E014/E027） |
| 9 | 问题分析（调整 FW 后拷贝表现） | 验证结果 | 模组厂A UFS | 调整 FW 后 模组厂A UFS 处理大文件拷贝时性能表现稳定；截图为 模组厂A 拷贝 20GB 文件，98% complete 时 Speed 171 MB/s，波形基本平直 | conclusion.md、evidence-index.md（E015/E028） |
| 10 | 问题分析（CDM 测试 with TFW） | 验证结果 | TFW | 调整 FW 后 模组厂A UFS 单独读写模式下 Read/Write 性能无变化；CDM 8.0.4 x64、1GiB、C: 49% (58/119GiB)：SEQ1M Q8T1 1085.92 / 278.06；SEQ1M Q1T1 889.02 / 278.49；RND4K Q32T1 281.81 / 114.60；RND4K Q1T1 17.77 / 24.28 MB/s | conclusion.md、evidence-index.md（E016/E029） |
| 11 | 总结&解决方案 | 阶段结论 | 模组厂A FW | a) COPY 大文件时 UFS FW 需处理混合读写任务，UFS 默认 FW 机制以 Read 任务优先，所以 COPY 时出现性能波动；b) 调整 FW 读写策略可以解决 COPY 大文件不稳定问题 | conclusion.md、evidence-index.md（E017） |
| 12 | Thanks | 无分析内容 | — | 致谢页 | — |