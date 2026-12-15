# 练习代码库（Exercises）

本目录用于存放各学习阶段的语法验证、核心机制实验、并发模式小练习与 Benchmark 微基准测试代码。

## 目录规划（按阶段按需创建）

```text
exercises/
├── README.md
├── 00-toolchain/        # Stage 0：首个模块初始化与基础命令行验证
├── 01-basics/           # Stage 1：语法、接口、错误处理、泛型与 Exercism 练习
├── 02-core-mechanics/   # Stage 2：Slice 扩容、Map、typed-nil、gcflags 逃逸实验
├── 03-engineering/      # Stage 3：Table-driven / Fuzz / Benchmark / httptest 练习
├── 04-concurrency-net/  # Stage 4：Worker Pool、限流、TCP 拆包、优雅退出实验
├── 05-cloud-native/     # Stage 5：Protobuf/gRPC 最小示例、Prometheus/OTel 埋点实验
├── 06-ai-infra/         # Stage 6：SSE 流式取消代理、受控只读 MCP Server 最小实验
└── 07-runtime-perf/     # Stage 7：pprof、trace 复现案例与零分配 Benchmark 优化实验
```

## 工程规范（重要）

1. **按阶段独立 Module**：每个阶段子目录（例如 `exercises/01-basics/`）在开始练习时自行执行 `go mod init` 维护独立的 `go.mod`，避免将所有实验代码与第三方测试依赖混入单个全局模块。
2. **以测试驱动验证**：所有机制实验和算法练习优先以 `*_test.go` 形式编写，确保随时可用以下命令一键回归：
   ```powershell
   go fmt ./...
   go vet ./...
   go test -v -race ./...
   ```
3. **当前状态**：仓库处于初始化阶段，尚未在本地写入未运行的练习代码；将在 Stage 0 工具链就绪后逐步提交可运行验证代码。
