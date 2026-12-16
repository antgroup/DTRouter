# DT-Router

[English](README.md) | 简体中文

[蚂蚁数科产品官网](https://antdigital.com/products) · [RouterArena 榜单](https://routeworks.github.io/leaderboard)

DTRouter 是由蚂蚁数科研发的企业级大模型路由框架，旨在动态平衡模型能力、响应时延和推理成本。DTRouter 近期在 RouterArena 基准评测中获得**第一名**。

## 1. 为什么需要模型路由？

同一应用收到的请求有难有易。推理能力更强的模型往往能更好地处理复杂请求，但在处理常规请求时，增加的推理成本和等待时间未必能换来更好的回答。

DTRouter 为每条请求选择合适的模型。开发者可以在同一应用中兼顾回答质量和使用成本，用户也无需手动切换模型。

## 2. 路由目标

- **回答质量**　根据请求的复杂度和任务要求，选择具备相应能力的模型。
- **响应时延**　减少用户等待，控制多步任务中各次模型调用的累计耗时。
- **推理成本**　在更强的模型有望改善回答质量时，为相应请求分配更多推理预算。

## 3. RouterArena 榜单成绩

为检验 DTRouter 能否在控制推理成本的同时保持回答质量，我们参加了 RouterArena 评测。评测覆盖 9 个领域的 8,400 条请求，Acc-Cost Arena 综合评分同时衡量回答准确率和推理成本。

截至 2026 年 12 月 14 日，**DT-Router 在 Acc-Cost Arena 综合榜上排名第一**。

| 排名 | 路由方案 | 团队或机构 | 综合分 ↑ | 准确率 ↑ | 每千次请求成本 ↓ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **DT-Router** | **蚂蚁数科** | **78.30** | **82.18%** | **$0.67** |
| 2 | Liner Router v2 | Liner | 77.92 | 81.11% | $0.50 |
| 3 | Prakani Router 1.1 | Prakani Harness | 77.68 | 81.38% | $0.65 |
| 4 | OpenGateway og/auto | Sionic AI | 77.63 | 81.86% | $0.83 |
| 5 | AutoModelRouter | KT | 77.54 | 81.59% | $0.77 |
| 23 | vLLM-SR | vLLM SR Team | 74.37 | 77.30% | $0.62 |
| 26 | R2-Router | 中佛罗里达大学 | 73.41 | 73.62% | $0.10 |
| 33 | Azure-Model-Router | 微软 | 70.37 | 72.93% | $0.75 |
| 40 | MIRT-BERT | 中国科学技术大学 | 66.89 | 66.88% | $0.15 |
| 43 | CARROT | 密歇根大学（UMich） | 63.87 | 67.21% | $2.06 |
| 46 | NotDiamond | NotDiamond | 57.29 | 60.83% | $4.10 |
| 47 | GraphRouter | 伊利诺伊大学厄巴纳-香槟分校 | 57.22 | 57.00% | $0.34 |
| 49 | RouteLLM | 加州大学伯克利分校 | 48.07 | 47.04% | $0.27 |

表中列出前三名及部分企业、开源社区和高校的方案，名次沿用官方榜单。 [查看完整榜单快照](https://github.com/RouteWorks/RouterArena/blob/040fad464002cbc7b55a61242a8c49aed3cc84e6/README.md#current-leaderboard)

## 4. 蚂蚁数科产品与服务

企业将大模型接入业务流程时，除了为请求选择合适的模型，还需要开发、部署和管理智能体。蚂蚁数科一系列企业级AI配套产品，详见：[数科产品矩阵](https://antdigital.com/products)。
