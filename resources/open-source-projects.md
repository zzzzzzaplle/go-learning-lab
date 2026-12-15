# 代表性开源项目源码导读索引（Open Source Projects）

> 检索与核验日期：2026-12-16（所有 GitHub 地址均已在 `research/ecosystem-map.md` 中核验处于活跃维护状态）

读开源代码最忌讳一上来打开 `kubernetes/kubernetes` 几十万行代码漫无目的地看。建议**按项目体量从小到大、先看应用与组件、再看基础设施内核**，带着明确问题切入核心目录。

---

## 分阶段源码学习清单

| 名称 | 链接 | 类型 | 适用阶段 | 推荐原因（含建议切入点） | 难度 |
|---|---|---|---|---|---|
| Asynq（分布式任务队列） | https://github.com/hibiken/asynq | 分布式基础组件 | Stage 4–5 | 代码量适中、结构极其清爽，非常适合学习基于 Redis 的异步任务入队、并发 Worker 调度、超时心跳与重试逻辑（推荐看 `processor.go` 与 `server.go`） | 进阶 |
| mark3labs/mcp-go | https://github.com/mark3labs/mcp-go | AI 协议 SDK | Stage 6 | 高活跃 MCP Go SDK，切入点看 `mcp/` 与 `server/` 目录，学习如何用 Go 结合 JSON Schema 注册工具、处理 `stdio`/`SSE` 双向传输 | 进阶 |
| MCP Official Go SDK | https://github.com/modelcontextprotocol/go-sdk | AI 官方协议 SDK | Stage 6 | 由 MCP 官方与 Google 协作维护，适合对照学习最新的官方规范接口设计、Session 管理与传输抽象 | 进阶 |
| CloudWeGo Eino | https://github.com/cloudwego/eino | AI Agent 编排框架 | Stage 6 | 适合学习 Go 泛型在强类型有向图工作流（`compose/`）、流式输出拼接（`schema/stream.go`）以及回调切面中的工程落地 | 进阶–深入 |
| Maxim Bifrost | https://github.com/maximhq/bifrost | AI 服务网关 | Stage 6–7 | 纯 Go 高性能 LLM/MCP 网关，适合研究低开销流式代理转发、多模型故障转移（Failover）与熔断限流实现 | 进阶–深入 |
| Caddy | https://github.com/caddyserver/caddy | Web 服务器 / 反向代理 | Stage 4–5 | 展示如何把标准库 `net/http` 发挥到极致，重点学习零停机配置热重载与模块化生命周期注册 | 进阶–深入 |
| gRPC-Go | https://github.com/grpc/grpc-go | RPC 框架 | Stage 5 / Stage 7 | 学习 HTTP/2 多路复用帧处理、客户端负载均衡（`balancer/`）以及 Interceptor 中间件机制的工业级实现 | 深入 |
| etcd | https://github.com/etcd-io/etcd | 分布式 KV 存储 | Stage 5 / Stage 7 | 重点读 `raft/` 子目录，体会“纯算法状态机与网络/磁盘 I/O 彻底解耦”的 Go 架构美学 | 深入 |
| Prometheus | https://github.com/prometheus/prometheus | 监控与时序数据库 | Stage 5 / Stage 7 | 学习 `tsdb/` 引擎如何为减轻 Go GC 压力而优化内存对象布局，以及大规模指标采集并发控制 | 深入 |
| Ollama | https://github.com/ollama/ollama | 本地 AI 服务化运行时 | Stage 6 | 观察“Go 控制面（`server/` 调度与 API）+ C++/CUDA 推理引擎（`llama/`）”在真实超级热门项目中的边界划分与进程管理 | 深入 |
| Kubernetes（重点看 `client-go`） | https://github.com/kubernetes/kubernetes | 云原生编排平台 | Stage 5 / Stage 7 | 不必通读全库，先从 `staging/src/k8s.io/client-go/tools/cache/` 入手，吃透 `Informer` + `DeltaFIFO` + `Workqueue` 事件驱动架构 | 深入 |
