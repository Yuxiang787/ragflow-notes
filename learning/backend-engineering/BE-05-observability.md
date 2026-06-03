# BE-05 — 可观测性

## 现状概览

RAGFlow 的可观测性目前以**结构化日志**为核心，辅以任务进度追踪和 Redis 状态查询，尚无内置 Metrics 系统或分布式 Tracing。

```
可观测性支柱          RAGFlow 实现
─────────────────────────────────────────────────────
Logging（日志）       ✅ 结构化日志，RotatingFileHandler，动态级别
Tracing（追踪）       ❌ 无分布式 Tracing（无 OpenTelemetry）
Metrics（指标）       ⚠️  仅 Redis INFO + 进程内计数器，无 Prometheus
Health Check（健康）  ⚠️  Redis ping/get，无标准 /health 端点
Profiling（性能）     ⚠️  可选 tracemalloc + debugpy（手动触发）
```

---

## 日志系统

### 初始化

文件：[common/log_utils.py](../../common/log_utils.py)

```python
def init_root_logger(logfile_basename: str, log_format: str = ...):
    logger = logging.getLogger()           # 根 logger
    log_path = f"{PROJECT_BASE}/logs/{logfile_basename}.log"
    os.makedirs(os.path.dirname(log_path), exist_ok=True)

    handler1 = RotatingFileHandler(
        log_path,
        maxBytes=10*1024*1024,    # 单文件最大 10MB
        backupCount=5             # 保留 5 个历史文件，总计 ~50MB
    )
    handler2 = logging.StreamHandler()    # 同时输出到 stdout（便于 Docker 日志收集）

    logging.captureWarnings(True)         # Python warnings 也进日志
```

两个进程分别初始化：
- `ragflow_server` → `logs/ragflow_server.log`
- `task_executor`  → `logs/task_executor.log`（每个进程独立）

### 日志格式

```
%(asctime)-15s %(levelname)-8s %(process)d %(message)s
```

输出示例：
```
2025-05-26 10:23:41 INFO     12345 RAGFlow server is ready after 3.21s initialization.
2025-05-26 10:23:45 WARNING  12350 Database connection issue (attempt 1/5): Lost connection
```

包含进程 ID（`%(process)d`），方便在多进程日志合并后区分来源。

### 动态日志级别

**启动时配置（env var）：**
```bash
LOG_LEVELS="peewee=DEBUG,rag.llm=DEBUG,root=INFO"
```

**运行时修改（无需重启）：**
```python
# common/log_utils.py:75-84
def set_log_level(pkg_name: str, level: str) -> bool:
    pkg_logger = logging.getLogger(pkg_name)
    pkg_logger.setLevel(level_value)
    return True
```

可以在运行时调高特定模块的日志级别（如临时开启 `peewee=DEBUG` 排查 SQL 问题），无需重启服务。

**默认静音的高噪声包：**
```python
pkg_levels = {"peewee": WARNING, "pdfminer": WARNING}
```

---

## 任务进度追踪

### 进度更新机制

```python
# rag/svr/task_executor.py:143-174
def set_progress(task_id, from_page=0, to_page=-1, prog=None, msg="Processing..."):
    if prog is not None and prog < 0:
        msg = "[ERROR]" + msg

    if to_page > 0 and from_page < to_page:
        msg = f"Page({from_page+1}~{to_page+1}): " + msg

    msg = datetime.now().strftime("%H:%M:%S") + " " + msg  # 带时间戳

    TaskService.update_progress(task_id, {"progress": prog, "progress_msg": msg})
    close_connection()
```

进度消息格式：
```
10:23:41 Page(1~5): Tokenizing text...
10:23:45 [ERROR]PDF parse failed: ...
10:23:47 Processing... [Canceled]
```

### 进度汇总线程

```python
# api/ragflow_server.py:48-64
def update_progress():
    # 持有分布式锁，每 6 秒执行一次
    DocumentService.update_progress()  # 将 Task 进度汇总到 Document 进度
```

`Task` 和 `Document` 是 1:N 关系（一个文档可能被拆分为多个任务），汇总线程定期将子任务进度聚合到文档级别，供前端查询。

---

## 进程内运行时指标

### Task Executor 全局计数器

```python
# rag/svr/task_executor.py:117-123
PENDING_TASKS = 0    # 待处理
LAG_TASKS     = 0    # Redis PEL 中积压
DONE_TASKS    = 0    # 本次启动完成数
FAILED_TASKS  = 0    # 本次启动失败数
CURRENT_TASKS = {}   # 运行中任务 {task_id: task_info}
```

这些计数器**仅存在于进程内存**中，进程重启后归零，也没有暴露给外部（无 HTTP 端点、无 Prometheus export）。

### 启动计时

```python
# api/ragflow_server.py:20-21 & 147
start_ts = time.time()
# ... 初始化 ...
logging.info(f"RAGFlow server is ready after {time.time() - start_ts}s initialization.")
```

### API 请求耗时

```python
# api/apps/__init__.py:180-188
if timing_enabled := os.getenv("RAGFLOW_API_TIMING"):
    logging.info(
        "api_timing login_required auth_ms=%.2f path=%s",
        (time.perf_counter() - t_start) * 1000,
        request.path,
    )
```

通过 `RAGFLOW_API_TIMING=1` 环境变量开启，记录每个请求的认证耗时。

---

## Redis 健康检查

```python
# rag/utils/redis_conn.py:147-168
def health(self):
    self.REDIS.ping()          # 连通性
    self.REDIS.set("xx", "yy", 3)
    return self.REDIS.get("xx") == "yy"  # 读写验证

def info(self):
    info = self.REDIS.info()
    return {
        'redis_version': ...,
        'used_memory': ...,
        'connected_clients': ...,
        'blocked_clients': ...,
        'instantaneous_ops_per_sec': ...,
        'total_commands_processed': ...,
    }
```

`info()` 返回的关键指标可以用于监控 Redis 健康状态，但目前未接入任何监控系统。

---

## 调试工具

### debugpy 远程调试

```python
# api/ragflow_server.py:94-97
RAGFLOW_DEBUGPY_LISTEN = int(os.environ.get('RAGFLOW_DEBUGPY_LISTEN', "0"))
if RAGFLOW_DEBUGPY_LISTEN > 0:
    import debugpy
    debugpy.listen(("0.0.0.0", RAGFLOW_DEBUGPY_LISTEN))
```

设置 `RAGFLOW_DEBUGPY_LISTEN=5678` 后，可以用 VS Code 或 PyCharm 远程附加到运行中的服务器进行断点调试。

### tracemalloc 内存追踪

```python
# common/signal_utils.py
# start_tracemalloc_and_snapshot() / stop_tracemalloc()
```

可以在 Task Executor 启动时开启内存追踪，对长时间运行的任务进行内存分析。

---

## 最佳实践对比与优化方向

### 行业标准：可观测性三支柱

成熟的后端系统通常实现完整的三支柱（Logs + Metrics + Traces），业界工具栈：

| 支柱 | 工具 | RAGFlow 现状 |
|---|---|---|
| Logs | ELK Stack / Loki | ✅ 有文件日志，但无集中化聚合 |
| Metrics | Prometheus + Grafana | ❌ 无 Prometheus endpoint |
| Traces | Jaeger / Zipkin / OpenTelemetry | ❌ 无分布式追踪 |

### 具体问题

**1. 无结构化日志（Structured Logging）**

当前日志是纯文本：
```
2025-05-26 10:23:41 INFO 12345 set_progress(abc123), progress: 0.5
```

结构化日志（JSON）更易于机器处理：
```json
{"ts": "2025-05-26T10:23:41Z", "level": "INFO", "pid": 12345, 
 "event": "set_progress", "task_id": "abc123", "progress": 0.5}
```

优化方向：引入 `structlog` 或将根 logger 格式改为 JSON，与 ELK/Loki 无缝集成。

**2. 进程内计数器不可观测**

`DONE_TASKS`、`FAILED_TASKS` 等计数器重启丢失，且无法从外部查询。

优化方向：
```python
# 方案一：暴露 Prometheus metrics
from prometheus_client import Counter, start_http_server
tasks_done = Counter('ragflow_tasks_done_total', 'Tasks completed')
tasks_failed = Counter('ragflow_tasks_failed_total', 'Tasks failed', ['error_type'])

# 方案二：将计数器写入 Redis（跨进程可见）
REDIS_CONN.incr(f"metrics:tasks_done:{date}")
```

**3. 无 /health 和 /ready 端点**

K8s / 负载均衡器需要标准健康检查端点：

```python
# 建议实现
@app.route("/health")
async def health():
    return {"status": "ok", "version": get_ragflow_version()}

@app.route("/ready")
async def ready():
    db_ok = check_db_connection()
    redis_ok = REDIS_CONN.health()
    es_ok = check_docstore_connection()
    if all([db_ok, redis_ok, es_ok]):
        return {"status": "ready"}
    return {"status": "not_ready", ...}, 503
```

**4. 无分布式追踪**

多个服务协作（HTTP → Redis → Task Executor → ES）时，单靠日志无法关联一次请求的完整链路。

优化方向：接入 OpenTelemetry，在请求入口注入 `trace_id`，传递到 Redis 消息体和任务日志中：

```python
# 在 Blueprint 中间件注入 trace_id
@app.before_request
async def inject_trace_id():
    g.trace_id = request.headers.get("X-Trace-Id", uuid.uuid4().hex)
```

**5. 日志轮转策略保守**

当前：每文件 10MB，保留 5 个 → 总计约 50MB per 进程。  
生产环境建议：按时间轮转（每日）+ 外部日志聚合，本地只保留 24-48 小时。

**6. API 耗时监控不完整**

`RAGFLOW_API_TIMING` 只记录认证时间，没有覆盖：
- 数据库查询耗时
- ES/Infinity 查询耗时
- LLM 首 token 延迟（TTFT）
- 流式响应总时长

优化方向：在路由层添加 `before_request`/`after_request` 钩子，记录完整端到端耗时到 Prometheus histogram。
