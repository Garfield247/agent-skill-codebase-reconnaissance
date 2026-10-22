# 极端少文档/无文档场景下的“逆向考古三绝招” (Zero-Doc Archaeology)

## 1. 绝招一：测试用例是永不撒谎的活契约 (Tests-as-Docs)
- 代码可以陈旧，但能跑通 CI 的测试用例永远反映真实行为；
- 读测试 Fixture 掌握输入结构，读 Assert 断言掌握边界条件与异常状态。

---

## 2. 绝招二：Git Commit & Issue/PR 溯源 (Commit Forensics)
- 遇到违背常理的代码，使用 `git blame -w -L <start>,<end> <file>` 定位 Commit Hash；
- 运行 `git show <commit-hash>` 阅读原始提交说明，还原前人避坑背景。

---

## 3. 绝招三：CI/CD 与 Makefile 构建底账 (Runbook Forensics)
- 查阅 `.github/workflows/`、`GitLab-CI.yml` 或 `Makefile`；
- 提取真实环境变量、依赖的外部容器服务与编译构建参数。
