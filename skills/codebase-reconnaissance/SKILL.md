---
name: codebase-reconnaissance
description: >-
  大型项目与存量代码库深度勘测、架构逆向工程与精准代码检索技能。
  当面对复杂大项目、零文档/少文档遗留代码、接手新工程或排查跨系统全局拓扑时自动激活。
  涵盖宏观摸骨五步法 SOP (依赖拓扑->流量入口->领域状态机->示踪弹穿透->全景图沉淀)、
  全谱系代码检索五级武器库 (fd/rg 文本级、ast-grep 结构语法级、LSP/SCIP 符号调用图、Repo-Map 骨架地图、Git 演化考古)、
  无文档极端场景逆向考古三绝招 (测试活契约、Git Commit 溯源、CI/CD 底账) 及渐进式披露防认知爆仓铁律。
---

# 大型代码库勘测与逆向理解技能 (Codebase Reconnaissance & Architecture Archaeology)

## 概述 (Overview)

本技能定义了在接手**全新工程、数十万行复杂大项目、Monorepo、微服务集群或缺乏充足文档与注释的遗留系统（Legacy Code）**时，进行深度勘测、架构逆向与精准代码检索的标准作业流程 (SOP)。
深刻践行 **“宏观摸骨先行，依赖推断能力；领域模型抓魂，示踪垂直打穿；多维武器协同，语法历史互补；渐进披露防爆，知识实时沉淀”** 的工业级逆向工程哲学。

---

# 1. 宏观摸骨五步法 SOP (The 5-Step Reconnaissance SOP)

面对庞大且陌生的代码库，坚决禁止漫无目的地随意浏览源码，必须严格执行“由外及内、由骨到肉”的标准勘测流：

```mermaid
flowchart TD
    S1["第 1 步：依赖拓扑与工程属性摸底<br/>(通过包配置与构建脚本反推系统能力)"] --> S2["第 2 步：流量注入与入口边界探测<br/>(抓住 HTTP/gRPC/MQ/Cron/CLI 命脉)"]
    S2 --> S3["第 3 步：领域骨架与状态机分析<br/>(研读 ORM/SQL/Protobuf/核心枚举)"]
    S3 --> S4["第 4 步：核心链路示踪弹垂直打穿<br/>(挑选单条主干 API 全链路单点穿透)"]
    S4 --> S5["第 5 步：反向拓扑与全景卡片沉淀<br/>(输出 ARCH_RECON.md 架构全景图)"]
```

### 1.1 第 1 步：依赖拓扑与工程属性摸底 (Dependency Recon)
- **核心断言**：**“看一个项目引入的第三方依赖与基础配置，即可精准推断该系统 70% 的技术架构与功能面貌”**。
- **探测指令清单**：
  ```bash
  # 1. 探测工程骨架与顶层组织
  ls -la
  # 2. 检查构建与容器配置
  cat Dockerfile docker-compose.yml Makefile 2>/dev/null || true
  # 3. 检查包管理配置 (根据技术栈自适应)
  cat go.mod 2>/dev/null | grep -E "require|replace" -A 20 || true
  cat pyproject.toml requirements.txt Pipfile 2>/dev/null || true
  cat package.json 2>/dev/null | grep -E "dependencies|devDependencies" -A 30 || true
  ```
- **依赖特征推断矩阵**：
  - 发现 `gorm` / `sqlx` / `sqlalchemy` $ightarrow$ 存在关系型数据库持久化；
  - 发现 `redis` / `go-redis` $ightarrow$ 存在分布式缓存、分布式锁或计数器；
  - 发现 `sarama` / `kafka` / `rabbitmq` / `celery` $ightarrow$ 存在事件驱动或异步任务削峰；
  - 发现 `grpc` / `protobuf` / `thrift` $ightarrow$ 属于微服务集群，存在 RPC 契约定义。

### 1.2 第 2 步：流量注入与入口边界探测 (Traffic Ingress)
绝不直接翻看深层业务逻辑，直奔系统接收外部流量的第一线入口：
1. **Web / RPC 路由入口**：
   - 寻找路由注册中心（如 `router.go`, `urls.py`, `routes/`, `@app.get`）；
   - 提取系统暴露的对外 API 契约列表与鉴权中间件拦截方式。
2. **异步消息消费者 (MQ Consumers)**：
   - 搜索 `Subscribe`、`Consume`、`@task`、`on_message`；
   - 搞清系统监听了哪些 Topic/Queue，由哪些外部事件触发。
3. **定时任务与后台调度器 (Scheduled Jobs / Cron)**：
   - 搜索 `cron`、`ticker`、`apscheduler`、`celery_beat`，排查周期性对账、刷盘或清理任务。
4. **命令行与主程序入口 (CLI / Main)**：
   - 检查 `cmd/`、`main.go`、`app.py`、`manage.py`，搞清服务的启动参数与初始化加载顺序。

### 1.3 第 3 步：领域骨架与状态机分析 (Domain Schemas & State Machines)
- **核心原则**：**“数据结构是代码的灵魂，算法只是肉体；抓住表结构与状态机，就抓住了 80% 的业务精髓”**。
- **研读路径**：
  1. **数据库迁移与表定义**：检查 `migrations/`、`schema.sql` 或 ORM 模型目录（`models/`, `entity/`）；
  2. **核心业务状态枚举**：搜索 `enums/`、`status`、`state`，重点关注：
     - 订单状态（待支付 -> 支付成功 -> 履约中 -> 已完成 -> 已退款）；
     - 任务/工单状态（待审核 -> 审核通过 -> 执行中 -> 成功/失败）；
  3. **画出核心实体关系**：在脑海或勘测卡片中快速建立 $1:1$、$1:N$、$M:N$ 的关系图。

### 1.4 第 4 步：核心链路“示踪弹”垂直打穿 (Tracer Bullet Approach)
- **战术动作**：绝不在横向上平铺直叙地阅读几十个模块，而是**挑选一条最核心、最典型的写入型业务请求，纵向一条线打穿**：
  ```
  Client Request
    └── Ingress Gateway
         └── Middleware (鉴权 / 限流 / 注入 TraceID)
              └── Handler / Controller (参数反序列化与严格校验)
                   └── Service / Logic (核心业务规则与事务协调)
                        └── Repository / Model (数据库读写与缓存维护)
                             └── DB / Redis (底层存储落地)
  ```
- **核心收益**：只要垂直穿透一条主链路，全系统的数据校验规范、分层职责、事务控制模式、错误处理与日志追踪标准便全部掌握，其余模块皆为此模式的横向复刻。

### 1.5 第 5 步：反向拓扑与全景沉淀 (Topology Synthesis)
- 将勘测成果沉淀为标准的架构卡片 `ARCH_RECON.md`；
- 输出 Mermaid 系统交互图与分层调用图。

---

# 2. 全谱系代码检索五级武器库 (The 5-Tier Search Weaponry)

根据检索目的的精确度与语义层级，灵活调度对应的检索工具，严禁单一工具死磕：

```mermaid
graph TD
    L1["Level 1: 文本与文件级 (Textual/Path)<br/>fd (查路径) + rg (查关键词/配置/错误码)"]
    L2["Level 2: 结构语法级 (Structural AST)<br/>ast-grep (sg) / semgrep (跨行/语法模板/零误报)"]
    L3["Level 3: 语义符号图谱 (Semantic LSP/SCIP)<br/>Call Hierarchy (上下游) + Implementations (接口实现)"]
    L4["Level 4: 全局骨架地图 (Repo-Map)<br/>Tree-sitter 提取签名，折叠实现，防 Token 爆仓"]
    L5["Level 5: 历史演化考古 (Git Archaeology)<br/>git -S (镐搜诞生提交) + git -L (函数审计) + Churn"]
    
    L1 --> L2 --> L3 --> L4 --> L5
```

### 2.1 Level 1：文本与文件名快速初筛 (`fd` + `rg`)
- **`fd`：秒级文件名与路径检索**：
  ```bash
  # 查找特定扩展名的业务文件
  fd -t f -e go "order.*service"
  fd -t f -e py "middleware"
  ```
- **`rg` (ripgrep)：高频关键词与错误码精确定位**：
  ```bash
  # 1. 限制文件类型搜索，过滤无关噪音
  rg -t go "ErrInsufficientBalance"
  rg -t py "AUTH_HEADER_KEY"
  
  # 2. 仅列出匹配的文件路径 (排查影响面)
  rg -l "RedisClusterClient"
  
  # 3. 多行模式匹配 (跨行短文本)
  rg -U --multiline "func.*HandlePayment[\s\S]*?error"
  ```

### 2.2 Level 2：结构语法级检索 (`ast-grep` / `semgrep` - AST 模式匹配)
解决传统正则无法跨行、受空格注释干扰的痛点，精准匹配代码语法模式：
- **`ast-grep` (sg) 生产级实战**：
  ```bash
  # Go: 查找所有没有传递 context 的特定函数调用
  sg -p '$CLIENT.DoRequest($ARG)' -l go

  # Go: 查找所有入参带 Context 且返回 error 的函数签名
  sg -p 'func $NAME($$$ARGS, $CTX context.Context) error { $$$BODY }' -l go

  # Python: 查找所有空异常捕获 (except Exception: pass 反模式)
  sg -p 'except $ERR: pass' -l python

  # Python: 查找裸用 **kwargs 穿透的函数定义
  sg -p 'def $NAME(*args, **kwargs): $$$BODY' -l python
  ```

### 2.3 Level 3：语义符号图谱 (LSP / SCIP - 精确调用链追踪)
- **Call Hierarchy（调用层级拓扑）**：
  - **Incoming Calls（谁调用了我）**：定位底层核心方法被哪些入口引用；
  - **Outgoing Calls（我调用了谁）**：穿透复杂业务入口依赖了哪些外部组件；
- **Find Implementations（接口实现多态查找）**：
  - 在面向接口编程的体系中，瞬间列出某个 Interface 的所有 Struct / Class 落地实现。

### 2.4 Level 4：全局骨架地图 (Repo-Map / Tree-sitter 签名压缩)
- **核心价值**：在面对数十万行代码时，**严禁把源码整段倾倒进上下文**；
- **骨架压缩算法**：
  1. 使用 Tree-sitter 提取所有文件的 `package`、`import`、`type`、`interface`、`class`、`def`、`func` 签名；
  2. 丢弃函数体内的具体实现；
  3. 仅保留 5%~10% 的 Token 体积，即可完整呈现全库的 API 面貌与领域模型骨架。

### 2.5 Level 5：历史时序演化考古 (Git Archaeology)
代码是静态的，而 Git 记录了系统的动态演化历史：
- **`git log -S <symbol>` (Pickaxe 镐搜)**：
  ```bash
  # 查找某个函数或配置在历史上被【引入】或【删除】的具体 Commit 与 PR 描述
  git log -S "BypassRiskCheck" --oneline
  ```
- **`git log -L :<func_name>:<file>` (函数全生命周期审计)**：
  ```bash
  # 追踪单一函数的多次演变与重构记录
  git log -L :ProcessOrder:internal/service/order.go
  ```
- **变动热点分析 (Code Churn Analysis)**：
  ```bash
  # 统计近 3 个月修改最频繁的文件 (系统核心中枢或技术债务重灾区)
  git log --pretty=format: --name-only --since="3 months ago" | sort | uniq -c | sort -nr | head -15
  ```

---

# 3. 极端少文档/无文档场景下的“逆向考古三绝招”

当项目没有文档、注释陈旧甚至是“屎山”时，以下三处拥有 100% 真实的活信息：

### 3.1 绝招一：测试用例是永不撒谎的活契约 (Tests-as-Docs)
- **原理**：代码可以撒谎、文档可以过时，但通过 CI 门禁的测试用例永远反映当前系统的真实行为。
- **战术**：
  1. 优先阅读单元测试 (`*_test.go`, `test_*.py`) 与集成测试；
  2. 查看测试数据准备（Fixture / Factory），立即获知合法的数据输入结构；
  3. 查看断言（Assert），立即获知边界限制、异常抛出条件与期望返回值。

### 3.2 绝招二：Git Commit & 关联 Issue/PR 溯源 (Commit Forensics)
- **原理**：每一行离奇的代码背后，往往隐藏着一段前人踩坑的历史权衡。
- **战术**：
  1. 遇到晦涩难懂或违背直觉的防御性代码，执行 `git blame -w -L <start>,<end> <file>` 获取提交哈希；
  2. 查看原始提交说明：`git show <commit-hash>`；
  3. 查阅其中的问题描述（如：“Fix: 应对某第三方网关在并发退款时的重复回调导致死锁”）。

### 3.3 绝招三：CI/CD 与 Makefile 构建底账 (Runbook Forensics)
- **原理**：不管研发怎么描述系统，自动化脚本中写着系统真正如何存活。
- **战术**：
  1. 查看 `.github/workflows/`、`Jenkinsfile`、`GitLab-CI.yml`；
  2. 提取系统运行所需的环境变量清单、依赖的外部容器服务（DB/Redis/MQ 测试桩）与编译编译标志（Build Flags）。

---

# 4. 认知防爆与渐进式披露铁律 (Cognitive Guardrails)

在阅读和勘测大型项目时，AI Agent 与人类工程师必须严格遵守防认知过载红线：

1. **深度探针铁律 (Depth-Limited Recon)**：
   - 首次接触项目时，严禁无限制递归遍历；
   - 必须使用 `tree -L 2` 或 `find -maxdepth 2` 摸排目录大纲，确定核心业务目录后再逐级下潜。
2. **骨架优先铁律 (Interface-First Principle)**：
   - 先读 Interface / Type / Class / Struct 定义，折叠函数体实现；
   - 只有示踪弹垂直穿透链路涉及的逻辑，才展开阅读实现代码。
3. **勘测知识实时固化 (Artifact Grounding)**：
   - 勘测完成后，必须输出一份标准的 `ARCH_RECON.md` 架构勘测报告，作为后续方案设计或排障的坚实基石。

---

# 5. 标准架构勘测产出卡片模板 (`ARCH_RECON.md`)

```markdown
# 系统架构勘测全景卡片 (Architecture Reconnaissance Report)

## 1. 系统定位与核心技术栈 (System Identity & Tech Stack)
- **系统核心定位**: (一句话说明该系统解决什么业务问题)
- **主力开发语言与框架**: (如 Go 1.22 + go-zero / Python 3.11 + FastAPI)
- **持久化与缓存设施**: (如 MySQL 8.0, Redis 7.0)
- **消息与事件驱动**: (如 Kafka / RabbitMQ / 无)

## 2. 流量入口与边界 (Ingress Endpoints)
- **HTTP/gRPC 路由注册位置**: `path/to/router`
- **核心 API 契约列表**:
  - `POST /api/v1/orders` -> 创建订单
  - `GET  /api/v1/orders/:id` -> 查询订单详情
- **鉴权与中间件链**: (如 JWT Auth -> TraceID -> RateLimit)
- **异步消费者与 Cron**: (如 OrderTimeoutConsumer, DailyReconcileJob)

## 3. 领域模型与核心状态机 (Domain Models & State Machines)
- **核心数据表 / 实体**:
  - `orders` (主键, uid, amount, status, created_at)
  - `order_items` (主键, order_id, sku_id, price)
- **核心状态机流转 (State Transition)**:
  - `Created(1)` -> `Paid(2)` -> `Fulfilling(3)` -> `Completed(4)`
  - `Created(1)` -> `Cancelled(5)`

## 4. 典型链路示踪穿透 (Tracer Bullet Trace)
- **选取链路**: 创建订单 (`POST /api/v1/orders`)
- **调用穿透序列**:
  1. `Handler`: `order_handler.go:CreateOrder` (参数校验)
  2. `Logic/Service`: `order_logic.go:CreateOrder` (扣库存、计费、开启事务)
  3. `Model/Repo`: `order_model.go:Insert` (落库)
  4. `Event`: `producer.go:EmitOrderCreated` (发送 Kafka 消息)

## 5. 架构反模式与技术债务清单 (Technical Debts & Code Smells)
- [ ] 发现存在裸 `**kwargs` 穿透的模块: `path/to/module.py`
- [ ] 发现某处缺少并发锁保护的缓存读写: `path/to/cache.go`
```

---

# 6. 代码勘测与检索审查 Checklist

- [ ] **依赖先行**：是否已通过包管理文件 (`go.mod`/`pyproject.toml` 等) 推断出系统 70% 的技术能力？
- [ ] **抓准命脉**：是否已准确定位流量入口（路由表、MQ 消费者、Cron 任务）？
- [ ] **抓出灵魂**：是否已摸清核心数据模型（表结构/ORM）与核心状态枚举扭转图？
- [ ] **示踪打穿**：是否已挑选至少一条典型写入业务主链路，自顶向下垂直穿透？
- [ ] **武器选型**：在查找代码时是否根据场景选择了正确的武器（查结构用 `ast-grep`，查上下游用 `LSP`，查历史用 `git -S`）？
- [ ] **逆向考古**：面对零文档时是否有效利用了单元测试、Git 提交记录与 CI/CD 构建底账？
- [ ] **认知防爆**：是否遵循了渐进式披露原则，是否已输出标准的 `ARCH_RECON.md` 知识卡片？
