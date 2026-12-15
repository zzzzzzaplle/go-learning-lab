# 项目编号 - 项目名称

- **项目状态**：`Planned` | `In Progress` | `Completed`
- **对应学习阶段**：Stage X
- **独立 Go Module**：`github.com/zzzzzzaplle/go-learning-lab/projects/<dir-name>`

---

## 1. 项目背景与解决的问题

说明项目要解决的具体工程痛点，以及为什么适合放在当前阶段实现。

## 2. 技术选型与模块边界

- 语言版本：Go 1.xx+
- 核心标准库：
- 外部依赖（说明引入理由）：

## 3. 架构设计与目录结构

```text
<project-dir>/
├── go.mod
├── README.md
├── cmd/
└── internal/
```

（补充请求链路或并发调度架构图。）

## 4. 核心功能与安全边界

- 功能清单：
- 错误处理 / 超时取消 / 并发上限 / 安全限制说明：

## 5. 本地运行与验证方式

```powershell
# 运行静态检查与竞态测试
go vet ./...
go test -v -race ./...

# 启动服务或 CLI
go run ./cmd/...
```

## 6. 验收结果记录

- [ ] 验收条目 1（附实测输出摘要）
- [ ] 验收条目 2

## 7. 复盘与后续扩展方向

记录实际开发过程中踩过的坑、性能基线数据以及后续可演进方向。
