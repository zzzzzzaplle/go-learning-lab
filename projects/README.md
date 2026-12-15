# 项目实践规划（Projects）

本目录保存 `go-learning-lab` 的全部工程实践项目规划，遵循 **“小型项目积累 → 中型工程项目 → 综合系统项目”** 的渐进路径，**禁止在语言与工程基础尚未稳固时直接盲目构建大型系统**。

> 状态说明：`Planned`（已规划未启动） | `In Progress`（开发中） | `Completed`（已完成并通过验收）  
> 当前仓库处于初始化阶段，所有项目状态均为 `Planned`，且**仅包含架构与验收规划文档，不包含未验证的代码实现**。

---

## 项目总览（按入门 / 进阶 / 综合分层）

### 第一阶段：入门小型项目（Phase 1）

详细设计见：[phase-1-mini-projects.md](./phase-1-mini-projects.md)

| 编号 | 项目名称 | 建议目录 | 对应阶段 | 核心技术点 | 状态 |
|---|---|---|---|---|---|
| 01 | CLI 日志分析与过滤工具 | `projects/01-cli-log-analyzer/` | Stage 1 | `flag`、流式 I/O、接口组合、错误处理 | `Planned` |
| 02 | 基于标准库的 HTTP 任务管理服务 | `projects/02-http-task-api/` | Stage 3 | `net/http`、REST API、Middleware、`database/sql`、`httptest` | `Planned` |
| 03 | 受控并发网页抓取器 | `projects/03-concurrent-crawler/` | Stage 4 | `Goroutine`、`Channel`、有界 `Worker Pool`、限流、`Context` | `Planned` |
| 04 | 轻量级并发任务调度器 | `projects/04-mini-task-scheduler/` | Stage 4 | 定时/延迟调度、超时、主动取消、指数退避重试 | `Planned` |
| 05 | gRPC 元数据与配置微服务 | `projects/05-grpc-kv-service/` | Stage 5 | Protobuf v3、gRPC Unary & Stream、Interceptor、健康检查 | `Planned` |

### 第二阶段：进阶中型项目（Phase 2）

详细设计见：[phase-2-intermediate-projects.md](./phase-2-intermediate-projects.md)

| 编号 | 项目名称 | 建议目录 | 对应阶段 | 核心技术点 | 状态 |
|---|---|---|---|---|---|
| 06 | 高并发 API 网关服务 | `projects/06-high-concurrency-api-gateway/` | Stage 5 / 7 | 令牌桶限流、Redis + `singleflight` 缓存、连接池、压测与 `pprof` | `Planned` |
| 07 | 具备可观测性的分布式任务调度服务 | `projects/07-observable-dist-scheduler/` | Stage 5 | etcd/Redis 租约选主、Worker 心跳容错、Prometheus + OTel Tracing | `Planned` |
| 08 | 可靠异步消息处理系统 | `projects/08-async-message-processor/` | Stage 5 | NATS JetStream / Redis Streams、幂等消费、背压、DLQ 死信队列 | `Planned` |

### 第三阶段：综合工程项目（Phase 3）

详细设计见：[phase-3-agent-runtime-gateway.md](./phase-3-agent-runtime-gateway.md)

| 编号 | 项目名称 | 建议目录 | 对应阶段 | 核心技术点 | 状态 |
|---|---|---|---|---|---|
| 09 | Go-based Agent Runtime / Tool Execution Gateway | `projects/09-agent-runtime-gateway/` | Stage 6 / 7 | API 网关、白名单 Tool Registry、MCP Server、Worker Pool、状态持久化、SSE 流式输出、可插拔 LLM Adapter、Docker/K8s | `Planned` |

---

## 工程规范（强约束）

1. **独立 Go Module 原则**：
   - 每个项目目录（例如 `projects/01-cli-log-analyzer/`）**必须拥有自己独立的 `go.mod`、`go.sum`、测试文件与 `README.md`**。
   - **严禁**为了图省事把所有项目强制合并到仓库根目录的单个 Go Module 中，以免产生依赖版本耦合与测试污染。
2. **项目文档标准**：启动任意项目时，在对应项目目录下使用 [项目 README 模板](../templates/project-readme.md) 维护运行指南、接口说明与压测/验收记录。
3. **测试与竞态底线**：从项目 01 开始，每个项目交付前必须通过 `go vet ./...` 与 `go test -race ./...`，并在对应的阶段验收标准全部打勾后再将状态更新为 `Completed`。
