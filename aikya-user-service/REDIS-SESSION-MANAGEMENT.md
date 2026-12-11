# AIKYA Redis Session Management

## Purpose

Redis stores short-lived authentication session state and refresh-token lifecycle data. PostgreSQL remains the durable source of truth for user credentials and roles.

## Key design

Key pattern:

`auth:refresh:<session-id>`

Example session metadata (illustrative; never store raw refresh token):

```json
{
  "userId": "user-uuid",
  "tokenHash": "sha256-or-hmac-digest",
  "status": "ACTIVE",
  "createdAt": "2026-12-11T09:00:00Z",
  "expiresAt": "2026-12-18T09:00:00Z"
}
```

Set Redis TTL to the configured refresh-session lifetime. Example: 604800 seconds = 7 days. Example access-token lifetime: 900 seconds = 15 minutes. Both are configuration examples, not fixed standards.

## Login

1. Verify user credentials against PostgreSQL.
2. Generate a high-entropy opaque refresh token.
3. Hash the token using a one-way cryptographic hash/HMAC design.
4. Store the hash and session metadata in Redis with an expiry.
5. Return the raw refresh token to the client exactly once over TLS.

## Refresh rotation

1. Client submits refresh token.
2. Service hashes the presented token and compares it with the active session hash.
3. If it does not match, reject with 401.
4. Generate a new refresh token and hash.
5. Atomically replace the old hash with the new hash and reset the TTL according to the policy.
6. Return the new access and refresh tokens.
7. Reject any subsequent use of the previous refresh token.

The validation-and-replacement operation must be atomic to prevent concurrent refresh requests from both succeeding. On refresh-token reuse, revoke the session and require a new login.

## Logout

Revoke/delete the session key. If access-token revocation must be immediate, implement a separate access-token denylist or session-version design. Otherwise, an issued access JWT remains valid until its expiration.

## Operational rules

- Never cache passwords or raw access/refresh tokens.
- Restrict Redis network access and credentials.
- Use TLS and authentication for managed/remote Redis.
- Set explicit TTLs; avoid immortal session keys.
- Use a dedicated namespace and least-privilege ACLs.
- Monitor memory, evictions, rejected connections and command latency.
- Define safe behavior during Redis outage: refresh and logout cannot claim success if revocation was not persisted.
