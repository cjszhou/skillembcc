# UFS 资料源注册与证据规则（拆分版入口）

## 资料源范围

| 目录 | 位置 | 可以支持的结论 | 不能直接支持的结论 |
|---|---|---|---|
| `specs/` | 各 `ufs-spec-*` 分片 Skill 的 `specs/<spec-dir>/`；全局索引在本入口 `specs/_index.md` | 规范条款、字段、寄存器、协议流程和版本差异 | 某个产品一定按此实现、客户现场已经发生该行为 |
| `products/` | 本入口 Skill 下的 `products/`（尚未建立） | 指定产品/版本的能力、限制和已声明行为 | 其他产品、其他版本或客户现场实际故障根因 |
| `fa_problem/` | 各 `ufs-fa-*` 分片 Skill 的 `fa_problem/<case-id>/`；总索引在本入口 `fa_problem/_index.md` | 指定案例的观测事实、验证过的根因和措施 | 通用规范要求、未验证的普遍性结论 |

## 资料发现

- 规范：先读本入口 `specs/_index.md` 的「规范分片 Skill 映射」，定位 `ufs-spec-*` Skill 与其 `specs/<spec-dir>/`；每个分片的 `_chunk-info.md` 列出实际包含章节。
- FA：先读本入口 `fa_problem/_index.md` 的「所在 Skill」列，定位 `ufs-fa-*` Skill 与其 `fa_problem/<case-id>/`。
- 设 `Base directory for this skill:` 给出 `<skills-root>/ufs-support-expert/`，则同级分片 Skill 位于 `<skills-root>/<分片 skill>/`。若找不到，用 Glob 在 skills 根目录匹配 `**/ufs-spec-*/specs/*/_chunk-info.md` 或 `**/ufs-fa-*/fa_problem/_index.md`；仍未命中则询问用户路径，不要猜测。
- 标准位置不存在时，可回退检查旧布局（`<skills-root>/specs/`、`<skills-root>/fa_problem/` 或本入口 skill 下的同名目录）。

## 来源优先级

优先级取决于问题，而不是固定地让某一类资料永远优先：

- “规范应该怎样”：`specs/` 优先。
- “某产品支持什么/怎样实现”：对应 `products/<product-id>/<version>/` 优先，必要时用 `specs/` 检查合规性。
- “客户现场发生了什么”：`fa_problem/` 中的日志和复现记录优先，规范和产品资料用于解释与对照。
- 产品行为与规范冲突：分别陈述两者，标记为“规范要求”和“产品现状”，不自行裁决哪一方应修改。

## 引用格式

- 规范：`JESD220G §11.4.2`，并保留本轮检索记录（关键词 + 命中章节文件 + 分片 Skill）。
- 产品：`Product-A / FW 3.2.1 / datasheet.md` 或对应资料路径。
- FA：`FA-2026-001 / evidence/trace-01.log`、`conclusion.md`。
- 未登记或用户口述：明确写“来源：用户提供，尚未独立验证”。
