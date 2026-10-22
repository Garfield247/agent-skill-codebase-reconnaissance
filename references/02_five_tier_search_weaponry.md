# 全谱系代码检索五级武器库 (5-Tier Search Weaponry)

## 1. 五级检索体系矩阵

```mermaid
graph TD
    L1["Level 1: 文本与文件级 (fd + rg)"] --> L2["Level 2: 结构语法级 (ast-grep / semgrep)"]
    L2 --> L3["Level 3: 语义符号图谱 (LSP / SCIP 调用层级)"]
    L3 --> L4["Level 4: 全局骨架地图 (Repo-Map 签名折叠)"]
    L4 --> L5["Level 5: 历史演化考古 (Git -S / -L / Churn)"]
```

---

## 2. 核心武器实战指南

### Level 1：文本与关键词 (`fd` + `rg`)
```bash
fd -t f -e go "order.*service"
rg -t go "ErrInsufficientBalance"
rg -U --multiline "func.*HandlePayment[\s\S]*?error"
```

### Level 2：结构语法检索 (`ast-grep` sg)
```bash
# 查找所有未传 context 的请求调用
sg -p '$CLIENT.DoRequest($ARG)' -l go

# 查找所有静默 pass 的异常捕获
sg -p 'except $ERR: pass' -l python
```

### Level 3：语义符号图谱 (LSP)
- **Call Hierarchy**：追踪上下游依赖（谁调用了我，我调用了谁）；
- **Find Implementations**：查找某个接口的所有具体实现类。

### Level 4：全局骨架地图 (Repo-Map)
- 提取类、接口、函数签名，折叠具体方法体，压缩保留 5%~10% 的 Token 体积。

### Level 5：历史演化考古 (Git Archaeology)
```bash
# 镐搜某个符号在历史上被引入或删除的具体提交
git log -S "BypassRiskCheck" --oneline

# 函数全生命周期演变审计
git log -L :ProcessOrder:internal/service/order.go
```
