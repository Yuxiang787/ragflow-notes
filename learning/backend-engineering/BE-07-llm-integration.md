# BE-07 — LLM 集成工程

## 架构概览

RAGFlow 的 LLM 集成层抽象了多个 AI 服务商的差异，提供统一接口供 RAG 流水线和 Agent 使用：

```
                 ┌──────────────────────────────────────────────┐
业务调用           │              LLM 抽象层                        │
─────────────►   │                                              │
                 │  LLMBundle (api/db/services/llm_service.py)  │
                 │    └─ 模型类型路由                              │
                 │         ├─ ChatModel     → Base (rag/llm/)   │
                 │         ├─ EmbeddingModel                    │
                 │         ├─ RerankModel                       │
                 │         ├─ CVModel (视觉/OCR)                 │
                 │         ├─ TTSModel                          │
                 │         └─ Seq2txtModel (ASR)                │
                 └──────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
                OpenAI SDK      LiteLLM          自定义适配器
              (直接对接)       (统一代理)       (Ollama, etc.)
```

---

## Base 类（所有 Chat 模型的基础）

文件：[rag/llm/chat_model.py](../../rag/llm/chat_model.py)

```python
class Base(ABC):
    def __init__(self, key, model_name, base_url, **kwargs):
        timeout = int(os.environ.get("LLM_TIMEOUT_SECONDS", 600))
        self.client       = OpenAI(api_key=key, base_url=base_url, timeout=timeout)
        self.async_client = AsyncOpenAI(api_key=key, base_url=base_url, timeout=timeout)
        self.max_retries  = kwargs.get("max_retries", int(os.getenv("LLM_MAX_RETRIES", 5)))
        self.base_delay   = kwargs.get("retry_interval", float(os.getenv("LLM_BASE_DELAY", 2.0)))
        self.max_rounds   = kwargs.get("max_rounds", 5)   # 工具调用最大轮次
```

同时持有同步和异步客户端，分别用于：
- `OpenAI`：批处理场景、嵌入计算
- `AsyncOpenAI`：流式输出、高并发请求

---

## 错误分类系统

### LLMErrorCode 枚举

```python
class LLMErrorCode(StrEnum):
    ERROR_RATE_LIMIT    = "RATE_LIMIT_EXCEEDED"    # 429 速率限制
    ERROR_AUTHENTICATION = "AUTH_ERROR"             # 401 认证失败
    ERROR_QUOTA         = "QUOTA_EXCEEDED"          # 余额/配额耗尽
    ERROR_SERVER        = "SERVER_ERROR"            # 5xx 服务器错误
    ERROR_TIMEOUT       = "TIMEOUT"                 # 超时
    ERROR_CONNECTION    = "CONNECTION_ERROR"        # 网络连接失败
    ERROR_CONTENT_FILTER = "CONTENT_FILTERED"      # 内容安全拦截
    ERROR_MODEL         = "MODEL_ERROR"             # 模型不存在/不可用
    ERROR_MAX_RETRIES   = "MAX_RETRIES_EXCEEDED"   # 超过最大重试次数
    ERROR_GENERIC       = "GENERIC_ERROR"           # 未分类错误
```

### 错误分类逻辑

```python
def _classify_error(self, error):
    error_str = str(error).lower()
    keywords_mapping = [
        (["quota", "capacity", "credit", "billing", "balance", "欠费"], LLMErrorCode.ERROR_QUOTA),
        (["rate limit", "429", "tpm limit", "too many requests"],       LLMErrorCode.ERROR_RATE_LIMIT),
        (["auth", "key", "apikey", "401", "forbidden"],                 LLMErrorCode.ERROR_AUTHENTICATION),
        (["invalid", "bad request", "400", "format", "malformed"],      LLMErrorCode.ERROR_INVALID_REQUEST),
        (["server", "503", "502", "504", "500", "unavailable"],         LLMErrorCode.ERROR_SERVER),
        (["timeout", "timed out"],                                       LLMErrorCode.ERROR_TIMEOUT),
        (["connect", "network", "unreachable", "dns"],                  LLMErrorCode.ERROR_CONNECTION),
        (["filter", "content", "policy", "blocked", "safety"],          LLMErrorCode.ERROR_CONTENT_FILTER),
        (["model", "not found", "does not exist"],                      LLMErrorCode.ERROR_MODEL),
    ]
    for words, code in keywords_mapping:
        if re.search("(" + "|".join(words) + ")", error_str):
            return code
    return LLMErrorCode.ERROR_GENERIC
```

**基于关键词的正则匹配**，覆盖不同服务商的错误消息格式，也支持中文（如「欠费」）。

---

## 重试策略

### 延迟抖动（Jitter）

```python
def _get_delay(self):
    return self.base_delay * random.uniform(10, 150)
    # base_delay=2.0 → 延迟范围 [20s, 300s]
```

使用 `random.uniform(10, 150)` 实现抖动，防止多个客户端同时重试时的「惊群效应」（Thundering Herd）。

**注意**：这个延迟范围（20s-300s）比典型指数退避更保守，适合 LLM API 长时间限速场景（如 RPM 限制需要等待整分钟）。

### 重试触发条件

不同类型的错误应对策略：

| 错误类型 | 是否重试 | 理由 |
|---|---|---|
| `ERROR_RATE_LIMIT` | ✅ 重试（长等待） | 等待限速窗口重置 |
| `ERROR_SERVER` | ✅ 重试 | 服务端临时故障 |
| `ERROR_TIMEOUT` | ✅ 重试 | 网络抖动 |
| `ERROR_CONNECTION` | ✅ 重试 | 网络抖动 |
| `ERROR_AUTHENTICATION` | ❌ 不重试 | API Key 错误，重试无意义 |
| `ERROR_QUOTA` | ❌ 不重试 | 余额耗尽，需人工干预 |
| `ERROR_CONTENT_FILTER` | ❌ 不重试 | 内容被拦截，重试会再次失败 |

---

## 模型特定行为策略（Model Family Policies）

不同 LLM 系列对 API 参数有不同限制和约定，`_apply_model_family_policies()` 统一处理：

```python
# rag/llm/chat_model.py:64-110
def _apply_model_family_policies(model_name, *, backend, provider, gen_conf, request_kwargs):

    # Qwen3：非流式场景禁用 thinking（否则返回格式异常）
    if "qwen3" in model_name_lower:
        request_kwargs["extra_body"] = {"enable_thinking": False}

    # GPT-5：不支持 temperature/top_p 等采样参数
    if provider in {OpenAI, Azure_OpenAI} and "gpt-5" in model_name_lower:
        for key in ("temperature", "top_p", "logprobs", "top_logprobs"):
            gen_conf.pop(key, None)

    # HunYuan：不支持 presence/frequency penalty
    if provider == HunYuan:
        for key in ("presence_penalty", "frequency_penalty"):
            gen_conf.pop(key, None)

    # Kimi K2.5：thinking 模式有特殊参数要求
    if "kimi-k2.5" in model_name_lower:
        gen_conf["thinking"] = {"type": "enabled" if reasoning else "disabled"}
        gen_conf["temperature"] = 1.0 if thinking_enabled else 0.6
        gen_conf["n"] = 1
```

这层抽象让调用方无需关心各模型 API 的特殊规则，统一传入通用参数即可。

---

## 流式输出（SSE）

### 异步流式接口

```python
async def async_chat_streamly(messages, gen_conf):
    async with asyncio.timeout(LLM_TIMEOUT_SECONDS):
        response = await self.async_client.chat.completions.create(
            model=self.model_name,
            messages=messages,
            stream=True,
            **gen_conf
        )
        async for chunk in response:
            delta = chunk.choices[0].delta.content
            if delta:
                yield delta            # async generator
```

调用方（Quart 路由）通过 Server-Sent Events 将 delta 推送给浏览器：

```python
async def sse_stream():
    async for chunk in llm.async_chat_streamly(messages, conf):
        yield f"data: {json.dumps({'answer': chunk})}\n\n"

return app.response_class(sse_stream(), mimetype="text/event-stream")
```

### 截断提示

```python
# rag/llm/chat_model.py:60-61
LENGTH_NOTIFICATION_CN = "······\n由于大模型的上下文窗口大小限制，回答已经被大模型截断。"
LENGTH_NOTIFICATION_EN = "...\nThe answer is truncated by your chosen LLM due to its limitation on context length."
```

当模型因 `max_tokens` 截断响应时，自动在末尾追加截断提示，提醒用户答案不完整。

---

## Token 管理

```python
# common/token_utils.py
def num_tokens_from_string(text: str, model: str = "gpt-3.5-turbo") -> int:
    # 使用 tiktoken 计算 token 数

def total_token_count_from_response(response) -> int:
    # 从 OpenAI response.usage 读取实际消耗
    return response.usage.total_tokens
```

Token 用量用于：
1. **上下文窗口管理**：截断超长输入，保留最重要的 chunk
2. **用量统计**：记录到租户，用于配额/计费
3. **进度反馈**：显示处理了多少内容

---

## LiteLLM 代理层

```python
# rag/llm/__init__.py
LITELLM_PROVIDER_PREFIX = "litellm/"
```

通过 LiteLLM 可以在不修改代码的情况下接入 100+ 模型提供商（Anthropic、Google、Cohere 等），RAGFlow 将其作为可选后端：

```python
if backend == "litellm":
    response = litellm.completion(
        model=f"{provider}/{model_name}",
        messages=messages,
        **gen_conf
    )
```

---

## 工具调用（Function Calling）

```python
# Base class
self.is_tools = False
self.tools = []
self.toolcall_sessions = {}

# max_rounds 防止工具调用无限循环
self.max_rounds = kwargs.get("max_rounds", 5)
```

Agent 系统通过工具调用实现外部 API 集成（搜索、计算器、SQL 等），`max_rounds` 硬限制防止 LLM 陷入无限工具调用循环。

---

## 最佳实践对比与优化方向

### 1. 错误分类依赖字符串匹配，脆弱

当前：用正则匹配错误消息文本判断错误类型。
问题：不同版本 SDK 或不同语言的错误消息格式变化会导致分类失败。

最佳实践：优先使用 OpenAI SDK 异常类型判断：
```python
from openai import RateLimitError, AuthenticationError, APITimeoutError

try:
    response = await client.chat.completions.create(...)
except RateLimitError:
    return LLMErrorCode.ERROR_RATE_LIMIT
except AuthenticationError:
    return LLMErrorCode.ERROR_AUTHENTICATION
except APITimeoutError:
    return LLMErrorCode.ERROR_TIMEOUT
except APIError as e:
    if e.status_code == 429: ...
    # 再降级到字符串匹配
```

### 2. 重试抖动范围过大（20s-300s）

`random.uniform(10, 150)` × `base_delay(2.0)` = [20s, 300s]，平均等待 160 秒。

对于 `ERROR_TIMEOUT`、`ERROR_CONNECTION`（网络抖动），这个等待时间过长。

最佳实践：区分错误类型使用不同退避策略：
```python
delay_strategies = {
    LLMErrorCode.ERROR_RATE_LIMIT:  exponential_backoff(base=60),   # 等待限速窗口
    LLMErrorCode.ERROR_CONNECTION:  exponential_backoff(base=1),    # 快速重试
    LLMErrorCode.ERROR_SERVER:      exponential_backoff(base=5),    # 中速重试
}
```

### 3. 无响应质量校验

LLM 成功返回不代表答案质量合格（可能返回空字符串、重复内容、乱码）。

优化方向：在流式输出结束后做轻量校验：
```python
if len(answer.strip()) < 5:
    raise LLMQualityError("Empty or too-short response")
```

### 4. Token 计数使用固定模型

```python
num_tokens_from_string(text, model="gpt-3.5-turbo")  # 固定用 GPT 的 tokenizer
```

不同模型的 tokenizer 差异可能导致上下文窗口计算不准确（特别是 Claude、Gemini）。

优化方向：根据实际使用的模型选择对应的 tokenizer，或使用更宽松的估算（保守截断）。

### 5. 无 LLM 响应缓存

相同的 prompt 在 RAG 场景中可能被多次调用（如知识库摘要、关键词提取），但每次都发起新的 LLM 请求。

优化方向：对确定性请求（temperature=0）实现 Redis 缓存：
```python
cache_key = f"llm_cache:{xxhash(model+prompt)}"
if cached := REDIS_CONN.get(cache_key):
    return cached
result = await llm_call(...)
REDIS_CONN.set(cache_key, result, exp=3600)
```

### 6. 流式输出无背压控制

当 LLM 输出速度超过客户端消费速度时，内存中会堆积大量未发送的 chunks，可能导致 OOM。

优化方向：使用带缓冲区上限的异步队列（`asyncio.Queue(maxsize=100)`）做背压控制。
