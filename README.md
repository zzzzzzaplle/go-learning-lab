# Go Learning Lab

个人 Go 语言系统学习、工程实践与技术调研实验室。  
聚焦从 **工程开发能力（B）** 稳步过渡到 **底层运行时原理（C）**，重点围绕 **云原生、分布式系统与 AI Infrastructure** 方向建设可验证的代码实践体系。

> 当前仓库状态：已完成初始化调研、路线图设计、项目规划与权威资源索引（检索基准日期：`2026-12-16`）。所有学习阶段与工程项目均保持 `Planned` 状态，随实际推进持续更新。

---

## 1. 项目介绍

`go-learning-lab` 不是一份静态的“八股文笔记合集”，也不是把 Rust 或其他语言路线生搬硬套过来的语法清单。本仓库围绕 Go 语言最真实的工业定位展开：

- **先写好工程，再深挖底层**：先通过小型 CLI、标准库 Web API、并发爬虫、任务调度器和 gRPC 服务掌握地道 Go 工程写法，再深入 Runtime `G-M-P`、GC、`Netpoller` 与 `pprof` 性能剖析。
- **聚焦 Go 的核心战场**：在云原生基础设施、高并发网络后端、以及 AI Infrastructure 中的 **服务网关、MCP 协议基础设施与 Agent Execution Runtime** 上建立工程壁垒，不重复造 Python 算法轮子。
- **严格保持工程真实性**：每个独立项目采用独立 `go.mod` 隔离；所有外部参考链接与生态调研均经过核验；学习日志与项目状态只记录真实完成的工作。

---

## 2. Learning Goals

通过本实验室的系统训练，逐步建立以下五项核心工程能力：

1. **独立工程开发能力**：熟练运用 Go 标准库、Module 依赖治理、表驱动测试与模糊测试，独立交付结构清晰的工程项目。
2. **高并发网络与后端构建能力**：精通 Goroutine、Channel、Sync 原语、`Context` 取消传播、Worker Pool、限流与优雅停机，写出无数据竞争、无协程泄漏的高并发服务。
3. **云原生与分布式系统理解**：掌握 Docker、Kubernetes、gRPC/Protobuf、分布式任务调度、消息队列与可观测性三支柱（Metrics / Logging / Tracing）。
4. **AI Infrastructure 后端研发能力**：能够使用 Go 构建生产级 **AI Agent Backend、受控白名单 Tool Gateway、MCP Server 与流式并发执行运行时**。
5. **Runtime 底层原理与性能优化能力**：深入理解 Go Runtime、Scheduler（`G-M-P`）、Garbage Collector、Memory Model 与 `Netpoller`，能够利用 `pprof` 与 Execution Trace 定位并解决真实性能瓶颈。

---

## 3. Learning Roadmap

完整阶段目标、知识点、官方资料、练习与验收标准见：[ROADMAP.md](./ROADMAP.md)

| 阶段 | 学习主题 | 核心侧重 | 状态 |
|---|---|---|---|
| [Stage 0](./ROADMAP.md#stage-0开发环境与工具链) | 开发环境与工具链 | `go env`、`go mod`、`go test`、`go fmt`、`go vet`、IDE 调试 | `Planned` |
| [Stage 1](./ROADMAP.md#stage-1go-语言基础) | Go 语言基础 | 类型系统、组合、隐式接口、显式错误处理、泛型 | `Planned` |
| [Stage 2](./ROADMAP.md#stage-2go-核心机制) | Go 核心机制 | Slice/Map/Interface 内部结构、逃逸分析、`defer`、Memory Model | `Planned` |
| [Stage 3](./ROADMAP.md#stage-3工程开发能力) | 工程开发能力 | 项目分层、Table-driven / Benchmark / Fuzz 测试、`slog`、SQL、`net/http` | `Planned` |
| [Stage 4](./ROADMAP.md#stage-4并发与网络编程核心重点) | 并发与网络编程 | Goroutine、Channel、Mutex/Atomic、`Context`、Worker Pool、TCP/HTTP/WS | `Planned` |
| [Stage 5](./ROADMAP.md#stage-5云原生与分布式系统) | 云原生与分布式系统 | Docker、K8s、gRPC、服务发现、分布式调度、MQ、Redis、可观测性 | `Planned` |
| [Stage 6](./ROADMAP.md#stage-6ai-infrastructure) | AI Infrastructure | LLM Gateway、Agent Backend、白名单 Tool Registry、MCP Server、SSE、并发运行时 | `Planned` |
| [Stage 7](./ROADMAP.md#stage-7go-底层原理与性能优化) | Go 底层原理与性能优化 | `G-M-P`、GC、内存分配、Netpoller、`pprof`、Execution Trace 调优 | `Planned` |

---

## 4. Repository Structure

```text
go-learning-lab/
├── README.md                              # 仓库总览与导航入口
├── ROADMAP.md                             # Stage 0–7 完整学习路线与验收标准
├── LEARNING_LOG.md                        # 学习日志模板与真实记录归档
├── notes/
│   └── README.md                          # 知识笔记目录与编写规范
├── exercises/
│   └── README.md                          # 阶段练习代码目录与测试规范
├── projects/
│   ├── README.md                          # 入门/进阶/综合项目总索引（独立 go.mod 规范）
│   ├── phase-1-mini-projects.md           # 第一阶段：5 个小型入门项目规划
│   ├── phase-2-intermediate-projects.md   # 第二阶段：3 个中型工程项目规划
│   └── phase-3-agent-runtime-gateway.md   # 第三阶段：Agent Runtime / Tool Gateway 综合规划
├── research/
│   ├── README.md                          # 调研说明与数据口径规范
│   ├── industry-overview.md               # Go 技术价值、Runtime 概览与局限分析
│   ├── ecosystem-map.md                   # 云原生、分布式与 AI Infra 开源生态核验图谱
│   ├── job-market.md                      # 中国大陆与全球 Go 就业市场调研
│   └── go-vs-rust.md                      # Go 与 Rust 分工与学习路径辨析
├── resources/
│   ├── README.md                          # 分层资源索引总览
│   ├── official-docs.md                   # Go 官方文档与诊断指南入口
│   ├── books.md                           # 权威技术书籍清单
│   ├── articles.md                        # Go 官方博客深度文章精选
│   ├── courses.md                         # 交互式教程与 TDD 练习课程
│   ├── videos.md                          # 官方频道与 GopherCon 专题演讲指引
│   └── open-source-projects.md            # 分阶段开源源码导读清单
└── templates/
    ├── learning-note.md                   # 学习笔记标准模板
    ├── project-readme.md                  # 项目 README 标准模板
    └── research-note.md                   # 技术调研标准模板
```

---

## 5. Projects

项目实践遵循 **小项目积累 → 中型工程项目 → 综合项目** 路径，所有项目均规划独立 `go.mod` 与完整验收标准。详见 [projects/README.md](./projects/README.md)。

- **第一阶段（入门小型项目）**：[phase-1-mini-projects.md](./projects/phase-1-mini-projects.md) — `01-cli-log-analyzer`、`02-http-task-api`、`03-concurrent-crawler`、`04-mini-task-scheduler`、`05-grpc-kv-service`（均为 `Planned`）。
- **第二阶段（进阶中型项目）**：[phase-2-intermediate-projects.md](./projects/phase-2-intermediate-projects.md) — `06-high-concurrency-api-gateway`、`07-observable-dist-scheduler`、`08-async-message-processor`（均为 `Planned`）。
- **第三阶段（综合项目）**：[phase-3-agent-runtime-gateway.md](./projects/phase-3-agent-runtime-gateway.md) — `09-agent-runtime-gateway`（Go-based Agent Runtime / Tool Execution Gateway，采用白名单工具权限控制，状态 `Planned`）。

---

## 6. Research

在制定学习路线前已完成第一阶段技术与就业市场调研（检索基准日期：`2026-12-16`），详见 [research/README.md](./research/README.md)：

- [industry-overview.md](./research/industry-overview.md) — Go 的设计哲学、Go 1.24–1.27 演进、与 Python/Java/C++/Rust 对比、AI Infra 职责边界及明确不足；
- [ecosystem-map.md](./research/ecosystem-map.md) — 云原生（K8s/Moby/Prometheus/etcd/Terraform/Caddy/Traefik）、网络分布式（gRPC-Go/NATS/Temporal/Asynq）与 AI Infra（Eino/MCP Go SDKs/Bifrost/Higress/Ollama/Milvus/Volcano/KubeRay）开源项目实测核验图谱；
- [job-market.md](./research/job-market.md) — 中国大陆与全球 Go 岗位结构、实测招聘采样、实习/校招/社招薪资口径与 7 大就业核心问题解答；
- [go-vs-rust.md](./research/go-vs-rust.md) — Go 与 Rust 在现代基础设施中的控制面/数据面分工，及为何不照搬 Rust 学习路线。

---

## 7. Resources

坚持**官方文档优先**，所有外部链接均已于 `2026-12-16` 实测核验可访问。详见 [resources/README.md](./resources/README.md)：

- [官方文档](./resources/official-docs.md) | [经典书籍](./resources/books.md) | [官方博客文章](./resources/articles.md) | [交互课程与练习](./resources/courses.md) | [会议视频频道](./resources/videos.md) | [开源源码导读](./resources/open-source-projects.md)

---

## 8. Learning Log

- 每日/每次实验记录与阶段进展模板见：[LEARNING_LOG.md](./LEARNING_LOG.md)
- 配套记录模板目录：[templates/](./templates/learning-note.md) · [notes/README.md](./notes/README.md) · [exercises/README.md](./exercises/README.md)
