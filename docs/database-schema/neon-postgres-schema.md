# Database Schema: Neon PostgreSQL

## Overview

The database schema is designed to support the Physical AI & Humanoid Robotics Platform with a focus on content management, user personalization, authentication, and AI services. The schema uses PostgreSQL with UUID primary keys and appropriate indexing for performance.

## Schema Diagram

```
┌─────────────────┐       ┌─────────────────────┐       ┌──────────────────┐
│     users       │       │   user_profiles     │       │ user_preferences │
│─────────────────│       │─────────────────────│       │──────────────────│
│ id (PK)         │───┐   │ id (PK)             │───┐   │ id (PK)          │
│ email           │   │   │ user_id (FK)        │   │   │ user_id (FK)     │
│ password_hash   │   │   │ software_background │   │   │ preferred_lang   │
│ created_at      │   │   │ hardware_access     │   │   │ content_diff     │
│ email_verified  │   │   │ created_at          │   │   │ show_code_snip   │
│ ...             │   │   │ updated_at          │   │   │ auto_translate   │
└─────────────────┘   │   └─────────────────────┘   │   │ ...              │
                      │                             │   └──────────────────┘
                      │                             │
                      │   ┌─────────────────────────┘   ┌──────────────────┐
                      │   │                           │ │  user_progress   │
                      │   │                           │ │──────────────────│
                      │   │   ┌─────────────────────┐ │ │ id (PK)          │
                      └───┼───┤   book_content      │ │ │ user_id (FK)     │
                          │   │─────────────────────│ │ │ content_id (FK)  │
                          │   │ id (PK)             │ │ │ status           │
                          │   │ chapter_id          │ │ │ completion_pct   │
                          │   │ title               │ │ │ time_spent_sec   │
                          │   │ raw_content         │ │ │ last_accessed    │
                          │   │ ...                 │ │ │ ...              │
                          │   └─────────────────────┘ │ └──────────────────┘
                          │                           │
                          │   ┌─────────────────────┐ │   ┌──────────────────┐
                          │   │  cached_translations│ │   │search_queries_log│
                          │   │─────────────────────│ │   │──────────────────│
                          │   │ id (PK)             │ │   │ id (PK)          │
                          └───┼───┤ content_id (FK)   │ │   │ user_id (FK)     │
                              │   │ target_language   │ │   │ query_text       │
                              │   │ translated_content│ │   │ filters          │
                              │   │ cache_key         │ │   │ results_count    │
                              │   │ ...               │ │   │ execution_time   │
                              │   └─────────────────────┘ │ └──────────────────┘
                              │                           │
                              │   ┌─────────────────────────┘   ┌──────────────────┐
                              │   │                           │ │agent_skill_execs │
                              │   │   ┌─────────────────────┐ │ │──────────────────│
                              │   │   │personalized_content │ │ │ id (PK)          │
                              │   │   │─────────────────────│ │ │ user_id (FK)     │
                              │   │   │ id (PK)             │ │ │ skill_name       │
                              │   │   │ content_id (FK)     │ │ │ input_params     │
                              │   │   │ user_profile_id (FK)│ │ │ output_result    │
                              │   │   │ personalized_content│ │ │ execution_time   │
                              │   │   │ cache_key           │ │ │ token_usage      │
                              │   │   │ ...                 │ │ │ success          │
                              │   │   └─────────────────────┘ │ │ error_message    │
                              │   │                           │ └──────────────────┘
                              │   │   ┌─────────────────────┐ │
                              │   │   │   chat_sessions     │ │
                              │   │   │─────────────────────│ │
                              │   │   │ id (PK)             │ │
                              │   │   │ user_id (FK)        │ │
                              │   │   │ title               │ │
                              │   │   │ context             │ │
                              │   │   │ created_at          │ │
                              │   │   │ ...                 │ │
                              │   │   └─────────────────────┘ │
                              │   │                           │
                              │   │   ┌─────────────────────┐ │
                              │   │   │   chat_messages     │ │
                              │   │   │─────────────────────│ │
                              │   │   │ id (PK)             │ │
                              │   │   │ session_id (FK)     │ │
                              │   │   │ role                │ │
                              │   │   │ content             │ │
                              │   │   │ sources             │ │
                              │   │   │ tokens_used         │ │
                              │   │   │ created_at          │ │
                              │   │   └─────────────────────┘ │
                              │   └───────────────────────────┘
                              └─────────────────────────────────┘
```

## Table Definitions

### 1. users
**Description:** Core user information and authentication data

```
Table: users
┌─────────────────┬─────────────────┬─────────────┬──────────┐
│     Column      │      Type       │   Nullable  │   PK/FK  │
├─────────────────┼─────────────────┼─────────────┼──────────┤
│ id              │ UUID            │ NOT NULL    │ PK       │
│ email           │ VARCHAR(255)    │ NOT NULL    │          │
│ password_hash   │ VARCHAR(255)    │ NOT NULL    │          │
│ name            │ VARCHAR(255)    │ NULL        │          │
│ avatar_url      │ TEXT            │ NULL        │          │
│ phone           │ VARCHAR(20)     │ NULL        │          │
│ email_verified  │ BOOLEAN         │ NULL        │          │
│ created_at      │ TIMESTAMPTZ     │ NOT NULL    │          │
│ updated_at      │ TIMESTAMPTZ     │ NULL        │          │
└─────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- UNIQUE(email)
- Index on email for login performance

### 2. user_profiles
**Description:** Detailed user profile information for personalization

```
Table: user_profiles
┌─────────────────────┬─────────────────┬─────────────┬──────────┐
│       Column        │      Type       │   Nullable  │   PK/FK  │
├─────────────────────┼─────────────────┼─────────────┼──────────┤
│ id                  │ UUID            │ NOT NULL    │ PK       │
│ user_id             │ UUID            │ NOT NULL    │ FK       │
│ software_background │ VARCHAR(20)     │ NULL        │          │
│ hardware_access     │ TEXT[]          │ NULL        │          │
│ learning_objectives │ TEXT            │ NULL        │          │
│ programming_languages│ TEXT[]         │ NULL        │          │
│ robotics_experience │ TEXT            │ NULL        │          │
│ created_at          │ TIMESTAMPTZ     │ NOT NULL    │          │
│ updated_at          │ TIMESTAMPTZ     │ NULL        │          │
└─────────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE
- UNIQUE(user_id)
- Index on user_id for quick lookups

### 3. user_preferences
**Description:** User preference settings for content delivery

```
Table: user_preferences
┌──────────────────┬─────────────────┬─────────────┬──────────┐
│      Column      │      Type       │   Nullable  │   PK/FK  │
├──────────────────┼─────────────────┼─────────────┼──────────┤
│ id               │ UUID            │ NOT NULL    │ PK       │
│ user_id          │ UUID            │ NOT NULL    │ FK       │
│ preferred_language│ VARCHAR(10)     │ NULL        │          │
│ content_difficulty│ VARCHAR(20)     │ NULL        │          │
│ show_code_snippets│ BOOLEAN         │ NULL        │          │
│ auto_translate_to_urdu│ BOOLEAN     │ NULL        │          │
│ notification_preferences│ JSON      │ NULL        │          │
│ created_at       │ TIMESTAMPTZ     │ NOT NULL    │          │
│ updated_at       │ TIMESTAMPTZ     │ NULL        │          │
└──────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE
- UNIQUE(user_id)
- Index on user_id for quick lookups

### 4. book_content
**Description:** Book chapters and content management

```
Table: book_content
┌──────────────────┬─────────────────┬─────────────┬──────────┐
│      Column      │      Type       │   Nullable  │   PK/FK  │
├──────────────────┼─────────────────┼─────────────┼──────────┤
│ id               │ UUID            │ NOT NULL    │ PK       │
│ chapter_id       │ VARCHAR(100)    │ NOT NULL    │          │
│ title            │ VARCHAR(255)    │ NOT NULL    │          │
│ description      │ TEXT            │ NULL        │          │
│ raw_content      │ TEXT            │ NOT NULL    │          │
│ content_hash     │ VARCHAR(64)     │ NULL        │          │
│ version          │ VARCHAR(20)     │ NULL        │          │
│ estimated_reading_time│ INTEGER     │ NULL        │          │
│ word_count       │ INTEGER         │ NULL        │          │
│ prerequisites    │ TEXT[]          │ NULL        │          │
│ learning_objectives│ TEXT[]         │ NULL        │          │
│ section_hierarchy│ JSON            │ NULL        │          │
│ created_at       │ TIMESTAMPTZ     │ NOT NULL    │          │
│ updated_at       │ TIMESTAMPTZ     │ NULL        │          │
└──────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- UNIQUE(chapter_id)
- Index on chapter_id for content retrieval
- Index on content_hash for change detection

### 5. cached_translations
**Description:** Cached Urdu translations of book content

```
Table: cached_translations
┌──────────────────┬─────────────────┬─────────────┬──────────┐
│      Column      │      Type       │   Nullable  │   PK/FK  │
├──────────────────┼─────────────────┼─────────────┼──────────┤
│ id               │ UUID            │ NOT NULL    │ PK       │
│ content_id       │ UUID            │ NOT NULL    │ FK       │
│ target_language  │ VARCHAR(10)     │ NOT NULL    │          │
│ translated_content│ TEXT            │ NOT NULL    │          │
│ cache_key        │ VARCHAR(255)    │ NOT NULL    │          │
│ technical_terms_preserved│ BOOLEAN │ NULL        │          │
│ code_blocks_unchanged│ BOOLEAN     │ NULL        │          │
│ created_at       │ TIMESTAMPTZ     │ NOT NULL    │          │
│ expires_at       │ TIMESTAMPTZ     │ NULL        │          │
└──────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- FOREIGN KEY(content_id) REFERENCES book_content(id) ON DELETE CASCADE
- UNIQUE(cache_key)
- Index on cache_key for quick lookup
- Index on content_id for content relationship

### 6. personalized_content_cache
**Description:** Cached personalized versions of book content

```
Table: personalized_content_cache
┌──────────────────┬─────────────────┬─────────────┬──────────┐
│      Column      │      Type       │   Nullable  │   PK/FK  │
├──────────────────┼─────────────────┼─────────────┼──────────┤
│ id               │ UUID            │ NOT NULL    │ PK       │
│ content_id       │ UUID            │ NOT NULL    │ FK       │
│ user_profile_id  │ UUID            │ NOT NULL    │ FK       │
│ personalized_content│ TEXT           │ NOT NULL    │          │
│ cache_key        │ VARCHAR(255)    │ NOT NULL    │          │
│ difficulty_target│ VARCHAR(20)     │ NULL        │          │
│ hardware_context │ TEXT[]          │ NULL        │          │
│ created_at       │ TIMESTAMPTZ     │ NOT NULL    │          │
│ expires_at       │ TIMESTAMPTZ     │ NULL        │          │
└──────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- FOREIGN KEY(content_id) REFERENCES book_content(id) ON DELETE CASCADE
- FOREIGN KEY(user_profile_id) REFERENCES user_profiles(id) ON DELETE CASCADE
- UNIQUE(cache_key)
- Index on cache_key for quick lookup
- Index on content_id and user_profile_id

### 7. chat_sessions
**Description:** Chat session management

```
Table: chat_sessions
┌──────────────────┬─────────────────┬─────────────┬──────────┐
│      Column      │      Type       │   Nullable  │   PK/FK  │
├──────────────────┼─────────────────┼─────────────┼──────────┤
│ id               │ UUID            │ NOT NULL    │ PK       │
│ user_id          │ UUID            │ NOT NULL    │ FK       │
│ title            │ VARCHAR(255)    │ NULL        │          │
│ context          │ JSON            │ NULL        │          │
│ created_at       │ TIMESTAMPTZ     │ NOT NULL    │          │
│ updated_at       │ TIMESTAMPTZ     │ NULL        │          │
│ is_active        │ BOOLEAN         │ NULL        │          │
└──────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE
- Index on user_id for user session lookup
- Index on is_active for active session queries

### 8. chat_messages
**Description:** Individual messages within chat sessions

```
Table: chat_messages
┌──────────────────┬─────────────────┬─────────────┬──────────┐
│      Column      │      Type       │   Nullable  │   PK/FK  │
├──────────────────┼─────────────────┼─────────────┼──────────┤
│ id               │ UUID            │ NOT NULL    │ PK       │
│ session_id       │ UUID            │ NOT NULL    │ FK       │
│ role             │ VARCHAR(10)     │ NOT NULL    │          │
│ content          │ TEXT            │ NOT NULL    │          │
│ sources          │ JSON            │ NULL        │          │
│ tokens_used      │ INTEGER         │ NULL        │          │
│ created_at       │ TIMESTAMPTZ     │ NOT NULL    │          │
└──────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- FOREIGN KEY(session_id) REFERENCES chat_sessions(id) ON DELETE CASCADE
- Index on session_id for message retrieval
- Index on created_at for chronological ordering

### 9. user_progress
**Description:** User progress tracking across content

```
Table: user_progress
┌──────────────────┬─────────────────┬─────────────┬──────────┐
│      Column      │      Type       │   Nullable  │   PK/FK  │
├──────────────────┼─────────────────┼─────────────┼──────────┤
│ id               │ UUID            │ NOT NULL    │ PK       │
│ user_id          │ UUID            │ NOT NULL    │ FK       │
│ content_id       │ UUID            │ NOT NULL    │ FK       │
│ status           │ VARCHAR(20)     │ NULL        │          │
│ completion_percentage│ INTEGER     │ NULL        │          │
│ time_spent_seconds│ INTEGER        │ NULL        │          │
│ last_accessed_at │ TIMESTAMPTZ     │ NOT NULL    │          │
│ bookmark_position│ INTEGER         │ NULL        │          │
│ quiz_scores      │ JSON            │ NULL        │          │
│ created_at       │ TIMESTAMPTZ     │ NOT NULL    │          │
│ updated_at       │ TIMESTAMPTZ     │ NULL        │          │
└──────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE
- FOREIGN KEY(content_id) REFERENCES book_content(id) ON DELETE CASCADE
- UNIQUE(user_id, content_id) to prevent duplicate progress records
- Index on user_id and content_id for progress lookup

### 10. search_queries_log
**Description:** Analytics and logging of user search queries

```
Table: search_queries_log
┌──────────────────┬─────────────────┬─────────────┬──────────┐
│      Column      │      Type       │   Nullable  │   PK/FK  │
├──────────────────┼─────────────────┼─────────────┼──────────┤
│ id               │ UUID            │ NOT NULL    │ PK       │
│ user_id          │ UUID            │ NULL        │ FK       │
│ query_text       │ TEXT            │ NOT NULL    │          │
│ filters          │ JSON            │ NULL        │          │
│ results_count    │ INTEGER         │ NULL        │          │
│ execution_time_ms│ INTEGER         │ NULL        │          │
│ top_results      │ JSON            │ NULL        │          │
│ created_at       │ TIMESTAMPTZ     │ NOT NULL    │          │
└──────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE SET NULL (allow anonymous searches)
- Index on created_at for time-based queries
- Index on user_id for user search history

### 11. agent_skill_executions
**Description:** Logging of AI agent skill executions

```
Table: agent_skill_executions
┌──────────────────┬─────────────────┬─────────────┬──────────┐
│      Column      │      Type       │   Nullable  │   PK/FK  │
├──────────────────┼─────────────────┼─────────────┼──────────┤
│ id               │ UUID            │ NOT NULL    │ PK       │
│ user_id          │ UUID            │ NULL        │ FK       │
│ skill_name       │ VARCHAR(100)    │ NOT NULL    │          │
│ input_params     │ JSON            │ NOT NULL    │          │
│ output_result    │ JSON            │ NULL        │          │
│ execution_time_ms│ INTEGER         │ NULL        │          │
│ token_usage      │ JSON            │ NULL        │          │
│ success          │ BOOLEAN         │ NULL        │          │
│ error_message    │ TEXT            │ NULL        │          │
│ created_at       │ TIMESTAMPTZ     │ NOT NULL    │          │
└──────────────────┴─────────────────┴─────────────┴──────────┘
```

**Constraints:**
- FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE SET NULL
- Index on skill_name for performance analysis
- Index on created_at for execution history
- Index on success for failure analysis

## Indexes

### Primary Indexes
- All primary key columns are automatically indexed by UUID

### Performance Indexes
1. **users table:**
   - Index on email (for authentication lookups)
   
2. **book_content table:**
   - Index on chapter_id (for content retrieval)
   - Index on content_hash (for change detection)
   
3. **cached_translations table:**
   - Index on cache_key (for quick lookup)
   - Index on content_id (for content relationship queries)
   
4. **chat_sessions table:**
   - Index on user_id (for user session queries)
   - Index on is_active (for active session queries)
   
5. **chat_messages table:**
   - Index on session_id (for message retrieval)
   - Index on created_at (for chronological ordering)
   
6. **user_progress table:**
   - Index on user_id (for user progress queries)
   - Index on content_id (for content progress queries)
   
7. **search_queries_log table:**
   - Index on user_id (for search history)
   - Index on created_at (for analytics)
   
8. **agent_skill_executions table:**
   - Index on user_id (for execution history)
   - Index on skill_name (for skill analysis)
   - Index on success (for error tracking)
   - Index on created_at (for execution timeline)

## Relationships

### Foreign Key Relationships
1. `user_profiles.user_id` → `users.id` (CASCADE DELETE)
2. `user_preferences.user_id` → `users.id` (CASCADE DELETE)
3. `cached_translations.content_id` → `book_content.id` (CASCADE DELETE)
4. `personalized_content_cache.content_id` → `book_content.id` (CASCADE DELETE)
5. `personalized_content_cache.user_profile_id` → `user_profiles.id` (CASCADE DELETE)
6. `chat_sessions.user_id` → `users.id` (CASCADE DELETE)
7. `chat_messages.session_id` → `chat_sessions.id` (CASCADE DELETE)
8. `user_progress.user_id` → `users.id` (CASCADE DELETE)
9. `user_progress.content_id` → `book_content.id` (CASCADE DELETE)
10. `search_queries_log.user_id` → `users.id` (SET NULL on delete)
11. `agent_skill_executions.user_id` → `users.id` (SET NULL on delete)

## Data Types Used

### Core Types
- UUID: For all primary keys and foreign keys
- VARCHAR(n): For short text fields with defined lengths
- TEXT: For long text content
- INTEGER: For numeric data
- BOOLEAN: For true/false values
- TIMESTAMPTZ: For datetime fields with timezone
- JSON: For flexible structured data
- TEXT[]: For array of text values (PostgreSQL arrays)

### Custom Constraints
- `software_background` values: 'beginner', 'intermediate', 'advanced'
- `role` values: 'user', 'assistant'
- `status` values: 'not_started', 'in_progress', 'completed', 'review_needed'
- `target_language` values: 'ur' for Urdu, extensible for other languages

This schema provides a solid foundation for the Physical AI & Humanoid Robotics Platform with proper relationships, indexing for performance, and support for all required features including authentication, personalization, content management, chat functionality, and AI services.