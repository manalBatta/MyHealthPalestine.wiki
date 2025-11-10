## Admin-Only User Creation (/users) Endpoint

**POST /api/users**

## Description:
Allows an admin or hospital account to manually create users such as doctors, NGO representatives, or other staff accounts.
This is useful for controlled onboarding or verified role creation.

## Access:
1. Admin or hospital role required
2. JWT token in header: Authorization: Bearer <token>