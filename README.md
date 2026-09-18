# Codebase Reconnaissance Skill

> 大型项目与存量代码库深度勘测、架构逆向工程与精准代码检索技能。

## 🌟 核心能力

1. **宏观摸骨五步法 SOP**：
   - 依赖拓扑推断系统能力
   - 流量入口与边界探测 (HTTP/gRPC/MQ/Cron/CLI)
   - 领域骨架与状态机分析 (ORM/SQL/枚举)
   - 核心业务链路“示踪弹”垂直打穿
   - 反向架构拓扑与 `ARCH_RECON.md` 全景卡片沉淀
2. **全谱系代码检索五级武器库**：
   - Level 1 文本级：`fd` 毫秒级找文件 + `rg` 精确错误码/配置名检索
   - Level 2 语法级：`ast-grep` (sg) / `semgrep` 跨行语法模板零误报匹配
   - Level 3 符号级：LSP / SCIP 调用层级 (Call Hierarchy) 与接口多态实现查找
   - Level 4 地图级：Repo-Map 语法树签名骨架折叠（防 Token 爆仓）
   - Level 5 时序级：Git 演化考古 (`git log -S` 镐搜诞生提交、`git log -L`、热点变更分析)
3. **极端少文档/无文档逆向考古三绝招**：
   - 测试用例作为永不撒谎的活契约 (Tests-as-Docs)
   - Git Commit & PR 溯源当时踩坑权衡 (Commit Forensics)
   - CI/CD 与 Makefile 还原真实运行底账 (Runbook Forensics)
4. **认知防爆与渐进式披露铁律**：
   - 深度探针原则 (`maxdepth 2`)
   - 骨架优先原则 (Interface/Type 优先，按需展开源码)
   - 勘测产物标准化落地

## 📦 安装与配置

本技能遵循 Antigravity / Claude Desktop / Cursor 多 Agent 规范体系。
