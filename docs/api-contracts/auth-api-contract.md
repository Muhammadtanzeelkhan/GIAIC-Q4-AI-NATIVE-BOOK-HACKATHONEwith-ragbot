# API Contract: Authentication Endpoints

## Overview

The authentication service provides secure user registration, login, and profile management functionality using JWT-based token authentication.

## Base Path
`/api/v1/auth`

## Endpoints

### 1. User Registration
**Endpoint:** `POST /api/v1/auth/register`

**Description:** Registers a new user with email, password, and optional profile information.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "secure_password_123",
  "name": "John Doe",
  "profile": {
    "software_background": "intermediate",
    "hardware_access": ["rtx_pc", "cloud_only"],
    "learning_objectives": "Learn physical AI concepts",
    "programming_languages": ["Python", "C++"]
  }
}
```

**Response (201 Created):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response Codes:**
- `201`: User successfully registered
- `400`: Invalid input or email already registered
- `500`: Internal server error

### 2. User Login
**Endpoint:** `POST /api/v1/auth/login`

**Description:** Authenticates user credentials and returns JWT tokens.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "secure_password_123"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response Codes:**
- `200`: Login successful
- `401`: Invalid credentials
- `500`: Internal server error

### 3. Get User Profile
**Endpoint:** `GET /api/v1/auth/profile`

**Description:** Retrieves the authenticated user's profile information.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "email": "user@example.com",
  "name": "John Doe",
  "created_at": "2023-01-01T00:00:00Z",
  "updated_at": "2023-01-02T00:00:00Z",
  "email_verified": true,
  "avatar_url": "https://example.com/avatar.jpg",
  "phone": "+1234567890"
}
```

**Response Codes:**
- `200`: Profile retrieved successfully
- `401`: Unauthorized (invalid or expired token)
- `404`: User not found
- `500`: Internal server error

### 4. Update User Profile
**Endpoint:** `PUT /api/v1/auth/profile`

**Description:** Updates the authenticated user's profile information.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Request:**
```json
{
  "name": "John Smith",
  "email": "john.smith@example.com"
}
```

**Response:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "email": "john.smith@example.com",
  "name": "John Smith",
  "created_at": "2023-01-01T00:00:00Z",
  "updated_at": "2023-01-02T00:00:00Z",
  "email_verified": true,
  "avatar_url": "https://example.com/avatar.jpg",
  "phone": "+1234567890"
}
```

**Response Codes:**
- `200`: Profile updated successfully
- `401`: Unauthorized (invalid or expired token)
- `400`: Invalid input data
- `500`: Internal server error

## Authentication

Most endpoints require a valid JWT token in the `Authorization` header:
```
Authorization: Bearer <access_token>
```

Access tokens expire after 30 minutes. The refresh token can be used to obtain a new access token without requiring the user to log in again.

## Error Responses

Common error response format:
```json
{
  "detail": "Error message describing the issue"
}
```