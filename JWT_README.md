# JWT Authentication Documentation

## Overview

The API now uses JWT (JSON Web Token) authentication instead of the previous insecure basic authentication. This provides better security and is industry standard.

## Getting Started

### 1. Development Setup

The JWT signing key is stored in user secrets for development. Run this command in the MyApp.API directory:

```bash
dotnet user-secrets set "Jwt:Key" "YourSecureJwtSigningKey-2024-with-sufficient-length"
```

### 2. Authentication Flow

#### Login
```bash
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "securepassword123"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "username": "admin",
  "expiresAt": "2025-09-20T10:26:46.3389018Z"
}
```

#### Using the Token

Include the JWT token in the Authorization header for protected endpoints:

```bash
GET /api/auth/me
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 3. Swagger UI

When running in development mode, you can access Swagger UI at `http://localhost:5000/swagger` to test the API endpoints interactively. The Swagger UI is configured to support JWT Bearer token authentication.

### 4. Configuration

JWT settings can be configured in `appsettings.json`:

```json
{
  "Jwt": {
    "Issuer": "MyApp.API",
    "Audience": "MyApp.Client", 
    "ExpireMinutes": 60
  }
}
```

**Note:** The JWT signing key should never be stored in appsettings files in production. Use Azure Key Vault, environment variables, or other secure storage methods.

## Security Improvements

- ✅ Removed eval() XSS vulnerability from frontend
- ✅ Upgraded from EOL .NET Core 3.1 to .NET 8 LTS
- ✅ Replaced weak basic auth with industry-standard JWT
- ✅ Moved secrets to user secrets (development)
- ✅ Updated all packages to latest secure versions

## Migration Notes

The following endpoints remain unchanged:
- `GET /my-values` - Still anonymous (consider securing)
- `POST /cookies` - Now requires JWT authentication
- `DELETE /cookies` - Now requires JWT authentication

The old BasicAuthenticationHandler has been completely removed.
