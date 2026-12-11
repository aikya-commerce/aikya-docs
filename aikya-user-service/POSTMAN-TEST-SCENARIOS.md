# AIKYA Authentication — Postman Test Plan

**Status:** Test plan only. Run these tests after the endpoints are implemented and services are running.

## Environment variables

Create a Postman environment:

| Variable | Example |
|---|---|
| baseUrl | `http://localhost:8081` |
| gatewayUrl | `http://localhost:8080` |
| email | A unique test email |
| password | A strong local test password |
| accessToken | Set from login response |
| refreshToken | Set from login response |

Do not commit real credentials or exported environments containing secrets.

## Test cases

| # | Scenario | Request | Expected |
|---|---|---|---|
| 1 | Register customer | POST `/api/v1/auth/register` | 201; default CUSTOMER role |
| 2 | Duplicate email | Repeat registration | 409 |
| 3 | Login valid credentials | POST `/api/v1/auth/login` | 200; access and refresh tokens |
| 4 | Wrong password | POST login with wrong password | 401 |
| 5 | Protected endpoint with token | GET `/api/v1/users/me` with Bearer token | 200 |
| 6 | Protected endpoint without token | GET `/api/v1/users/me` | 401 |
| 7 | Expired/invalid JWT | GET protected endpoint | 401 |
| 8 | Customer calls ADMIN endpoint | GET `/api/v1/admin/**` | 403 |
| 9 | Admin calls ADMIN endpoint | GET `/api/v1/admin/**` | 200 |
| 10 | Refresh token | POST `/api/v1/auth/refresh` | 200; new token pair |
| 11 | Reuse old refresh token | Repeat refresh with prior token | 401 |
| 12 | Logout | POST `/api/v1/auth/logout` | Session revoked |
| 13 | Refresh after logout | POST refresh with revoked token | 401 |
| 14 | Gateway protected route | Call protected route through port 8080 | JWT validation enforced |

## Verification checklist

- Confirm PostgreSQL contains a BCrypt hash, not the submitted password.
- Confirm Redis contains a session key with TTL and token hash, not raw refresh token.
- Confirm TTL decreases and expires.
- Confirm successful refresh rotates the token hash.
- Confirm the old refresh token is rejected.
- Confirm logout revokes the session.
- Confirm a CUSTOMER cannot access ADMIN-only operations.
- Confirm API Gateway and downstream service authorization boundaries both work.

Record actual request/response status, timestamp, and observed Redis/PostgreSQL state as tests are executed. Do not mark a scenario passed until it has been run.
