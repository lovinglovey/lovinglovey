<!--
  Hey! Thanks for stopping by.
  This profile README is the landing page for anyone who visits github.com/lovinglovey
-->

# Hi, I'm 齐天大圣 👋

**C# / .NET 后端工程师** — 我喜欢把复杂的业务问题，翻译成干净、可测试、可以长期演进的代码。

> 最享受的事情是：把一团乱麻梳理成清晰的抽象，然后看着它跑得又快又稳。

---

## 🔭 正在做

- 打磨 **Idiomatic C#** 编码习惯 —— 让意图显式表达，让隐式行为降到最少
- 探索 .NET 10 在高性能服务端的可能性
- 把工作中沉淀的通用能力，抽取成可复用的 .NET 组件

## 💻 技术栈

**语言与框架**
`C#` `.NET` `.NET 8 / 9 / 10` `ASP.NET Core` `Entity Framework Core` `MAUI`

**数据与存储**
`SQL Server` `PostgreSQL` `Redis` `MongoDB` `Elasticsearch`

**工程与运维**
`Docker` `Kubernetes` `CI/CD` `GitHub Actions` `Nginx` `Linux` `Prometheus` `Grafana`

**架构方法**
`Clean Architecture` `DDD` `CQRS` `Event-Driven` `Microservices` `API Gateway`

## 📦 我的开源项目

### [SharpGuard](https://github.com/lovinglovey/SharpGuard)

> Idiomatic C# primitives for results, errors and guard clauses.

零依赖、nullable 启用、全量测试覆盖的 .NET 基础组件库。提供 `Result<T>` 模式、
结构化 `Error` 与带参数名捕获的 `Guard` 守卫子句。

```csharp
using SharpGuard;

// 期望内的失败用 Result 表达，而不是抛异常
Result<Order> result = await _service.GetAsync(id, ct);

if (result.IsFailure)
{
    logger.LogWarning("Lookup failed: {Code}", result.Error!.Code);
    return;
}

// 边界处参数校验，参数名自动捕获
Guard.NotNull(order);
Guard.GreaterThan(rate, 0m);
```

`[NuGet](https://www.nuget.org/packages/SharpGuard)` · [源码与文档](https://github.com/lovinglovey/SharpGuard)

### [CompanyName.CleanArchTemplate](https://github.com/lovinglovey/CompanyName.CleanArchTemplate)

> A `dotnet new` template for production-ready .NET solutions: Clean Architecture + DDD.

生成一个依赖方向正确的企业级解决方案骨架：领域层零框架依赖、仓储接口由领域定义、
聚合根自己守住业务不变量、Application 层只放用例。生成即带 14 个通过的测试。

```bash
dotnet new install CompanyName.CleanArchTemplate
dotnet new cleanarch -n Acme.Sales
cd Acme.Sales && dotnet test
```

`[源码与文档](https://github.com/lovinglovey/CompanyName.CleanArchTemplate)` · CI 在 .NET 8 / 9 上验证「安装 → 生成 → 编译 → 测试」全链路

---

## ✂️ 代码片段（Gist）

- [C# 异步编程最佳实践](https://gist.github.com/lovinglovey/1f9ab874a71ae37d9bbe913372074246) —— CancellationToken 超时处理、链式取消、AsyncLazy 惰性异步初始化
- [C# 异步流 IAsyncEnumerable 实战](https://gist.github.com/lovinglovey/9605335e571cf431b70e5334e26fb993) —— 分批读取、并发受限并行处理、带背压的管道式消费

---

## 🏗️ 我相信的工程原则

| 原则 | 说明 |
|---|---|
| **显式优于隐式** | 类型、命名、依赖注入都要能读出来，而不是靠约定猜 |
| **可测试性是设计出来的** | 不是事后补的测试，是架构选择的结果 |
| **YAGNI** | 不为不存在的需求写代码，但为必然的变化留好接口 |
| **演进式架构** | 允许重构，但不允许不可逆的糟糕决策 |
| **小步提交，持续集成** | 保持主干永远可发布 |

## 📈 我关注的技术主题

`Clean Architecture` `DDD` `Source Generators` `Async/Await` `Performance Tuning` `Distributed Systems` `Dependency Injection` `Specification Pattern`

## 📫 找到我

- 💼 邮箱：[lovinglovey@hotmail.com](mailto:lovinglovey@hotmail.com)
- 🌐 个人站点：[https://lovinglovey.github.io/lovinglovey/](https://lovinglovey.github.io/lovinglovey/)
- 💬 欢迎交流 C# / .NET 架构、工程实践，或者任何有意思的技术问题
- ✂️ 代码片段：[gist.github.com/lovinglovey](https://gist.github.com/lovinglovey)

## 🕊️ 一句自我提醒

```csharp
// 写代码之前，先问一句：
// 这个抽象，是在解决真实存在的问题，还是在解决我想象中的问题？
```

---

如果 [SharpGuard](https://github.com/lovinglovey/SharpGuard) 对你有帮助，欢迎给个 ⭐ Star —— 那是我持续输出的动力。
