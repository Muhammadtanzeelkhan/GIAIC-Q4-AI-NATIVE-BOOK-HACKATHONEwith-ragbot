# Qdrant Collection Schema: RAG Vectors

## Overview

The Physical AI & Humanoid Robotics Platform uses Qdrant as a vector database for Retrieval-Augmented Generation (RAG) functionality. The schema is designed to store embeddings of book content chunks with rich metadata for semantic search and content retrieval.

## Collection Design

### Collection Name
`book_content_chunks`

### Vector Configuration
- **Vector Size:** 384 (all-MiniLM-L6-v2 model)
- **Distance Metric:** Cosine similarity
- **Vector Name:** `content_vector`

## Schema Definition

### Payload Structure

The payload contains rich metadata to support various search and filtering capabilities:

```json
{
  "chunk_id": "string",
  "chapter_id": "string",
  "chapter_title": "string",
  "section_id": "string", 
  "section_title": "string",
  "content": "string",
  "original_page": "integer",
  "word_count": "integer",
  "token_count": "integer",
  "chunk_index": "integer",
  "total_chunks_in_section": "integer",
  "content_type": "string",
  "programming_language": "string",
  "technical_terms": "array<string>",
  "concepts": "array<string>",
  "prerequisites": "array<string>",
  "difficulty_level": "string",
  "tags": "array<string>",
  "created_at": "string",
  "version": "string",
  "checksum": "string"
}
```

### Detailed Field Descriptions

| Field Name | Type | Description | Example |
|------------|------|-------------|---------|
| `chunk_id` | string | Unique identifier for the content chunk | "chunk-abc123" |
| `chapter_id` | string | Reference to the parent chapter | "ch-kinematics" |
| `chapter_title` | string | Title of the parent chapter | "Kinematics Fundamentals" |
| `section_id` | string | Identifier for the section within the chapter | "forward-kinematics" |
| `section_title` | string | Title of the section | "Forward Kinematics" |
| `content` | string | The actual content chunk text | "Forward kinematics is the process of..." |
| `original_page` | integer | Page number in the original document | 42 |
| `word_count` | integer | Number of words in the content chunk | 156 |
| `token_count` | integer | Number of tokens in the content chunk | 120 |
| `chunk_index` | integer | Position of this chunk within the section | 2 |
| `total_chunks_in_section` | integer | Total number of chunks in the section | 5 |
| `content_type` | string | Type of content in the chunk | "text", "code", "math" |
| `programming_language` | string | Language for code blocks | "python", "cpp", "none" |
| `technical_terms` | array<string> | Technical terms mentioned in the chunk | ["kinematics", "transformation", "matrix"] |
| `concepts` | array<string> | Key concepts covered in the chunk | ["forward-kinematics", "end-effector", "joint-space"] |
| `prerequisites` | array<string> | Prerequisites needed to understand this chunk | ["linear-algebra", "coordinate-systems"] |
| `difficulty_level` | string | Difficulty level of the content | "beginner", "intermediate", "advanced" |
| `tags` | array<string> | Additional tags for categorization | ["robotics", "motion", "mathematics"] |
| `created_at` | string | Creation timestamp | "2023-01-01T00:00:00Z" |
| `version` | string | Schema version | "1.0" |
| `checksum` | string | Content checksum for change detection | "sha256-abc123..." |

## Indexing Strategy

### Indexed Fields
The following fields are indexed for efficient filtering and search:

1. `chapter_id` - For chapter-specific searches
2. `section_id` - For section-specific searches  
3. `content_type` - For content type filtering
4. `programming_language` - For code-specific searches
5. `difficulty_level` - For difficulty-based filtering
6. `technical_terms[]` - For technical term searches
7. `concepts[]` - For concept-based filtering
8. `tags[]` - For tag-based filtering
9. `original_page` - For page-based search

### Index Configuration
- **Field Type:** Keyword for string fields
- **Field Type:** Integer for numeric fields
- **Field Type:** Keyword array for array fields
- **Analyzer:** Keyword analyzer to preserve exact values

## Collection Configuration

### Vector Configuration
```python
# Vector parameters
vector_size = 384  # Based on all-MiniLM-L6-v2 model
distance = "Cosine"  # Cosine similarity for semantic search
```

### HNSW Index Parameters
```python
# For efficient similarity search
hnsw_config = {
    "m": 16,  # Max number of edges per node
    "ef_construct": 100,  # Construction time / quality
    "full_scan_threshold": 10000,  # Use plain index for small collections
    "max_indexing_threads": 0,  # Auto-detect optimal threads
    "on_disk": False  # Keep index in memory for performance
}
```

### Optimizer Configuration
```python
# For efficient collection optimization
optimizer_config = {
    "deleted_threshold": 0.2,  # Optimize when 20% are deleted
    "vacuum_min_vector_number": 1000,  # Min vectors for vacuum
    "default_segment_number": 2,  # Initial segments
    "max_segment_size": 100000,  # Max segment size in vectors
    "memmap_threshold": 20000,  # Threshold for memmap segments
    "indexing_threshold": 20000,  # Threshold for indexing segments
    "flush_interval_sec": 5,  # Flush every 5 seconds
    "max_optimization_threads": 1  # Max threads for optimization
}
```

## Point Structure

Each point in the Qdrant collection consists of:

1. **ID:** UUID string identifier
2. **Vector:** 384-dimensional embedding vector
3. **Payload:** Rich metadata as described above
4. **Timestamp:** Optional creation timestamp

## Search Capabilities

### Basic Semantic Search
- Query vector similarity matching
- Cosine distance scoring
- Configurable limit (default: 10 results)

### Filtered Search
- Chapter-specific filtering
- Content type filtering
- Programming language filtering
- Difficulty level filtering
- Technical term filtering
- Concept-based filtering

### Example Search Queries

#### 1. Basic Semantic Search
```python
query_embedding = model.encode(["What is forward kinematics?"])[0].tolist()

results = client.search(
    collection_name="book_content_chunks",
    query_vector=query_embedding,
    limit=5,
    with_payload=True
)
```

#### 2. Filtered Search by Chapter
```python
from qdrant_client.http.models import Filter, FieldCondition, MatchValue

search_filter = Filter(
    must=[
        FieldCondition(
            key="chapter_id",
            match=MatchValue(value="ch-kinematics")
        )
    ]
)

results = client.search(
    collection_name="book_content_chunks",
    query_vector=query_embedding,
    query_filter=search_filter,
    limit=5,
    with_payload=True
)
```

#### 3. Complex Filtered Search
```python
search_filter = Filter(
    must=[
        FieldCondition(
            key="chapter_id",
            match=MatchValue(value="ch-kinematics")
        ),
        FieldCondition(
            key="difficulty_level",
            match=MatchValue(value="intermediate")
        ),
        FieldCondition(
            key="technical_terms",
            match=MatchValue(value="transformation matrix")
        )
    ]
)

results = client.search(
    collection_name="book_content_chunks",
    query_vector=query_embedding,
    query_filter=search_filter,
    limit=3,
    with_payload=True
)
```

## Data Lifecycle Management

### Content Ingestion Process
1. Parse book content into chunks
2. Generate embeddings for each chunk
3. Create payload with metadata
4. Upsert into Qdrant collection
5. Store chunk reference in PostgreSQL

### Content Update Process
1. Detect content changes via checksum
2. Delete old chunks from Qdrant
3. Generate new embeddings and metadata
4. Insert new chunks to Qdrant
5. Update PostgreSQL references

### Content Deletion Process
1. Remove from PostgreSQL
2. Delete corresponding chunks from Qdrant
3. Verify deletion completeness

## Performance Considerations

### Memory Usage
- Each vector: 384 dimensions × 4 bytes = ~1.5KB
- Payload: Variable size, typically 1-5KB per chunk
- Recommended: Sufficient RAM for HNSW index

### Indexing Performance
- Batch upsert operations for better performance
- Optimal batch size: 100-1000 vectors
- Monitor collection optimization status

### Search Performance
- Use filtering to reduce search space
- Implement caching for frequent queries
- Monitor search latency and adjust limits

## Security Considerations

### API Key Management
- Secure API key storage
- Rotate keys regularly
- Limit API key permissions

### Data Privacy
- Ensure no sensitive user data in payloads
- Encrypt data in transit
- Regular security audits

This schema provides an efficient foundation for the RAG functionality in the Physical AI & Humanoid Robotics Platform, supporting semantic search, filtering, and content retrieval needed for the chatbot and search features.