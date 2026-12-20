# Authentication (Sa-Token)

ArchForge authenticates with **Sa-Token 1.46.0**, not JWT and not Spring Security.

Two independent login types share Redis-backed sessions:

| App | Util | Sa-Token type | Port |
|-----|------|---------------|------|
| Admin | `StpAdminUtil` | `"admin"` | `:8080` |
| C-end web | `StpWebUtil` | `"web"` | `:8081` |

## Login Flow (admin)

```
┌──────────┐                  ┌──────────────┐                ┌──────────┐
│ Frontend  │                  │ LoginController│               │ TokenService│
└────┬─────┘                  └──────┬───────┘                └────┬─────┘
     │  POST /admin/auth/login       │                              │
     │  {username, password, code}   │                              │
     ├──────────────────────────────►│                              │
     │                               │  Verify captcha              │
     │                               │  Decrypt RSA password        │
     │                               │  BCrypt verify               │
     │                               │  StpAdminUtil.login(userId)  │
     │                               │                              │
     │  {accessToken, refreshToken,  │                              │
     │   expires, roles, perms}      │                              │
     │◄──────────────────────────────┤                              │
     │                               │                              │
     │  Subsequent requests:         │                              │
     │  Authorization: Bearer <token>│                              │
     └──────────────────────────────►│                              │
```

Login is rate-limited: `@RateLimit(key = "login", time = 60, maxCount = 5, limitType = IP)` — **5 requests per minute per IP**.

## Token Management

Sa-Token issues a **UUID** access token (`token-style: uuid`). It is **not** a signed JWT.

### Access Token

- Created by `StpAdminUtil.login(userId)` / `StpWebUtil.login(userId)`
- Stored in Sa-Token session (Redis)
- Sent as `Authorization: Bearer <token>`
- Default TTL: 7 days (`sa-token.timeout: 604800`)

### Refresh Token & Logout

- Admin refresh: `POST /admin/auth/refresh-token`; admin logout: `POST /admin/auth/logout` (called by `ArchForgeAdmin` on sign-out to revoke both the Sa-Token session and the refresh token).
- Web refresh: `POST /web/refresh-token` uses an independent TTL (`arch-forge.token.refresh-timeout`, default 30 days) and atomic `GETDEL` single-use rotation.
- Changing or resetting a password revokes all active sessions and refresh tokens for that user across both admin and web realms (`UserSessionRevoker`).

### Configuration

```yaml
sa-token:
  token-name: Authorization
  token-prefix: Bearer
  timeout: 604800
  active-timeout: -1
  is-concurrent: true
  is-share: false
  is-read-cookie: false
  token-style: uuid
  is-log: false
  is-print: false
```

Production secrets have **no defaults**. Set Redis, datasource passwords, RSA keys, and related env vars yourself. Do not ship empty prod credentials.

## Authorization

Controllers use Sa-Token annotations with an explicit type:

```java
@SaCheckLogin(type = StpAdminUtil.TYPE)
@SaCheckPermission(value = "system:user:add", type = StpAdminUtil.TYPE)
@PostMapping
public void addUser(...) { }
```

Permission strings come from `sys_menu.permission`, for example `system:user:add`, `system:role:query`, `system:scheduler-job:list`.

Current admin user:

```java
SystemLoginUser loginUser = LoginContext.getAdminUser();
```

## Password Encryption

Two layers still apply:

1. **RSA** — transport encryption of the login password: **RSA-OAEP / SHA-256**. The admin login page fetches `rsaPublicKey` from `GET /admin/auth/getConfig` (derived from `arch-forge.rsa-private-key`) and encrypts with the browser's WebCrypto — no library. In `prod` and `staging` a password the server cannot decrypt is answered like a wrong password (`10101`) and counts towards the lockout; `dev` and `test` fall back to the password as sent. Without a secure context (plain HTTP on a non-localhost host) the browser has no WebCrypto and sends the password as typed — serve `prod` and `staging` over HTTPS.
2. **BCrypt** — stored hash in the database

## Public Endpoints (admin)

No login required. The list is `AdminSaTokenConfig.PUBLIC_PATHS`; a contract test fails if an `/admin/auth/**` entry has no endpoint behind it, so nothing is pre-opened for endpoints that do not exist yet:

- `POST /admin/auth/login`, `POST /admin/auth/refresh-token`
- `GET /admin/auth/captchaImage`, `GET /admin/auth/getConfig`
- `GET /livez`, `GET /readyz`, `GET /actuator/health/**`, `/actuator/info`, `/actuator/prometheus` — in `staging` / `prod` the actuator itself is on the management port (see [Configuration](../guide/configuration.md#actuator-endpoints))
- `GET /swagger-ui/**` and `GET /v3/api-docs/**` (disabled in prod)

Everything else needs a login, and every admin handler carries its own `@SaCheckPermission` (only login/session endpoints are exempt). Two contract tests keep it that way: one fails on a handler without a permission, the other on a permission that no menu or button grants — such a permission is usable only by the `*` super-admin.

## Captcha

```yaml
arch-forge:
  captcha:
    enabled: true
  captcha-type: math     # "math" or "text"
```

Images are generated with **Kaptcha** and stored temporarily in Redis.

## Login Response (admin)

Admin JSON is wrapped as `{code, message, data}`. The `data` payload looks like:

```json
{
  "accessToken": "xxxxxxxx-uuid-style-token",
  "refreshToken": "hex-without-dashes",
  "expires": "2025/01/14 00:00:00",
  "username": "admin",
  "roles": ["admin"],
  "permissions": ["*:*:*"]
}
```

C-end (`archforge-server-web`) errors use RFC 9457 `ProblemDetail` instead of that envelope.

## XSS Filter

`XssFilter` sanitizes **query parameters and headers**. It skips `multipart/*`, `application/octet-stream`, `application/pdf`, and `image/*`. JSON bodies still need controller-level validation.

## API Request Signing

For sensitive endpoints or third-party integrations, use `@ApiSign`. The interceptor verifies the HMAC signature **before** recording the nonce in Redis (so forged requests cannot exhaust nonces or pollute Redis) and binds the HTTP method and request target (`uri` + optional `?query`):

| Header | Description |
|--------|-------------|
| `X-App-Key` | Application identifier |
| `X-Timestamp` | Request timestamp in milliseconds |
| `X-Nonce` | One-time random string (replay protection, scoped per `appKey`) |
| `X-Sign` | HMAC-SHA256 signature in lowercase hex |

```
HMAC-SHA256(appSecret, METHOD + "\n" + target + "\n" + appKey + "\n" + timestamp + "\n" + nonce + "\n" + body)
```

```yaml
arch-forge:
  security:
    sign:
      enabled: true
      timeoutSeconds: 300
      nonceTtlSeconds: 600
      apps:
        test-app: test-secret
```

## Idempotent Token & Repeat-Submit Guard

`@Idempotent` prevents duplicate submissions (resolving caller identity across admin user, web user, or resolved client IP via `ScopedValueContext.getClientIp()`):

- **PARAM**: Redis SETNX lock keyed by method signature + caller identity + parameter hash
- **TOKEN**: authenticated client fetches `GET /admin/idempotent/token` (or `GET /web/idempotent/token`, rate-limited to 30/min/user) and sends `X-Idempotent-Token`
- **HEADER**: lock based on a specified request header

`@RepeatSubmit` uses a single atomic Redis `SET NX PX` keyed by URI + caller identity (token hash or resolved client IP) + SHA-256 of the request body/params.

## Related Pages

- [User Management](./user-management.md) — user account management
- [Role & Permission](./role-permission.md) — roles, permissions, and data scopes
- [Configuration](../guide/configuration.md) — Sa-Token, captcha, signing, and idempotent settings
- [Menu Management](./menu-management.md) — async route loading after login
- [C-end Web](../guide/c-end-web.md) — `StpWebUtil` on `:8081`
