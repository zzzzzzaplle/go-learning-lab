# 视频教程与顶级技术会议演讲（Videos）

> 链接核验日期：2026-12-16（所列官方及主办方频道链接均实测 HTTP 200 可访问；为确保链接长期有效，不杜撰或硬编码未经核验的单个视频短链，请在官方频道内按以下专题名称检索观看）

Go 社区每年最精华的架构思想和 Runtime 内幕讲解，大量沉淀在 **GopherCon** 与 **Go 官方频道** 的技术演讲中。

---

## 核心官方视频渠道

| 名称 | 链接 | 类型 | 适用阶段 | 推荐原因 | 难度 |
|---|---|---|---|---|---|
| The Go Programming Language（YouTube 官方频道） | https://www.youtube.com/@golang | 官方视频频道 | Stage 0–7 | Go 团队官方频道，发布版本特性解读、Go 语言设计原则与标准库深度分享（含 Rob Pike 等核心作者演讲） | 入门–深入 |
| Gopher Academy（GopherCon 官方频道） | https://www.youtube.com/@GopherAcademy | 顶级会议视频库 | Stage 2–7 | 收录历届 GopherCon 大会一线工程演讲，涵盖 Scheduler 底层剖析、Channel 源码、高并发服务端架构与 AI/云原生实战 | 进阶–深入 |

---

## 强烈建议在频道内检索观看的专题清单

| 专题关键词（用于频道内检索） | 对应学习阶段 | 核心收获 | 难度 |
|---|---|---|---|
| *Concurrency is not Parallelism*（Rob Pike） | Stage 4 | 用最直白的图形讲清“并发（结构设计）”与“并行（硬件执行）”的本质区别，建立 Go 并发设计世界观 | 入门–进阶 |
| *Go Concurrency Patterns* / *Advanced Go Concurrency Patterns*（Sameer Ajmani） | Stage 4 | 深入理解 `select` 超时、扇入扇出、退出协调及真实生产级并发控制套路 | 进阶 |
| *Understanding Channels* / *The Scheduler Saga*（Kavya Joshi，GopherCon） | Stage 2 / Stage 7 | GopherCon 公认口碑最好的底层系列演讲：用直观模型拆解 `hchan` 环形队列阻塞唤醒与 `G-M-P` 调度器工作窃取 | 深入 |
| *How Do You Structure Your Go Apps*（Kat Zien，GopherCon） | Stage 3 | 对比扁平结构、按功能分包、DDD 与 Hexagonal 架构在 Go 项目里的工程取舍，避免过度分层 | 进阶 |
| *GopherCon Profiling / Execution Tracer / Memory Optimization* 系列演讲 | Stage 7 | 学习一线工程师如何在生产服务中使用 `pprof` 与 `go tool trace` 抓出真实长尾延迟问题 | 深入 |
