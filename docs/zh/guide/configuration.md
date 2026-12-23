# 配置说明

ArchForge 使用 Spring Boot 基于 Profile 的配置系统，自定义属性前缀为 `arch-forge`。

## Profile 体系

| Profile | 文件 | 数据库 | Redis | Flyway | 验证码 |
|---------|------|----------|-------|--------|---------|
| **dev**（默认） | `application-dev.yaml` | Testcontainers PostgreSQL | Testcontainers Redis | 已禁用 | 已禁用 |
| **test** | `application-test.yaml` | PostgreSQL | 真实 Redis | 已启用 | 已启用 |
| **prod** | `application-prod.yaml` | PostgreSQL（主从） | 真实 Redis | 已启用 | 已启用 |

通过环境变量或 JVM 参数切换 Profile：

```bash
# Environment variable
SPRING_PROFILES_ACTIVE=prod ./gradlew :archforge-server-admin:bootRun

# JVM argument
java -Dspring.profiles.active=prod -jar archforge-server-admin.jar
```

## 配置文件

```
archforge-archforge-server-admin/src/main/resources/
├── application.yaml              # 共享基础配置（所有 Profile）
├── application-dev.yaml          # 开发环境覆盖配置
├── application-test.yaml.example # 测试环境模板（复制后编辑）
├── application-prod.yaml.example # 生产环境模板（复制后编辑）
└── log4j2-spring.xml            # 日志配置（含 <SpringProfile> 区分）
```

::: warning
`application-test.yaml` 和 `application-prod.yaml` 已被 gitignore。请始终从 `.example` 文件复制并填入真实配置值。
:::

## ArchForge 属性（`arch-forge.*`）

### 核心设置

```yaml
arch-forge:
  name: ArchForge                      # Application name
  version: 1.0.0                      # Version string
  copyright-year: 2025                # Footer copyright year
  captcha-type: math                  # Captcha type: "math" or "text"
  rsa-private-key: "MIICeAIB..."     # RSA key for frontend encryption
```

### Sa-Token 配置

认证使用 **Sa-Token**，不是 JWT / Spring Security。管理端用 `StpAdminUtil`，C 端用 `StpWebUtil`。

```yaml
sa-token:
  token-name: Authorization
  token-prefix: Bearer
  timeout: 604800                     # 7 days
  token-style: uuid
  is-read-cookie: false
```

::: danger
生产环境密钥 **没有默认值**。必须显式配置 `DB_PASSWORD`、Redis、RSA 等环境变量。
:::

### Token 配置

```yaml
arch-forge:
  token:
    header: Authorization             # HTTP header name
    auto-refresh-time: 20             # Auto-refresh threshold (minutes)
```

### 验证码配置

```yaml
arch-forge:
  captcha:
    enabled: true                     # Enable/disable login captcha
```

### 服务器监控

```yaml
arch-forge:
  monitor:
    enabled: true                     # Enable Oshi system monitoring
```

### 内嵌服务（仅开发环境）

```yaml
arch-forge:
  embedded:
    redis: true                       # Start Redis via Testcontainers
    postgresql: true                  # Start PostgreSQL via Testcontainers
    rustfs: true                       # Start RustFS (S3) via Testcontainers
```

### 数据脱敏

```yaml
arch-forge:
  sensitive:
    enabled: true                     # Enable sensitive data masking in responses
```

## 数据源配置

ArchForge 使用 `dynamic-datasource-spring-boot4-starter` 实现多数据源支持和主从路由。

### 开发环境（Testcontainers PostgreSQL）

```yaml
spring:
  datasource:
    dynamic:
      primary: master
      strict: false
      datasource:
        master:
          driver-class-name: org.postgresql.Driver
          url: jdbc:postgresql://${TESTCONTAINERS_PG_HOST}:${TESTCONTAINERS_PG_PORT}/archforge
          username: archforge
          password: archforge
        slave:
          driver-class-name: org.postgresql.Driver
          url: jdbc:postgresql://${TESTCONTAINERS_PG_HOST}:${TESTCONTAINERS_PG_PORT}/archforge
          username: archforge
          password: archforge
```

::: tip
在开发模式下，Testcontainers 会自动启动 PostgreSQL 并注入连接属性。无需手动配置这些值。
:::

### 生产环境（PostgreSQL）

```yaml
spring:
  datasource:
    dynamic:
      primary: master
      strict: false
      datasource:
        master:
          driver-class-name: org.postgresql.Driver
          url: jdbc:postgresql://master-host:5432/archforge
          username: ${DB_USERNAME}
          password: ${DB_PASSWORD}
        slave:
          driver-class-name: org.postgresql.Driver
          url: jdbc:postgresql://slave-host:5432/archforge
          username: ${DB_USERNAME}
          password: ${DB_PASSWORD}
```

名字是固定的：主库叫 `master`，可选的只读从库叫 `slave`。在控制器方法上加 `@DS("slave")` 就从从库读——只用于能容忍复制延迟的读（`GET /web/articles` 和 `GET /web/categories` 就是这样）。`strict: false` 时，没有配置 `slave` 会回落到主库。

## Flyway 配置

```yaml
arch-forge:
  flyway:
    enabled: true    # Enable Flyway migrations (test/prod only)

spring:
  jpa:
    hibernate:
      ddl-auto: validate   # Flyway manages DDL; Hibernate only validates
```

详见 [数据库迁移](/zh/guide/database-migration.md) 获取完整的 Flyway 指南。

## 文件存储配置

ArchForge 支持文件上传/下载，提供两种后端选项：**本地**文件系统和 **S3 兼容**存储（如 RustFS）。

### 本地存储

```yaml
arch-forge:
  file-storage:
    type: local
    local:
      base-path: /data/archforge/uploads    # Directory for stored files
```

### S3 / RustFS 存储

```yaml
arch-forge:
  file-storage:
    type: s3
    s3:
      endpoint: http://localhost:9000       # RustFS or S3 endpoint
      access-key: ${MINIO_ACCESS_KEY}
      secret-key: ${MINIO_SECRET_KEY}
      bucket: archforge                      # Default bucket name
      region: us-east-1                     # AWS region (or leave default for RustFS)
```

::: tip
在开发模式下，RustFS 通过 Testcontainers 自动启动。S3 端点和凭据会自动注入——无需手动配置。
:::

## 日志

日志通过 `log4j2-spring.xml` 配置，使用 `<SpringProfile>` 实现不同 Profile 的差异化行为：

- **dev**：控制台输出，彩色格式
- **非 dev**：仅文件输出，支持日志轮转

## OpenTelemetry

```yaml
management:
  tracing:
    sampling:
      probability: 1.0          # dev: 100%, prod: 0.1 (10%)
  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
    metrics:
      endpoint: http://localhost:4318/v1/metrics
```

在生产环境中通过 `OTEL_EXPORTER_OTLP_ENDPOINT` 环境变量覆盖 OTLP 端点。

## Actuator 端点

`dev`（以及默认 profile）把 actuator 放在业务端口上：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
```

| 端点 | URL（dev） |
|----------|-----|
| 存活 / 就绪探针 | `http://localhost:8080/livez`、`http://localhost:8080/readyz` |
| 健康检查 | `http://localhost:8080/actuator/health` |
| 指标 | `http://localhost:8080/actuator/metrics` |
| Prometheus | `http://localhost:8080/actuator/prometheus` |

`staging` 与 `prod` 把 actuator 挪到**独立的管理端口**：它不发布到宿主机，也不经过前端 nginx 代理，外部访问不到 `/actuator/prometheus`；该端口只暴露 `health,info,prometheus`：

```yaml
management:
  server:
    port: ${MANAGEMENT_SERVER_PORT:8089}   # server-web 为 8091
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
```

编排器探针仍走业务端口上的 `/livez` 与 `/readyz`（`management.endpoint.health.probes.add-additional-paths`）。存活探针只看进程本身，就绪探针额外检查数据库与 Redis。server-web 同理，对应 `8081` / `8091`。

## 错误与 CORS

- `500` 响应只带通用消息；异常类名与根因（SQL、表名等）只进日志。`arch-forge.error.expose-details: true` 会把它们放回响应——dev 与 test profile 打开，staging 与 prod 不要打开。
- 业务错误仍返回 HTTP 200，错误码在 body 的 `code` 里，并计入 `archforge_business_errors_total{code}`。
- 除 dev/test 外的 profile，`arch-forge.cors.allowed-origins` 必须写明具体来源；为空或为 `*` 时应用拒绝启动。

## 请求日志

`arch-forge.request-log` 每个请求记一行（接口、方法、状态、耗时，开启时附带请求/响应体）：

- `include-request-payload` 与 `include-response-payload` **默认均为 `false`**（失败安全）。仅 `dev` 显式开启；`staging` 与 `prod` 保持 `false`，防止携带会话 token 与 PII 的载荷落盘。
- 请求/响应体内存镜像受 `max-capture-bytes`（默认 `64 KB`）硬上限约束；超限载荷只记录长度，不耗尽堆内存也不影响下游读取原始流。
- `mask-fields` 里的是**键名片段**：键名（忽略大小写、`_` 和 `-`，支持 JSON `\uXXXX` 转义、数组/对象值以及 `user[password]` 等嵌套表单键）**包含**任一片段即脱敏。默认覆盖 `password`、`token`、`secret`、`authorization`、`apikey`、`cookie`、`session`、`jwt`、`bearer`、`otp`、`totp`、`cvv`、`salt` 等。
- 全部日志字段（query 参数、`User-Agent`、`api`、`ip`）统一剥离 CR/LF/TAB 与控制字符，防止 TSV 列篡改与多行日志注入。
- 每行日志都带 `[traceId,requestId]`，把 traceId 粘到 Jaeger / Grafana 就能打开这次请求的链路。
- 脱敏是一次线性扫描，写日志出错也不会改变响应。每个请求只记录一次——异常逃出过滤链时由随后的 `/error` 转发记录最终状态码并复用原 `requestId`。
- 客户端 IP 每个请求只解析一次，只信任 `arch-forge.security.trusted-proxies`（支持单 IP 与 IPv4/IPv6 CIDR）转发来的头：在这些代理之后，取 `X-Forwarded-For` 中最右侧且非可信代理的合法 IP；否则取对端地址。

## CMS 与 Starters 配置

- **C 端投稿审核（`arch-forge.cms.web-auto-publish`）**：默认 **`false`**。经 `POST /web/articles` 提交的文章默认进入 `DRAFT` 草稿（限流 5 次/分钟/用户；作者本人可通过 `GET /web/articles/{slug}` 预览自己的草稿），经后台审核发布后对外可见。设为 `true` 可开启投稿自动发布。
- **管理端文章状态流转**：`POST /admin/cms/article/create` 固定创建 `DRAFT`，`PUT /admin/cms/article/update` 不修改状态；全部状态变更收口至 `/publish`（支持 `DRAFT`/`OFFLINE` → `PUBLISHED`）与 `/offline`（`PUBLISHED` → `OFFLINE`）并由独立权限守卫。
- **Redisson 与 Redis 序列化**：`archforge-redisson-starter` 显式将 Redisson 默认 Codec 钉死为 `StringCodec.INSTANCE`（禁用默认 `Kryo5Codec`/`JavaSerializer`），同步读取 `spring.data.redis.ssl.enabled` 与 ACL `username`，并为 `server-admin` 与 `server-web` 统一装配白名单 JSON `RedisTemplate`。
- **多级缓存（`arch-forge.cache.composite`）**：支持独立开关 L1/L2、按应用隔离的 `key-prefix`（默认取 `spring.application.name`）、防雪崩 `redis-ttl-jitter-ratio`（默认 `0.1`）以及事务 `afterCommit` L1/广播一致性同步。

## 相关页面

- [本地开发环境](/zh/guide/local-setup.md) — 开发环境详细配置
- [数据库迁移](/zh/guide/database-migration.md) — Flyway 配置说明
- [生产部署指南](/zh/deploy/production.md) — 生产环境配置清单
```

---
