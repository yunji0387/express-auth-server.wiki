Complete reference for all available endpoints in the Express Authentication Server.

## 🌐 Base URL

```
Local Development: http://localhost:5005
Production: https://your-domain.com
```

## 📝 Request/Response Format

- **Content-Type**: `application/json`
- **Authentication**: JWT token via HTTPOnly cookie
- **Rate Limiting**: 100 requests per 15 minutes per IP

## 🔐 Authentication Endpoints

### 1. User Registration

**POST** `/auth/register`

Register a new user account.

#### Request Body
```json
{
  "first_name": "John",
  "last_name": "Doe",
  "email": "john.doe@example.com",
  "password": "SecurePassword123!"
}
```

#### Validation Rules
- `first_name`: Required, non-empty string
- `last_name`: Required, non-empty string  
- `email`: Valid email format, normalized
- `password`: Minimum 8 characters

#### Success Response `200 OK`
```json
{
  "status": "success",
  "data": [{
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com"
  }],
  "message": "Thank you for registering with us. Your account has been successfully created."
}
```

#### Error Responses

**400 Bad Request** - User already exists
```json
{
  "error": {
    "status": "failed",
    "data": [],
    "message": "It seems you already have an account, please log in instead."
  }
}
```

**422 Unprocessable Entity** - Validation errors
```json
{
  "error": {
    "status": "failed",
    "data": [{
      "msg": "Enter a valid email address",
      "param": "email",
      "location": "body"
    }],
    "message": "Invalid input data"
  }
}
```

---

### 2. User Login

**POST** `/auth/login`

Authenticate user and receive JWT token.

#### Request Body
```json
{
  "email": "john.doe@example.com",
  "password": "SecurePassword123!"
}
```

#### Success Response `200 OK`
```json
{
  "status": "success",
  "data": [{
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com"
  }],
  "message": "You have successfully logged in."
}
```

**Cookie Set**: `SessionID` (HTTPOnly, Secure, SameSite=None)

#### Error Response `401 Unauthorized`
```json
{
  "error": {
    "status": "failed",
    "data": [],
    "message": "Invalid email or password. Please try again with the correct credentials."
  }
}
```

---

### 3. User Logout

**GET** `/auth/logout`

Logout user and blacklist current JWT token.

#### Headers
```
Cookie: SessionID=jwt-token-here
```

#### Success Response `200 OK`
```json
{
  "status": "success",
  "message": "You have successfully logged out."
}
```

---

### 4. Verify Session

**GET** `/auth/verify`

Verify if the current session is valid.

#### Headers
```
Cookie: SessionID=jwt-token-here
```

#### Success Response `200 OK`
```json
{
  "status": "success",
  "message": "You are authenticated."
}
```

#### Error Response `401 Unauthorized`
```json
{
  "error": {
    "status": "failed",
    "message": "Access denied. No valid token provided."
  }
}
```

---

### 5. Get User Profile

**GET** `/auth/user`

Get current authenticated user's profile.

#### Headers
```
Cookie: SessionID=jwt-token-here
```

#### Success Response `200 OK`
```json
{
  "status": "success",
  "data": [{
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com"
  }]
}
```

---

## 🔄 Password Reset Endpoints

### 6. Request Password Reset

**POST** `/auth/request-reset-password`

Request a password reset email.

#### Request Body
```json
{
  "email": "john.doe@example.com"
}
```

#### Success Response `200 OK`
```json
{
  "status": "success",
  "message": "Password reset email sent successfully."
}
```

---

### 7. Reset Password

**POST** `/auth/reset-password/:token`

Reset password using token from email.

#### URL Parameters
- `token`: Password reset token from email

#### Request Body
```json
{
  "password": "NewSecurePassword123!"
}
```

#### Success Response `200 OK`
```json
{
  "status": "success",
  "message": "Password has been reset successfully."
}
```

---

### 8. Verify Reset Token

**GET** `/auth/verify-reset-password-token/:token`

Verify if a password reset token is valid.

#### URL Parameters
- `token`: Password reset token

#### Success Response `200 OK`
```json
{
  "status": "success",
  "message": "Token is valid."
}
```

---

## 🌐 OAuth Endpoints

### 9. Google OAuth Login

**GET** `/auth/google`

Initiate Google OAuth flow.

#### Response
Redirects to Google OAuth consent screen.

---

### 10. Google OAuth Callback

**GET** `/auth/google/callback`

Handle Google OAuth callback.

#### Response
- **Success**: Redirects to frontend with JWT cookie set
- **Failure**: Redirects to login page

---

## 🚨 Error Response Format

All error responses follow this structure:

```json
{
  "error": {
    "status": "failed" | "error",
    "code": 400,
    "data": [],
    "message": "Human-readable error message",
    "details": "Technical error details (development only)"
  }
}
```

## 📊 HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful requests |
| 201 | Created | Successful registration |
| 400 | Bad Request | Invalid input data |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource not found |
| 422 | Unprocessable Entity | Validation errors |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server errors |

---

## 🧪 Testing the API

### Using cURL

```bash
# Register a new user
curl -X POST http://localhost:5005/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "first_name": "John",
    "last_name": "Doe", 
    "email": "john@example.com",
    "password": "password123"
  }'

# Login
curl -X POST http://localhost:5005/auth/login \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'

# Get user profile (using saved cookies)
curl -X GET http://localhost:5005/auth/user \
  -b cookies.txt
```

### Using Postman

1. Import the API collection (if available)
2. Set base URL to `http://localhost:5005`
3. Enable cookie handling in Postman settings
4. Test registration → login → protected routes

### Using Thunder Client (VS Code)

1. Install Thunder Client extension
2. Create new request
3. Set method and URL
4. Add JSON body for POST requests
5. Send request and inspect response

---

**Next Steps**: [Security Features](Security-Features) | [Testing Guide](Testing-Guide)
