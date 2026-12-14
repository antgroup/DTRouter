# DT-Router

English | [简体中文](README.zh-CN.md)

[Explore Ant Digital products](https://antdigital.com/products) · [RouterArena leaderboard](https://routeworks.github.io/leaderboard)

DTRouter is an enterprise-grade LLM routing framework developed by **Ant Digital Technologies**. Designed to dynamically balance model intelligence, latency, and inference cost, DTRouter recently achieved **#1** on the RouterArena benchmark.

## 1. Why model routing?

Requests within the same application vary in complexity. A more capable model can improve the answer to a difficult request, but the same model may add cost and latency with little benefit on a routine one.

DTRouter selects a model for each request. This gives developers a way to manage quality and cost across an application while users work without having to switch models manually.

## 2. Routing objectives

- **Answer quality.** Match the model’s capabilities to the demands of the request.
- **Latency.** Limit the time users spend waiting for responses, especially when a task requires several model calls.
- **Inference cost.** Direct spending toward requests where a more capable model can improve the answer.

## 3. Accuracy and cost on RouterArena

To evaluate how well DTRouter balances answer quality and inference cost, we tested it on 8,400 requests across nine domains in RouterArena. The benchmark’s Acc-Cost Arena score combines the accuracy of the final answers with the cost of generating them.

As of December 14, 2026, **DT-Router ranked first** by Acc-Cost Arena.

| Rank | Router | Affiliation | Arena score ↑ | Accuracy ↑ | Cost / 1K queries ↓ |
| ---: | :--- | :--- | ---: | ---: | ---: |
| **1** | **DT-Router** | **Ant Digital Technologies** | **78.30** | **82.18%** | **$0.67** |
| 2 | Liner Router v2 | Liner | 77.92 | 81.11% | $0.50 |
| 3 | Prakani Router 1.1 | Prakani Harness | 77.68 | 81.38% | $0.65 |
| 23 | vLLM-SR | vLLM SR Team | 74.37 | 77.30% | $0.62 |
| 26 | R2-Router | UCF | 73.41 | 73.62% | $0.10 |
| 33 | Azure-Model-Router | Microsoft | 70.37 | 72.93% | $0.75 |
| 40 | MIRT-BERT | USTC | 66.89 | 66.88% | $0.15 |
| 47 | GraphRouter | UIUC | 57.22 | 57.00% | $0.34 |
| 49 | RouteLLM | UC Berkeley | 48.07 | 47.04% | $0.27 |

The table shows the top three routers and selected industry, open-source, and academic entries, with their original ranks. [View the full leaderboard snapshot](https://github.com/RouteWorks/RouterArena/blob/040fad464002cbc7b55a61242a8c49aed3cc84e6/README.md#current-leaderboard)

## 4. Ant Digital Technologies products

Teams bringing LLMs into business workflows also need tools to build, deploy, and manage agents. Ant Digital Technologies offers an integrated AI workspace for office productivity and coding, an enterprise agent platform, and supporting products for application development, cloud infrastructure, and data protection.

[Explore Ant Digital products](https://antdigital.com/products)
