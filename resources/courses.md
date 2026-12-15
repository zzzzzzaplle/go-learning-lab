# 高质量课程与实战练习（Courses & Interactive Labs）

> 链接核验日期：2026-12-16（全部链接均已实测返回 HTTP 200）

看懂语法不等于写得出可靠代码。以下资源强调**“写测试驱动理解、靠小练习形成肌肉记忆”**，适合穿插在 Stage 0–5 的每日编码训练中。

---

## 课程与练习平台清单

| 名称 | 链接 | 类型 | 适用阶段 | 推荐原因 | 难度 |
|---|---|---|---|---|---|
| A Tour of Go | https://go.dev/tour/ | 官方交互式教程 | Stage 0–1 | 官方浏览器沙箱，每章带小练习（等价二叉树、并发爬虫雏形），非常适合第 1–2 天快速通关基础语法 | 入门 |
| Go by Example | https://gobyexample.com/ | 交互式代码速查与练习 | Stage 1–4 | 用极简可运行的带注释代码片段覆盖从变量、Panic/Defer 到 Worker Pool、Rate Limiting、Atomic 的全部常用特性 | 入门–进阶 |
| Learn Go with Tests | https://quii.gitbook.io/learn-go-with-tests | 开源 TDD 实战课程 | Stage 1 / Stage 3–4 | 强烈推荐：用测试驱动开发（TDD）的方式教你学 Go 基础、接口、Mock、并发与 HTTP 服务，天然养成写表驱动测试的习惯 | 入门–进阶 |
| Exercism — Go Track | https://exercism.org/tracks/go | 编程题库与代码评审平台 | Stage 1–2 / Stage 4 | 题型设计贴近地道 Go 惯用法（切片、字符串、并发安全），提交后可对比社区高质量解法并获得志愿导师 Review | 入门–进阶 |
| Go Official Tutorial: Getting Started | https://go.dev/doc/tutorial/getting-started | 官方动手教程 | Stage 0 | 5 分钟走通本地第一个 Go Module 的初始化、第三方包引入与运行 | 入门 |
| Go Official Tutorial: Create a Go module | https://go.dev/doc/tutorial/create-module | 官方动手教程 | Stage 0–1 | 覆盖多模块协作、错误返回及首个 `*_test.go` 单元测试编写 | 入门 |
| Go Official Tutorial: Accessing a relational database | https://go.dev/doc/tutorial/database-access | 官方动手教程 | Stage 3 | 演示标准库 `database/sql` 连接、参数化防注入查询与单行/多行结果扫描 | 进阶 |
| Go Official Tutorial: Getting started with fuzzing | https://go.dev/doc/tutorial/fuzz | 官方动手教程 | Stage 3 | 实际动手编写 `FuzzReverse` 测试，体验 Go 原生模糊测试自动发现 UTF-8 边界 Bug 的过程 | 进阶 |
| Go Official Tutorial: Find and fix vulnerable dependencies with govulncheck | https://go.dev/doc/tutorial/govulncheck | 官方安全教程 | Stage 3 / Stage 5 | 学会用官方漏洞扫描工具 `govulncheck` 检查依赖链中真正被调用路径触及的 CVE 风险 | 进阶 |
| gRPC Go Quickstart | https://grpc.io/docs/languages/go/quickstart/ | 官方框架教程 | Stage 5 | 对应 Stage 5 与项目 05，从零安装 `protoc` 插件、生成代码并跑通首个 Go gRPC Client/Server | 进阶 |
