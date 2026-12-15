# Go 学习路线图（ROADMAP）

> 路线设计原则：**先工程开发（B），后底层原理（C）**；先写得出可测试、可运行、无竞态的 Go 服务，再带着真实问题深入 Runtime 源码与性能剖析。  
> 状态说明：`Planned`（未开始） | `In Progress`（进行中） | `Completed`（已完成）

---

## 总览

| 阶段 | 主题 | 学习深度 | 对应阶段项目 | 状态 |
|---|---|---|---|---|
| Stage 0 | 开发环境与工具链 | 工具链基础 | 初始化仓库与首个 CLI Hello Module | `Planned` |
| Stage 1 | Go 语言基础 | 语法与类型系统 | CLI 工具（[01-cli-log-analyzer](./projects/phase-1-mini-projects.md#项目-1cli-日志分析与过滤工具01-cli-log-analyzer)） | `Planned` |
| Stage 2 | Go 核心机制 | 内存与语言内部表示 | 底层机制实验集（Escape / Slice / Defer） | `Planned` |
| Stage 3 | 工程开发能力 | 标准库 Web 与测试 | HTTP 任务管理 API（[02-http-task-api](./projects/phase-1-mini-projects.md#项目-2基于标准库的-http-任务管理服务02-http-task-api)） | `Planned` |
| Stage 4 | 并发与网络编程 | 高并发核心能力 | 并发爬虫 & 任务调度器（[03](./projects/phase-1-mini-projects.md#项目-3受控并发网页抓取器03-concurrent-crawler) / [04](./projects/phase-1-mini-projects.md#项目-4轻量级并发任务调度器04-mini-task-scheduler)） | `Planned` |
| Stage 5 | 云原生与分布式系统 | 分布式与可观测工程 | gRPC 服务 & 进阶分布式项目（[05](./projects/phase-1-mini-projects.md#项目-5grpc-元数据与配置微服务05-grpc-kv-service) / [06–08](./projects/phase-2-intermediate-projects.md)） | `Planned` |
| Stage 6 | AI Infrastructure | Agent 后端与网关运行时 | Go Agent Runtime / Tool Gateway（[09-agent-runtime-gateway](./projects/phase-3-agent-runtime-gateway.md)） | `Planned` |
| Stage 7 | Go 底层原理与性能优化 | Runtime / GC / Profiling | 对 Stage 5–6 服务完成压测与 pprof/trace 调优 | `Planned` |

---

## Stage 0：开发环境与工具链

**状态**：`Planned`

### 1. 学习目标
能够独立在本地安装并维护 Go 工具链，理解现代 Go Module 工作流，并熟练使用格式化、静态检查与测试命令行工具创建、运行和构建独立 Go 项目。

### 2. 核心知识点
- **Go 安装与版本管理**：官方二进制安装包安装、多版本切换思路（如官方 `go install golang.org/dl/go1.x.y@latest` 机制）。
- **核心环境变量**：`GOPATH`、`GOROOT`、`GOMOD`（现代默认开启 Module 模式，`GO111MODULE=on`）。
- **核心 CLI 命令**：
  - `go env`：查看与管理工具链配置（含 `GOPROXY`、`GOMODCACHE`）。
  - `go mod`：`go mod init`、`go mod tidy`、`go get`、`go tool`（Go 1.24+ 工具依赖管理）。
  - `go run` / `go build`：运行、交叉编译（`GOOS` / `GOARCH`）与静态输出。
  - `go test` / `go fmt` / `go vet`：单元测试、统一代码格式化、内置静态缺陷检查。
- **IDE 开发环境**：VS Code（官方 Go 扩展 + `gopls` Language Server + `delve` 调试器）或 GoLand 配置。

### 3. 推荐官方资料
- [Go 官方网站与下载入口](https://go.dev/)
- [Go 官方文档总览与安装指南](https://go.dev/doc/)
- [A Tour of Go（交互式入门）](https://go.dev/tour/)
- [Go Modules 官方依赖管理指南](https://go.dev/doc/modules/managing-dependencies)
- [Tutorial: Get started with Go](https://go.dev/doc/tutorial/getting-started)

### 4. 练习内容
- 在 `exercises/00-toolchain/` 下初始化一个独立 `go.mod`，编写 `main.go` 与 `main_test.go`。
- 刻意制造一处格式缩进混乱与一处 `fmt.Printf` 参数类型不匹配错误，分别用 `gofmt` / `go fmt` 与 `go vet` 发现并修复。
- 验证使用 `GOOS=linux GOARCH=amd64 go build` 进行跨平台交叉编译。

### 5. 阶段项目
- 完成个人工作站 Go 工具链搭建，并在 `exercises/00-toolchain/` 提交首个带单测的可运行 CLI 模板。

### 6. 阶段验收标准
- [ ] `go version` 与 `go env` 正常输出，IDE 自动补全与断点调试可用；
- [ ] 能脱离教程独立完成 `go mod init` -> 编码 -> `go fmt` -> `go vet` -> `go test ./...` -> `go build` 全流程；
- [ ] 在 [LEARNING_LOG.md](./LEARNING_LOG.md) 中记录 Stage 0 首次环境配置日志。

---

## Stage 1：Go 语言基础

**状态**：`Planned`

### 1. 学习目标
掌握 Go 全部基础语法，重点建立对 **Go 静态类型系统、值语义与指针、隐式接口（Implicit Interface）解耦以及“错误作为值（Errors as Values）”** 的工程直觉，避免把其他语言的继承与异常习惯直接带入 Go。

### 2. 核心知识点
- **Variables / Constants & Basic Types**：短变量声明 `:=`、零值（Zero Value）哲学、`iota` 枚举常量、整型/浮点/布尔/UTF-8 `string` 与 `rune`/`byte`。
- **Functions**：多返回值、命名返回值、可变参数、闭包与一等公民函数。
- **Arrays / Slices / Maps**：定长数组与动态切片的区别、切片切片化（Slicing）、`append` 与容量预设、`map` 增删改查与 `comma-ok` 惯用法。
- **Pointers & Structs & Methods**：值接收者 vs 指针接收者、结构体嵌入（Embedding 组合复用而非继承）、导出与非导出可见性规则。
- **Interfaces**：隐式接口满足、“由使用方定义接口”、小接口组合（如 `io.Reader` / `io.Writer`）、类型断言与 `type switch`。
- **Error Handling**：`error` 接口、自定义错误类型、`errors.Is` / `errors.As` 与 `fmt.Errorf("%w", err)` 错误链包装。
- **Generics & Packages**：类型参数（Type Parameters）、类型约束（Constraints & `comparable`）、Go 1.27 泛型方法概念、包组织与避免循环依赖。

### 3. 推荐官方资料
- [Effective Go（惯用 Go 风格指南）](https://go.dev/doc/effective_go)
- [Go Language Specification（语言规范查证手册）](https://go.dev/ref/spec)
- [Tutorial: Create a Go module](https://go.dev/doc/tutorial/create-module)
- [Tutorial: Getting started with generics](https://go.dev/doc/tutorial/generics)
- [Working with Errors in Go 1.13（官方错误处理规范）](https://go.dev/blog/go1.13-errors)

### 4. 练习内容
- 完成 [A Tour of Go](https://go.dev/tour/) 全部基础与方法/接口/泛型章节练习。
- 在 [Exercism Go Track](https://exercism.org/tracks/go) 完成至少 15 道核心语法与集合处理练习。
- 使用 `io.Reader` / `io.Writer` 组合实现一个自定义的流式文本统计过滤器，体会面向小接口编程。

### 5. 阶段项目
- **项目 1**：[CLI 日志分析与过滤工具（`01-cli-log-analyzer`）](./projects/phase-1-mini-projects.md#项目-1cli-日志分析与过滤工具01-cli-log-analyzer)

### 6. 阶段验收标准
- [ ] 能清晰解释值接收者与指针接收者对接口实现集的影响；
- [ ] 错误处理一律显式检查并通过 `%w` + `errors.Is`/`errors.As` 保留上下文，无吞掉 `err` 的代码；
- [ ] 完成 `01-cli-log-analyzer` 全部功能与单元测试并通过验收。

---

## Stage 2：Go 核心机制

**状态**：`Planned`

### 1. 学习目标
不只是“会调语法”，而是理解 Go 数据结构与运行时机制在内存中的真实布局和常见隐蔽陷阱，能通过编译器反馈定位逃逸分配和接口空值 bug。

### 2. 核心知识点
- **Slice 底层结构**：`SliceHeader`（`Data` 指针、`Len`、`Cap`）、`append` 扩容策略、多切片共享底层数组引发的静默互相覆盖陷阱与 `full slice expression (s[i:j:k])` 防护。
- **Map 工作机制**：哈希桶结构与扩容迁移、`map` 键无序性、为什么**并发读写 `map` 会直接触发 `fatal error` panic**（而非普通错误），以及现代 Go 版本（Go 1.24+ Swiss Table 优化）带来的性能演进。
- **Interface 底层表示**：空接口 `eface`（`_type`, `data`）与带方法接口 `iface`（`itab`, `data`）；经典的 **`typed-nil` 陷阱**（带类型但指针为 `nil` 的接口变量 `!= nil`）。
- **Pointer, Stack / Heap & Escape Analysis**：Go 为何允许返回局部变量指针；栈分配与堆分配的代价差异；使用 `go build -gcflags="-m"` 阅读逃逸分析决策（如闭包捕获、接口装箱、大对象、切片动态扩容）。
- **Defer / Panic / Recover**：`defer` 后进先出（LIFO）栈与参数求值时机、`defer` 与命名返回值交互、`panic`/`recover` 的严格使用边界（只用于真正不可恢复异常或框架边界兜底，禁止当成 `try/catch` 业务控制流）。
- **Memory Model**：理解 Go Memory Model 的核心目的——多 Goroutine 间基于 Channel 通信、Mutex 锁同步和 `atomic` 操作建立的 **Happens-Before 偏序保证**，而不是猜测指令重排。

### 3. 推荐官方资料
- [Go Slices: usage and internals](https://go.dev/blog/slices-intro)
- [Go maps in action](https://go.dev/blog/maps)
- [The Laws of Reflection](https://go.dev/blog/laws-of-reflection)
- [The Go Memory Model](https://go.dev/ref/mem)

### 4. 练习内容
- 编写最小复现实验验证：
  1. 子切片 `append` 修改原切片底层数组 vs 三索引切片隔离；
  2. 函数返回 `*CustomError(nil)` 赋值给 `error` 接口导致 `err != nil` 的真实 bug；
  3. 用 `go build -gcflags="-m"` 对比值传递、指针传递和 `fmt.Println(interface{})` 引发的内存逃逸差异；
  4. 测试 `defer` 在循环内积压资源与包装闭包关闭文件的正确姿势。

### 5. 阶段项目
- 在 `notes/02-core-mechanics/` 与 `exercises/02-core-mechanics/` 输出 4 份带实证测试结果的机制实验笔记（不单开大型应用，聚焦验证微观机制）。

### 6. 阶段验收标准
- [ ] 能够看懂 `go build -gcflags="-m"` 输出并解释常见堆逃逸原因；
- [ ] 能够手写复现并解释 `typed-nil`、Slice 共享底层数组和 `defer` 求值时机三类经典坑；
- [ ] 完成 Stage 2 实验代码且全部通过 `go test -race ./...`。

---

## Stage 3：工程开发能力

**状态**：`Planned`

### 1. 学习目标
完成从“写玩具脚本”到“按工业标准开发 Go 后端服务”的跨越：能够独立设计合理的包目录结构，编写覆盖单元测试、表驱动测试、基准测试与模糊测试的完整代码，并基于标准库搭建可配置、可观测、连接数据库的生产风格 HTTP REST API。

### 2. 核心知识点
- **Go Modules & Project Structure**：语义化版本（SemVer）、`internal/` 私有包封装边界、`cmd/` 与 `pkg/`（或扁平功能包）的克制分层，避免过度嵌套。
- **Package Design**：面向接口依赖反转、避免全局状态和 `init()` 滥用、清晰的包命名规范。
- **多层次测试体系**：
  - Unit Testing & **Table-driven Testing**（`t.Run` 子测试、`t.Parallel()`、`t.Helper()`、`httptest`）；
  - **Benchmark**：`testing.B` 与 Go 1.24+ `b.Loop()`、`-benchmem` 内存分配统计；
  - **Fuzz Testing**：`testing.F` 模糊测试与边界输入挖掘；
  - 安全漏洞扫描：`govulncheck`。
- **Logging & Configuration**：使用官方结构化日志 `log/slog`（JSON/Text Handler、动态日志级别）；配置加载（环境变量 + YAML/JSON 配置结构体校验）。
- **Database / SQL**：标准库 `database/sql`、`sql.DB` 连接池参数（`SetMaxOpenConns`、`SetMaxIdleConns`、`SetConnMaxLifetime`）、预处理语句、事务边界与防 SQL 注入。
- **HTTP Server & REST API & Middleware & Context**：Go 1.22+ 增强版 `http.ServeMux`（方法匹配与路径参数）、JSON 严格编解码、洋葱模型 HTTP Middleware（日志、Panic Recover、鉴权、超时控制）、`context.Context` 请求级超时与元数据透传。

### 3. 推荐官方资料
- [Go Modules 官方文档目录](https://go.dev/doc/modules/)
- [Tutorial: Accessing a relational database](https://go.dev/doc/tutorial/database-access)
- [Go Fuzzing 官方指南](https://go.dev/doc/security/fuzz/)
- [Tutorial: Getting started with fuzzing](https://go.dev/doc/tutorial/fuzz)
- [Tutorial: Find and fix vulnerable dependencies with govulncheck](https://go.dev/doc/tutorial/govulncheck)

### 4. 练习内容
- 为一个 URL 解析或配置解析模块编写包含至少 8 组边界用例的 Table-driven 测试、1 个 `b.Loop()` Benchmark 和 1 个 `Fuzz` 测试。
- 使用 `log/slog` 实现带请求 `request_id` 上下文字段的结构化日志中间件。
- 编写基于 `httptest.NewServer` / `httptest.NewRecorder` 的 HTTP 集成测试，覆盖正常返回、参数校验 400、内部错误 500 与超时取消场景。

### 5. 阶段项目
- **项目 2**：[基于标准库的 HTTP 任务管理服务（`02-http-task-api`）](./projects/phase-1-mini-projects.md#项目-2基于标准库的-http-任务管理服务02-http-task-api)

### 6. 阶段验收标准
- [ ] `02-http-task-api` 不依赖重型第三方 Web 框架，完全用标准库 `net/http` + `database/sql` 实现核心路由与持久化；
- [ ] 包含完善的 `internal/` 包边界、Table-driven 单元测试、`Fuzz` 测试以及 `go test -race -cover ./...` 报告；
- [ ] 接口超时时能正确通过 `r.Context()` 终止下游数据库查询。

---

## Stage 4：并发与网络编程（核心重点）

**状态**：`Planned`

### 1. 学习目标
掌握 Go 最核心的并发与网络编程能力：能够正确编排多 Goroutine 生命周期，杜绝 Goroutine 泄漏与数据竞争，熟练构建 Worker Pool、限流器、长连接网络服务以及零丢包优雅停机（Graceful Shutdown）。

### 2. 核心知识点
- **Goroutine & Channel & Select**：无缓冲 vs 有缓冲 Channel 语义、关闭 Channel 的单发送方原则、`select` 多路复用与防空转、`nil` Channel 在 `select` 中动态禁用分支的工程技巧。
- **同步原语**：`sync.Mutex`、`sync.RWMutex`、`sync.WaitGroup`、`sync.Once`、`sync/atomic`（无锁原子操作）以及 `golang.org/x/sync/errgroup` 和 `singleflight`。
- **Context Cancellation**：`WithCancel`、`WithTimeout`、`WithDeadline`、`WithCancelCause`，理解**如何保证子 Goroutine 收到取消信号后在有限时间内干净退出**。
- **经典并发模式**：**Worker Pool**（有界并发工作池控制上游背压）、Pipeline 扇入扇出（Fan-out / Fan-in）、**Rate Limiting**（令牌桶 `golang.org/x/time/rate` 与滑动窗口）。
- **网络编程基础**：TCP/UDP Socket 编程（粘包拆包长度前缀协议、读写 Deadline 设定）、HTTP/HTTPS 客户端连接池复用（避免默认 `http.DefaultClient` 无超时和连接泄漏陷阱）、WebSocket 双向长连接心跳保活。
- **Graceful Shutdown & 并发测试**：监听 `SIGINT`/`SIGTERM` 信号、停止接收新请求 -> 等待在途任务排空 -> 超时强制收尾；熟练使用 `-race` 数据竞争检测器与 Go 1.25+ `testing/synctest` 进行确定性并发时间测试。

### 3. 推荐官方资料
- [Go Concurrency Patterns: Pipelines and cancellation](https://go.dev/blog/pipelines)
- [Go Concurrency Patterns: Context](https://go.dev/blog/context)
- [Introducing the Go Race Detector](https://go.dev/blog/race-detector)
- [Go by Example（并发与网络章节）](https://gobyexample.com/)

### 4. 练习内容
- 手写实现一个支持 `MaxWorkers`、任务队列背压和 `Shutdown(ctx)` 排空的有界 Worker Pool，并用 `-race` 压测验证无竞争、无 Goroutine 泄漏。
- 手写一个基于 TCP 的自定义长度前缀（Length-Prefixed）帧通信 Echo Client/Server，并处理半包/粘包与超时断开。
- 对比测试未正确 `resp.Body.Close()` 时对 `http.Transport` 连接复用的破坏以及 Goroutine 数量飙升现象。

### 5. 阶段项目
- **项目 3**：[受控并发网页抓取器（`03-concurrent-crawler`）](./projects/phase-1-mini-projects.md#项目-3受控并发网页抓取器03-concurrent-crawler)
- **项目 4**：[轻量级并发任务调度器（`04-mini-task-scheduler`）](./projects/phase-1-mini-projects.md#项目-4轻量级并发任务调度器04-mini-task-scheduler)

### 6. 阶段验收标准
- [ ] 项目 3 与项目 4 均在 `go test -race ./...` 下 100% 通过，并发压测前后通过 `runtime.NumGoroutine()` 验证无 Goroutine 泄漏；
- [ ] 收到进程退出信号时，两个项目均能在指定宽限期内完成在途任务收尾并释放句柄；
- [ ] 能够针对特定场景清晰说明何时选 Channel 通信、何时选 Mutex 共享状态。

---

## Stage 5：云原生与分布式系统

**状态**：`Planned`

### 1. 学习目标
把单机 Go 服务推向分布式与云原生生产环境：熟练使用 Protobuf/gRPC 进行跨服务通信，掌握消息队列、Redis 分布式协调、容器化与 Kubernetes 部署，以及生产环境必备的 Metrics/Logging/Tracing 可观测性三支柱。

### 2. 核心知识点
- **Docker 与容器化**：多阶段构建（Multi-stage Build）、静态编译 `CGO_ENABLED=0`、基于 `distroless` 或 `alpine` 的极简安全镜像。
- **Kubernetes 核心实践**：Pod 生命周期、`Deployment`、`Service`、`ConfigMap`/`Secret`、基于 HTTP/gRPC 的 **Liveness / Readiness Health Check** 探针，以及 Go 1.25+ 容器感知 `GOMAXPROCS` 对 CPU 限流（CPU Throttling）的缓解作用。
- **Protobuf & gRPC**：`.proto` 契约定义与代码生成、Unary / Client Streaming / Server Streaming / Bidirectional Streaming、Interceptor 拦截器链、Deadline 级联超时传递、标准 `grpc_health_v1` 健康检查。
- **分布式系统关键组件**：
  - **Service Discovery**：服务注册、心跳保活与客户端负载均衡思路；
  - **Redis & 分布式锁**：分布式缓存防穿透/击穿/雪崩、基于 Lease/TTL 的锁与幂等性保障；
  - **Message Queue & Distributed Task Scheduling**：基于 NATS JetStream 或 Redis Streams 的发布订阅、至少一次投递、消费者组、指数退避重试与死信队列（DLQ）。
- **Observability（可观测性）**：Metrics（Prometheus `Counter`/`Gauge`/`Histogram` 暴露 `/metrics`）、Logging（`log/slog` 注入 `trace_id`）、Tracing（OpenTelemetry Go SDK 跨 HTTP/gRPC 传播 Trace Context）。

### 3. 推荐官方资料
- [gRPC Go 官方快速上手与教程](https://grpc.io/docs/languages/go/quickstart/)
- [Go 官方博客（网络与工具链专题）](https://go.dev/blog/)
- [pkg.go.dev（标准库与云原生生态包文档检索）](https://pkg.go.dev/)

### 4. 练习内容
- 为一个 Go 服务编写多阶段 `Dockerfile`（将镜像体积压缩至 < 30 MB），配合 `docker-compose.yml` 一键拉起服务、Redis 与 Prometheus。
- 实现一个同时暴露 HTTP `/healthz`（区分 `/livez` 与 `/readyz`）、`/metrics` 并能向上游传递 OpenTelemetry `traceparent` 请求头的服务示例。

### 5. 阶段项目
- **项目 5**：[gRPC 元数据与配置微服务（`05-grpc-kv-service`）](./projects/phase-1-mini-projects.md#项目-5grpc-元数据与配置微服务05-grpc-kv-service)
- **阶段二（三选二或全量完成）**：
  - [高并发 API 网关服务（`06-high-concurrency-api-gateway`）](./projects/phase-2-intermediate-projects.md#项目-6高并发-api-网关服务06-high-concurrency-api-gateway)
  - [具备可观测性的分布式任务调度服务（`07-observable-dist-scheduler`）](./projects/phase-2-intermediate-projects.md#项目-7具备可观测性的分布式任务调度服务07-observable-dist-scheduler)
  - [可靠异步消息处理系统（`08-async-message-processor`）](./projects/phase-2-intermediate-projects.md#项目-8可靠异步消息处理系统08-async-message-processor)

### 6. 阶段验收标准
- [ ] 完成 `05-grpc-kv-service` 及至少两个阶段二中型工程项目；
- [ ] 所有分布式服务均具备 `Health Check`、结构化日志、Prometheus 核心指标（QPS、错误率、P99 耗时）与 Docker 化运行能力；
- [ ] 在模拟节点异常重启或下游超时的故障演练下，系统能保证任务不丢失或不产生重复脏数据。

---

## Stage 6：AI Infrastructure

**状态**：`Planned`

### 1. 学习目标
立足 Go 在 AI 基础设施中的真实生态位，**不重复造成熟的 Python 算法框架轮子**，而是使用 Go 构建高并发、强隔离、可观测、可持久化的 **Agent 后端运行时、工具执行网关与 MCP 基础设施**。

### 2. 核心知识点
- **LLM API Integration**：OpenAI-compatible REST/Streaming 协议适配、可插拔 `Provider Adapter` 接口抽象（支持对接云端 API 与本地 Ollama 推理端点）、结构化输出解析与流式响应透传。
- **Agent Backend 职责拆分**：清晰划分状态机编排、对话记忆持久化、上下文窗口预算控制与模型推理代理边界。
- **Tool Registry & Tool Calling**：基于 JSON Schema 的工具声明注册、入参严格反序列化校验、**显式工具白名单与最小权限控制**（严禁默认开放任意命令/代码执行）。
- **MCP Server & Client**：理解 Model Context Protocol（JSON-RPC 2.0），使用官方 `modelcontextprotocol/go-sdk` 或 `mark3labs/mcp-go` 暴露标准化的 Tools / Resources / Prompts，打通 `stdio` 与 `Streamable HTTP` / `SSE` 传输。
- **Streaming Response**：SSE（Server-Sent Events）分块流式输出（`http.Flusher`）、下游断连时即时取消上游 LLM 流式请求以节省 Token 成本。
- **Async Task Execution & Task Queue**：长耗时 Agent 工作流转异步执行、任务状态机持久化（`Pending -> Running -> Completed/Failed/Cancelled`）、结果轮询与 Webhook/SSE 订阅。
- **Retry / Timeout / Rate Limiting / Concurrent Agent Execution**：分级超时控制（单步工具超时 vs 整轮 Agent 总预算超时）、按租户/API Key 维度的请求速率（RPS）与 Token 配额限流、多 Agent 子任务并发受控调度及 **Runtime Resource Management**（工作池上限、单次工具输出截断、沙箱子进程回收）。

### 3. 推荐官方与生态核验资料
- [MCP 官方 Go SDK（`modelcontextprotocol/go-sdk`）](https://github.com/modelcontextprotocol/go-sdk)
- [CloudWeGo Eino（生产级 Go Agent 编排框架）](https://github.com/cloudwego/eino)
- [Maxim Bifrost（纯 Go AI/MCP 网关参考实现）](https://github.com/maximhq/bifrost)
- [Ollama（Go 控制面 + 本地推理引擎参考架构）](https://github.com/ollama/ollama)

### 4. 练习内容
- 使用 Go 编写一个极简 SSE 代理服务器：从模拟上游逐 Token 读取响应并流式转发给客户端，当客户端提前断开连接时验证上游请求在 100ms 内被 `Context` 取消。
- 使用官方 `modelcontextprotocol/go-sdk` 编写一个包含 2 个受控只读工具（如限目录文件读取、结构化日志检索）的本地 MCP Server，并编写集成测试校验非法越权路径被白名单拒绝。

### 5. 阶段项目
- **综合项目**：[Go-based Agent Runtime / Tool Execution Gateway（`09-agent-runtime-gateway`）](./projects/phase-3-agent-runtime-gateway.md)

### 6. 阶段验收标准
- [ ] 完成综合项目 `09-agent-runtime-gateway` 的核心闭环：HTTP/SSE 网关 + Tool Registry（白名单与 Schema 校验）+ 异步任务工作池 + 持久化状态 + 可插拔 LLM Adapter + 容器化部署；
- [ ] 具备完整安全护栏：未注册工具或越权参数无法被执行，单工具超时与输出大小上限生效；
- [ ] 具备 Prometheus 指标（工具调用成功率/耗时、活跃流连接数、上游 LLM 延迟）与结构化审计日志。

---

## Stage 7：Go 底层原理与性能优化

**状态**：`Planned`

### 1. 学习目标
在拥有前面六个阶段的真实服务端代码经验后，深入 Go Runtime 源码与诊断工具链，能够系统性定位 CPU 热点、堆内存膨胀、GC STW/Mark Assist 抖动、锁竞争与 Goroutine 阻塞瓶颈，并将优化前后的量化对比形成工程报告。

### 2. 核心知识点
- **Go Runtime 与启动引导**：Runtime 初始化流程、全局调度结构与运行时监控线程 `sysmon`。
- **Goroutine Scheduler & G-M-P Model**：`g`、`m`、`p` 数据结构、局部队列 LRQ 与全局队列 GRQ、Work Stealing、系统调用剥离与重绑定（`handoff`）、基于信号的异步抢占。
- **Garbage Collection**：并发三色标记清除算法、混合写屏障（Hybrid Write Barrier）、GC Pacer 触发步调、`GOGC` 与 `GOMEMLIMIT` 生产调优策略、如何排查并消除 GC Mark Assist 引起的长尾延迟。
- **Memory Allocation & Escape Analysis & Stack Growth**：TCMalloc 思想的 `mcache`/`mcentral`/`mheap` 分级分配、微小对象与大对象分配路径、连续栈（Contiguous Stack）按需二倍扩容与栈指针调整、热点路径消除不必要的堆逃逸。
- **Netpoller**：`runtime/netpoll` 如何对接 OS I/O 多路复用（`epoll`/`kqueue`/`IOCP`），将网络等待转化为 `G` 的 `park`/`goready` 状态切换。
- **Go Memory Model 精读**：结合编译器重排与硬件内存屏障，审视 `sync/atomic`、无锁环形队列等底层同步代码边界。
- **Profiling & Execution Trace & Benchmark Optimization**：
  - `net/http/pprof` 与 `runtime/pprof` 采集分析 **CPU Profile、Heap Profile（`inuse_space` vs `alloc_space`）、Goroutine Profile、Block & Mutex Contention Profile**；
  - `runtime/trace` + `go tool trace` 分析调度延迟、GC STW 与协程阻塞时间线；
  - 基于 `benchstat` 对比优化前后延迟与 `allocs/op`、`B/op`（如 `sync.Pool` 复用、预分配切片容量、零拷贝 `strings.Builder` / `bytes.Buffer` 复用）。

### 3. 推荐官方资料
- [Go Diagnostics（官方性能诊断总指南）](https://go.dev/doc/diagnostics)
- [A Guide to the Go Garbage Collector（官方 GC 调优指南）](https://go.dev/doc/gc-guide)
- [Profiling Go Programs（官方 pprof 教程）](https://go.dev/blog/pprof)
- [More powerful Go execution traces（新版低开销 Trace 详解）](https://go.dev/blog/execution-traces-2024)
- [Getting to Go: The Journey of Go's Garbage Collector](https://go.dev/blog/ismmkeynote)
- [The Go Memory Model](https://go.dev/ref/mem)

### 4. 练习内容
- 为自己之前开发的并发服务（如项目 6 或项目 9）制造一处真实的性能缺陷（例如：高频路径每请求分配大 Buffer 导致 GC 飙升、或全局粗粒度锁导致多核扩展性停滞），分别通过 `go tool pprof` 与 `go tool trace` 抓出元凶并验证修复收益。
- 对一段高频 JSON/文本协议解析代码做 3 轮 Benchmark 迭代优化，将每操作堆分配次数（`allocs/op`）从两位数压降至接近 0。

### 5. 阶段项目
- 不单开新业务项目，而是以 **“性能诊断与调优专项”** 回溯改造 **项目 6（高并发 API 网关）** 与 **项目 9（Agent Runtime Gateway）**，产出完整的压测基线与调优报告（`FlameGraph` / `alloc_space` / P99 延迟对比）。

### 6. 阶段验收标准
- [ ] 能够从源码层面讲清楚 `G-M-P` 调度、三色标记混合写屏障和 `Netpoller` 的协作流程；
- [ ] 能够独立在压测环境下使用 `pprof` 定位 CPU、Heap 内存分配、Goroutine 泄漏和 Mutex 锁竞争四类问题；
- [ ] 提交至少一份完整的真实项目性能优化前后量化对比报告（附带可复现 Benchmark 命令与数据）。
