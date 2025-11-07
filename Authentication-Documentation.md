# Authentication Documentation

## Overview

The HealthPal application uses JWT (JSON Web Tokens) for authentication. The authentication system includes user registration, login, profile retrieval, and secure logout with token blacklisting.

## Base URL

All authentication endpoints are prefixed with the base URL:
```
{{base_url}}/auth
```

## Authentication Flow

1. **Register** → User creates an account and receives a JWT token
2. **Login** → User authenticates and receives a JWT token
3. **Access Protected Routes** → Include JWT token in Authorization header
4. **Logout** → Token is blacklisted and can no longer be used

## Endpoints

### 1. Register User

**Endpoint:** `POST {{base_url}}/auth/register`

**Description:** Creates a new user account and returns a JWT token.

**Request Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "contact_phone": "+1234567890",
  "password": "password123",
  "role": "patient",
  "language_pref": "en",
  "specialty": null,
  "official_document_url": null,
  "registration_number": null,
  "website_url": null
}
```

**Required Fields:**
- `username` - Unique username
- `email` - Valid email address (must be unique)
- `contact_phone` - Contact phone number
- `password` - Password (minimum 6 characters)
- `language_pref` - Language preference

**Optional Fields:**
- `role` - User role (defaults to "patient" if not provided)
  - Allowed values: `patient`, `doctor`, `donor`, `ngo`, `admin`, `hospital`
- `specialty` - Doctor specialty (for doctors only)
- `official_document_url` - Official document URL (for doctors only)
- `registration_number` - Registration number (for doctors only)
- `website_url` - Website URL (for NGOs/hospitals only)

**Response (201 Created):**
```json
{
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "contact_phone": "+1234567890",
    "role": "patient",
    "language_pref": "en",
    "verification_status": "none",
    "created_at": "2024-01-01T00:00:00.000Z"
  }
}
```



### 2. Login

**Endpoint:** `POST {{base_url}}/auth/login`

**Description:** Authenticates a user and returns a JWT token.

**Request Body:**
```json
{
  "identifier": "john@example.com",
  "password": "password123"
}
```

**Fields:**
- `identifier` - Email address OR username
- `password` - User password

**Response (200 OK):**
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "contact_phone": "+1234567890",
    "role": "patient",
    "language_pref": "en",
    "verification_status": "none",
    "created_at": "2024-01-01T00:00:00.000Z"
  }
}
```



### 3. Get Current User Profile

**Endpoint:** `GET {{base_url}}/auth/me`

**Description:** Returns the authenticated user's profile with summary counts of related data.

**Authentication:** Required (JWT token)

**Headers:**
```
Authorization: Bearer <JWT_TOKEN>
```

**Response (200 OK):**
```json
{
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "contact_phone": "+1234567890",
    "role": "patient",
    "specialty": null,
    "language_pref": "en",
    "official_document_url": null,
    "registration_number": null,
    "website_url": null,
    "verification_status": "none",
    "verification_requested_at": null,
    "verified_at": null,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": null
  },
  "counts": {
    "connections": 5,
    "consultations": 12,
    "messages": 45,
    "support_groups": 2,
    "workshops": 3,
    "missions": 1,
    "treatment_requests": 4,
    "donations": 0,
    "recovery_updates": 8
  }
}
```

**Counts Explanation:**
- `connections` - Total connections (as patient or doctor)
- `consultations` - Total consultations (as patient or doctor)
- `messages` - Total messages (sent or received)
- `support_groups` - Active support group memberships
- `workshops` - Workshop registrations
- `missions` - Mission registrations
- `treatment_requests` - Treatment requests (as patient or doctor)
- `donations` - Donations made (for donors)
- `recovery_updates` - Recovery updates (for patients)


---

### 4. Logout

**Endpoint:** `POST {{base_url}}/auth/logout`

**Description:** Logs out the user and blacklists the JWT token, preventing its future use.

**Authentication:** Required (JWT token)

**Headers:**
```
Authorization: Bearer <JWT_TOKEN>
```

**Response (200 OK):**
```json
{
  "message": "Logout successful"
}
```

**Error Responses:**
- `400` - Invalid token format
- `401` - Token not found or access token required
- `403` - Invalid or expired token
- `500` - Internal server error

---

## JWT Token

### Token Structure

JWT tokens contain the following payload:
```json
{
  "id": 1,
  "email": "john@example.com",
  "role": "patient",
  "iat": 1234567890,
  "exp": 1234654290
}
```

### Token Expiration

- **Expiration Time:** 1 day (24 hours)
- Tokens automatically expire after 1 day
- Expired tokens cannot be used for authentication

### Using Tokens

Include the JWT token in the Authorization header for protected routes:

```
Authorization: Bearer <JWT_TOKEN>
```

Example:
```javascript
fetch('{{base_url}}/auth/me', {
  method: 'GET',
  headers: {
    'Authorization': 'Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...',
    'Content-Type': 'application/json'
  }
})
```

---

## Token Blacklisting

### Overview

When a user logs out, their JWT token is added to a blacklist in the database. Blacklisted tokens cannot be used for authentication, even if they haven't expired yet.

### How It Works

1. **On Logout:** The token is stored in the `token_blacklist` table with its expiration timestamp
2. **On Authentication:** The middleware checks if the token exists in the blacklist before verifying it
3. **Automatic Cleanup:** Expired tokens are automatically removed from the blacklist:
   - On server startup
   - Every hour (scheduled cleanup)

### Database Table

The `token_blacklist` table structure:
```sql
CREATE TABLE `token_blacklist` (
  `id` int PRIMARY KEY AUTO_INCREMENT,
  `token` varchar(500) UNIQUE NOT NULL,
  `expires_at` timestamp NOT NULL,
  `blacklisted_at` timestamp DEFAULT CURRENT_TIMESTAMP,
  INDEX `idx_expires_at` (`expires_at`)
);
```

---

## Security Features

### Password Security
- Passwords are hashed using bcrypt with 10 salt rounds
- Minimum password length: 6 characters
- Passwords are never returned in API responses

### Email Validation
- Email format is validated using regex
- Duplicate emails are prevented

### Username Validation
- Duplicate usernames are prevented

### Error Messages
- Generic "Invalid credentials" message on login failure (prevents user enumeration)
- Detailed validation errors for registration

### Token Security
- Tokens are signed with a secret key (stored in `JWT_SECRET` environment variable)
- Tokens expire after 1 day
- Blacklisted tokens are immediately invalidated

---

## User Roles

The following roles are supported:

- **patient** - Default role for regular users
- **doctor** - Medical professionals
- **donor** - Users who can make donations
- **ngo** - Non-governmental organizations
- **admin** - System administrators
- **hospital** - Hospital organizations

---

## Error Codes

| Status Code | Description |
|------------|-------------|
| 200 | Success |
| 201 | Created (registration) |
| 400 | Bad Request (validation errors) |
| 401 | Unauthorized (missing or invalid token) |
| 403 | Forbidden (token revoked or expired) |
| 404 | Not Found |
| 409 | Conflict (duplicate email/username) |
| 500 | Internal Server Error |

---

## Environment Variables

The following environment variables can be configured:

- `JWT_SECRET` - Secret key for signing JWT tokens (default: "your-secret-key")
- `BASE_URL` - Base URL for the API (default: "http://localhost:3000/healthpal")

**Important:** In production, always set a strong `JWT_SECRET` environment variable!

---

## Example Usage

### Complete Authentication Flow

```javascript
// 1. Register a new user
const registerResponse = await fetch('{{base_url}}/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'john_doe',
    email: 'john@example.com',
    contact_phone: '+1234567890',
    password: 'password123',
    role: 'patient',
    language_pref: 'en'
  })
});

const { token, user } = await registerResponse.json();

// 2. Use token for authenticated requests
const profileResponse = await fetch('{{base_url}}/auth/me', {
  method: 'GET',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  }
});

const profile = await profileResponse.json();

// 3. Logout
await fetch('{{base_url}}/auth/logout', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  }
});

// Token is now blacklisted and cannot be used
```

---

## Notes

- Always store JWT tokens securely (e.g., httpOnly cookies or secure storage)
- Never expose JWT tokens in URLs or logs
- Implement token refresh mechanism for better user experience (future enhancement)
- Consider implementing rate limiting for login/register endpoints
- Regularly rotate the `JWT_SECRET` in production environments



