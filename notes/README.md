# 学习笔记（Notes）

本目录用于系统沉淀在学习 Go 语言基础、核心机制、并发网络、云原生、AI Infrastructure 与 Runtime 底层原理过程中整理的技术笔记。

## 建议目录组织（随学习进度按需创建）

```text
notes/
├── README.md
├── 00-toolchain/        # Stage 0：Go 安装、go env、go mod、工具链
├── 01-basics/           # Stage 1：类型系统、接口、错误处理、泛型
├── 02-core-mechanics/   # Stage 2：Slice、Map、Interface、Escape Analysis、Memory Model
├── 03-engineering/      # Stage 3：测试（Table/Bench/Fuzz）、slog、SQL、net/http
├── 04-concurrency-net/  # Stage 4：Goroutine、Channel、Context、Worker Pool、TCP/HTTP
├── 05-cloud-native/     # Stage 5：gRPC、Docker、K8s、Observability、分布式协调
├── 06-ai-infra/         # Stage 6：AI Gateway、MCP Server、Agent Runtime、流式与限流
└── 07-runtime-perf/     # Stage 7：G-M-P、GC、Netpoller、pprof、Execution Trace
```

## 笔记编写规范

1. **拒绝流水账搬运文档**：用自己的直白语言讲清“为什么这样设计”、“适用边界在哪里”、“什么情况下会踩坑”。
2. **必须附最小可复现示例或验证命令**：尤其是机制类笔记（如逃逸分析、接口 `typed-nil`、竞态检测），尽量引用 `../exercises/` 中的可运行测试代码。
3. **统一格式**：新增笔记请基于 [学习笔记模板](../templates/learning-note.md) 创建。
