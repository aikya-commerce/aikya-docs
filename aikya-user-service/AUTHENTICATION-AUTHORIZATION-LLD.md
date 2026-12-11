# AIKYA Authentication and Authorization — LLD

**Status:** Target implementation design. The initial repository scaffold is not yet a complete authentication implementation.

## 1. Suggested package structure

```text
com.aikya.userservice
├── config
│   ├── SecurityConfig
│   ├── JwtConfig
│   └── RedisConfig
├── auth
│   ├── AuthController
│   ├── AuthService
│   ├── TokenService
│   ├── RefreshTokenService
│   └── dto
├── user
│   ├── User
│   ├── Role
│   ├── UserRepository
│   └── UserService
├── session
│   ├── SessionRecord
│   └── SessionRepository
├── security
│   ├── JwtAuthenticationConverter
│   └── CurrentUser
└── common
    └── ApiExceptionHandler
```

## 2. MySQL model

### users

| Column | Type | Notes |
|---|---|---|
| id | CHAR(36) | UUID stored as a string; primary key |
| email | VARCHAR(320) | Unique, normalized |
| password_hash | VARCHAR(100) | BCrypt hash only |
| status | VARCHAR(20) | ACTIVE, LOCKED, DISABLED |
| created_at | DATETIME(6) | Creation time (UTC) |
| updated_at | DATETIME(6) | Last update (UTC) |

### roles and user_roles

Use a normalized role mapping. A user may have one or more roles. The role assignment path must be trusted; public registration creates only the default `CUSTOMER` role.

Database schema changes should be versioned with Flyway or Liquibase. The current configuration uses Hibernate `ddl-auto: validate`, so the schema must exist before startup.

## 3. Password handling

- Use Spring Security BCryptPasswordEncoder.
- Hash before persistence; never store plaintext or reversible password encryption.
- Verify using `matches(rawPassword, storedHash)`.
- Apply request validation and login rate limiting.
- Use generic authentication failure messages.

## 4. Access JWT

Suggested claims:

| Claim | Meaning |
|---|---|
| sub | Stable user UUID |
| iss | AIKYA identity issuer |
| aud | Intended API audience |
| iat | Issued-at timestamp |
| exp | Expiration timestamp |
| jti | Unique token identifier |
| roles | Granted role names |

Illustrative access-token lifetime: 900 seconds = 15 minutes. This is a project configuration choice, not a universal standard. Keep signing key material outside Git. Configure the Gateway with trusted public verification material when using asymmetric signing.

## 5. Refresh token and Redis

Generate a cryptographically secure opaque refresh token. Return the raw token once to the client; persist only its SHA-256/HMAC hash in Redis. Store a session identifier, user identifier, token hash, status and relevant timestamps. Use a TTL matching the refresh-session lifetime.

Illustrative refresh-session lifetime: 604800 seconds = 7 days. This is a configurable project choice.

Suggested key:

`auth:refresh:<session-id>`

Suggested value fields:

- `userId`
- `tokenHash`
- `status`
- `createdAt`
- `expiresAt`

Do not store the raw refresh token in Redis or logs. Rotation must be atomic (for example, a Lua script or transaction pattern): validate current token hash, replace it with the new hash and preserve the appropriate TTL. A replayed old refresh token must be rejected; consider revoking the whole session on detected reuse.

## 6. Endpoint contract (target)

| Method | Path | Auth | Expected result |
|---|---|---|---|
| POST | `/api/v1/auth/register` | Public | 201 on registration |
| POST | `/api/v1/auth/login` | Public | 200 with access/refresh tokens |
| POST | `/api/v1/auth/refresh` | Refresh token | 200 with rotated tokens |
| POST | `/api/v1/auth/logout` | Authenticated session or refresh token | 204/200 on revoke |
| GET | `/api/v1/users/me` | Authenticated | 200 with current user's profile |
| GET | `/api/v1/admin/**` | ADMIN | 200 only for ADMIN |

These are proposed contracts and should be finalized before controller implementation.

## 7. HTTP error semantics

- 400: malformed request or validation failure.
- 401: missing/invalid/expired access token, invalid credentials or invalid refresh token.
- 403: authenticated user lacks required role/permission.
- 409: duplicate email registration.
- 429: rate limit exceeded.

Do not expose stack traces, password hashes, internal token validation details or whether an email exists in a login error.

## 8. Gateway integration

The Gateway should permit only the explicitly public authentication endpoints without a bearer token. Protected routes require valid JWT claims. Do not treat a client-supplied identity header as trusted. Each downstream service remains responsible for domain-level authorization.
