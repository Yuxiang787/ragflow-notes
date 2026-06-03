# 后端工程深度研究系列

本系列对 RAGFlow 后端的工程实现进行系统性深度分析，涵盖系统稳定性、并发能力、可观测性、安全机制等维度。每篇文档包含：
1. **现状分析**：代码层面的实现细节（附文件路径和行号）
2. **最佳实践对比**：与行业标准的差距
3. **优化方向**：具体可落地的改进建议

## 文档索引

| 文档 | 核心主题 |
|------|---------|
| [BE-01 服务端架构与启动流程](BE-01-server-architecture.md) | Quart/asyncio 服务器、Blueprint 动态注册、多进程启动序列 |
| [BE-02 并发模型与任务队列](BE-02-concurrency-task-queue.md) | Redis Streams consumer group、asyncio Semaphore、Lua 原子脚本 |
| [BE-03 数据层工程](BE-03-database-layer.md) | Peewee 重试连接池、双存储策略、分布式锁、迁移机制 |
| [BE-04 稳定性与容错设计](BE-04-stability-fault-tolerance.md) | 五层防御体系、信号处理、全局异常捕获、任务取消机制 |
| [BE-05 可观测性](BE-05-observability.md) | 日志基础设施、进度追踪、运行时诊断工具、三支柱分析 |
| [BE-06 安全机制](BE-06-security.md) | SSRF 防护与 DNS Pinning、JWT/API Token 认证、令牌桶限流 |
| [BE-07 LLM 集成工程](BE-07-llm-integration.md) | 模型抽象层、错误分类系统、重试抖动、模型族策略、流式输出 |
| [BE-08 配置管理体系](BE-08-configuration.md) | 三层配置来源、全量环境变量参考、Secret Key 共享机制 |

## 关键工程发现摘要

### 设计亮点

| 方面 | 实现 | 位置 |
|------|------|------|
| SSRF 防护 | allowlist + DNS Pinning，防重绑攻击 | `common/ssrf_guard.py` |
| 令牌桶限流 | Redis Lua 原子脚本，无竞态 | `rag/utils/redis_conn.py:73` |
| DB 重试连接池 | 指数退避，覆盖 MySQL/PG/OceanBase | `api/db/db_models.py:260` |
| 任务队列 | Redis Streams + PEL 恢复，at-least-once | `rag/svr/task_executor.py:177` |
| 模型族策略 | Qwen3/GPT-5/HunYuan/Kimi 参数特殊处理 | `rag/llm/chat_model.py:64` |
| 日志动态级别 | 运行时无重启修改日志级别 | `common/log_utils.py:75` |

### 主要改进空间

| 优先级 | 问题 | 建议 |
|--------|------|------|
| 高 | 无 Prometheus metrics | 暴露 `/metrics` 端点，监控任务队列积压 |
| 高 | 无 Circuit Breaker | LLM 上游宕机时快速失败而非积压重试 |
| 高 | CORS `allow_origin="*"` | 生产环境配置白名单来源 |
| 中 | JWT 无 `max_age` 过期 | 传入 `max_age=86400` 强制 24h 过期 |
| 中 | 无结构化日志（JSON） | 引入 structlog，对接 ELK/Loki |
| 中 | Secret Key 存 Redis 有丢失风险 | 改为环境变量显式设置 |
| 中 | 无 /health 和 /ready 端点 | 支持 K8s 健康探针 |
| 低 | 迁移无版本管理 | 引入 Alembic 或版本号表 |
| 低 | 连接池参数硬编码 | 暴露为环境变量 |
