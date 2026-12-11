# AIKYA Authentication and Authorization — HLD

**Status:** Proposed design; implementation is being built incrementally.  
**Service:** `aikya-user-service`  
**Runtime baseline:** Java 21, Spring Boot 4.2.0

## 1. Goals

Provide centralized identity operations for AIKYA:

- Customer registration and login.
- Password hashing and verification.
- Short-lived JWT access tokens.
- Redis-backed refresh-token sessions and logout.
- Role-based authorization (initial roles: `CUSTOMER`, `ADMIN`).
- Gateway-level token validation, with authorization also enforced by downstream services.

## 2. Components and ownership

| Component | Responsibility | Data ownership |
|---|---|---|
| User Service | Registration, credential verification, token issuance/rotation, logout, role administration | User identity and role records |
| PostgreSQL | Durable user, credential hash and role storage | Authoritative identity data |
| Redis | Active refresh-token session state, token hashes and TTL | Ephemeral session lifecycle |
| API Gateway | Validate access JWT and route requests | No user credential ownership |
| Business services | Enforce permissions for their own business operations | Their own domain data |

Redis is not the user database. A shared Redis deployment may be used, but keys must be namespaced and access controlled.

## 3. Login sequence

1. Client sends email and password to `POST /api/v1/auth/login`.
2. Gateway routes this public endpoint to User Service without requiring an access token.
3. User Service loads the user and stored BCrypt hash from PostgreSQL.
4. User Service verifies the password and checks account status.
5. User Service creates a short-lived signed JWT access token and a cryptographically random opaque refresh token.
6. User Service stores only a hash of the refresh token with session metadata in Redis and sets a TTL.
7. User Service returns the access token, refresh token and expiry metadata to the client.

## 4. Authenticated request sequence

1. Client sends `Authorization: Bearer <access-token>`.
2. Gateway validates JWT signature, issuer, audience and expiration using configured trusted key material.
3. Gateway routes the request to the target service.
4. The target service enforces authorization for the requested operation. Do not trust arbitrary user-id headers from clients.
5. A service may validate the JWT itself or accept a secured, authenticated gateway identity boundary (for example mTLS plus a verifiable identity propagation design).

Normal JWT validation should not require a Redis lookup on every request. If immediate access-token revocation is required, introduce an explicit session-version or denylist check and document its latency/availability trade-offs.

## 5. Refresh and logout

- Refresh validates the presented refresh token against the stored hash and active session.
- Successful refresh rotates the refresh token: invalidate the old hash and store the new hash atomically.
- Logout revokes the refresh-token session in Redis.
- An already-issued access JWT remains usable until expiry unless an explicit access-token revocation mechanism is enabled.

## 6. Authorization

Initial role model:

- `CUSTOMER`: ordinary customer operations.
- `ADMIN`: administrative operations.

Use least privilege. Registration must never allow a client to self-assign `ADMIN`. The role must be assigned by a trusted administrative process. Return 401 when authentication is missing/invalid and 403 when the authenticated principal lacks permission.

## 7. Failure and security considerations

- PostgreSQL is the durable source of truth for users and roles.
- Redis unavailability must fail refresh/logout safely; never silently accept an unverified refresh token.
- Use TLS in deployed environments.
- Keep signing keys and database/Redis credentials out of source control.
- Prefer asymmetric JWT signing when Gateway and services only need to verify tokens.
- Apply rate limits to login and registration; avoid account-enumeration messages.
- Never log passwords, access tokens or refresh tokens.
- Use secure token rotation, high-entropy refresh tokens and constant-time hash comparison where applicable.

## 8. Implementation status

The repository currently contains the initial Spring Boot project scaffold and environment-based configuration. Endpoint controllers, database migrations, token issuance, Redis session logic, security filters and Postman verification remain to be implemented and tested.
