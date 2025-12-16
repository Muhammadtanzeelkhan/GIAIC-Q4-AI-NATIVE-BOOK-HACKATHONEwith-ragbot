# API Contract: Agent Skill Tasks

## Overview

The agent skills service provides specialized AI-powered tasks including content summarization, exercise generation, and concept explanation. Each skill is designed to support different learning objectives and teaching scenarios.

## Base Path
`/api/v1/agent-skills`

## Endpoints

### 1. Summarize Chapter
**Endpoint:** `POST /api/v1/agent-skills/summarize`

**Description:** Generates a summary of a chapter tailored to the user's learning level and objectives.

**Headers:**
```
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request:**
```json
{
  "chapter_id": "ch-kinematics",
  "target_audience": "intermediate",
  "max_length": 500
}
```

**Response:**
```json
{
  "summary": "This chapter covers kinematics fundamentals including forward and inverse kinematics. Forward kinematics calculates the end-effector position from joint angles using transformation matrices. Inverse kinematics determines required joint angles for a desired end-effector position. The chapter includes mathematical frameworks and practical implementations.",
  "token_usage": {
    "input_tokens": 1200,
    "output_tokens": 150
  },
  "processing_time_ms": 2500
}
```

**Response Codes:**
- `200`: Summary generated successfully
- `401`: Unauthorized (invalid or expired token)
- `404`: Chapter not found
- `500`: Internal server error

### 2. Generate Exercises
**Endpoint:** `POST /api/v1/agent-skills/exercises`

**Description:** Creates practice exercises based on chapter content appropriate for the target audience.

**Headers:**
```
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request:**
```json
{
  "chapter_id": "ch-kinematics",
  "exercise_type": "problem_solving",
  "target_audience": "intermediate",
  "count": 5
}
```

**Response:**
```json
{
  "exercises": [
    {
      "id": "ex-kinematics-001",
      "question": "Calculate the end-effector position for a 2-DOF planar manipulator with joint angles θ1=30° and θ2=45°, where link lengths are L1=5cm and L2=3cm.",
      "difficulty": "medium",
      "solution_hint": "Use forward kinematics equations with transformation matrices",
      "related_concepts": [
        "forward-kinematics",
        "transformation-matrices",
        "joint-space"
      ]
    },
    {
      "id": "ex-kinematics-002",
      "question": "What is the difference between joint space and Cartesian space in robotics?",
      "difficulty": "easy",
      "solution_hint": "Joint space describes robot configuration, Cartesian space describes end-effector position",
      "related_concepts": [
        "joint-space",
        "cartesian-space",
        "robot-configuration"
      ]
    }
  ]
}
```

**Response Codes:**
- `200`: Exercises generated successfully
- `401`: Unauthorized (invalid or expired token)
- `404`: Chapter not found
- `500`: Internal server error

### 3. Explain Concept
**Endpoint:** `POST /api/v1/agent-skills/explain`

**Description:** Provides detailed explanation of a specific concept with examples and analogies.

**Headers:**
```
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request:**
```json
{
  "concept": "forward kinematics",
  "target_audience": "beginner",
  "include_examples": true
}
```

**Response:**
```json
{
  "explanation": "Forward kinematics is the process of calculating the position and orientation of a robot's end-effector based on the joint angles. Essentially, given the joint angles, you determine where the robot's hand or tool is in space. This is achieved through mathematical transformations that convert joint coordinates to Cartesian coordinates.",
  "examples": [
    {
      "scenario": "Industrial Robot Arm",
      "analogy": "Think of your arm - if you know the angles of your shoulder, elbow, and wrist, you can determine exactly where your hand is positioned."
    },
    {
      "scenario": "2-Link Planar Manipulator",
      "analogy": "A simple robot with 2 joints - knowing both joint angles allows you to calculate the position of the end-point using trigonometry."
    }
  ],
  "key_points": [
    "Input: Joint angles",
    "Output: End-effector position",
    "Uses transformation matrices",
    "Forward mapping (joint space → Cartesian space)"
  ]
}
```

**Response Codes:**
- `200`: Concept explanation generated successfully
- `401`: Unauthorized (invalid or expired token)
- `500`: Internal server error

## Agent Skill Types

### Summarization Skills
- **Purpose:** Create chapter summaries
- **Input:** Chapter ID, target audience, max length
- **Output:** Focused summary with key concepts
- **Use Cases:** Quick review, study prep, concept overview

### Exercise Generation Skills
- **Purpose:** Create practice problems
- **Input:** Chapter ID, exercise type, target audience, count
- **Output:** List of exercises with difficulty ratings
- **Use Cases:** Practice problems, assessments, reinforcement

### Explanation Skills
- **Purpose:** Explain complex concepts
- **Input:** Concept name, target audience, include examples flag
- **Output:** Detailed explanation with examples
- **Use Cases:** Clarification, learning support, concept mastery

## Execution Logging

All agent skill executions are logged for analytics and improvement:
- User who executed the skill
- Skill name and parameters
- Execution time and token usage
- Success/failure status
- Error messages (if applicable)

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
- `500`: "Error generating summary/exercises/explanation" for internal processing errors