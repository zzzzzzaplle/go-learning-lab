# 第二阶段：中型工程项目规划（Phase 2: Intermediate Projects）

> 对应学习阶段：Stage 5 & Stage 7  
> 目标：把单体/单机工具升级为具备高并发防护、分布式协调、容器化部署与完整可观测性的多组件工程系统，为综合项目（Agent Runtime Gateway）奠定基础设施底座能力。

---

## 项目 6：高并发 API 网关服务（`06-high-concurrency-api-gateway`）

- **状态**：`Planned`
- **对应阶段**：Stage 5 / Stage 7

### 项目背景
真实生产接口不仅要“能通”，还要扛得住突发流量、缓存击穿和下游慢响应引发的雪崩。本项目构建一个面向高读并发后端接口的反向代理/聚合 API 服务，重点打磨流量防护与性能剖析能力。

### 解决的问题
- 下游服务抖动或热点 Key 过期时大量并发请求直接击穿数据库（缓存雪崩与惊群效应）；
- 缺少按客户端/路由维度的限流与熔断导致单个调用方拖垮全站；
- 缺乏端到端压测与 `pprof` 量化基线，靠“盲猜”做性能优化。

### 技术选型
- 网络与代理：`net/http` + `net/http/httputil.ReverseProxy`（精细化配置 `http.Transport` 连接池）；
- 缓存与协同：Redis（`github.com/redis/go-redis/v9`）+ 进程内热点缓存 + `golang.org/x/sync/singleflight`；
- 稳定性治理：令牌桶/Redis Lua 滑动窗口限流、熔断器（Circuit Breaker）；
- 观测与压测：Prometheus `/metrics`、`net/http/pprof`、`vegeta` 或 `hey` 压测工具。

### 架构设计

```text
Clients ---> [API Gateway HTTP Server]
                 |-- 1. Token Bucket / Sliding Window Rate Limiter
                 |-- 2. Circuit Breaker & Per-Route Timeout
                 |-- 3. L1 Local Cache -> singleflight -> L2 Redis -> Upstream Origin
                 +-- 4. /metrics (Prometheus) & /debug/pprof (Protected Admin Port)
```

### 核心功能
1. 可配置的 HTTP 路由转发与多上游简单轮询/健康剔除；
2. 分布式 + 本地两级限流，超限返回标准 `429 Too Many Requests` 与 `Retry-After` 头；
3. 热点查询路径集成 `singleflight` 合并并发回源请求，避免同一秒上千个请求同时穿透至上游；
4. 独立管理端口暴露 `/metrics` 与受控访问的 `/debug/pprof`；
5. 产出压测与优化对比报告（对比开启连接池复用、`singleflight` 与内存复用前后的 QPS、P99 与 `allocs/op`）。

### 学习目标
- 掌握高并发网关场景下的连接池调优、背压拒绝、防缓存击穿与熔断降级模式；
- 在实战中学会用 `pprof` 和 `go tool trace` 分析高并发热点与 GC 压力。

### 验收标准
- [ ] 拥有独立 `go.mod` 与 `docker-compose.yml`（网关 + Redis + 模拟慢上游 + Prometheus）；
- [ ] 模拟 1,000 并发请求同一过期热点 Key 时，上游实际收到的回源请求数接近 1 次（验证 `singleflight` 生效）；
- [ ] 提供完整的基准测试与压测数据文档，包含 P50/P95/P99 延迟、错误率与 `pprof` 分析截图或文本摘要。

### 后续扩展方向
- 升级支持流式响应（SSE）透传与 Token 级限流，直接复用至项目 09 的 LLM 流量入口层。

---

## 项目 7：具备可观测性的分布式任务调度服务（`07-observable-dist-scheduler`）

- **状态**：`Planned`
- **对应阶段**：Stage 5（云原生与分布式系统）

### 项目背景
项目 04 的单机调度器一旦进程重启或机器宕机，内存中的任务状态会全部丢失。真实生产环境需要多节点高可用的任务调度平台，并能随时通过监控面板和链路追踪看清每个任务在哪台 Worker 执行、为什么重试以及卡在哪里。

### 解决的问题
- 单点调度器故障导致定时/异步任务中断；
- 多调度实例并发抢占同一任务导致重复执行；
- 分布式环境下任务失败排查困难、缺少统一的 Metrics + Logs + Traces 关联。

### 技术选型
- 协调与存储：etcd（基于 `Lease` 实现调度器 Leader 选主与 Worker 存活注册）+ PostgreSQL（任务定义与执行历史持久化）；
- 通信协议：gRPC（Coordinator 下发任务与 Worker 状态上报，复用项目 05 经验）；
- 可观测性：Prometheus + OpenTelemetry Go SDK（Trace Context 从调度触发一路透传到 Worker 执行日志）+ `log/slog`；
- 容器编排：Docker + `docker-compose.yml`（可拉起 2 个 Coordinator + 3 个 Worker）。

### 架构设计

```text
[Admin HTTP/gRPC API] ---> [PostgreSQL: Jobs & Executions]
                                   ^
                                   | (Lease / Leader Election)
[Coordinator-1 (Leader)] <---> [etcd Cluster] <---> [Coordinator-2 (Standby)]
         |
         | (gRPC Dispatch + OTel Trace Context)
         v
+------------------+   +------------------+   +------------------+
| Worker Node 1    |   | Worker Node 2    |   | Worker Node 3    |
| Heartbeat/Pool   |   | Heartbeat/Pool   |   | Heartbeat/Pool   |
+------------------+   +------------------+   +------------------+
         |                      |                      |
         +----------------------+----------------------+
                                v
              [Prometheus + OTel Collector / Jaeger + Logs]
```

### 核心功能
1. **高可用选主**：基于 etcd Lease 实现多 Coordinator 实例自动选主与故障秒级切换；
2. **Worker 注册与心跳感知**：Worker 掉线超期未续约后，Coordinator 自动将其名下未完成任务标记超时并重新调度（Failover）；
3. **幂等与防重放**：通过数据库乐观锁 / 任务 Execution ID 防止网络分区瞬间的重复执行；
4. **全链路可观测性**：一次任务从入队、派发、执行到重试全程共享同一 `trace_id`，在 `slog` 日志与 OpenTelemetry Trace 中可直接串联，Prometheus 实时统计队列积压量、调度延迟与各状态计数。

### 学习目标
- 掌握分布式选主、租约续期、节点失联容错与状态机持久化工程实践；
- 学会在实际多进程架构中落地可观测性三支柱（Metrics / Logging / Tracing）。

### 验收标准
- [ ] 拥有独立 `go.mod` 与一键本地编排环境（`docker-compose.yml`）；
- [ ] 在故障演练中手动 `kill` 掉主 Coordinator 或正在跑任务的 Worker，系统能在预定租约过期时间后自动完成主备切换或任务重派；
- [ ] 验证 Prometheus `/metrics` 数据正确更新，且日志中的 `trace_id` 可与追踪系统完全对应。

### 后续扩展方向
- 增加 Kubernetes CronJob / CRD Operator 适配，允许通过 YAML 声明分布式任务。

---

## 项目 8：可靠异步消息处理系统（`08-async-message-processor`）

- **状态**：`Planned`
- **对应阶段**：Stage 5（云原生与分布式系统）

### 项目背景
高并发系统与 AI Agent 平台中，大量耗时操作（发送通知、生成审计报告、异步工具调用、向量入库）不能阻塞主请求链路，必须通过消息队列削峰填谷，同时保证“消息不丢、消费幂等、毒消息不堵死队列”。

### 解决的问题
- 消费者处理速度慢于生产速度时内存无限增长（缺乏背压）；
- 网络抖动或进程崩溃导致消息丢失或被无限次重复消费死循环；
- 业务异常的“毒消息（Poison Pill）”反复阻塞正常队列吞吐。

### 技术选型
- 消息中间件：NATS JetStream（纯 Go 云原生首选，单节点极轻量）或 Redis Streams；
- 幂等存储：Redis / PostgreSQL 消费去重表；
- 测试与部署：`testcontainers-go`（或本地 Docker Compose）+ Prometheus 积压告警指标。

### 架构设计

```text
Producers ---> [NATS JetStream / Redis Streams]
                         | (Pull / Consumer Group with MaxAckPending)
                         v
               [Go Consumer Service]
                 |-- 1. Bounded Worker Pool (Backpressure)
                 |-- 2. Idempotency Guard (MessageID Dedup)
                 |-- 3. Business Handler (Context Timeout)
                 |-- 4. Ack / Nak with Exponential Delay
                 +-- 5. Exceed MaxRetries -> Dead Letter Queue (DLQ)
```

### 核心功能
1. 生产者封装：带重试、超时与消息唯一 `MessageID` 生成；
2. 拉取式消费者（Pull Consumer）配合有界 Worker Pool，实现基于 `MaxInFlight` 的精准背压控制，防止内存中堆积未确认消息；
3. 至少一次投递（At-Least-Once）下的幂等消费框架；
4. 自动退避重试与死信队列（DLQ）流转，附带人工检查与重新回放（Replay）DLQ 消息的 CLI 子命令；
5. 收到退出信号后先停止向 Broker 拉取新消息，等待正在处理的批次全部完成 `Ack` 后再关闭连接。

### 学习目标
- 深刻理解分布式消息系统的投递语义、背压机制、幂等去重与死信隔离设计；
- 学会使用 Go 编写长时间稳定运行的流式后台守护进程。

### 验收标准
- [ ] 拥有独立 `go.mod` 与 Docker Compose 运行环境；
- [ ] 模拟消费者随机宕机重启，所有已发送消息最终全部成功消费或准确进入 DLQ，无消息丢失且业务副作用无重复生效；
- [ ] 验证持续注入错误格式消息时，超过最大重试次数后自动转入 DLQ，不影响正常消息的消费延迟。

### 后续扩展方向
- 作为项目 09（Agent Runtime Gateway）底层异步任务队列的执行通道。
