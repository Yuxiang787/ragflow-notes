# BE-06 — 安全机制

## 安全边界总览

```
                  ┌─────────────────────────────────────────────┐
  外部请求          │              RAGFlow 安全层                   │
─────────────────► │                                             │
                  │  ① SSRF 防护（出站 HTTP 请求校验）              │
                  │  ② 身份认证（JWT / API Token）                 │
                  │  ③ 输入验证（参数校验 + 类型检查）               │
                  │  ④ 速率限制（令牌桶，Redis Lua 原子脚本）         │
                  │  ⑤ 敏感数据保护（日志脱敏 + 存储加密）            │
                  │  ⑥ 会话安全（Redis 存储 + 强 Secret Key）       │
                  └─────────────────────────────────────────────┘
```

---

## ① SSRF 防护

RAGFlow 允许用户配置外部 URL（爬虫、知识库数据源、LLM API 地址等），SSRF 是高风险攻击向量。

文件：[common/ssrf_guard.py](../../common/ssrf_guard.py)

### 核心校验逻辑

```python
def assert_url_is_safe(url, *, allowed_schemes=frozenset({"http", "https"})):
    parsed = urlparse(url)

    # 1. Scheme 白名单（只允许 http/https）
    if parsed.scheme not in allowed_schemes:
        raise ValueError(f"Disallowed URL scheme: {scheme!r}")

    # 2. 必须有 hostname
    if not parsed.hostname:
        raise ValueError("URL is missing a host.")

    # 3. DNS 解析，ALL 地址必须是全局可路由的
    addr_infos = socket.getaddrinfo(hostname, None)
    for _family, _type, _proto, _canonname, sockaddr in addr_infos:
        raw_ip = ipaddress.ip_address(sockaddr[0])
        eff_ip = _effective_ip(raw_ip)   # 处理 IPv4-mapped IPv6
        if not eff_ip.is_global:         # is_global 覆盖所有私有/回环/链路本地/保留地址
            raise ValueError(f"URL resolves to non-public address ({raw_ip})")

    return hostname, resolved_ip   # 返回供 DNS pinning 使用
```

**关键特性：**
- **全地址校验**：多 A 记录时，所有地址都必须通过 `is_global` 检查（`any()` 改为 `all()`）。
- **IPv4-mapped IPv6 归一化**：`::ffff:127.0.0.1` 在某些 Python 版本中 `is_global` 返回 True，`_effective_ip()` 先转换为 IPv4 再判断。
- **白名单思路**：用 `is_global` 而非维护私有地址黑名单，未来新的特殊地址范围不会遗漏。

### DNS Pinning（防止 DNS 重绑攻击）

DNS 重绑攻击：先解析到合法 IP 通过检验，再用 DNS TTL 切换到私有 IP 执行实际请求。

```python
# common/ssrf_guard.py:36-90
# monkey-patch socket.getaddrinfo
socket.getaddrinfo = _getaddrinfo_with_pins

@contextmanager
def pin_dns(hostname, ip):
    """同步调用（如 requests.get），线程本地 pin"""
    _tl.dns_pins[hostname] = ip
    yield
    del _tl.dns_pins[hostname]

@contextmanager
def pin_dns_global(hostname, ip):
    """异步调用（asyncio，DNS 可能在线程池中解析），全局 pin"""
    _global_dns_pins[hostname] = ip
    yield
    del _global_dns_pins[hostname]
```

用法：
```python
hostname, ip = assert_url_is_safe(url)
with pin_dns_global(hostname, ip):
    response = await httpx_client.get(url)   # 实际连接时使用已验证的 IP
```

---

## ② 身份认证

文件：[api/apps/__init__.py](../../api/apps/__init__.py)

### 认证流程

```python
def _load_user():
    authorization = request.headers.get("Authorization")

    # Bearer JWT Token
    if authorization.lower().startswith("bearer "):
        auth_token = authorization.split(maxsplit=1)[1]
        jwt = Serializer(secret_key=settings.SECRET_KEY)
        access_token = jwt.loads(auth_token)           # itsdangerous URLSafeTimedSerializer
        user = UserService.query(access_token=access_token, status="1")
        if user: return user[0]

    # 降级：尝试 API Token
    objs = APIToken.query(token=auth_token)
    if objs:
        user = UserService.query(id=objs[0].tenant_id, status="1")
        if user: return user[0]
```

**两种认证方式：**

| 方式 | 格式 | 用途 | 验证方式 |
|---|---|---|---|
| JWT Bearer Token | `Bearer eyJ...` | Web UI 登录后的会话 | itsdangerous 解码 + DB 查 access_token |
| API Token | 直接在 Authorization 头 | SDK / 第三方集成 | 直接查 APIToken 表 |

**安全验证细节：**
```python
# 防止空 token 登录
if not access_token or not access_token.strip():
    logging.warning("Authentication attempt with empty access token")
    return None

# 防止过短 token（可能是截断）
if len(access_token.strip()) < 32:
    logging.warning(f"... {len(access_token)} chars")
    return None
```

### Secret Key 管理

```python
# common/settings.py:140-156
def _get_or_create_secret_key():
    key = REDIS_CONN.get_or_create_secret_key()  # Redis 中存储统一 key
    if not key:
        key = secrets.token_urlsafe(32)           # 本地生成随机 key
    return key
```

- 使用 `secrets.token_urlsafe(32)` 生成密码学安全随机值
- 通过 Redis 在多实例间共享同一个 key（重要！否则不同节点的 JWT 互不兼容）

---

## ③ 输入验证

文件：[api/utils/api_utils.py](../../api/utils/api_utils.py)

```python
def validate_request(*required_args):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            request_data = await get_request_data()   # 支持 JSON 和 form data
            for arg_name, arg_type in required_args:
                if arg_name not in request_data:
                    return get_json_result(RetCode.ARGUMENT_ERROR,
                                           message=f"Missing argument: {arg_name}")
                if not isinstance(request_data[arg_name], arg_type):
                    return get_json_result(RetCode.ARGUMENT_ERROR,
                                           message=f"Type error: {arg_name}")
        ...
```

```python
def not_allowed_parameters(*params):
    """禁止某些参数（防止参数注入）"""
```

---

## ④ 速率限制

### 令牌桶算法（Redis Lua 原子实现）

```lua
-- rag/utils/redis_conn.py:73-112
local tokens = 前次剩余令牌
local delta  = max(0, now - last_ts)
tokens = min(capacity, tokens + delta * rate)   -- 补充令牌
if tokens < cost then return {0, tokens} end    -- 超限，拒绝
tokens = tokens - cost
redis.call("HMSET", key, "tokens", tokens, "timestamp", now)
redis.call("EXPIRE", key, ...)
return {1, tokens}
```

**特性：**
- 整个操作是 Redis 单个 Lua 脚本，原子执行，无竞态条件
- 支持 Burst：瞬时可消耗至 `capacity` 个请求
- 漏桶平滑：持续速率受 `rate` 限制
- 自动 GC：key 过期自动清理，不需要额外的 cleanup 任务

---

## ⑤ 敏感数据保护

### HTTP 日志脱敏

文件：[common/http_client.py](../../common/http_client.py)

```python
# 敏感 Query 参数
_SENSITIVE_QUERY_KEYS = {
    "client_secret", "secret", "code", "access_token",
    "refresh_token", "password", "token", "app_secret"
}

def _redact_sensitive_url_params(url):
    parsed = urlparse(url)
    # 移除 query string、userinfo、fragment
    return f"{scheme}://{hostname}:{port}{path}"

def _is_sensitive_url(url):
    # OAuth 端点（GitHub、Feishu）不记录任何 URL
    return url in configured_oauth_urls
```

日志示例：
- 原始：`GET https://api.github.com/oauth/token?code=abc123&client_secret=xyz`
- 脱敏：`GET https://api.github.com/oauth/token`

### 存储加密（可选）

```python
# common/settings.py
RAGFLOW_CRYPTO_ENABLED   = os.getenv("RAGFLOW_CRYPTO_ENABLED",   "false") == "true"
RAGFLOW_CRYPTO_ALGORITHM = os.getenv("RAGFLOW_CRYPTO_ALGORITHM", "aes-256-cbc")
```

启用后文件在写入 MinIO 前加密，密钥存储在应用层。

---

## ⑥ 会话安全

```python
# api/apps/__init__.py:76-83
app.config["SESSION_PERMANENT"] = False        # 关闭浏览器即失效
app.config["SESSION_TYPE"]     = "redis"       # 会话存 Redis，不存 Cookie
app.config["SESSION_REDIS"]    = redis_config
app.config['SECRET_KEY']       = settings.SECRET_KEY  # 跨节点一致
```

会话数据存储在 Redis Server 端，Cookie 中只存 session ID，即使 Cookie 被截获也无法直接读取会话内容。

---

## ⑦ CORS 配置

```python
# api/apps/__init__.py:60
app = cors(app, allow_origin="*")
```

**当前问题：`allow_origin="*"` 允许所有来源。**

---

## 最佳实践对比与优化方向

### 1. CORS 配置过宽

当前 `allow_origin="*"` 适合开发/自托管场景，生产部署时风险：
- 允许任意网页 JavaScript 调用 API（CSRF 攻击向量）
- 当 API 有副作用（写操作）时尤其危险

优化方向：
```python
ALLOWED_ORIGINS = os.getenv("CORS_ALLOWED_ORIGINS", "*").split(",")
app = cors(app, allow_origin=ALLOWED_ORIGINS, allow_credentials=True)
```

### 2. JWT 无过期时间检查

当前使用 `URLSafeTimedSerializer` 但未强制检查 `max_age`：
```python
access_token = jwt.loads(auth_token)  # 未传 max_age 参数
```

优化方向：
```python
access_token = jwt.loads(auth_token, max_age=86400)  # 24 小时过期
```

### 3. 速率限制未在路由层启用

令牌桶实现存在，但未在 HTTP 路由层自动应用。目前需要调用方手动调用限流 API。

优化方向：添加全局 `@app.before_request` 中间件，对认证失败请求、重要接口（登录、注册）自动应用速率限制：
```python
@app.before_request
async def rate_limit():
    key = f"rate_limit:{request.remote_addr}"
    allowed, _ = REDIS_CONN.token_bucket(key, capacity=100, rate=10)
    if not allowed:
        return get_json_result(RetCode.TOO_MANY_REQUESTS), 429
```

### 4. sync_request 日志未脱敏

`async_request` 有完整的 URL 脱敏，但 `sync_request` 中日志直接使用原始 URL：
```python
# common/http_client.py:222-225 — sync_request 中
logger.debug(f"sync_request {method} {url} -> ...")  # 未脱敏
logger.warning(f"sync_request ... failed for {method} {url}: {exc}")  # 未脱敏
```

优化方向：在 `sync_request` 中同样调用 `_redact_sensitive_url_params(url)`。

### 5. API Token 无过期机制

`APIToken` 表中的 token 永不过期（无 `expire_at` 字段），一旦泄露无法通过自然过期失效。

优化方向：
- 添加 `expire_at` 字段和过期检查
- 支持 token 自动轮换
- 记录 token 最后使用时间（`last_used_at`）

### 6. 无 Content-Type 强制校验

API 未强制要求 `Content-Type: application/json`，可能接受意外的内容类型。

### 7. 无请求大小限制（除文件上传）

```python
app.config["MAX_CONTENT_LENGTH"] = 1GB  # 全局上限
```

但单个 JSON API 请求没有更细粒度的大小限制，大型恶意请求体会消耗服务器内存。

优化方向：对非文件上传接口设置较小的内容长度限制（如 1MB）。
