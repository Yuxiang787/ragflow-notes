# BE-08 — 配置管理体系

## 配置来源层级

RAGFlow 的配置有三层来源，后者覆盖前者：

```
优先级（低 → 高）

1. 代码默认值
   └─ os.getenv("KEY", "default_value")

2. service_conf.yaml（YAML 配置文件）
   └─ docker/service_conf.yaml.template → docker/service_conf.yaml
   └─ get_base_config("section", {})

3. 环境变量
   └─ docker/.env → docker-compose 注入
   └─ os.getenv("KEY")
```

---

## 核心配置文件

| 文件 | 作用 |
|---|---|
| `docker/.env` | 所有环境变量，主入口 |
| `docker/service_conf.yaml.template` | YAML 配置模板，生成 `service_conf.yaml` |
| `docker/service_conf.yaml` | 运行时 YAML 配置（自动生成，不直接编辑） |
| `conf/llm_factories.json` | 所有支持的 LLM factory 元数据 |
| `pyproject.toml` | Python 依赖 |

---

## `init_settings()` 初始化流程

文件：[common/settings.py](../../common/settings.py)

```python
def init_settings():
    # 1. 数据库类型和连接配置
    DATABASE_TYPE = os.getenv("DB_TYPE", "mysql")
    DATABASE = decrypt_database_config(name=DATABASE_TYPE)

    # 2. LLM 配置（从 service_conf.yaml 读取）
    llm_settings = get_base_config("user_default_llm", {})
    LLM_FACTORY   = llm_settings.get("factory", "")
    API_KEY       = llm_settings.get("api_key")
    ALLOWED_LLM_FACTORIES = llm_settings.get("allowed_factories", None)

    # 3. 各类型默认模型（支持字符串或 dict 格式）
    CHAT_MDL      = _parse_model_entry(...)
    EMBEDDING_MDL = _parse_model_entry(...)
    RERANK_MDL    = _parse_model_entry(...)

    # 4. 服务地址
    HOST_IP   = get_base_config("ragflow", {}).get("host", "127.0.0.1")
    HOST_PORT = get_base_config("ragflow", {}).get("http_port")

    # 5. Secret Key（通过 Redis 跨节点共享）
    SECRET_KEY = _get_or_create_secret_key()

    # 6. 文档存储引擎
    DOC_ENGINE = os.getenv("DOC_ENGINE", "elasticsearch")
    docStoreConn = ...  # 根据 DOC_ENGINE 选择实现

    # 7. 对象存储
    STORAGE_IMPL_TYPE = os.getenv("STORAGE_IMPL", "MINIO")
    STORAGE_IMPL = StorageFactory.create(...)

    # 8. 存储加密
    if os.getenv("RAGFLOW_CRYPTO_ENABLED", "false") == "true":
        STORAGE_IMPL = create_encrypted_storage(STORAGE_IMPL, ...)

    # 9. 检索器初始化
    retriever    = search.Dealer(docStoreConn)
    kg_retriever = KGSearch(docStoreConn)

    # 10. 邮件配置
    SMTP_CONF = get_base_config("smtp", {})
```

`init_settings()` 是一个幂等的全局初始化函数，在 HTTP 服务器和 Task Executor 启动时各调用一次，完成所有全局状态的初始化。

---

## 配置项分类

### 数据库与存储

| 环境变量 | 默认值 | 含义 |
|---|---|---|
| `DB_TYPE` | `mysql` | 关系型数据库类型（mysql/postgresql/oceanbase） |
| `DOC_ENGINE` | `elasticsearch` | 文档存储引擎（elasticsearch/infinity/opensearch/oceanbase） |
| `STORAGE_IMPL` | `MINIO` | 对象存储实现 |
| `RAGFLOW_CRYPTO_ENABLED` | `false` | 是否加密存储文件 |
| `RAGFLOW_CRYPTO_ALGORITHM` | `aes-256-cbc` | 加密算法 |
| `RAGFLOW_CRYPTO_KEY` | - | 加密密钥（不设则自动生成） |

### 并发与性能

| 环境变量 | 默认值 | 含义 |
|---|---|---|
| `WS` | `1` | Task Executor 进程数 |
| `MAX_CONCURRENT_TASKS` | `5` | 每个 Executor 最大并发任务数 |
| `MAX_CONCURRENT_CHUNK_BUILDERS` | `1` | 最大并发 chunk/embedding 数 |
| `MAX_CONCURRENT_MINIO` | `10` | 最大并发对象存储操作数 |
| `DOC_BULK_SIZE` | `4` | 文档批量写入大小 |
| `EMBEDDING_BATCH_SIZE` | `16` | Embedding 批量计算大小 |

### HTTP 服务

| 环境变量 | 默认值 | 含义 |
|---|---|---|
| `QUART_RESPONSE_TIMEOUT` | `600` | 响应超时（秒） |
| `QUART_BODY_TIMEOUT` | `600` | 请求体读取超时（秒） |
| `MAX_CONTENT_LENGTH` | `1073741824` | 最大请求体（1GB）|
| `RAGFLOW_DEBUGPY_LISTEN` | `0` | debugpy 监听端口（0 = 禁用） |
| `RAGFLOW_API_TIMING` | - | 是否记录 API 耗时 |

### LLM 调用

| 环境变量 | 默认值 | 含义 |
|---|---|---|
| `LLM_TIMEOUT_SECONDS` | `600` | LLM 请求超时 |
| `LLM_MAX_RETRIES` | `5` | LLM 最大重试次数 |
| `LLM_BASE_DELAY` | `2.0` | LLM 重试基础延迟（秒） |
| `WORKER_HEARTBEAT_TIMEOUT` | `120` | 任务心跳超时（秒） |

### 安全与访问控制

| 环境变量 | 默认值 | 含义 |
|---|---|---|
| `REGISTER_ENABLED` | `1` | 是否允许新用户注册 |
| `DISABLE_PASSWORD_LOGIN` | `false` | 是否只允许 SSO 登录 |
| `SANDBOX_ENABLED` | `0` | 是否启用代码沙箱 |
| `SANDBOX_HOST` | `sandbox-executor-manager` | 沙箱服务地址 |
| `MAX_FILE_NUM_PER_USER` | `0` (不限) | 每个用户最大文件数 |

### 日志

| 环境变量 | 默认值 | 含义 |
|---|---|---|
| `LOG_LEVELS` | - | 包级别日志，如 `peewee=DEBUG,root=INFO` |

### 外部 HTTP 客户端

| 环境变量 | 默认值 | 含义 |
|---|---|---|
| `HTTP_CLIENT_TIMEOUT` | `15` | 外部 HTTP 超时 |
| `HTTP_CLIENT_MAX_RETRIES` | `2` | 外部 HTTP 最大重试 |
| `HTTP_CLIENT_BACKOFF_FACTOR` | `0.5` | 重试退避系数 |
| `HTTP_CLIENT_PROXY` | - | HTTP 代理 |
| `HTTP_CLIENT_USER_AGENT` | `ragflow-http-client` | User-Agent |

---

## 配置解密机制

```python
# common/config_utils.py — decrypt_database_config()
def decrypt_database_config(name: str) -> dict:
    config = get_base_config(name, {})
    # 如果 password 字段使用了加密（Base64+AES），则解密
    # 否则直接返回明文配置
    return config
```

敏感配置（数据库密码、API Key）可以在 `service_conf.yaml` 中加密存储，启动时解密。

---

## 模型名称解析

### `_parse_model_entry()` — 支持字符串和 dict 格式

```python
# common/settings.py:380-391
def _parse_model_entry(entry):
    if isinstance(entry, str):
        return {"name": entry, "factory": None, "api_key": None, "base_url": None}
    if isinstance(entry, dict):
        name = entry.get("name") or entry.get("model") or ""
        return {"name": name, "factory": ..., "api_key": ..., "base_url": ...}
```

### `_resolve_per_model_config()` — 合并 factory 默认值

```python
# common/settings.py:394-408
def _resolve_per_model_config(entry_dict, backup_factory, backup_api_key, backup_base_url):
    name = entry_dict["name"] or ""
    factory = entry_dict["factory"] or backup_factory or ""
    api_key = entry_dict["api_key"] or backup_api_key or ""
    base_url = entry_dict["base_url"] or backup_base_url or ""

    # 模型名规范化：gpt-4@OpenAI
    if name and "@" not in name and factory:
        name = f"{name}@{factory}"

    return {"model": name, "factory": factory, "api_key": api_key, "base_url": base_url}
```

模型 ID 格式：`{model_name}@{factory_name}`，例如 `gpt-4o@OpenAI`、`deepseek-chat@DeepSeek`。

---

## Secret Key 共享机制

集群部署时，所有节点必须使用相同的 Secret Key（用于 JWT 签发和验证）：

```python
# common/settings.py:140-156
def _get_or_create_secret_key():
    generated_key = secrets.token_hex(32)
    # 用 Redis 原子 SET NX 操作：
    # - 首个节点设置 key 并存入 Redis
    # - 后续节点读取已存在的 key
    secret_key = REDIS_CONN.get_or_create_secret_key("ragflow:system:secret_key", generated_key)
    logging.warning("SECURITY WARNING: Using auto-generated SECRET_KEY.")
    return secret_key
```

**隐患**：如果 Redis 重启且未持久化，所有已签发的 JWT 会立即失效（用户需重新登录）。

---

## 全局变量模式的权衡

`common/settings.py` 使用全局变量存储所有运行时配置（`CHAT_MDL`、`docStoreConn` 等）。

**优点：**
- 简单，代码中 `from common import settings; settings.CHAT_MDL` 直接访问
- 避免依赖注入的复杂性

**缺点：**
- 全局可变状态，测试困难（需要 mock 或重置）
- 无类型检查（IDE 无法推断 `docStoreConn` 的具体类型）
- 并发修改无锁保护（但实际上只在启动时写入，之后只读）

---

## 最佳实践对比与优化方向

### 1. 无配置热重载

当前：修改任何配置需要重启服务。  
最佳实践（12-Factor App）：将配置变更操作与服务重启解耦。

优化方向：
- 日志级别已支持运行时修改（`set_log_level()`），可扩展到更多配置
- 将 `LLM_MAX_RETRIES`、`MAX_CONCURRENT_TASKS` 等操作型配置存入 Redis，支持热更新

### 2. Secret Key 存入 Redis 有风险

Redis 持久化默认不开启（或 RDB 间隔较长），Redis 重启 + 数据丢失会导致全量用户登出。

最佳实践：
```python
# 方案一：通过环境变量显式设置（推荐）
SECRET_KEY = os.environ.get("RAGFLOW_SECRET_KEY")
if not SECRET_KEY or len(SECRET_KEY) < 32:
    raise ValueError("RAGFLOW_SECRET_KEY must be set and >= 32 chars")

# 方案二：存入数据库（更持久）
```

### 3. `init_settings()` 是大型函数（400+ 行副作用）

全部副作用（初始化全局变量、连接数据库、初始化存储）集中在一个函数中，难以测试和分段初始化。

最佳实践：拆分为职责单一的初始化函数：
```python
def init_database():   ...
def init_docstore():   ...
def init_storage():    ...
def init_llm():        ...
def init_settings():   # 只负责编排调用顺序
    init_database()
    init_docstore()
    init_storage()
    init_llm()
```

### 4. 缺乏配置校验

`init_settings()` 中很多配置未做有效性校验，错误配置（如错误的 ES 地址）会推迟到运行时才报错。

优化方向：引入 Pydantic Settings：
```python
from pydantic_settings import BaseSettings

class RAGFlowSettings(BaseSettings):
    db_type: Literal["mysql", "postgresql", "oceanbase"] = "mysql"
    doc_engine: Literal["elasticsearch", "infinity", "opensearch"] = "elasticsearch"
    max_concurrent_tasks: Annotated[int, Field(ge=1, le=100)] = 5
    llm_timeout_seconds: Annotated[int, Field(ge=30)] = 600
    
    class Config:
        env_file = ".env"
```

Pydantic Settings 可以在启动时立即发现配置错误，而不是等到第一次使用时才崩溃。

### 5. 无配置版本管理

当升级 RAGFlow 版本时，新增的必要环境变量没有明确的提示机制。

优化方向：
```python
REQUIRED_ENV_VARS = ["DB_TYPE", "DOC_ENGINE", ...]
for var in REQUIRED_ENV_VARS:
    if not os.getenv(var):
        logging.warning(f"Environment variable {var} not set, using default")
```

### 6. 配置文档分散

关键配置分散在 `docker/.env`、`service_conf.yaml.template`、代码中的 `os.getenv()` 三处，没有统一的配置参考文档。

优化方向：自动生成配置文档（从代码中的 `os.getenv()` 调用提取配置项、默认值、描述）。
