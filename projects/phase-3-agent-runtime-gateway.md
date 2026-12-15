# 第三阶段：综合项目规划（Phase 3: Comprehensive Project）

> 对应学习阶段：Stage 6 – Stage 7  
> 项目定位：将前面各阶段积累的 HTTP 网关、并发 Worker Pool、超时取消重试、状态持久化、可观测性与云原生部署能力，整合进一个符合 AI Infrastructure 真实工业分工的 Go 综合工程项目。

---

## 项目 9：Go-based Agent Runtime / Tool Execution Gateway（`09-agent-runtime-gateway`）

- **状态**：`Planned`
- **对应阶段**：Stage 6（AI Infrastructure）& Stage 7（性能优化）

### 项目背景
在 AI Agent 落地工程中，Python 擅长定义模型推理和 Prompt 逻辑，但生产级系统往往面临以下硬骨头：
1. 成百上千个并发 Agent 会话同时维持 SSE 流式响应与异步长任务；
2. Agent 需要安全调用多种外部工具（HTTP API、内部数据库、MCP Server），必须严格隔离权限和资源配额；
3. 模型供应商接口、限流规则、审计日志、超时熔断需要统一收敛在高性能服务端基础设施层。

因此，本项目明确采用 **Go 承担服务端网关、Tool Registry、MCP 通信、并发调度运行时与持久化状态管理**，并预留标准化 `LLM Provider Adapter` 接口对接外部模型 API 或本地推理引擎（如 Ollama/vLLM），**绝不从零实现大模型或重复造 Python 算法框架轮子**。

### 解决的问题
- 缺乏统一且可观测的 Agent 工具执行网关，导致各个业务方各自硬编码外部工具调用、缺乏白名单与配额保护；
- 长耗时工具执行和流式 LLM 响应混合在同一条请求链路里，容易出现超时雪崩、连接泄漏、状态丢失和成本失控；
- 缺乏同时支持标准 HTTP/SSE 调用与 MCP（Model Context Protocol）协议的 Go 工程参考实现。

### 技术选型
- **HTTP/SSE 网关**：Go 标准库 `net/http`（支持 `http.Flusher` SSE 分块流式推送）+ 中间件链；
- **MCP 协议支持**：`github.com/modelcontextprotocol/go-sdk`（官方 SDK）或 `github.com/mark3labs/mcp-go` 暴露/对接标准化 MCP Tools；
- **持久化与队列**：PostgreSQL（任务状态、工具调用审计日志持久化）+ Redis（任务排队/分布式限流与状态缓存）；
- **可观测性**：`log/slog` + Prometheus Metrics + OpenTelemetry Tracing + `net/http/pprof`；
- **容器与部署**：多阶段静态编译 `Dockerfile` + `docker-compose.yml` + 基础 Kubernetes `Deployment`/`Service`/Probe YAML 清单。

### 架构设计

```text
                  +--------------------------------------------------+
                  |        Clients / External Agent Orchestrators    |
                  |     (HTTP REST / SSE Stream / MCP Clients)       |
                  +--------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                        Go Agent Runtime & Tool Execution Gateway                      |
|                                                                                       |
|  [1. API Gateway Layer]                                                               |
|   - Auth & Tenant API Key  - Token/RPS Rate Limiter  - Request Timeout & SSE Flusher  |
|                                                                                       |
|  [2. Runtime Coordinator & Task Engine]                                               |
|   - Sync/Async Task State Machine (PostgreSQL + Redis)                                |
|   - Bounded Worker Pool  - Per-Tool Timeout / Exponential Retry / Task Cancellation   |
|                                                                                       |
|  [3. Tool Registry & Security Policy Engine]  <--- CRITICAL SECURITY BOUNDARY         |
|   - Explicit Tool Allowlist  - JSON Schema Validation  - Tenant Role Permissions      |
|   - Output Byte Cap & Execution Quota (NO arbitrary shell/code exec by default)       |
|                                                                                       |
|  [4. Adapters & Protocol Bridges]                                                     |
|   - Built-in Safe Tools (HTTP Fetcher / Read-only SQL / Search)                       |
|   - MCP Server / Client Bridge (stdio / Streamable HTTP)                              |
|   - Pluggable LLM Provider Adapter (OpenAI-compatible / Ollama, via interface)        |
+---------------------------------------------------------------------------------------+
          |                                |                                |
          v                                v                                v
 [External / Local LLMs]        [Downstream MCP Servers]        [Prometheus / OTel / Logs]
 (OpenAI API / Ollama)           (Isolated Tool Targets)         (Metrics / Traces / Audit)
```

### 核心功能

1. **HTTP API Gateway & 流式输出（Streaming Output）**
   - 提供同步工具调用、异步任务提交/查询/取消接口，以及基于 **SSE（Server-Sent Events）** 的实时事件流输出（流式返回执行步骤事件与 LLM 响应块）；
   - 当客户端主动断开 SSE 连接时，立刻通过 `r.Context()` 级联取消后台在途任务与上游 LLM 请求。
2. **显式安全白名单 Tool Registry 与权限控制**
   - **安全红线**：所有可执行工具必须在启动或注册期进入**显式白名单（Allowlist）**，每个工具绑定严格的 **JSON Schema 入参校验**、**租户/API Key 允许调用集合（ACL）**、**单次最长执行超时**与**最大返回字节数截断**；
   - **默认禁止开放任意代码执行、任意 Shell 注入或无限制内网探测（SSRF 防护）**。
3. **MCP Server / Client 接入能力**
   - 将白名单内受控工具通过标准 MCP 协议暴露给外部支持 MCP 的 Agent 客户端，同时支持网关作为 MCP Client 纳管经过审核的下游 MCP Server。
4. **并发任务调度与 Worker Pool（Concurrent Task Scheduling）**
   - 区分高优短耗时工具与异步长耗时任务池，严格限制最大并发 Worker 数防止下游过载；
   - 支持单步工具 Timeout、幂等重试（仅对标记 `Idempotent=true` 的工具启用指数退避重试）及运行中任务的 `Cancel(taskID)` 主动中止。
5. **持久化任务状态（Persistent Task State）**
   - 任务状态（`PENDING` / `RUNNING` / `SUCCEEDED` / `FAILED` / `CANCELLED` / `TIMED_OUT`）与每步工具入参脱敏摘要、耗时、退出原因落库 PostgreSQL，服务重启后可审计回溯。
6. **可插拔 LLM Provider Adapter（非造轮子）**
   - 定义简洁的 `LLMProvider` Go 接口（`Chat` / `StreamChat` / `Capabilities`），默认提供 Mock Provider（便于零外网费用跑通 CI 与压力测试）以及标准 OpenAI-compatible HTTP Adapter（可无缝指向本地 Ollama 或云端模型）。
7. **全链路可观测性与云原生部署**
   - 记录审计日志（`trace_id`、`tenant_id`、`tool_name`、`latency_ms`、`status`）；
   - 暴露 Prometheus 指标（活跃 SSE 连接数、各工具调用延迟直方图、限流拒绝数、Worker 池排队长度）；
   - 提供多阶段 `Dockerfile`、`docker-compose.yml` 与 Kubernetes `Deployment`（含 `/livez` 与 `/readyz` 探针配置）。

### 学习目标
- 综合运用 Go 在**高并发网关、资源安全隔离、异步状态机、流式网络 I/O、MCP 协议工程化和可观测性**方面的核心能力；
- 建立对 AI Infrastructure 工程后端（Control Plane / Tool Runtime）的完整架构认知，具备直接支撑面试深挖与生产原型落地的硬实力。

### 验收标准
- [ ] 拥有独立 `go.mod` 与完整的 `README.md`（含架构图、接口文档、安全边界说明与一键启动指南）；
- [ ] **安全护栏测试通过**：未在白名单的工具调用、违反 JSON Schema 的参数、越权租户请求以及超长工具输出均被明确拦截或截断；
- [ ] **并发与生命周期测试通过**：`go test -race ./...` 全部通过；提交异步任务后触发主动取消或客户端断连，后台 Goroutine 与上游 HTTP 请求能在 200ms 内干净退出且无泄漏；
- [ ] **持久化与可观测性验证通过**：重启服务后可查到历史任务最终状态与审计日志，Prometheus `/metrics` 指标正确采集；
- [ ] **容器化与性能基线完成**：`docker-compose up` 可完整拉起网关 + PostgreSQL + Redis + Mock LLM/Prometheus，并附带一份 Stage 7 输出的压测与 `pprof` 内存/CPU 剖析基线报告。

### 后续扩展方向
- 为特定高风险工具引入独立容器或 microVM（如轻量级沙箱隔离）运行后端，通过 gRPC 与本 Go 网关通信；
- 结合 `cloudwego/eino` 扩展复杂多步骤 DAG Agent 工作流编排与断点恢复（Checkpoint）能力；
- 支持语义缓存（Semantic Cache）与 Token 预算配额计费模块。
