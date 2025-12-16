# Physical AI & Humanoid Robotics Platform - Local Development Setup

## Prerequisites

Before running the application locally, ensure you have the following installed:

- **Node.js** (v18 or higher)
- **Python** (v3.9 or higher)
- **PostgreSQL** (for database)
- **Redis** (for caching) - optional for basic functionality
- **Git**

## Environment Setup

### Backend Setup

1. **Navigate to the backend directory**:
   ```bash
   cd physical-ai-book/backend
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**:
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Set up environment variables**:
   Copy the `.env` file and update the values:
   ```bash
   # Update these values in your .env file:
   # Database Settings
   DATABASE_URL=postgresql+asyncpg://username:password@localhost:5432/physical_ai_book
   
   # Qdrant Settings (get from https://qdrant.tech/)
   QDRANT_HOST=your-qdrant-host-url
   QDRANT_API_KEY=your-qdrant-api-key
   
   # Authentication Settings (generate a secure key)
   SECRET_KEY=generate-a-very-long-random-string-here
   
   # LLM Settings (get from respective providers)
   OPENAI_API_KEY=your-openai-api-key
   ANTHROPIC_API_KEY=your-anthropic-api-key
   ```

6. **Set up the database**:
   ```bash
   # Run database migrations
   alembic upgrade head
   ```

### Frontend Setup

1. **Navigate to the frontend directory**:
   ```bash
   cd physical-ai-book
   ```

2. **Install Node.js dependencies**:
   ```bash
   npm install
   ```

3. **Create frontend environment file** (`.env.local`):
   ```bash
   NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
   ```

## Running the Application Locally

### Option 1: Using the Batch File (Windows)

1. **Run the application using the provided batch file**:
   ```bash
   # From the physical-ai-book directory
   .\run_locally.bat
   ```

### Option 2: Manual Start (Both Frontend and Backend)

1. **Start the Backend Server** (in one terminal):
   ```bash
   cd physical-ai-book/backend
   # Activate virtual environment
   venv\Scripts\activate  # Windows
   # source venv/bin/activate  # macOS/Linux
   # Start the server
   uvicorn main:app --reload --port 8000
   ```

2. **Start the Frontend Server** (in another terminal):
   ```bash
   cd physical-ai-book
   npm run dev
   ```

## Accessing the Application

- **Frontend**: [http://localhost:3000](http://localhost:3000)
- **Backend API**: [http://localhost:8000](http://localhost:8000)
- **API Documentation**: [http://localhost:8000/docs](http://localhost:8000/docs)
- **API Redoc**: [http://localhost:8000/redoc](http://localhost:8000/redoc)

## Important Notes

### Database Setup
Make sure PostgreSQL is running locally before starting the application. The default database URL assumes:
- Host: localhost
- Port: 5432
- Database name: physical_ai_book

If you need to create the database:
```sql
CREATE DATABASE physical_ai_book;
```

### Qdrant Setup
For the RAG functionality to work, you'll need:
1. A Qdrant Cloud account or local Qdrant instance
2. The QDRANT_HOST and QDRANT_API_KEY configured in your .env file

To run a local Qdrant instance:
```bash
docker run -d --name qdrant -p 6333:6333 -p 6334:6334 qdrant/qdrant
```

### Ingesting Content
To add book content after starting the application:
1. Add your markdown files to a directory
2. Run the ingestion script from the backend directory:
   ```bash
   python scripts/ingest_book.py /path/to/book/directory
   ```

## Troubleshooting

### Common Issues

1. **Port Already in Use**: If ports 8000 or 3000 are already in use, terminate the existing processes or change the ports in the configuration.

2. **Dependency Issues**: If you encounter dependency issues, try:
   ```bash
   # Backend
   pip install --upgrade pip
   pip install -r requirements.txt --force-reinstall
   
   # Frontend
   rm -rf node_modules
   rm package-lock.json
   npm install
   ```

3. **Database Connection**: Ensure PostgreSQL is running and credentials are correct in your .env file.

4. **Virtual Environment**: Always ensure the Python virtual environment is activated when running backend commands.

### API Health Check
To verify the backend is running correctly:
- Visit [http://localhost:8000/health](http://localhost:8000/health)
- Expected response: `{"status": "healthy", "timestamp": "..."}`

## Development Tips

- The backend server supports hot reloading (`--reload` flag)
- The frontend server also supports hot reloading
- API documentation is automatically generated at `/docs`
- Use the batch file (`run_locally.bat`) for easy startup of both servers