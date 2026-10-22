# 宏观摸骨五步法标准作业流程 (5-Step Reconnaissance SOP)

## 1. 宏观摸骨五步法流水线

```mermaid
flowchart TD
    S1["第 1 步：依赖拓扑与工程属性摸底<br/>(通过包配置与构建脚本反推系统能力)"] --> S2["第 2 步：流量注入与入口边界探测<br/>(抓住 HTTP/gRPC/MQ/Cron/CLI 命脉)"]
    S2 --> S3["第 3 步：领域骨架与状态机分析<br/>(研读 ORM/SQL/Protobuf/核心枚举)"]
    S3 --> S4["第 4 步：核心链路示踪弹垂直打穿<br/>(挑选单条主干 API 全链路单点穿透)"]
    S4 --> S5["第 5 步：反向拓扑与全景卡片沉淀<br/>(输出 ARCH_RECON.md 架构全景图)"]
```

---

## 2. 五步具体执行指导

1. **第 1 步：依赖拓扑摸底**：
   - 检查 `go.mod`、`pyproject.toml`、`package.json`、`Dockerfile`；
   - 依赖关系直接映射出系统是否使用 MySQL、Redis、Kafka、gRPC。
2. **第 2 步：流量入口探测**：
   - 定位 Web 路由注册表（`router.go`, `routes/`, `@app.get`）；
   - 定位异步消息消费消费者（`Subscribe`, `@task`）与定时调度（Cron）。
3. **第 3 步：领域骨架与状态机**：
   - 研读 `models/` 或 DDL，摸清订单/任务等状态机的流转枚举（如 `Created -> Paid -> Fulfilled`）。
4. **第 4 步：示踪弹单点打穿 (Tracer Bullet)**：
   - 挑选一条最典型的核心写入链路（如“创建订单”），自顶向下完整打穿 `Gateway -> Middleware -> Handler -> Logic -> Repo -> DB`。
5. **第 5 步：拓扑卡片沉淀**：
   - 输出标准的架构勘测卡片 `ARCH_RECON.md`。
