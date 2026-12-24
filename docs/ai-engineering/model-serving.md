---
title: 大模型服务部署与性能优化
description: 大模型推理的性能指标、流式输出、推理加速、缓存，以及高并发下的服务稳定性。
date: 2026-11-17
order: 4
tags:
  - AI
  - LLM
  - 部署
comments: true
---

# 大模型服务部署与性能优化

大模型服务和普通 Web 服务最大的不同是：**单个请求很重（秒级、占用大量显存），GPU 资源昂贵且有限**，所以优化思路也不一样。

## 1. 大模型服务有哪些性能指标？

| 指标 | 含义 | 影响 |
| --- | --- | --- |
| TTFT（首 token 延迟） | 从发出请求到收到第一个字 | 用户感知的“卡不卡” |
| TPOT（每 token 耗时） | 生成阶段每个 token 的平均间隔 | 文字“蹦出来”的速度 |
| 吞吐量 | 每秒生成的 token 数、每秒处理的请求数 | 一台机器能服务多少人 |
| P99 延迟 | 99% 的请求在多长时间内完成 | 长尾体验 |
| GPU 利用率 / 显存占用 | 资源使用情况 | 成本 |

**总耗时 ≈ TTFT + TPOT × 输出 token 数**，所以控制输出长度也是有效的优化。

## 2. 推理分为哪两个阶段？

- **Prefill（预填充）**：一次性处理整个输入，**计算密集**，决定 TTFT。
- **Decode（解码）**：逐个生成 token，**受显存带宽限制**，决定 TPOT。

两个阶段的瓶颈不同，大规模部署时可以把它们放到不同的机器上（PD 分离），分别优化。

## 3. 为什么必须做流式输出？

生成 500 字可能要 10 秒以上，等全部生成完再返回，用户会以为系统卡死了。流式输出让第一个字在几百毫秒内出现，**总耗时不变，但体验完全不同**。

## 4. 后端怎么实现流式输出？

最常用 SSE（Server-Sent Events），它基于普通 HTTP，由服务端持续推送：

```python
import json
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

@app.post("/chat")
async def chat(req: ChatRequest):
    async def event_stream():
        async for chunk in llm.stream(req.messages):
            data = json.dumps({"content": chunk}, ensure_ascii=False)
            yield f"data: {data}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(
        event_stream(), media_type="text/event-stream"
    )
```

::: warning 注意
Nginx 等反向代理要关闭缓冲（`proxy_buffering off`），否则数据会被攒起来一起发，流式效果就没了。
:::

## 5. 前端怎么接收流？

浏览器自带的 `EventSource` 只支持 GET，而聊天接口通常要 POST 消息体，所以**一般用 `fetch` 读流**：

```js
const controller = new AbortController()

const res = await fetch('/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ messages }),
  signal: controller.signal // 点“停止生成”时调用 abort()
})

const reader = res.body.getReader()
const decoder = new TextDecoder()
let buffer = ''

while (true) {
  const { done, value } = await reader.read()
  if (done) break
  buffer += decoder.decode(value, { stream: true })
  const events = buffer.split('\n\n')
  buffer = events.pop() // 最后一段可能不完整，留到下次
  for (const event of events) {
    const data = event.replace(/^data: /, '')
    if (data === '[DONE]') return
    appendToMessage(JSON.parse(data).content)
  }
}
```

前端还要处理停止生成、断线重试、Markdown 增量渲染和自动滚动。

## 6. 为什么用 SSE 而不是 WebSocket？

| 对比项 | SSE | WebSocket |
| --- | --- | --- |
| 方向 | 服务端 → 客户端单向 | 双向 |
| 协议 | 普通 HTTP，易穿透代理和网关 | 需要协议升级 |
| 重连 | 原生支持 | 需要自己实现 |
| 适合 | 大模型逐字输出 | 实时语音、协同编辑 |

**大模型输出是服务端单向推送**，SSE 基于 HTTP 更简单，网关和代理兼容性好。

## 7. 生产环境用什么推理框架？

直接用 Transformers 库推理，并发一上来吞吐就很差。生产环境一般用专门的推理框架：

| 框架 | 特点 |
| --- | --- |
| vLLM | 最常用，PagedAttention + 连续批处理，提供 OpenAI 兼容接口 |
| SGLang | 前缀缓存（RadixAttention）做得好，结构化输出快 |
| TensorRT-LLM | NVIDIA 官方，性能极致，部署相对复杂 |
| Ollama / llama.cpp | 本地、CPU 或低配环境，适合开发测试 |

国产算力（如昇腾）场景会用到配套的推理框架。

## 8. 推理加速有哪些关键技术？

- **KV Cache**：缓存已计算过的注意力 K、V，生成新 token 时不用重算前面的部分，**用显存换速度**。代价是显存占用随序列长度增长。
- **PagedAttention**：vLLM 的核心。像操作系统分页管理内存一样管理 KV Cache，按块分配，减少显存碎片，同样的显存能同时服务更多请求。
- **连续批处理（Continuous Batching）**：传统批处理要等一批请求都生成完才处理下一批；连续批处理在每一步都能让完成的请求退出、新请求加入，**GPU 不空转**，吞吐提升数倍。
- **前缀缓存（Prefix Caching）**：多个请求有相同前缀（同一个系统提示词、同一份 RAG 资料）时复用计算结果，降低 TTFT。
- **量化**：把 FP16 权重压缩成 INT8 / INT4 / FP8（GPTQ、AWQ 等方法），显存减半甚至更多、速度更快，精度略有损失。
- **投机解码（Speculative Decoding）**：小模型先快速“猜”几个 token，大模型一次性验证，猜对就省下多步解码。

**vLLM 为什么快？** PagedAttention 减少显存浪费，能同时处理更多请求；连续批处理让 GPU 不空转。

## 9. 量化会带来什么问题？

主要是**精度损失**。INT8 的影响通常很小；INT4 在复杂推理任务上可能明显下降。

是否可用，**要用业务评估集验证**，不能只看通用榜单。

## 10. 除了技术手段，还有什么直接的优化？

最直接的优化往往是**选对模型**：分类、抽取、改写等简单任务用小模型，复杂推理才用大模型。

可以做一个**模型路由**，按任务难度分发到不同模型。

## 11. 大模型服务可以做哪些缓存？

| 层次 | 做法 | 适合 |
| --- | --- | --- |
| 精确缓存 | 相同输入直接返回结果，用 Redis 存 | 固定问题、重复调用 |
| 语义缓存 | 问题相似度超过阈值就返回历史答案 | FAQ、客服高频问题 |
| 前缀缓存 | 推理框架层面复用相同前缀的计算 | 固定系统提示词、多轮对话 |
| 中间结果缓存 | 缓存 Embedding、检索结果 | RAG 链路 |

::: warning 注意
语义缓存的阈值设太低会答非所问；和用户个人数据相关的问题（如“我的话费”）不能缓存。
:::

## 12. 并发上来了怎么办？

GPU 资源有限，**模型服务的并发能力远低于普通 Web 服务**，所以重点不是“扛住”，而是“有序”。

### 入口控制

- **限流**：按用户、按应用限制 QPS 和 token 用量（令牌桶算法），超出直接返回提示。
- **排队**：请求先进队列，按推理服务的处理能力消费，前端显示排队状态。
- **优先级**：付费用户、核心业务优先。

### 失败处理

- **超时**：设置合理的总超时和首 token 超时。
- **重试**：只对网络错误、服务暂时不可用重试，配合指数退避；不要对超时盲目重试，会放大压力。
- **降级**：主模型不可用时切换备用模型或返回预设回复。
- **熔断**：某个模型服务错误率过高时暂时停止调用，避免雪崩。

此外还可以水平扩展推理实例，并用缓存减少调用。更通用的手段见 [高并发系统设计](/backend/high-concurrency)。

## 13. 大模型服务的整体架构是怎样的？

```text
客户端
  → API 网关（鉴权、限流、计量）
  → 应用服务（Prompt、RAG、Agent）
  → 模型网关（路由、负载均衡、降级）
  → 推理集群（vLLM × N）
```

- **模型网关统一提供 OpenAI 兼容接口**，业务方不用关心后面是哪个模型、部署在哪里。
- 推理实例无状态，可以水平扩展；按 GPU 利用率和排队长度自动扩缩容。
- 长耗时任务（批量文档处理、报告生成）走**异步任务队列**，完成后通知，不占用同步连接。

## 14. 需要监控哪些指标？

- **性能**：TTFT、TPOT、P99 延迟。
- **稳定性**：错误率、排队长度。
- **资源**：GPU 利用率和显存。
- **成本**：token 用量和费用。

每次请求都记录模型、版本、输入输出 token 数，便于排查问题和核算成本。

## 15. 大模型服务的延迟怎么优化？

把前面的手段串起来回答：

1. **降低感知延迟**：流式输出。
2. **降低实际延迟**：推理框架（vLLM 等）+ 量化 + 前缀缓存。
3. **减少计算量**：控制输入输出长度，简单任务用小模型。
4. **避免重复计算**：高频问题做缓存。
