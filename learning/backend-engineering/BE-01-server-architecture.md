# BE-01 — 服务端架构与启动流程

## 概览

RAGFlow 后端是一个基于 **Quart**（异步 Flask）的 Python 应用，以多进程模式运行：一个 HTTP API 主进程 + N 个 Task Executor 子进程并行处理后台任务。两类进程通过 Redis Streams 协作，共享 MySQL 和 Elasticsearch/Infinity 作为持久层。

```
                ┌─────────────────────────────────────────┐
                │         Docker 容器 / 操作系统进程组       │
                │                                         │
  HTTP 请求      │  ┌─────────────────────────────────────┐│
─────────────►  │  │   ragflow_server.py (Quart/asyncio)  ││
  :9380         │  │   • Blueprint 路由                    ││
                │  │   • 认证中间件                        ││
                │  │   • 进度更新线程 (daemon)             ││
                │  └────────────────┬────────────────────┘│
                │                   │ Redis Streams XADD   │
                │  ┌────────────────▼────────────────────┐│
                │  │           Redis Streams              ││
                │  │     svr_queue / svr_queue_1          ││
                │  └────────────────┬────────────────────┘│
                │                   │ XREADGROUP           │
                │  ┌────────────────▼─────────────────┐   │
                │  │  task_executor.py × WS 个进程      │   │
                │  │  (WS 默认 1，可通过 WS env 调整)    │   │
                │  └──────────────────────────────────┘   │
                └─────────────────────────────────────────┘
```

---

## 进程启动序列

入口脚本是 [docker/launch_backend_service.sh](../../docker/launch_backend_service.sh)。

```bash
# 启动 WS 个 Task Executor（每个是独立 Python 进程）
for ((i=0; i<WS; i++)); do
    task_exe "$i" &     # rag/svr/task_executor.py $i
done

# 启动主 HTTP 服务
run_server &            # api/ragflow_server.py
```

**关键参数：**

| 环境变量 | 默认值 | 含义 |
|---|---|---|
| `WS` | 1 | Task Executor 进程数 |
| `MAX_RETRIES` | 5 | 进程崩溃后最大重启次数 |

两类函数（`task_exe`、`run_server`）都包含独立的 retry 循环：进程异常退出后会自动重启，最多 5 次，超出后触发全局 `cleanup()` 终止所有子进程。

---

## HTTP 服务器（ragflow_server.py）

文件：[api/ragflow_server.py](../../api/ragflow_server.py)

### 启动序列（顺序严格）

```
init_root_logger("ragflow_server")       # 1. 初始化日志
show_configs()                            # 2. 打印所有配置
settings.init_settings()                  # 3. 加载配置（LLM、存储、Redis）
init_web_db()                             # 4. 建表 + DB 迁移（带分布式锁）
init_web_data()                           # 5. 插入默认数据（LLM factories 等）
GlobalPluginManager.load_plugins()        # 6. 加载 agent 插件
signal.signal(SIGINT/SIGTERM, handler)    # 7. 注册信号处理器
threading.Timer(1.0, start_update_thread) # 8. 延迟 1s 启动进度更新线程
app.run(HOST_IP, HOST_PORT, ...)          # 9. 启动 Quart HTTP 服务器
```

启动时间通过 `start_ts = time.time()`（第 21 行）记录，服务就绪后打印：
```
RAGFlow server is ready after {duration}s initialization.
```

### 后台进度更新线程

```python
# api/ragflow_server.py:48-64
def update_progress():
    redis_lock = RedisDistributedLock("update_progress", ...)
    while not stop_event.is_set():
        if redis_lock.acquire():
            DocumentService.update_progress()
            redis_lock.release()
        stop_event.wait(6)   # 每 6 秒执行一次
```

这个 daemon 线程通过 Redis 分布式锁保证集群中只有一个节点在执行进度汇总，即使多个 ragflow_server 实例同时运行也不会重复写入。

---

## Quart 应用（api/apps/__init__.py）

文件：[api/apps/__init__.py](../../api/apps/__init__.py)

Quart 是异步版 Flask，支持 `async def` 路由处理器，使用 `asyncio` 事件循环，非常适合大量 I/O 等待的 RAG 场景（LLM 流式输出、向量搜索、文件上传等）。

### 全局中间件

```python
app = Quart(__name__)
app = cors(app, allow_origin="*")          # 允许所有来源的跨域请求
QuartSchema(app)                           # OpenAPI schema 支持
app.url_map.strict_slashes = False         # /api/v1/foo 和 /api/v1/foo/ 均有效
app.json_encoder = CustomJSONEncoder       # 自定义 JSON 序列化（处理 datetime 等）
app.errorhandler(Exception)(server_error_response)  # 全局异常兜底

# 超时配置（针对慢速 LLM，默认 Quart 60s 不足）
app.config["RESPONSE_TIMEOUT"] = int(os.getenv("QUART_RESPONSE_TIMEOUT", 600))
app.config["BODY_TIMEOUT"]     = int(os.getenv("QUART_BODY_TIMEOUT",     600))

# 上传文件大小限制
app.config["MAX_CONTENT_LENGTH"] = int(os.getenv("MAX_CONTENT_LENGTH", 1024**3))  # 1GB
```

### Blueprint 动态注册

RAGFlow 不硬编码 Blueprint，而是通过文件系统扫描动态加载：

```python
# api/apps/__init__.py:~253-289
def search_pages_path(pages_dir):
    # 递归查找所有 .py 文件（排除 __init__）
    ...

def register_page(page_path):
    module = importlib.import_module(path_to_module(page_path))
    page_name = module.__name__.split(".")[-1]
    page.manager = Blueprint(page_name, module.__name__)
    # URL 前缀规则：
    #   api/apps/sdk/        → /api/{API_VERSION}/{page_name}
    #   api/apps/restful_apis/ → /api/{API_VERSION}/{page_name}
    #   api/apps/           → /{API_VERSION}/{page_name}
    app.register_blueprint(page.manager, url_prefix=...)
```

**已注册的 Blueprint 目录：**

| 目录 | URL 前缀 | 用途 |
|---|---|---|
| `api/apps/` | `/{API_VERSION}/{name}` | 传统 Web 接口 |
| `api/apps/sdk/` | `/api/{API_VERSION}/{name}` | SDK 兼容接口 |
| `api/apps/restful_apis/` | `/api/{API_VERSION}/{name}` | RESTful 资源接口 |

### 请求生命周期

```
HTTP 请求
  │
  ├─ cors() 中间件（CORS 头注入）
  │
  ├─ Blueprint 路由匹配
  │
  ├─ @login_required 装饰器（如有）
  │    └─ _load_user() → JWT 解码 / API Token 查找 → g.user
  │
  ├─ 路由 handler（async def）
  │    └─ await 各种 I/O 操作
  │
  ├─ 响应序列化（CustomJSONEncoder）
  │
  └─ @app.teardown_request
       └─ close_connection()  # 清理 30s 以上的陈旧 DB 连接
```

---

## Task Executor（rag/svr/task_executor.py）

文件：[rag/svr/task_executor.py](../../rag/svr/task_executor.py)

每个 Task Executor 进程是独立的 Python asyncio 事件循环，通过命令行参数区分编号：

```python
CONSUMER_NO   = "0" if len(sys.argv) < 2 else sys.argv[1]
CONSUMER_NAME = "task_executor_" + CONSUMER_NO
```

### 全局状态（进程级）

```python
PENDING_TASKS = 0     # 从 Redis 读取但尚未完成
LAG_TASKS     = 0     # unack 积压数
DONE_TASKS    = 0     # 本次启动后完成数
FAILED_TASKS  = 0     # 本次启动后失败数
CURRENT_TASKS = {}    # task_id → 任务信息（运行中）
```

### 异步并发控制（Semaphore）

```python
# rag/svr/task_executor.py:124-131
task_limiter  = asyncio.Semaphore(MAX_CONCURRENT_TASKS)          # 默认 5
chunk_limiter = asyncio.Semaphore(MAX_CONCURRENT_CHUNK_BUILDERS) # 默认 1
embed_limiter = asyncio.Semaphore(MAX_CONCURRENT_CHUNK_BUILDERS) # 默认 1
minio_limiter = asyncio.Semaphore(MAX_CONCURRENT_MINIO)          # 默认 10
kg_limiter    = asyncio.Semaphore(2)                              # GraphRAG 专用
```

每类操作用不同的 Semaphore 做资源隔离，防止 embedding 这类 GPU/网络密集型操作把所有并发槽占满。

### 解析器工厂

```python
# rag/svr/task_executor.py:85-102
FACTORY = {
    "general": naive,
    ParserType.PAPER.value: paper,
    ParserType.BOOK.value:  book,
    # ... 覆盖 PDF/Word/Excel/PPT/音频/邮件/法律/QA/图片等 14 种类型
}
```

---

## 端口分配

| 端口 | 服务 | 说明 |
|---|---|---|
| 80 / 443 | Nginx | Web UI + HTTPS 终止 |
| 9380 | ragflow_server | HTTP API |
| 9381 | Admin server | 管理接口 |
| 9382 | MCP server | Model Context Protocol 入口 |
| 9383 | Go admin | 内部管理 |
| 9384 | Go HTTP | 内部 HTTP |

---

## 关键设计决策

**为什么选 Quart 而非 Flask？**  
RAGFlow 大量场景需要长时间持有连接：LLM 流式输出（SSE）、大文件上传、向量搜索等。同步 Flask 每个请求阻塞一个线程，Quart 的 asyncio 模型可以在单进程内并发处理数千个 I/O 等待请求，同时保持代码结构与 Flask 高度兼容。

**为什么主进程 + 子进程而非线程池？**  
文档解析（PDF OCR、深度学习布局分析）是 CPU 密集型操作，受 Python GIL 限制。独立进程可以绕过 GIL，且进程崩溃不影响主 HTTP 服务，`launch_backend_service.sh` 的 retry 机制也更容易在进程粒度实现。

---

## 最佳实践对比与优化方向

### 1. 进程管理：Shell 脚本 vs 成熟工具

当前方案：`launch_backend_service.sh` 手写 retry 循环 + PID 数组管理。

**问题：**
- Bash 脚本不具备进程监控（CPU、内存）能力
- 无法设置内存上限防止 OOM Killer
- 无法做细粒度的重启策略（如指数退避重启延迟）

**最佳实践：** 使用 supervisord 或 s6-overlay 做进程管理：
```ini
# supervisord.conf
[program:ragflow-server]
command=python api/ragflow_server.py
autorestart=true
startretries=5
startsecs=10    # 至少运行 10s 才算启动成功
redirect_stderr=true

[program:task-executor-%(process_num)s]
command=python rag/svr/task_executor.py %(process_num)s
numprocs=%(ENV_WS)s    # 通过环境变量控制进程数
autorestart=true
```

### 2. Quart 无 Worker 并发模型

Quart 运行在单个进程内的单个 asyncio 事件循环上。生产环境通常需要多个 HTTP worker 进程来利用多核 CPU。

**问题：** 当前直接用 `app.run()`（开发服务器），不支持多进程 HTTP worker。

**最佳实践：** 使用 Hypercorn 或 Uvicorn 以多进程模式运行：
```bash
# Hypercorn（Quart 官方推荐）
hypercorn api.apps:app --workers 4 --bind 0.0.0.0:9380

# 或者用 Gunicorn + Uvicorn worker
gunicorn api.apps:app -w 4 -k uvicorn.workers.UvicornWorker
```

### 3. Blueprint 动态加载缺乏启动时验证

动态扫描文件系统注册 Blueprint，若某个文件有 import 错误，只会在第一次请求该路由时报错，不会在启动时失败快速反馈。

**优化方向：** 在 `register_page()` 中捕获 import 错误并记录，同时在启动完成后打印所有成功注册的路由数量。

### 4. 超时配置不够细粒度

当前 `QUART_RESPONSE_TIMEOUT=600s` 是全局设置，简单的健康检查 API 和耗时的 LLM 流式 API 共享同一超时值。

**最佳实践：** 按路由类型设置不同超时：
```python
# 轻量接口：5s
# RAG 查询接口：120s
# 文档处理流式接口：600s
```
