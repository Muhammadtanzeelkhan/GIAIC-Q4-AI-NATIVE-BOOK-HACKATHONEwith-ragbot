# API Contract: Translation Endpoints

## Overview

The translation service provides Urdu translation of book content while preserving important technical terms in English. The service includes caching to improve performance and reduce API costs.

## Base Path
`/api/v1/content`

## Endpoints

### 1. Get Urdu Translation
**Endpoint:** `GET /api/v1/content/{chapter_id}/urdu`

**Description:** Retrieves the Urdu translation of a chapter while preserving technical terms in English.

**URL Parameters:**
- `chapter_id`: The ID of the chapter to translate (e.g., "ch-kinematics")

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response:**
```json
{
  "chapter_id": "ch-kinematics",
  "urdu_content": "# کنیمیٹکس کی بنیاد\n\n## کنیمیٹکس کی تعارف\n\nکنیمیٹکس (Kinematics) محرکات کے بغیر حرکت کا مطالعہ ہے۔ یہ اس بات کا جائزہ لیتا ہے کہ اشیاء کیسے حرکت کرتی ہیں۔\n\n## ریاضی کا ڈھانچہ\n\nکنیمیٹکس کے لیے ریاضی کا ڈھانچہ مندرجہ ذیل پر مشتمل ہے:\n- جوڑ (Joint) کی جگہ اور کارٹیزین جگہ (Joint space and Cartesian space)\n- ٹرانسفارمیشن میٹرکس (Transformation matrices)\n- فارورڈ اور انورس کنیمیٹکس (Forward and inverse kinematics)\n\n*ٹیکنیکل اصطلاحات کو انگریزی میں محفوظ رکھا گیا ہے*",
  "cache_hit": false,
  "translation_metadata": {
    "technical_terms_preserved": true,
    "code_blocks_unchanged": true,
    "translated_at": "2023-01-01T00:00:00Z"
  }
}
```

**Response Codes:**
- `200`: Urdu translation retrieved successfully
- `401`: Unauthorized (invalid or expired token)
- `404`: Chapter not found
- `500`: Internal server error

## Translation Features

### Technical Term Preservation
- Technical terms remain in English with Urdu context
- Programming code blocks remain unchanged
- Mathematical formulas remain in English
- Proper nouns and product names preserved

### Translation Quality
- Domain-specific terminology appropriately translated
- Context-aware translation for better comprehension
- Technical explanations adapted for Urdu-speaking audience

## Caching Strategy

Urdu translations are cached using a key combining the `chapter_id` and target language code (`ur`). The cache is invalidated when:
- The original content is updated
- The cache expires (TTL-based)
- Explicit invalidation is requested

## Content Processing

The translation service handles various content types:
- Text paragraphs: Fully translated
- Code blocks: Preserved in original language
- Mathematical expressions: Preserved in original
- Technical diagrams: Descriptions translated, labels preserved
- Tables: Headers and content translated, technical values preserved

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
- `500`: "Error generating translation" for internal processing errors