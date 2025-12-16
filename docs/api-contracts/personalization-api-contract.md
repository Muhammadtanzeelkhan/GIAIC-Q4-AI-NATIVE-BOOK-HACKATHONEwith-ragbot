# API Contract: Personalization Endpoints

## Overview

The personalization service provides adaptive content delivery based on user profile information, including their software background, hardware access, and learning objectives. This allows the platform to customize content difficulty and focus areas to match individual user needs.

## Base Path
`/api/v1/content`

## Endpoints

### 1. Get Personalized Chapter Content
**Endpoint:** `GET /api/v1/content/{chapter_id}/personalized`

**Description:** Retrieves a personalized version of a chapter based on the user's profile and preferences.

**URL Parameters:**
- `chapter_id`: The ID of the chapter to personalize (e.g., "ch-kinematics")

**Headers:**
```
Authorization: Bearer <access_token>
```

**Query Parameters:**
- `difficulty_level` (optional): Override the default difficulty ("beginner", "intermediate", "advanced")
- `hardware_context` (optional): Override the default hardware context ("rtx_pc", "jetson", "cloud_only")

**Request:**
```json
{
  "difficulty_level": "intermediate",
  "hardware_context": "rtx_pc"
}
```

**Response:**
```json
{
  "chapter_id": "ch-kinematics",
  "original_title": "Kinematics Fundamentals",
  "personalized_title": "Kinematics Fundamentals (Personalized)",
  "content": "# Kinematics Fundamentals\n\n## Introduction to Kinematics\n\nKinematics is the study of motion without considering the forces that cause it. For users with RTX PC hardware, consider implementing forward kinematics with GPU acceleration using CUDA...\n\n## Mathematical Framework\n\nThe mathematical framework for kinematics includes:\n- Joint space and Cartesian space\n- Transformation matrices (with practical GPU implementation examples)\n- Forward and inverse kinematics\n\n*Personalized for intermediate users with RTX PC hardware access*",
  "metadata": {
    "difficulty_target": "intermediate",
    "hardware_context": ["rtx_pc"],
    "processing_time_ms": 150,
    "cache_hit": false
  }
}
```

**Response Codes:**
- `200`: Personalized content retrieved successfully
- `401`: Unauthorized (invalid or expired token)
- `404`: Chapter not found or user profile not found
- `500`: Internal server error

## Personalization Logic

The service applies personalization based on user profile information:

### Difficulty Adaptation
- **Beginner:** Simplified explanations, more examples, step-by-step guidance
- **Intermediate:** Standard explanations with practical examples
- **Advanced:** Concise explanations, advanced concepts, research references

### Hardware Context Adaptation
- **RTX PC:** GPU-specific examples, CUDA implementations, hardware acceleration tips
- **Jetson:** Embedded systems examples, power optimization, real-time processing
- **Cloud Only:** Simulation examples, remote computing, web-based implementations

### Content Adaptation Examples
1. **Code Examples:** Adapted to match the user's hardware access
2. **Exercise Problems:** Adjusted difficulty based on software background
3. **Use Cases:** Focused on scenarios relevant to the user's hardware

## Caching Strategy

Personalized content is cached using a key combining the `chapter_id` and `user_id`. The cache is invalidated when:
- The original content is updated
- The user profile is updated
- The cache expires (TTL-based)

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

Example error responses:
- `404`: "Chapter not found" when the specified chapter doesn't exist
- `404`: "User profile not found" when the user hasn't completed their profile
- `500`: "Error generating personalized content" for internal processing errors