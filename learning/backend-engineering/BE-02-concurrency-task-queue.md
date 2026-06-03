# BE-02 — 并发模型与任务队列

## 整体并发架构

RAGFlow 的并发设计分为两层：

1. **请求层并发**：Quart 的 asyncio 事件循环，单进程内处理大量并发 HTTP 请求（包括 SSE 流式输出）。
2. **任务层并发**：多进程 Task Executor + asyncio Semaphore，处理文档解析等 CPU/IO 密集型后台任务。

```
                      ┌─────────── asyncio 事件循环 ──────────────┐
   并发 HTTP 请求       │                                           │
   ─────────────────► │  await route_handler()                    │
   ─────────────────► │  await route_handler()  → XADD to Redis   │
   ─────────────────► │  await streaming_sse()  ←→ LLM stream     │
                      └───────────────────────────────────────────┘

                      ┌─────────── Task Executor 进程 × WS ───────┐
                      │                                           │
                      │  XREADGROUP ← Redis Streams               │
                      │  asyncio.Semaphore(5) ─── 最多 5 任务并发  │
                      │    └─ asyncio.Semaphore(1) ─── chunk 构建  │
                      │    └─ asyncio.Semaphore(10) ── MinIO I/O   │
                      └───────────────────────────────────────────┘
```

---

## Redis Streams 任务队列

### 为什么选 Redis Streams 而非 Celery

RAGFlow 使用 Redis Streams（`XADD`/`XREADGROUP`/`XACK`）而非 Celery，原因：
- **At-least-once 语义**：consumer group 机制保证消息不丢失；崩溃后 PEL（Pending Entry List）中未 ACK 的消息可被重新消费。
- **无额外 broker 依赖**：Redis 已是系统依赖，不需要额外的 RabbitMQ/Kafka。
- **原生优先级支持**：两条队列 `svr_queue` 和 `svr_queue_1` 实现双优先级。
- **可观测**：`XLEN`、`XPENDING` 可直接查询队列积压。

### 队列结构

```python
# common/constants.py
SVR_QUEUE_NAME = "rag_flow_svr_queue"

# common/settings.py — get_svr_queue_names()
# 返回 [svr_queue_0, svr_queue_1] 或仅 [svr_queue_0]
# 优先从 svr_queue_0 消费（高优先级），再消费 svr_queue_1
```

| 队列 | 优先级 | 典型任务 |
|---|---|---|
| `rag_flow_svr_queue` | 高 | 用户触发的文档解析 |
| `rag_flow_svr_queue_1` | 低 | 后台自动触发（GraphRAG、RAPTOR） |

### Consumer Group 工作原理

```python
# rag/utils/redis_conn.py — queue_consumer()
def queue_consumer(queue_name, group_name, consumer_name):
    # 首次调用自动创建 consumer group（MKSTREAM）
    # XREADGROUP GROUP {group} {consumer} COUNT 1 STREAMS {queue} >
    # ">" 表示只读取尚未投递给任何 consumer 的新消息
```

**PEL 恢复（防消息丢失）：**

```python
# rag/svr/task_executor.py:184-191
async def collect():
    if not UNACKED_ITERATOR:
        # 启动时先扫描 PEL（上次崩溃未 ACK 的消息）
        UNACKED_ITERATOR = REDIS_CONN.get_unacked_iterator(
            svr_queue_names, SVR_CONSUMER_GROUP_NAME, CONSUMER_NAME
        )
    try:
        redis_msg = next(UNACKED_ITERATOR)   # 优先处理积压
    except StopIteration:
        # PEL 清空后再读新消息
        redis_msg = REDIS_CONN.queue_consumer(...)
```

这确保了 Task Executor 重启后，上次未完成的任务会被优先重新处理，而不是被新任务插队。

### 消息确认

```python
# rag/utils/redis_conn.py:45-51
def ack(self):
    self.__consumer.xack(self.__queue_name, self.__group_name, self.__msg_id)
```

任务只有在 **成功完成或明确失败** 后才会 `xack()`。进程崩溃时消息留在 PEL，重启后自动恢复，实现 at-least-once 语义。

---

## Task Executor 内部并发控制

### Semaphore 体系

```python
# rag/svr/task_executor.py:124-131
MAX_CONCURRENT_TASKS          = int(os.getenv('MAX_CONCURRENT_TASKS', '5'))
MAX_CONCURRENT_CHUNK_BUILDERS = int(os.getenv('MAX_CONCURRENT_CHUNK_BUILDERS', '1'))
MAX_CONCURRENT_MINIO          = int(os.getenv('MAX_CONCURRENT_MINIO', '10'))

task_limiter  = asyncio.Semaphore(MAX_CONCURRENT_TASKS)           # 全局任务槽
chunk_limiter = asyncio.Semaphore(MAX_CONCURRENT_CHUNK_BUILDERS)  # 文档 chunk 构建
embed_limiter = asyncio.Semaphore(MAX_CONCURRENT_CHUNK_BUILDERS)  # embedding 计算
minio_limiter = asyncio.Semaphore(MAX_CONCURRENT_MINIO)           # 对象存储 I/O
kg_limiter    = asyncio.Semaphore(2)                               # GraphRAG 专用
```

**设计意图：**

- `task_limiter(5)`：每个进程最多同时处理 5 个任务，防止 CPU/内存爆炸。
- `chunk_limiter(1)` / `embed_limiter(1)`：embedding 推理通常需要独占 GPU 或大量内存，限制为 1 防止 OOM。
- `minio_limiter(10)`：对象存储是纯 I/O，可以更高并发，10 是网络连接上限的保守估计。
- `kg_limiter(2)`：GraphRAG 构建既需要 LLM 也需要 CPU，限制为 2 做平衡。

### 任务执行流程

```python
async def do_handle_task(task):
    async with task_limiter:                    # 1. 获取任务槽
        CURRENT_TASKS[task["id"]] = task
        try:
            if task_type == "dataflow":
                async with chunk_limiter:       # 2. 获取 chunk 槽
                    await build_chunks(task)
                async with embed_limiter:       # 3. 获取 embed 槽
                    await embedding(task)
                async with minio_limiter:       # 4. 获取存储槽
                    await upload_to_minio(task)
            elif task_type == "graphrag":
                async with kg_limiter:          # GraphRAG 专用槽
                    await run_graphrag(task)
        finally:
            CURRENT_TASKS.pop(task["id"], None)
```

### 心跳超时检测

```python
WORKER_HEARTBEAT_TIMEOUT = int(os.getenv('WORKER_HEARTBEAT_TIMEOUT', '120'))
```

如果一个任务超过 120 秒没有更新进度，视为卡死，可触发超时处理逻辑。

---

## 分布式锁

### Redis 分布式锁（RedisDistributedLock）

```python
# rag/utils/redis_conn.py — RedisDistributedLock
# 基于 valkey（redis-py fork）的 Lock 实现
# 使用 SET NX PX（原子 set-if-not-exists + 过期时间）
```

使用场景：
- `update_progress` 线程：确保集群内只有一个实例执行进度汇总。
- `init_database_tables`：防止多实例并发建表导致竞争。

### 数据库分布式锁（DatabaseLock）

```python
# api/db/db_models.py:649-656 — DatabaseLock enum
# MySQL:      GET_LOCK(name, timeout)
# PostgreSQL: pg_try_advisory_lock(lock_id)
# OceanBase:  同 MySQL
```

使用场景：初始化表结构、数据库迁移（`@DB.lock("init_database_tables", 60)`）。

---

## Lua 原子脚本

Redis 中的复合操作通过 Lua 脚本保证原子性：

### 令牌桶限流（LUA_TOKEN_BUCKET_SCRIPT）

```lua
-- rag/utils/redis_conn.py:73-112
local data = redis.call("HMGET", key, "tokens", "timestamp")
local tokens   = tonumber(data[1])
local last_ts  = tonumber(data[2])
local delta    = math.max(0, now - last_ts)
tokens = math.min(capacity, tokens + delta * rate)  -- 令牌补充
if tokens < cost then return {0, tokens} end         -- 拒绝
tokens = tokens - cost
redis.call("HMSET", key, "tokens", tokens, "timestamp", now)
redis.call("EXPIRE", key, math.ceil(capacity / rate * 2))
return {1, tokens}
```

令牌桶算法特点：
- **Burst 容忍**：最多允许 `capacity` 个请求的瞬时突发。
- **平滑限流**：持续请求速率不超过 `rate`（个/秒）。
- **自动过期**：key 在所有令牌恢复后 2× 时间自动清除，避免 Redis 内存泄漏。

### 条件删除（LUA_DELETE_IF_EQUAL_SCRIPT）

```lua
local current = redis.call('get', KEYS[1])
if current and current == ARGV[1] then
    redis.call('del', KEYS[1])
    return 1
end
return 0
```

用于分布式锁释放：只有锁的持有者（通过 UUID value 验证）才能删除锁，防止误解锁其他进程持有的锁。

---

## 并发参数调优指南

| 场景 | 调整项 | 方向 |
|---|---|---|
| 机器 CPU 核心多，文档解析瓶颈 | `WS`（进程数）↑、`MAX_CONCURRENT_TASKS`↑ | 加进程 > 加并发 |
| GPU 内存充足，embedding 是瓶颈 | `MAX_CONCURRENT_CHUNK_BUILDERS`↑ | 谨慎，易 OOM |
| 对象存储带宽充足 | `MAX_CONCURRENT_MINIO`↑ | 上限约 20-50 |
| 内存紧张 | `MAX_CONCURRENT_TASKS`↓ | 保证单任务内存 |
| LLM API 有速率限制 | `MAX_CONCURRENT_TASKS`↓ | 匹配 LLM API QPS |

多进程（`WS`）与单进程内并发（`MAX_CONCURRENT_TASKS`）的关系：
```
总并发任务上限 = WS × MAX_CONCURRENT_TASKS
```
例如 `WS=4, MAX_CONCURRENT_TASKS=5` → 最多同时处理 20 个任务。

---

## 最佳实践对比与优化方向

### 1. Redis Streams 无死信队列（DLQ）

当前：任务失败后最多重试，失败次数无上限地留在 PEL（只要不 ACK，PEL 条目永久存在）。

**问题：** 毒丸消息（永远失败的任务）会不断被重新投递，消耗资源，且无法区分「暂时失败」和「永久失败」。

**最佳实践：** 实现死信队列：
```python
# 消费消息时记录失败次数
pending_info = REDIS_CONN.xpending_range(queue, group, "-", "+", ...)
for entry in pending_info:
    if entry["times_delivered"] > MAX_DELIVERY_COUNT:
        # 移入死信队列
        REDIS_CONN.xadd("dead_letter_queue", message)
        REDIS_CONN.xack(queue, group, entry["message_id"])
```

### 2. 无任务优先级抢占

当前：只有两个优先级队列（0 和 1），同一优先级内部是 FIFO，无法让重要任务插队到已有同优先级任务前面。

**最佳实践（行业）：** 使用 Redis Sorted Set 实现真正的优先级队列：
```python
# ZADD queue score(优先级+时间) task_id
# ZPOPMIN queue  # 始终取最高优先级任务
```

### 3. Semaphore 在进程级别，无法跨进程协调资源

当前的 `asyncio.Semaphore(5)` 只在单个进程内有效。若 `WS=4`，4 个进程各有 5 个槽 = 20 个并发 embedding 请求，可能超出 GPU 内存或 LLM API 速率限制。

**最佳实践：** 使用 Redis 计数器实现跨进程 Semaphore：
```python
# 原子操作：当前使用数 < 上限时才允许执行
lua_script = """
if tonumber(redis.call('get', KEYS[1]) or 0) < tonumber(ARGV[1]) then
    redis.call('incr', KEYS[1])
    redis.call('expire', KEYS[1], ARGV[2])
    return 1
end
return 0
"""
```

### 4. 任务状态观测困难

当前：任务运行状态只在 `CURRENT_TASKS` 进程内字典中，外部无法查询哪些任务正在运行、等待多久了。

**最佳实践：** 在 Task Executor 启动时向 Redis 注册 worker 信息，定期心跳更新：
```python
REDIS_CONN.hset("workers", CONSUMER_NAME, json.dumps({
    "started_at": BOOT_AT,
    "current_tasks": list(CURRENT_TASKS.keys()),
    "done": DONE_TASKS,
    "failed": FAILED_TASKS,
    "pending": PENDING_TASKS,
}))
REDIS_CONN.expire("workers", 300)   # 5 分钟无心跳自动清除
```

这样管理端点可以实时查询所有 worker 状态。

### 5. 消息体过大

当前消息中包含完整任务信息，若任务元数据很大（如包含完整文档内容），Redis Stream 内存占用会快速增长。

**最佳实践：** 消息只存 ID（thin message），Task Executor 从数据库拉取完整信息：
```python
# 生产者
REDIS_CONN.xadd(queue, {"id": task_id})

# 消费者
task = TaskService.get_task(msg["id"])   # 从 DB 读取完整信息
```

RAGFlow 当前已基本遵循这个模式（消息中只有 `id` 和少量元数据），做得较好。
