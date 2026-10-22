---
name: codebase-reconnaissance
description: >-
  大型项目与存量代码库深度勘测、架构逆向工程与精准代码检索技能。
  当面对复杂大项目、零文档/少文档遗留代码、接手新工程或排查跨系统全局拓扑时自动激活。
  涵盖宏观摸骨五步法 SOP (依赖拓扑->流量入口->领域状态机->示踪弹穿透->全景图沉淀)、
  全谱系代码检索五级武器库 (fd/rg 文本级、ast-grep 结构语法级、LSP/SCIP 符号调用图、Repo-Map 骨架地图、Git 演化考古)、
  无文档极端场景逆向考古三绝招 (测试活契约、Git Commit 溯源、CI/CD 底账) 及渐进式披露防认知爆仓铁律。
---

# 大型代码库勘测与逆向理解规范 (Codebase Reconnaissance Skill)

本技能定义了接手陌生工程、庞大 Monorepo 或缺乏文档的遗留系统时，进行深度勘测、架构逆向与多维代码检索的核心 SOP 与渐进式手册索引。

---

## 1. 核心铁律与绝对红线 (Core Redlines)

1. 🚨 **宏观摸骨五步法门禁**：
   - 坚决杜绝一进场就盲目扎入底层业务细节；
   - 必须按序执行：`依赖拓扑摸底 -> 流量入口探测 -> 领域状态机分析 -> 示踪弹链路打穿 -> 拓扑全景沉淀`。
2. 🚨 **深度限制与防认知爆仓铁律**：
   - 首次勘测严禁全量深潜递归，限制扫描深度 `tree -L 2`；
   - 骨架优先：优先通读 Interface/Struct 定义，折叠具体方法体。
3. 🚨 **全谱系检索五级武器调度**：
   - 查文本关键词用 `rg`，查文件路径用 `fd`；
   - 查复杂模式用 `ast-grep` (sg)；查符号上下游依赖用 LSP 调用层级；查代码历史演变用 `git -S` 与 `git -L`。
4. 🚨 **零文档逆向考古三绝招**：
   - 遇到无文档项目，优先阅读单元测试活契约、Git Commit/Blame 历史上下文与 CI/CD 真实构建底账。

---

## 2. 标准开发工作流 (Standard Workflow)

1. **依赖摸底**：核对 `go.mod`/`pyproject.toml` 研判 DB/Redis/MQ 基础设施能力；
2. **入口搜寻**：定位 HTTP/gRPC 路由表、MQ 消费者与 Cron 任务；
3. **领域建模**：提取核心数据表与状态机枚举扭转规则；
4. **示踪穿透**：挑选单一核心写入请求进行自顶向下垂直穿透；
5. **卡片沉淀**：输出标准 `ARCH_RECON.md` 架构全景报告。

---

## 3. 渐进式专业参考手册 (Progressive Disclosure References)

根据具体涉及的业务场景，**按需查阅 `references/` 目录下的专门规约**，严禁将全量子文档一次性无脑全部展开：

| 场景模块 | 参考子文档 | 核心涵盖规范 |
| :--- | :--- | :--- |
| **摸骨五步法 SOP** | [01_five_step_reconnaissance_sop.md](references/01_five_step_reconnaissance_sop.md) | • 依赖拓扑推断矩阵与流量入口定位<br>• 领域骨架分析与示踪弹垂直打穿架构图 |
| **五级代码检索武器库** | [02_five_tier_search_weaponry.md](references/02_five_tier_search_weaponry.md) | • fd/rg 文本初筛、ast-grep 结构语法检索<br>• LSP 符号调用链、Repo-Map 与 Git 考古 |
| **零文档逆向考古绝招** | [03_zero_doc_reverse_engineering.md](references/03_zero_doc_reverse_engineering.md) | • 测试用例活契约 (Tests-as-Docs)<br>• Commit & PR 溯源与 CI/CD 构建底账排查 |
| **架构全景卡片模板** | [04_arch_recon_template.md](references/04_arch_recon_template.md) | • 标准 ARCH_RECON.md 架构勘测报告模板<br>• 系统技术栈、API 边界与调用链路卡片 |
