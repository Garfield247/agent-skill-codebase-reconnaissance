---
name: codebase-reconnaissance
description: >-
  代码库架构勘测、逆向理解与复杂度分流讲解 (How) 规范。当面对陌生大仓摸底、零文档考古、全局调用链检索或解释“某子系统如何工作”时自动激活。
---

# 大型代码库勘测、逆向考古与架构讲解规范 (Codebase Reconnaissance Skill)

本技能定义接手陌生工程、遗留系统摸底或回答“某机制/子系统如何工作”时的复杂度分流、五步摸骨、五级检索与讲解规范。

---

## 1. 核心铁律与绝对红线 (Core Redlines)

1. 🚨 **复杂度自适应分流门禁（防过度编排，借鉴 `How` 模式）**：
   - **窄域/单模块问题**（如“某函数/单模块怎么工作的”）：**严禁滥派子代理空耗轮次**，直接在当前上下文 `rg/read_file` 单程穿透作答；
   - **跨域/复杂子系统摸底**（横跨多微服务、多存储或全局架构）：拆分为 **2~4 个正交不重叠切面**（如：数据模型与状态机 / 核心执行流转管线 / 边界并发与异常处理），单轮并行派发只读 `research` 子代理勘测后由主 Agent 统合对账。
2. 🚨 **宏观摸骨五步法与防认知爆仓铁律**：
   - 陌生大仓禁止开局深潜单文件细节，按序执行：`依赖拓扑 -> 流量入口 -> 领域状态机 -> 示踪弹单链路垂直打穿 -> 结构化心智模型输出`；
   - 首次目录扫描限深 `tree -L 2`，优先读契约/Schema/Interface 骨架，再按需展开具体实现，必须读真实代码而非靠文件名猜测。
3. 🚨 **五级检索武器调度与五段式讲解契约**：
   - 文本用 `rg`，路径用 `fd`，语法结构用 `ast-grep`，调用图用 LSP，演化动机用 `git log -S/-L`；
   - 讲解子系统运作机理时，按 **`Overview -> Key Concepts -> How It Works -> Where Things Live -> Gotchas`** 五段式构建心智模型（引用精确文件与函数，拒绝贴满屏源码块充数）。
4. 🚨 **零文档逆向考古与落盘克制红线**：
   - 缺文档仓库优先从单元测试活契约、Git Blame/Commit 与 Makefile/CI 底账逆向还原；
   - **除非用户显式要求落盘文档**，否则勘测与讲解结论直接在对话输出，**严禁擅自在业务仓生成 `ARCH_RECON.md` 制造未追踪脏文件**。

---

## 2. 标准勘测与讲解工作流 (Standard Workflow)

1. **判复杂度定路由**：窄问题走单线程直穿；复杂跨域问题拆 2~4 个正交切面并发调度只读 `research` 子代理；
2. **摸底账与抓入口**：单轮并行读取 `go.mod`/`pyproject.toml`/`package.json`、`Makefile` 与 HTTP/RPC/MQ/Cron 流量注册入口；
3. **打穿示踪弹链路**：沿核心读写入口从网关/中间件一路垂直追踪至 DAO/DB 与异步落盘，消灭任何“手挥略过”的黑盒环节；
4. **交付心智模型**：按五段式讲解（含反直觉 `Gotchas` 暗坑）交付，或按用户显式指令落盘全景卡片。

---

## 3. 渐进式专业参考手册 (Progressive Disclosure References)

| 场景模块 | 参考子文档 | 核心涵盖规范 |
| :--- | :--- | :--- |
| **摸骨五步与分流讲解** | [01_five_step_reconnaissance_sop.md](references/01_five_step_reconnaissance_sop.md) | • 简单直穿 vs 2~4 正交切面并发探索分流矩阵<br>• 宏观摸骨五步法与五段式架构讲解契约 (`Gotchas` 提炼) |
| **五级代码检索武器库** | [02_five_tier_search_weaponry.md](references/02_five_tier_search_weaponry.md) | • `fd`/`rg` 文本初筛、`ast-grep` 结构语法检索<br>• LSP 符号调用链、Repo-Map 与 Git 历史考古 |
| **零文档逆向考古绝招** | [03_zero_doc_reverse_engineering.md](references/03_zero_doc_reverse_engineering.md) | • 测试用例活契约 (Tests-as-Docs)<br>• Commit/Blame 溯源与 Makefile/CI 构建底账排查 |
| **架构全景卡片模板** | [04_arch_recon_template.md](references/04_arch_recon_template.md) | • 标准架构勘测报告模板（仅限用户显式要求落盘时使用）<br>• 系统技术栈、入口边界、状态机与技术债清单 |
