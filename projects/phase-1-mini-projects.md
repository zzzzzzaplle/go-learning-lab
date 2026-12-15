# 第一阶段：小型项目实践规划（Phase 1: Mini Projects）

> 对应学习阶段：Stage 1 – Stage 5 初阶  
> 目标：把语言基础、标准库工程规范、并发控制和 RPC 通信拆解到 5 个边界清晰的小型独立项目中，每个项目控制在 1–2 周内可独立闭环。

---

## 项目 1：CLI 日志分析与过滤工具（`01-cli-log-analyzer`）

- **状态**：`Planned`
- **对应阶段**：Stage 1（Go 语言基础）

### 项目背景
后端排查线上问题时，经常需要在没有重型日志平台的机器上，快速对几百 MB 到数 GB 的文本/JSON 日志做关键词过滤、状态码统计和错误分布汇总。用 Go 编写一个单文件跨平台 CLI 工具是最贴近日常工程的起步练手项目。

### 解决的问题
- 大文件直接 `os.ReadFile` 一次性读入内存导致 OOM 的问题；
- 命令行工具参数校验混乱、错误信息吞没上下文的问题。

### 技术选型
- 标准库：`flag`（或进阶可选 `cobra` 对比，初学优先标准库 `flag`）、`os`、`bufio`、`io`、`encoding/json`、`errors`、`fmt`、`strings`/`regexp`。
- 零第三方外部依赖（专注吃透 Go 标准库 I/O 与错误链）。

### 架构设计

```text
[CLI Flags / Stdin or File]
          |
          v
   +-------------+     io.Reader      +------------------+
   | InputReader | -----------------> | LineStreamParser | (Text / JSON Lines)
   +-------------+                    +------------------+
                                                |
                                                v
   +-------------+     io.Writer      +------------------+
   | Formatter   | <----------------- | Filter & Counter | (Level / Time / Keyword)
   +-------------+  (Text / JSON)     +------------------+
```

### 核心功能
1. 支持从文件路径或标准输入管道（`stdin`）流式读取日志，逐行扫描而非整文件加载；
2. 支持按日志级别（`INFO`/`WARN`/`ERROR`）、时间窗口和关键词/正则过滤；
3. 统计各级别数量、Top-N 高频错误消息或请求路径，支持输出纯文本表格或 JSON 摘要；
4. 区分用户参数错误（返回明确 Usage 与非 0 退出码）和文件 I/O 系统错误（保留 `%w` 错误链）。

### 学习目标
- 熟练运用 Go 结构体、方法、Slice/Map 与 `io.Reader`/`io.Writer` 接口组合；
- 掌握规范的显式错误处理（`errors.Is` / `errors.As`）和基础单元测试写法。

### 验收标准
- [ ] 拥有独立 `go.mod` 与完整 `README.md`；
- [ ] 使用 `bufio.Scanner` 或 `bufio.Reader` 处理超过 500 MB 的模拟日志时内存驻留稳定在 50 MB 以内；
- [ ] 覆盖合法输入、空文件、损坏 JSON 行、不存在文件、管道输入等单元测试，`go test ./...` 与 `go vet ./...` 全绿。

### 后续扩展方向
- 在完成 Stage 4 后，增加多文件并发分析 Worker Pool 与耗时 Benchmark 对比。

---

## 项目 2：基于标准库的 HTTP 任务管理服务（`02-http-task-api`）

- **状态**：`Planned`
- **对应阶段**：Stage 3（工程开发能力）

### 项目背景
很多初学者一上来就套用 Gin 等第三方框架，忽略了 Go 标准库 `net/http` 自 Go 1.22 起已经原生支持 HTTP 方法路由与路径参数匹配，且整个生态的中间件签名都围绕 `http.Handler` 构建。

### 解决的问题
- 脱离重型脚手架，真正理解 Go HTTP 服务从请求接入、中间件链、参数校验、数据库事务到优雅退出的全链路结构；
- 建立规范的 Go 项目分层（`cmd/`、`internal/`）和可测性习惯。

### 技术选型
- Web 服务：纯标准库 `net/http`（Go 1.22+ `http.ServeMux` 路由能力）；
- 数据持久化：`database/sql` + SQLite（如纯 Go 实现的 `modernc.org/sqlite` 避免 `cgo` 环境折腾）或 PostgreSQL；
- 日志与测试：`log/slog`、`net/http/httptest`、原生 `testing`（Table-driven + Fuzz）。

### 架构设计

```text
HTTP Request
     |
     v
[Recovery -> RequestID -> SlogLogger -> Timeout Middleware]
     |
     v
[http.ServeMux: /api/v1/tasks, /healthz]
     |
     v
[Handler (JSON Decode & Validate)] --> [Service (Business Rules)] --> [Store Interface (SQLite/Mem)]
```

### 核心功能
1. 完整任务 CRUD REST API（创建、分页筛选查询、状态流转更新、删除）；
2. 统一中间件链：Panic 捕获兜底、注入 `request_id`、结构化请求耗时日志、请求级超时注入 `r.Context()`；
3. 统一 JSON 错误响应格式（不泄露内部堆栈给客户端）；
4. 提供 `/healthz` 健康检查端点，并在进程收到 `SIGINT`/`SIGTERM` 时调用 `server.Shutdown(ctx)` 优雅关闭。

### 学习目标
- 掌握标准 Go 后端目录组织（`cmd/server`、`internal/handler`、`internal/service`、`internal/store`）；
- 掌握依赖接口解耦、数据库事务与连接池配置，以及 Table-driven + `httptest` + Fuzz 测试。

### 验收标准
- [ ] 拥有独立 `go.mod`，核心 HTTP 路由不引入第三方 Web 框架；
- [ ] 接口逻辑与存储层通过接口解耦，同时支持内存 Mock 测试与真实数据库集成测试；
- [ ] 对 JSON 入参解析编写至少 1 个 `Fuzz` 测试并运行无 crash，全部单测通过 `go test -race ./...`。

### 后续扩展方向
- 接入 JWT 鉴权中间件与 OpenAPI 文档生成；
- 升级为容器化部署并接入 Stage 5 的 Prometheus 指标采集。

---

## 项目 3：受控并发网页抓取器（`03-concurrent-crawler`）

- **状态**：`Planned`
- **对应阶段**：Stage 4（并发与网络编程）

### 项目背景
在没有控制并发度的情况下盲目 `go fetch(url)` 是 Go 新手最常犯的工程错误：瞬间创建数万个协程会耗尽本地文件描述符、打爆目标站点并导致大面积超时和内存飙升。

### 解决的问题
- 如何用有界资源安全地调度成百上千个并发网络请求；
- 如何在发生错误、达到抓取上限或收到退出信号时，让所有在途协程干净退出、不发生 Goroutine 泄漏。

### 技术选型
- 标准库：`net/http`（自定义带超时和连接池参数的 `http.Client`）、`golang.org/x/net/html`（解析链接）、`golang.org/x/time/rate`（令牌桶限流）、`context`、`sync`。

### 架构设计

```text
Seed URLs ---> [URL Frontier + Visited Map (Mutex/Channel)]
                        |
                        v (Buffered Task Channel)
         +--------------+--------------+
         |              |              |
         v              v              v
    [Worker 1]     [Worker 2]     [Worker N]  <-- Domain Rate Limiter + http.Client
         |              |              |
         +--------------+--------------+
                        |
                        v (Result Channel)
               [Result Aggregator & Shutdown Coordinator]
```

### 核心功能
1. 固定数量（可配置）Worker Pool 从待抓取队列拉取任务；
2. URL 去重器与最大抓取深度/最大页面数限制；
3. 全局或按域名维度的 QPS 限流控制，防止打挂目标站点；
4. 单请求超时（`http.Client` + `context.WithTimeout`）与全局取消传播，正确关闭 `resp.Body` 复用 TCP 连接；
5. 本地内置 `httptest.NewServer` 模拟慢响应、重定向循环、500 错误和断链站点进行确定性测试。

### 学习目标
- 彻底掌握 `Goroutine`、`Channel`、`select`、`WaitGroup` 与 `Context` 树状取消；
- 学会定位并消除数据竞争（`-race`）和 Goroutine 泄漏。

### 验收标准
- [ ] 拥有独立 `go.mod`，测试全部基于本地 Mock HTTP Server 可离线可重复运行；
- [ ] `go test -race ./...` 零竞态警告；
- [ ] 测试用例中显式断言抓取结束或中途 `cancel()` 后 `runtime.NumGoroutine()` 恢复到基线水平。

### 后续扩展方向
- 改为持久化抓取队列（BoltDB/SQLite），支持断点续抓；
- 提取纯文本构建轻量级文档索引供后续 RAG 检索实验使用。

---

## 项目 4：轻量级并发任务调度器（`04-mini-task-scheduler`）

- **状态**：`Planned`
- **对应阶段**：Stage 4（并发与网络编程）

### 项目背景
无论是后台批处理还是 AI Agent 工具执行引擎，都需要一个可靠的任务调度核心：控制同时运行多少个任务、限制单个任务最长执行时间、支持失败自动退避重试，并允许调用方随时取消特定任务。

### 解决的问题
- 将简单的“起协程跑函数”封装为具备可观测状态、可控并发度、超时熔断与重试策略的嵌入式并发调度库/服务。

### 技术选型
- 标准库：`context`、`sync`、`time`、`container/heap`（最小堆实现精确延迟调度队列）或时间轮。

### 架构设计

```text
Submit(TaskSpec) ---> [Priority Delay Queue (Min-Heap)]
                                |
                                v (Ready at RunAt)
                      [Dispatcher Goroutine]
                                | (Acquire Worker Slot / Semaphore)
                                v
                      [Worker Execution Wrapper]
                      - context.WithTimeout(taskCtx, spec.Timeout)
                      - panic recover -> convert to error
                      - Retry Policy (Exponential Backoff + Jitter)
                                |
                                v
                      [In-Memory State Store + Event Hook]
```

### 核心功能
1. 支持立即任务、延迟任务（`Delay`）与固定间隔周期任务提交；
2. 任务级超时控制（`Timeout`）与通过 `TaskID` 主动取消正在排队或执行中的任务；
3. 可配置最大重试次数与带抖动（Jitter）的指数退避重试策略；
4. 捕获任务回调内的 `panic`，转为失败状态而不拖垮整个调度进程；
5. 优雅停机：停止接收新任务，等待在途任务在 `DrainTimeout` 内完成或统一取消。

### 学习目标
- 深入理解 `time.Timer`/`time.Ticker` 资源释放、`container/heap` 与并发安全状态机设计；
- 学会使用 Go 1.25+ `testing/synctest`（或注入可控时钟接口）确定性测试时间敏感逻辑，避免测试 `time.Sleep` 脆弱性。

### 验收标准
- [ ] 拥有独立 `go.mod`；
- [ ] 单测完整覆盖：并发上限隔离、超时中断、手动取消、指数退避重试次数验证、任务内 panic 隔离、优雅停机；
- [ ] 全部测试在 `go test -race ./...` 下稳定快速通过（不依赖动辄数秒的真实等待）。

### 后续扩展方向
- 作为核心调度内核被项目 07（分布式调度器）或项目 09（Agent Runtime）直接借鉴或复用设计模式。

---

## 项目 5：gRPC 元数据与配置微服务（`05-grpc-kv-service`）

- **状态**：`Planned`
- **对应阶段**：Stage 5（云原生与分布式系统）

### 项目背景
在 Go 云原生微服务架构中，内部服务间通信普遍使用 Protobuf + gRPC 替代 JSON over HTTP，以获得强类型契约、更小的序列化体积和双向流式推送能力。

### 解决的问题
- 掌握从 `.proto` IDL 接口定义到服务端/客户端代码生成、流式配置订阅推送以及统一拦截器治理的完整流程。

### 技术选型
- `google.golang.org/grpc`、`google.golang.org/protobuf`；
- `google.golang.org/grpc/health`（标准 gRPC 健康检查协议）；
- `bufconn`（内存虚拟网络实现零端口冲突 gRPC 集成测试）。

### 架构设计

```text
[gRPC Client / CLI]
        |  (HTTP/2 + Protobuf: Unary Put/Get + ServerStream Watch)
        v
[gRPC Server Interceptors: Auth -> RequestLogger -> PanicRecovery]
        |
        v
[KV Service Implementation] ---> [Versioned Store + Watch Broadcaster]
```

### 核心功能
1. 定义 `kv.proto`：支持 `Put`、`Get`、`Delete`（Unary RPC）与 `Watch(prefix)`（Server Streaming RPC，类似极简版 etcd Watch）；
2. 实现版本递增（Revision）与多订阅者并发安全事件扇出，慢消费者不阻塞核心写入路径；
3. 实现 Unary 与 Stream Interceptor：统一认证校验、请求耗时与错误码记录、Panic 拦截；
4. 集成 `grpc_health_v1` 健康检查接口并编写客户端优雅重连示例。

### 学习目标
- 掌握 Protobuf v3 语法与 Go 代码生成工具链；
- 理解 gRPC 拦截器、Metadata 透传、Deadline 超时级联以及流式 RPC 取消清理。

### 验收标准
- [ ] 拥有独立 `go.mod`，包含规范的 `.proto` 文件与一键生成脚本/Makefile；
- [ ] 使用 `google.golang.org/grpc/test/bufconn` 编写端到端单元测试，覆盖正常读写、多客户端 `Watch` 实时推送、客户端取消流后服务端广播通道自动清理；
- [ ] `go test -race ./...` 全部通过。

### 后续扩展方向
- 为其接入基于本地 WAL 日志或 BoltDB 的持久化落盘；
- 配合 Docker 容器化并在 Kubernetes 中使用 gRPC 原生探针检查健康状态。
