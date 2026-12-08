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

1. 🚨 **宏观摸骨五步法与并行批处理门禁**：
   - 杜绝一进场就盲目扎入底层业务细节，按序执行：`依赖拓扑摸底 -> 流量入口探测 -> 领域状态机分析 -> 示踪弹链路打穿 -> 拓扑全景总结`；
   - **单轮并行检索**：同一摸骨阶段内无依赖的 `rg`、`fd`、配置文件读取必须在同一轮次并行调用，或委托只读 `research` 子代理完成广度摸底。
2. 🚨 **深度限制与防认知爆仓铁律**：
   - 首次勘测禁止全量深潜递归，限制目录扫描深度 `tree -L 2`；
   - 骨架优先：优先通读 Interface/Struct/Schema 契约定义，按需展开具体方法实现。
3. 🚨 **全谱系检索五级武器调度**：
   - 查文本关键词用 `rg`，查文件路径用 `fd`；
   - 查复杂语法结构用 `ast-grep` (sg)；查符号上下游依赖用 LSP 调用层级；查历史演变用 `git log -S` 与 `git log -L`。
4. 🚨 **零文档逆向考古与禁止乱生仓库文件**：
   - 无文档项目优先阅读单元测试活契约、Git Commit/Blame 历史上下文与 CI/CD 构建底账；
   - **落盘克制红线**：除非用户显式要求生成架构勘测报告文档，否则勘测结论直接在对话或会话瞬态隔离区输出，**严禁未经要求在业务代码仓库根目录生成 `ARCH_RECON.md` 制造未追踪脏文件**。

---

## 2. 标准勘测工作流 (Standard Workflow)

1. **并行依赖摸底**：单轮并行读取 `go.mod`/`pyproject.toml`/`package.json`、`Makefile` 与 `docker-compose.yml` 研判基础设施拓扑；
2. **流量入口搜寻**：定位 HTTP/gRPC 路由表、WebSocket 网关、MQ 消费者与 Cron 定时任务；
3. **领域建模提取**：提取核心数据表 DDL 与核心状态机枚举流转规则；
4. **示踪穿透验证**：挑选单一核心读写请求自顶向下垂直打穿（Handler -> Logic -> Storage）；
5. **全景交付**：按用户意图直接输出结构化拓扑结论，或按指令落盘至指定文档路径。

---

## 3. 渐进式专业参考手册 (Progressive Disclosure References)

根据具体涉及的业务场景，**按需查阅 `references/` 目录下的专门规约**，禁止一次性全量加载：

| 场景模块 | 参考子文档 | 核心涵盖规范 |
| :--- | :--- | :--- |
| **摸骨五步法 SOP** | [01_five_step_reconnaissance_sop.md](references/01_five_step_reconnaissance_sop.md) | • 依赖拓扑推断矩阵与流量入口定位<br>• 领域骨架分析与示踪弹垂直打穿架构图 |
| **五级代码检索武器库** | [02_five_tier_search_weaponry.md](references/02_five_tier_search_weaponry.md) | • fd/rg 文本初筛、ast-grep 结构语法检索<br>• LSP 符号调用链、Repo-Map 与 Git 考古 |
| **零文档逆向考古绝招** | [03_zero_doc_reverse_engineering.md](references/03_zero_doc_reverse_engineering.md) | • 测试用例活契约 (Tests-as-Docs)<br>• Commit & PR 溯源与 CI/CD 构建底账排查 |
| **架构全景卡片模板** | [04_arch_recon_template.md](references/04_arch_recon_template.md) | • 标准架构勘测报告模板（按需落盘）<br>• 系统技术栈、API 边界与调用链路卡片 |
