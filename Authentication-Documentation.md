# Authentication Documentation (code-accurate)

## Overview
JWT with blacklist is used across all protected routes. Tokens last 24h, are verified against the blacklist, and role checks enforce resource access.

## Base URL
All auth endpoints live under `{{base_url}}/auth` (default base `/healthpal`). Include `Authorization: Bearer <token>` on protected calls.

## Endpoints

### Register
- **POST** `/auth/register`
- Required: `username`, `email`, `contact_phone`, `password` (min 6), `language_pref`
- Optional: `role` (defaults `patient`; allowed `patient|doctor|donor|ngo|hospital`), `specialty`, `official_document_url`, `registration_number`, `website_url`
- Admin role cannot be registered via this endpoint (guarded in code).
- Returns 201 with `token` + user profile (no password hash).

### Login
- **POST** `/auth/login`
- Body: `identifier` (email or username), `password`
- Returns 200 with `token` + user profile (password omitted). Invalid credentials → 401 with generic message.

### Me (profile + counts)
- **GET** `/auth/me`
- Auth required. Returns user profile plus counts for connections, consultations, messages, support groups, workshops, missions, treatment_requests, donations, recovery_updates.

### Logout (blacklist)
- **POST** `/auth/logout`
- Auth required. Decodes token exp, stores token in `token_blacklist` with `expires_at`. Returns 200 on success. Missing/invalid token → 400/401/403.

## Middleware & Cleanup
- `authenticateToken`: checks `Authorization` header, looks up token in `token_blacklist`, verifies signature with `JWT_SECRET`, attaches `req.user` or returns 401/403.
- `requireRole(...roles)`: 403 if `req.user.role` not allowed.
- Cleanup jobs: expired blacklist rows removed at startup and hourly; ensures short-lived table.

## Token Details
- Payload: `id`, `email`, `role`, `iat`, `exp` (24h).
- Signed with `JWT_SECRET` (required in production; default fallback only for dev).
- Present tokens in `Authorization: Bearer <token>` header.

## Security & Validation
- Bcrypt hashing (10 rounds). Passwords never returned.
- Email regex validation; duplicate email/username guarded with 409.
- Role/ownership checks happen in downstream routes (e.g., patients can only act on their own consultations/requests).
- Error responses are JSON with `error` message; validation failures return 400, auth failures 401/403, missing resources 404.

## Token Blacklist Table
```sql
CREATE TABLE `token_blacklist` (
  `id` int PRIMARY KEY AUTO_INCREMENT,
  `token` varchar(500) UNIQUE NOT NULL,
  `expires_at` timestamp NOT NULL,
  `blacklisted_at` timestamp DEFAULT CURRENT_TIMESTAMP,
  INDEX `idx_expires_at` (`expires_at`)
);
```
Used by logout and checked on every authenticated request.

## Environment Variables (auth-related)
- `JWT_SECRET` (mandatory in prod)
- `BASE_URL` (defaults to `http://localhost:3000/healthpal`)

## Example Flow (with seed user)
1) Login: `POST /auth/login` `{ "identifier": "alice@example.com", "password": "123456" }` → token.  
2) Call a protected route: `GET /consultations` with header `Authorization: Bearer <token>`.  
3) Logout: `POST /auth/logout` → token blacklisted; future calls return 403.  
4) Blacklist cleanup runs hourly, removing rows where `expires_at < NOW()`.

## Roles Reference
`patient`, `doctor`, `donor`, `ngo`, `hospital`, `admin` (admin created out-of-band via SQL helper). Guard rails: admin-only deletes, doctor-only slot creation, donor-only Stripe flows, hospital/ngo as inventory sources.  

## Notes & Hardening
- Store tokens securely (httpOnly cookies or secure storage on clients).  
- Never log tokens.  
- Rotate `JWT_SECRET` in production and invalidate old tokens by blacklisting if needed.  
- Consider rate limiting for register/login in production deployments.  
