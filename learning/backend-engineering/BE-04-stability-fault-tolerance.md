# BE-04 — 稳定性与容错设计

## 防御层级

RAGFlow 的稳定性设计分为五个层级，从最外层到最内层逐级兜底：

```
┌─────────────────────────────────────────────────────────┐
│ L1: 进程级重启（launch_backend_service.sh retry 循环）    │
├─────────────────────────────────────────────────────────┤
│ L2: 信号处理（SIGINT/SIGTERM 优雅退出）                   │
├─────────────────────────────────────────────────────────┤
│ L3: 全局异常处理（Quart errorhandler）                    │
├─────────────────────────────────────────────────────────┤
│ L4: 数据库连接重试（RetryingPooled*Database）             │
├─────────────────────────────────────────────────────────┤
│ L5: 任务取消检测（TaskCanceledException）                 │
└─────────────────────────────────────────────────────────┘
```

---

## L1：进程级重启

文件：[docker/launch_backend_service.sh](../../docker/launch_backend_service.sh)

```bash
task_exe() {
    local retry_count=0
    while ! $STOP && [ $retry_count -lt $MAX_RETRIES ]; do  # MAX_RETRIES=5
        python3 rag/svr/task_executor.py "$task_id"
        EXIT_CODE=$?
        if [ $EXIT_CODE -eq 0 ]; then break
        else
            retry_count=$((retry_count + 1))
            sleep 2     # 重启前等待 2 秒，避免快速失败循环
        fi
    done
    if [ $retry_count -ge $MAX_RETRIES ]; then
        cleanup    # 5 次全部失败后，终止整个进程组
    fi
}
```

**关键特征：**
- 指数退避：仅 sleep 2s（固定），避免重启风暴
- 连坐机制：一个组件彻底失败 → `cleanup()` 终止所有子进程 → 容器编排层（Docker/K8s）接管重启
- 主服务和每个 Task Executor 独立管理各自的 retry 计数

---

## L2：信号处理与优雅退出

### HTTP 服务器

```python
# api/ragflow_server.py:66-71
def signal_handler(sig, frame):
    logging.info("Received interrupt signal, shutting down...")
    shutdown_all_mcp_sessions()   # 关闭所有 MCP 会话连接
    stop_event.set()              # 通知后台线程停止
    stop_event.wait(1)            # 等待 1 秒让线程看到停止信号
    sys.exit(0)

signal.signal(signal.SIGINT,  signal_handler)
signal.signal(signal.SIGTERM, signal_handler)
```

### Task Executor

```python
# rag/svr/task_executor.py:136-140
def signal_handler(sig, frame):
    logging.info("Received interrupt signal, shutting down...")
    stop_event.set()
    time.sleep(1)
    sys.exit(0)
```

**优雅退出流程：**
1. 收到信号 → `stop_event.set()`
2. `update_progress` 线程的 `stop_event.wait(6)` 提前返回
3. Task Executor 的主循环 `while not stop_event.is_set()` 退出
4. 当前正在处理的任务不会被 ACK → 重启后从 PEL 恢复

### faulthandler（调试兜底）

```python
# api/ragflow_server.py:74
# rag/svr/task_executor.py:~ 启动处
faulthandler.enable()
```

`faulthandler` 在进程收到 `SIGSEGV`、`SIGFPE` 等致命信号时，自动将 Python 调用栈打印到 stderr，帮助定位 C 扩展崩溃（如 PDF 解析库、OCR）。

---

## L3：全局异常处理

### HTTP 层兜底

```python
# api/apps/__init__.py:67
app.errorhandler(Exception)(server_error_response)
```

所有未捕获的异常都会到达 `server_error_response`：

```python
# api/utils/api_utils.py:~135-150
def server_error_response(e):
    # 特殊情况处理
    if '401' in str(e) or 'Unauthorized' in repr(e):
        return get_json_result(RetCode.UNAUTHORIZED, message=str(e)), 401
    if 'index_not_found' in str(e).lower():
        return get_json_result(RetCode.DATA_ERROR, message="Index not found"), 500
    # 通用兜底
    logging.exception(e)
    return get_json_result(RetCode.SERVER_ERROR, message=repr(e)), 500
```

**401 分类处理（三个来源）：**
```python
# api/apps/__init__.py:305-333
@app.errorhandler(QuartAuthUnauthorized)   # quart_auth 抛出的
@app.errorhandler(WerkzeugUnauthorized)    # werkzeug 抛出的
@app.errorhandler(Exception)               # 所有其他异常
```

### 统一响应格式

```python
# api/utils/api_utils.py:247-250
def get_json_result(retcode=RetCode.SUCCESS, message="success", data=None):
    return jsonify({"code": retcode, "message": message, "data": data})
```

所有 API 响应（包括错误）都是相同的 `{"code", "message", "data"}` 结构，客户端只需检查 `code` 字段。

---

## L4：数据库连接重试

详见 [BE-03](./BE-03-database-layer.md)，核心要点：
- `execute_sql()` 和 `begin()` 都有独立的重试逻辑
- 指数退避：1s → 2s → 4s → 8s → 16s（最多 5 次）
- 仅对可重试错误码重试，非瞬时错误（语法错误、约束违反）立即抛出

---

## L5：任务取消检测

```python
# rag/svr/task_executor.py:143-174
def set_progress(task_id, from_page, to_page, prog, msg):
    cancel = has_canceled(task_id)    # 轮询 DB 检查用户是否取消
    if cancel:
        prog = -1
        msg += " [Canceled]"
        TaskService.update_progress(task_id, {"progress": -1, "progress_msg": msg})
        raise TaskCanceledException(msg)    # 中断当前任务
```

`set_progress()` 在每次进度更新时检查取消标志，一旦用户在 UI 取消任务，下次调用 `set_progress()` 时任务会通过异常机制立即终止，而不是等待当前页面/步骤完成。

### TaskCanceledException 的传播

```python
# common/exceptions.py
class TaskCanceledException(Exception):
    pass
```

这是个明确的 "正常终止" 异常，Task Executor 的顶层会捕获它并做清理（标记任务状态、xack 消息），而不是当做错误记录。

---

## 数据库连接泄漏防护

### Teardown Hook

```python
# api/apps/__init__.py:335-337
@app.teardown_request
async def teardown_request(exc):
    close_connection()   # DB.close_stale(age=30)
```

每个 HTTP 请求结束后（无论成功还是异常），自动关闭 30 秒以上空闲的连接。

### Task Executor 中的主动清理

```python
# rag/svr/task_executor.py:165
close_connection()    # set_progress() 内部每次调用后清理
```

文档解析任务持续时间可能达数分钟，期间频繁调用 `set_progress()` 并在每次调用后主动关闭陈旧连接，防止长时间任务累积大量空闲连接。

---

## 未捕获异常的 Fallback

### 服务器崩溃处理

```python
# api/ragflow_server.py:146-153
try:
    app.run(...)
except Exception as e:
    logging.exception(f"Unhandled exception: {e}")
    stop_event.set()
    stop_event.wait(1)
    os.kill(os.getpid(), signal.SIGKILL)   # 强制自杀，让进程管理器重启
```

如果 Quart 服务器本身崩溃（极罕见），通过 `SIGKILL` 强制退出，确保容器/进程管理器能检测到非零退出码并触发重启。

---

## 已知设计权衡

| 问题 | 当前设计 | 权衡 |
|---|---|---|
| 无 Circuit Breaker | LLM 调用失败直接重试 | 简单，但上游 LLM 宕机时可能积压大量任务 |
| 无全局请求超时 | 依赖 `QUART_RESPONSE_TIMEOUT=600s` | 慢速 LLM 可能长期占用连接 |
| 任务取消靠轮询 | `has_canceled()` 每次 `set_progress()` 查 DB | 延迟等于进度更新间隔，非实时 |
| 重试无去重 | PEL 恢复会重处理同一任务 | 任务需要幂等（文档解析是幂等的，结果覆盖写） |

---

## 最佳实践对比与优化方向

### 1. 缺乏 Circuit Breaker（熔断器）

当前：LLM 调用失败直接重试，无熔断机制。

**问题：** 当上游 LLM 服务宕机时，所有任务会持续重试直到超时，占用大量任务槽，导致其他任务无法执行。

**最佳实践：** 使用 Circuit Breaker 模式（如 `pybreaker`）：
```python
import pybreaker

llm_breaker = pybreaker.CircuitBreaker(
    fail_max=5,              # 连续 5 次失败后打开
    reset_timeout=60,        # 60 秒后进入 half-open 状态
)

@llm_breaker
def call_llm(messages, ...):
    return llm_client.chat.completions.create(...)
```

Circuit Breaker 状态：
- **Closed（正常）**：请求正常通过
- **Open（熔断）**：立即失败，不发网络请求（快速失败）
- **Half-Open（探测）**：允许一个请求通过，验证服务是否恢复

### 2. 进程重启无延迟退避

```bash
# launch_backend_service.sh:84
sleep 2   # 固定 2s，不会随失败次数增加
```

连续失败时固定 2s 重启间隔可能导致：
- 数据库还未恢复时进程反复启动失败
- 日志被大量「Starting...」信息淹没

**最佳实践：** 指数退避：
```bash
sleep $((2 ** retry_count))   # 2, 4, 8, 16, 32 秒
```

### 3. `faulthandler` 输出到 stderr，可能丢失

`faulthandler.enable()` 默认输出到 `sys.stderr`，在容器环境中如果 stderr 未被日志收集，崩溃时的调用栈会丢失。

**优化方向：** 配置 faulthandler 输出到文件：
```python
import faulthandler
crash_log = open(f"/ragflow/logs/crash_{os.getpid()}.log", "w")
faulthandler.enable(file=crash_log)
```

### 4. 任务取消检测延迟

`has_canceled()` 在 `set_progress()` 时检查，而 `set_progress()` 不是实时调用的（可能每处理若干页才调用一次）。

**问题：** 用户取消任务后，实际停止可能延迟 10-60 秒（取决于解析器的进度更新频率）。

**优化方向：** 对于长时间任务，添加独立的取消检查定时器：
```python
async def cancellation_watcher(task_id, stop_event):
    while not stop_event.is_set():
        if has_canceled(task_id):
            stop_event.set()
        await asyncio.sleep(5)   # 每 5 秒检查一次
```

### 5. 无全局超时保护

当前：单个任务如果卡住（如等待 LLM 响应、大文件 I/O），会永久占用 `task_limiter` 槽位，即使 `WORKER_HEARTBEAT_TIMEOUT=120s` 也只是记录，不会强制终止任务。

**最佳实践：**
```python
async def execute_with_timeout(task, timeout_seconds=3600):
    try:
        async with asyncio.timeout(timeout_seconds):
            await do_handle_task(task)
    except asyncio.TimeoutError:
        logging.error(f"Task {task['id']} exceeded {timeout_seconds}s timeout")
        TaskService.fail_task(task['id'], "Task timeout")
```
