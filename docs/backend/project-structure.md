# Backend Project Structure

## Overview

The backend of the Physical AI & Humanoid Robotics Platform is built with FastAPI and follows a modular, well-organized architecture. The project structure promotes separation of concerns and maintainability.

## Directory Structure

```
physical-ai-book/
└── backend/
    ├── alembic/
    │   ├── versions/
    │   └── env.py
    ├── api/
    │   └── v1/
    │       ├── __init__.py
    │       ├── auth.py
    │       ├── chat.py
    │       ├── content.py
    │       ├── search.py
    │       └── agent_skills.py
    ├── core/
    │   ├── __init__.py
    │   ├── auth.py
    │   └── config.py
    ├── db/
    │   ├── __init__.py
    │   └── database.py
    ├── models/
    │   └── index.py
    ├── schemas/
    │   └── index.py
    ├── utils/
    │   ├── __init__.py
    │   ├── agent_skills.py
    │   ├── content_ingestion.py
    │   ├── llm_client.py
    │   ├── personalization_service.py
    │   ├── qdrant_client.py
    │   ├── translation_service.py
    │   └── security.py
    ├── scripts/
    │   ├── ingest_book.py
    │   └── initialize_db.py
    ├── .env
    ├── alembic.ini
    ├── main.py
    └── requirements.txt
```

## Component Breakdown

### 1. Main Application (main.py)
**File:** `main.py`

The entry point of the application that:
- Initializes the FastAPI application with CORS middleware
- Sets up API routes under `/api/v1`
- Configures health check endpoints
- Manages application lifecycle with startup/shutdown events

### 2. API Layer (api/v1/)
Contains versioned API routes organized by functionality:

**auth.py:** Authentication endpoints (register, login, profile management)
- User registration with profile collection
- JWT-based authentication
- Profile retrieval and updates

**chat.py:** Chatbot functionality (session management, message handling)
- Chat session creation and management
- Message exchange with RAG functionality
- Chat history retrieval

**content.py:** Content management and personalization
- Chapter metadata retrieval
- Personalized content delivery
- Urdu translation services
- Content creation and updates

**search.py:** Search functionality
- Cross-chapter content search
- Chapter-specific search
- Search analytics and logging

**agent_skills.py:** AI-powered features
- Content summarization
- Exercise generation
- Concept explanation
- Execution logging and analytics

**__init__.py:** Router aggregation that combines all API routes

### 3. Core Module (core/)
Contains core application logic:

**config.py:** Configuration management using Pydantic Settings
- Database connection settings
- Qdrant connection settings
- JWT configuration
- CORS settings
- LLM API keys and settings

**auth.py:** Authentication services
- JWT token creation and validation
- Password hashing and verification
- Current user retrieval
- Authorization logic

### 4. Database Layer (db/)
**database.py:** Database connection and session management
- Asynchronous database engine configuration
- Session factory for database operations
- Connection pooling settings
- Database URL management

### 5. Models (models/)
**index.py:** SQLAlchemy ORM models
- User and profile models
- Content models (chapters, translations, personalization cache)
- Chat models (sessions, messages)
- AI service models (skill executions, search logs)

### 6. Schemas (schemas/)
**index.py:** Pydantic models for request/response validation
- User registration/login schemas
- Chat message schemas
- Content management schemas
- Translation and personalization schemas
- Agent skill input/output schemas

### 7. Utilities (utils/)
Various utility modules providing specific functionality:

**qdrant_client.py:** RAG vector database integration
- Vector store operations
- Semantic search functionality
- Content chunk management
- Embedding generation

**llm_client.py:** Large Language Model integration
- OpenAI API wrapper
- Prompt management
- Response generation utilities
- Token usage tracking

**translation_service.py:** Urdu translation service
- Content translation logic
- Technical term preservation
- Translation caching

**personalization_service.py:** Content personalization
- Difficulty adaptation
- Hardware context customization
- User profile-based content modification

**agent_skills.py:** AI agent skills
- Chapter summarization
- Exercise generation
- Concept explanation
- Skill execution orchestration

**content_ingestion.py:** Content processing pipeline
- Markdown parsing
- Content chunking
- Vector store population
- Metadata extraction

**security.py:** Security utilities
- Email validation
- Password strength checking
- Input sanitization

### 8. Database Migrations (alembic/)
**alembic.ini:** Migration configuration
**versions/:** Migration scripts
- Automatic schema evolution
- Version tracking
- Rollback capabilities

### 9. Scripts (scripts/)
Utility scripts for setup and maintenance:

**ingest_book.py:** Content ingestion script
- Process Markdown files
- Create database entries
- Generate embeddings and populate vector store

**initialize_db.py:** Database initialization
- Create all required tables
- Set up initial data if needed

### 10. Configuration Files
**requirements.txt:** Python dependencies
- FastAPI for web framework
- SQLAlchemy and asyncpg for database
- Qdrant-client for vector store
- Sentence-transformers for embeddings
- OpenAI for LLM integration

**.env:** Environment variables template
- Database credentials
- Qdrant credentials
- OpenAI API key
- JWT secret key

## Architecture Patterns

### 1. API-First Design
- All functionality is exposed through RESTful APIs
- Versioned endpoints for backward compatibility
- Comprehensive request/response validation

### 2. Service Layer Pattern
- Business logic separated from API layer
- Reusable services across different endpoints
- Testable business logic independent of API framework

### 3. Repository Pattern
- Data access logic abstracted away
- Consistent database operations
- Easy to mock for testing

### 4. Dependency Injection
- Services injected into API endpoints
- Configuration injected through settings
- Database sessions managed through dependencies

## Key Technologies

- **FastAPI:** Web framework with automatic API documentation
- **SQLAlchemy:** ORM for PostgreSQL database
- **Qdrant:** Vector database for RAG functionality
- **Sentence Transformers:** Embedding generation
- **AsyncIO:** Asynchronous programming for better performance
- **Pydantic:** Data validation and settings management

## Environment Setup

The project is configured to run in different environments with appropriate configuration management through environment variables and Pydantic settings.

This structure provides a scalable, maintainable foundation for the Physical AI & Humanoid Robotics Platform backend with clear separation of concerns and appropriate abstractions for all core functionality.