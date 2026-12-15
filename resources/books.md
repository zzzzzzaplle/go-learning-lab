# 权威技术书籍推荐（Books）

> 链接核验日期：2026-12-16（所列官网及作者官方配套代码仓库均已实测 HTTP 200 可访问）

选书原则：**只读公认经典，按阶段匹配**。基础阶段重在建立“Go 思维”，中后期重在并发安全、工程架构和避坑实战。

---

## 精选书单

| 名称 | 链接 | 类型 | 适用阶段 | 推荐原因 | 难度 |
|---|---|---|---|---|---|
| *Learning Go: An Idiomatic Approach to Real-World Go Programming*（第 2 版，Jon Bodner）配套官方代码库 | https://github.com/learning-go-book-2e | 权威技术书籍（O'Reilly，2024） | Stage 1–3 | 目前现代 Go 最好的系统入门与进阶教材之一，覆盖泛型、接口、上下文、模块与工程思维，适合有其他语言经验者快速建立地道 Go 写法 | 入门–进阶 |
| *The Go Programming Language*（Alan Donovan & Brian Kernighan）官网与源码库 | https://www.gopl.io/ （源码：https://github.com/adonovan/gopl.io ） | 经典计算机教材 | Stage 1–4 | Go 语言“圣经级”教材（又称《Go 程序设计语言》），对接口、并发模式和语言设计哲学的讲解极其深刻；阅读时建议配合新版本 Go Modules 使用 | 入门–进阶 |
| *100 Go Mistakes and How to Avoid Them*（Teiva Harsanyi）官方开源仓库 | https://github.com/teivah/100-go-mistakes | 工程实战与避坑指南（Manning） | Stage 2–4 / Stage 7 | 直接针对切片共享底层数组、`typed-nil`、`defer` 求值、Channel 泄漏、GC 与测试陷阱等 100 个真实生产坑逐一拆解，与 Stage 2 & 4 高度契合 | 进阶 |
| *Let's Go*（Alex Edwards） | https://lets-go.alexedwards.net/ | 实战工程书籍 | Stage 3 | 从零只用标准库 `net/http` 与 SQL 搭建一个结构清晰、带认证与安全防护的完整 Web 服务，完美对应 Stage 3 与项目 02 | 进阶 |
| *Let's Go Further*（Alex Edwards） | https://lets-go-further.alexedwards.net/ | 高阶后端工程书籍 | Stage 3–5 | *Let's Go* 续作，聚焦生产级 JSON REST API、并发限流、后台任务、结构化日志、优雅停机、Metrics 与容器部署，直接服务阶段二项目 | 进阶 |
| *Concurrency in Go*（Katherine Cox-Buday）官方示例代码库 | https://github.com/kat-co/concurrency-in-go-src | 并发专题书籍（O'Reilly） | Stage 4 | 专攻 Go 并发工程模式（Pipeline、扇入扇出、Heartbeat、并发限流与错误传播），帮你在写大型并发服务前建立扎实框架 | 进阶 |
