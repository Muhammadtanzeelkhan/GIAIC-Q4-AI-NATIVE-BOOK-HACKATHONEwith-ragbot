# API Contract: Chatbot Endpoints

## Overview

The chatbot service provides a conversational interface for users to ask questions about book content with support for full-book, chapter-specific, and selected-text Q&A. Uses RAG (Retrieval-Augmented Generation) to ground responses in the book content.

## Base Path
`/api/v1/chat`

## Endpoints

### 1. Create Chat Session
**Endpoint:** `POST /api/v1/chat/session`

**Description:** Creates a new chat session for the authenticated user.

**Headers:**
```
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request:**
```json
{
  "title": "Kinematics Questions",
  "context": {
    "mode": "chapter",
    "chapter_id": "ch-kinematics",
    "selected_text": null
  }
}
```

**Response (201 Created):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "user_id": "456e7890-f12b-34d5-a678-901234567000",
  "title": "Kinematics Questions",
  "context": {
    "mode": "chapter",
    "chapter_id": "ch-kinematics",
    "selected_text": null
  },
  "created_at": "2023-01-01T00:00:00Z",
  "updated_at": "2023-01-01T00:00:00Z",
  "is_active": true
}
```

**Response Codes:**
- `201`: Chat session created successfully
- `401`: Unauthorized (invalid or expired token)
- `500`: Internal server error

### 2. Send Chat Message
**Endpoint:** `POST /api/v1/chat/{session_id}/messages`

**Description:** Sends a message to the chatbot and receives an AI-generated response based on book content.

**URL Parameters:**
- `session_id`: UUID of the chat session

**Headers:**
```
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request:**
```json
{
  "message": "Explain the difference between forward and inverse kinematics?",
  "context": {
    "mode": "chapter",
    "chapter_id": "ch-kinematics",
    "selected_text": "Forward kinematics is the process of calculating the position and orientation of a robot's end-effector based on the joint angles.",
    "filters": {
      "chapter_id": "ch-kinematics"
    }
  },
  "temperature": 0.7
}
```

**Response:**
```json
{
  "session_id": "123e4567-e89b-12d3-a456-426614174000",
  "message": {
    "id": "789e0123-c45d-67e8-f9ab-012345678000",
    "session_id": "123e4567-e89b-12d3-a456-426614174000",
    "role": "assistant",
    "content": "Forward kinematics calculates the end-effector position from joint angles, while inverse kinematics calculates the required joint angles to achieve a desired end-effector position...",
    "sources": [
      {
        "id": "abc123",
        "chapter_id": "ch-kinematics",
        "section": "forward-kinematics",
        "title": "Forward Kinematics",
        "content": "Forward kinematics is the process of calculating the position and orientation of a robot's end-effector based on the joint angles.",
        "score": 0.85,
        "page_number": 42
      }
    ],
    "tokens_used": 120,
    "created_at": "2023-01-01T00:00:00Z"
  }
}
```

**Response Codes:**
- `200`: Message processed successfully
- `401`: Unauthorized (invalid or expired token)
- `404`: Chat session not found
- `500`: Internal server error

### 3. Get Chat History
**Endpoint:** `GET /api/v1/chat/{session_id}/history`

**Description:** Retrieves the complete message history for a chat session.

**URL Parameters:**
- `session_id`: UUID of the chat session

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response:**
```json
[
  {
    "id": "345e6789-d12e-34f5-g678-123456789000",
    "session_id": "123e4567-e89b-12d3-a456-426614174000",
    "role": "user",
    "content": "What is forward kinematics?",
    "sources": null,
    "tokens_used": null,
    "created_at": "2023-01-01T00:00:00Z"
  },
  {
    "id": "456e7890-e23f-45g6-h789-234567890000",
    "session_id": "123e4567-e89b-12d3-a456-426614174000",
    "role": "assistant",
    "content": "Forward kinematics is the process of calculating the position and orientation of a robot's end-effector based on the joint angles.",
    "sources": [
      {
        "id": "abc123",
        "chapter_id": "ch-kinematics",
        "section": "forward-kinematics",
        "title": "Forward Kinematics",
        "content": "Forward kinematics is the process of calculating the position and orientation of a robot's end-effector based on the joint angles.",
        "score": 0.95,
        "page_number": 42
      }
    ],
    "tokens_used": 85,
    "created_at": "2023-01-01T00:00:05Z"
  }
]
```

**Response Codes:**
- `200`: Chat history retrieved successfully
- `401`: Unauthorized (invalid or expired token)
- `404`: Chat session not found
- `500`: Internal server error

## Context Modes

The chatbot supports different context modes:

1. **Full-book mode:**
   - `mode: "full-book"`
   - Searches across all chapters
   - Useful for broad questions spanning multiple topics

2. **Chapter-specific mode:**
   - `mode: "chapter"`
   - `chapter_id: "ch-chapter-id"`
   - Searches only within the specified chapter
   - Useful for focused questions about a specific topic

3. **Selected-text mode:**
   - `mode: "selected-text"`
   - `selected_text: "text content here..."`
   - Provides additional context from user-selected text
   - Useful for explaining specific passages or concepts

## Response Sources

The chatbot response includes a `sources` array containing the documents used to generate the answer. Each source includes:
- The content that was retrieved from the vector store
- The chapter and section where it was found
- The semantic similarity score
- Page number reference

## Authentication

All endpoints require a valid JWT token in the `Authorization` header:
```
Authorization: Bearer <access_token>
```

## Error Responses

Common error response format:
```json
{
  "detail": "Error message describing the issue"
}
```