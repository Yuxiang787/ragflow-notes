# BE-03 — 数据层工程

## 总体设计

RAGFlow 使用双存储策略：

```
┌──────────────────────────────────────────────────────────────┐
│                        应用层                                  │
├──────────────────────┬───────────────────────────────────────┤
│    结构化元数据        │         文档向量 / 全文索引             │
│                      │                                       │
│  Peewee ORM          │    docStoreConn / msgStoreConn        │
│  (MySQL / PG / OB)   │    (ES / Infinity / OpenSearch / OB)  │
│                      │                                       │
│  连接池 + 自动重试     │    插件化适配器模式                     │
└──────────────────────┴───────────────────────────────────────┘
```

| 存储 | 职责 | 技术选型 |
|---|---|---|
| 关系型数据库 | 用户、租户、知识库、文档元数据、任务状态 | MySQL（默认）/ PostgreSQL / OceanBase |
| 文档存储 | Chunk 全文 + 向量索引 | Elasticsearch（默认）/ Infinity / OpenSearch / OceanBase |
| 对象存储 | 原始文件二进制（PDF/图片等） | MinIO / S3 / Azure / GCS / OSS / OpenDAL |
| 缓存/队列 | 会话、任务队列、分布式锁 | Redis（Valkey fork） |

---

## 关系型数据库层（Peewee ORM）

### 连接池与重试类

文件：[api/db/db_models.py](../../api/db/db_models.py)

Peewee 自带连接池（`PooledMySQLDatabase`），但其默认实现在连接断开时会直接抛异常。RAGFlow 为所有支持的数据库定义了带重试的连接池子类：

```python
# api/db/db_models.py:260-481
class RetryingPooledMySQLDatabase(PooledMySQLDatabase):
    def execute_sql(self, sql, params=None, commit=True):
        for attempt in range(self.max_retries + 1):  # 默认 6 次（0~5）
            try:
                return super().execute_sql(sql, params, commit)
            except (OperationalError, InterfaceError) as e:
                # 只对可重试错误码重试：2013（Lost connection）、2006（Gone away）
                if should_retry and attempt < self.max_retries:
                    self._handle_connection_loss()
                    time.sleep(self.retry_delay * (2 ** attempt))  # 指数退避：1,2,4,8,16s
                else:
                    raise
```

三个数据库各有对应子类，错误检测策略略有不同：

| 类 | 错误检测方式 | 典型错误 |
|---|---|---|
| `RetryingPooledMySQLDatabase` | 错误码 2013/2006 | Lost connection, Gone away |
| `RetryingPooledPostgresqlDatabase` | 错误消息子串匹配 | "connection", "server closed", "connection refused" |
| `RetryingPooledOceanBaseDatabase` | 错误码 + 消息（MySQL 协议兼容） | Lost connection, gone away |

### 连接恢复流程

```python
def _handle_connection_loss(self):
    try:
        self.close()           # 关闭当前损坏连接
    except Exception: pass
    try:
        self.connect()         # 尝试重新连接
    except Exception:
        time.sleep(0.1)
        self.connect()         # 第二次尝试（最后机会）
```

### 陈旧连接清理

```python
# api/db/db_models.py:659-664
def close_connection():
    DB.close_stale(age=30)    # 关闭空闲 30 秒以上的连接

# api/apps/__init__.py — teardown_request
@app.teardown_request
def close_db_conn(_):
    close_connection()        # 每个请求结束后调用
```

请求结束时自动清理，防止连接池被长期空闲连接占满。

### 数据库选择与实例化

```python
# api/db/db_models.py:484-511
class PooledDatabase(Enum):
    MYSQL     = RetryingPooledMySQLDatabase
    OCEANBASE = RetryingPooledOceanBaseDatabase
    POSTGRES  = RetryingPooledPostgresqlDatabase

@singleton  # 进程单例（PID 隔离）
class BaseDataBase:
    def __init__(self):
        self.database_connection = PooledDatabase[
            settings.DATABASE_TYPE.upper()
        ].value(db_name, max_retries=5, retry_delay=1, **database_config)
```

`@singleton` 装饰器（[common/decorator.py](../../common/decorator.py)）使用 `str(cls) + str(os.getpid())` 作为 key，保证同一进程内只有一个数据库连接池实例，不同进程（Task Executor 和主服务器）各自独立。

---

## 数据模型

### 基类

```python
# api/db/db_models.py:~152-176
class BaseModel(Model):
    create_time = BigIntegerField(null=True)
    create_date = DateTimeField(null=True)
    update_time = BigIntegerField(null=True)
    update_date = DateTimeField(null=True)

    @classmethod
    def get_or_none(cls, *query, **filters):
        # 内置软删除友好的查询

    def save(self, *args, **kwargs):
        self.update_time = current_timestamp()
        self.update_date = timestamp_to_datetime(self.update_time)
        super().save(*args, **kwargs)
```

所有模型自动维护 `create_time`/`update_time`（毫秒时间戳）和对应的 `date` 字段，无需手动管理。

### 核心模型关系

```
User (1) ──────────── (N) UserTenant
                              │
Tenant (1) ───────────────────┘
   │
   ├── (N) TenantLLM          # 每个租户的 LLM 配置
   ├── (N) Knowledgebase       # 知识库
   │         └── (N) Document  # 文档
   │                  └── (N) Task      # 解析任务
   │                  └── (N) Chunk     # (在 ES/Infinity 中)
   └── (N) Dialog              # 对话会话
            └── (N) Conversation
```

### 自定义字段类型

```python
# api/db/db_models.py:72-125
class JSONField(TextField):
    # 自动 json.dumps/loads，存 TEXT 列

class ListField(TextField):
    # 存储 Python list，透明序列化

class SerializedField(TextField):
    # 支持 JSON、Pickle 等多种序列化方式

class LongTextField(TextField):
    # MySQL LONGTEXT（最大 4GB）
```

---

## 数据库初始化与迁移

### 初始化（带分布式锁）

```python
# api/db/db_models.py:672-696
@DB.connection_context()
@DB.lock("init_database_tables", 60)    # 数据库级别分布式锁，防止并发建表
def init_database_tables():
    members = inspect.getmembers(sys.modules[__name__], inspect.isclass)
    for name, obj in members:
        if issubclass(obj, DataBaseModel) and obj != DataBaseModel:
            if not obj.table_exists():
                obj.create_table(safe=True)
    migrate_db()   # 运行迁移脚本
```

- `safe=True`：等同于 `CREATE TABLE IF NOT EXISTS`，幂等。
- 整个函数持有数据库锁 60 秒，确保多实例启动时只有一个实例执行迁移。

### 迁移机制

RAGFlow 不使用 Alembic，而是内置 `migrate_db()` 函数，通过 Peewee Migrator 手动描述 schema 变更，每次变更用 try/except 包裹以实现幂等性（`ALTER TABLE IF NOT EXISTS` 语义）。

---

## 文档存储层（docStoreConn）

### 可插拔适配器

```python
# common/settings.py:265-285
DOC_ENGINE = os.getenv('DOC_ENGINE', 'elasticsearch')

if DOC_ENGINE == 'elasticsearch':
    docStoreConn = ESConnection(...)
elif DOC_ENGINE == 'infinity':
    docStoreConn = InfinityConnection(...)
elif DOC_ENGINE == 'opensearch':
    docStoreConn = OSConnection(...)
elif DOC_ENGINE == 'oceanbase':
    docStoreConn = OBConnection(...)
```

所有适配器实现相同接口（`search`、`insert`、`update`、`delete`、`upsert`），业务代码对引擎无感知。

### 双存储实例

```python
docStoreConn = ...   # 主文档存储（chunk 向量+全文）
msgStoreConn = ...   # 消息存储（可独立配置，用于对话记忆）
```

两个存储可以指向不同的 Elasticsearch 集群，实现读写分离或业务隔离。

---

## 对象存储层

### 多后端支持

```python
# common/settings.py — init_settings()
STORAGE_IMPL_TYPE = os.getenv("STORAGE_IMPL_TYPE", "MINIO")

storage_backends = {
    "MINIO":     RAGFlowMinio,
    "AWS_S3":    RAGFlowS3,
    "AZURE_SPN": RAGFlowAzureSpnBlob,
    "AZURE_SAS": RAGFlowAzureSasBlob,
    "OSS":       RAGFlowOSS,
    "GCS":       RAGFlowGCS,
    "OPENDAL":   OpenDALStorage,
}
```

### 存储加密（可选）

```python
# common/settings.py:318-335
RAGFLOW_CRYPTO_ENABLED   = os.getenv("RAGFLOW_CRYPTO_ENABLED",   "false") == "true"
RAGFLOW_CRYPTO_ALGORITHM = os.getenv("RAGFLOW_CRYPTO_ALGORITHM", "aes-256-cbc")
```

启用后，所有写入对象存储的文件在应用层加密（AES-256-CBC），存储层持有的是密文，密钥在应用层管理。

---

## `with_retry` 装饰器

```python
# api/db/db_models.py:514-552
def with_retry(max_retries=3, retry_delay=1.0):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for retry in range(max_retries):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if retry < max_retries - 1:
                        time.sleep(retry_delay * (2**retry))
                    else:
                        raise
```

用于数据库锁操作（`lock()` / `unlock()`），确保获取锁的操作本身在网络抖动时可以自动重试。

---

## 数据库锁对比

| 锁类型 | 适用数据库 | 实现方式 | 作用域 |
|---|---|---|---|
| `MysqlDatabaseLock` | MySQL / OceanBase | `GET_LOCK()` / `RELEASE_LOCK()` | 命名字符串锁，进程级 |
| `PostgresDatabaseLock` | PostgreSQL | `pg_try_advisory_lock()` | Advisory lock，会话级 |
| `RedisDistributedLock` | 所有（通过 Redis） | `SET NX PX` + UUID value | 跨进程、跨机器 |

使用原则：
- **建表/迁移**：数据库锁（与 DB 同生命周期，不依赖 Redis）
- **跨进程协调**（进度更新、定时任务）：Redis 分布式锁

---

## 最佳实践对比与优化方向

### 1. 无版本化迁移管理

当前：`migrate_db()` 是手写的 Python 函数，每个 `ALTER TABLE` 用 try/except 包裹实现幂等性，缺乏版本号和执行历史记录。

**问题：**
- 无法知道数据库当前是哪个版本
- 迁移失败时不能安全回滚
- 多人协作时迁移脚本可能冲突

**最佳实践：** 使用 Alembic 做版本化迁移：
```bash
# 每次 schema 变更生成迁移脚本
alembic revision --autogenerate -m "add_column_to_document"
# 执行迁移
alembic upgrade head
# 回滚
alembic downgrade -1
```

或保持现有 Peewee 风格，但引入迁移版本表记录执行历史：
```python
class MigrationVersion(DataBaseModel):
    version = IntegerField(primary_key=True)
    applied_at = DateTimeField(default=datetime.now)
```

### 2. 连接池参数未暴露为配置

当前连接池大小等参数在代码中硬编码，无法通过环境变量调整：
```python
# api/db/db_models.py:502-509 — 无 max_connections 配置
pool_config = {'max_retries': 5, 'retry_delay': 1}
```

**最佳实践：** 暴露关键连接池参数：
```python
pool_config = {
    'max_connections': int(os.getenv("DB_POOL_MAX_CONNECTIONS", 20)),
    'stale_timeout': int(os.getenv("DB_POOL_STALE_TIMEOUT", 300)),
    'max_retries': 5,
    'retry_delay': 1,
}
```

### 3. ORM 查询无慢查询日志

当前只有 `peewee=WARNING` 级别日志，无法检测 N+1 查询和慢查询。

**最佳实践：** 开发环境开启 SQL 日志，生产环境记录慢查询：
```python
# 开发环境
import logging
logging.getLogger('peewee').setLevel(logging.DEBUG)

# 生产环境：在 execute_sql() 中计时
start = time.time()
result = super().execute_sql(sql, params, commit)
duration = time.time() - start
if duration > 1.0:  # 超过 1s
    logging.warning(f"Slow query ({duration:.2f}s): {sql[:200]}")
```

### 4. 文档存储适配器缺乏统一错误处理

`docStoreConn`（ES/Infinity/OpenSearch/OB）的适配器各自有不同的异常类型，上层调用者需要分别处理。

**最佳实践：** 在适配器基类定义统一异常体系：
```python
class DocStoreError(Exception): pass
class DocStoreConnectionError(DocStoreError): pass
class DocStoreIndexNotFoundError(DocStoreError): pass

# 各适配器将底层异常转换为统一异常
```

### 5. `close_stale(age=30)` 可能不够保守

`age=30`（秒）意味着每个请求结束时关闭空闲超过 30 秒的连接。对于高并发场景，这个策略可能导致连接频繁创建销毁。

**建议：** 根据实际 MySQL 的 `wait_timeout` 配置调整（默认 8 小时），更保守的策略是 `age=600`（10 分钟），避免在数据库服务端关闭连接之前主动关闭。
