# 系统架构勘测全景卡片标准模板 (ARCH_RECON.md)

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
